# CDN — Content Delivery Network

## Problem Statement

Users worldwide experience high latency when fetching content from a single origin server. A Content Delivery Network (CDN) distributes content across geographically dispersed edge servers (PoPs), caching static and dynamic assets close to end users. The system must handle cache invalidation, route requests to the nearest edge, scale to millions of requests per second, and protect the origin from traffic spikes and DDoS attacks.

## Requirements

### Functional
- **Edge server distribution:** PoPs across global regions, each acting as a reverse proxy
- **Content caching:** Cache static files (HTML, JS, CSS, images, video) with TTL
- **Cache invalidation:** Purge by URL, by tag, or by cache group; propagate to all edges
- **Origin pull vs. push:** Pull-through caching (lazy fetch from origin) and proactive push
- **Geo-routing:** Route requests to the nearest healthy edge based on latency or geography
- **HTTPS termination:** TLS at the edge, with automatic certificate management
- **Cache hierarchy:** L1 (edge) → L2 (regional) → Origin shielding
- **Real-time analytics:** Per-URL hit rate, bandwidth, cache status, origin latency

### Non-functional
- **Performance:** P95 latency < 50ms for cache hits; < 200ms for cache misses
- **Availability:** 99.99% uptime with N+1 redundancy per PoP
- **Scalability:** 1M+ reqs/sec per edge; horizontal scale by adding PoPs
- **Consistency:** Stale-while-revalidate; invalidation propagates within seconds
- **Storage:** Each edge caches tens of TB; eviction on memory pressure

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `EdgeServer` | A cache node in a PoP; serves requests from its local cache |
| `OriginServer` | The authoritative backend that holds the original content |
| `CacheEntry` | Cached response with metadata (TTL, ETag, Last-Modified, tags) |
| `CacheStrategy` | Eviction policy: LRU, LFU, TTL-based |
| `RoutingStrategy` | Algorithm for selecting which edge serves a request |
| `InvalidationManager` | Accepts purge requests and propagates to all edges |
| `CacheHierarchy` | L1 edge → L2 regional → Origin; miss at L1 queries L2 before origin |
| `AnalyticsCollector` | Records per-request metrics (hit/miss, latency, bytes, status) |
| `DDoSProtection` | Rate limiting, WAF rules, challenge-based filtering |

## Class Diagram

```mermaid
classDiagram
    class EdgeServer {
        -string region
        -string popId
        -CacheStore cache
        -CacheHierarchy hierarchy
        +handleRequest(request) Response
        +purge(url) void
        +getMetrics() Metrics
    }

    class CacheStore {
        -Map~string, CacheEntry~ entries
        -CacheStrategy eviction
        +get(key) CacheEntry
        +put(key, entry) void
        +remove(key) void
        +clear() void
    }

    class CacheEntry {
        +string url
        +bytes data
        +string contentType
        +long ttl
        +long cachedAt
        +string eTag
        +string lastModified
        +List~string~ tags
        +int accessCount
        +isExpired() bool
    }

    class CacheStrategy {
        <<interface>>
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class LRUStrategy {
        -LinkedHashSet~string~ accessOrder
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class LFUStrategy {
        -Map~string, int~ frequencies
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class TTLBasedStrategy {
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class RoutingStrategy {
        <<interface>>
        +selectEdge(request, edges) EdgeServer
    }

    class GeoRouting {
        +Map~string, List~EdgeServer~~ regionMap
        +selectEdge(request, edges) EdgeServer
    }

    class LatencyRouting {
        -Map~string, long~ latencyTable
        +selectEdge(request, edges) EdgeServer
    }

    class HealthBasedRouting {
        +selectEdge(request, edges) EdgeServer
    }

    class CacheHierarchy {
        -EdgeServer localEdge
        -List~EdgeServer~ regionalEdges
        -OriginServer origin
        +fetch(url) Response
    }

    class OriginServer {
        -string host
        -int port
        -ConnectionPool pool
        +fetch(url) Response
        +healthCheck() bool
    }

    class InvalidationManager {
        -List~EdgeServer~ edges
        +purgeByUrl(url) void
        +purgeByTag(tag) void
        +purgeByGroup(group) void
        +propagate(invalidation) void
    }

    class InvalidationCommand {
        +string type
        +string pattern
        +long issuedAt
        +execute(edge) void
    }

    class AnalyticsCollector {
        -Map~string, Metric~ metrics
        +recordHit(url) void
        +recordMiss(url) void
        +recordLatency(url, ms) void
        +getReport() AnalyticsReport
    }

    class CDNFacade {
        -RoutingStrategy router
        -InvalidationManager invalidator
        -AnalyticsCollector analytics
        -DDoSProtection ddos
        +handle(request) Response
        +purge(url) void
        +getReport() AnalyticsReport
    }

    EdgeServer --> CacheStore : uses
    CacheStore --> CacheStrategy : evicts with
    CacheStrategy <|.. LRUStrategy
    CacheStrategy <|.. LFUStrategy
    CacheStrategy <|.. TTLBasedStrategy
    EdgeServer --> CacheHierarchy : cascades to
    CacheHierarchy --> OriginServer : origin pull
    CDNFacade --> RoutingStrategy : routes
    RoutingStrategy <|.. GeoRouting
    RoutingStrategy <|.. LatencyRouting
    RoutingStrategy <|.. HealthBasedRouting
    InvalidationManager --> EdgeServer : propagates to
    InvalidationManager --> InvalidationCommand : creates
    CDNFacade --> InvalidationManager : manages
    CDNFacade --> AnalyticsCollector : monitors
    CDNFacade --> DDoSProtection : filters
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Proxy** | Edge servers act as reverse proxies between client and origin |
| **Strategy (Routing)** | Pluggable routing — `GeoRouting`, `LatencyRouting`, `HealthBasedRouting` |
| **Strategy (Cache)** | Pluggable eviction — `LRU`, `LFU`, `TTLBased` |
| **Observer** | Invalidation events propagate from manager to all edge servers |
| **Facade** | `CDNFacade` provides a unified interface over routing, caching, invalidation, analytics, and DDoS |
| **Flyweight** | Shared `CacheEntry` metadata (content-type, headers) deduplicated across entries |
| **Singleton** | `OriginConnectionPool` — single pool of persistent connections per origin |
| **Command** | `InvalidationCommand` encapsulates a purge request for later execution on edge servers |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <functional>
#include <iostream>
#include <list>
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
// Cache Entry
// ============================================================

struct CacheEntry {
    std::string url;
    std::string data;
    std::string contentType;
    std::string eTag;
    std::string lastModified;
    std::vector<std::string> tags;
    long ttl;
    long cachedAt;
    int accessCount;

    CacheEntry() : ttl(0), cachedAt(0), accessCount(0) {}

    CacheEntry(std::string u, std::string d, long t, std::vector<std::string> ts = {})
        : url(std::move(u)), data(std::move(d)), ttl(t)
        , cachedAt(std::chrono::duration_cast<std::chrono::milliseconds>(
              std::chrono::system_clock::now().time_since_epoch()).count())
        , accessCount(0) {
        tags = std::move(ts);
    }

    bool isExpired() const {
        if (ttl == 0) return false;
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        return now > cachedAt + ttl;
    }

    void recordAccess() { ++accessCount; }
};

// ============================================================
// Cache Strategy (Strategy Pattern)
// ============================================================

class CacheStrategy {
public:
    virtual ~CacheStrategy() = default;
    virtual std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) = 0;
    virtual void onAccess(const std::string& key) = 0;
    virtual void onInsert(const std::string& key) = 0;
    virtual void onRemove(const std::string& key) = 0;
};

class LRUStrategy : public CacheStrategy {
    std::list<std::string> accessOrder_;
    std::unordered_map<std::string, std::list<std::string>::iterator> lookup_;
    std::mutex mtx_;
public:
    void onAccess(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = lookup_.find(key);
        if (it != lookup_.end()) accessOrder_.erase(it->second);
        accessOrder_.push_front(key);
        lookup_[key] = accessOrder_.begin();
    }

    void onInsert(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        accessOrder_.push_front(key);
        lookup_[key] = accessOrder_.begin();
    }

    void onRemove(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = lookup_.find(key);
        if (it != lookup_.end()) { accessOrder_.erase(it->second); lookup_.erase(it); }
    }

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>&) override {
        std::lock_guard<std::mutex> lock(mtx_);
        if (accessOrder_.empty()) return "";
        std::string victim = accessOrder_.back();
        accessOrder_.pop_back();
        lookup_.erase(victim);
        return victim;
    }
};

class LFUStrategy : public CacheStrategy {
    std::map<int, std::set<std::string>> freqBuckets_;
    std::unordered_map<std::string, int> frequencies_;
    std::mutex mtx_;
public:
    void onAccess(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto fit = frequencies_.find(key);
        int oldFreq = fit != frequencies_.end() ? fit->second : 0;
        int newFreq = oldFreq + 1;
        if (oldFreq > 0) freqBuckets_[oldFreq].erase(key);
        freqBuckets_[newFreq].insert(key);
        frequencies_[key] = newFreq;
    }

    void onInsert(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        freqBuckets_[1].insert(key);
        frequencies_[key] = 1;
    }

    void onRemove(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto fit = frequencies_.find(key);
        if (fit != frequencies_.end()) {
            freqBuckets_[fit->second].erase(key);
            if (freqBuckets_[fit->second].empty()) freqBuckets_.erase(fit->second);
            frequencies_.erase(fit);
        }
    }

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>&) override {
        std::lock_guard<std::mutex> lock(mtx_);
        if (freqBuckets_.empty()) return "";
        auto it = freqBuckets_.begin();
        if (it->second.empty()) return "";
        std::string victim = *it->second.begin();
        it->second.erase(it->second.begin());
        frequencies_.erase(victim);
        if (it->second.empty()) freqBuckets_.erase(it);
        return victim;
    }
};

class TTLBasedStrategy : public CacheStrategy {
public:
    void onAccess(const std::string&) override {}
    void onInsert(const std::string&) override {}
    void onRemove(const std::string&) override {}

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) override {
        std::string victim;
        long earliestExpiry = std::numeric_limits<long>::max();
        for (const auto& [key, entry] : entries) {
            if (entry.isExpired()) return key;
            if (entry.ttl > 0 && entry.cachedAt + entry.ttl < earliestExpiry) {
                earliestExpiry = entry.cachedAt + entry.ttl;
                victim = key;
            }
        }
        return victim;
    }
};

// ============================================================
// Cache Store (Flyweight)
// ============================================================

class CacheStore {
    std::unordered_map<std::string, CacheEntry> entries_;
    std::unique_ptr<CacheStrategy> eviction_;
    size_t maxBytes_;
    size_t currentBytes_ = 0;
    mutable std::shared_mutex mtx_;

    size_t entrySize(const CacheEntry& e) const {
        return e.url.size() + e.data.size() + e.contentType.size() + sizeof(CacheEntry);
    }

public:
    CacheStore(size_t maxBytes, std::unique_ptr<CacheStrategy> eviction)
        : maxBytes_(maxBytes), eviction_(std::move(eviction)) {}

    std::optional<CacheEntry> get(const std::string& key) {
        std::unique_lock lock(mtx_);
        auto it = entries_.find(key);
        if (it == entries_.end()) return std::nullopt;
        if (it->second.isExpired()) {
            eviction_->onRemove(key);
            currentBytes_ -= entrySize(it->second);
            entries_.erase(it);
            return std::nullopt;
        }
        it->second.recordAccess();
        eviction_->onAccess(key);
        return it->second;
    }

    void put(const std::string& key, const CacheEntry& entry) {
        std::unique_lock lock(mtx_);
        auto it = entries_.find(key);
        if (it != entries_.end()) {
            currentBytes_ -= entrySize(it->second);
            eviction_->onRemove(key);
            entries_.erase(it);
        }
        size_t size = entrySize(entry);
        while (currentBytes_ + size > maxBytes_ && !entries_.empty()) {
            std::string victim = eviction_->selectVictim(entries_);
            if (victim.empty()) break;
            auto vit = entries_.find(victim);
            if (vit != entries_.end()) {
                currentBytes_ -= entrySize(vit->second);
                eviction_->onRemove(victim);
                entries_.erase(vit);
            }
        }
        entries_[key] = entry;
        currentBytes_ += size;
        eviction_->onInsert(key);
    }

    void remove(const std::string& key) {
        std::unique_lock lock(mtx_);
        auto it = entries_.find(key);
        if (it != entries_.end()) {
            currentBytes_ -= entrySize(it->second);
            eviction_->onRemove(key);
            entries_.erase(it);
        }
    }

    void clear() {
        std::unique_lock lock(mtx_);
        entries_.clear();
        currentBytes_ = 0;
    }
};

// ============================================================
// Routing Strategy
// ============================================================

struct Request {
    std::string url;
    std::string clientIp;
    std::string region;
    std::string method;
};

struct Response {
    int statusCode;
    std::string body;
    std::string contentType;
    std::string eTag;
    bool fromCache;
};

class EdgeServer; // forward

class RoutingStrategy {
public:
    virtual ~RoutingStrategy() = default;
    virtual EdgeServer* selectEdge(const Request& req, const std::vector<EdgeServer*>& edges) = 0;
};

class GeoRouting : public RoutingStrategy {
    std::map<std::string, std::vector<EdgeServer*>> regionMap_;
public:
    explicit GeoRouting(std::map<std::string, std::vector<EdgeServer*>> m) : regionMap_(std::move(m)) {}

    EdgeServer* selectEdge(const Request& req, const std::vector<EdgeServer*>& edges) override {
        auto it = regionMap_.find(req.region);
        if (it != regionMap_.end() && !it->second.empty()) {
            return it->second[rand() % it->second.size()];
        }
        return edges.empty() ? nullptr : edges[rand() % edges.size()];
    }
};

class LatencyRouting : public RoutingStrategy {
    std::map<std::string, std::map<std::string, long>> latencyTable_; // clientRegion -> popId -> ms
public:
    EdgeServer* selectEdge(const Request& req, const std::vector<EdgeServer*>& edges) override {
        EdgeServer* best = nullptr;
        long bestLatency = std::numeric_limits<long>::max();
        auto regionIt = latencyTable_.find(req.region);
        if (regionIt == latencyTable_.end()) {
            return edges.empty() ? nullptr : edges[rand() % edges.size()];
        }
        for (auto* edge : edges) {
            auto popIt = regionIt->second.find(edge->getPopId());
            if (popIt != regionIt->second.end() && popIt->second < bestLatency) {
                bestLatency = popIt->second;
                best = edge;
            }
        }
        return best ? best : (edges.empty() ? nullptr : edges[0]);
    }

    void updateLatency(const std::string& region, const std::string& popId, long ms) {
        latencyTable_[region][popId] = ms;
    }
};

class HealthBasedRouting : public RoutingStrategy {
public:
    EdgeServer* selectEdge(const Request& req, const std::vector<EdgeServer*>& edges) override {
        std::vector<EdgeServer*> healthy;
        for (auto* e : edges) {
            if (e->isHealthy()) healthy.push_back(e);
        }
        return healthy.empty() ? nullptr : healthy[rand() % healthy.size()];
    }
};

// ============================================================
// Invalidation (Command + Observer)
// ============================================================

struct InvalidationCommand {
    enum Type { URL, TAG, GROUP, WILDCARD };
    Type type;
    std::string pattern;
    long issuedAt;

    bool matches(const CacheEntry& entry) const {
        switch (type) {
            case URL: return entry.url == pattern;
            case TAG: return std::find(entry.tags.begin(), entry.tags.end(), pattern) != entry.tags.end();
            case WILDCARD: {
                if (pattern.size() > 1 && pattern.back() == '*') {
                    std::string prefix = pattern.substr(0, pattern.size() - 1);
                    return entry.url.compare(0, prefix.size(), prefix) == 0;
                }
                return entry.url == pattern;
            }
            default: return false;
        }
    }

    void execute(CacheStore& store) const {
        // In production: iterate store entries and remove matches
    }
};

class InvalidationObserver {
public:
    virtual ~InvalidationObserver() = default;
    virtual void onInvalidation(const InvalidationCommand& cmd) = 0;
};

class EdgeServer; // forward

class InvalidationManager {
    std::vector<InvalidationObserver*> observers_;
    std::mutex mtx_;
public:
    void subscribe(InvalidationObserver* observer) {
        std::lock_guard<std::mutex> lock(mtx_);
        observers_.push_back(observer);
    }

    void unsubscribe(InvalidationObserver* observer) {
        std::lock_guard<std::mutex> lock(mtx_);
        observers_.erase(std::remove(observers_.begin(), observers_.end(), observer), observers_.end());
    }

    void purgeByUrl(const std::string& url) {
        InvalidationCommand cmd{InvalidationCommand::URL, url,
            std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count()};
        propagate(cmd);
    }

    void purgeByTag(const std::string& tag) {
        InvalidationCommand cmd{InvalidationCommand::TAG, tag,
            std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count()};
        propagate(cmd);
    }

    void purgeByWildcard(const std::string& pattern) {
        InvalidationCommand cmd{InvalidationCommand::WILDCARD, pattern,
            std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count()};
        propagate(cmd);
    }

    void propagate(const InvalidationCommand& cmd) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto* obs : observers_) {
            obs->onInvalidation(cmd);
        }
    }
};

// ============================================================
// Origin Server
// ============================================================

class OriginServer {
    std::string host_;
    int port_;
    std::mutex poolMtx_;
    int connectionCount_ = 0;

public:
    OriginServer(std::string host, int port) : host_(std::move(host)), port_(port) {}

    Response fetch(const std::string& url) {
        // In production: HTTP GET to origin with connection pooling
        Response resp;
        resp.statusCode = 200;
        resp.body = "<html>origin content for " + url + "</html>";
        resp.contentType = "text/html";
        return resp;
    }

    bool healthCheck() { return true; }
};

// ============================================================
// Cache Hierarchy (L1 -> L2 -> Origin)
// ============================================================

class CacheHierarchy {
    std::shared_ptr<CacheStore> l1_;
    std::shared_ptr<CacheStore> l2_;
    std::shared_ptr<OriginServer> origin_;
    std::mutex mtx_;

public:
    CacheHierarchy(std::shared_ptr<CacheStore> l1, std::shared_ptr<CacheStore> l2,
                   std::shared_ptr<OriginServer> origin)
        : l1_(std::move(l1)), l2_(std::move(l2)), origin_(std::move(origin)) {}

    Response fetch(const Request& req) {
        // Try L1
        auto l1Result = l1_->get(req.url);
        if (l1Result.has_value()) {
            Response r{200, l1Result->data, l1Result->contentType, l1Result->eTag, true};
            return r;
        }

        // Try L2
        auto l2Result = l2_->get(req.url);
        if (l2Result.has_value()) {
            l1_->put(req.url, l2Result.value());
            Response r{200, l2Result->data, l2Result->contentType, l2Result->eTag, true};
            return r;
        }

        // Origin pull
        Response originResp = origin_->fetch(req.url);
        CacheEntry entry(req.url, originResp.body, 3600000); // 1 hour default TTL
        entry.contentType = originResp.contentType;
        entry.eTag = originResp.eTag;
        l1_->put(req.url, entry);
        l2_->put(req.url, entry);
        originResp.fromCache = false;
        return originResp;
    }
};

// ============================================================
// Edge Server (Proxy + Observer)
// ============================================================

class EdgeServer : public InvalidationObserver {
    std::string popId_;
    std::string region_;
    std::shared_ptr<CacheStore> cache_;
    std::shared_ptr<CacheHierarchy> hierarchy_;
    std::atomic<bool> healthy_{true};
    std::atomic<long> totalRequests_{0};
    std::atomic<long> cacheHits_{0};

public:
    EdgeServer(std::string popId, std::string region,
               std::shared_ptr<CacheStore> cache,
               std::shared_ptr<CacheHierarchy> hierarchy)
        : popId_(std::move(popId)), region_(std::move(region))
        , cache_(std::move(cache)), hierarchy_(std::move(hierarchy)) {}

    Response handleRequest(const Request& req) {
        totalRequests_++;
        auto resp = hierarchy_->fetch(req);
        if (resp.fromCache) cacheHits_++;
        return resp;
    }

    void onInvalidation(const InvalidationCommand& cmd) override {
        cmd.execute(*cache_);
    }

    void setHealthy(bool h) { healthy_ = h; }
    bool isHealthy() const { return healthy_.load(); }
    const std::string& getPopId() const { return popId_; }
    const std::string& getRegion() const { return region_; }
    double getHitRate() const {
        auto total = totalRequests_.load();
        return total > 0 ? static_cast<double>(cacheHits_.load()) / total : 0.0;
    }
};

// ============================================================
// CDN Facade
// ============================================================

class CDNFacade {
    std::vector<std::unique_ptr<EdgeServer>> edges_;
    std::unique_ptr<RoutingStrategy> router_;
    InvalidationManager invalidator_;
    std::shared_ptr<OriginServer> origin_;
    std::shared_ptr<CacheStore> l2Cache_;
    std::mutex mtx_;

public:
    CDNFacade(std::shared_ptr<OriginServer> origin)
        : origin_(std::move(origin)) {
        l2Cache_ = std::make_shared<CacheStore>(10ULL * 1024 * 1024 * 1024,
                                                 std::make_unique<LRUStrategy>()); // 10 GB L2
    }

    EdgeServer* addEdge(const std::string& popId, const std::string& region, size_t cacheSizeMB) {
        auto l1 = std::make_shared<CacheStore>(cacheSizeMB * 1024ULL * 1024ULL,
                                                std::make_unique<LRUStrategy>());
        auto hierarchy = std::make_shared<CacheHierarchy>(l1, l2Cache_, origin_);
        auto edge = std::make_unique<EdgeServer>(popId, region, l1, hierarchy);
        EdgeServer* ptr = edge.get();
        invalidator_.subscribe(ptr);
        std::lock_guard<std::mutex> lock(mtx_);
        edges_.push_back(std::move(edge));
        return ptr;
    }

    void setRoutingStrategy(std::unique_ptr<RoutingStrategy> router) {
        router_ = std::move(router);
    }

    Response handle(const Request& req) {
        std::vector<EdgeServer*> edgePtrs;
        {
            std::lock_guard<std::mutex> lock(mtx_);
            for (const auto& e : edges_) edgePtrs.push_back(e.get());
        }

        EdgeServer* edge = router_ ? router_->selectEdge(req, edgePtrs) : nullptr;
        if (!edge) {
            return Response{503, "No available edge servers", "text/plain", "", false};
        }
        return edge->handleRequest(req);
    }

    void purge(const std::string& url) { invalidator_.purgeByUrl(url); }
    void purgeTag(const std::string& tag) { invalidator_.purgeByTag(tag); }
    void purgeWildcard(const std::string& pattern) { invalidator_.purgeByWildcard(pattern); }
    InvalidationManager& getInvalidator() { return invalidator_; }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Cache Entry
// ============================================================

class CacheEntry {
    constructor(url, data, ttl, tags = []) {
        this.url = url;
        this.data = data;
        this.contentType = '';
        this.eTag = '';
        this.lastModified = '';
        this.tags = tags;
        this.ttl = ttl;
        this.cachedAt = Date.now();
        this.accessCount = 0;
    }

    isExpired() {
        return this.ttl > 0 && Date.now() > this.cachedAt + this.ttl;
    }

    recordAccess() { this.accessCount++; }
}

// ============================================================
// Cache Strategy
// ============================================================

class CacheStrategy {
    selectVictim(entries) { throw new Error('Not implemented'); }
    onAccess(key) {}
    onInsert(key) {}
    onRemove(key) {}
}

class LRUStrategy extends CacheStrategy {
    constructor() {
        super();
        this.accessOrder = new Map();
    }

    onAccess(key) {
        this.accessOrder.delete(key);
        this.accessOrder.set(key, Date.now());
    }

    onInsert(key) { this.accessOrder.set(key, Date.now()); }
    onRemove(key) { this.accessOrder.delete(key); }

    selectVictim(entries) {
        const it = this.accessOrder.keys().next();
        if (it.done) return '';
        const victim = it.value;
        this.accessOrder.delete(victim);
        return victim;
    }
}

class LFUStrategy extends CacheStrategy {
    constructor() {
        super();
        this.frequencies = new Map();
    }

    onAccess(key) {
        this.frequencies.set(key, (this.frequencies.get(key) || 0) + 1);
    }

    onInsert(key) { this.frequencies.set(key, 1); }
    onRemove(key) { this.frequencies.delete(key); }

    selectVictim(entries) {
        let minFreq = Infinity;
        let victim = '';
        for (const [key, freq] of this.frequencies) {
            if (entries.has(key) && freq < minFreq) {
                minFreq = freq;
                victim = key;
            }
        }
        if (victim) this.frequencies.delete(victim);
        return victim;
    }
}

class TTLBasedStrategy extends CacheStrategy {
    selectVictim(entries) {
        let victim = '';
        let earliestExpiry = Infinity;
        for (const [key, entry] of entries) {
            if (entry.isExpired()) return key;
            const exp = entry.cachedAt + entry.ttl;
            if (entry.ttl > 0 && exp < earliestExpiry) {
                earliestExpiry = exp;
                victim = key;
            }
        }
        return victim;
    }
}

// ============================================================
// Cache Store
// ============================================================

class CacheStore {
    constructor(maxBytes, eviction) {
        this.entries = new Map();
        this.eviction = eviction;
        this.maxBytes = maxBytes;
        this.currentBytes = 0;
    }

    entrySize(entry) {
        return entry.url.length + entry.data.length + entry.contentType.length + 256;
    }

    get(key) {
        const entry = this.entries.get(key);
        if (!entry) return null;
        if (entry.isExpired()) {
            this.eviction.onRemove(key);
            this.currentBytes -= this.entrySize(entry);
            this.entries.delete(key);
            return null;
        }
        entry.recordAccess();
        this.eviction.onAccess(key);
        return entry;
    }

    put(key, entry) {
        if (this.entries.has(key)) {
            const old = this.entries.get(key);
            this.currentBytes -= this.entrySize(old);
            this.eviction.onRemove(key);
            this.entries.delete(key);
        }
        const size = this.entrySize(entry);
        while (this.currentBytes + size > this.maxBytes && this.entries.size > 0) {
            const victim = this.eviction.selectVictim(this.entries);
            if (!victim) break;
            const vEntry = this.entries.get(victim);
            if (vEntry) {
                this.currentBytes -= this.entrySize(vEntry);
                this.entries.delete(victim);
            }
        }
        this.entries.set(key, entry);
        this.currentBytes += size;
        this.eviction.onInsert(key);
    }

    remove(key) {
        const entry = this.entries.get(key);
        if (entry) {
            this.currentBytes -= this.entrySize(entry);
            this.eviction.onRemove(key);
            this.entries.delete(key);
        }
    }

    clear() {
        this.entries.clear();
        this.currentBytes = 0;
    }
}

// ============================================================
// Routing Strategy
// ============================================================

class RoutingStrategy {
    selectEdge(req, edges) { throw new Error('Not implemented'); }
}

class GeoRouting extends RoutingStrategy {
    constructor(regionMap) {
        super();
        this.regionMap = regionMap;
    }

    selectEdge(req, edges) {
        const regionEdges = this.regionMap[req.region];
        if (regionEdges && regionEdges.length > 0) {
            return regionEdges[Math.floor(Math.random() * regionEdges.length)];
        }
        return edges.length > 0 ? edges[Math.floor(Math.random() * edges.length)] : null;
    }
}

class LatencyRouting extends RoutingStrategy {
    constructor() {
        super();
        this.latencyTable = {}; // region -> popId -> ms
    }

    updateLatency(region, popId, ms) {
        if (!this.latencyTable[region]) this.latencyTable[region] = {};
        this.latencyTable[region][popId] = ms;
    }

    selectEdge(req, edges) {
        const regionData = this.latencyTable[req.region];
        if (!regionData) return edges[Math.floor(Math.random() * edges.length)];

        let best = null;
        let bestLatency = Infinity;
        for (const edge of edges) {
            const lat = regionData[edge.popId];
            if (lat !== undefined && lat < bestLatency) {
                bestLatency = lat;
                best = edge;
            }
        }
        return best || edges[0];
    }
}

class HealthBasedRouting extends RoutingStrategy {
    selectEdge(req, edges) {
        const healthy = edges.filter(e => e.isHealthy());
        return healthy.length > 0 ? healthy[Math.floor(Math.random() * healthy.length)] : null;
    }
}

// ============================================================
// Invalidation
// ============================================================

class InvalidationCommand {
    constructor(type, pattern) {
        this.type = type; // 'URL' | 'TAG' | 'WILDCARD'
        this.pattern = pattern;
        this.issuedAt = Date.now();
    }

    matches(entry) {
        if (this.type === 'URL') return entry.url === this.pattern;
        if (this.type === 'TAG') return entry.tags.includes(this.pattern);
        if (this.type === 'WILDCARD') {
            if (this.pattern.endsWith('*')) {
                return entry.url.startsWith(this.pattern.slice(0, -1));
            }
            return entry.url === this.pattern;
        }
        return false;
    }
}

class InvalidationManager {
    constructor() {
        this.observers = [];
    }

    subscribe(observer) { this.observers.push(observer); }
    unsubscribe(observer) {
        this.observers = this.observers.filter(o => o !== observer);
    }

    purgeByUrl(url) { this.propagate(new InvalidationCommand('URL', url)); }
    purgeByTag(tag) { this.propagate(new InvalidationCommand('TAG', tag)); }
    purgeByWildcard(pattern) { this.propagate(new InvalidationCommand('WILDCARD', pattern)); }

    propagate(cmd) {
        for (const obs of this.observers) obs.onInvalidation(cmd);
    }
}

// ============================================================
// Cache Hierarchy
// ============================================================

class CacheHierarchy {
    constructor(l1, l2, origin) {
        this.l1 = l1;
        this.l2 = l2;
        this.origin = origin;
    }

    fetch(req) {
        // L1 lookup
        const l1Result = this.l1.get(req.url);
        if (l1Result) {
            return { statusCode: 200, body: l1Result.data, contentType: l1Result.contentType, fromCache: true };
        }

        // L2 lookup
        const l2Result = this.l2.get(req.url);
        if (l2Result) {
            this.l1.put(req.url, l2Result);
            return { statusCode: 200, body: l2Result.data, contentType: l2Result.contentType, fromCache: true };
        }

        // Origin pull
        const originResp = this.origin.fetch(req.url);
        const entry = new CacheEntry(req.url, originResp.body, 3600000);
        entry.contentType = originResp.contentType;
        entry.eTag = originResp.eTag;
        this.l1.put(req.url, entry);
        this.l2.put(req.url, entry);
        return { ...originResp, fromCache: false };
    }
}

// ============================================================
// Origin Server
// ============================================================

class OriginServer {
    constructor(host, port) {
        this.host = host;
        this.port = port;
    }

    fetch(url) {
        // In production: actual HTTP request
        return {
            statusCode: 200,
            body: `<html>origin content for ${url}</html>`,
            contentType: 'text/html',
            eTag: `"${Date.now()}"`,
        };
    }

    healthCheck() { return true; }
}

// ============================================================
// Edge Server (Proxy + Observer)
// ============================================================

class EdgeServer {
    constructor(popId, region, cache, hierarchy) {
        this.popId = popId;
        this.region = region;
        this.cache = cache;
        this.hierarchy = hierarchy;
        this.healthy = true;
        this.totalRequests = 0;
        this.cacheHits = 0;
    }

    handleRequest(req) {
        this.totalRequests++;
        const resp = this.hierarchy.fetch(req);
        if (resp.fromCache) this.cacheHits++;
        return resp;
    }

    onInvalidation(cmd) {
        // In production: scan cache and remove matching entries
        for (const [key, entry] of this.cache.entries) {
            if (cmd.matches(entry)) {
                this.cache.remove(key);
            }
        }
    }

    isHealthy() { return this.healthy; }
    setHealthy(h) { this.healthy = h; }
    getHitRate() { return this.totalRequests > 0 ? this.cacheHits / this.totalRequests : 0; }
}

// ============================================================
// CDN Facade
// ============================================================

class CDNFacade {
    constructor(origin) {
        this.origin = origin;
        this.edges = [];
        this.router = null;
        this.invalidator = new InvalidationManager();
        this.l2Cache = new CacheStore(10 * 1024 * 1024 * 1024, new LRUStrategy()); // 10 GB L2
    }

    addEdge(popId, region, cacheSizeMB) {
        const l1 = new CacheStore(cacheSizeMB * 1024 * 1024, new LRUStrategy());
        const hierarchy = new CacheHierarchy(l1, this.l2Cache, this.origin);
        const edge = new EdgeServer(popId, region, l1, hierarchy);
        this.invalidator.subscribe(edge);
        this.edges.push(edge);
        return edge;
    }

    setRoutingStrategy(router) { this.router = router; }

    handle(req) {
        const edge = this.router
            ? this.router.selectEdge(req, this.edges)
            : this.edges[Math.floor(Math.random() * this.edges.length)];

        if (!edge) {
            return { statusCode: 503, body: 'No available edge servers', contentType: 'text/plain', fromCache: false };
        }
        return edge.handleRequest(req);
    }

    purge(url) { this.invalidator.purgeByUrl(url); }
    purgeTag(tag) { this.invalidator.purgeByTag(tag); }
    purgeWildcard(pattern) { this.invalidator.purgeByWildcard(pattern); }
}
```

### TypeScript

```typescript
// ============================================================
// Cache Entry
// ============================================================

class CacheEntry {
    contentType: string = '';
    eTag: string = '';
    lastModified: string = '';
    cachedAt: number;
    accessCount: number = 0;

    constructor(
        public url: string,
        public data: string,
        public ttl: number,
        public tags: string[] = []
    ) {
        this.cachedAt = Date.now();
    }

    isExpired(): boolean {
        return this.ttl > 0 && Date.now() > this.cachedAt + this.ttl;
    }

    recordAccess(): void { this.accessCount++; }
}

// ============================================================
// Cache Strategy
// ============================================================

interface CacheStrategy {
    selectVictim(entries: Map<string, CacheEntry>): string;
    onAccess(key: string): void;
    onInsert(key: string): void;
    onRemove(key: string): void;
}

class LRUStrategy implements CacheStrategy {
    private accessOrder: Map<string, number> = new Map();

    onAccess(key: string): void {
        this.accessOrder.delete(key);
        this.accessOrder.set(key, Date.now());
    }

    onInsert(key: string): void { this.accessOrder.set(key, Date.now()); }
    onRemove(key: string): void { this.accessOrder.delete(key); }

    selectVictim(_entries: Map<string, CacheEntry>): string {
        const it = this.accessOrder.keys().next();
        if (it.done) return '';
        const victim = it.value;
        this.accessOrder.delete(victim);
        return victim;
    }
}

class LFUStrategy implements CacheStrategy {
    private frequencies: Map<string, number> = new Map();

    onAccess(key: string): void {
        this.frequencies.set(key, (this.frequencies.get(key) ?? 0) + 1);
    }

    onInsert(key: string): void { this.frequencies.set(key, 1); }
    onRemove(key: string): void { this.frequencies.delete(key); }

    selectVictim(entries: Map<string, CacheEntry>): string {
        let minFreq = Infinity;
        let victim = '';
        for (const [key, freq] of this.frequencies) {
            if (entries.has(key) && freq < minFreq) {
                minFreq = freq;
                victim = key;
            }
        }
        if (victim) this.frequencies.delete(victim);
        return victim;
    }
}

class TTLBasedStrategy implements CacheStrategy {
    onAccess(_key: string): void {}
    onInsert(_key: string): void {}
    onRemove(_key: string): void {}

    selectVictim(entries: Map<string, CacheEntry>): string {
        let victim = '';
        let earliestExpiry = Infinity;
        for (const [key, entry] of entries) {
            if (entry.isExpired()) return key;
            const exp = entry.cachedAt + entry.ttl;
            if (entry.ttl > 0 && exp < earliestExpiry) {
                earliestExpiry = exp;
                victim = key;
            }
        }
        return victim;
    }
}

// ============================================================
// Cache Store
// ============================================================

class CacheStore {
    private entries: Map<string, CacheEntry> = new Map();
    private currentBytes: number = 0;

    constructor(
        private maxBytes: number,
        private eviction: CacheStrategy
    ) {}

    private entrySize(entry: CacheEntry): number {
        return entry.url.length + entry.data.length + entry.contentType.length + 256;
    }

    get(key: string): CacheEntry | null {
        const entry = this.entries.get(key);
        if (!entry) return null;
        if (entry.isExpired()) {
            this.eviction.onRemove(key);
            this.currentBytes -= this.entrySize(entry);
            this.entries.delete(key);
            return null;
        }
        entry.recordAccess();
        this.eviction.onAccess(key);
        return entry;
    }

    put(key: string, entry: CacheEntry): void {
        if (this.entries.has(key)) {
            const old = this.entries.get(key)!;
            this.currentBytes -= this.entrySize(old);
            this.eviction.onRemove(key);
            this.entries.delete(key);
        }
        const size = this.entrySize(entry);
        while (this.currentBytes + size > this.maxBytes && this.entries.size > 0) {
            const victim = this.eviction.selectVictim(this.entries);
            if (!victim) break;
            const vEntry = this.entries.get(victim);
            if (vEntry) {
                this.currentBytes -= this.entrySize(vEntry);
                this.entries.delete(victim);
            }
        }
        this.entries.set(key, entry);
        this.currentBytes += size;
        this.eviction.onInsert(key);
    }

    remove(key: string): void {
        const entry = this.entries.get(key);
        if (entry) {
            this.currentBytes -= this.entrySize(entry);
            this.eviction.onRemove(key);
            this.entries.delete(key);
        }
    }

    clear(): void {
        this.entries.clear();
        this.currentBytes = 0;
    }

    get size(): number { return this.entries.size; }
}

// ============================================================
// Request / Response
// ============================================================

interface Request {
    url: string;
    clientIp: string;
    region: string;
    method: string;
}

interface Response {
    statusCode: number;
    body: string;
    contentType: string;
    eTag?: string;
    fromCache: boolean;
}

// ============================================================
// Routing Strategy
// ============================================================

interface RoutingStrategy {
    selectEdge(req: Request, edges: EdgeServer[]): EdgeServer | null;
}

class GeoRouting implements RoutingStrategy {
    constructor(private regionMap: Record<string, EdgeServer[]>) {}

    selectEdge(req: Request, edges: EdgeServer[]): EdgeServer | null {
        const regionEdges = this.regionMap[req.region];
        if (regionEdges && regionEdges.length > 0) {
            return regionEdges[Math.floor(Math.random() * regionEdges.length)];
        }
        return edges.length > 0 ? edges[Math.floor(Math.random() * edges.length)] : null;
    }
}

class LatencyRouting implements RoutingStrategy {
    private latencyTable: Record<string, Record<string, number>> = {};

    updateLatency(region: string, popId: string, ms: number): void {
        if (!this.latencyTable[region]) this.latencyTable[region] = {};
        this.latencyTable[region][popId] = ms;
    }

    selectEdge(req: Request, edges: EdgeServer[]): EdgeServer | null {
        const regionData = this.latencyTable[req.region];
        if (!regionData) return edges[Math.floor(Math.random() * edges.length)] ?? null;

        let best: EdgeServer | null = null;
        let bestLatency = Infinity;
        for (const edge of edges) {
            const lat = regionData[edge.popId];
            if (lat !== undefined && lat < bestLatency) {
                bestLatency = lat;
                best = edge;
            }
        }
        return best ?? edges[0] ?? null;
    }
}

class HealthBasedRouting implements RoutingStrategy {
    selectEdge(_req: Request, edges: EdgeServer[]): EdgeServer | null {
        const healthy = edges.filter(e => e.isHealthy());
        return healthy.length > 0
            ? healthy[Math.floor(Math.random() * healthy.length)]
            : null;
    }
}

// ============================================================
// Invalidation
// ============================================================

class InvalidationCommand {
    readonly issuedAt: number;

    constructor(
        public type: 'URL' | 'TAG' | 'WILDCARD',
        public pattern: string
    ) {
        this.issuedAt = Date.now();
    }

    matches(entry: CacheEntry): boolean {
        if (this.type === 'URL') return entry.url === this.pattern;
        if (this.type === 'TAG') return entry.tags.includes(this.pattern);
        if (this.type === 'WILDCARD') {
            if (this.pattern.endsWith('*')) {
                return entry.url.startsWith(this.pattern.slice(0, -1));
            }
            return entry.url === this.pattern;
        }
        return false;
    }
}

interface InvalidationObserver {
    onInvalidation(cmd: InvalidationCommand): void;
}

class InvalidationManager {
    private observers: InvalidationObserver[] = [];

    subscribe(observer: InvalidationObserver): void {
        this.observers.push(observer);
    }

    unsubscribe(observer: InvalidationObserver): void {
        this.observers = this.observers.filter(o => o !== observer);
    }

    purgeByUrl(url: string): void {
        this.propagate(new InvalidationCommand('URL', url));
    }

    purgeByTag(tag: string): void {
        this.propagate(new InvalidationCommand('TAG', tag));
    }

    purgeByWildcard(pattern: string): void {
        this.propagate(new InvalidationCommand('WILDCARD', pattern));
    }

    private propagate(cmd: InvalidationCommand): void {
        for (const obs of this.observers) obs.onInvalidation(cmd);
    }
}

// ============================================================
// Origin Server
// ============================================================

class OriginServer {
    constructor(public host: string, public port: number) {}

    fetch(url: string): Response {
        return {
            statusCode: 200,
            body: `<html>origin content for ${url}</html>`,
            contentType: 'text/html',
            eTag: `"${Date.now()}"`,
            fromCache: false,
        };
    }

    healthCheck(): boolean { return true; }
}

// ============================================================
// Cache Hierarchy
// ============================================================

class CacheHierarchy {
    constructor(
        private l1: CacheStore,
        private l2: CacheStore,
        private origin: OriginServer
    ) {}

    fetch(req: Request): Response {
        const l1Result = this.l1.get(req.url);
        if (l1Result) {
            return { statusCode: 200, body: l1Result.data, contentType: l1Result.contentType, fromCache: true };
        }

        const l2Result = this.l2.get(req.url);
        if (l2Result) {
            this.l1.put(req.url, l2Result);
            return { statusCode: 200, body: l2Result.data, contentType: l2Result.contentType, fromCache: true };
        }

        const originResp = this.origin.fetch(req.url);
        const entry = new CacheEntry(req.url, originResp.body, 3_600_000);
        entry.contentType = originResp.contentType;
        entry.eTag = originResp.eTag ?? '';
        this.l1.put(req.url, entry);
        this.l2.put(req.url, entry);
        return { ...originResp, fromCache: false };
    }
}

// ============================================================
// Edge Server (Proxy + Observer)
// ============================================================

class EdgeServer implements InvalidationObserver {
    private healthy: boolean = true;
    private totalRequests: number = 0;
    private cacheHits: number = 0;

    constructor(
        public popId: string,
        public region: string,
        private cache: CacheStore,
        private hierarchy: CacheHierarchy
    ) {}

    handleRequest(req: Request): Response {
        this.totalRequests++;
        const resp = this.hierarchy.fetch(req);
        if (resp.fromCache) this.cacheHits++;
        return resp;
    }

    onInvalidation(cmd: InvalidationCommand): void {
        for (const [key, entry] of this.cache['entries']) {
            if (cmd.matches(entry)) this.cache.remove(key);
        }
    }

    isHealthy(): boolean { return this.healthy; }
    setHealthy(h: boolean): void { this.healthy = h; }
    getHitRate(): number { return this.totalRequests > 0 ? this.cacheHits / this.totalRequests : 0; }
}

// ============================================================
// CDN Facade
// ============================================================

class CDNFacade {
    private edges: EdgeServer[] = [];
    private router: RoutingStrategy | null = null;
    readonly invalidator: InvalidationManager = new InvalidationManager();
    private l2Cache: CacheStore;

    constructor(private origin: OriginServer) {
        this.l2Cache = new CacheStore(10 * 1024 * 1024 * 1024, new LRUStrategy());
    }

    addEdge(popId: string, region: string, cacheSizeMB: number): EdgeServer {
        const l1 = new CacheStore(cacheSizeMB * 1024 * 1024, new LRUStrategy());
        const hierarchy = new CacheHierarchy(l1, this.l2Cache, this.origin);
        const edge = new EdgeServer(popId, region, l1, hierarchy);
        this.invalidator.subscribe(edge);
        this.edges.push(edge);
        return edge;
    }

    setRoutingStrategy(router: RoutingStrategy): void { this.router = router; }

    handle(req: Request): Response {
        const edge = this.router
            ? this.router.selectEdge(req, this.edges)
            : this.edges[Math.floor(Math.random() * this.edges.length)] ?? null;

        if (!edge) {
            return { statusCode: 503, body: 'No available edge servers', contentType: 'text/plain', fromCache: false };
        }
        return edge.handleRequest(req);
    }

    purge(url: string): void { this.invalidator.purgeByUrl(url); }
    purgeTag(tag: string): void { this.invalidator.purgeByTag(tag); }
    purgeWildcard(pattern: string): void { this.invalidator.purgeByWildcard(pattern); }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant CDN as CDNFacade
    participant Router as RoutingStrategy
    participant Edge as EdgeServer (L1)
    participant L2 as Regional Cache
    participant Origin
    participant Inval as InvalidationManager

    Note over Client,Inval: --- Cache Hit at L1 (nearest edge) ---
    Client->>CDN: GET /images/banner.png
    CDN->>Router: selectEdge(request, edges)
    Router-->>CDN: Edge-US-East (5ms latency)
    CDN->>Edge: handleRequest(req)
    Edge->>Edge: L1 cache lookup
    Edge-->>Edge: cache HIT → return cached
    Edge-->>CDN: 200 OK (from cache)
    CDN-->>Client: 200 OK (from cache) [P95: 12ms]

    Note over Client,Inval: --- Cache Miss → Pull Through ---
    Client->>CDN: GET /js/app.js
    CDN->>Edge: handleRequest(req)
    Edge->>Edge: L1 miss
    Edge->>L2: fetch(req.url)
    L2-->>Edge: miss too
    Edge->>Origin: GET /js/app.js
    Origin-->>Edge: 200 OK (body, ETag, TTL=1h)
    Edge->>Edge: store in L1
    Edge->>L2: store in L2
    Edge-->>CDN: 200 OK (from origin)
    CDN-->>Client: 200 OK [P95: 180ms]

    Note over Client,Inval: --- Cache Invalidation Propagation ---
    Admin->>Inval: purgeByTag("version-2")
    Inval->>Inval: create InvalidationCommand(TAG, "version-2")
    Inval->>Edge: onInvalidation(cmd)
    Inval->>Edge-US-East: onInvalidation(cmd)
    Inval->>Edge-EU-West: onInvalidation(cmd)
    Inval->>Edge-APAC: onInvalidation(cmd)
    Edge->>Edge: scan cache, remove entries with tag
    Edge-->>Inval: done

    Note over Client,Inval: --- Health-Based Failover ---
    Client->>CDN: GET /video/stream.m3u8
    CDN->>Router: HealthBasedRouting
    Router->>Edge-US-East: isHealthy?
    Edge-US-East-->>Router: false (down)
    Router->>Edge-US-Central: isHealthy?
    Edge-US-Central-->>Router: true
    Router-->>CDN: Edge-US-Central
    CDN->>Edge-US-Central: handleRequest(req)
    Edge-US-Central-->>CDN: 200 OK
```

## Extensibility

1. **New routing strategies** — Implement `RoutingStrategy` for `AnycastRouting` (BGP anycast), `WeightedRouting` (capacity-based distribution), or `SessionAffinityRouting` (sticky IP hashing).

2. **New cache eviction policies** — Implement `CacheStrategy` for `ARC` (adaptive replacement cache), `2Q` (two-queue), `S3-FIFO` (small, 3-list FIFO), or `Window-TinyLFU` (used by Caffeine).

3. **Edge compute** — Add `EdgeFunction` support: run JavaScript/WebAssembly at the edge (Cloudflare Workers, Lambda@Edge) via `FunctionManager`.

4. **Multi-CDN orchestration** — Add a `CDNOrchestrator` that balances traffic across multiple CDN providers (Akamai, CloudFront, Fastly) with real-time traffic steering.

5. **Origin shield** — Add dedicated origin-shield tier that coalesces requests to the origin, reducing load during cache stampedes.

6. **Conditional requests** — Support `If-None-Match` / `If-Modified-Since` at edge; return 304 Not Modified when content hasn't changed.

7. **Real-time purging** — Add a streaming invalidation channel (WebSocket/gRPC) for sub-second purge propagation across all edges globally.
