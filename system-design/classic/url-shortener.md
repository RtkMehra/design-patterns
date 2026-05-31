# URL Shortener — TinyURL/Bitly

## Problem Statement

Long URLs are unwieldy to share in print, SMS, or speech. A URL shortener maps a short, user-friendly alias to a full URL. The system must handle billions of redirects per day, provide analytics on click patterns, support custom aliases, and remain available under massive read-heavy workloads.

## Requirements

### Functional
- Generate short URLs from long URLs via base62 encoding, hashing, or distributed ID generation
- Redirect short URLs to long URLs via HTTP 301 (permanent) or 302 (temporary) redirects
- Custom aliases — users can specify a vanity slug
- Optional expiration — URLs auto-delete after a configurable TTL
- Click analytics — track timestamp, referrer, user-agent, IP, geolocation per click
- Rate limit URL creation per user/IP

### Non-functional
- **Performance:** Redirect in < 10ms p99; 10k+ writes/sec, 100k+ reads/sec
- **Availability:** 99.99% uptime (read-heavy, cacheable)
- **Durability:** Mapping and analytics data must be persisted
- **Consistency:** Eventual consistency acceptable for analytics; strong consistency for mapping (a short URL must always resolve correctly)
- **Scalability:** Read path horizontally scalable via CDN + cache; write path via sharded DB + ID generation

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `ShortUrl` | Core mapping: short code → long URL, created date, expiry, owner |
| `ClickEvent` | One click record: timestamp, referrer, user-agent, IP, country |
| `IdGenerator` | Strategy interface for generating unique short codes |
| `UrlShortenerService` | Orchestrator: shorten, resolve, delete, list |
| `RedirectHandler` | Handles the HTTP redirect for a short code |
| `AnalyticsPipeline` | Processes click events asynchronously |

## Class Diagram

```mermaid
classDiagram
    class UrlShortenerService {
        -IdGenerator generator
        -UrlRepository repo
        -Cache cache
        -AnalyticsPipeline analytics
        +shorten(longUrl, alias, ttl) ShortUrl
        +resolve(shortCode) ShortUrl
        +delete(shortCode) void
        +getAnalytics(shortCode) List~ClickEvent~
    }

    class IdGenerator {
        <<interface>>
        +nextId() string
    }

    class Base62Generator {
        -AtomicLong counter
        -int nodeId
        +nextId() string
    }

    class UUIDGenerator {
        +nextId() string
    }

    class SnowflakeGenerator {
        -long timestamp
        -int nodeId
        -int sequence
        +nextId() string
    }

    class ShortUrl {
        +string shortCode
        +string longUrl
        +DateTime createdAt
        +DateTime expiresAt
        +string ownerId
        +bool isCustom
    }

    class UrlRepository {
        <<interface>>
        +save(url) void
        +findByShortCode(code) ShortUrl
        +deleteByShortCode(code) void
        +listByOwner(ownerId) List~ShortUrl~
    }

    class ClickEvent {
        +string shortCode
        +DateTime timestamp
        +string referrer
        +string userAgent
        +string ipAddress
        +string country
    }

    class Cache {
        <<interface>>
        +get(key) string
        +set(key, value, ttl) void
        +evict(key) void
    }

    class AnalyticsPipeline {
        +trackClick(event) void
        +getClicks(shortCode, from, to) List~ClickEvent~
        +getClickCount(shortCode) long
    }

    class RedirectHandler {
        -UrlShortenerService service
        +handleRedirect(shortCode) Response
    }

    UrlShortenerService --> IdGenerator : uses
    UrlShortenerService --> UrlRepository : persists
    UrlShortenerService --> Cache : caches
    UrlShortenerService --> AnalyticsPipeline : emits
    IdGenerator <|.. Base62Generator
    IdGenerator <|.. UUIDGenerator
    IdGenerator <|.. SnowflakeGenerator
    RedirectHandler --> UrlShortenerService : delegates
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Pluggable ID generation — `Base62Generator`, `UUIDGenerator`, `SnowflakeGenerator` — interchangeable via `IdGenerator` interface |
| **Proxy** | `RedirectHandler` acts as a proxy — the client hits the short domain, the proxy resolves and returns a redirect to the long URL |
| **Command** | `ClickEvent` is a command object queued for async processing |
| **Observer** | `AnalyticsPipeline` observes clicks by subscribing to events emitted from `RedirectHandler` |
| **Singleton** | `IdGenerator` (single process instance to guarantee uniqueness); `Cache` (shared process cache) |

## Implementation

### C++17

```cpp
#include <atomic>
#include <chrono>
#include <functional>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <random>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

// ============================================================
// Domain Types
// ============================================================

struct ShortUrl {
    std::string shortCode;
    std::string longUrl;
    long createdAt;            // epoch ms
    long expiresAt;            // 0 = never expires
    std::string ownerId;
    bool isCustom = false;
};

struct ClickEvent {
    std::string shortCode;
    long timestamp;
    std::string referrer;
    std::string userAgent;
    std::string ipAddress;
    std::string country;
};

// ============================================================
// ID Generator (Strategy)
// ============================================================

class IdGenerator {
public:
    virtual ~IdGenerator() = default;
    virtual std::string nextId() = 0;
};

static const std::string BASE62_CHARS =
    "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

std::string base62Encode(long value) {
    if (value == 0) return std::string(1, BASE62_CHARS[0]);
    std::string result;
    while (value > 0) {
        result = BASE62_CHARS[value % 62] + result;
        value /= 62;
    }
    return result;
}

class Base62Generator : public IdGenerator {
    std::atomic<long> counter_{0};
    int nodeId_;
    int epochOffset_;
public:
    Base62Generator(int nodeId, int epochOffset = 1700000000)
        : nodeId_(nodeId), epochOffset_(epochOffset) {
        auto now = std::chrono::system_clock::now();
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
            now.time_since_epoch()).count();
        counter_ = (ms - epochOffset) * 1000;
    }

    std::string nextId() override {
        long id = counter_.fetch_add(1, std::memory_order_relaxed);
        long combined = (id << 8) | (nodeId_ & 0xFF);
        return base62Encode(combined);
    }
};

class UUIDGenerator : public IdGenerator {
    std::mt19937_64 rng_;
public:
    UUIDGenerator() : rng_(std::random_device{}()) {}

    std::string nextId() override {
        uint64_t high = rng_();
        uint64_t low = rng_();
        // UUID v4 format
        char buf[37];
        snprintf(buf, sizeof(buf),
            "%08lx-%04lx-%04lx-%04lx-%012lx",
            (unsigned long)(high >> 32),
            (unsigned long)(high >> 16) & 0xFFFF,
            (unsigned long)(high & 0xFFFF) | 0x4000,
            (unsigned long)(low >> 48) | 0x8000,
            (unsigned long)(low & 0xFFFFFFFFFFFF));
        return std::string(buf);
    }
};

class SnowflakeGenerator : public IdGenerator {
    static constexpr long EPOCH = 1700000000000L; // ms
    static constexpr int NODE_BITS = 10;
    static constexpr int SEQUENCE_BITS = 12;
    static constexpr long MAX_NODE = (1L << NODE_BITS) - 1;
    static constexpr long MAX_SEQUENCE = (1L << SEQUENCE_BITS) - 1;

    int nodeId_;
    long lastTimestamp_ = -1;
    long sequence_ = 0;
    std::mutex mtx_;

    long currentTimestamp() {
        return std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
    }

public:
    SnowflakeGenerator(int nodeId) : nodeId_(nodeId & MAX_NODE) {}

    std::string nextId() override {
        std::lock_guard<std::mutex> lock(mtx_);
        long ts = currentTimestamp();
        if (ts < lastTimestamp_) {
            throw std::runtime_error("Clock moved backwards");
        }
        if (ts == lastTimestamp_) {
            sequence_ = (sequence_ + 1) & MAX_SEQUENCE;
            if (sequence_ == 0) {
                while (ts <= lastTimestamp_) {
                    ts = currentTimestamp();
                }
            }
        } else {
            sequence_ = 0;
        }
        lastTimestamp_ = ts;
        long id = ((ts - EPOCH) << (NODE_BITS + SEQUENCE_BITS))
                | (nodeId_ << SEQUENCE_BITS)
                | sequence_;
        return base62Encode(id);
    }
};

// ============================================================
// Repository (Interface)
// ============================================================

class UrlRepository {
public:
    virtual ~UrlRepository() = default;
    virtual void save(const ShortUrl& url) = 0;
    virtual std::optional<ShortUrl> findByShortCode(const std::string& code) = 0;
    virtual void deleteByShortCode(const std::string& code) = 0;
    virtual std::vector<ShortUrl> listByOwner(const std::string& ownerId) = 0;
};

class InMemoryUrlRepository : public UrlRepository {
    std::unordered_map<std::string, ShortUrl> store_;
    std::mutex mtx_;
public:
    void save(const ShortUrl& url) override {
        std::lock_guard<std::mutex> lock(mtx_);
        store_[url.shortCode] = url;
    }

    std::optional<ShortUrl> findByShortCode(const std::string& code) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = store_.find(code);
        if (it == store_.end()) return std::nullopt;
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        if (it->second.expiresAt > 0 && it->second.expiresAt < now) {
            store_.erase(it);
            return std::nullopt;
        }
        return it->second;
    }

    void deleteByShortCode(const std::string& code) override {
        std::lock_guard<std::mutex> lock(mtx_);
        store_.erase(code);
    }

    std::vector<ShortUrl> listByOwner(const std::string& ownerId) override {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<ShortUrl> result;
        for (const auto& [code, url] : store_) {
            if (url.ownerId == ownerId) result.push_back(url);
        }
        return result;
    }
};

// ============================================================
// Cache
// ============================================================

class Cache {
public:
    virtual ~Cache() = default;
    virtual std::optional<std::string> get(const std::string& key) = 0;
    virtual void set(const std::string& key, const std::string& value, long ttlMs) = 0;
    virtual void evict(const std::string& key) = 0;
};

class InMemoryCache : public Cache {
    struct Entry {
        std::string value;
        long expiresAt;
    };
    std::unordered_map<std::string, Entry> store_;
    std::mutex mtx_;
public:
    std::optional<std::string> get(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = store_.find(key);
        if (it == store_.end()) return std::nullopt;
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        if (now > it->second.expiresAt) {
            store_.erase(it);
            return std::nullopt;
        }
        return it->second.value;
    }

    void set(const std::string& key, const std::string& value, long ttlMs) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        store_[key] = {value, now + ttlMs};
    }

    void evict(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        store_.erase(key);
    }
};

// ============================================================
// Analytics Pipeline (Observer)
// ============================================================

class AnalyticsPipeline {
    std::vector<ClickEvent> buffer_;
    std::mutex mtx_;
    std::thread worker_;
    bool running_ = true;

    void process() {
        while (running_) {
            std::this_thread::sleep_for(std::chrono::seconds(1));
            std::vector<ClickEvent> batch;
            {
                std::lock_guard<std::mutex> lock(mtx_);
                batch.swap(buffer_);
            }
            for (const auto& event : batch) {
                persistClick(event);
            }
        }
    }

    void persistClick(const ClickEvent& event) {
        // In production, batch-write to ClickHouse / BigQuery / Kafka
    }

public:
    AnalyticsPipeline() {
        worker_ = std::thread(&AnalyticsPipeline::process, this);
    }

    ~AnalyticsPipeline() {
        running_ = false;
        worker_.join();
    }

    void trackClick(const ClickEvent& event) {
        std::lock_guard<std::mutex> lock(mtx_);
        buffer_.push_back(event);
    }
};

// ============================================================
// URL Shortener Service
// ============================================================

class UrlShortenerService {
    std::unique_ptr<IdGenerator> generator_;
    std::shared_ptr<UrlRepository> repo_;
    std::shared_ptr<Cache> cache_;
    std::shared_ptr<AnalyticsPipeline> analytics_;

public:
    UrlShortenerService(
        std::unique_ptr<IdGenerator> generator,
        std::shared_ptr<UrlRepository> repo,
        std::shared_ptr<Cache> cache,
        std::shared_ptr<AnalyticsPipeline> analytics)
        : generator_(std::move(generator))
        , repo_(std::move(repo))
        , cache_(std::move(cache))
        , analytics_(std::move(analytics)) {}

    ShortUrl shorten(const std::string& longUrl,
                     const std::string& alias = "",
                     long ttlSeconds = 0) {
        std::string code = alias.empty() ? generator_->nextId() : alias;
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        ShortUrl url{
            code,
            longUrl,
            now,
            ttlSeconds > 0 ? now + ttlSeconds * 1000 : 0,
            "anonymous",
            !alias.empty()
        };
        repo_->save(url);
        if (ttlSeconds > 0) {
            cache_->set("url:" + code, longUrl, ttlSeconds * 1000);
        } else {
            cache_->set("url:" + code, longUrl, 86400000); // 24h default
        }
        return url;
    }

    std::optional<ShortUrl> resolve(const std::string& shortCode) {
        auto cached = cache_->get("url:" + shortCode);
        if (cached.has_value()) {
            return ShortUrl{shortCode, cached.value(), 0, 0, "", false};
        }
        auto result = repo_->findByShortCode(shortCode);
        if (result.has_value()) {
            cache_->set("url:" + shortCode, result->longUrl,
                result->expiresAt > 0 ? result->expiresAt : 86400000);
        }
        return result;
    }

    void trackClick(const std::string& shortCode,
                    const std::string& referrer,
                    const std::string& userAgent,
                    const std::string& ip) {
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        ClickEvent event{shortCode, now, referrer, userAgent, ip, "Unknown"};
        analytics_->trackClick(event);
    }

    void deleteUrl(const std::string& shortCode) {
        repo_->deleteByShortCode(shortCode);
        cache_->evict("url:" + shortCode);
    }
};

// ============================================================
// Redirect Handler (Proxy)
// ============================================================

class RedirectHandler {
    std::shared_ptr<UrlShortenerService> service_;
public:
    explicit RedirectHandler(std::shared_ptr<UrlShortenerService> service)
        : service_(std::move(service)) {}

    struct RedirectResponse {
        int statusCode;          // 301 or 302
        std::string location;
        std::string error;
    };

    RedirectResponse handleRedirect(const std::string& shortCode,
                                    const std::string& referrer,
                                    const std::string& userAgent,
                                    const std::string& ip) {
        auto url = service_->resolve(shortCode);
        if (!url.has_value()) {
            return {404, "", "Short URL not found"};
        }
        service_->trackClick(shortCode, referrer, userAgent, ip);
        // 301 for permanent (most cases), 302 for custom aliases
        int status = url->isCustom ? 302 : 301;
        return {status, url->longUrl, ""};
    }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Domain Types
// ============================================================

const BASE62 = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz';

function base62Encode(value) {
    if (value === 0) return BASE62[0];
    let result = '';
    while (value > 0) {
        result = BASE62[value % 62] + result;
        value = Math.floor(value / 62);
    }
    return result;
}

// ============================================================
// ID Generators (Strategy)
// ============================================================

class IdGenerator {
    nextId() { throw new Error('Not implemented'); }
}

class Base62Generator extends IdGenerator {
    constructor(nodeId = 1, epochOffset = 1700000000) {
        super();
        this.counter = (Date.now() - epochOffset * 1000) * 1000;
        this.nodeId = nodeId;
    }

    nextId() {
        const id = this.counter++;
        const combined = (id << 8) | (this.nodeId & 0xFF);
        return base62Encode(combined);
    }
}

class UUIDGenerator extends IdGenerator {
    nextId() {
        return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
            const r = Math.random() * 16 | 0;
            return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
        });
    }
}

class SnowflakeGenerator extends IdGenerator {
    constructor(nodeId = 1) {
        super();
        this.epoch = 1700000000000;
        this.nodeId = nodeId & 0x3FF;
        this.sequence = 0;
        this.lastTimestamp = -1;
    }

    nextId() {
        let ts = Date.now();
        if (ts < this.lastTimestamp) {
            throw new Error('Clock moved backwards');
        }
        if (ts === this.lastTimestamp) {
            this.sequence = (this.sequence + 1) & 0xFFF;
            if (this.sequence === 0) {
                while (ts <= this.lastTimestamp) {
                    ts = Date.now();
                }
            }
        } else {
            this.sequence = 0;
        }
        this.lastTimestamp = ts;
        const id = ((ts - this.epoch) << 22)
                 | (this.nodeId << 12)
                 | this.sequence;
        return base62Encode(id);
    }
}

// ============================================================
// Repository
// ============================================================

class UrlRepository {
    save(url) { throw new Error('Not implemented'); }
    findByShortCode(code) { throw new Error('Not implemented'); }
    deleteByShortCode(code) { throw new Error('Not implemented'); }
    listByOwner(ownerId) { throw new Error('Not implemented'); }
}

class InMemoryUrlRepository extends UrlRepository {
    constructor() {
        super();
        this.store = new Map();
    }

    save(url) {
        this.store.set(url.shortCode, url);
    }

    findByShortCode(code) {
        const url = this.store.get(code);
        if (!url) return null;
        const now = Date.now();
        if (url.expiresAt > 0 && url.expiresAt < now) {
            this.store.delete(code);
            return null;
        }
        return url;
    }

    deleteByShortCode(code) {
        this.store.delete(code);
    }

    listByOwner(ownerId) {
        return Array.from(this.store.values())
            .filter(u => u.ownerId === ownerId);
    }
}

// ============================================================
// Cache
// ============================================================

class Cache {
    get(key) { throw new Error('Not implemented'); }
    set(key, value, ttlMs) { throw new Error('Not implemented'); }
    evict(key) { throw new Error('Not implemented'); }
}

class InMemoryCache extends Cache {
    constructor() {
        super();
        this.store = new Map();
    }

    get(key) {
        const entry = this.store.get(key);
        if (!entry) return null;
        if (Date.now() > entry.expiresAt) {
            this.store.delete(key);
            return null;
        }
        return entry.value;
    }

    set(key, value, ttlMs) {
        this.store.set(key, { value, expiresAt: Date.now() + ttlMs });
    }

    evict(key) {
        this.store.delete(key);
    }
}

// ============================================================
// Analytics Pipeline (Observer)
// ============================================================

class AnalyticsPipeline {
    constructor() {
        this.buffer = [];
        this.processing = false;
    }

    trackClick(event) {
        this.buffer.push(event);
        this.flush();
    }

    async flush() {
        if (this.processing) return;
        this.processing = true;
        while (this.buffer.length > 0) {
            const batch = this.buffer.splice(0, 100);
            await this.persistBatch(batch);
        }
        this.processing = false;
    }

    async persistBatch(batch) {
        // In production: POST to analytics service or Kafka
        console.log(`Analytics: ${batch.length} events`);
    }

    getClickCount(shortCode) {
        return this.buffer.filter(e => e.shortCode === shortCode).length;
    }
}

// ============================================================
// URL Shortener Service
// ============================================================

class UrlShortenerService {
    constructor(generator, repo, cache, analytics) {
        this.generator = generator;
        this.repo = repo;
        this.cache = cache;
        this.analytics = analytics;
    }

    shorten(longUrl, alias = '', ttlSeconds = 0) {
        const code = alias || this.generator.nextId();
        const now = Date.now();
        const url = {
            shortCode: code,
            longUrl,
            createdAt: now,
            expiresAt: ttlSeconds > 0 ? now + ttlSeconds * 1000 : 0,
            ownerId: 'anonymous',
            isCustom: !!alias
        };
        this.repo.save(url);
        const cacheTtl = ttlSeconds > 0 ? ttlSeconds * 1000 : 86400000;
        this.cache.set('url:' + code, longUrl, cacheTtl);
        return url;
    }

    resolve(shortCode) {
        const cached = this.cache.get('url:' + shortCode);
        if (cached) {
            return { shortCode, longUrl: cached, createdAt: 0, expiresAt: 0, ownerId: '', isCustom: false };
        }
        const url = this.repo.findByShortCode(shortCode);
        if (url) {
            const ttl = url.expiresAt > 0 ? url.expiresAt : 86400000;
            this.cache.set('url:' + shortCode, url.longUrl, ttl);
        }
        return url;
    }

    trackClick(shortCode, referrer, userAgent, ip) {
        const event = {
            shortCode,
            timestamp: Date.now(),
            referrer,
            userAgent,
            ipAddress: ip,
            country: 'Unknown'
        };
        this.analytics.trackClick(event);
    }

    deleteUrl(shortCode) {
        this.repo.deleteByShortCode(shortCode);
        this.cache.evict('url:' + shortCode);
    }
}

// ============================================================
// Redirect Handler (Proxy)
// ============================================================

class RedirectHandler {
    constructor(service) {
        this.service = service;
    }

    handleRedirect(shortCode, referrer, userAgent, ip) {
        const url = this.service.resolve(shortCode);
        if (!url) {
            return { statusCode: 404, location: '', error: 'Short URL not found' };
        }
        this.service.trackClick(shortCode, referrer, userAgent, ip);
        const statusCode = url.isCustom ? 302 : 301;
        return { statusCode, location: url.longUrl, error: '' };
    }
}
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

interface ShortUrl {
    shortCode: string;
    longUrl: string;
    createdAt: number;
    expiresAt: number;
    ownerId: string;
    isCustom: boolean;
}

interface ClickEvent {
    shortCode: string;
    timestamp: number;
    referrer: string;
    userAgent: string;
    ipAddress: string;
    country: string;
}

const BASE62 = '0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz';

function base62Encode(value: number): string {
    if (value === 0) return BASE62[0]!;
    let result = '';
    while (value > 0) {
        result = BASE62[value % 62] + result;
        value = Math.floor(value / 62);
    }
    return result;
}

// ============================================================
// ID Generators (Strategy)
// ============================================================

interface IdGenerator {
    nextId(): string;
}

class Base62Generator implements IdGenerator {
    private counter: number;
    private nodeId: number;

    constructor(nodeId: number = 1, epochOffset: number = 1700000000) {
        this.counter = (Date.now() - epochOffset * 1000) * 1000;
        this.nodeId = nodeId;
    }

    nextId(): string {
        const id = this.counter++;
        const combined = (id << 8) | (this.nodeId & 0xFF);
        return base62Encode(combined >>> 0);
    }
}

class UUIDGenerator implements IdGenerator {
    nextId(): string {
        return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, c => {
            const r = Math.random() * 16 | 0;
            return (c === 'x' ? r : (r & 0x3 | 0x8)).toString(16);
        });
    }
}

class SnowflakeGenerator implements IdGenerator {
    private epoch = 1700000000000;
    private nodeId: number;
    private sequence = 0;
    private lastTimestamp = -1;

    constructor(nodeId: number = 1) {
        this.nodeId = nodeId & 0x3FF;
    }

    nextId(): string {
        let ts = Date.now();
        if (ts < this.lastTimestamp) {
            throw new Error('Clock moved backwards');
        }
        if (ts === this.lastTimestamp) {
            this.sequence = (this.sequence + 1) & 0xFFF;
            if (this.sequence === 0) {
                while (ts <= this.lastTimestamp) { ts = Date.now(); }
            }
        } else {
            this.sequence = 0;
        }
        this.lastTimestamp = ts;
        const id = ((ts - this.epoch) << 22)
                 | (this.nodeId << 12)
                 | this.sequence;
        return base62Encode(id >>> 0);
    }
}

// ============================================================
// Repository
// ============================================================

interface UrlRepository {
    save(url: ShortUrl): void;
    findByShortCode(code: string): ShortUrl | null;
    deleteByShortCode(code: string): void;
    listByOwner(ownerId: string): ShortUrl[];
}

class InMemoryUrlRepository implements UrlRepository {
    private store = new Map<string, ShortUrl>();

    save(url: ShortUrl): void {
        this.store.set(url.shortCode, url);
    }

    findByShortCode(code: string): ShortUrl | null {
        const url = this.store.get(code);
        if (!url) return null;
        const now = Date.now();
        if (url.expiresAt > 0 && url.expiresAt < now) {
            this.store.delete(code);
            return null;
        }
        return url;
    }

    deleteByShortCode(code: string): void {
        this.store.delete(code);
    }

    listByOwner(ownerId: string): ShortUrl[] {
        return Array.from(this.store.values())
            .filter(u => u.ownerId === ownerId);
    }
}

// ============================================================
// Cache
// ============================================================

interface Cache {
    get(key: string): string | null;
    set(key: string, value: string, ttlMs: number): void;
    evict(key: string): void;
}

class InMemoryCache implements Cache {
    private store = new Map<string, { value: string; expiresAt: number }>();

    get(key: string): string | null {
        const entry = this.store.get(key);
        if (!entry) return null;
        if (Date.now() > entry.expiresAt) {
            this.store.delete(key);
            return null;
        }
        return entry.value;
    }

    set(key: string, value: string, ttlMs: number): void {
        this.store.set(key, { value, expiresAt: Date.now() + ttlMs });
    }

    evict(key: string): void {
        this.store.delete(key);
    }
}

// ============================================================
// Analytics Pipeline
// ============================================================

class AnalyticsPipeline {
    private buffer: ClickEvent[] = [];
    private processing = false;

    trackClick(event: ClickEvent): void {
        this.buffer.push(event);
        this.flush();
    }

    private async flush(): Promise<void> {
        if (this.processing) return;
        this.processing = true;
        while (this.buffer.length > 0) {
            const batch = this.buffer.splice(0, 100);
            await this.persistBatch(batch);
        }
        this.processing = false;
    }

    private async persistBatch(batch: ClickEvent[]): Promise<void> {
        // In production: POST to analytics service or Kafka
    }

    getClickCount(shortCode: string): number {
        return this.buffer.filter(e => e.shortCode === shortCode).length;
    }
}

// ============================================================
// URL Shortener Service
// ============================================================

class UrlShortenerService {
    constructor(
        private generator: IdGenerator,
        private repo: UrlRepository,
        private cache: Cache,
        private analytics: AnalyticsPipeline
    ) {}

    shorten(longUrl: string, alias: string = '', ttlSeconds: number = 0): ShortUrl {
        const code = alias || this.generator.nextId();
        const now = Date.now();
        const url: ShortUrl = {
            shortCode: code,
            longUrl,
            createdAt: now,
            expiresAt: ttlSeconds > 0 ? now + ttlSeconds * 1000 : 0,
            ownerId: 'anonymous',
            isCustom: !!alias
        };
        this.repo.save(url);
        const cacheTtl = ttlSeconds > 0 ? ttlSeconds * 1000 : 86400000;
        this.cache.set('url:' + code, longUrl, cacheTtl);
        return url;
    }

    resolve(shortCode: string): ShortUrl | null {
        const cached = this.cache.get('url:' + shortCode);
        if (cached) {
            return { shortCode, longUrl: cached, createdAt: 0, expiresAt: 0, ownerId: '', isCustom: false };
        }
        const url = this.repo.findByShortCode(shortCode);
        if (url) {
            const ttl = url.expiresAt > 0 ? url.expiresAt : 86400000;
            this.cache.set('url:' + shortCode, url.longUrl, ttl);
        }
        return url;
    }

    trackClick(shortCode: string, referrer: string, userAgent: string, ip: string): void {
        const event: ClickEvent = {
            shortCode,
            timestamp: Date.now(),
            referrer,
            userAgent,
            ipAddress: ip,
            country: 'Unknown'
        };
        this.analytics.trackClick(event);
    }

    deleteUrl(shortCode: string): void {
        this.repo.deleteByShortCode(shortCode);
        this.cache.evict('url:' + shortCode);
    }
}

// ============================================================
// Redirect Handler (Proxy)
// ============================================================

interface RedirectResponse {
    statusCode: number;
    location: string;
    error: string;
}

class RedirectHandler {
    constructor(private service: UrlShortenerService) {}

    handleRedirect(
        shortCode: string,
        referrer: string,
        userAgent: string,
        ip: string
    ): RedirectResponse {
        const url = this.service.resolve(shortCode);
        if (!url) {
            return { statusCode: 404, location: '', error: 'Short URL not found' };
        }
        this.service.trackClick(shortCode, referrer, userAgent, ip);
        const statusCode = url.isCustom ? 302 : 301;
        return { statusCode, location: url.longUrl, error: '' };
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Short as short.domain
    participant RH as RedirectHandler
    participant Svc as UrlShortenerService
    participant Cache
    participant Repo as UrlRepository
    participant Analytics

    Note over Client,Analytics: --- Shorten URL ---
    Client->>Short: POST /shorten?url=https://long.url/page
    Short->>Svc: shorten(longUrl, alias="", ttl=0)
    Svc->>Svc: generator.nextId() → "abc123"
    Svc->>Repo: save(ShortUrl{abc123, ...})
    Svc->>Cache: set("url:abc123", longUrl, 86400000)
    Svc-->>Short: ShortUrl{shortCode:"abc123"}
    Short-->>Client: 201 Created → https://short.domain/abc123

    Note over Client,Analytics: --- Redirect ---
    Client->>Short: GET /abc123
    Short->>RH: handleRedirect("abc123", referrer, UA, ip)
    RH->>Svc: resolve("abc123")
    Svc->>Cache: get("url:abc123")
    Cache-->>Svc: cache MISS → null

    Svc->>Repo: findByShortCode("abc123")
    Repo-->>Svc: ShortUrl{longUrl:"https://long.url/page"}
    Svc->>Cache: set("url:abc123", longUrl, 86400000)
    Svc-->>RH: ShortUrl

    RH->>Svc: trackClick("abc123", referrer, UA, ip)
    Svc->>Analytics: trackClick(event)

    RH-->>Short: 301 Redirect → https://long.url/page
    Short-->>Client: 301 Moved Permanently + Location header
    Client->>Long: GET https://long.url/page
```

## Extensibility

1. **New ID generation strategies** — Implement `IdGenerator` for hash-based (MD5/truncated), Bloom-filter-checked generation, or hashids.

2. **Custom slug validation** — Add a `SlugValidator` strategy (profanity filter, reserved-word check, minimum length) before saving.

3. **Click enrichment** — Extend `ClickEvent` with device type, OS, browser, language, and UTM parameters via middleware in `RedirectHandler`.

4. **Analytics destinations** — Swap `AnalyticsPipeline` backend from in-memory to Kafka, Kinesis, ClickHouse, or BigQuery without touching the service.

5. **Expiration strategies** — Add TTL-based, access-count-based, or last-access-based expiration via a scheduled sweeper or Redis TTL keys.

6. **Multi-tenant isolation** — Add `tenantId` to `ShortUrl` and `UrlRepository` queries; rate-limit per tenant with the `RateLimiter` pattern.

7. **QR code generation** — Add a `QrHandler` decorator that returns a QR PNG/SVG alongside the short URL.

8. **Bulk operations** — Add a `BulkShortenService` using `Command` pattern to queue and process batch shortening requests.
