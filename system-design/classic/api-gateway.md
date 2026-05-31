# API Gateway — Microservices Gateway

## Problem Statement

A microservices architecture exposes many individual services, each with its own protocol, address, and authentication scheme. Clients would need to track all service endpoints, handle authentication separately, and implement retry/circuit-breaking logic individually. An API gateway provides a single entry point that routes requests, enforces cross-cutting concerns (auth, rate limiting, logging), and aggregates responses from multiple services.

## Requirements

### Functional
- Request routing — path/host-based routing to backend services
- Load balancing — round-robin, least-connections, weighted, consistent-hash
- Authentication/authorization — JWT validation, OAuth2 token exchange, API key check
- Rate limiting — per service, per user, per IP (reuse RateLimiter pattern)
- Request/response transformation — header injection, body rewrite, protocol conversion
- Circuit breaker — fail fast when a downstream service is degraded
- Service discovery — dynamic registration and health-checking of backends
- Request aggregation — fan-out to multiple services and merge responses
- Centralized logging, metrics, and tracing

### Non-functional
- **Performance:** Sub-ms routing overhead; 50k+ RPS per gateway instance
- **Availability:** 99.99% (stateless, horizontally scalable behind a load balancer)
- **Latency:** < 5ms p99 added overhead (excluding backend processing time)
- **Security:** TLS termination, credential validation before reaching backends

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `GatewayRequest` | Ingress request — method, path, headers, body, client IP |
| `GatewayResponse` | Egress response — status, headers, body |
| `RouteDefinition` | Mapping of path prefix → target service, with transformation rules |
| `Middleware` | Processors in a chain (auth → rate-limit → transform → route) |
| `CircuitBreaker` | Tracks failure ratio; opens/closes/half-opens circuit |
| `LoadBalancer` | Strategy for selecting a healthy backend instance |
| `ServiceRegistry` | Registry of available backend instances with health status |
| `Aggregator` | Fan-out to multiple services, merge results |

## Class Diagram

```mermaid
classDiagram
    class APIGateway {
        -MiddlewareChain chain
        -Router router
        -ServiceRegistry registry
        +handle(request) GatewayResponse
        +registerMiddleware(middleware) void
        +addRoute(route) void
    }

    class Middleware {
        <<interface>>
        +process(request, next) GatewayResponse
    }

    class MiddlewareChain {
        -List~Middleware~ middlewares
        +use(middleware) void
        +execute(request) GatewayResponse
    }

    class AuthMiddleware {
        -JWTValidator jwtValidator
        +process(request, next) GatewayResponse
    }

    class RateLimitMiddleware {
        -RateLimiter limiter
        +process(request, next) GatewayResponse
    }

    class TransformMiddleware {
        -Map~string, string~ headerRules
        +process(request, next) GatewayResponse
    }

    class LoggingMiddleware {
        -Logger logger
        +process(request, next) GatewayResponse
    }

    class Router {
        -List~RouteDefinition~ routes
        -LoadBalancer lb
        -CircuitBreaker cb
        +route(request) GatewayResponse
    }

    class RouteDefinition {
        +string pathPrefix
        +string targetService
        +List~string~ methods
        +bool requiresAuth
        +Map~string, string~ headerTransform
    }

    class CircuitBreaker {
        -int failureThreshold
        -int successThreshold
        -long timeoutMs
        -enum State {CLOSED, OPEN, HALF_OPEN}
        -int failureCount
        -long lastFailureTime
        +call(request, fallback) Response
        +recordSuccess() void
        +recordFailure() void
    }

    class LoadBalancer {
        <<interface>>
        +selectEndpoint(instances) ServiceInstance
    }

    class RoundRobin {
        -AtomicInteger counter
        +selectEndpoint(instances) ServiceInstance
    }

    class LeastConnections {
        -Map~string, int~ connections
        +selectEndpoint(instances) ServiceInstance
    }

    class WeightedRoundRobin {
        -Map~string, int~ weights
        +selectEndpoint(instances) ServiceInstance
    }

    class ConsistentHashLB {
        -ConsistentHashRing ring
        +selectEndpoint(instances) ServiceInstance
    }

    class ServiceRegistry {
        -Map~string, List~ServiceInstance~~ services
        +register(service) void
        +unregister(serviceId) void
        +getInstances(serviceName) List~ServiceInstance~
        +healthCheck() void
    }

    class ServiceInstance {
        +string id
        +string serviceName
        +string host
        +int port
        +bool healthy
        +Map~string, string~ metadata
    }

    class Aggregator {
        -Map~string, string~ serviceEndpoints
        +aggregate(requests) Map~string, GatewayResponse~
    }

    APIGateway --> MiddlewareChain : processes through
    APIGateway --> Router : routes to
    APIGateway --> ServiceRegistry : discovers
    MiddlewareChain --> "many" Middleware : chains
    Middleware <|.. AuthMiddleware
    Middleware <|.. RateLimitMiddleware
    Middleware <|.. TransformMiddleware
    Middleware <|.. LoggingMiddleware
    Router --> LoadBalancer : selects
    Router --> CircuitBreaker : protects
    LoadBalancer <|.. RoundRobin
    LoadBalancer <|.. LeastConnections
    LoadBalancer <|.. WeightedRoundRobin
    LoadBalancer <|.. ConsistentHashLB
    Aggregator --> Router : fans out
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Facade** | `APIGateway` is a unified facade over the entire microservices backend |
| **Chain of Responsibility** | `MiddlewareChain` — each middleware processes and passes to the next (auth → rate-limit → transform → route) |
| **Strategy** | `LoadBalancer` — pluggable load-balancing strategies (round-robin, least-connections, weighted, consistent-hash) |
| **Decorator** | Middleware decorates the request/response with cross-cutting concerns (logging, caching, metrics) |
| **Proxy** | `Router` acts as a reverse proxy — forwards requests to backend services |
| **Circuit Breaker** | `CircuitBreaker` protects downstream services from cascading failures |
| **Command** | `Aggregator` fans out requests as commands to multiple services and collects results |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <cstring>
#include <ctime>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <random>
#include <set>
#include <shared_mutex>
#include <sstream>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

// ============================================================
// Domain Types
// ============================================================

struct GatewayRequest {
    std::string method;
    std::string path;
    std::unordered_map<std::string, std::string> headers;
    std::string body;
    std::string clientIp;
};

struct GatewayResponse {
    int statusCode;
    std::unordered_map<std::string, std::string> headers;
    std::string body;
    std::string errorMessage;

    static GatewayResponse ok(const std::string& body) {
        return {200, {{"Content-Type", "application/json"}}, body, ""};
    }

    static GatewayResponse error(int code, const std::string& msg) {
        return {code, {}, "{\"error\":\"" + msg + "\"}", msg};
    }

    static GatewayResponse notFound() {
        return error(404, "Not Found");
    }

    static GatewayResponse serviceUnavailable() {
        return error(503, "Service Unavailable");
    }
};

struct ServiceInstance {
    std::string id;
    std::string serviceName;
    std::string host;
    int port;
    bool healthy;
    std::unordered_map<std::string, std::string> metadata;
    int activeConnections;

    ServiceInstance() : port(0), healthy(true), activeConnections(0) {}
    ServiceInstance(std::string id, std::string name, std::string h, int p)
        : id(std::move(id)), serviceName(std::move(name))
        , host(std::move(h)), port(p), healthy(true), activeConnections(0) {}
};

struct RouteDefinition {
    std::string pathPrefix;
    std::string targetService;
    std::vector<std::string> methods;
    bool requiresAuth;
    std::unordered_map<std::string, std::string> headerTransform;
};

// ============================================================
// Middleware (Chain of Responsibility)
// ============================================================

class Middleware {
public:
    virtual ~Middleware() = default;
    virtual GatewayResponse process(const GatewayRequest& request,
                                     std::function<GatewayResponse(const GatewayRequest&)> next) = 0;
};

class MiddlewareChain {
    std::vector<std::unique_ptr<Middleware>> middlewares_;
public:
    void use(std::unique_ptr<Middleware> middleware) {
        middlewares_.push_back(std::move(middleware));
    }

    GatewayResponse execute(const GatewayRequest& request) {
        return executeChain(request, 0);
    }

private:
    GatewayResponse executeChain(const GatewayRequest& request, size_t index) {
        if (index >= middlewares_.size()) {
            return GatewayResponse::notFound(); // No router set
        }
        return middlewares_[index]->process(request,
            [this, index](const GatewayRequest& req) {
                return executeChain(req, index + 1);
            });
    }
};

// ============================================================
// Auth Middleware
// ============================================================

class AuthMiddleware : public Middleware {
    std::string jwtSecret_;

    bool validateToken(const std::string& token) const {
        // In production: verify JWT signature, expiry, issuer
        return !token.empty() && token.find("Bearer ") == 0;
    }

    std::string extractUserId(const std::string& token) const {
        return "user:" + token.substr(7, 10); // Simplified
    }

public:
    explicit AuthMiddleware(std::string secret) : jwtSecret_(std::move(secret)) {}

    GatewayResponse process(const GatewayRequest& request,
                             std::function<GatewayResponse(const GatewayRequest&)> next) override {
        auto it = request.headers.find("Authorization");
        if (it == request.headers.end() || !validateToken(it->second)) {
            return GatewayResponse::error(401, "Unauthorized: missing or invalid token");
        }
        GatewayRequest enriched = request;
        enriched.headers["X-User-Id"] = extractUserId(it->second);
        enriched.headers["X-Authenticated"] = "true";
        return next(enriched);
    }
};

// ============================================================
// Rate Limit Middleware
// ============================================================

class RateLimitMiddleware : public Middleware {
    class RateLimiter {
        std::unordered_map<std::string, std::pair<int, long>> counters_;
        int maxRequests_;
        long windowMs_;
        std::mutex mtx_;
    public:
        RateLimiter(int maxReqs, long windowMs)
            : maxRequests_(maxReqs), windowMs_(windowMs) {}

        bool allow(const std::string& key) {
            std::lock_guard<std::mutex> lock(mtx_);
            auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            auto& [count, windowStart] = counters_[key];
            if (now - windowStart > windowMs_) {
                count = 0;
                windowStart = now;
            }
            count++;
            return count <= maxRequests_;
        }
    };

    std::unique_ptr<RateLimiter> limiter_;
public:
    RateLimitMiddleware(int maxReqs = 100, long windowMs = 60000)
        : limiter_(std::make_unique<RateLimiter>(maxReqs, windowMs)) {}

    GatewayResponse process(const GatewayRequest& request,
                             std::function<GatewayResponse(const GatewayRequest&)> next) override {
        std::string key = request.clientIp;
        auto it = request.headers.find("X-User-Id");
        if (it != request.headers.end()) key = it->second;

        if (!limiter_->allow(key)) {
            return GatewayResponse::error(429, "Rate limit exceeded");
        }
        return next(request);
    }
};

// ============================================================
// Transform Middleware (Decorator)
// ============================================================

class TransformMiddleware : public Middleware {
    std::unordered_map<std::string, std::string> headerRules_;
public:
    explicit TransformMiddleware(std::unordered_map<std::string, std::string> rules)
        : headerRules_(std::move(rules)) {}

    GatewayResponse process(const GatewayRequest& request,
                             std::function<GatewayResponse(const GatewayRequest&)> next) override {
        GatewayRequest transformed = request;
        for (const auto& [from, to] : headerRules_) {
            auto it = transformed.headers.find(from);
            if (it != transformed.headers.end()) {
                transformed.headers[to] = it->second;
            }
        }
        transformed.headers["X-Gateway-Version"] = "1.0";
        transformed.headers["X-Request-Id"] = std::to_string(
            std::chrono::duration_cast<std::chrono::nanoseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count());
        return next(transformed);
    }
};

// ============================================================
// Logging Middleware (Decorator)
// ============================================================

class LoggingMiddleware : public Middleware {
public:
    GatewayResponse process(const GatewayRequest& request,
                             std::function<GatewayResponse(const GatewayRequest&)> next) override {
        auto start = std::chrono::high_resolution_clock::now();
        auto response = next(request);
        auto end = std::chrono::high_resolution_clock::now();
        auto latency = std::chrono::duration_cast<std::chrono::microseconds>(end - start).count();

        std::cout << "[" << std::time(nullptr) << "] "
                  << request.method << " " << request.path
                  << " -> " << response.statusCode
                  << " (" << latency << "μs)" << std::endl;
        return response;
    }
};

// ============================================================
// Load Balancer (Strategy)
// ============================================================

class LoadBalancer {
public:
    virtual ~LoadBalancer() = default;
    virtual std::optional<ServiceInstance> selectEndpoint(
        const std::vector<ServiceInstance>& instances) = 0;
};

class RoundRobinLB : public LoadBalancer {
    std::atomic<size_t> counter_{0};
public:
    std::optional<ServiceInstance> selectEndpoint(
        const std::vector<ServiceInstance>& instances) override {
        if (instances.empty()) return std::nullopt;
        std::vector<ServiceInstance> healthy;
        for (const auto& inst : instances) {
            if (inst.healthy) healthy.push_back(inst);
        }
        if (healthy.empty()) return std::nullopt;
        size_t idx = counter_.fetch_add(1, std::memory_order_relaxed) % healthy.size();
        return healthy[idx];
    }
};

class LeastConnectionsLB : public LoadBalancer {
public:
    std::optional<ServiceInstance> selectEndpoint(
        const std::vector<ServiceInstance>& instances) override {
        std::optional<ServiceInstance> best;
        int minConns = std::numeric_limits<int>::max();
        for (const auto& inst : instances) {
            if (!inst.healthy) continue;
            if (inst.activeConnections < minConns) {
                minConns = inst.activeConnections;
                best = inst;
            }
        }
        return best;
    }
};

class WeightedRoundRobinLB : public LoadBalancer {
    std::atomic<size_t> counter_{0};
    std::unordered_map<std::string, int> weights_;
public:
    explicit WeightedRoundRobinLB(std::unordered_map<std::string, int> w)
        : weights_(std::move(w)) {}

    std::optional<ServiceInstance> selectEndpoint(
        const std::vector<ServiceInstance>& instances) override {
        if (instances.empty()) return std::nullopt;
        std::vector<ServiceInstance> healthy;
        for (const auto& inst : instances) {
            if (inst.healthy) healthy.push_back(inst);
        }
        if (healthy.empty()) return std::nullopt;
        // Build weighted list
        std::vector<ServiceInstance> weighted;
        for (const auto& inst : healthy) {
            int w = weights_.count(inst.id) ? weights_[inst.id] : 1;
            for (int i = 0; i < w; ++i) weighted.push_back(inst);
        }
        if (weighted.empty()) return healthy[0];
        size_t idx = counter_.fetch_add(1, std::memory_order_relaxed) % weighted.size();
        return weighted[idx];
    }
};

// ============================================================
// Circuit Breaker
// ============================================================

class CircuitBreaker {
public:
    enum State { CLOSED, OPEN, HALF_OPEN };

private:
    State state_{CLOSED};
    int failureThreshold_;
    int successThreshold_;
    long timeoutMs_;
    int failureCount_{0};
    int successCount_{0};
    long lastFailureTime_{0};
    std::mutex mtx_;

public:
    CircuitBreaker(int failureThreshold = 5, int successThreshold = 3, long timeoutMs = 30000)
        : failureThreshold_(failureThreshold)
        , successThreshold_(successThreshold)
        , timeoutMs_(timeoutMs) {}

    State getState() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (state_ == OPEN) {
            auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count();
            if (now - lastFailureTime_ > timeoutMs_) {
                state_ = HALF_OPEN;
                successCount_ = 0;
            }
        }
        return state_;
    }

    GatewayResponse call(std::function<GatewayResponse()> operation,
                          std::function<GatewayResponse()> fallback) {
        if (getState() == OPEN) {
            return fallback();
        }
        try {
            auto response = operation();
            if (response.statusCode >= 500) {
                recordFailure();
                return fallback();
            }
            recordSuccess();
            return response;
        } catch (...) {
            recordFailure();
            return fallback();
        }
    }

    void recordSuccess() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (state_ == HALF_OPEN) {
            successCount_++;
            if (successCount_ >= successThreshold_) {
                state_ = CLOSED;
                failureCount_ = 0;
                successCount_ = 0;
            }
        } else if (state_ == CLOSED) {
            failureCount_ = 0;
        }
    }

    void recordFailure() {
        std::lock_guard<std::mutex> lock(mtx_);
        lastFailureTime_ = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        failureCount_++;
        if (state_ == CLOSED && failureCount_ >= failureThreshold_) {
            state_ = OPEN;
        } else if (state_ == HALF_OPEN) {
            state_ = OPEN;
        }
    }

    void reset() {
        std::lock_guard<std::mutex> lock(mtx_);
        state_ = CLOSED;
        failureCount_ = 0;
        successCount_ = 0;
    }
};

// ============================================================
// Service Registry
// ============================================================

class ServiceRegistry {
    std::unordered_map<std::string, std::vector<ServiceInstance>> services_;
    mutable std::shared_mutex mtx_;
    std::thread healthCheckThread_;
    bool running_ = true;

    void healthCheckLoop() {
        while (running_) {
            std::this_thread::sleep_for(std::chrono::seconds(10));
            performHealthCheck();
        }
    }

    void performHealthCheck() {
        std::unique_lock lock(mtx_);
        for (auto& [name, instances] : services_) {
            for (auto& inst : instances) {
                // In production: TCP connect or HTTP health endpoint
                inst.healthy = true; // simplified
            }
        }
    }

public:
    ServiceRegistry() {
        healthCheckThread_ = std::thread(&ServiceRegistry::healthCheckLoop, this);
    }

    ~ServiceRegistry() {
        running_ = false;
        healthCheckThread_.join();
    }

    void registerInstance(const ServiceInstance& instance) {
        std::unique_lock lock(mtx_);
        services_[instance.serviceName].push_back(instance);
    }

    void unregister(const std::string& serviceId) {
        std::unique_lock lock(mtx_);
        for (auto& [name, instances] : services_) {
            instances.erase(
                std::remove_if(instances.begin(), instances.end(),
                    [&](const auto& inst) { return inst.id == serviceId; }),
                instances.end());
        }
    }

    std::vector<ServiceInstance> getInstances(const std::string& serviceName) {
        std::shared_lock lock(mtx_);
        auto it = services_.find(serviceName);
        if (it == services_.end()) return {};
        return it->second;
    }
};

// ============================================================
// Aggregator (fan-out / Command)
// ============================================================

class Aggregator {
    using ServiceCall = std::pair<std::string, std::function<GatewayResponse()>>;
public:
    GatewayResponse aggregate(const std::vector<ServiceCall>& calls) {
        std::unordered_map<std::string, GatewayResponse> results;
        std::vector<std::thread> threads;

        for (const auto& [name, call] : calls) {
            threads.emplace_back([&results, name, &call]() {
                results[name] = call();
            });
        }

        for (auto& t : threads) {
            t.join();
        }

        // Merge into single response
        std::ostringstream json;
        json << "{";
        bool first = true;
        for (const auto& [name, response] : results) {
            if (!first) json << ",";
            json << "\"" << name << "\":" << response.body;
            first = false;
        }
        json << "}";
        return GatewayResponse::ok(json.str());
    }
};

// ============================================================
// Router (Proxy)
// ============================================================

class Router {
    std::vector<RouteDefinition> routes_;
    std::unique_ptr<LoadBalancer> lb_;
    CircuitBreaker circuitBreaker_;
    ServiceRegistry* registry_;

public:
    Router(ServiceRegistry* reg, std::unique_ptr<LoadBalancer> lb)
        : registry_(reg), lb_(std::move(lb)) {}

    void addRoute(const RouteDefinition& route) {
        routes_.push_back(route);
    }

    GatewayResponse route(const GatewayRequest& request) {
        RouteDefinition* matched = nullptr;
        for (auto& route : routes_) {
            if (request.path.find(route.pathPrefix) == 0) {
                if (route.methods.empty() ||
                    std::find(route.methods.begin(), route.methods.end(),
                              request.method) != route.methods.end()) {
                    matched = &route;
                    break;
                }
            }
        }
        if (!matched) return GatewayResponse::notFound();

        auto instances = registry_->getInstances(matched->targetService);
        auto endpoint = lb_->selectEndpoint(instances);
        if (!endpoint.has_value()) return GatewayResponse::serviceUnavailable();

        return circuitBreaker_.call(
            [&]() -> GatewayResponse {
                return forwardRequest(endpoint.value(), request);
            },
            [&]() -> GatewayResponse {
                // Fallback: try another instance or return degraded response
                auto fallbackInstances = registry_->getInstances(matched->targetService);
                for (const auto& inst : fallbackInstances) {
                    if (inst.healthy && inst.id != endpoint->id) {
                        return forwardRequest(inst, request);
                    }
                }
                return GatewayResponse::serviceUnavailable();
            }
        );
    }

private:
    GatewayResponse forwardRequest(const ServiceInstance& instance,
                                    const GatewayRequest& request) {
        // In production: actually make HTTP call to backend
        GatewayResponse resp;
        resp.statusCode = 200;
        resp.body = "{\"service\":\"" + instance.serviceName
                  + "\",\"instance\":\"" + instance.id + "\"}";
        resp.headers["X-Backend"] = instance.id;
        resp.headers["X-Backend-Host"] = instance.host + ":" + std::to_string(instance.port);
        return resp;
    }
};

// ============================================================
// API Gateway (Facade)
// ============================================================

class APIGateway {
    MiddlewareChain chain_;
    std::unique_ptr<Router> router_;
    ServiceRegistry registry_;
    Aggregator aggregator_;

public:
    APIGateway() {
        router_ = std::make_unique<Router>(&registry_, std::make_unique<RoundRobinLB>());
    }

    void use(std::unique_ptr<Middleware> middleware) {
        chain_.use(std::move(middleware));
    }

    void addRoute(const RouteDefinition& route) {
        router_->addRoute(route);
    }

    ServiceRegistry* getRegistry() { return &registry_; }

    GatewayResponse handle(const GatewayRequest& request) {
        return chain_.execute(request);
    }

    // The final middleware in the chain calls the router
    class RouteMiddleware : public Middleware {
        Router* router_;
    public:
        explicit RouteMiddleware(Router* r) : router_(r) {}
        GatewayResponse process(const GatewayRequest& request,
                                 std::function<GatewayResponse(const GatewayRequest&)>) override {
            return router_->route(request);
        }
    };
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Domain Types
// ============================================================

class GatewayResponse {
    constructor(statusCode, headers, body, errorMessage = '') {
        this.statusCode = statusCode;
        this.headers = headers || {};
        this.body = body;
        this.errorMessage = errorMessage;
    }

    static ok(body) {
        return new GatewayResponse(200, { 'Content-Type': 'application/json' }, body);
    }

    static error(code, msg) {
        return new GatewayResponse(code, {}, JSON.stringify({ error: msg }), msg);
    }

    static notFound() {
        return GatewayResponse.error(404, 'Not Found');
    }

    static serviceUnavailable() {
        return GatewayResponse.error(503, 'Service Unavailable');
    }
}

// ============================================================
// Middleware (Chain of Responsibility)
// ============================================================

class Middleware {
    process(request, next) { throw new Error('Not implemented'); }
}

class MiddlewareChain {
    constructor() {
        this.middlewares = [];
    }

    use(middleware) {
        this.middlewares.push(middleware);
    }

    execute(request) {
        return this.executeChain(request, 0);
    }

    executeChain(request, index) {
        if (index >= this.middlewares.length) {
            return GatewayResponse.notFound();
        }
        return this.middlewares[index].process(request, (req) => {
            return this.executeChain(req, index + 1);
        });
    }
}

// ============================================================
// Auth Middleware
// ============================================================

class AuthMiddleware extends Middleware {
    constructor(secret) {
        super();
        this.secret = secret;
    }

    validateToken(token) {
        return token && token.startsWith('Bearer ');
    }

    extractUserId(token) {
        return 'user:' + token.substring(7, 17);
    }

    process(request, next) {
        const auth = request.headers['Authorization'];
        if (!auth || !this.validateToken(auth)) {
            return GatewayResponse.error(401, 'Unauthorized: missing or invalid token');
        }
        const enriched = Object.assign({}, request);
        enriched.headers = Object.assign({}, request.headers);
        enriched.headers['X-User-Id'] = this.extractUserId(auth);
        enriched.headers['X-Authenticated'] = 'true';
        return next(enriched);
    }
}

// ============================================================
// Rate Limit Middleware
// ============================================================

class RateLimitMiddleware extends Middleware {
    constructor(maxReqs = 100, windowMs = 60000) {
        super();
        this.maxReqs = maxReqs;
        this.windowMs = windowMs;
        this.counters = new Map();
    }

    allow(key) {
        const now = Date.now();
        if (!this.counters.has(key)) {
            this.counters.set(key, { count: 0, windowStart: now });
        }
        const entry = this.counters.get(key);
        if (now - entry.windowStart > this.windowMs) {
            entry.count = 0;
            entry.windowStart = now;
        }
        entry.count++;
        return entry.count <= this.maxReqs;
    }

    process(request, next) {
        let key = request.clientIp || 'unknown';
        if (request.headers['X-User-Id']) {
            key = request.headers['X-User-Id'];
        }
        if (!this.allow(key)) {
            return GatewayResponse.error(429, 'Rate limit exceeded');
        }
        return next(request);
    }
}

// ============================================================
// Transform Middleware
// ============================================================

class TransformMiddleware extends Middleware {
    constructor(headerRules = {}) {
        super();
        this.headerRules = headerRules;
    }

    process(request, next) {
        const transformed = Object.assign({}, request);
        transformed.headers = Object.assign({}, request.headers);

        for (const [from, to] of Object.entries(this.headerRules)) {
            if (transformed.headers[from]) {
                transformed.headers[to] = transformed.headers[from];
            }
        }
        transformed.headers['X-Gateway-Version'] = '1.0';
        transformed.headers['X-Request-Id'] = String(Date.now()) + String(Math.random());
        return next(transformed);
    }
}

// ============================================================
// Logging Middleware
// ============================================================

class LoggingMiddleware extends Middleware {
    process(request, next) {
        const start = Date.now();
        const response = next(request);
        const latency = Date.now() - start;
        console.log(`[${new Date().toISOString()}] ${request.method} ${request.path} -> ${response.statusCode} (${latency}ms)`);
        return response;
    }
}

// ============================================================
// Load Balancer (Strategy)
// ============================================================

class LoadBalancer {
    selectEndpoint(instances) { throw new Error('Not implemented'); }
}

class RoundRobinLB extends LoadBalancer {
    constructor() {
        super();
        this.counter = 0;
    }

    selectEndpoint(instances) {
        const healthy = instances.filter(i => i.healthy);
        if (healthy.length === 0) return null;
        return healthy[this.counter++ % healthy.length];
    }
}

class LeastConnectionsLB extends LoadBalancer {
    selectEndpoint(instances) {
        let best = null;
        let minConns = Infinity;
        for (const inst of instances) {
            if (!inst.healthy) continue;
            if (inst.activeConnections < minConns) {
                minConns = inst.activeConnections;
                best = inst;
            }
        }
        return best;
    }
}

class WeightedRoundRobinLB extends LoadBalancer {
    constructor(weights = {}) {
        super();
        this.weights = weights;
        this.counter = 0;
    }

    selectEndpoint(instances) {
        const healthy = instances.filter(i => i.healthy);
        if (healthy.length === 0) return null;
        const weighted = [];
        for (const inst of healthy) {
            const w = this.weights[inst.id] || 1;
            for (let i = 0; i < w; i++) weighted.push(inst);
        }
        return weighted[this.counter++ % weighted.length];
    }
}

class ConsistentHashLB extends LoadBalancer {
    constructor() {
        super();
        this.counter = 0;
    }

    selectEndpoint(instances) {
        const healthy = instances.filter(i => i.healthy);
        if (healthy.length === 0) return null;
        return healthy[this.counter++ % healthy.length];
    }
}

// ============================================================
// Circuit Breaker
// ============================================================

const CircuitState = { CLOSED: 'CLOSED', OPEN: 'OPEN', HALF_OPEN: 'HALF_OPEN' };

class CircuitBreaker {
    constructor(failureThreshold = 5, successThreshold = 3, timeoutMs = 30000) {
        this.state = CircuitState.CLOSED;
        this.failureThreshold = failureThreshold;
        this.successThreshold = successThreshold;
        this.timeoutMs = timeoutMs;
        this.failureCount = 0;
        this.successCount = 0;
        this.lastFailureTime = 0;
    }

    getState() {
        if (this.state === CircuitState.OPEN) {
            if (Date.now() - this.lastFailureTime > this.timeoutMs) {
                this.state = CircuitState.HALF_OPEN;
                this.successCount = 0;
            }
        }
        return this.state;
    }

    call(operation, fallback) {
        if (this.getState() === CircuitState.OPEN) {
            return fallback();
        }
        try {
            const response = operation();
            if (response.statusCode >= 500) {
                this.recordFailure();
                return fallback();
            }
            this.recordSuccess();
            return response;
        } catch (e) {
            this.recordFailure();
            return fallback();
        }
    }

    recordSuccess() {
        if (this.state === CircuitState.HALF_OPEN) {
            this.successCount++;
            if (this.successCount >= this.successThreshold) {
                this.state = CircuitState.CLOSED;
                this.failureCount = 0;
                this.successCount = 0;
            }
        } else if (this.state === CircuitState.CLOSED) {
            this.failureCount = 0;
        }
    }

    recordFailure() {
        this.lastFailureTime = Date.now();
        this.failureCount++;
        if (this.state === CircuitState.CLOSED && this.failureCount >= this.failureThreshold) {
            this.state = CircuitState.OPEN;
        } else if (this.state === CircuitState.HALF_OPEN) {
            this.state = CircuitState.OPEN;
        }
    }

    reset() {
        this.state = CircuitState.CLOSED;
        this.failureCount = 0;
        this.successCount = 0;
    }
}

// ============================================================
// Service Registry
// ============================================================

class ServiceRegistry {
    constructor() {
        this.services = {};
    }

    register(instance) {
        if (!this.services[instance.serviceName]) {
            this.services[instance.serviceName] = [];
        }
        this.services[instance.serviceName].push(instance);
    }

    unregister(serviceId) {
        for (const name of Object.keys(this.services)) {
            this.services[name] = this.services[name].filter(i => i.id !== serviceId);
        }
    }

    getInstances(serviceName) {
        return this.services[serviceName] || [];
    }
}

// ============================================================
// Aggregator
// ============================================================

class Aggregator {
    aggregate(serviceCalls) {
        const results = {};
        for (const [name, callFn] of serviceCalls) {
            results[name] = callFn();
        }

        const parts = Object.entries(results).map(([name, resp]) => {
            return `"${name}":${resp.body}`;
        });
        return GatewayResponse.ok(`{${parts.join(',')}}`);
    }
}

// ============================================================
// Router (Proxy)
// ============================================================

class Router {
    constructor(registry, lb) {
        this.routes = [];
        this.registry = registry;
        this.lb = lb;
        this.circuitBreaker = new CircuitBreaker();
    }

    addRoute(route) {
        this.routes.push(route);
    }

    route(request) {
        let matched = null;
        for (const route of this.routes) {
            if (request.path.startsWith(route.pathPrefix)) {
                if (route.methods.length === 0 || route.methods.includes(request.method)) {
                    matched = route;
                    break;
                }
            }
        }
        if (!matched) return GatewayResponse.notFound();

        const instances = this.registry.getInstances(matched.targetService);
        const endpoint = this.lb.selectEndpoint(instances);
        if (!endpoint) return GatewayResponse.serviceUnavailable();

        return this.circuitBreaker.call(
            () => this.forwardRequest(endpoint, request),
            () => {
                const fallbacks = this.registry.getInstances(matched.targetService)
                    .filter(i => i.healthy && i.id !== endpoint.id);
                if (fallbacks.length > 0) {
                    return this.forwardRequest(fallbacks[0], request);
                }
                return GatewayResponse.serviceUnavailable();
            }
        );
    }

    forwardRequest(instance, request) {
        return new GatewayResponse(200,
            {
                'X-Backend': instance.id,
                'X-Backend-Host': `${instance.host}:${instance.port}`
            },
            JSON.stringify({ service: instance.serviceName, instance: instance.id })
        );
    }
}

// ============================================================
// API Gateway (Facade)
// ============================================================

class APIGateway {
    constructor() {
        this.chain = new MiddlewareChain();
        this.registry = new ServiceRegistry();
        this.lb = new RoundRobinLB();
        this.router = new Router(this.registry, this.lb);
        this.aggregator = new Aggregator();

        // RouteMiddleware is the terminal in the chain
        this.routeMw = {
            process: (request, next) => this.router.route(request)
        };
    }

    use(middleware) {
        this.chain.use(middleware);
    }

    addRoute(route) {
        this.router.addRoute(route);
    }

    handle(request) {
        // Append route middleware as final step
        const chain = new MiddlewareChain();
        for (const mw of this.chain.middlewares) {
            chain.use(mw);
        }
        chain.use(this.routeMw);
        return chain.execute(request);
    }
}
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

interface GatewayRequest {
    method: string;
    path: string;
    headers: Record<string, string>;
    body: string;
    clientIp: string;
}

class GatewayResponse {
    constructor(
        public statusCode: number,
        public headers: Record<string, string>,
        public body: string,
        public errorMessage: string = ''
    ) {}

    static ok(body: string): GatewayResponse {
        return new GatewayResponse(200, { 'Content-Type': 'application/json' }, body);
    }

    static error(code: number, msg: string): GatewayResponse {
        return new GatewayResponse(code, {}, JSON.stringify({ error: msg }), msg);
    }

    static notFound(): GatewayResponse {
        return GatewayResponse.error(404, 'Not Found');
    }

    static serviceUnavailable(): GatewayResponse {
        return GatewayResponse.error(503, 'Service Unavailable');
    }
}

interface ServiceInstance {
    id: string;
    serviceName: string;
    host: string;
    port: number;
    healthy: boolean;
    metadata: Record<string, string>;
    activeConnections: number;
}

interface RouteDefinition {
    pathPrefix: string;
    targetService: string;
    methods: string[];
    requiresAuth: boolean;
    headerTransform: Record<string, string>;
}

// ============================================================
// Middleware (Chain of Responsibility)
// ============================================================

type NextHandler = (request: GatewayRequest) => GatewayResponse;

interface Middleware {
    process(request: GatewayRequest, next: NextHandler): GatewayResponse;
}

class MiddlewareChain {
    private middlewares: Middleware[] = [];

    use(middleware: Middleware): void {
        this.middlewares.push(middleware);
    }

    execute(request: GatewayRequest): GatewayResponse {
        return this.executeChain(request, 0);
    }

    private executeChain(request: GatewayRequest, index: number): GatewayResponse {
        if (index >= this.middlewares.length) {
            return GatewayResponse.notFound();
        }
        return this.middlewares[index]!.process(request, (req) => {
            return this.executeChain(req, index + 1);
        });
    }
}

// ============================================================
// Auth Middleware
// ============================================================

class AuthMiddleware implements Middleware {
    constructor(private secret: string) {}

    private validateToken(token: string): boolean {
        return token && token.startsWith('Bearer ');
    }

    private extractUserId(token: string): string {
        return 'user:' + token.substring(7, 17);
    }

    process(request: GatewayRequest, next: NextHandler): GatewayResponse {
        const auth = request.headers['Authorization'];
        if (!auth || !this.validateToken(auth)) {
            return GatewayResponse.error(401, 'Unauthorized: missing or invalid token');
        }
        const enriched: GatewayRequest = {
            ...request,
            headers: {
                ...request.headers,
                'X-User-Id': this.extractUserId(auth),
                'X-Authenticated': 'true',
            },
        };
        return next(enriched);
    }
}

// ============================================================
// Rate Limit Middleware
// ============================================================

class RateLimitMiddleware implements Middleware {
    private counters = new Map<string, { count: number; windowStart: number }>();

    constructor(
        private maxReqs: number = 100,
        private windowMs: number = 60000
    ) {}

    private allow(key: string): boolean {
        const now = Date.now();
        if (!this.counters.has(key)) {
            this.counters.set(key, { count: 0, windowStart: now });
        }
        const entry = this.counters.get(key)!;
        if (now - entry.windowStart > this.windowMs) {
            entry.count = 0;
            entry.windowStart = now;
        }
        entry.count++;
        return entry.count <= this.maxReqs;
    }

    process(request: GatewayRequest, next: NextHandler): GatewayResponse {
        let key = request.clientIp || 'unknown';
        if (request.headers['X-User-Id']) {
            key = request.headers['X-User-Id'];
        }
        if (!this.allow(key)) {
            return GatewayResponse.error(429, 'Rate limit exceeded');
        }
        return next(request);
    }
}

// ============================================================
// Transform Middleware
// ============================================================

class TransformMiddleware implements Middleware {
    constructor(private headerRules: Record<string, string> = {}) {}

    process(request: GatewayRequest, next: NextHandler): GatewayResponse {
        const transformed: GatewayRequest = {
            ...request,
            headers: { ...request.headers },
        };

        for (const [from, to] of Object.entries(this.headerRules)) {
            if (transformed.headers[from]) {
                transformed.headers[to] = transformed.headers[from]!;
            }
        }
        transformed.headers['X-Gateway-Version'] = '1.0';
        transformed.headers['X-Request-Id'] = String(Date.now()) + String(Math.random());
        return next(transformed);
    }
}

// ============================================================
// Logging Middleware
// ============================================================

class LoggingMiddleware implements Middleware {
    process(request: GatewayRequest, next: NextHandler): GatewayResponse {
        const start = Date.now();
        const response = next(request);
        const latency = Date.now() - start;
        console.log(`[${new Date().toISOString()}] ${request.method} ${request.path} -> ${response.statusCode} (${latency}ms)`);
        return response;
    }
}

// ============================================================
// Load Balancer (Strategy)
// ============================================================

interface LoadBalancer {
    selectEndpoint(instances: ServiceInstance[]): ServiceInstance | null;
}

class RoundRobinLB implements LoadBalancer {
    private counter = 0;

    selectEndpoint(instances: ServiceInstance[]): ServiceInstance | null {
        const healthy = instances.filter(i => i.healthy);
        if (healthy.length === 0) return null;
        return healthy[this.counter++ % healthy.length]!;
    }
}

class LeastConnectionsLB implements LoadBalancer {
    selectEndpoint(instances: ServiceInstance[]): ServiceInstance | null {
        let best: ServiceInstance | null = null;
        let minConns = Infinity;
        for (const inst of instances) {
            if (!inst.healthy) continue;
            if (inst.activeConnections < minConns) {
                minConns = inst.activeConnections;
                best = inst;
            }
        }
        return best;
    }
}

class WeightedRoundRobinLB implements LoadBalancer {
    private counter = 0;

    constructor(private weights: Record<string, number> = {}) {}

    selectEndpoint(instances: ServiceInstance[]): ServiceInstance | null {
        const healthy = instances.filter(i => i.healthy);
        if (healthy.length === 0) return null;
        const weighted: ServiceInstance[] = [];
        for (const inst of healthy) {
            const w = this.weights[inst.id] || 1;
            for (let i = 0; i < w; i++) weighted.push(inst);
        }
        return weighted[this.counter++ % weighted.length]!;
    }
}

// ============================================================
// Circuit Breaker
// ============================================================

enum CircuitState { CLOSED, OPEN, HALF_OPEN }

class CircuitBreaker {
    private state: CircuitState = CircuitState.CLOSED;
    private failureCount = 0;
    private successCount = 0;
    private lastFailureTime = 0;

    constructor(
        private failureThreshold: number = 5,
        private successThreshold: number = 3,
        private timeoutMs: number = 30000
    ) {}

    getState(): CircuitState {
        if (this.state === CircuitState.OPEN) {
            if (Date.now() - this.lastFailureTime > this.timeoutMs) {
                this.state = CircuitState.HALF_OPEN;
                this.successCount = 0;
            }
        }
        return this.state;
    }

    call(operation: () => GatewayResponse, fallback: () => GatewayResponse): GatewayResponse {
        if (this.getState() === CircuitState.OPEN) {
            return fallback();
        }
        try {
            const response = operation();
            if (response.statusCode >= 500) {
                this.recordFailure();
                return fallback();
            }
            this.recordSuccess();
            return response;
        } catch {
            this.recordFailure();
            return fallback();
        }
    }

    recordSuccess(): void {
        if (this.state === CircuitState.HALF_OPEN) {
            this.successCount++;
            if (this.successCount >= this.successThreshold) {
                this.state = CircuitState.CLOSED;
                this.failureCount = 0;
                this.successCount = 0;
            }
        } else if (this.state === CircuitState.CLOSED) {
            this.failureCount = 0;
        }
    }

    recordFailure(): void {
        this.lastFailureTime = Date.now();
        this.failureCount++;
        if (this.state === CircuitState.CLOSED && this.failureCount >= this.failureThreshold) {
            this.state = CircuitState.OPEN;
        } else if (this.state === CircuitState.HALF_OPEN) {
            this.state = CircuitState.OPEN;
        }
    }

    reset(): void {
        this.state = CircuitState.CLOSED;
        this.failureCount = 0;
        this.successCount = 0;
    }
}

// ============================================================
// Service Registry
// ============================================================

class ServiceRegistry {
    private services: Record<string, ServiceInstance[]> = {};

    register(instance: ServiceInstance): void {
        if (!this.services[instance.serviceName]) {
            this.services[instance.serviceName] = [];
        }
        this.services[instance.serviceName]!.push(instance);
    }

    unregister(serviceId: string): void {
        for (const name of Object.keys(this.services)) {
            this.services[name] = this.services[name]!.filter(i => i.id !== serviceId);
        }
    }

    getInstances(serviceName: string): ServiceInstance[] {
        return this.services[serviceName] || [];
    }
}

// ============================================================
// Aggregator
// ============================================================

class Aggregator {
    aggregate(serviceCalls: [string, () => GatewayResponse][]): GatewayResponse {
        const results: Record<string, GatewayResponse> = {};
        for (const [name, callFn] of serviceCalls) {
            results[name] = callFn();
        }

        const parts = Object.entries(results).map(([name, resp]) => {
            return `"${name}":${resp.body}`;
        });
        return GatewayResponse.ok(`{${parts.join(',')}}`);
    }
}

// ============================================================
// Router (Proxy)
// ============================================================

class Router {
    private routes: RouteDefinition[] = [];
    private circuitBreaker = new CircuitBreaker();

    constructor(
        private registry: ServiceRegistry,
        private lb: LoadBalancer
    ) {}

    addRoute(route: RouteDefinition): void {
        this.routes.push(route);
    }

    route(request: GatewayRequest): GatewayResponse {
        const matched = this.routes.find(route =>
            request.path.startsWith(route.pathPrefix) &&
            (route.methods.length === 0 || route.methods.includes(request.method))
        );
        if (!matched) return GatewayResponse.notFound();

        const instances = this.registry.getInstances(matched.targetService);
        const endpoint = this.lb.selectEndpoint(instances);
        if (!endpoint) return GatewayResponse.serviceUnavailable();

        return this.circuitBreaker.call(
            () => this.forwardRequest(endpoint, request),
            () => {
                const fallbacks = this.registry.getInstances(matched.targetService)
                    .filter(i => i.healthy && i.id !== endpoint!.id);
                if (fallbacks.length > 0) {
                    return this.forwardRequest(fallbacks[0]!, request);
                }
                return GatewayResponse.serviceUnavailable();
            }
        );
    }

    private forwardRequest(instance: ServiceInstance, request: GatewayRequest): GatewayResponse {
        return new GatewayResponse(
            200,
            {
                'X-Backend': instance.id,
                'X-Backend-Host': `${instance.host}:${instance.port}`,
            },
            JSON.stringify({ service: instance.serviceName, instance: instance.id })
        );
    }
}

// ============================================================
// API Gateway (Facade)
// ============================================================

class APIGateway {
    private chain: MiddlewareChain = new MiddlewareChain();
    private registry: ServiceRegistry = new ServiceRegistry();
    private lb: LoadBalancer = new RoundRobinLB();
    private router: Router;
    private aggregator: Aggregator = new Aggregator();

    constructor() {
        this.router = new Router(this.registry, this.lb);
    }

    use(middleware: Middleware): void {
        this.chain.use(middleware);
    }

    addRoute(route: RouteDefinition): void {
        this.router.addRoute(route);
    }

    getRegistry(): ServiceRegistry { return this.registry; }

    handle(request: GatewayRequest): GatewayResponse {
        // Append route middleware as the terminal handler
        const chain = new MiddlewareChain();
        for (const mw of (this.chain as any).middlewares) {
            chain.use(mw);
        }
        chain.use({ process: (req, _next) => this.router.route(req) });
        return chain.execute(request);
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant GW as APIGateway
    participant Chain as MiddlewareChain
    participant Auth as AuthMiddleware
    participant Rate as RateLimitMiddleware
    participant Log as LoggingMiddleware
    participant Router
    participant CB as CircuitBreaker
    participant LB as LoadBalancer
    participant Registry as ServiceRegistry
    participant Backend as UserService

    Client->>GW: GET /users/42
    GW->>Chain: execute(request)

    Chain->>Auth: process(request, next)
    Auth->>Auth: validateToken("Bearer eyJ...")
    Auth->>Auth: extractUserId()
    Auth->>Chain: next(enriched request)

    Chain->>Rate: process(enriched, next)
    Rate->>Rate: allow("user:42") → true
    Rate->>Chain: next(request)

    Chain->>Log: process(request, next)
    Log->>Chain: next(request)

    Chain->>Router: route(request)
    Router->>Router: match /users/* → UserService
    Router->>CB: call(forward, fallback)

    CB->>CB: state = CLOSED
    CB->>LB: selectEndpoint(instances)
    LB->>Registry: getInstances("user-service")
    Registry-->>LB: [inst1, inst2, inst3]
    LB->>LB: round-robin → inst2
    LB-->>CB: inst2(host="10.0.0.2", port=8080)

    CB->>Backend: forwardRequest(inst2, request)
    Backend-->>CB: 200 OK {"id":42,"name":"Alice"}
    CB->>CB: recordSuccess()
    CB-->>Router: GatewayResponse(200, ...)

    Router-->>Chain: 200 + body
    Chain-->>GW: response
    GW-->>Client: 200 OK + X-Request-Id + body

    Note over Client,Backend: --- Circuit Breaker Opens ---
    Client->>GW: GET /users/43
    GW->>Router: route(request)
    Router->>CB: call(forward, fallback)
    CB->>Backend: forwardRequest → timeout
    CB->>CB: recordFailure() [failureCount=5]
    CB->>CB: state → OPEN
    CB->>CB: call() → fallback()
    CB-->>Router: GatewayResponse(503, ...)
    Router-->>Client: 503 Service Unavailable
```

## Extensibility

1. **New middleware** — Implement `Middleware` for CORS, request validation, response caching, compression (gzip/brotli), or IP allow/deny lists.

2. **New load-balancing strategies** — Implement `LoadBalancer` for random, geographic affinity, or adaptive (dynamic weights based on response latency).

3. **Dynamic route configuration** — Store `RouteDefinition` in a config service (etcd/Consul) and hot-reload via a watcher thread.

4. **Protocol translation** — Extend `Router.forwardRequest` to translate HTTP ↔ gRPC ↔ WebSocket ↔ GraphQL.

5. **Canary deployments** — Add `RouteDefinition.weight` and `RouteDefinition.metadata[canary]` for percentage-based traffic splitting.

6. **Global rate limiting** — Replace `RateLimitMiddleware` with a distributed variant using Redis or the `RateLimiter` from File 1.

7. **Request replay / shadow traffic** — Add a `ShadowMiddleware` that duplicates requests to a shadow environment for testing.

8. **GraphQL federation** — Add a `GraphQLMiddleware` that aggregates multiple GraphQL services into a single endpoint using schema stitching.

9. **Service mesh integration** — Wire `ServiceRegistry` with Kubernetes API or Consul for automatic service discovery and health checks.

10. **API versioning** — Extend `RouteDefinition` with version ranges; `Router` selects the correct backend version based on `Accept-Version` or path prefix.
