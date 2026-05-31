# Rate Limiter — API Rate Limiting System

## Problem Statement

APIs exposed to the public internet are vulnerable to abuse, accidental or malicious. Without rate limiting, a single client can saturate server resources, degrade quality of service for other clients, or exploit pricing tiers. A rate limiter must enforce usage quotas across distributed systems, handle traffic spikes gracefully, and communicate limits transparently to clients.

## Requirements

### Functional
- Enforce configurable limits per user, IP address, and API endpoint
- Support multiple sliding windows: requests/second, requests/minute, requests/day
- Burst handling — allow short spikes up to a configurable burst size
- Return standard rate-limit headers (`X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`)
- Atomic increment and check operations for race-condition safety
- Pluggable storage backends (in-memory for single-node, Redis for distributed)

### Non-functional
- **Performance:** decision in < 5ms p99; 100k+ RPS per node
- **Consistency:** Strong consistency for limit checks; tolerance for clock skew up to 100ms
- **Availability:** Rate-limit checks must not fail open (fail closed — reject on storage failure)
- **Durability:** Counter state can be ephemeral (in-memory) or semi-durable (Redis with persistence)
- **Scalability:** Horizontally scalable via Redis cluster; consistent hash keys to avoid hot spots

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `LimitRule` | Defines capacity, window duration, burst size, and scope (user/IP/endpoint) |
| `RateLimitResult` | Outcome of a check — allowed/rejected, remaining, reset timestamp |
| `WindowCounter` | Tracks usage within a window; backend-specific (Redis sorted set or in-memory list) |
| `RateLimiter` | Core orchestrator that selects algorithm, applies rules, and returns result |
| `RateLimitDecorator` | Wraps any API handler with rate-limit enforcement |
| `StorageBackend` | Abstraction over in-memory, Redis, or other stores |

## Class Diagram

```mermaid
classDiagram
    class RateLimiter {
        -Map~string, LimitRule~ rules
        -StorageBackend storage
        -Strategy algorithm
        +check(key, cost) RateLimitResult
        +addRule(endpoint, rule) void
        +setAlgorithm(strategy) void
    }

    class StorageBackend {
        <<interface>>
        +increment(key, window, cost) WindowCounter
        +getRemaining(key, window) int
        +getResetTime(key, window) long
    }

    class InMemoryStorage {
        -Map~string, Deque~long~~ timestamps
        +increment(key, window, cost) WindowCounter
        +getRemaining(key, window) int
        +getResetTime(key, window) long
    }

    class RedisStorage {
        -RedisClient client
        +increment(key, window, cost) WindowCounter
        +getRemaining(key, window) int
        +getResetTime(key, window) long
    }

    class Strategy {
        <<interface>>
        +isAllowed(counter, rule) bool
        +getRemaining(counter, rule) int
        +getResetTime(rule) long
    }

    class TokenBucket {
        -double refillRate
        -double capacity
        -double burstMultiplier
        +isAllowed(counter, rule) bool
        +getRemaining(counter, rule) int
        +getResetTime(rule) long
    }

    class SlidingWindow {
        +isAllowed(counter, rule) bool
        +getRemaining(counter, rule) int
        +getResetTime(rule) long
    }

    class FixedWindow {
        +isAllowed(counter, rule) bool
        +getRemaining(counter, rule) int
        +getResetTime(rule) long
    }

    class LeakyBucket {
        -double drainRate
        -double capacity
        +isAllowed(counter, rule) bool
        +getRemaining(counter, rule) int
        +getResetTime(rule) long
    }

    class LimitRule {
        +string scope
        +int limit
        +long windowSeconds
        +int burstSize
        +string keyPrefix
    }

    class RateLimitResult {
        +bool allowed
        +int remaining
        +long resetTimestamp
        +int limit
        +string errorMessage
    }

    class RateLimitDecorator {
        -RateLimiter limiter
        -string keyExtractor
        +handle(request, next) Response
    }

    class RateLimiterFactory {
        +createInMemory(rules) RateLimiter
        +createRedis(rules, config) RateLimiter
        +createDefault(rules) RateLimiter
    }

    RateLimiter --> Strategy : uses
    RateLimiter --> StorageBackend : persists to
    RateLimiter --> "many" LimitRule : configured with
    Strategy <|.. TokenBucket
    Strategy <|.. SlidingWindow
    Strategy <|.. FixedWindow
    Strategy <|.. LeakyBucket
    StorageBackend <|.. InMemoryStorage
    StorageBackend <|.. RedisStorage
    RateLimitDecorator --> RateLimiter : decorates handler
    RateLimiterFactory --> RateLimiter : creates
    RateLimiter --> RateLimitResult : returns
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Pluggable rate-limit algorithms — `TokenBucket`, `SlidingWindow`, `FixedWindow`, `LeakyBucket` — interchangeable at runtime via `setAlgorithm()` |
| **Decorator** | `RateLimitDecorator` wraps any API handler (HTTP handler, gRPC interceptor, message handler) with transparent rate-limit enforcement |
| **Singleton** | Single `RateLimiter` instance per process; shared rules registry |
| **Factory Method** | `RateLimiterFactory` constructs correctly wired limiter from config (in-memory vs. Redis, default algorithm selection) |
| **Proxy** | `RedisStorage` acts as a proxy to the Redis cluster, abstracting connection pooling, retry, and failover |

## Implementation

### C++17

```cpp
#include <chrono>
#include <deque>
#include <functional>
#include <memory>
#include <mutex>
#include <optional>
#include <string>
#include <unordered_map>
#include <variant>
#include <vector>

// ============================================================
// Domain Types
// ============================================================

struct LimitRule {
    std::string scope;          // "user:42", "ip:1.2.3.4", "endpoint:/api/login"
    int limit;
    long windowSeconds;         // sliding window in seconds
    int burstSize;              // extra capacity for bursts
    std::string keyPrefix;      // "rl:user:", "rl:ip:", "rl:ep:"
};

struct RateLimitResult {
    bool allowed;
    int remaining;
    long resetTimestamp;        // epoch seconds
    int limit;
    std::string errorMessage;
};

struct WindowCounter {
    long windowStart;           // epoch seconds
    int count;
};

// ============================================================
// Storage Backend (Strategy interface for storage)
// ============================================================

class StorageBackend {
public:
    virtual ~StorageBackend() = default;
    virtual WindowCounter increment(const std::string& key, long window, int cost) = 0;
    virtual int getRemaining(const std::string& key, long window) = 0;
    virtual long getResetTime(const std::string& key, long window) = 0;
};

class InMemoryStorage : public StorageBackend {
    std::mutex mtx_;
    std::unordered_map<std::string, std::deque<long>> timestamps_;
public:
    WindowCounter increment(const std::string& key, long window, int cost) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long windowStart = (now / window) * window;
        long windowEnd = windowStart + window;

        auto& deque = timestamps_[key];
        while (!deque.empty() && deque.front() < windowStart) {
            deque.pop_front();
        }

        WindowCounter counter{windowStart, static_cast<int>(deque.size())};
        for (int i = 0; i < cost; ++i) {
            deque.push_back(now);
            counter.count++;
        }
        return counter;
    }

    int getRemaining(const std::string& key, long window) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long windowStart = (now / window) * window;
        auto it = timestamps_.find(key);
        if (it == timestamps_.end()) return 0;
        auto& deque = it->second;
        while (!deque.empty() && deque.front() < windowStart) {
            deque.pop_front();
        }
        return static_cast<int>(deque.size());
    }

    long getResetTime(const std::string& key, long window) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        return ((now / window) + 1) * window;
    }
};

// ============================================================
// Algorithm Strategy
// ============================================================

class Strategy {
public:
    virtual ~Strategy() = default;
    virtual bool isAllowed(const WindowCounter& counter, const LimitRule& rule) = 0;
    virtual int getRemaining(const WindowCounter& counter, const LimitRule& rule) = 0;
    virtual long getResetTime(const LimitRule& rule) = 0;
};

class TokenBucket : public Strategy {
    double refillRate_;   // tokens per second
    double capacity_;
    double burstMultiplier_;
public:
    TokenBucket(double refillRate, double capacity, double burstMultiplier = 1.5)
        : refillRate_(refillRate), capacity_(capacity), burstMultiplier_(burstMultiplier) {}

    bool isAllowed(const WindowCounter& counter, const LimitRule& rule) override {
        double effectiveCapacity = rule.limit * burstMultiplier_;
        double tokens = effectiveCapacity - counter.count;
        double elapsed = counter.windowStart > 0
            ? std::chrono::system_clock::to_time_t(std::chrono::system_clock::now()) - counter.windowStart
            : 0;
        tokens = std::min(effectiveCapacity, tokens + elapsed * refillRate_);
        if (tokens >= 1.0) return true;
        return false;
    }

    int getRemaining(const WindowCounter& counter, const LimitRule& rule) override {
        double effectiveCapacity = rule.limit * burstMultiplier_;
        double tokens = effectiveCapacity - counter.count;
        double elapsed = counter.windowStart > 0
            ? std::chrono::system_clock::to_time_t(std::chrono::system_clock::now()) - counter.windowStart
            : 0;
        tokens = std::min(effectiveCapacity, tokens + elapsed * refillRate_);
        return std::max(0, static_cast<int>(tokens));
    }

    long getResetTime(const LimitRule& rule) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long window = static_cast<long>(rule.windowSeconds);
        return ((now / window) + 1) * window;
    }
};

class SlidingWindow : public Strategy {
public:
    bool isAllowed(const WindowCounter& counter, const LimitRule& rule) override {
        return counter.count <= (rule.limit + rule.burstSize);
    }

    int getRemaining(const WindowCounter& counter, const LimitRule& rule) override {
        return std::max(0, (rule.limit + rule.burstSize) - counter.count);
    }

    long getResetTime(const LimitRule& rule) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long window = static_cast<long>(rule.windowSeconds);
        return ((now / window) + 1) * window;
    }
};

class FixedWindow : public Strategy {
public:
    bool isAllowed(const WindowCounter& counter, const LimitRule& rule) override {
        return counter.count <= rule.limit;
    }

    int getRemaining(const WindowCounter& counter, const LimitRule& rule) override {
        return std::max(0, rule.limit - counter.count);
    }

    long getResetTime(const LimitRule& rule) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long window = static_cast<long>(rule.windowSeconds);
        return ((now / window) + 1) * window;
    }
};

class LeakyBucket : public Strategy {
    double drainRate_;
    double capacity_;
public:
    LeakyBucket(double drainRate, double capacity)
        : drainRate_(drainRate), capacity_(capacity) {}

    bool isAllowed(const WindowCounter& counter, const LimitRule& rule) override {
        double effectiveCapacity = rule.limit + rule.burstSize;
        double water = counter.count;
        double elapsed = counter.windowStart > 0
            ? std::chrono::system_clock::to_time_t(std::chrono::system_clock::now()) - counter.windowStart
            : 0;
        water = std::max(0.0, water - elapsed * drainRate_);
        return (water + 1) <= effectiveCapacity;
    }

    int getRemaining(const WindowCounter& counter, const LimitRule& rule) override {
        double effectiveCapacity = rule.limit + rule.burstSize;
        double water = counter.count;
        double elapsed = counter.windowStart > 0
            ? std::chrono::system_clock::to_time_t(std::chrono::system_clock::now()) - counter.windowStart
            : 0;
        water = std::max(0.0, water - elapsed * drainRate_);
        return std::max(0, static_cast<int>(effectiveCapacity - water));
    }

    long getResetTime(const LimitRule& rule) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        long window = static_cast<long>(rule.windowSeconds);
        return ((now / window) + 1) * window;
    }
};

// ============================================================
// Core Rate Limiter
// ============================================================

class RateLimiter {
    std::unordered_map<std::string, LimitRule> rules_;
    std::unique_ptr<StorageBackend> storage_;
    std::unique_ptr<Strategy> algorithm_;
    std::mutex mtx_;

public:
    RateLimiter(std::unique_ptr<StorageBackend> storage, std::unique_ptr<Strategy> algorithm)
        : storage_(std::move(storage)), algorithm_(std::move(algorithm)) {}

    void addRule(const std::string& endpoint, const LimitRule& rule) {
        std::lock_guard<std::mutex> lock(mtx_);
        rules_[endpoint] = rule;
    }

    void setAlgorithm(std::unique_ptr<Strategy> algorithm) {
        std::lock_guard<std::mutex> lock(mtx_);
        algorithm_ = std::move(algorithm);
    }

    RateLimitResult check(const std::string& key, int cost) {
        LimitRule rule = resolveRule(key);
        long window = rule.windowSeconds;
        auto counter = storage_->increment(rule.keyPrefix + key, window, cost);
        bool allowed = algorithm_->isAllowed(counter, rule);
        int remaining = algorithm_->getRemaining(counter, rule);
        long reset = algorithm_->getResetTime(rule);

        if (!allowed) {
            return {false, 0, reset, rule.limit, "Rate limit exceeded. Retry after " + std::to_string(reset)};
        }
        return {true, remaining, reset, rule.limit, ""};
    }

private:
    LimitRule resolveRule(const std::string& key) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = rules_.find(key);
        if (it != rules_.end()) return it->second;
        return {"default", 100, 60, 20, "rl:"};
    }
};

// ============================================================
// Decorator — wraps any handler with rate limiting
// ============================================================

using Handler = std::function<RateLimitResult(const std::string&)>;

class RateLimitDecorator {
    std::shared_ptr<RateLimiter> limiter_;
    std::function<std::string(const std::string&)> keyExtractor_;
    Handler next_;
    int cost_;
public:
    RateLimitDecorator(std::shared_ptr<RateLimiter> limiter,
                       std::function<std::string(const std::string&)> keyExtractor,
                       Handler next, int cost = 1)
        : limiter_(std::move(limiter))
        , keyExtractor_(std::move(keyExtractor))
        , next_(std::move(next))
        , cost_(cost) {}

    RateLimitResult handle(const std::string& request) {
        auto key = keyExtractor_(request);
        auto result = limiter_->check(key, cost_);
        if (!result.allowed) return result;
        return next_(request);
    }
};

// ============================================================
// Factory
// ============================================================

class RateLimiterFactory {
public:
    static std::shared_ptr<RateLimiter> createInMemory(const std::vector<LimitRule>& rules) {
        auto limiter = std::make_shared<RateLimiter>(
            std::make_unique<InMemoryStorage>(),
            std::make_unique<SlidingWindow>()
        );
        for (const auto& rule : rules) {
            limiter->addRule(rule.keyPrefix + rule.scope, rule);
        }
        return limiter;
    }

    static std::shared_ptr<RateLimiter> createDefault(const std::vector<LimitRule>& rules) {
        return createInMemory(rules);
    }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Domain Types
// ============================================================

class WindowCounter {
    constructor(windowStart, count) {
        this.windowStart = windowStart;
        this.count = count;
    }
}

class RateLimitResult {
    constructor(allowed, remaining, resetTimestamp, limit, errorMessage = '') {
        this.allowed = allowed;
        this.remaining = remaining;
        this.resetTimestamp = resetTimestamp;
        this.limit = limit;
        this.errorMessage = errorMessage;
    }
}

// ============================================================
// Storage Backend
// ============================================================

class StorageBackend {
    increment(key, window, cost) { throw new Error('Not implemented'); }
    getRemaining(key, window) { throw new Error('Not implemented'); }
    getResetTime(key, window) { throw new Error('Not implemented'); }
}

class InMemoryStorage extends StorageBackend {
    constructor() {
        super();
        this.timestamps = new Map();
    }

    increment(key, window, cost) {
        const now = Math.floor(Date.now() / 1000);
        const windowStart = Math.floor(now / window) * window;
        const windowEnd = windowStart + window;

        if (!this.timestamps.has(key)) {
            this.timestamps.set(key, []);
        }
        const deque = this.timestamps.get(key);
        while (deque.length > 0 && deque[0] < windowStart) {
            deque.shift();
        }
        for (let i = 0; i < cost; i++) {
            deque.push(now);
        }
        return new WindowCounter(windowStart, deque.length);
    }

    getRemaining(key, window) {
        const now = Math.floor(Date.now() / 1000);
        const windowStart = Math.floor(now / window) * window;
        if (!this.timestamps.has(key)) return 0;
        const deque = this.timestamps.get(key);
        while (deque.length > 0 && deque[0] < windowStart) {
            deque.shift();
        }
        return deque.length;
    }

    getResetTime(key, window) {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / window) + 1) * window;
    }
}

// ============================================================
// Algorithm Strategy
// ============================================================

class Strategy {
    isAllowed(counter, rule) { throw new Error('Not implemented'); }
    getRemaining(counter, rule) { throw new Error('Not implemented'); }
    getResetTime(rule) { throw new Error('Not implemented'); }
}

class TokenBucket extends Strategy {
    constructor(refillRate, capacity, burstMultiplier = 1.5) {
        super();
        this.refillRate = refillRate;
        this.capacity = capacity;
        this.burstMultiplier = burstMultiplier;
    }

    isAllowed(counter, rule) {
        const effectiveCapacity = rule.limit * this.burstMultiplier;
        let tokens = effectiveCapacity - counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        tokens = Math.min(effectiveCapacity, tokens + elapsed * this.refillRate);
        return tokens >= 1.0;
    }

    getRemaining(counter, rule) {
        const effectiveCapacity = rule.limit * this.burstMultiplier;
        let tokens = effectiveCapacity - counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        tokens = Math.min(effectiveCapacity, tokens + elapsed * this.refillRate);
        return Math.max(0, Math.floor(tokens));
    }

    getResetTime(rule) {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class SlidingWindow extends Strategy {
    isAllowed(counter, rule) {
        return counter.count <= (rule.limit + rule.burstSize);
    }

    getRemaining(counter, rule) {
        return Math.max(0, (rule.limit + rule.burstSize) - counter.count);
    }

    getResetTime(rule) {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class FixedWindow extends Strategy {
    isAllowed(counter, rule) {
        return counter.count <= rule.limit;
    }

    getRemaining(counter, rule) {
        return Math.max(0, rule.limit - counter.count);
    }

    getResetTime(rule) {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class LeakyBucket extends Strategy {
    constructor(drainRate, capacity) {
        super();
        this.drainRate = drainRate;
        this.capacity = capacity;
    }

    isAllowed(counter, rule) {
        const effectiveCapacity = rule.limit + rule.burstSize;
        let water = counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        water = Math.max(0, water - elapsed * this.drainRate);
        return (water + 1) <= effectiveCapacity;
    }

    getRemaining(counter, rule) {
        const effectiveCapacity = rule.limit + rule.burstSize;
        let water = counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        water = Math.max(0, water - elapsed * this.drainRate);
        return Math.max(0, Math.floor(effectiveCapacity - water));
    }

    getResetTime(rule) {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

// ============================================================
// Core Rate Limiter
// ============================================================

class RateLimiter {
    constructor(storage, algorithm) {
        this.rules = new Map();
        this.storage = storage;
        this.algorithm = algorithm;
    }

    addRule(endpoint, rule) {
        this.rules.set(endpoint, rule);
    }

    setAlgorithm(algorithm) {
        this.algorithm = algorithm;
    }

    check(key, cost = 1) {
        const rule = this.resolveRule(key);
        const window = rule.windowSeconds;
        const counter = this.storage.increment(rule.keyPrefix + key, window, cost);
        const allowed = this.algorithm.isAllowed(counter, rule);
        const remaining = this.algorithm.getRemaining(counter, rule);
        const reset = this.algorithm.getResetTime(rule);

        if (!allowed) {
            return new RateLimitResult(false, 0, reset, rule.limit,
                `Rate limit exceeded. Retry after ${reset}`);
        }
        return new RateLimitResult(true, remaining, reset, rule.limit);
    }

    resolveRule(key) {
        return this.rules.get(key) || { limit: 100, windowSeconds: 60, burstSize: 20, keyPrefix: 'rl:' };
    }
}

// ============================================================
// Decorator
// ============================================================

class RateLimitDecorator {
    constructor(limiter, keyExtractor, next, cost = 1) {
        this.limiter = limiter;
        this.keyExtractor = keyExtractor;
        this.next = next;
        this.cost = cost;
    }

    handle(request) {
        const key = this.keyExtractor(request);
        const result = this.limiter.check(key, this.cost);
        if (!result.allowed) return result;
        return this.next(request);
    }
}

// ============================================================
// Factory
// ============================================================

class RateLimiterFactory {
    static createInMemory(rules) {
        const limiter = new RateLimiter(new InMemoryStorage(), new SlidingWindow());
        for (const rule of rules) {
            limiter.addRule(rule.keyPrefix + rule.scope, rule);
        }
        return limiter;
    }

    static createDefault(rules) {
        return RateLimiterFactory.createInMemory(rules);
    }
}
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

interface LimitRule {
    scope: string;
    limit: number;
    windowSeconds: number;
    burstSize: number;
    keyPrefix: string;
}

interface WindowCounter {
    windowStart: number;
    count: number;
}

interface RateLimitResult {
    allowed: boolean;
    remaining: number;
    resetTimestamp: number;
    limit: number;
    errorMessage: string;
}

// ============================================================
// Storage Backend
// ============================================================

interface StorageBackend {
    increment(key: string, window: number, cost: number): WindowCounter;
    getRemaining(key: string, window: number): number;
    getResetTime(key: string, window: number): number;
}

class InMemoryStorage implements StorageBackend {
    private timestamps: Map<string, number[]> = new Map();

    increment(key: string, window: number, cost: number): WindowCounter {
        const now = Math.floor(Date.now() / 1000);
        const windowStart = Math.floor(now / window) * window;

        if (!this.timestamps.has(key)) {
            this.timestamps.set(key, []);
        }
        const deque = this.timestamps.get(key)!;
        while (deque.length > 0 && deque[0]! < windowStart) {
            deque.shift();
        }
        for (let i = 0; i < cost; i++) {
            deque.push(now);
        }
        return { windowStart, count: deque.length };
    }

    getRemaining(key: string, window: number): number {
        const now = Math.floor(Date.now() / 1000);
        const windowStart = Math.floor(now / window) * window;
        if (!this.timestamps.has(key)) return 0;
        const deque = this.timestamps.get(key)!;
        while (deque.length > 0 && deque[0]! < windowStart) {
            deque.shift();
        }
        return deque.length;
    }

    getResetTime(key: string, window: number): number {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / window) + 1) * window;
    }
}

// ============================================================
// Algorithm Strategy
// ============================================================

interface Strategy {
    isAllowed(counter: WindowCounter, rule: LimitRule): boolean;
    getRemaining(counter: WindowCounter, rule: LimitRule): number;
    getResetTime(rule: LimitRule): number;
}

class TokenBucket implements Strategy {
    constructor(
        private refillRate: number,
        private capacity: number,
        private burstMultiplier: number = 1.5
    ) {}

    isAllowed(counter: WindowCounter, rule: LimitRule): boolean {
        const effectiveCapacity = rule.limit * this.burstMultiplier;
        let tokens = effectiveCapacity - counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        tokens = Math.min(effectiveCapacity, tokens + elapsed * this.refillRate);
        return tokens >= 1.0;
    }

    getRemaining(counter: WindowCounter, rule: LimitRule): number {
        const effectiveCapacity = rule.limit * this.burstMultiplier;
        let tokens = effectiveCapacity - counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        tokens = Math.min(effectiveCapacity, tokens + elapsed * this.refillRate);
        return Math.max(0, Math.floor(tokens));
    }

    getResetTime(rule: LimitRule): number {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class SlidingWindowStrategy implements Strategy {
    isAllowed(counter: WindowCounter, rule: LimitRule): boolean {
        return counter.count <= (rule.limit + rule.burstSize);
    }

    getRemaining(counter: WindowCounter, rule: LimitRule): number {
        return Math.max(0, (rule.limit + rule.burstSize) - counter.count);
    }

    getResetTime(rule: LimitRule): number {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class FixedWindowStrategy implements Strategy {
    isAllowed(counter: WindowCounter, rule: LimitRule): boolean {
        return counter.count <= rule.limit;
    }

    getRemaining(counter: WindowCounter, rule: LimitRule): number {
        return Math.max(0, rule.limit - counter.count);
    }

    getResetTime(rule: LimitRule): number {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

class LeakyBucketStrategy implements Strategy {
    constructor(
        private drainRate: number,
        private capacity: number
    ) {}

    isAllowed(counter: WindowCounter, rule: LimitRule): boolean {
        const effectiveCapacity = rule.limit + rule.burstSize;
        let water = counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        water = Math.max(0, water - elapsed * this.drainRate);
        return (water + 1) <= effectiveCapacity;
    }

    getRemaining(counter: WindowCounter, rule: LimitRule): number {
        const effectiveCapacity = rule.limit + rule.burstSize;
        let water = counter.count;
        const elapsed = counter.windowStart > 0
            ? Math.floor(Date.now() / 1000) - counter.windowStart : 0;
        water = Math.max(0, water - elapsed * this.drainRate);
        return Math.max(0, Math.floor(effectiveCapacity - water));
    }

    getResetTime(rule: LimitRule): number {
        const now = Math.floor(Date.now() / 1000);
        return (Math.floor(now / rule.windowSeconds) + 1) * rule.windowSeconds;
    }
}

// ============================================================
// Core Rate Limiter
// ============================================================

class RateLimiter {
    private rules: Map<string, LimitRule> = new Map();

    constructor(
        private storage: StorageBackend,
        private algorithm: Strategy
    ) {}

    addRule(endpoint: string, rule: LimitRule): void {
        this.rules.set(endpoint, rule);
    }

    setAlgorithm(algorithm: Strategy): void {
        this.algorithm = algorithm;
    }

    check(key: string, cost: number = 1): RateLimitResult {
        const rule = this.resolveRule(key);
        const window = rule.windowSeconds;
        const counter = this.storage.increment(rule.keyPrefix + key, window, cost);
        const allowed = this.algorithm.isAllowed(counter, rule);
        const remaining = this.algorithm.getRemaining(counter, rule);
        const reset = this.algorithm.getResetTime(rule);

        if (!allowed) {
            return {
                allowed: false,
                remaining: 0,
                resetTimestamp: reset,
                limit: rule.limit,
                errorMessage: `Rate limit exceeded. Retry after ${reset}`
            };
        }
        return { allowed: true, remaining, resetTimestamp: reset, limit: rule.limit, errorMessage: '' };
    }

    private resolveRule(key: string): LimitRule {
        return this.rules.get(key) || { scope: 'default', limit: 100, windowSeconds: 60, burstSize: 20, keyPrefix: 'rl:' };
    }
}

// ============================================================
// Decorator
// ============================================================

type Handler<T> = (request: T) => T;

class RateLimitDecorator<T> {
    constructor(
        private limiter: RateLimiter,
        private keyExtractor: (request: T) => string,
        private next: Handler<T>,
        private cost: number = 1
    ) {}

    handle(request: T): T | RateLimitResult {
        const key = this.keyExtractor(request);
        const result = this.limiter.check(key, this.cost);
        if (!result.allowed) return result;
        return this.next(request);
    }
}

// ============================================================
// Factory
// ============================================================

class RateLimiterFactory {
    static createInMemory(rules: LimitRule[]): RateLimiter {
        const limiter = new RateLimiter(new InMemoryStorage(), new SlidingWindowStrategy());
        for (const rule of rules) {
            limiter.addRule(rule.keyPrefix + rule.scope, rule);
        }
        return limiter;
    }

    static createDefault(rules: LimitRule[]): RateLimiter {
        return RateLimiterFactory.createInMemory(rules);
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant API as API Gateway
    participant Dec as RateLimitDecorator
    participant RL as RateLimiter
    participant Store as StorageBackend
    participant Algo as Strategy (SlidingWindow)
    participant Handler as API Handler

    Client->>API: POST /api/resource
    API->>Dec: handle(request)

    Dec->>Dec: keyExtractor(request)
    Dec->>RL: check("user:42", cost=1)

    RL->>RL: resolveRule("user:42")
    RL->>Store: increment("rl:user:42", window=60, cost=1)
    Store-->>RL: WindowCounter{windowStart, count}

    RL->>Algo: isAllowed(counter, rule)
    Algo-->>RL: true (count ≤ limit + burstSize)

    RL->>Algo: getRemaining(counter, rule)
    Algo-->>RL: 98

    RL-->>Dec: RateLimitResult{allowed:true, remaining:98}

    Dec->>Handler: next(request)
    Handler-->>Dec: Response

    Dec-->>API: Response + X-RateLimit headers
    API-->>Client: 200 OK + X-RateLimit-Remaining: 98

    Note over Client,API: --- On rate limit exceeded ---

    Client->>API: POST /api/resource (99th request)
    API->>Dec: handle(request)
    Dec->>RL: check("user:42", cost=1)
    RL->>Store: increment("rl:user:42", 60, 1)
    Store-->>RL: WindowCounter{windowStart, count: 101}
    RL->>Algo: isAllowed(counter, rule)
    Algo-->>RL: false (101 > 100 + 20)
    RL-->>Dec: RateLimitResult{allowed:false, remaining:0}
    Dec-->>API: 429 RateLimitResult
    API-->>Client: 429 Too Many Requests + Retry-After header
```

## Extensibility

1. **New algorithms** — Implement the `Strategy` interface (e.g., `GenericCellRate`, `GCRA`) and pass to `setAlgorithm()`.

2. **New storage backends** — Implement `StorageBackend` for PostgreSQL, DynamoDB, or etcd. The core limiter never depends on storage internals.

3. **New rule scopes** — Extend `LimitRule` with fields like `geographic_region`, `plan_tier`, or `client_version`. The `resolveRule` method can compose composite keys.

4. **Distributed coordination** — Swap `InMemoryStorage` for `RedisStorage` (using Redis sorted sets or `INCR` + `EXPIRE`). Use Redis Cluster or CRDT-based counters for multi-datacenter deployments.

5. **Adaptive rate limiting** — Subclass `RateLimiter` to monitor error rates and dynamically adjust limits using a feedback loop (e.g., additive-increase/multiplicative-decrease).

6. **Webhook notifications** — Add an `Observer` pattern on `RateLimiter.check()` to emit events when a client crosses 50%/75%/100% of their limit, triggering webhooks or alerts.

7. **Priority queues** — Extend `RateLimitDecorator` to classify requests (platinum/gold/silver) and assign different cost multipliers, pre-emptively shedding low-priority traffic under load.
