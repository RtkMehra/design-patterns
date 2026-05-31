# Distributed Cache — Memcached/Redis-like

## Problem Statement

Applications need low-latency access to frequently read data without hitting the database on every request. A distributed cache spreads data across multiple nodes, handles node failures transparently, and supports multiple caching strategies (cache-aside, write-through, write-behind). It must evict cold data under memory pressure and replicate data for fault tolerance.

## Requirements

### Functional
- Key-value storage with configurable TTL per entry
- Eviction policies: LRU, LFU, FIFO, TTL-based
- Consistent hashing for data distribution across nodes
- Replication with configurable replication factor
- Cache-aside, write-through, and write-behind caching strategies
- Cluster membership: add/remove nodes with minimal data movement
- Bulk get/set operations

### Non-functional
- **Performance:** GET in < 1ms (local), < 5ms (distributed); 100k+ ops/sec per node
- **Availability:** No single point of failure; automatic failover
- **Consistency:** Eventual consistency for replicated data; strong consistency within a single node
- **Scalability:** Linear scale-out by adding nodes
- **Durability:** Optional persistence (write-behind flushes to disk); ephemeral by default

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `CacheEntry` | A single key-value pair with metadata (TTL, access count, last access time) |
| `EvictionStrategy` | Algorithm for selecting entries to evict when memory is full |
| `CacheNode` | A single node in the cluster, owning a subset of keys |
| `ConsistentHashRing` | Maps keys to nodes using consistent hashing with virtual nodes |
| `CacheManager` | Singleton that coordinates the cluster |
| `CacheProxy` | Intercepts DB calls and routes through the cache |
| `CachingStrategy` | Cache-aside, write-through, or write-behind behavior |

## Class Diagram

```mermaid
classDiagram
    class CacheManager {
        -ConsistentHashRing ring
        -ReplicationManager replication
        -EvictionStrategy eviction
        +get(key) any
        +set(key, value, ttl) void
        +delete(key) void
        +addNode(node) void
        +removeNode(node) void
    }

    class CacheNode {
        -Map~string, CacheEntry~ store
        -long maxMemory
        -EvictionStrategy eviction
        +get(key) CacheEntry
        +put(key, entry) void
        +evict() void
        +getLoad() double
    }

    class CacheEntry {
        +string key
        +any value
        +long createdAt
        +long expiresAt
        +int accessCount
        +long lastAccessTime
        +isExpired() bool
    }

    class EvictionStrategy {
        <<interface>>
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class LRUEviction {
        -LinkedList~string~ accessOrder
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class LFUEviction {
        -MinHeap~entry~ frequencyHeap
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class FIFOEviction {
        -Queue~string~ insertionOrder
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class TTLBasedEviction {
        +selectVictim(entries) string
        +onAccess(entry) void
        +onInsert(entry) void
    }

    class ConsistentHashRing {
        -SortedMap~int, CacheNode~ ring
        -int virtualNodesPerNode
        +addNode(node) void
        +removeNode(node) void
        +getNode(key) CacheNode
        +getNodes(key, count) List~CacheNode~
    }

    class CachingStrategy {
        <<interface>>
        +get(key, dbLoader) any
        +set(key, value, ttl) void
    }

    class CacheAside {
        +get(key, dbLoader) any
        +set(key, value, ttl) void
    }

    class WriteThrough {
        +get(key, dbLoader) any
        +set(key, value, ttl) void
    }

    class WriteBehind {
        -Queue~WriteOperation~ writeQueue
        +get(key, dbLoader) any
        +set(key, value, ttl) void
        +flush() void
    }

    class CacheProxy {
        -CacheManager manager
        -CachingStrategy strategy
        +handleRead(key, dbLoader) any
        +handleWrite(key, value, ttl) void
    }

    class ReplicationManager {
        -int replicationFactor
        +replicateWrite(key, value) void
        +getReplicas(key) List~CacheNode~
        +handleNodeFailure(node) void
    }

    CacheManager --> ConsistentHashRing : routes to
    CacheManager --> CacheNode : manages
    CacheManager --> ReplicationManager : replicates
    CacheNode --> EvictionStrategy : uses
    EvictionStrategy <|.. LRUEviction
    EvictionStrategy <|.. LFUEviction
    EvictionStrategy <|.. FIFOEviction
    EvictionStrategy <|.. TTLBasedEviction
    CacheNode --> "many" CacheEntry : contains
    CachingStrategy <|.. CacheAside
    CachingStrategy <|.. WriteThrough
    CachingStrategy <|.. WriteBehind
    CacheProxy --> CacheManager : delegates
    CacheProxy --> CachingStrategy : uses
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Pluggable eviction algorithms — `LRU`, `LFU`, `FIFO`, `TTL` — interchangeable at runtime |
| **Strategy** | Pluggable caching strategies — `CacheAside`, `WriteThrough`, `WriteBehind` |
| **Proxy** | `CacheProxy` intercepts database calls, routing through the cache transparently |
| **Flyweight** | `CacheNode` metadata (host, port, load) is shared across the cluster rather than duplicated per key |
| **Singleton** | `CacheManager` — single instance coordinating the cluster |
| **Chain of Responsibility** | Cache miss → DB fetch → cache populate — a fallback chain |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <chrono>
#include <cstring>
#include <functional>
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

class CacheEntry {
public:
    std::string key;
    std::string value;
    long createdAt;
    long expiresAt;   // 0 = never
    int accessCount;
    long lastAccessTime;

    CacheEntry(std::string k, std::string v, long ttlMs = 0)
        : key(std::move(k))
        , value(std::move(v))
        , accessCount(0)
        , lastAccessTime(0) {
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        createdAt = now;
        lastAccessTime = now;
        expiresAt = ttlMs > 0 ? now + ttlMs : 0;
    }

    bool isExpired() const {
        if (expiresAt == 0) return false;
        auto now = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
        return now > expiresAt;
    }

    void recordAccess() {
        accessCount++;
        lastAccessTime = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count();
    }
};

// ============================================================
// Eviction Strategy
// ============================================================

class EvictionStrategy {
public:
    virtual ~EvictionStrategy() = default;
    virtual std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) = 0;
    virtual void onAccess(const std::string& key) = 0;
    virtual void onInsert(const std::string& key) = 0;
    virtual void onRemove(const std::string& key) = 0;
};

class LRUEviction : public EvictionStrategy {
    std::list<std::string> accessOrder_;
    std::unordered_map<std::string, std::list<std::string>::iterator> lookup_;
    std::mutex mtx_;
public:
    void onAccess(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = lookup_.find(key);
        if (it != lookup_.end()) {
            accessOrder_.erase(it->second);
        }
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
        if (it != lookup_.end()) {
            accessOrder_.erase(it->second);
            lookup_.erase(it);
        }
    }

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) override {
        std::lock_guard<std::mutex> lock(mtx_);
        if (accessOrder_.empty()) return "";
        std::string victim = accessOrder_.back();
        accessOrder_.pop_back();
        lookup_.erase(victim);
        return victim;
    }
};

class LFUEviction : public EvictionStrategy {
    // Min-heap of (frequency, key)
    std::set<std::pair<int, std::string>> freqHeap_;
    std::mutex mtx_;
public:
    void onAccess(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto it = freqHeap_.begin(); it != freqHeap_.end(); ++it) {
            if (it->second == key) {
                int freq = it->first;
                freqHeap_.erase(it);
                freqHeap_.insert({freq + 1, key});
                return;
            }
        }
        freqHeap_.insert({1, key});
    }

    void onInsert(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        freqHeap_.insert({1, key});
    }

    void onRemove(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto it = freqHeap_.begin(); it != freqHeap_.end(); ++it) {
            if (it->second == key) {
                freqHeap_.erase(it);
                return;
            }
        }
    }

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) override {
        std::lock_guard<std::mutex> lock(mtx_);
        if (freqHeap_.empty()) return "";
        auto it = freqHeap_.begin();
        std::string victim = it->second;
        freqHeap_.erase(it);
        return victim;
    }
};

class FIFOEviction : public EvictionStrategy {
    std::queue<std::string> insertOrder_;
    std::mutex mtx_;
public:
    void onAccess(const std::string& key) override {
        // FIFO doesn't care about access order
    }

    void onInsert(const std::string& key) override {
        std::lock_guard<std::mutex> lock(mtx_);
        insertOrder_.push(key);
    }

    void onRemove(const std::string& key) override {
        // Can't efficiently remove from queue; stale entries tolerated
    }

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) override {
        std::lock_guard<std::mutex> lock(mtx_);
        while (!insertOrder_.empty()) {
            std::string victim = insertOrder_.front();
            insertOrder_.pop();
            if (entries.find(victim) != entries.end()) {
                return victim;
            }
        }
        return "";
    }
};

class TTLBasedEviction : public EvictionStrategy {
public:
    void onAccess(const std::string&) override {}
    void onInsert(const std::string&) override {}
    void onRemove(const std::string&) override {}

    std::string selectVictim(const std::unordered_map<std::string, CacheEntry>& entries) override {
        std::string victim;
        long earliestExpiry = std::numeric_limits<long>::max();
        for (const auto& [key, entry] : entries) {
            if (entry.isExpired()) return key;
            if (entry.expiresAt > 0 && entry.expiresAt < earliestExpiry) {
                earliestExpiry = entry.expiresAt;
                victim = key;
            }
        }
        return victim;
    }
};

// ============================================================
// Cache Node
// ============================================================

class CacheNode {
    std::string id_;
    size_t maxMemory_;
    std::unordered_map<std::string, CacheEntry> store_;
    std::unique_ptr<EvictionStrategy> eviction_;
    mutable std::shared_mutex mtx_;
    size_t currentMemory_ = 0;

    size_t entrySize(const CacheEntry& e) const {
        return e.key.size() + e.value.size() + sizeof(CacheEntry);
    }

public:
    CacheNode(std::string id, size_t maxMemoryBytes,
              std::unique_ptr<EvictionStrategy> eviction)
        : id_(std::move(id))
        , maxMemory_(maxMemoryBytes)
        , eviction_(std::move(eviction)) {}

    std::optional<std::string> get(const std::string& key) {
        std::unique_lock lock(mtx_);
        auto it = store_.find(key);
        if (it == store_.end()) return std::nullopt;
        if (it->second.isExpired()) {
            eviction_->onRemove(key);
            currentMemory_ -= entrySize(it->second);
            store_.erase(it);
            return std::nullopt;
        }
        it->second.recordAccess();
        eviction_->onAccess(key);
        return it->second.value;
    }

    void put(const std::string& key, const std::string& value, long ttlMs = 0) {
        std::unique_lock lock(mtx_);
        auto it = store_.find(key);
        if (it != store_.end()) {
            currentMemory_ -= entrySize(it->second);
            store_.erase(it);
            eviction_->onRemove(key);
        }
        CacheEntry entry(key, value, ttlMs);
        size_t size = entrySize(entry);
        while (currentMemory_ + size > maxMemory_ && !store_.empty()) {
            std::string victim = eviction_->selectVictim(store_);
            if (victim.empty()) break;
            auto vit = store_.find(victim);
            if (vit != store_.end()) {
                currentMemory_ -= entrySize(vit->second);
                store_.erase(vit);
            }
        }
        store_[key] = std::move(entry);
        currentMemory_ += size;
        eviction_->onInsert(key);
    }

    void remove(const std::string& key) {
        std::unique_lock lock(mtx_);
        auto it = store_.find(key);
        if (it != store_.end()) {
            currentMemory_ -= entrySize(it->second);
            eviction_->onRemove(key);
            store_.erase(it);
        }
    }

    double getLoad() const {
        std::shared_lock lock(mtx_);
        return static_cast<double>(currentMemory_) / maxMemory_;
    }

    std::string getId() const { return id_; }
};

// ============================================================
// Consistent Hash Ring
// ============================================================

class ConsistentHashRing {
    std::map<int, std::shared_ptr<CacheNode>> ring_;
    int virtualNodes_;
    mutable std::mutex mtx_;
    std::mt19937 rng_;

    int hash(const std::string& key) const {
        std::hash<std::string> hasher;
        return static_cast<int>(hasher(key) & 0x7FFFFFFF);
    }

public:
    explicit ConsistentHashRing(int virtualNodes = 100)
        : virtualNodes_(virtualNodes), rng_(std::random_device{}()) {}

    void addNode(std::shared_ptr<CacheNode> node) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (int i = 0; i < virtualNodes_; ++i) {
            std::string vnodeKey = node->getId() + ":" + std::to_string(i);
            ring_[hash(vnodeKey)] = node;
        }
    }

    void removeNode(const std::string& nodeId) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto it = ring_.begin(); it != ring_.end();) {
            if (it->second->getId() == nodeId) {
                it = ring_.erase(it);
            } else {
                ++it;
            }
        }
    }

    std::shared_ptr<CacheNode> getNode(const std::string& key) {
        std::lock_guard<std::mutex> lock(mtx_);
        if (ring_.empty()) return nullptr;
        int h = hash(key);
        auto it = ring_.lower_bound(h);
        if (it == ring_.end()) {
            it = ring_.begin();
        }
        return it->second;
    }

    std::vector<std::shared_ptr<CacheNode>> getNodes(const std::string& key, int count) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::shared_ptr<CacheNode>> result;
        std::set<std::string> seen;
        int h = hash(key);
        auto it = ring_.lower_bound(h);
        if (it == ring_.end()) it = ring_.begin();
        for (size_t i = 0; i < ring_.size() && result.size() < static_cast<size_t>(count); ++i) {
            if (seen.find(it->second->getId()) == seen.end()) {
                seen.insert(it->second->getId());
                result.push_back(it->second);
            }
            ++it;
            if (it == ring_.end()) it = ring_.begin();
        }
        return result;
    }
};

// ============================================================
// Caching Strategy
// ============================================================

class CachingStrategy {
public:
    virtual ~CachingStrategy() = default;
    virtual std::optional<std::string> get(const std::string& key,
                                            std::function<std::optional<std::string>()> dbLoader) = 0;
    virtual void set(const std::string& key, const std::string& value, long ttlMs) = 0;
};

class CacheAside : public CachingStrategy {
    std::shared_ptr<CacheManager> manager_;
public:
    explicit CacheAside(std::shared_ptr<CacheManager> m) : manager_(std::move(m)) {}

    std::optional<std::string> get(const std::string& key,
                                    std::function<std::optional<std::string>()> dbLoader) override {
        auto cached = manager_->get(key);
        if (cached.has_value()) return cached;
        auto dbValue = dbLoader();
        if (dbValue.has_value()) {
            manager_->set(key, dbValue.value(), 60000); // 60s default
        }
        return dbValue;
    }

    void set(const std::string& key, const std::string& value, long ttlMs) override {
        manager_->set(key, value, ttlMs);
    }
};

class WriteThrough : public CachingStrategy {
    std::shared_ptr<CacheManager> manager_;
public:
    explicit WriteThrough(std::shared_ptr<CacheManager> m) : manager_(std::move(m)) {}

    std::optional<std::string> get(const std::string& key,
                                    std::function<std::optional<std::string>()> dbLoader) override {
        auto cached = manager_->get(key);
        if (cached.has_value()) return cached;
        auto dbValue = dbLoader();
        return dbValue;
    }

    void set(const std::string& key, const std::string& value, long ttlMs) override {
        manager_->set(key, value, ttlMs);
        // In production: also write to DB synchronously
    }
};

class WriteBehind : public CachingStrategy {
    std::shared_ptr<CacheManager> manager_;
    std::queue<std::pair<std::string, std::string>> writeQueue_;
    std::thread worker_;
    bool running_ = true;

    void flushLoop() {
        while (running_) {
            std::this_thread::sleep_for(std::chrono::seconds(5));
            flush();
        }
    }

public:
    explicit WriteBehind(std::shared_ptr<CacheManager> m)
        : manager_(std::move(m)) {
        worker_ = std::thread(&WriteBehind::flushLoop, this);
    }

    ~WriteBehind() {
        running_ = false;
        worker_.join();
    }

    std::optional<std::string> get(const std::string& key,
                                    std::function<std::optional<std::string>()> dbLoader) override {
        auto cached = manager_->get(key);
        if (cached.has_value()) return cached;
        return dbLoader();
    }

    void set(const std::string& key, const std::string& value, long ttlMs) override {
        manager_->set(key, value, ttlMs);
        writeQueue_.push({key, value});
    }

    void flush() {
        while (!writeQueue_.empty()) {
            auto [key, value] = writeQueue_.front();
            writeQueue_.pop();
            // In production: batch-write to DB
        }
    }
};

// ============================================================
// Cache Manager (Singleton)
// ============================================================

class CacheManager {
    ConsistentHashRing ring_;
    std::vector<std::shared_ptr<CacheNode>> allNodes_;
    std::unique_ptr<EvictionStrategy> defaultEviction_;

    CacheManager() : defaultEviction_(std::make_unique<LRUEviction>()) {}

public:
    static CacheManager& instance() {
        static CacheManager inst;
        return inst;
    }

    void addNode(std::shared_ptr<CacheNode> node) {
        allNodes_.push_back(node);
        ring_.addNode(node);
    }

    void removeNode(const std::string& nodeId) {
        ring_.removeNode(nodeId);
        allNodes_.erase(
            std::remove_if(allNodes_.begin(), allNodes_.end(),
                [&](const auto& n) { return n->getId() == nodeId; }),
            allNodes_.end());
    }

    std::optional<std::string> get(const std::string& key) {
        auto node = ring_.getNode(key);
        if (!node) return std::nullopt;
        return node->get(key);
    }

    void set(const std::string& key, const std::string& value, long ttlMs = 0) {
        auto nodes = ring_.getNodes(key, 3); // replication factor 3
        for (auto& node : nodes) {
            node->put(key, value, ttlMs);
        }
    }

    void remove(const std::string& key) {
        auto nodes = ring_.getNodes(key, 3);
        for (auto& node : nodes) {
            node->remove(key);
        }
    }
};

// ============================================================
// Cache Proxy (intercepts DB calls)
// ============================================================

class CacheProxy {
    std::shared_ptr<CacheManager> manager_;
    std::unique_ptr<CachingStrategy> strategy_;
public:
    CacheProxy(std::shared_ptr<CacheManager> m,
               std::unique_ptr<CachingStrategy> s)
        : manager_(std::move(m)), strategy_(std::move(s)) {}

    std::optional<std::string> handleRead(const std::string& key,
                                           std::function<std::optional<std::string>()> dbLoader) {
        return strategy_->get(key, std::move(dbLoader));
    }

    void handleWrite(const std::string& key, const std::string& value, long ttlMs) {
        strategy_->set(key, value, ttlMs);
    }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Cache Entry
// ============================================================

class CacheEntry {
    constructor(key, value, ttlMs = 0) {
        this.key = key;
        this.value = value;
        this.createdAt = Date.now();
        this.expiresAt = ttlMs > 0 ? Date.now() + ttlMs : 0;
        this.accessCount = 0;
        this.lastAccessTime = Date.now();
    }

    isExpired() {
        return this.expiresAt > 0 && Date.now() > this.expiresAt;
    }

    recordAccess() {
        this.accessCount++;
        this.lastAccessTime = Date.now();
    }
}

// ============================================================
// Eviction Strategy
// ============================================================

class EvictionStrategy {
    selectVictim(entries) { throw new Error('Not implemented'); }
    onAccess(key) {}
    onInsert(key) {}
    onRemove(key) {}
}

class LRUEviction extends EvictionStrategy {
    constructor() {
        super();
        this.accessOrder = new Map(); // key → order (insertion-order map)
    }

    onAccess(key) {
        if (this.accessOrder.has(key)) {
            this.accessOrder.delete(key);
        }
        this.accessOrder.set(key, Date.now());
    }

    onInsert(key) {
        this.accessOrder.set(key, Date.now());
    }

    onRemove(key) {
        this.accessOrder.delete(key);
    }

    selectVictim(entries) {
        const it = this.accessOrder.keys().next();
        if (it.done) return '';
        const victim = it.value;
        this.accessOrder.delete(victim);
        return victim;
    }
}

class LFUEviction extends EvictionStrategy {
    constructor() {
        super();
        this.frequencies = new Map(); // key → frequency
    }

    onAccess(key) {
        this.frequencies.set(key, (this.frequencies.get(key) || 0) + 1);
    }

    onInsert(key) {
        this.frequencies.set(key, 1);
    }

    onRemove(key) {
        this.frequencies.delete(key);
    }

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

class FIFOEviction extends EvictionStrategy {
    constructor() {
        super();
        this.insertOrder = [];
    }

    onInsert(key) {
        this.insertOrder.push(key);
    }

    onRemove(key) {
        // Can't efficiently remove; stale entries tolerated
    }

    selectVictim(entries) {
        while (this.insertOrder.length > 0) {
            const victim = this.insertOrder.shift();
            if (entries.has(victim)) return victim;
        }
        return '';
    }
}

class TTLBasedEviction extends EvictionStrategy {
    selectVictim(entries) {
        let victim = '';
        let earliestExpiry = Infinity;
        for (const [key, entry] of entries) {
            if (entry.isExpired()) return key;
            if (entry.expiresAt > 0 && entry.expiresAt < earliestExpiry) {
                earliestExpiry = entry.expiresAt;
                victim = key;
            }
        }
        return victim;
    }
}

// ============================================================
// Cache Node
// ============================================================

class CacheNode {
    constructor(id, maxMemoryBytes, eviction) {
        this.id = id;
        this.maxMemory = maxMemoryBytes;
        this.store = new Map();
        this.eviction = eviction;
        this.currentMemory = 0;
    }

    entrySize(entry) {
        return entry.key.length + entry.value.length + 128; // overhead
    }

    get(key) {
        const entry = this.store.get(key);
        if (!entry) return null;
        if (entry.isExpired()) {
            this.eviction.onRemove(key);
            this.currentMemory -= this.entrySize(entry);
            this.store.delete(key);
            return null;
        }
        entry.recordAccess();
        this.eviction.onAccess(key);
        return entry.value;
    }

    put(key, value, ttlMs = 0) {
        if (this.store.has(key)) {
            const old = this.store.get(key);
            this.currentMemory -= this.entrySize(old);
            this.store.delete(key);
            this.eviction.onRemove(key);
        }
        const entry = new CacheEntry(key, value, ttlMs);
        const size = this.entrySize(entry);
        while (this.currentMemory + size > this.maxMemory && this.store.size > 0) {
            const victim = this.eviction.selectVictim(this.store);
            if (!victim) break;
            const vEntry = this.store.get(victim);
            if (vEntry) {
                this.currentMemory -= this.entrySize(vEntry);
                this.store.delete(victim);
            }
        }
        this.store.set(key, entry);
        this.currentMemory += size;
        this.eviction.onInsert(key);
    }

    remove(key) {
        const entry = this.store.get(key);
        if (entry) {
            this.currentMemory -= this.entrySize(entry);
            this.eviction.onRemove(key);
            this.store.delete(key);
        }
    }

    getLoad() {
        return this.currentMemory / this.maxMemory;
    }

    getId() { return this.id; }
}

// ============================================================
// Consistent Hash Ring
// ============================================================

function hashString(str) {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
        const char = str.charCodeAt(i);
        hash = ((hash << 5) - hash) + char;
        hash = hash & hash; // Convert to 32bit integer
    }
    return Math.abs(hash);
}

class ConsistentHashRing {
    constructor(virtualNodes = 100) {
        this.ring = new Map();
        this.virtualNodes = virtualNodes;
    }

    addNode(node) {
        for (let i = 0; i < this.virtualNodes; i++) {
            const key = hashString(`${node.getId()}:${i}`);
            this.ring.set(key, node);
        }
    }

    removeNode(nodeId) {
        for (const [hash, node] of this.ring) {
            if (node.getId() === nodeId) {
                this.ring.delete(hash);
            }
        }
    }

    getNode(key) {
        if (this.ring.size === 0) return null;
        const h = hashString(key);
        const hashes = Array.from(this.ring.keys()).sort((a, b) => a - b);
        for (const ringHash of hashes) {
            if (ringHash >= h) return this.ring.get(ringHash);
        }
        return this.ring.get(hashes[0]);
    }

    getNodes(key, count) {
        if (this.ring.size === 0) return [];
        const h = hashString(key);
        const hashes = Array.from(this.ring.keys()).sort((a, b) => a - b);
        const result = [];
        const seen = new Set();
        for (let i = 0; i < hashes.length && result.length < count; i++) {
            const idx = hashes.findIndex(rh => rh >= h);
            const actualIdx = idx === -1 ? 0 : (idx + i) % hashes.length;
            const node = this.ring.get(hashes[actualIdx]);
            if (!seen.has(node.getId())) {
                seen.add(node.getId());
                result.push(node);
            }
        }
        return result;
    }
}

// ============================================================
// Caching Strategy
// ============================================================

class CachingStrategy {
    get(key, dbLoader) { throw new Error('Not implemented'); }
    set(key, value, ttlMs) { throw new Error('Not implemented'); }
}

class CacheAside extends CachingStrategy {
    constructor(manager) {
        super();
        this.manager = manager;
    }

    async get(key, dbLoader) {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        const dbValue = await dbLoader();
        if (dbValue !== null && dbValue !== undefined) {
            this.manager.set(key, dbValue, 60000);
        }
        return dbValue;
    }

    set(key, value, ttlMs) {
        this.manager.set(key, value, ttlMs);
    }
}

class WriteThrough extends CachingStrategy {
    constructor(manager) {
        super();
        this.manager = manager;
    }

    async get(key, dbLoader) {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        return await dbLoader();
    }

    set(key, value, ttlMs) {
        this.manager.set(key, value, ttlMs);
        // In production: also write to DB synchronously
    }
}

class WriteBehind extends CachingStrategy {
    constructor(manager) {
        super();
        this.manager = manager;
        this.writeQueue = [];
        this.flushTimer = setInterval(() => this.flush(), 5000);
    }

    async get(key, dbLoader) {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        return await dbLoader();
    }

    set(key, value, ttlMs) {
        this.manager.set(key, value, ttlMs);
        this.writeQueue.push({ key, value });
    }

    async flush() {
        while (this.writeQueue.length > 0) {
            const batch = this.writeQueue.splice(0, 100);
            // In production: batch-write to DB
        }
    }

    destroy() {
        clearInterval(this.flushTimer);
        this.flush();
    }
}

// ============================================================
// Cache Manager (Singleton)
// ============================================================

class CacheManager {
    constructor() {
        if (CacheManager.instance) return CacheManager.instance;
        this.ring = new ConsistentHashRing();
        this.allNodes = [];
        this.defaultEviction = new LRUEviction();
        CacheManager.instance = this;
    }

    static getInstance() {
        if (!CacheManager.instance) {
            CacheManager.instance = new CacheManager();
        }
        return CacheManager.instance;
    }

    addNode(node) {
        this.allNodes.push(node);
        this.ring.addNode(node);
    }

    removeNode(nodeId) {
        this.ring.removeNode(nodeId);
        this.allNodes = this.allNodes.filter(n => n.getId() !== nodeId);
    }

    get(key) {
        const node = this.ring.getNode(key);
        if (!node) return null;
        return node.get(key);
    }

    set(key, value, ttlMs = 0) {
        const nodes = this.ring.getNodes(key, 3);
        for (const node of nodes) {
            node.put(key, value, ttlMs);
        }
    }

    remove(key) {
        const nodes = this.ring.getNodes(key, 3);
        for (const node of nodes) {
            node.remove(key);
        }
    }
}

// ============================================================
// Cache Proxy
// ============================================================

class CacheProxy {
    constructor(manager, strategy) {
        this.manager = manager;
        this.strategy = strategy;
    }

    async handleRead(key, dbLoader) {
        return await this.strategy.get(key, dbLoader);
    }

    handleWrite(key, value, ttlMs) {
        this.strategy.set(key, value, ttlMs);
    }
}
```

### TypeScript

```typescript
// ============================================================
// Cache Entry
// ============================================================

class CacheEntry {
    key: string;
    value: string;
    createdAt: number;
    expiresAt: number;
    accessCount: number = 0;
    lastAccessTime: number;

    constructor(key: string, value: string, ttlMs: number = 0) {
        this.key = key;
        this.value = value;
        this.createdAt = Date.now();
        this.lastAccessTime = Date.now();
        this.expiresAt = ttlMs > 0 ? Date.now() + ttlMs : 0;
    }

    isExpired(): boolean {
        return this.expiresAt > 0 && Date.now() > this.expiresAt;
    }

    recordAccess(): void {
        this.accessCount++;
        this.lastAccessTime = Date.now();
    }
}

// ============================================================
// Eviction Strategy
// ============================================================

interface EvictionStrategy {
    selectVictim(entries: Map<string, CacheEntry>): string;
    onAccess(key: string): void;
    onInsert(key: string): void;
    onRemove(key: string): void;
}

class LRUEviction implements EvictionStrategy {
    private accessOrder: Map<string, number> = new Map();

    onAccess(key: string): void {
        this.accessOrder.delete(key);
        this.accessOrder.set(key, Date.now());
    }

    onInsert(key: string): void {
        this.accessOrder.set(key, Date.now());
    }

    onRemove(key: string): void {
        this.accessOrder.delete(key);
    }

    selectVictim(entries: Map<string, CacheEntry>): string {
        const it = this.accessOrder.keys().next();
        if (it.done) return '';
        const victim = it.value;
        this.accessOrder.delete(victim);
        return victim;
    }
}

class LFUEviction implements EvictionStrategy {
    private frequencies: Map<string, number> = new Map();

    onAccess(key: string): void {
        this.frequencies.set(key, (this.frequencies.get(key) || 0) + 1);
    }

    onInsert(key: string): void {
        this.frequencies.set(key, 1);
    }

    onRemove(key: string): void {
        this.frequencies.delete(key);
    }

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

class FIFOEviction implements EvictionStrategy {
    private insertOrder: string[] = [];

    onAccess(_key: string): void {}

    onInsert(key: string): void {
        this.insertOrder.push(key);
    }

    onRemove(_key: string): void {}

    selectVictim(entries: Map<string, CacheEntry>): string {
        while (this.insertOrder.length > 0) {
            const victim = this.insertOrder.shift()!;
            if (entries.has(victim)) return victim;
        }
        return '';
    }
}

class TTLBasedEviction implements EvictionStrategy {
    onAccess(_key: string): void {}
    onInsert(_key: string): void {}
    onRemove(_key: string): void {}

    selectVictim(entries: Map<string, CacheEntry>): string {
        let victim = '';
        let earliestExpiry = Infinity;
        for (const [key, entry] of entries) {
            if (entry.isExpired()) return key;
            if (entry.expiresAt > 0 && entry.expiresAt < earliestExpiry) {
                earliestExpiry = entry.expiresAt;
                victim = key;
            }
        }
        return victim;
    }
}

// ============================================================
// Cache Node
// ============================================================

class CacheNode {
    private store: Map<string, CacheEntry> = new Map();
    private currentMemory: number = 0;

    constructor(
        private id: string,
        private maxMemory: number,
        private eviction: EvictionStrategy
    ) {}

    private entrySize(entry: CacheEntry): number {
        return entry.key.length + entry.value.length + 128;
    }

    get(key: string): string | null {
        const entry = this.store.get(key);
        if (!entry) return null;
        if (entry.isExpired()) {
            this.eviction.onRemove(key);
            this.currentMemory -= this.entrySize(entry);
            this.store.delete(key);
            return null;
        }
        entry.recordAccess();
        this.eviction.onAccess(key);
        return entry.value;
    }

    put(key: string, value: string, ttlMs: number = 0): void {
        if (this.store.has(key)) {
            const old = this.store.get(key)!;
            this.currentMemory -= this.entrySize(old);
            this.store.delete(key);
            this.eviction.onRemove(key);
        }
        const entry = new CacheEntry(key, value, ttlMs);
        const size = this.entrySize(entry);
        while (this.currentMemory + size > this.maxMemory && this.store.size > 0) {
            const victim = this.eviction.selectVictim(this.store);
            if (!victim) break;
            const vEntry = this.store.get(victim);
            if (vEntry) {
                this.currentMemory -= this.entrySize(vEntry);
                this.store.delete(victim);
            }
        }
        this.store.set(key, entry);
        this.currentMemory += size;
        this.eviction.onInsert(key);
    }

    remove(key: string): void {
        const entry = this.store.get(key);
        if (entry) {
            this.currentMemory -= this.entrySize(entry);
            this.eviction.onRemove(key);
            this.store.delete(key);
        }
    }

    getLoad(): number {
        return this.currentMemory / this.maxMemory;
    }

    getId(): string { return this.id; }
}

// ============================================================
// Consistent Hash Ring
// ============================================================

function hashString(str: string): number {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
        const char = str.charCodeAt(i);
        hash = ((hash << 5) - hash) + char;
        hash = hash & hash;
    }
    return Math.abs(hash);
}

class ConsistentHashRing {
    private ring: Map<number, CacheNode> = new Map();

    constructor(private virtualNodes: number = 100) {}

    addNode(node: CacheNode): void {
        for (let i = 0; i < this.virtualNodes; i++) {
            const key = hashString(`${node.getId()}:${i}`);
            this.ring.set(key, node);
        }
    }

    removeNode(nodeId: string): void {
        for (const [hash, node] of this.ring) {
            if (node.getId() === nodeId) {
                this.ring.delete(hash);
            }
        }
    }

    getNode(key: string): CacheNode | null {
        if (this.ring.size === 0) return null;
        const h = hashString(key);
        const hashes = Array.from(this.ring.keys()).sort((a, b) => a - b);
        for (const ringHash of hashes) {
            if (ringHash >= h) return this.ring.get(ringHash)!;
        }
        return this.ring.get(hashes[0])!;
    }

    getNodes(key: string, count: number): CacheNode[] {
        if (this.ring.size === 0) return [];
        const h = hashString(key);
        const hashes = Array.from(this.ring.keys()).sort((a, b) => a - b);
        const result: CacheNode[] = [];
        const seen = new Set<string>();
        const startIdx = hashes.findIndex(rh => rh >= h);
        const start = startIdx === -1 ? 0 : startIdx;
        for (let i = 0; i < hashes.length && result.length < count; i++) {
            const node = this.ring.get(hashes[(start + i) % hashes.length])!;
            if (!seen.has(node.getId())) {
                seen.add(node.getId());
                result.push(node);
            }
        }
        return result;
    }
}

// ============================================================
// Caching Strategy
// ============================================================

type DbLoader = () => Promise<string | null> | (string | null);

interface CachingStrategy {
    get(key: string, dbLoader: DbLoader): Promise<string | null> | (string | null);
    set(key: string, value: string, ttlMs: number): void;
}

class CacheAside implements CachingStrategy {
    constructor(private manager: CacheManager) {}

    async get(key: string, dbLoader: DbLoader): Promise<string | null> {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        const dbValue = await dbLoader();
        if (dbValue !== null) {
            this.manager.set(key, dbValue, 60000);
        }
        return dbValue;
    }

    set(key: string, value: string, ttlMs: number): void {
        this.manager.set(key, value, ttlMs);
    }
}

class WriteThroughStrategy implements CachingStrategy {
    constructor(private manager: CacheManager) {}

    async get(key: string, dbLoader: DbLoader): Promise<string | null> {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        return await dbLoader();
    }

    set(key: string, value: string, ttlMs: number): void {
        this.manager.set(key, value, ttlMs);
    }
}

class WriteBehindStrategy implements CachingStrategy {
    private writeQueue: Array<{ key: string; value: string }> = [];
    private flushTimer: ReturnType<typeof setInterval>;

    constructor(private manager: CacheManager) {
        this.flushTimer = setInterval(() => this.flush(), 5000);
    }

    async get(key: string, dbLoader: DbLoader): Promise<string | null> {
        const cached = this.manager.get(key);
        if (cached !== null) return cached;
        return await dbLoader();
    }

    set(key: string, value: string, ttlMs: number): void {
        this.manager.set(key, value, ttlMs);
        this.writeQueue.push({ key, value });
    }

    private async flush(): Promise<void> {
        while (this.writeQueue.length > 0) {
            const batch = this.writeQueue.splice(0, 100);
        }
    }

    destroy(): void {
        clearInterval(this.flushTimer);
        this.flush();
    }
}

// ============================================================
// Cache Manager (Singleton)
// ============================================================

class CacheManager {
    private static instance: CacheManager;
    private ring: ConsistentHashRing = new ConsistentHashRing();
    private allNodes: CacheNode[] = [];

    private constructor() {}

    static getInstance(): CacheManager {
        if (!CacheManager.instance) {
            CacheManager.instance = new CacheManager();
        }
        return CacheManager.instance;
    }

    addNode(node: CacheNode): void {
        this.allNodes.push(node);
        this.ring.addNode(node);
    }

    removeNode(nodeId: string): void {
        this.ring.removeNode(nodeId);
        this.allNodes = this.allNodes.filter(n => n.getId() !== nodeId);
    }

    get(key: string): string | null {
        const node = this.ring.getNode(key);
        if (!node) return null;
        return node.get(key);
    }

    set(key: string, value: string, ttlMs: number = 0): void {
        const nodes = this.ring.getNodes(key, 3);
        for (const node of nodes) {
            node.put(key, value, ttlMs);
        }
    }

    remove(key: string): void {
        const nodes = this.ring.getNodes(key, 3);
        for (const node of nodes) {
            node.remove(key);
        }
    }
}

// ============================================================
// Cache Proxy
// ============================================================

class CacheProxy {
    constructor(
        private manager: CacheManager,
        private strategy: CachingStrategy
    ) {}

    async handleRead(key: string, dbLoader: DbLoader): Promise<string | null> {
        return await this.strategy.get(key, dbLoader);
    }

    handleWrite(key: string, value: string, ttlMs: number): void {
        this.strategy.set(key, value, ttlMs);
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant Proxy as CacheProxy
    participant Strategy as CachingStrategy (CacheAside)
    participant CM as CacheManager
    participant Ring as ConsistentHashRing
    participant Node as CacheNode (LRU)
    participant DB

    Note over Client,DB: --- Cache-Aside Read ---
    Client->>Proxy: handleRead("user:42", dbLoader)
    Proxy->>Strategy: get("user:42", dbLoader)
    Strategy->>CM: get("user:42")
    CM->>Ring: getNode("user:42")
    Ring-->>CM: Node-3
    CM->>Node: get("user:42")
    Node->>Node: check expiry
    Node-->>CM: null (cache miss)
    CM-->>Strategy: null

    Strategy->>DB: dbLoader()
    DB-->>Strategy: {name: "Alice", ...}
    Strategy->>CM: set("user:42", data, 60000)
    CM->>Ring: getNodes("user:42", 3)
    Ring-->>CM: [Node-3, Node-7, Node-1]
    CM->>Node: put("user:42", data, 60000)
    Node->>Node: evict if needed, store entry
    CM-->>Strategy: done
    Strategy-->>Proxy: data
    Proxy-->>Client: {name: "Alice", ...}

    Note over Client,DB: --- LRU Eviction ---
    Client->>Node: put(k1..k1000)
    Note over Node: memory full
    Node->>Node: eviction.selectVictim()
    Node->>Node: LRU: remove least recently accessed
    Node-->>Client: done
```

## Extensibility

1. **New eviction policies** — Implement `EvictionStrategy` for 2Q, ARC, Clock, or custom policies.

2. **New caching strategies** — Implement `CachingStrategy` for `RefreshAhead` (proactive refresh before expiry) or `ScatterGather` (fan-out to multiple nodes).

3. **Serialization** — Add pluggable serialization (JSON, MessagePack, Protobuf, Avro) via a `Serializer` interface.

4. **Observability** — Add `CacheNode` metrics (hit rate, miss rate, eviction count, memory usage) via a Micrometer/Prometheus reporter.

5. **Persistence** — Add a `PersistenceBackend` (RocksDB, LevelDB) behind `WriteBehind` strategy. Flush writes on a configurable interval or count threshold.

6. **Multi-datacenter replication** — Extend `ReplicationManager` to gossip changes across data centers using CRDTs or bucket-level conflict resolution.

7. **Hot key mitigation** — Add a `HotKeyDetector` that identifies keys exceeding a QPS threshold and automatically replicates them to additional nodes.

8. **Lazy expiration** — Add a background sweeper thread that periodically scans for expired entries (with adaptive sleep based on eviction rate).
