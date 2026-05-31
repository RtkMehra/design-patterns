# SQL Database Internals — Relational Database Engine

## Problem Statement

Applications need to store structured data with relational integrity, support complex queries, and guarantee ACID transactions. A relational database engine manages persistent storage with concurrency control, crash recovery, and query optimization. The system must handle B-tree indexing, MVCC for concurrent access, write-ahead logging for durability, query parsing/planning/execution, and various join strategies.

## Requirements

### Functional
- **ACID transactions:** Atomicity (all-or-nothing), Consistency (constraints), Isolation (MVCC), Durability (WAL)
- **B-tree indexing:** Primary key and secondary indexes; O(log n) insert, search, delete, range scan
- **SQL parsing → planning → execution:** Parse SQL into AST, produce logical plan, optimize into physical plan, execute
- **MVCC concurrency control:** Snapshot isolation; each transaction sees a consistent snapshot; writers don't block readers
- **Buffer pool:** In-memory page cache with LRU eviction; evicts cold pages to disk
- **Write-ahead logging (WAL):** Log every mutation before applying to data pages; replay on crash
- **Replication:** Leader-follower; WAL shipping for async/sync replication
- **Join algorithms:** Nested loop, hash join, merge join

### Non-functional
- **Performance:** 10k+ tps (OLTP); analytical queries scan millions of rows
- **Durability:** fsync WAL before acknowledging commit; zero data loss on crash with sync replication
- **Isolation:** Serializable snapshot isolation (SSI) by default; configurable isolation levels
- **Scalability:** Read replicas via WAL streaming; sharding via partition key
- **Recovery:** ARIES recovery: analyze → redo → undo phases from last checkpoint

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Page` | Fixed-size block (4KB–16KB); unit of I/O between buffer pool and disk |
| `Tuple` | A single row with column values and MVCC metadata (xmin, xmax, txnId) |
| `BTreePage` | Internal node or leaf node of a B-tree index |
| `BTree` | B+ tree index structure with internal nodes (keys + child pointers) and leaf nodes (keys + tuple pointers) |
| `BufferPool` | In-memory cache of pages with LRU eviction and pin/unpin tracking |
| `WalEntry` | A single log record: LSN, transaction ID, page ID, redo/undo data |
| `WalManager` | Appends log entries, manages LSN sequence, handles checkpointing |
| `Transaction` | Encapsulates a transaction context: snapshot, changes, status |
| `MvccManager` | Maintains version chains on tuples; provides per-txn snapshots |
| `Query` | Parsed SQL statement as an AST node |
| `LogicalPlan` | Relational algebra operators (Scan, Filter, Project, Join, Aggregate) |
| `PhysicalPlan` | Executable plan with concrete algorithms (IndexScan, HashJoin, SortMerge) |
| `Executor` | Evaluates a physical plan, producing result tuples |
| `JoinStrategy` | Algorithm for joining two relations |

## Class Diagram

```mermaid
classDiagram
    class Database {
        -Catalog catalog
        -BufferPool bufferPool
        -WalManager wal
        -MvccManager mvcc
        -Executor executor
        +execute(sql) ResultSet
        +beginTransaction() Transaction
        +commit(txn) void
        +rollback(txn) void
        +checkpoint() void
        +recover() void
    }

    class Catalog {
        -Map~string, Table~ tables
        -Map~string, Index~ indexes
        +createTable(schema) Table
        +getTable(name) Table
        +createIndex(table, columns) Index
    }

    class Table {
        +string name
        +Schema schema
        +BTree primaryIndex
        +List~Index~ secondaryIndexes
        +insert(tuple) void
        +update(tuple) void
        +delete(tupleId) void
    }

    class Tuple {
        +RecordId rid
        +List~Value~ columns
        +long xmin
        +long xmax
        +long txnId
        +bool isVisible(snapshot) bool
    }

    class Page {
        +int pageId
        +int lsn
        +bool isDirty
        +bytes data
        +pin() void
        +unpin() void
    }

    class BufferPool {
        -Map~int, Page~ pages
        -List~Page~ lruList
        -int maxPages
        +getPage(pageId) Page
        +pinPage(pageId) Page
        +unpinPage(pageId) void
        +evictPage() void
        +flushAll() void
    }

    class BTree {
        -Node root
        -int order
        +search(key) RecordId
        +insert(key, rid) void
        +delete(key) void
        +rangeScan(from, to) Iterator~RecordId~
    }

    class BTreeNode {
        <<abstract>>
        +List~int~ keys
        +isLeaf() bool
    }

    class InternalNode {
        +List~int~ children
        +findChild(key) int
    }

    class LeafNode {
        +List~RecordId~ values
        +LeafNode next
        +insert(key, rid) void
    }

    class WalManager {
        -List~WalEntry~ log
        -int lastLsn
        -int flushedLsn
        +append(entry) int
        +flush() void
        +checkpoint() void
        +replay() void
    }

    class WalEntry {
        +int lsn
        +long txnId
        +int pageId
        +int offset
        +bytes oldData
        +bytes newData
        +WalType type
    }

    class MvccManager {
        -Map~long, Transaction~ activeTxns
        -long nextTxnId
        +beginSnapshot() Snapshot
        +commitTransaction(txn) void
        +rollbackTransaction(txn) void
        +getSnapshot(txnId) Snapshot
    }

    class Transaction {
        +long txnId
        +Snapshot snapshot
        +List~WalEntry~ changes
        +Status status
        +commit() void
        +rollback() void
    }

    class Snapshot {
        +long txnId
        +Set~long~ activeTxns
        +bool isVisible(xmin, xmax) bool
    }

    class QueryProcessor {
        +parse(sql) AST
        +bind(ast) LogicalPlan
        +optimize(logicalPlan) PhysicalPlan
        +execute(physicalPlan) ResultSet
    }

    class JoinStrategy {
        <<interface>>
        +join(left, right, predicate) Iterator~Tuple~
    }

    class NestedLoopJoin {
        +join(left, right, predicate) Iterator~Tuple~
    }

    class HashJoin {
        +join(left, right, predicate) Iterator~Tuple~
    }

    class MergeJoin {
        +join(left, right, predicate) Iterator~Tuple~
    }

    Database --> Catalog : contains
    Database --> BufferPool : caches
    Database --> WalManager : logs
    Database --> MvccManager : controls
    Database --> QueryProcessor : processes
    Table --> BTree : indexes
    BTree --> BTreeNode : tree of
    BTreeNode <|-- InternalNode
    BTreeNode <|-- LeafNode
    BufferPool --> "many" Page : manages
    WalManager --> "many" WalEntry : contains
    MvccManager --> "many" Transaction : tracks
    Transaction --> Snapshot : sees
    QueryProcessor --> JoinStrategy : uses
    JoinStrategy <|.. NestedLoopJoin
    JoinStrategy <|.. HashJoin
    JoinStrategy <|.. MergeJoin
    Database --> Executor : runs
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy (Storage)** | Pluggable storage engine — `BTreeStorage`, `LSMStorage`, `HeapStorage` |
| **Command** | SQL queries flow through `QueryProcessor` as command objects: `ParseCommand` → `PlanCommand` → `ExecuteCommand` |
| **Template Method** | `QueryProcessor`: parse → bind → optimize → execute as invariant skeleton, with sub-steps overridable |
| **Iterator** | Table scan, index scan, and join operators produce tuples via `Iterator` interface |
| **Strategy (Join)** | `NestedLoopJoin`, `HashJoin`, `MergeJoin` — interchangeable join algorithms |
| **Strategy (Concurrency)** | `OptimisticMVCC`, `PessimisticLocking` — pluggable concurrency control |
| **Memento** | `WalEntry` captures page state for redo/undo; `Checkpoint` saves consistent DB state |
| **Flyweight** | `BufferPool` page cache — shared pages; multiple transactions read the same physical page |
| **Proxy** | `ConnectionPool` proxies database connections; `BufferPool` proxies disk pages |
| **Composite** | AST and plan nodes: `SelectNode` contains `FilterNode`, `JoinNode`, etc. |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <cstring>
#include <functional>
#include <iostream>
#include <list>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <set>
#include <shared_mutex>
#include <sstream>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

// ============================================================
// Type aliases
// ============================================================

using Value = std::string;
using RecordId = int64_t;
using TxnId = int64_t;
using LSN = int64_t;
using PageId = int;

// ============================================================
// Snapshot (for MVCC visibility)
// ============================================================

class Snapshot {
public:
    TxnId txnId;
    std::set<TxnId> activeTxns;

    bool isVisible(TxnId xmin, TxnId xmax) const {
        if (xmax == txnId) return true; // own update
        if (xmin > txnId) return false; // started after this txn
        if (activeTxns.find(xmin) != activeTxns.end()) return false; // xmin still active
        if (xmax > 0 && xmax != txnId) {
            if (activeTxns.find(xmax) == activeTxns.end()) return false; // deleted by committed txn
        }
        return true;
    }
};

// ============================================================
// Tuple (Row with MVCC metadata)
// ============================================================

struct Tuple {
    RecordId rid;
    std::vector<Value> columns;
    TxnId xmin; // creating transaction
    TxnId xmax; // deleting transaction (0 = active)

    bool isVisible(const Snapshot& snap) const {
        return snap.isVisible(xmin, xmax);
    }
};

// ============================================================
// Page
// ============================================================

class Page {
public:
    PageId pageId;
    LSN lsn = 0;
    bool isDirty = false;
    int pinCount = 0;
    std::vector<uint8_t> data;

    explicit Page(PageId id, size_t pageSize = 4096)
        : pageId(id), data(pageSize) {}

    void pin() { pinCount++; }
    void unpin() { if (pinCount > 0) pinCount--; }
    bool isPinned() const { return pinCount > 0; }
};

// ============================================================
// Buffer Pool (Flyweight + Proxy)
// ============================================================

class BufferPool {
    size_t pageSize_;
    size_t maxPages_;
    std::unordered_map<PageId, std::shared_ptr<Page>> pages_;
    std::list<PageId> lruList_;
    mutable std::mutex mtx_;

    void touch(PageId pid) {
        lruList_.remove(pid);
        lruList_.push_front(pid);
    }

    std::shared_ptr<Page> readFromDisk(PageId pid) {
        auto page = std::make_shared<Page>(pid, pageSize_);
        // In production: pread() from file at offset pid * pageSize_
        pages_[pid] = page;
        lruList_.push_front(pid);
        return page;
    }

public:
    BufferPool(size_t maxPages = 1000, size_t pageSize = 4096)
        : maxPages_(maxPages), pageSize_(pageSize) {}

    std::shared_ptr<Page> getPage(PageId pid) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = pages_.find(pid);
        if (it != pages_.end()) {
            touch(pid);
            return it->second;
        }
        if (pages_.size() >= maxPages_) evictPage();
        return readFromDisk(pid);
    }

    void evictPage() {
        for (auto it = lruList_.rbegin(); it != lruList_.rend(); ++it) {
            auto pageIt = pages_.find(*it);
            if (pageIt != pages_.end() && !pageIt->second->isPinned()) {
                if (pageIt->second->isDirty) {
                    // In production: pwrite() to disk
                }
                pages_.erase(pageIt);
                lruList_.remove(*it);
                return;
            }
        }
    }

    void flushAll() {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto& [pid, page] : pages_) {
            if (page->isDirty) {
                // In production: pwrite() to disk
                page->isDirty = false;
            }
        }
    }
};

// ============================================================
// WAL Entry (Memento)
// ============================================================

enum class WalType { INSERT, UPDATE, DELETE, COMMIT, CHECKPOINT };

struct WalEntry {
    LSN lsn;
    TxnId txnId;
    PageId pageId;
    int offset;
    std::vector<uint8_t> oldData;
    std::vector<uint8_t> newData;
    WalType type;
};

// ============================================================
// WAL Manager
// ============================================================

class WalManager {
    std::vector<WalEntry> log_;
    std::atomic<LSN> lastLsn_{0};
    std::atomic<LSN> flushedLsn_{0};
    std::mutex mtx_;

public:
    LSN append(WalEntry entry) {
        std::lock_guard<std::mutex> lock(mtx_);
        entry.lsn = ++lastLsn_;
        log_.push_back(std::move(entry));
        return lastLsn_.load();
    }

    void flush() {
        std::lock_guard<std::mutex> lock(mtx_);
        // In production: fsync() WAL file
        flushedLsn_ = lastLsn_.load();
    }

    void checkpoint() {
        std::lock_guard<std::mutex> lock(mtx_);
        // In production: write checkpoint record, truncate log
        log_.push_back({++lastLsn_, 0, 0, 0, {}, {}, WalType::CHECKPOINT});
        flushedLsn_ = lastLsn_.load();
    }

    void replay(std::function<void(const WalEntry&)> applyFn) {
        // ARIES: scan from last checkpoint, redo all committed, undo uncommitted
        for (const auto& entry : log_) {
            if (entry.type != WalType::CHECKPOINT) {
                applyFn(entry);
            }
        }
    }

    std::vector<WalEntry> getEntriesSince(LSN since) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<WalEntry> result;
        for (const auto& e : log_) {
            if (e.lsn > since) result.push_back(e);
        }
        return result;
    }
};

// ============================================================
// B-Tree Node
// ============================================================

class BTreeNode {
public:
    bool isLeaf;
    std::vector<int> keys;

    explicit BTreeNode(bool leaf) : isLeaf(leaf) {}
    virtual ~BTreeNode() = default;
};

class InternalNode : public BTreeNode {
public:
    std::vector<PageId> children;

    InternalNode() : BTreeNode(false) {}

    PageId findChild(int key) {
        size_t i = 0;
        while (i < keys.size() && keys[i] <= key) ++i;
        return children[i];
    }
};

class LeafNode : public BTreeNode {
public:
    std::vector<RecordId> values;
    PageId next = -1; // next leaf (linked list for range scan)

    LeafNode() : BTreeNode(true) {}

    void insert(int key, RecordId rid) {
        auto it = std::upper_bound(keys.begin(), keys.end(), key);
        size_t pos = it - keys.begin();
        keys.insert(it, key);
        values.insert(values.begin() + static_cast<long>(pos), rid);
    }
};

// ============================================================
// B+ Tree
// ============================================================

class BTree {
    PageId rootPageId_;
    int order_;
    BufferPool& pool_;

    std::shared_ptr<BTreeNode> readNode(PageId pid) {
        auto page = pool_.getPage(pid);
        // In production: deserialize from page data
        return std::make_shared<LeafNode>(); // stub
    }

public:
    BTree(PageId root, int order, BufferPool& pool)
        : rootPageId_(root), order_(order), pool_(pool) {}

    RecordId search(int key) {
        auto node = readNode(rootPageId_);
        while (!node->isLeaf) {
            auto internal = std::static_pointer_cast<InternalNode>(node);
            node = readNode(internal->findChild(key));
        }
        auto leaf = std::static_pointer_cast<LeafNode>(node);
        for (size_t i = 0; i < leaf->keys.size(); ++i) {
            if (leaf->keys[i] == key) return leaf->values[i];
        }
        return -1;
    }

    void insert(int key, RecordId rid) {
        // In production: recursive insert with split propagation
        auto leaf = std::static_pointer_cast<LeafNode>(readNode(rootPageId_));
        leaf->insert(key, rid);
    }

    std::vector<RecordId> rangeScan(int from, int to) {
        std::vector<RecordId> results;
        auto node = readNode(rootPageId_);
        while (!node->isLeaf) {
            auto internal = std::static_pointer_cast<InternalNode>(node);
            node = readNode(internal->findChild(from));
        }

        auto leaf = std::static_pointer_cast<LeafNode>(node);
        while (leaf) {
            for (size_t i = 0; i < leaf->keys.size(); ++i) {
                if (leaf->keys[i] >= from && leaf->keys[i] <= to) {
                    results.push_back(leaf->values[i]);
                }
                if (leaf->keys[i] > to) return results;
            }
            if (leaf->next >= 0) {
                leaf = std::static_pointer_cast<LeafNode>(readNode(leaf->next));
            } else break;
        }
        return results;
    }
};

// ============================================================
// MVCC Manager
// ============================================================

enum class TxnStatus { ACTIVE, COMMITTED, ABORTED };

class Transaction {
public:
    TxnId txnId;
    std::unique_ptr<Snapshot> snapshot;
    std::vector<WalEntry> changes;
    TxnStatus status = TxnStatus::ACTIVE;
};

class MvccManager {
    std::atomic<TxnId> nextTxnId_{1};
    std::map<TxnId, std::shared_ptr<Transaction>> activeTxns_;
    std::mutex mtx_;

public:
    std::shared_ptr<Transaction> beginTransaction() {
        auto txn = std::make_shared<Transaction>();
        txn->txnId = nextTxnId_++;
        auto snap = std::make_unique<Snapshot>();
        snap->txnId = txn->txnId;
        {
            std::lock_guard<std::mutex> lock(mtx_);
            for (const auto& [id, _] : activeTxns_) {
                snap->activeTxns.insert(id);
            }
            activeTxns_[txn->txnId] = txn;
        }
        txn->snapshot = std::move(snap);
        return txn;
    }

    void commitTransaction(const std::shared_ptr<Transaction>& txn) {
        txn->status = TxnStatus::COMMITTED;
        std::lock_guard<std::mutex> lock(mtx_);
        activeTxns_.erase(txn->txnId);
    }

    void rollbackTransaction(const std::shared_ptr<Transaction>& txn) {
        txn->status = TxnStatus::ABORTED;
        std::lock_guard<std::mutex> lock(mtx_);
        activeTxns_.erase(txn->txnId);
    }

    std::unique_ptr<Snapshot> getSnapshot() {
        auto snap = std::make_unique<Snapshot>();
        snap->txnId = nextTxnId_.load();
        {
            std::lock_guard<std::mutex> lock(mtx_);
            for (const auto& [id, _] : activeTxns_) {
                snap->activeTxns.insert(id);
            }
        }
        return snap;
    }

    TxnId getNextTxnId() { return nextTxnId_++; }
};

// ============================================================
// Join Strategy
// ============================================================

using TupleIterator = std::function<std::optional<Tuple>()>;

class JoinStrategy {
public:
    virtual ~JoinStrategy() = default;
    virtual TupleIterator join(TupleIterator left, TupleIterator right,
                                std::function<bool(const Tuple&, const Tuple&)> predicate) = 0;
};

class NestedLoopJoin : public JoinStrategy {
public:
    TupleIterator join(TupleIterator left, TupleIterator right,
                        std::function<bool(const Tuple&, const Tuple&)> predicate) override {
        auto leftTuples = std::make_shared<std::vector<Tuple>>();
        auto rightTuples = std::make_shared<std::vector<Tuple>>();
        {
            auto t = left();
            while (t) { leftTuples->push_back(*t); t = left(); }
        }
        {
            auto t = right();
            while (t) { rightTuples->push_back(*t); t = right(); }
        }

        auto it = std::make_shared<size_t>(0);
        auto jt = std::make_shared<size_t>(0);

        return [leftTuples, rightTuples, predicate, it, jt]() -> std::optional<Tuple> {
            while (*it < leftTuples->size()) {
                while (*jt < rightTuples->size()) {
                    if (predicate((*leftTuples)[*it], (*rightTuples)[*jt])) {
                        Tuple result;
                        result.columns = (*leftTuples)[*it].columns;
                        result.columns.insert(result.columns.end(),
                            (*rightTuples)[*jt].columns.begin(),
                            (*rightTuples)[*jt].columns.end());
                        (*jt)++;
                        return result;
                    }
                    (*jt)++;
                }
                (*it)++;
                *jt = 0;
            }
            return std::nullopt;
        };
    }
};

class HashJoin : public JoinStrategy {
public:
    TupleIterator join(TupleIterator left, TupleIterator right,
                        std::function<bool(const Tuple&, const Tuple&)> predicate) override {
        auto leftTuples = std::make_shared<std::vector<Tuple>>();
        auto hashTable = std::make_shared<std::unordered_multimap<std::string, Tuple>>();
        auto rightBuf = std::make_shared<std::vector<Tuple>>();

        // Build phase: hash left side on join key (first column assumed)
        {
            auto t = left();
            while (t) {
                leftTuples->push_back(*t);
                if (!t->columns.empty()) hashTable->insert({t->columns[0], *t});
                t = left();
            }
        }
        // Collect right side
        {
            auto t = right();
            while (t) { rightBuf->push_back(*t); t = right(); }
        }

        auto it = std::make_shared<size_t>(0);
        auto htIt = std::make_shared<std::unordered_multimap<std::string, Tuple>::iterator>();

        return [leftTuples, hashTable, rightBuf, predicate, it, htIt]() -> std::optional<Tuple> {
            while (*it < rightBuf->size()) {
                if (*htIt == hashTable->end()) {
                    const auto& rightTuple = (*rightBuf)[*it];
                    if (rightTuple.columns.empty()) { (*it)++; continue; }
                    auto range = hashTable->equal_range(rightTuple.columns[0]);
                    *htIt = range.first;
                }
                if (*htIt != hashTable->end()) {
                    Tuple result;
                    result.columns = htIt->second.columns;
                    result.columns.insert(result.columns.end(),
                        (*rightBuf)[*it].columns.begin(),
                        (*rightBuf)[*it].columns.end());
                    ++(*htIt);
                    return result;
                }
                (*it)++;
                *htIt = {};
            }
            return std::nullopt;
        };
    }
};

// ============================================================
// Query Processing (Template Method + Command)
// ============================================================

enum class NodeType { SELECT, PROJECT, FILTER, JOIN, SCAN };

struct PlanNode {
    NodeType type;
    std::string tableName;
    std::vector<std::string> columns;
    std::string predicate;
    std::vector<std::unique_ptr<PlanNode>> children;
};

class QueryExecutor {
public:
    virtual ~QueryExecutor() = default;
    virtual TupleIterator execute(const PlanNode& plan) = 0;
};

class SimpleExecutor : public QueryExecutor {
    std::map<std::string, std::vector<Tuple>> tables_;

    TupleIterator scanTable(const std::string& name) {
        auto tuples = std::make_shared<std::vector<Tuple>>(tables_[name]);
        auto idx = std::make_shared<size_t>(0);
        return [tuples, idx]() -> std::optional<Tuple> {
            if (*idx < tuples->size()) return (*tuples)[(*idx)++];
            return std::nullopt;
        };
    }

public:
    void addTable(const std::string& name, std::vector<Tuple> tuples) {
        tables_[name] = std::move(tuples);
    }

    TupleIterator execute(const PlanNode& plan) override {
        switch (plan.type) {
            case NodeType::SCAN:
                return scanTable(plan.tableName);
            case NodeType::FILTER: {
                auto child = execute(*plan.children[0]);
                auto predicate = plan.predicate;
                return [child, predicate]() -> std::optional<Tuple> {
                    while (auto t = child()) {
                        // Simple equality filter: column=value
                        auto eqPos = predicate.find('=');
                        if (eqPos != std::string::npos) {
                            std::string val = predicate.substr(eqPos + 1);
                            if (!t->columns.empty() && t->columns[0] == val) return t;
                        }
                    }
                    return std::nullopt;
                };
            }
            case NodeType::PROJECT: {
                auto child = execute(*plan.children[0]);
                auto cols = plan.columns;
                return [child, cols]() -> std::optional<Tuple> {
                    auto t = child();
                    if (!t) return std::nullopt;
                    // In production: select only requested columns
                    return t;
                };
            }
            default:
                return []() -> std::optional<Tuple> { return std::nullopt; };
        }
    }
};

// ============================================================
// Database (Facade)
// ============================================================

class Database {
    BufferPool bufferPool_;
    WalManager wal_;
    MvccManager mvcc_;
    SimpleExecutor executor_;
    std::mutex mtx_;

public:
    Database() : bufferPool_(1000, 4096) {}

    std::shared_ptr<Transaction> beginTransaction() {
        return mvcc_.beginTransaction();
    }

    void commit(const std::shared_ptr<Transaction>& txn) {
        // Flush all WAL entries for this transaction
        LSN lastLSN = 0;
        for (auto& entry : txn->changes) {
            lastLSN = wal_.append(std::move(entry));
        }
        // Append commit record
        WalEntry commitEntry{0, txn->txnId, 0, 0, {}, {}, WalType::COMMIT};
        wal_.append(std::move(commitEntry));
        wal_.flush();
        mvcc_.commitTransaction(txn);
    }

    void rollback(const std::shared_ptr<Transaction>& txn) {
        mvcc_.rollbackTransaction(txn);
    }

    // Simulated insert with WAL logging
    void insert(const std::shared_ptr<Transaction>& txn, const std::string& table,
                const std::vector<Value>& values) {
        WalEntry entry;
        entry.txnId = txn->txnId;
        entry.pageId = 1; // stub page
        entry.type = WalType::INSERT;
        entry.newData.resize(values.size() * 64);
        txn->changes.push_back(std::move(entry));

        Tuple tuple;
        tuple.rid = rand();
        tuple.columns = values;
        tuple.xmin = txn->txnId;
        tuple.xmax = 0;
        // In production: insert into table's B-tree
    }

    void addTable(const std::string& name, std::vector<Tuple> tuples) {
        executor_.addTable(name, std::move(tuples));
    }

    TupleIterator executeQuery(const PlanNode& plan) {
        return executor_.execute(plan);
    }

    void checkpoint() { wal_.checkpoint(); }

    void recover() {
        wal_.replay([&](const WalEntry& entry) {
            // In production: apply redo for committed, undo for uncommitted
        });
    }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Snapshot (MVCC visibility)
// ============================================================

class Snapshot {
    constructor(txnId, activeTxns = new Set()) {
        this.txnId = txnId;
        this.activeTxns = activeTxns;
    }

    isVisible(xmin, xmax) {
        if (xmax === this.txnId) return true;
        if (xmin > this.txnId) return false;
        if (this.activeTxns.has(xmin)) return false;
        if (xmax > 0 && xmax !== this.txnId) {
            if (!this.activeTxns.has(xmax)) return false;
        }
        return true;
    }
}

// ============================================================
// Tuple with MVCC metadata
// ============================================================

class Tuple {
    constructor(rid, columns, xmin = 0, xmax = 0) {
        this.rid = rid;
        this.columns = columns;
        this.xmin = xmin;
        this.xmax = xmax;
    }

    isVisible(snapshot) {
        return snapshot.isVisible(this.xmin, this.xmax);
    }
}

// ============================================================
// Page
// ============================================================

class Page {
    constructor(pageId, size = 4096) {
        this.pageId = pageId;
        this.lsn = 0;
        this.isDirty = false;
        this.pinCount = 0;
        this.data = new Uint8Array(size);
    }

    pin() { this.pinCount++; }
    unpin() { if (this.pinCount > 0) this.pinCount--; }
    isPinned() { return this.pinCount > 0; }
}

// ============================================================
// Buffer Pool
// ============================================================

class BufferPool {
    constructor(maxPages = 1000, pageSize = 4096) {
        this.pages = new Map();
        this.lruList = [];
        this.maxPages = maxPages;
        this.pageSize = pageSize;
    }

    touch(pid) {
        this.lruList = this.lruList.filter(id => id !== pid);
        this.lruList.unshift(pid);
    }

    getPage(pid) {
        if (this.pages.has(pid)) {
            this.touch(pid);
            return this.pages.get(pid);
        }
        if (this.pages.size >= this.maxPages) this.evictPage();
        const page = new Page(pid, this.pageSize);
        this.pages.set(pid, page);
        this.lruList.unshift(pid);
        return page;
    }

    evictPage() {
        for (let i = this.lruList.length - 1; i >= 0; i--) {
            const pid = this.lruList[i];
            const page = this.pages.get(pid);
            if (page && !page.isPinned()) {
                if (page.isDirty) { /* write to disk */ }
                this.pages.delete(pid);
                this.lruList.splice(i, 1);
                return;
            }
        }
    }

    flushAll() {
        for (const page of this.pages.values()) {
            if (page.isDirty) {
                // write to disk
                page.isDirty = false;
            }
        }
    }
}

// ============================================================
// WAL Entry
// ============================================================

const WalType = { INSERT: 'INSERT', UPDATE: 'UPDATE', DELETE: 'DELETE', COMMIT: 'COMMIT', CHECKPOINT: 'CHECKPOINT' };

class WalEntry {
    constructor(txnId, pageId, type, oldData, newData) {
        this.lsn = 0;
        this.txnId = txnId;
        this.pageId = pageId;
        this.offset = 0;
        this.oldData = oldData || new Uint8Array();
        this.newData = newData || new Uint8Array();
        this.type = type;
    }
}

// ============================================================
// WAL Manager
// ============================================================

class WalManager {
    constructor() {
        this.log = [];
        this.lastLsn = 0;
        this.flushedLsn = 0;
    }

    append(entry) {
        entry.lsn = ++this.lastLsn;
        this.log.push(entry);
        return this.lastLsn;
    }

    flush() {
        // fsync() WAL file
        this.flushedLsn = this.lastLsn;
    }

    checkpoint() {
        this.log.push(new WalEntry(0, 0, WalType.CHECKPOINT));
        this.flushedLsn = ++this.lastLsn;
    }

    replay(applyFn) {
        for (const entry of this.log) {
            if (entry.type !== WalType.CHECKPOINT) applyFn(entry);
        }
    }
}

// ============================================================
// B-Tree Node
// ============================================================

class BTreeNode {
    constructor(isLeaf) {
        this.isLeaf = isLeaf;
        this.keys = [];
    }
}

class InternalNode extends BTreeNode {
    constructor() {
        super(false);
        this.children = [];
    }

    findChild(key) {
        let i = 0;
        while (i < this.keys.length && this.keys[i] <= key) i++;
        return this.children[i];
    }
}

class LeafNode extends BTreeNode {
    constructor() {
        super(true);
        this.values = [];
        this.next = -1;
    }

    insert(key, rid) {
        let pos = this.keys.findIndex(k => k > key);
        if (pos === -1) pos = this.keys.length;
        this.keys.splice(pos, 0, key);
        this.values.splice(pos, 0, rid);
    }
}

// ============================================================
// B+ Tree
// ============================================================

class BTree {
    constructor(rootPageId, order, pool) {
        this.rootPageId = rootPageId;
        this.order = order;
        this.pool = pool;
    }

    search(key) {
        let node = this.readNode(this.rootPageId);
        while (!node.isLeaf) {
            node = this.readNode(node.findChild(key));
        }
        for (let i = 0; i < node.keys.length; i++) {
            if (node.keys[i] === key) return node.values[i];
        }
        return -1;
    }

    insert(key, rid) {
        const node = this.readNode(this.rootPageId);
        node.insert(key, rid);
    }

    rangeScan(from, to) {
        const results = [];
        let node = this.readNode(this.rootPageId);
        while (!node.isLeaf) {
            node = this.readNode(node.findChild(from));
        }
        while (node) {
            for (let i = 0; i < node.keys.length; i++) {
                if (node.keys[i] >= from && node.keys[i] <= to) results.push(node.values[i]);
                if (node.keys[i] > to) return results;
            }
            if (node.next >= 0) node = this.readNode(node.next);
            else break;
        }
        return results;
    }

    readNode(pid) {
        // Stub: deserialize from page
        return new LeafNode();
    }
}

// ============================================================
// MVCC Manager
// ============================================================

class Transaction {
    constructor(txnId) {
        this.txnId = txnId;
        this.snapshot = null;
        this.changes = [];
        this.status = 'ACTIVE';
    }
}

class MvccManager {
    constructor() {
        this.nextTxnId = 1;
        this.activeTxns = new Map();
    }

    beginTransaction() {
        const txn = new Transaction(this.nextTxnId++);
        const active = new Set();
        for (const id of this.activeTxns.keys()) active.add(id);
        txn.snapshot = new Snapshot(txn.txnId, active);
        this.activeTxns.set(txn.txnId, txn);
        return txn;
    }

    commitTransaction(txn) {
        txn.status = 'COMMITTED';
        this.activeTxns.delete(txn.txnId);
    }

    rollbackTransaction(txn) {
        txn.status = 'ABORTED';
        this.activeTxns.delete(txn.txnId);
    }
}

// ============================================================
// Join Strategy
// ============================================================

class NestedLoopJoin {
    join(leftIter, rightIter, predicate) {
        const left = [];
        const right = [];
        let t;
        while ((t = leftIter()) !== null) left.push(t);
        while ((t = rightIter()) !== null) right.push(t);

        let i = 0, j = 0;
        return () => {
            while (i < left.length) {
                while (j < right.length) {
                    if (predicate(left[i], right[j])) {
                        const result = new Tuple(0, [...left[i].columns, ...right[j].columns]);
                        j++;
                        return result;
                    }
                    j++;
                }
                i++;
                j = 0;
            }
            return null;
        };
    }
}

class HashJoin {
    join(leftIter, rightIter, predicate) {
        const left = [];
        const hashTable = new Map();
        const right = [];

        let t;
        while ((t = leftIter()) !== null) {
            left.push(t);
            if (t.columns.length > 0) {
                const key = t.columns[0];
                if (!hashTable.has(key)) hashTable.set(key, []);
                hashTable.get(key).push(t);
            }
        }
        while ((t = rightIter()) !== null) right.push(t);

        let i = 0;
        let htIter = null;
        let bucket = [];

        return () => {
            while (i < right.length) {
                if (!htIter && right[i].columns.length > 0) {
                    bucket = hashTable.get(right[i].columns[0]) || [];
                    htIter = 0;
                }
                if (htIter !== null && htIter < bucket.length) {
                    const result = new Tuple(0, [...bucket[htIter].columns, ...right[i].columns]);
                    htIter++;
                    return result;
                }
                i++;
                htIter = null;
                bucket = [];
            }
            return null;
        };
    }
}

// ============================================================
// Query Processing
// ============================================================

const NodeType = { SELECT: 'SELECT', PROJECT: 'PROJECT', FILTER: 'FILTER', JOIN: 'JOIN', SCAN: 'SCAN' };

class PlanNode {
    constructor(type, tableName = '', columns = [], predicate = '') {
        this.type = type;
        this.tableName = tableName;
        this.columns = columns;
        this.predicate = predicate;
        this.children = [];
    }
}

class SimpleExecutor {
    constructor() {
        this.tables = new Map();
    }

    addTable(name, tuples) { this.tables.set(name, tuples); }

    scanTable(name) {
        const tuples = this.tables.get(name) || [];
        let i = 0;
        return () => i < tuples.length ? tuples[i++] : null;
    }

    execute(plan) {
        switch (plan.type) {
            case NodeType.SCAN:
                return this.scanTable(plan.tableName);
            case NodeType.FILTER: {
                const child = this.execute(plan.children[0]);
                const predicate = plan.predicate;
                return () => {
                    while (true) {
                        const t = child();
                        if (!t) return null;
                        const eqPos = predicate.indexOf('=');
                        if (eqPos !== -1) {
                            const val = predicate.slice(eqPos + 1);
                            if (t.columns[0] === val) return t;
                        }
                    }
                };
            }
            case NodeType.PROJECT: {
                const child = this.execute(plan.children[0]);
                return () => child();
            }
            default:
                return () => null;
        }
    }
}

// ============================================================
// Database (Facade)
// ============================================================

class Database {
    constructor() {
        this.bufferPool = new BufferPool();
        this.wal = new WalManager();
        this.mvcc = new MvccManager();
        this.executor = new SimpleExecutor();
    }

    beginTransaction() { return this.mvcc.beginTransaction(); }

    commit(txn) {
        for (const entry of txn.changes) this.wal.append(entry);
        this.wal.append(new WalEntry(txn.txnId, 0, WalType.COMMIT));
        this.wal.flush();
        this.mvcc.commitTransaction(txn);
    }

    rollback(txn) { this.mvcc.rollbackTransaction(txn); }

    insert(txn, table, values) {
        const entry = new WalEntry(txn.txnId, 1, WalType.INSERT);
        txn.changes.push(entry);
        const tuple = new Tuple(0, values, txn.txnId, 0);
        // In production: insert into table B-tree
    }

    addTable(name, tuples) { this.executor.addTable(name, tuples); }

    executeQuery(plan) { return this.executor.execute(plan); }

    checkpoint() { this.wal.checkpoint(); }

    recover() {
        this.wal.replay((entry) => {
            // Apply redo for committed, undo for uncommitted
        });
    }
}
```

### TypeScript

```typescript
// ============================================================
// Types
// ============================================================

type Value = string;
type RecordId = number;
type TxnId = number;
type LSN = number;
type PageId = number;

// ============================================================
// Snapshot
// ============================================================

class Snapshot {
    constructor(
        public txnId: TxnId,
        public activeTxns: Set<TxnId> = new Set()
    ) {}

    isVisible(xmin: TxnId, xmax: TxnId): boolean {
        if (xmax === this.txnId) return true;
        if (xmin > this.txnId) return false;
        if (this.activeTxns.has(xmin)) return false;
        if (xmax > 0 && xmax !== this.txnId) {
            if (!this.activeTxns.has(xmax)) return false;
        }
        return true;
    }
}

// ============================================================
// Tuple
// ============================================================

class Tuple {
    constructor(
        public rid: RecordId,
        public columns: Value[],
        public xmin: TxnId = 0,
        public xmax: TxnId = 0
    ) {}

    isVisible(snapshot: Snapshot): boolean {
        return snapshot.isVisible(this.xmin, this.xmax);
    }
}

// ============================================================
// Page
// ============================================================

class Page {
    lsn: LSN = 0;
    isDirty: boolean = false;
    pinCount: number = 0;
    data: Uint8Array;

    constructor(public pageId: PageId, size: number = 4096) {
        this.data = new Uint8Array(size);
    }

    pin(): void { this.pinCount++; }
    unpin(): void { if (this.pinCount > 0) this.pinCount--; }
    isPinned(): boolean { return this.pinCount > 0; }
}

// ============================================================
// Buffer Pool
// ============================================================

class BufferPool {
    private pages: Map<PageId, Page> = new Map();
    private lruList: PageId[] = [];

    constructor(
        private maxPages: number = 1000,
        private pageSize: number = 4096
    ) {}

    private touch(pid: PageId): void {
        this.lruList = this.lruList.filter(id => id !== pid);
        this.lruList.unshift(pid);
    }

    getPage(pid: PageId): Page {
        if (this.pages.has(pid)) {
            this.touch(pid);
            return this.pages.get(pid)!;
        }
        if (this.pages.size >= this.maxPages) this.evictPage();
        const page = new Page(pid, this.pageSize);
        this.pages.set(pid, page);
        this.lruList.unshift(pid);
        return page;
    }

    private evictPage(): void {
        for (let i = this.lruList.length - 1; i >= 0; i--) {
            const pid = this.lruList[i]!;
            const page = this.pages.get(pid);
            if (page && !page.isPinned()) {
                if (page.isDirty) { /* write to disk */ }
                this.pages.delete(pid);
                this.lruList.splice(i, 1);
                return;
            }
        }
    }

    flushAll(): void {
        for (const page of this.pages.values()) {
            if (page.isDirty) {
                /* write to disk */
                page.isDirty = false;
            }
        }
    }
}

// ============================================================
// WAL
// ============================================================

enum WalType { INSERT = 'INSERT', UPDATE = 'UPDATE', DELETE = 'DELETE', COMMIT = 'COMMIT', CHECKPOINT = 'CHECKPOINT' }

class WalEntry {
    lsn: LSN = 0;
    offset: number = 0;

    constructor(
        public txnId: TxnId,
        public pageId: PageId,
        public type: WalType,
        public oldData: Uint8Array = new Uint8Array(),
        public newData: Uint8Array = new Uint8Array()
    ) {}
}

class WalManager {
    private log: WalEntry[] = [];
    private lastLsn: LSN = 0;
    private flushedLsn: LSN = 0;

    append(entry: WalEntry): LSN {
        entry.lsn = ++this.lastLsn;
        this.log.push(entry);
        return this.lastLsn;
    }

    flush(): void {
        // fsync() WAL file
        this.flushedLsn = this.lastLsn;
    }

    checkpoint(): void {
        this.log.push(new WalEntry(0, 0, WalType.CHECKPOINT));
        this.flushedLsn = ++this.lastLsn;
    }

    replay(applyFn: (entry: WalEntry) => void): void {
        for (const entry of this.log) {
            if (entry.type !== WalType.CHECKPOINT) applyFn(entry);
        }
    }
}

// ============================================================
// B-Tree
// ============================================================

abstract class BTreeNode {
    keys: number[] = [];
    constructor(public isLeaf: boolean) {}
}

class InternalNode extends BTreeNode {
    children: PageId[] = [];

    constructor() { super(false); }

    findChild(key: number): PageId {
        let i = 0;
        while (i < this.keys.length && this.keys[i]! <= key) i++;
        return this.children[i]!;
    }
}

class LeafNode extends BTreeNode {
    values: RecordId[] = [];
    next: PageId = -1;

    constructor() { super(true); }

    insert(key: number, rid: RecordId): void {
        const pos = this.keys.findIndex(k => k > key);
        const idx = pos === -1 ? this.keys.length : pos;
        this.keys.splice(idx, 0, key);
        this.values.splice(idx, 0, rid);
    }
}

class BTree {
    constructor(
        private rootPageId: PageId,
        private order: number,
        private pool: BufferPool
    ) {}

    private readNode(_pid: PageId): BTreeNode {
        // Stub: deserialize from page
        return new LeafNode();
    }

    search(key: number): RecordId {
        let node = this.readNode(this.rootPageId);
        while (!node.isLeaf) {
            node = this.readNode((node as InternalNode).findChild(key));
        }
        const leaf = node as LeafNode;
        const idx = leaf.keys.indexOf(key);
        return idx >= 0 ? leaf.values[idx]! : -1;
    }

    insert(key: number, rid: RecordId): void {
        const node = this.readNode(this.rootPageId);
        (node as LeafNode).insert(key, rid);
    }

    rangeScan(from: number, to: number): RecordId[] {
        const results: RecordId[] = [];
        let node = this.readNode(this.rootPageId);
        while (!node.isLeaf) {
            node = this.readNode((node as InternalNode).findChild(from));
        }
        let leaf = node as LeafNode;
        while (leaf) {
            for (let i = 0; i < leaf.keys.length; i++) {
                if (leaf.keys[i]! >= from && leaf.keys[i]! <= to) results.push(leaf.values[i]!);
                if (leaf.keys[i]! > to) return results;
            }
            if (leaf.next >= 0) leaf = this.readNode(leaf.next) as LeafNode;
            else break;
        }
        return results;
    }
}

// ============================================================
// MVCC Manager
// ============================================================

enum TxnStatus { ACTIVE = 'ACTIVE', COMMITTED = 'COMMITTED', ABORTED = 'ABORTED' }

class Transaction {
    snapshot: Snapshot | null = null;
    changes: WalEntry[] = [];
    status: TxnStatus = TxnStatus.ACTIVE;

    constructor(public txnId: TxnId) {}
}

class MvccManager {
    private nextTxnId: TxnId = 1;
    private activeTxns: Map<TxnId, Transaction> = new Map();

    beginTransaction(): Transaction {
        const txn = new Transaction(this.nextTxnId++);
        const active = new Set(this.activeTxns.keys());
        txn.snapshot = new Snapshot(txn.txnId, active);
        this.activeTxns.set(txn.txnId, txn);
        return txn;
    }

    commitTransaction(txn: Transaction): void {
        txn.status = TxnStatus.COMMITTED;
        this.activeTxns.delete(txn.txnId);
    }

    rollbackTransaction(txn: Transaction): void {
        txn.status = TxnStatus.ABORTED;
        this.activeTxns.delete(txn.txnId);
    }
}

// ============================================================
// Join Strategy
// ============================================================

type TupleIterator = () => Tuple | null;
type JoinPredicate = (a: Tuple, b: Tuple) => boolean;

interface JoinStrategy {
    join(left: TupleIterator, right: TupleIterator, predicate: JoinPredicate): TupleIterator;
}

class NestedLoopJoin implements JoinStrategy {
    join(left: TupleIterator, right: TupleIterator, predicate: JoinPredicate): TupleIterator {
        const leftTuples: Tuple[] = [];
        const rightTuples: Tuple[] = [];
        let t: Tuple | null;
        while ((t = left()) !== null) leftTuples.push(t);
        while ((t = right()) !== null) rightTuples.push(t);

        let i = 0, j = 0;
        return () => {
            while (i < leftTuples.length) {
                while (j < rightTuples.length) {
                    if (predicate(leftTuples[i]!, rightTuples[j]!)) {
                        const result = new Tuple(0, [...leftTuples[i]!.columns, ...rightTuples[j]!.columns]);
                        j++;
                        return result;
                    }
                    j++;
                }
                i++;
                j = 0;
            }
            return null;
        };
    }
}

class HashJoin implements JoinStrategy {
    join(left: TupleIterator, right: TupleIterator, _predicate: JoinPredicate): TupleIterator {
        const hashTable = new Map<string, Tuple[]>();
        const rightTuples: Tuple[] = [];

        let t: Tuple | null;
        while ((t = left()) !== null) {
            if (t.columns.length > 0) {
                const key = t.columns[0]!;
                if (!hashTable.has(key)) hashTable.set(key, []);
                hashTable.get(key)!.push(t);
            }
        }
        while ((t = right()) !== null) rightTuples.push(t);

        let i = 0;
        let bucket: Tuple[] = [];
        let bucketIdx = 0;

        return () => {
            while (i < rightTuples.length) {
                if (bucketIdx >= bucket.length) {
                    const key = rightTuples[i]!.columns[0];
                    bucket = key ? hashTable.get(key) ?? [] : [];
                    bucketIdx = 0;
                }
                if (bucketIdx < bucket.length) {
                    const result = new Tuple(0, [...bucket[bucketIdx]!.columns, ...rightTuples[i]!.columns]);
                    bucketIdx++;
                    return result;
                }
                i++;
                bucketIdx = 0;
            }
            return null;
        };
    }
}

// ============================================================
// Query Processing
// ============================================================

enum NodeType { SELECT = 'SELECT', PROJECT = 'PROJECT', FILTER = 'FILTER', JOIN = 'JOIN', SCAN = 'SCAN' }

class PlanNode {
    children: PlanNode[] = [];

    constructor(
        public type: NodeType,
        public tableName: string = '',
        public columns: string[] = [],
        public predicate: string = ''
    ) {}
}

interface QueryExecutor {
    execute(plan: PlanNode): TupleIterator;
}

class SimpleExecutor implements QueryExecutor {
    private tables: Map<string, Tuple[]> = new Map();

    addTable(name: string, tuples: Tuple[]): void {
        this.tables.set(name, tuples);
    }

    private scanTable(name: string): TupleIterator {
        const tuples = this.tables.get(name) ?? [];
        let i = 0;
        return () => i < tuples.length ? tuples[i++] : null;
    }

    execute(plan: PlanNode): TupleIterator {
        switch (plan.type) {
            case NodeType.SCAN:
                return this.scanTable(plan.tableName);
            case NodeType.FILTER: {
                const child = this.execute(plan.children[0]!);
                const predicate = plan.predicate;
                return () => {
                    while (true) {
                        const t = child();
                        if (!t) return null;
                        const eqPos = predicate.indexOf('=');
                        if (eqPos !== -1) {
                            const val = predicate.slice(eqPos + 1);
                            if (t.columns[0] === val) return t;
                        }
                    }
                };
            }
            case NodeType.PROJECT: {
                const child = this.execute(plan.children[0]!);
                return () => child();
            }
            default:
                return () => null;
        }
    }
}

// ============================================================
// Database (Facade)
// ============================================================

class Database {
    readonly bufferPool: BufferPool = new BufferPool();
    readonly wal: WalManager = new WalManager();
    readonly mvcc: MvccManager = new MvccManager();
    readonly executor: SimpleExecutor = new SimpleExecutor();

    beginTransaction(): Transaction { return this.mvcc.beginTransaction(); }

    commit(txn: Transaction): void {
        for (const entry of txn.changes) this.wal.append(entry);
        this.wal.append(new WalEntry(txn.txnId, 0, WalType.COMMIT));
        this.wal.flush();
        this.mvcc.commitTransaction(txn);
    }

    rollback(txn: Transaction): void {
        this.mvcc.rollbackTransaction(txn);
    }

    insert(txn: Transaction, _table: string, values: Value[]): void {
        const entry = new WalEntry(txn.txnId, 1, WalType.INSERT);
        txn.changes.push(entry);
        const tuple = new Tuple(Math.floor(Math.random() * 1000000), values, txn.txnId, 0);
        // In production: insert into table B-tree
    }

    addTable(name: string, tuples: Tuple[]): void {
        this.executor.addTable(name, tuples);
    }

    executeQuery(plan: PlanNode): TupleIterator {
        return this.executor.execute(plan);
    }

    checkpoint(): void { this.wal.checkpoint(); }

    recover(): void {
        this.wal.replay((_entry: WalEntry) => {
            // Apply redo for committed, undo for uncommitted
        });
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant DB as Database
    participant MVCC as MvccManager
    participant Txn as Transaction
    participant BTree as B+ Tree
    participant Buffer as BufferPool
    participant WAL as WalManager
    participant Exec as Executor

    Note over Client,Exec: --- ACID Insert with WAL ---
    Client->>DB: beginTransaction()
    DB->>MVCC: beginTransaction()
    MVCC-->>DB: Txn(id=42, snapshot=[...])
    DB-->>Client: Transaction(42)

    Client->>DB: INSERT INTO users VALUES("Alice")
    DB->>Txn: record change
    DB->>BTree: insert(key=42, rid=1001)
    BTree->>Buffer: getPage(btree_root)
    Buffer-->>BTree: Page(btree_root)
    BTree->>BTree: split leaf, propagate up
    BTree->>Buffer: mark page dirty
    DB->>WAL: append(INSERT, txn=42, page=5, old=..., new=...)
    WAL-->>DB: LSN=2048

    Client->>DB: commit()
    DB->>WAL: append(COMMIT, txn=42)
    DB->>WAL: flush() [fsync]
    DB->>MVCC: commitTransaction(txn=42)
    DB-->>Client: committed

    Note over Client,Exec: --- B-Tree Search ---
    Client->>DB: SELECT * FROM users WHERE id=42
    DB->>Exec: execute(plan)
    Exec->>BTree: search(42)
    BTree->>Buffer: getPage(root=3)
    Buffer-->>BTree: Page(3) [internal node]
    BTree->>BTree: follow child pointer to page 7
    BTree->>Buffer: getPage(7)
    Buffer-->>BTree: Page(7) [leaf node]
    BTree-->>Exec: RecordId=1001
    Exec-->>Client: Tuple(id=42, name="Alice")

    Note over Client,Exec: --- Nested Loop Join ---
    Client->>DB: SELECT * FROM orders o JOIN users u ON o.user_id = u.id
    DB->>Exec: execute(join plan)
    Exec->>Exec: scan(orders) → [o1, o2, o3]
    Exec->>Exec: scan(users) → [u1, u2]
    Exec->>Exec: for each o, scan all u
    Exec->>Exec: match o.user_id == u.id
    Exec-->>Client: [o1+u1, o3+u2]

    Note over Client,Exec: --- Crash Recovery (ARIES) ---
    DB->>WAL: recover()
    WAL->>WAL: scan from last checkpoint
    WAL->>WAL: redo all committed txns (LSN 2000-2100)
    WAL->>Buffer: apply page 5 (INSERT)
    WAL->>WAL: undo uncommitted txns (LSN 2101-2105)
    WAL->>Buffer: revert page 7 to old data
    WAL-->>DB: recovery complete
    DB-->>Client: ready
```

## Extensibility

1. **New storage engines** — Implement `StorageEngine` interface for `LSMStorage` (write-optimized, LevelDB/RocksDB-style) or `ColumnarStorage` (analytics-optimized, read-optimized with compression).

2. **Additional join algorithms** — Implement `JoinStrategy` for `IndexNestedLoopJoin` (uses existing index to probe), `SortMergeJoin` (sort both sides, then merge), `AdaptiveJoin` (choose algorithm based on cardinality estimates).

3. **Query optimizer rules** — Add `OptimizerRule` implementations: predicate pushdown, projection pushdown, join reordering, common subexpression elimination, materialized view rewrite.

4. **Concurrency control** — Support `PessimisticLocking` (2PL with deadlock detection) and `OptimisticConcurrencyControl` (validation at commit time) alongside MVCC.

5. **Replication** — Add `WalReplicator` that ships WAL entries to follower nodes; support synchronous (commit waits for ack), asynchronous, and semi-synchronous replication.

6. **Partitioning** — Add `PartitionStrategy` for range, hash, list, and composite partitioning; partition pruning in the query planner.

7. **Full-text search** — Add inverted index over text columns with tokenization, stemming, and ranking (TF-IDF, BM25).
