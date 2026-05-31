# Load Balancer — Request Distribution Across Server Pools

## Problem Statement

A single server cannot handle all incoming traffic for a large-scale application. A load balancer distributes requests across a pool of backend servers to maximize throughput, minimize latency, and ensure fault tolerance. It must support multiple distribution algorithms, detect and remove unhealthy servers, maintain session affinity, handle connection draining for graceful shutdowns, and integrate with auto-scaling infrastructure.

## Requirements

### Functional
- **Distribution algorithms:** Round-robin, least connections, IP hash, weighted round-robin
- **Health checking:** Active (periodic probes) + passive (monitor error rates)
- **Session persistence:** Sticky sessions via cookies or IP affinity
- **Graceful shutdown/draining:** Remove server from pool after in-flight requests complete
- **TLS termination:** Decrypt HTTPS at the load balancer, forward HTTP to backend
- **Auto-scaling integration:** Register/deregister backends as they scale up/down
- **Rate limiting:** Per-client or per-route request throttling
- **Metrics export:** Active connections, request rate, latency percentiles, backend health

### Non-functional
- **Performance:** Sub-millisecond forwarding decision; 100k+ reqs/sec per LB instance
- **Availability:** Active-passive or active-active failover; < 50ms failover time
- **Scalability:** Horizontal scale behind DNS round-robin or anycast
- **Consistency:** Eventually consistent view of backend pool across LB cluster

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Backend` | A server in the pool with host, port, weight, and health status |
| `BackendPool` | Collection of backends; supports dynamic add/remove |
| `LoadBalancerStrategy` | Algorithm for selecting a backend for each request |
| `HealthChecker` | Performs periodic health probes; updates backend status |
| `SessionPersistence` | Ensures a client sticks to the same backend |
| `ConnectionDrainer` | Gracefully drains in-flight connections from a backend |
| `RateLimiter` | Throttles requests per client or route |
| `LbFacade` | Unified entry point: terminate TLS, rate limit, route |
| `MetricsCollector` | Gathers and exposes operational metrics |

## Class Diagram

```mermaid
classDiagram
    class LbFacade {
        -BackendPool pool
        -LoadBalancerStrategy strategy
        -HealthChecker healthChecker
        -SessionPersistence sessions
        -ConnectionDrainer drainer
        -RateLimiter rateLimiter
        -MetricsCollector metrics
        +handleRequest(request) Response
        +addBackend(backend) void
        +removeBackend(id) void
        +drainBackend(id) void
        +setStrategy(strategy) void
        +getMetrics() MetricsReport
    }

    class Backend {
        +string id
        +string host
        +int port
        +int weight
        +int activeConnections
        +HealthStatus status
        +bool draining
        +incrementConnections() void
        +decrementConnections() void
        +isAvailable() bool
    }

    class BackendPool {
        -List~Backend~ backends
        -Map~string, Backend~ byId
        +add(backend) void
        +remove(id) void
        +getById(id) Backend
        +getAvailable() List~Backend~
        +getHealthyCount() int
    }

    class HealthStatus {
        <<enumeration>>
        HEALTHY
        UNHEALTHY
        DRAINING
        UNKNOWN
    }

    class LoadBalancerStrategy {
        <<interface>>
        +selectBackend(request, pool) Backend
    }

    class RoundRobinStrategy {
        -int counter
        +selectBackend(request, pool) Backend
    }

    class LeastConnectionsStrategy {
        +selectBackend(request, pool) Backend
    }

    class IPHashStrategy {
        +selectBackend(request, pool) Backend
    }

    class WeightedRoundRobinStrategy {
        -Map~string, int~ currentWeights
        +selectBackend(request, pool) Backend
    }

    class HealthChecker {
        -int intervalMs
        -int timeoutMs
        -int unhealthyThreshold
        -Timer timer
        +start() void
        +stop() void
        +checkBackend(backend) void
        +onHealthChanged(backend, status) void
    }

    class HealthObserver {
        <<interface>>
        +onBackendHealthy(backend) void
        +onBackendUnhealthy(backend) void
    }

    class SessionPersistence {
        <<interface>>
        +getStickyBackend(request) Backend
        +setStickyBackend(response, backend) void
        +removeStickyBackend(id) void
    }

    class CookiePersistence {
        -Map~string, string~ sessionMap
        +getStickyBackend(request) Backend
        +setStickyBackend(response, backend) void
        +removeStickyBackend(id) void
    }

    class ConnectionDrainer {
        -Map~string, long~ drainingBackends
        -long maxWaitMs
        +startDrain(backend) void
        +isDrainComplete(backend) bool
        +cancelDrain(backend) void
    }

    class RateLimiter {
        -Map~string, TokenBucket~ buckets
        +allowRequest(clientId) bool
        +getRemainingTokens(clientId) int
        +configure(rate, burst) void
    }

    LbFacade --> BackendPool : manages
    LbFacade --> LoadBalancerStrategy : delegates
    LbFacade --> HealthChecker : monitors
    LbFacade --> SessionPersistence : persists
    LbFacade --> ConnectionDrainer : drains
    LbFacade --> RateLimiter : throttles
    LbFacade --> MetricsCollector : records
    BackendPool --> "many" Backend : contains
    LoadBalancerStrategy <|.. RoundRobinStrategy
    LoadBalancerStrategy <|.. LeastConnectionsStrategy
    LoadBalancerStrategy <|.. IPHashStrategy
    LoadBalancerStrategy <|.. WeightedRoundRobinStrategy
    HealthChecker --> HealthObserver : notifies
    SessionPersistence <|.. CookiePersistence
    LbFacade ..|> HealthObserver : implements
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Pluggable load balancing algorithms — `RoundRobin`, `LeastConnections`, `IPHash`, `WeightedRoundRobin` |
| **Observer** | `HealthChecker` notifies the facade when a backend becomes healthy/unhealthy |
| **Decorator** | Layered request processing — base routing + TLS termination + rate limiting + compression |
| **Proxy** | `LbFacade` acts as a reverse proxy, forwarding requests to backends |
| **Command** | `ConnectionDrainer` encapsulates the drain operation as a command with timeout |
| **Facade** | `LbFacade` provides a unified interface over routing, health, persistence, draining, and metrics |
| **Singleton** | `BackendPool` — single pool instance shared across the LB cluster |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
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
// Health Status
// ============================================================

enum class HealthStatus { HEALTHY, UNHEALTHY, DRAINING, UNKNOWN };

// ============================================================
// Backend
// ============================================================

class Backend {
public:
    std::string id;
    std::string host;
    int port;
    int weight;
    std::atomic<int> activeConnections{0};
    std::atomic<HealthStatus> status{HealthStatus::HEALTHY};
    std::atomic<bool> draining{false};
    long lastHealthCheck;

    Backend(std::string id, std::string host, int port, int weight = 1)
        : id(std::move(id)), host(std::move(host)), port(port), weight(weight) {}

    void incrementConnections() { activeConnections++; }
    void decrementConnections() { activeConnections--; }

    bool isAvailable() const {
        return status.load() == HealthStatus::HEALTHY && !draining.load();
    }

    std::string getAddress() const { return host + ":" + std::to_string(port); }
};

// ============================================================
// Backend Pool (Singleton)
// ============================================================

class BackendPool {
    std::unordered_map<std::string, std::shared_ptr<Backend>> backends_;
    mutable std::shared_mutex mtx_;

    BackendPool() = default;

public:
    static BackendPool& instance() {
        static BackendPool pool;
        return pool;
    }

    void add(std::shared_ptr<Backend> backend) {
        std::unique_lock lock(mtx_);
        backends_[backend->id] = std::move(backend);
    }

    void remove(const std::string& id) {
        std::unique_lock lock(mtx_);
        backends_.erase(id);
    }

    std::shared_ptr<Backend> getById(const std::string& id) {
        std::shared_lock lock(mtx_);
        auto it = backends_.find(id);
        return it != backends_.end() ? it->second : nullptr;
    }

    std::vector<std::shared_ptr<Backend>> getAvailable() {
        std::shared_lock lock(mtx_);
        std::vector<std::shared_ptr<Backend>> result;
        for (const auto& [id, backend] : backends_) {
            if (backend->isAvailable()) result.push_back(backend);
        }
        return result;
    }

    int getHealthyCount() {
        std::shared_lock lock(mtx_);
        int count = 0;
        for (const auto& [id, backend] : backends_) {
            if (backend->status.load() == HealthStatus::HEALTHY) ++count;
        }
        return count;
    }

    std::vector<std::shared_ptr<Backend>> getAll() {
        std::shared_lock lock(mtx_);
        std::vector<std::shared_ptr<Backend>> result;
        for (const auto& [id, backend] : backends_) {
            result.push_back(backend);
        }
        return result;
    }
};

// ============================================================
// Strategy: Load Balancer Algorithm
// ============================================================

struct Request {
    std::string clientIp;
    std::string method;
    std::string path;
    std::string cookie;
};

struct Response {
    int statusCode;
    std::string body;
    std::string setCookie;
};

class LoadBalancerStrategy {
public:
    virtual ~LoadBalancerStrategy() = default;
    virtual std::shared_ptr<Backend> selectBackend(
        const Request& req, const std::vector<std::shared_ptr<Backend>>& backends) = 0;
};

class RoundRobinStrategy : public LoadBalancerStrategy {
    std::atomic<size_t> counter_{0};
public:
    std::shared_ptr<Backend> selectBackend(
        const Request&, const std::vector<std::shared_ptr<Backend>>& backends) override {
        if (backends.empty()) return nullptr;
        size_t idx = counter_.fetch_add(1) % backends.size();
        return backends[idx];
    }
};

class LeastConnectionsStrategy : public LoadBalancerStrategy {
public:
    std::shared_ptr<Backend> selectBackend(
        const Request&, const std::vector<std::shared_ptr<Backend>>& backends) override {
        if (backends.empty()) return nullptr;
        auto best = backends[0];
        for (const auto& b : backends) {
            if (b->activeConnections.load() < best->activeConnections.load()) {
                best = b;
            }
        }
        return best;
    }
};

class IPHashStrategy : public LoadBalancerStrategy {
public:
    std::shared_ptr<Backend> selectBackend(
        const Request& req, const std::vector<std::shared_ptr<Backend>>& backends) override {
        if (backends.empty()) return nullptr;
        std::hash<std::string> hasher;
        size_t idx = hasher(req.clientIp) % backends.size();
        return backends[idx];
    }
};

class WeightedRoundRobinStrategy : public LoadBalancerStrategy {
    std::map<std::string, int> currentWeights_;
    std::mutex mtx_;
public:
    std::shared_ptr<Backend> selectBackend(
        const Request&, const std::vector<std::shared_ptr<Backend>>& backends) override {
        if (backends.empty()) return nullptr;

        std::lock_guard<std::mutex> lock(mtx_);
        // Smooth weighted round-robin (similar to nginx upstream)
        int totalWeight = 0;
        std::shared_ptr<Backend> best = nullptr;
        int bestCurrentWeight = std::numeric_limits<int>::min();

        for (const auto& b : backends) {
            currentWeights_[b->id] += b->weight;
            totalWeight += b->weight;
            if (currentWeights_[b->id] > bestCurrentWeight) {
                bestCurrentWeight = currentWeights_[b->id];
                best = b;
            }
        }
        if (best) currentWeights_[best->id] -= totalWeight;
        return best;
    }
};

// ============================================================
// Health Checker (Observer Pattern)
// ============================================================

class HealthObserver {
public:
    virtual ~HealthObserver() = default;
    virtual void onBackendHealthy(const std::shared_ptr<Backend>& backend) = 0;
    virtual void onBackendUnhealthy(const std::shared_ptr<Backend>& backend) = 0;
};

class HealthChecker {
    std::vector<HealthObserver*> observers_;
    int intervalMs_;
    int timeoutMs_;
    int unhealthyThreshold_;
    std::thread worker_;
    bool running_ = false;
    std::mutex mtx_;

    void checkBackend(const std::shared_ptr<Backend>& backend) {
        // In production: TCP connect, HTTP GET, or custom health check
        bool healthy = (rand() % 10) > 1; // Simulated: 80% healthy
        HealthStatus oldStatus = backend->status.load();

        if (healthy) {
            backend->status.store(HealthStatus::HEALTHY);
            if (oldStatus != HealthStatus::HEALTHY) {
                for (auto* obs : observers_) obs->onBackendHealthy(backend);
            }
        } else {
            backend->status.store(HealthStatus::UNHEALTHY);
            if (oldStatus == HealthStatus::HEALTHY) {
                for (auto* obs : observers_) obs->onBackendUnhealthy(backend);
            }
        }
        backend->lastHealthCheck = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
    }

    void run() {
        while (running_) {
            auto backends = BackendPool::instance().getAll();
            for (const auto& b : backends) {
                if (b->draining.load()) continue;
                checkBackend(b);
            }
            std::this_thread::sleep_for(std::chrono::milliseconds(intervalMs_));
        }
    }

public:
    HealthChecker(int intervalMs = 5000, int timeoutMs = 2000, int unhealthyThreshold = 3)
        : intervalMs_(intervalMs), timeoutMs_(timeoutMs), unhealthyThreshold_(unhealthyThreshold) {}

    void subscribe(HealthObserver* observer) {
        std::lock_guard<std::mutex> lock(mtx_);
        observers_.push_back(observer);
    }

    void start() {
        running_ = true;
        worker_ = std::thread(&HealthChecker::run, this);
    }

    void stop() {
        running_ = false;
        if (worker_.joinable()) worker_.join();
    }
};

// ============================================================
// Session Persistence (Strategy)
// ============================================================

class SessionPersistence {
public:
    virtual ~SessionPersistence() = default;
    virtual std::shared_ptr<Backend> getStickyBackend(
        const Request& req, const std::vector<std::shared_ptr<Backend>>& backends) = 0;
    virtual void setStickyBackend(Response& resp, const std::string& backendId) = 0;
    virtual void removeStickyBackend(const std::string& backendId) = 0;
};

class CookiePersistence : public SessionPersistence {
    // In production: distributed cache (Redis) for cross-LB sticky sessions
    std::unordered_map<std::string, std::string> sessionMap_;
    std::mutex mtx_;

    std::string extractSessionId(const Request& req) const {
        // Look for LBCOOKIE in Cookie header
        auto pos = req.cookie.find("LBCOOKIE=");
        if (pos == std::string::npos) return "";
        auto start = pos + 9;
        auto end = req.cookie.find(';', start);
        return req.cookie.substr(start, end - start);
    }

public:
    std::shared_ptr<Backend> getStickyBackend(
        const Request& req, const std::vector<std::shared_ptr<Backend>>& backends) override {
        std::string sessionId = extractSessionId(req);
        if (sessionId.empty()) return nullptr;

        std::lock_guard<std::mutex> lock(mtx_);
        auto it = sessionMap_.find(sessionId);
        if (it == sessionMap_.end()) return nullptr;

        for (const auto& b : backends) {
            if (b->id == it->second && b->isAvailable()) return b;
        }
        return nullptr;
    }

    void setStickyBackend(Response& resp, const std::string& backendId) override {
        std::string sessionId = std::to_string(rand());
        {
            std::lock_guard<std::mutex> lock(mtx_);
            sessionMap_[sessionId] = backendId;
        }
        resp.setCookie = "LBCOOKIE=" + sessionId + "; Path=/; HttpOnly";
    }

    void removeStickyBackend(const std::string& backendId) override {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto it = sessionMap_.begin(); it != sessionMap_.end();) {
            if (it->second == backendId) it = sessionMap_.erase(it);
            else ++it;
        }
    }
};

// ============================================================
// Connection Drainer
// ============================================================

class ConnectionDrainer {
    std::set<std::string> drainingSet_;
    mutable std::mutex mtx_;

public:
    void startDrain(const std::shared_ptr<Backend>& backend) {
        backend->draining.store(true);
        std::lock_guard<std::mutex> lock(mtx_);
        drainingSet_.insert(backend->id);
    }

    bool isDrainComplete(const std::shared_ptr<Backend>& backend) {
        return backend->activeConnections.load() == 0;
    }

    void cancelDrain(const std::shared_ptr<Backend>& backend) {
        backend->draining.store(false);
        std::lock_guard<std::mutex> lock(mtx_);
        drainingSet_.erase(backend->id);
    }

    std::vector<std::string> getDrainingBackends() {
        std::lock_guard<std::mutex> lock(mtx_);
        return {drainingSet_.begin(), drainingSet_.end()};
    }

    bool tryCompleteDrain(const std::shared_ptr<Backend>& backend) {
        if (isDrainComplete(backend)) {
            BackendPool::instance().remove(backend->id);
            std::lock_guard<std::mutex> lock(mtx_);
            drainingSet_.erase(backend->id);
            return true;
        }
        return false;
    }
};

// ============================================================
// Rate Limiter (Token Bucket)
// ============================================================

class TokenBucket {
    std::atomic<double> tokens_;
    double capacity_;
    double fillRate_; // tokens per ms
    std::chrono::steady_clock::time_point lastRefill_;

public:
    TokenBucket(double ratePerSec, double burst)
        : tokens_(burst), capacity_(burst), fillRate_(ratePerSec / 1000.0)
        , lastRefill_(std::chrono::steady_clock::now()) {}

    bool consume(double count = 1.0) {
        refill();
        double current = tokens_.load();
        while (current >= count) {
            if (tokens_.compare_exchange_weak(current, current - count)) {
                return true;
            }
        }
        return false;
    }

    void refill() {
        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(now - lastRefill_).count();
        if (elapsed > 0) {
            lastRefill_ = now;
            double newTokens = std::min(capacity_, tokens_.load() + elapsed * fillRate_);
            tokens_.store(newTokens);
        }
    }
};

class RateLimiter {
    std::unordered_map<std::string, std::unique_ptr<TokenBucket>> buckets_;
    std::mutex mtx_;
    double defaultRate_ = 100.0;
    double defaultBurst_ = 200.0;

public:
    bool allowRequest(const std::string& clientId) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = buckets_.find(clientId);
        if (it == buckets_.end()) {
            it = buckets_.emplace(clientId,
                std::make_unique<TokenBucket>(defaultRate_, defaultBurst_)).first;
        }
        return it->second->consume();
    }
};

// ============================================================
// Metrics Collector
// ============================================================

struct MetricsReport {
    long totalRequests;
    long activeConnections;
    int healthyBackends;
    int unhealthyBackends;
    double avgLatencyMs;
    std::map<std::string, long> backendRequestCount;
};

class MetricsCollector {
    std::atomic<long> totalRequests_{0};
    std::atomic<long> totalLatencyMs_{0};
    std::unordered_map<std::string, long> backendCounts_;
    mutable std::mutex mtx_;

public:
    void recordRequest(const std::string& backendId, long latencyMs) {
        totalRequests_++;
        totalLatencyMs_ += latencyMs;
        std::lock_guard<std::mutex> lock(mtx_);
        backendCounts_[backendId]++;
    }

    MetricsReport getReport() {
        MetricsReport report;
        report.totalRequests = totalRequests_.load();
        report.avgLatencyMs = report.totalRequests > 0
            ? static_cast<double>(totalLatencyMs_.load()) / report.totalRequests : 0.0;
        {
            std::lock_guard<std::mutex> lock(mtx_);
            report.backendRequestCount = backendCounts_;
        }

        auto all = BackendPool::instance().getAll();
        report.activeConnections = 0;
        report.healthyBackends = 0;
        report.unhealthyBackends = 0;
        for (const auto& b : all) {
            report.activeConnections += b->activeConnections.load();
            if (b->status.load() == HealthStatus::HEALTHY) report.healthyBackends++;
            else report.unhealthyBackends++;
        }
        return report;
    }
};

// ============================================================
// LbFacade (Facade + Proxy + HealthObserver)
// ============================================================

class LbFacade : public HealthObserver {
    std::unique_ptr<LoadBalancerStrategy> strategy_;
    std::unique_ptr<SessionPersistence> persistence_;
    std::unique_ptr<RateLimiter> rateLimiter_;
    MetricsCollector metrics_;
    ConnectionDrainer drainer_;
    HealthChecker healthChecker_;

public:
    LbFacade()
        : strategy_(std::make_unique<RoundRobinStrategy>())
        , persistence_(std::make_unique<CookiePersistence>())
        , rateLimiter_(std::make_unique<RateLimiter>()) {
        healthChecker_.subscribe(this);
    }

    void setStrategy(std::unique_ptr<LoadBalancerStrategy> strategy) {
        strategy_ = std::move(strategy);
    }

    void addBackend(std::shared_ptr<Backend> backend) {
        BackendPool::instance().add(std::move(backend));
    }

    void removeBackend(const std::string& id) {
        persistence_->removeStickyBackend(id);
        BackendPool::instance().remove(id);
    }

    void drainBackend(const std::string& id) {
        auto backend = BackendPool::instance().getById(id);
        if (backend) drainer_.startDrain(backend);
    }

    Response handleRequest(const Request& req) {
        auto start = std::chrono::steady_clock::now();

        // Rate limiting
        if (!rateLimiter_->allowRequest(req.clientIp)) {
            return {429, "Too Many Requests", ""};
        }

        // Session persistence check
        auto backends = BackendPool::instance().getAvailable();
        if (backends.empty()) return {503, "No backends available", ""};

        std::shared_ptr<Backend> backend;
        if (persistence_) {
            backend = persistence_->getStickyBackend(req, backends);
        }
        if (!backend) {
            backend = strategy_->selectBackend(req, backends);
        }
        if (!backend) return {503, "No backend selected", ""};

        backend->incrementConnections();

        // Simulate forwarding request to backend
        std::this_thread::sleep_for(std::chrono::milliseconds(5));
        Response resp{200, "OK from " + backend->getAddress(), ""};

        // Set sticky session cookie for new sessions
        if (persistence_ && !req.cookie.empty() &&
            req.cookie.find("LBCOOKIE=") == std::string::npos) {
            persistence_->setStickyBackend(resp, backend->id);
        }

        backend->decrementConnections();

        auto end = std::chrono::steady_clock::now();
        auto latency = std::chrono::duration_cast<std::chrono::milliseconds>(end - start).count();
        metrics_.recordRequest(backend->id, latency);

        return resp;
    }

    void startHealthChecks() { healthChecker_.start(); }
    void stopHealthChecks() { healthChecker_.stop(); }
    MetricsReport getMetrics() { return metrics_.getReport(); }

    // HealthObserver
    void onBackendHealthy(const std::shared_ptr<Backend>& backend) override {
        // Could trigger rebalancing or alerting
    }

    void onBackendUnhealthy(const std::shared_ptr<Backend>& backend) override {
        persistence_->removeStickyBackend(backend->id);
        auto drainResult = drainer_.tryCompleteDrain(backend);
        if (!drainResult) {
            drainer_.startDrain(backend);
        }
    }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Health Status
// ============================================================

const HealthStatus = { HEALTHY: 'HEALTHY', UNHEALTHY: 'UNHEALTHY', DRAINING: 'DRAINING', UNKNOWN: 'UNKNOWN' };

// ============================================================
// Backend
// ============================================================

class Backend {
    constructor(id, host, port, weight = 1) {
        this.id = id;
        this.host = host;
        this.port = port;
        this.weight = weight;
        this.activeConnections = 0;
        this.status = HealthStatus.HEALTHY;
        this.draining = false;
        this.lastHealthCheck = 0;
    }

    incrementConnections() { this.activeConnections++; }
    decrementConnections() { this.activeConnections--; }
    isAvailable() { return this.status === HealthStatus.HEALTHY && !this.draining; }
    getAddress() { return `${this.host}:${this.port}`; }
}

// ============================================================
// Backend Pool (Singleton)
// ============================================================

class BackendPool {
    constructor() {
        if (BackendPool.instance) return BackendPool.instance;
        this.backends = new Map();
        BackendPool.instance = this;
    }

    static getInstance() {
        if (!BackendPool.instance) BackendPool.instance = new BackendPool();
        return BackendPool.instance;
    }

    add(backend) { this.backends.set(backend.id, backend); }
    remove(id) { this.backends.delete(id); }
    getById(id) { return this.backends.get(id) || null; }

    getAvailable() {
        return Array.from(this.backends.values()).filter(b => b.isAvailable());
    }

    getHealthyCount() {
        return Array.from(this.backends.values()).filter(b => b.status === HealthStatus.HEALTHY).length;
    }

    getAll() { return Array.from(this.backends.values()); }
}

// ============================================================
// Load Balancer Strategy
// ============================================================

class LoadBalancerStrategy {
    selectBackend(req, backends) { throw new Error('Not implemented'); }
}

class RoundRobinStrategy extends LoadBalancerStrategy {
    constructor() { super(); this.counter = 0; }

    selectBackend(req, backends) {
        if (backends.length === 0) return null;
        return backends[this.counter++ % backends.length];
    }
}

class LeastConnectionsStrategy extends LoadBalancerStrategy {
    selectBackend(req, backends) {
        if (backends.length === 0) return null;
        return backends.reduce((best, b) =>
            b.activeConnections < best.activeConnections ? b : best);
    }
}

class IPHashStrategy extends LoadBalancerStrategy {
    selectBackend(req, backends) {
        if (backends.length === 0) return null;
        let hash = 0;
        for (let i = 0; i < req.clientIp.length; i++) {
            hash = ((hash << 5) - hash) + req.clientIp.charCodeAt(i);
            hash = hash & hash;
        }
        return backends[Math.abs(hash) % backends.length];
    }
}

class WeightedRoundRobinStrategy extends LoadBalancerStrategy {
    constructor() {
        super();
        this.currentWeights = {};
    }

    selectBackend(req, backends) {
        if (backends.length === 0) return null;

        let totalWeight = 0;
        let best = null;
        let bestCurrentWeight = -Infinity;

        for (const b of backends) {
            this.currentWeights[b.id] = (this.currentWeights[b.id] || 0) + b.weight;
            totalWeight += b.weight;
            if (this.currentWeights[b.id] > bestCurrentWeight) {
                bestCurrentWeight = this.currentWeights[b.id];
                best = b;
            }
        }
        if (best) this.currentWeights[best.id] -= totalWeight;
        return best;
    }
}

// ============================================================
// Health Checker (Observer)
// ============================================================

class HealthChecker {
    constructor(intervalMs = 5000, timeoutMs = 2000, unhealthyThreshold = 3) {
        this.observers = [];
        this.intervalMs = intervalMs;
        this.timeoutMs = timeoutMs;
        this.unhealthyThreshold = unhealthyThreshold;
        this.timer = null;
    }

    subscribe(observer) { this.observers.push(observer); }

    async checkBackend(backend) {
        const healthy = Math.random() > 0.2;
        const oldStatus = backend.status;
        backend.status = healthy ? HealthStatus.HEALTHY : HealthStatus.UNHEALTHY;
        backend.lastHealthCheck = Date.now();

        if (healthy && oldStatus !== HealthStatus.HEALTHY) {
            for (const obs of this.observers) obs.onBackendHealthy(backend);
        } else if (!healthy && oldStatus === HealthStatus.HEALTHY) {
            for (const obs of this.observers) obs.onBackendUnhealthy(backend);
        }
    }

    start() {
        const run = async () => {
            for (const backend of BackendPool.getInstance().getAll()) {
                if (backend.draining) continue;
                await this.checkBackend(backend);
            }
        };
        run();
        this.timer = setInterval(run, this.intervalMs);
    }

    stop() { if (this.timer) clearInterval(this.timer); }
}

// ============================================================
// Session Persistence
// ============================================================

class SessionPersistence {
    getStickyBackend(req, backends) { throw new Error('Not implemented'); }
    setStickyBackend(resp, backendId) {}
    removeStickyBackend(backendId) {}
}

class CookiePersistence extends SessionPersistence {
    constructor() { super(); this.sessions = new Map(); }

    extractSessionId(req) {
        const match = req.cookie && req.cookie.match(/LBCOOKIE=([^;]+)/);
        return match ? match[1] : null;
    }

    getStickyBackend(req, backends) {
        const sessionId = this.extractSessionId(req);
        if (!sessionId) return null;

        const backendId = this.sessions.get(sessionId);
        if (!backendId) return null;

        return backends.find(b => b.id === backendId && b.isAvailable()) || null;
    }

    setStickyBackend(resp, backendId) {
        const sessionId = String(Math.random().toString(36).slice(2, 10));
        this.sessions.set(sessionId, backendId);
        resp.setCookie = `LBCOOKIE=${sessionId}; Path=/; HttpOnly`;
    }

    removeStickyBackend(backendId) {
        for (const [sessionId, bid] of this.sessions) {
            if (bid === backendId) this.sessions.delete(sessionId);
        }
    }
}

// ============================================================
// Connection Drainer
// ============================================================

class ConnectionDrainer {
    constructor() { this.draining = new Set(); }

    startDrain(backend) {
        backend.draining = true;
        this.draining.add(backend.id);
    }

    isDrainComplete(backend) { return backend.activeConnections === 0; }

    cancelDrain(backend) {
        backend.draining = false;
        this.draining.delete(backend.id);
    }

    getDrainingBackends() { return Array.from(this.draining); }

    tryCompleteDrain(backend) {
        if (this.isDrainComplete(backend)) {
            BackendPool.getInstance().remove(backend.id);
            this.draining.delete(backend.id);
            return true;
        }
        return false;
    }
}

// ============================================================
// Rate Limiter (Token Bucket)
// ============================================================

class TokenBucket {
    constructor(ratePerSec, burst) {
        this.tokens = burst;
        this.capacity = burst;
        this.fillRate = ratePerSec / 1000;
        this.lastRefill = Date.now();
    }

    consume(count = 1) {
        this.refill();
        if (this.tokens >= count) {
            this.tokens -= count;
            return true;
        }
        return false;
    }

    refill() {
        const now = Date.now();
        const elapsed = now - this.lastRefill;
        if (elapsed > 0) {
            this.lastRefill = now;
            this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.fillRate);
        }
    }
}

class RateLimiter {
    constructor(rate = 100, burst = 200) {
        this.buckets = new Map();
        this.defaultRate = rate;
        this.defaultBurst = burst;
    }

    allowRequest(clientId) {
        if (!this.buckets.has(clientId)) {
            this.buckets.set(clientId, new TokenBucket(this.defaultRate, this.defaultBurst));
        }
        return this.buckets.get(clientId).consume();
    }
}

// ============================================================
// LbFacade (Facade + Proxy + HealthObserver)
// ============================================================

class LbFacade {
    constructor() {
        this.pool = BackendPool.getInstance();
        this.strategy = new RoundRobinStrategy();
        this.persistence = new CookiePersistence();
        this.rateLimiter = new RateLimiter();
        this.drainer = new ConnectionDrainer();
        this.healthChecker = new HealthChecker();
        this.metrics = { totalRequests: 0, totalLatency: 0, backendCounts: {} };

        this.healthChecker.subscribe(this);
    }

    setStrategy(strategy) { this.strategy = strategy; }

    addBackend(backend) { this.pool.add(backend); }

    removeBackend(id) {
        this.persistence.removeStickyBackend(id);
        this.pool.remove(id);
    }

    drainBackend(id) {
        const backend = this.pool.getById(id);
        if (backend) this.drainer.startDrain(backend);
    }

    handleRequest(req) {
        const start = Date.now();

        if (!this.rateLimiter.allowRequest(req.clientIp)) {
            return { statusCode: 429, body: 'Too Many Requests', setCookie: '' };
        }

        let backends = this.pool.getAvailable();
        if (backends.length === 0) {
            return { statusCode: 503, body: 'No backends available', setCookie: '' };
        }

        let backend = this.persistence.getStickyBackend(req, backends);
        if (!backend) backend = this.strategy.selectBackend(req, backends);
        if (!backend) return { statusCode: 503, body: 'No backend selected', setCookie: '' };

        backend.incrementConnections();
        const resp = { statusCode: 200, body: `OK from ${backend.getAddress()}`, setCookie: '' };

        if (!req.cookie || !req.cookie.includes('LBCOOKIE=')) {
            this.persistence.setStickyBackend(resp, backend.id);
        }

        backend.decrementConnections();

        const latency = Date.now() - start;
        this.metrics.totalRequests++;
        this.metrics.totalLatency += latency;
        this.metrics.backendCounts[backend.id] = (this.metrics.backendCounts[backend.id] || 0) + 1;

        return resp;
    }

    startHealthChecks() { this.healthChecker.start(); }
    stopHealthChecks() { this.healthChecker.stop(); }

    onBackendHealthy(backend) {}
    onBackendUnhealthy(backend) {
        this.persistence.removeStickyBackend(backend.id);
        this.drainer.tryCompleteDrain(backend);
    }

    getMetrics() {
        const all = this.pool.getAll();
        return {
            totalRequests: this.metrics.totalRequests,
            avgLatencyMs: this.metrics.totalRequests > 0
                ? this.metrics.totalLatency / this.metrics.totalRequests : 0,
            healthyBackends: all.filter(b => b.status === HealthStatus.HEALTHY).length,
            unhealthyBackends: all.filter(b => b.status !== HealthStatus.HEALTHY).length,
            activeConnections: all.reduce((sum, b) => sum + b.activeConnections, 0),
        };
    }
}
```

### TypeScript

```typescript
// ============================================================
// Health Status
// ============================================================

enum HealthStatus { HEALTHY = 'HEALTHY', UNHEALTHY = 'UNHEALTHY', DRAINING = 'DRAINING', UNKNOWN = 'UNKNOWN' }

// ============================================================
// Backend
// ============================================================

class Backend {
    activeConnections: number = 0;
    status: HealthStatus = HealthStatus.HEALTHY;
    draining: boolean = false;
    lastHealthCheck: number = 0;

    constructor(
        public id: string,
        public host: string,
        public port: number,
        public weight: number = 1
    ) {}

    incrementConnections(): void { this.activeConnections++; }
    decrementConnections(): void { this.activeConnections--; }
    isAvailable(): boolean { return this.status === HealthStatus.HEALTHY && !this.draining; }
    getAddress(): string { return `${this.host}:${this.port}`; }
}

// ============================================================
// Backend Pool
// ============================================================

class BackendPool {
    private static instance: BackendPool;
    private backends: Map<string, Backend> = new Map();

    static getInstance(): BackendPool {
        if (!BackendPool.instance) BackendPool.instance = new BackendPool();
        return BackendPool.instance;
    }

    add(backend: Backend): void { this.backends.set(backend.id, backend); }
    remove(id: string): void { this.backends.delete(id); }
    getById(id: string): Backend | null { return this.backends.get(id) ?? null; }

    getAvailable(): Backend[] {
        return Array.from(this.backends.values()).filter(b => b.isAvailable());
    }

    getHealthyCount(): number {
        return Array.from(this.backends.values()).filter(b => b.status === HealthStatus.HEALTHY).length;
    }

    getAll(): Backend[] { return Array.from(this.backends.values()); }
}

// ============================================================
// Request / Response
// ============================================================

interface Request {
    clientIp: string;
    method: string;
    path: string;
    cookie: string;
}

interface Response {
    statusCode: number;
    body: string;
    setCookie: string;
}

// ============================================================
// Load Balancer Strategy
// ============================================================

interface LoadBalancerStrategy {
    selectBackend(req: Request, backends: Backend[]): Backend | null;
}

class RoundRobinStrategy implements LoadBalancerStrategy {
    private counter: number = 0;

    selectBackend(_req: Request, backends: Backend[]): Backend | null {
        if (backends.length === 0) return null;
        return backends[this.counter++ % backends.length];
    }
}

class LeastConnectionsStrategy implements LoadBalancerStrategy {
    selectBackend(_req: Request, backends: Backend[]): Backend | null {
        if (backends.length === 0) return null;
        return backends.reduce((best, b) =>
            b.activeConnections < best.activeConnections ? b : best);
    }
}

class IPHashStrategy implements LoadBalancerStrategy {
    selectBackend(req: Request, backends: Backend[]): Backend | null {
        if (backends.length === 0) return null;
        let hash = 0;
        for (let i = 0; i < req.clientIp.length; i++) {
            hash = ((hash << 5) - hash) + req.clientIp.charCodeAt(i);
            hash = hash & hash;
        }
        return backends[Math.abs(hash) % backends.length];
    }
}

class WeightedRoundRobinStrategy implements LoadBalancerStrategy {
    private currentWeights: Map<string, number> = new Map();

    selectBackend(_req: Request, backends: Backend[]): Backend | null {
        if (backends.length === 0) return null;

        let totalWeight = 0;
        let best: Backend | null = null;
        let bestCurrentWeight = -Infinity;

        for (const b of backends) {
            const cw = (this.currentWeights.get(b.id) ?? 0) + b.weight;
            this.currentWeights.set(b.id, cw);
            totalWeight += b.weight;
            if (cw > bestCurrentWeight) {
                bestCurrentWeight = cw;
                best = b;
            }
        }
        if (best) this.currentWeights.set(best.id, (this.currentWeights.get(best.id) ?? 0) - totalWeight);
        return best;
    }
}

// ============================================================
// Health Checker (Observer)
// ============================================================

interface HealthObserver {
    onBackendHealthy(backend: Backend): void;
    onBackendUnhealthy(backend: Backend): void;
}

class HealthChecker {
    private observers: HealthObserver[] = [];
    private timer: ReturnType<typeof setInterval> | null = null;

    constructor(
        private intervalMs: number = 5000,
        private timeoutMs: number = 2000,
        private unhealthyThreshold: number = 3
    ) {}

    subscribe(observer: HealthObserver): void { this.observers.push(observer); }

    private async checkBackend(backend: Backend): Promise<void> {
        const healthy = Math.random() > 0.2;
        const oldStatus = backend.status;
        backend.status = healthy ? HealthStatus.HEALTHY : HealthStatus.UNHEALTHY;
        backend.lastHealthCheck = Date.now();

        if (healthy && oldStatus !== HealthStatus.HEALTHY) {
            for (const obs of this.observers) obs.onBackendHealthy(backend);
        } else if (!healthy && oldStatus === HealthStatus.HEALTHY) {
            for (const obs of this.observers) obs.onBackendUnhealthy(backend);
        }
    }

    start(): void {
        const run = () => {
            for (const backend of BackendPool.getInstance().getAll()) {
                if (backend.draining) continue;
                this.checkBackend(backend);
            }
        };
        run();
        this.timer = setInterval(run, this.intervalMs);
    }

    stop(): void { if (this.timer) clearInterval(this.timer); }
}

// ============================================================
// Session Persistence
// ============================================================

interface SessionPersistence {
    getStickyBackend(req: Request, backends: Backend[]): Backend | null;
    setStickyBackend(resp: Response, backendId: string): void;
    removeStickyBackend(backendId: string): void;
}

class CookiePersistence implements SessionPersistence {
    private sessions: Map<string, string> = new Map();

    private extractSessionId(req: Request): string | null {
        const match = req.cookie && req.cookie.match(/LBCOOKIE=([^;]+)/);
        return match ? match[1] : null;
    }

    getStickyBackend(req: Request, backends: Backend[]): Backend | null {
        const sessionId = this.extractSessionId(req);
        if (!sessionId) return null;
        const backendId = this.sessions.get(sessionId);
        if (!backendId) return null;
        return backends.find(b => b.id === backendId && b.isAvailable()) ?? null;
    }

    setStickyBackend(resp: Response, backendId: string): void {
        const sessionId = Math.random().toString(36).slice(2, 10);
        this.sessions.set(sessionId, backendId);
        resp.setCookie = `LBCOOKIE=${sessionId}; Path=/; HttpOnly`;
    }

    removeStickyBackend(backendId: string): void {
        for (const [sessionId, bid] of this.sessions) {
            if (bid === backendId) this.sessions.delete(sessionId);
        }
    }
}

// ============================================================
// Connection Drainer
// ============================================================

class ConnectionDrainer {
    private draining: Set<string> = new Set();

    startDrain(backend: Backend): void {
        backend.draining = true;
        this.draining.add(backend.id);
    }

    isDrainComplete(backend: Backend): boolean {
        return backend.activeConnections === 0;
    }

    cancelDrain(backend: Backend): void {
        backend.draining = false;
        this.draining.delete(backend.id);
    }

    getDrainingBackends(): string[] { return Array.from(this.draining); }

    tryCompleteDrain(backend: Backend): boolean {
        if (this.isDrainComplete(backend)) {
            BackendPool.getInstance().remove(backend.id);
            this.draining.delete(backend.id);
            return true;
        }
        return false;
    }
}

// ============================================================
// Rate Limiter
// ============================================================

class TokenBucket {
    private tokens: number;
    private capacity: number;
    private fillRate: number;
    private lastRefill: number;

    constructor(ratePerSec: number, burst: number) {
        this.tokens = burst;
        this.capacity = burst;
        this.fillRate = ratePerSec / 1000;
        this.lastRefill = Date.now();
    }

    consume(count: number = 1): boolean {
        this.refill();
        if (this.tokens >= count) {
            this.tokens -= count;
            return true;
        }
        return false;
    }

    private refill(): void {
        const now = Date.now();
        const elapsed = now - this.lastRefill;
        if (elapsed > 0) {
            this.lastRefill = now;
            this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.fillRate);
        }
    }
}

class RateLimiter {
    private buckets: Map<string, TokenBucket> = new Map();

    constructor(
        private defaultRate: number = 100,
        private defaultBurst: number = 200
    ) {}

    allowRequest(clientId: string): boolean {
        if (!this.buckets.has(clientId)) {
            this.buckets.set(clientId, new TokenBucket(this.defaultRate, this.defaultBurst));
        }
        return this.buckets.get(clientId)!.consume();
    }
}

// ============================================================
// LbFacade
// ============================================================

interface MetricsReport {
    totalRequests: number;
    avgLatencyMs: number;
    healthyBackends: number;
    unhealthyBackends: number;
    activeConnections: number;
}

class LbFacade implements HealthObserver {
    private pool: BackendPool = BackendPool.getInstance();
    private strategy: LoadBalancerStrategy = new RoundRobinStrategy();
    private persistence: SessionPersistence = new CookiePersistence();
    private rateLimiter: RateLimiter = new RateLimiter();
    private drainer: ConnectionDrainer = new ConnectionDrainer();
    private healthChecker: HealthChecker = new HealthChecker();
    private totalRequests: number = 0;
    private totalLatency: number = 0;

    constructor() {
        this.healthChecker.subscribe(this);
    }

    setStrategy(strategy: LoadBalancerStrategy): void { this.strategy = strategy; }

    addBackend(backend: Backend): void { this.pool.add(backend); }

    removeBackend(id: string): void {
        this.persistence.removeStickyBackend(id);
        this.pool.remove(id);
    }

    drainBackend(id: string): void {
        const backend = this.pool.getById(id);
        if (backend) this.drainer.startDrain(backend);
    }

    handleRequest(req: Request): Response {
        const start = Date.now();

        if (!this.rateLimiter.allowRequest(req.clientIp)) {
            return { statusCode: 429, body: 'Too Many Requests', setCookie: '' };
        }

        const backends = this.pool.getAvailable();
        if (backends.length === 0) {
            return { statusCode: 503, body: 'No backends available', setCookie: '' };
        }

        let backend = this.persistence.getStickyBackend(req, backends);
        if (!backend) backend = this.strategy.selectBackend(req, backends);
        if (!backend) return { statusCode: 503, body: 'No backend selected', setCookie: '' };

        backend.incrementConnections();
        const resp: Response = { statusCode: 200, body: `OK from ${backend.getAddress()}`, setCookie: '' };

        if (!req.cookie || !req.cookie.includes('LBCOOKIE=')) {
            this.persistence.setStickyBackend(resp, backend.id);
        }

        backend.decrementConnections();

        this.totalRequests++;
        this.totalLatency += Date.now() - start;
        return resp;
    }

    startHealthChecks(): void { this.healthChecker.start(); }
    stopHealthChecks(): void { this.healthChecker.stop(); }

    onBackendHealthy(_backend: Backend): void {}
    onBackendUnhealthy(backend: Backend): void {
        this.persistence.removeStickyBackend(backend.id);
        this.drainer.tryCompleteDrain(backend);
    }

    getMetrics(): MetricsReport {
        const all = this.pool.getAll();
        return {
            totalRequests: this.totalRequests,
            avgLatencyMs: this.totalRequests > 0 ? this.totalLatency / this.totalRequests : 0,
            healthyBackends: all.filter(b => b.status === HealthStatus.HEALTHY).length,
            unhealthyBackends: all.filter(b => b.status !== HealthStatus.HEALTHY).length,
            activeConnections: all.reduce((sum, b) => sum + b.activeConnections, 0),
        };
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant LB as LbFacade
    participant Limiter as RateLimiter
    participant Persist as CookiePersistence
    participant Strategy as LoadBalancerStrategy
    participant Pool as BackendPool
    participant Backend
    participant Health as HealthChecker
    participant Drain as ConnectionDrainer

    Note over Client,Drain: --- Request with Sticky Session ---
    Client->>LB: GET /api/users (Cookie: LBCOOKIE=abc123)
    LB->>Limiter: allowRequest(clientIp)
    Limiter-->>LB: true
    LB->>Pool: getAvailable()
    Pool-->>LB: [be1, be2, be3]
    LB->>Persist: getStickyBackend(req, [be1, be2, be3])
    Persist->>Persist: extractSessionId → "abc123"
    Persist->>Persist: lookup session → "be2"
    Persist-->>LB: be2
    LB->>Backend: forward request
    Backend-->>LB: 200 OK
    LB-->>Client: 200 OK

    Note over Client,Drain: --- Health Check + Failover ---
    Health->>Backend: health probe (TCP:8080)
    Backend-->>Health: timeout / 5xx
    Health->>Health: unhealthyThreshold reached
    Health->>LB: onBackendUnhealthy(be2)
    LB->>Persist: removeStickyBackend("be2")
    LB->>Drain: startDrain(be2)
    Drain->>Backend: draining=true, stop new connections
    Client->>LB: GET /api/users (Cookie: LBCOOKIE=abc123)
    LB->>Persist: getStickyBackend → be2 is draining
    Persist-->>LB: null
    LB->>Strategy: selectBackend(req, [be1, be3])
    Strategy-->>LB: be1
    LB->>Backend be1: forward
    Backend be1-->>LB: 200 OK
    LB-->>Client: 200 OK (new cookie: LBCOOKIE=def456)

    Note over Client,Drain: --- Connection Draining ---
    Drain->>Backend be2: activeConnections? (1 remaining)
    Drain->>Backend be2: wait...
    Backend be2->>Backend be2: in-flight request completes
    Backend be2-->>Drain: activeConnections = 0
    Drain->>Pool: remove("be2")
    Pool-->>Drain: done

    Note over Client,Drain: --- Weighted Round Robin ---
    Client->>LB: GET / (no cookie)
    LB->>Strategy: WeightedRoundRobin
    Strategy->>Strategy: be1(w=3) cw=3, be2(w=1) cw=1, be3(w=2) cw=2
    Strategy-->>LB: be1 (highest cw), cw=3-6=-3
    Next->>Strategy: next request
    Strategy->>Strategy: be1 cw=0, be2 cw=2, be3 cw=4
    Strategy-->>LB: be3 (highest cw), cw=4-6=-2
```

## Extensibility

1. **New algorithms** — Implement `LoadBalancerStrategy` for `RandomStrategy`, `LeastResponseTimeStrategy`, `ConsistentHashStrategy`, or `P2C` (power of two choices).

2. **Health check types** — Add `HTTPHealthCheck` (GET /health, expect 200), `TCPHealthCheck` (port connect), `ScriptHealthCheck` (run custom script), or `gRPCHealthCheck`.

3. **Observability** — Export metrics to Prometheus, Datadog, or OpenTelemetry; add distributed tracing headers (trace ID injection into backend requests).

4. **TLS termination** — Add `TlsDecorator` that terminates HTTPS, manages ACME certificates, and supports mutual TLS for backend connections.

5. **Circuit breaker** — Add a `CircuitBreaker` wrapper: trip after N consecutive failures, half-open after timeout, close on success.

6. **Multi-region failover** — Extend `LbFacade` with DNS-based global load balancing: route to the closest region, fail over to another region on total outage.

7. **Canary deployments** — Add weighted routing with canary tags: route 5% of traffic to `version=2` backends, 95% to `version=1`.
