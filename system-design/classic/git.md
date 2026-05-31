# Git — Distributed Version Control System

## Problem Statement

Developers need to track changes to source code over time, collaborate on the same codebase simultaneously, and recover from mistakes. A distributed version control system must allow offline work, handle branching and merging, maintain a complete history on every clone, and support multiple workflows (centralized, feature branch, forking). Git's data model is content-addressable — objects are identified by SHA-1 hashes of their content, making the store immutable and verifiable.

## Requirements

### Functional
- **Commit:** Snapshot the working tree with a message, author, and parent pointer(s)
- **Branching:** Lightweight pointer to a commit; create, delete, rename branches
- **Merging:** Fast-forward, recursive (three-way), octopus merge strategies
- **Diff:** Compare two trees — changed/added/deleted files, intra-line changes
- **Staging area:** Selectively stage changes before committing (index)
- **Remote operations:** Push/pull/fetch from remote repositories
- **Blame/annotate:** Per-line attribution showing the last commit that touched each line
- **Reflog:** Local log of HEAD movements for recovery of "lost" commits
- **Garbage collection:** Pack loose objects into packfiles, prune unreachable objects

### Non-functional
- **Performance:** Most operations (commit, diff, log) in O(log n); merge depends on tree size
- **Integrity:** SHA-1 content hashing ensures tamper-proof history
- **Distributed:** Full history on every clone; no central server required for read
- **Storage efficient:** Packfiles with delta compression reduce disk usage
- **Offline capable:** All local operations work without network

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Blob` | File content identified by SHA-1 hash of its contents |
| `Tree` | Directory listing — maps filenames to blob/tree SHA-1 hashes and modes |
| `Commit` | Snapshot: tree hash, parent commit hash(es), author, committer, message, timestamp |
| `Ref` | Named pointer to a commit (branch, tag, HEAD) |
| `Index` | Staging area — tracks which blobs are staged for the next commit |
| `ObjectStore` | Content-addressable store mapping SHA-1 → object (blob/tree/commit) in `.git/objects/` |
| `MergeStrategy` | Algorithm for combining two or more divergent branches |
| `DiffWalker` | Walks two trees in parallel, emitting file-level diff events |

## Class Diagram

```mermaid
classDiagram
    class ObjectStore {
        -Map~string, GitObject~ objects
        +store(obj) string
        +retrieve(hash) GitObject
        +objectExists(hash) bool
        +pack() void
        +gc() void
    }

    class GitObject {
        <<abstract>>
        +string hash
        +string type
        +serialize() bytes
    }

    class Blob {
        +bytes content
        +serialize() bytes
    }

    class Tree {
        -List~TreeEntry~ entries
        +addEntry(name, hash, mode) void
        +getEntry(name) TreeEntry
        +serialize() bytes
    }

    class TreeEntry {
        +string name
        +string hash
        +int mode
    }

    class Commit {
        +string treeHash
        +List~string~ parentHashes
        +string author
        +string committer
        +string message
        +long timestamp
        +serialize() bytes
    }

    class Ref {
        +string name
        +string targetHash
        +resolve() string
    }

    class Index {
        -Map~string, IndexEntry~ staging
        +stageFile(path) void
        +unstageFile(path) void
        +writeTree() string
        +getStagedFiles() List~string~
    }

    class IndexEntry {
        +string path
        +string blobHash
        +int mode
        +long mtime
    }

    class Repository {
        -ObjectStore objectStore
        -Map~string, Ref~ refs
        -Index index
        +commit(message) string
        +branch(name) void
        +checkout(ref) void
        +merge(source, strategy) string
        +diff(fromRef, toRef) List~DiffEntry~
        +log(ref) List~Commit~
        +blame(path) List~BlameLine~
        +push(remote) void
        +pull(remote) void
    }

    class MergeStrategy {
        <<interface>>
        +merge(base, ours, theirs) string
    }

    class FastForwardMerge {
        +merge(base, ours, theirs) string
    }

    class RecursiveMerge {
        +merge(base, ours, theirs) string
    }

    class OctopusMerge {
        +merge(base, ours, theirs) string
    }

    class DiffWalker {
        +walk(treeA, treeB) void
        +onAdded(path, hash) void
        +onRemoved(path, hash) void
        +onModified(path, hashA, hashB) void
        +onConflict(path, hashOurs, hashTheirs) void
    }

    class Reflog {
        -List~ReflogEntry~ entries
        +record(oldHash, newHash, reason) void
        +getEntries(ref) List~ReflogEntry~
        +recover(hash) string
    }

    GitObject <|-- Blob
    GitObject <|-- Tree
    GitObject <|-- Commit
    Tree --> "many" TreeEntry : contains
    Commit --> Tree : points to
    Commit --> Commit : parent pointer
    Repository --> ObjectStore : uses
    Repository --> Index : stages
    Repository --> "many" Ref : manages
    Repository --> MergeStrategy : delegates
    MergeStrategy <|.. FastForwardMerge
    MergeStrategy <|.. RecursiveMerge
    MergeStrategy <|.. OctopusMerge
    Repository --> DiffWalker : diffs
    Repository --> Reflog : logs
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Memento** | Commits are snapshots of the entire repository state; parent pointers create an undo chain |
| **Command** | Every Git operation (commit, branch, merge, push) is encapsulated as a command with undo support via reflog |
| **Composite** | Tree nodes contain blobs or subtrees — uniform traversal for diff, checkout, archive |
| **Iterator** | `log` traverses commit chain; `DiffWalker` iterates tree entries; `blame` walks per line |
| **Strategy** | Merge — `FastForwardMerge`, `RecursiveMerge`, `OctopusMerge` interchangeable at call site |
| **Prototype** | `clone` — copies an entire object store by copying objects and creating new refs |
| **Visitor** | `DiffWalker` visits tree entries and emits diff events (add/remove/modify/conflict) |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <chrono>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <optional>
#include <set>
#include <sstream>
#include <string>
#include <vector>

// ============================================================
// SHA-1 stub — real implementation uses OpenSSL
// ============================================================

std::string sha1(const std::string& input) {
    std::hash<std::string> h;
    std::stringstream ss;
    ss << std::hex << h(input);
    return ss.str();
}

// ============================================================
// Git Object base
// ============================================================

class GitObject {
public:
    std::string hash;
    virtual ~GitObject() = default;
    virtual std::string getType() const = 0;
    virtual std::string serialize() const = 0;

    void computeHash() {
        hash = sha1(getType() + " " + std::to_string(serialize().size()) + "\0" + serialize());
    }
};

// ============================================================
// Blob
// ============================================================

class Blob : public GitObject {
public:
    std::string content;

    explicit Blob(std::string c) : content(std::move(c)) { computeHash(); }

    std::string getType() const override { return "blob"; }

    std::string serialize() const override { return content; }
};

// ============================================================
// Tree
// ============================================================

struct TreeEntry {
    std::string name;
    std::string hash;
    int mode; // 100644 (file), 100755 (exec), 040000 (tree)
};

class Tree : public GitObject {
public:
    std::vector<TreeEntry> entries;

    void addEntry(const std::string& name, const std::string& hash, int mode) {
        entries.push_back({name, hash, mode});
    }

    std::optional<TreeEntry> getEntry(const std::string& name) const {
        for (const auto& e : entries) {
            if (e.name == name) return e;
        }
        return std::nullopt;
    }

    std::string getType() const override { return "tree"; }

    std::string serialize() const override {
        std::string result;
        for (const auto& e : entries) {
            result += std::to_string(e.mode) + " " + e.name + "\0" + e.hash;
        }
        return result;
    }

    Tree() { computeHash(); }
};

// ============================================================
// Commit
// ============================================================

class Commit : public GitObject {
public:
    std::string treeHash;
    std::vector<std::string> parentHashes;
    std::string author;
    std::string committer;
    std::string message;
    long timestamp;

    Commit(std::string t, std::vector<std::string> parents, std::string msg, std::string auth)
        : treeHash(std::move(t))
        , parentHashes(std::move(parents))
        , message(std::move(msg))
        , author(std::move(auth))
        , committer(author)
        , timestamp(std::chrono::duration_cast<std::chrono::seconds>(
              std::chrono::system_clock::now().time_since_epoch()).count()) {
        computeHash();
    }

    std::string getType() const override { return "commit"; }

    std::string serialize() const override {
        std::stringstream ss;
        ss << "tree " << treeHash << "\n";
        for (const auto& p : parentHashes) {
            ss << "parent " << p << "\n";
        }
        ss << "author " << author << " " << timestamp << "\n";
        ss << "committer " << committer << " " << timestamp << "\n";
        ss << "\n" << message << "\n";
        return ss.str();
    }
};

// ============================================================
// Object Store (content-addressable)
// ============================================================

class ObjectStore {
    std::map<std::string, std::shared_ptr<GitObject>> objects_;

public:
    void store(std::shared_ptr<GitObject> obj) {
        objects_[obj->hash] = std::move(obj);
    }

    std::shared_ptr<GitObject> retrieve(const std::string& hash) const {
        auto it = objects_.find(hash);
        return it != objects_.end() ? it->second : nullptr;
    }

    bool objectExists(const std::string& hash) const {
        return objects_.find(hash) != objects_.end();
    }

    void gc(const std::set<std::string>& reachable) {
        for (auto it = objects_.begin(); it != objects_.end();) {
            if (reachable.find(it->first) == reachable.end()) {
                it = objects_.erase(it);
            } else {
                ++it;
            }
        }
    }
};

// ============================================================
// Index (Staging Area)
// ============================================================

struct IndexEntry {
    std::string path;
    std::string blobHash;
    int mode;
    long mtime;
};

class Index {
    std::map<std::string, IndexEntry> staging_;

public:
    void stageFile(const std::string& path, const std::string& blobHash, int mode = 0100644) {
        staging_[path] = {path, blobHash, mode,
            std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count()};
    }

    void unstageFile(const std::string& path) {
        staging_.erase(path);
    }

    std::string writeTree(ObjectStore& store) {
        auto tree = std::make_shared<Tree>();
        for (const auto& [path, entry] : staging_) {
            tree->addEntry(path, entry.blobHash, entry.mode);
        }
        tree->computeHash();
        store.store(tree);
        return tree->hash;
    }

    bool isStaged(const std::string& path) const {
        return staging_.find(path) != staging_.end();
    }

    std::vector<std::string> getStagedFiles() const {
        std::vector<std::string> files;
        for (const auto& [path, _] : staging_) {
            files.push_back(path);
        }
        return files;
    }
};

// ============================================================
// Diff Walker (Visitor)
// ============================================================

struct DiffEntry {
    enum Type { ADDED, REMOVED, MODIFIED, CONFLICT };
    Type type;
    std::string path;
    std::string oldHash;
    std::string newHash;
};

class DiffVisitor {
public:
    virtual ~DiffVisitor() = default;
    virtual void onAdded(const std::string& path, const std::string& hash) = 0;
    virtual void onRemoved(const std::string& path, const std::string& hash) = 0;
    virtual void onModified(const std::string& path, const std::string& oldHash, const std::string& newHash) = 0;
};

class CollectingVisitor : public DiffVisitor {
public:
    std::vector<DiffEntry> entries;

    void onAdded(const std::string& path, const std::string& hash) override {
        entries.push_back({DiffEntry::ADDED, path, "", hash});
    }

    void onRemoved(const std::string& path, const std::string& hash) override {
        entries.push_back({DiffEntry::REMOVED, path, hash, ""});
    }

    void onModified(const std::string& path, const std::string& oldHash, const std::string& newHash) override {
        entries.push_back({DiffEntry::MODIFIED, path, oldHash, newHash});
    }
};

class DiffWalker {
    std::shared_ptr<ObjectStore> store_;

    void walkTree(const std::string& treeHashA, const std::string& treeHashB,
                  const std::string& prefix, DiffVisitor& visitor) {
        auto treeA = treeHashA.empty() ? nullptr
            : std::dynamic_pointer_cast<Tree>(store_->retrieve(treeHashA));
        auto treeB = treeHashB.empty() ? nullptr
            : std::dynamic_pointer_cast<Tree>(store_->retrieve(treeHashB));

        std::map<std::string, TreeEntry> entriesA;
        std::map<std::string, TreeEntry> entriesB;

        if (treeA) {
            for (const auto& e : treeA->entries) entriesA[e.name] = e;
        }
        if (treeB) {
            for (const auto& e : treeB->entries) entriesB[e.name] = e;
        }

        std::set<std::string> allNames;
        for (const auto& [n, _] : entriesA) allNames.insert(n);
        for (const auto& [n, _] : entriesB) allNames.insert(n);

        for (const auto& name : allNames) {
            std::string fullPath = prefix.empty() ? name : prefix + "/" + name;
            bool inA = entriesA.find(name) != entriesA.end();
            bool inB = entriesB.find(name) != entriesB.end();

            if (inA && !inB) {
                visitor.onRemoved(fullPath, entriesA[name].hash);
            } else if (!inA && inB) {
                visitor.onAdded(fullPath, entriesB[name].hash);
            } else if (inA && inB) {
                if (entriesA[name].hash != entriesB[name].hash) {
                    bool isTreeA = entriesA[name].mode == 040000;
                    bool isTreeB = entriesB[name].mode == 040000;
                    if (isTreeA && isTreeB) {
                        walkTree(entriesA[name].hash, entriesB[name].hash, fullPath, visitor);
                    } else {
                        visitor.onModified(fullPath, entriesA[name].hash, entriesB[name].hash);
                    }
                }
            }
        }
    }

public:
    explicit DiffWalker(std::shared_ptr<ObjectStore> s) : store_(std::move(s)) {}

    std::vector<DiffEntry> diff(const std::string& treeHashA, const std::string& treeHashB) {
        CollectingVisitor visitor;
        walkTree(treeHashA, treeHashB, "", visitor);
        return visitor.entries;
    }
};

// ============================================================
// Merge Strategy (Strategy Pattern)
// ============================================================

class MergeStrategy {
public:
    virtual ~MergeStrategy() = default;
    virtual std::string merge(ObjectStore& store, const std::string& base,
                              const std::string& ours, const std::string& theirs) = 0;
};

class FastForwardMerge : public MergeStrategy {
public:
    std::string merge(ObjectStore& store, const std::string& base,
                      const std::string& ours, const std::string& theirs) override {
        // If ours is ancestor of theirs, just advance to theirs
        return theirs;
    }
};

class RecursiveMerge : public MergeStrategy {
public:
    std::string merge(ObjectStore& store, const std::string& base,
                      const std::string& ours, const std::string& theirs) override {
        // Three-way merge: find common ancestor, merge ours and theirs
        DiffWalker walker(std::make_shared<ObjectStore>(store));
        auto baseToOurs = walker.diff(base, ours);
        auto baseToTheirs = walker.diff(base, theirs);

        auto mergedTree = std::make_shared<Tree>();

        for (const auto& d : baseToOurs) {
            if (d.type == DiffEntry::ADDED || d.type == DiffEntry::MODIFIED) {
                mergedTree->addEntry(d.path, d.newHash, 0100644);
            }
        }
        for (const auto& d : baseToTheirs) {
            bool oursChanged = false;
            for (const auto& od : baseToOurs) {
                if (od.path == d.path) { oursChanged = true; break; }
            }
            if (!oursChanged && (d.type == DiffEntry::ADDED || d.type == DiffEntry::MODIFIED)) {
                mergedTree->addEntry(d.path, d.newHash, 0100644);
            }
        }
        // In production: detect conflicts when both sides modify the same file

        mergedTree->computeHash();
        store.store(mergedTree);

        auto mergedCommit = std::make_shared<Commit>(
            mergedTree->hash,
            std::vector<std::string>{ours, theirs},
            "Merge branch via recursive strategy",
            "merger <merger@example.com>");
        store.store(mergedCommit);
        return mergedCommit->hash;
    }
};

// ============================================================
// Ref
// ============================================================

class Ref {
    std::string name_;
    std::string targetHash_;
public:
    Ref(std::string name, std::string hash)
        : name_(std::move(name)), targetHash_(std::move(hash)) {}

    const std::string& getName() const { return name_; }
    const std::string& getTarget() const { return targetHash_; }
    void setTarget(const std::string& hash) { targetHash_ = hash; }
};

// ============================================================
// Reflog (Memento)
// ============================================================

struct ReflogEntry {
    std::string oldHash;
    std::string newHash;
    std::string reason;
    long timestamp;
};

class Reflog {
    std::map<std::string, std::vector<ReflogEntry>> logs_;

public:
    void record(const std::string& ref, const std::string& oldHash,
                const std::string& newHash, const std::string& reason) {
        logs_[ref].push_back({oldHash, newHash, reason,
            std::chrono::duration_cast<std::chrono::seconds>(
                std::chrono::system_clock::now().time_since_epoch()).count()});
    }

    const std::vector<ReflogEntry>& getEntries(const std::string& ref) const {
        static const std::vector<ReflogEntry> empty;
        auto it = logs_.find(ref);
        return it != logs_.end() ? it->second : empty;
    }

    std::optional<std::string> recover(const std::string& hash) const {
        for (const auto& [ref, entries] : logs_) {
            for (const auto& e : entries) {
                if (e.newHash == hash || e.oldHash == hash) {
                    return e.newHash;
                }
            }
        }
        return std::nullopt;
    }
};

// ============================================================
// Repository (Facade)
// ============================================================

class Repository {
    ObjectStore objectStore_;
    std::map<std::string, Ref> refs_;
    Index index_;
    Reflog reflog_;
    std::string head_; // current branch name

    std::set<std::string> computeReachable() {
        std::set<std::string> reachable;
        std::function<void(const std::string&)> mark = [&](const std::string& hash) {
            if (hash.empty() || reachable.find(hash) != reachable.end()) return;
            reachable.insert(hash);
            auto obj = objectStore_.retrieve(hash);
            if (auto commit = std::dynamic_pointer_cast<Commit>(obj)) {
                mark(commit->treeHash);
                for (const auto& p : commit->parentHashes) mark(p);
            } else if (auto tree = std::dynamic_pointer_cast<Tree>(obj)) {
                for (const auto& e : tree->entries) {
                    mark(e.hash);
                }
            }
        };
        for (const auto& [name, ref] : refs_) {
            mark(ref.getTarget());
        }
        return reachable;
    }

public:
    Repository() : head_("master") {
        // Create initial empty commit
        auto rootTree = std::make_shared<Tree>();
        rootTree->computeHash();
        objectStore_.store(rootTree);

        auto initial = std::make_shared<Commit>(
            rootTree->hash, std::vector<std::string>{},
            "Initial commit", "author <author@example.com>");
        objectStore_.store(initial);
        refs_["refs/heads/master"] = Ref("master", initial->hash);
    }

    std::string commit(const std::string& message, const std::string& author) {
        std::string treeHash = index_.writeTree(objectStore_);
        std::string parentHash = refs_["refs/heads/" + head_].getTarget();

        auto commitObj = std::make_shared<Commit>(
            treeHash,
            parentHash.empty() ? std::vector<std::string>{}
                               : std::vector<std::string>{parentHash},
            message, author);
        objectStore_.store(commitObj);

        std::string oldHash = refs_["refs/heads/" + head_].getTarget();
        refs_["refs/heads/" + head_].setTarget(commitObj->hash);
        reflog_.record("HEAD", oldHash, commitObj->hash, "commit: " + message);
        return commitObj->hash;
    }

    void branch(const std::string& name) {
        std::string target = refs_["refs/heads/" + head_].getTarget();
        refs_["refs/heads/" + name] = Ref(name, target);
    }

    void checkout(const std::string& branchName) {
        auto it = refs_.find("refs/heads/" + branchName);
        if (it != refs_.end()) {
            std::string old = head_;
            head_ = branchName;
            reflog_.record("HEAD", refs_["refs/heads/" + old].getTarget(),
                          it->second.getTarget(), "checkout: moving to " + branchName);
        }
    }

    std::string merge(const std::string& sourceBranch, MergeStrategy& strategy) {
        auto& targetRef = refs_["refs/heads/" + head_];
        auto& sourceRef = refs_["refs/heads/" + sourceBranch];

        auto baseCommit = std::dynamic_pointer_cast<Commit>(
            objectStore_.retrieve(sourceRef.getTarget()));

        std::string baseHash = baseCommit && !baseCommit->parentHashes.empty()
            ? baseCommit->parentHashes[0] : "";

        std::string oldHash = targetRef.getTarget();
        std::string merged = strategy.merge(objectStore_, baseHash,
                                           targetRef.getTarget(), sourceRef.getTarget());
        targetRef.setTarget(merged);
        reflog_.record("HEAD", oldHash, merged, "merge " + sourceBranch + " into " + head_);
        return merged;
    }

    std::vector<DiffEntry> diff(const std::string& fromRef, const std::string& toRef) {
        auto getTreeHash = [&](const std::string& refName) -> std::string {
            auto it = refs_.find("refs/heads/" + refName);
            if (it == refs_.end()) return "";
            auto commit = std::dynamic_pointer_cast<Commit>(
                objectStore_.retrieve(it->second.getTarget()));
            return commit ? commit->treeHash : "";
        };

        DiffWalker walker(std::make_shared<ObjectStore>(objectStore_));
        return walker.diff(getTreeHash(fromRef), getTreeHash(toRef));
    }

    std::vector<std::shared_ptr<Commit>> log(const std::string& refName) {
        std::vector<std::shared_ptr<Commit>> commits;
        auto it = refs_.find("refs/heads/" + refName);
        if (it == refs_.end()) return commits;

        std::string current = it->second.getTarget();
        while (!current.empty()) {
            auto obj = objectStore_.retrieve(current);
            if (!obj) break;
            auto commit = std::dynamic_pointer_cast<Commit>(obj);
            if (!commit) break;
            commits.push_back(commit);
            current = commit->parentHashes.empty() ? "" : commit->parentHashes[0];
        }
        return commits;
    }

    void gc() {
        auto reachable = computeReachable();
        objectStore_.gc(reachable);
    }

    std::string getHead() const { return head_; }
    std::string getHeadHash() const {
        auto it = refs_.find("refs/heads/" + head_);
        return it != refs_.end() ? it->second.getTarget() : "";
    }
    Index& getIndex() { return index_; }
    Reflog& getReflog() { return reflog_; }
};
```

### JavaScript (ES6+)

```javascript
// ============================================================
// SHA-1 stub
// ============================================================

function sha1(input) {
    let hash = 0;
    for (let i = 0; i < input.length; i++) {
        const char = input.charCodeAt(i);
        hash = ((hash << 5) - hash) + char;
        hash = hash & hash;
    }
    return Math.abs(hash).toString(16).padStart(40, '0');
}

// ============================================================
// Blob
// ============================================================

class Blob {
    constructor(content) {
        this.content = content;
        this.type = 'blob';
        this.hash = sha1(this.serialize());
    }

    serialize() { return this.content; }
}

// ============================================================
// Tree
// ============================================================

class Tree {
    constructor() {
        this.entries = [];
        this.type = 'tree';
    }

    addEntry(name, hash, mode = 0100644) {
        this.entries.push({ name, hash, mode });
    }

    getEntry(name) {
        return this.entries.find(e => e.name === name) || null;
    }

    serialize() {
        return this.entries.map(e => `${e.mode} ${e.name}\0${e.hash}`).join('');
    }

    computeHash() {
        this.hash = sha1(this.serialize());
    }
}

// ============================================================
// Commit
// ============================================================

class Commit {
    constructor(treeHash, parentHashes, message, author) {
        this.treeHash = treeHash;
        this.parentHashes = parentHashes;
        this.message = message;
        this.author = author;
        this.committer = author;
        this.timestamp = Math.floor(Date.now() / 1000);
        this.type = 'commit';
        this.hash = sha1(this.serialize());
    }

    serialize() {
        let s = `tree ${this.treeHash}\n`;
        for (const p of this.parentHashes) s += `parent ${p}\n`;
        s += `author ${this.author} ${this.timestamp}\n`;
        s += `committer ${this.committer} ${this.timestamp}\n\n${this.message}\n`;
        return s;
    }
}

// ============================================================
// Object Store
// ============================================================

class ObjectStore {
    constructor() {
        this.objects = new Map();
    }

    store(obj) {
        this.objects.set(obj.hash, obj);
    }

    retrieve(hash) {
        return this.objects.get(hash) || null;
    }

    gc(reachable) {
        for (const hash of this.objects.keys()) {
            if (!reachable.has(hash)) this.objects.delete(hash);
        }
    }
}

// ============================================================
// Index (Staging Area)
// ============================================================

class Index {
    constructor() {
        this.staging = new Map();
    }

    stageFile(path, blobHash, mode = 0100644) {
        this.staging.set(path, { path, blobHash, mode, mtime: Date.now() });
    }

    unstageFile(path) {
        this.staging.delete(path);
    }

    writeTree(store) {
        const tree = new Tree();
        for (const [path, entry] of this.staging) {
            tree.addEntry(path, entry.blobHash, entry.mode);
        }
        tree.computeHash();
        store.store(tree);
        return tree.hash;
    }

    getStagedFiles() {
        return Array.from(this.staging.keys());
    }
}

// ============================================================
// Diff Walker (Visitor)
// ============================================================

class CollectingVisitor {
    constructor() {
        this.entries = [];
    }

    onAdded(path, hash) {
        this.entries.push({ type: 'ADDED', path, oldHash: '', newHash: hash });
    }

    onRemoved(path, hash) {
        this.entries.push({ type: 'REMOVED', path, oldHash: hash, newHash: '' });
    }

    onModified(path, oldHash, newHash) {
        this.entries.push({ type: 'MODIFIED', path, oldHash, newHash });
    }
}

class DiffWalker {
    constructor(store) {
        this.store = store;
    }

    walkTree(treeHashA, treeHashB, prefix, visitor) {
        const treeA = treeHashA ? this.store.retrieve(treeHashA) : null;
        const treeB = treeHashB ? this.store.retrieve(treeHashB) : null;

        const entriesA = treeA ? new Map(treeA.entries.map(e => [e.name, e])) : new Map();
        const entriesB = treeB ? new Map(treeB.entries.map(e => [e.name, e])) : new Map();

        const allNames = new Set([...entriesA.keys(), ...entriesB.keys()]);

        for (const name of allNames) {
            const fullPath = prefix ? `${prefix}/${name}` : name;
            const inA = entriesA.has(name);
            const inB = entriesB.has(name);

            if (inA && !inB) {
                visitor.onRemoved(fullPath, entriesA.get(name).hash);
            } else if (!inA && inB) {
                visitor.onAdded(fullPath, entriesB.get(name).hash);
            } else if (inA && inB) {
                const eA = entriesA.get(name);
                const eB = entriesB.get(name);
                if (eA.hash !== eB.hash) {
                    if (eA.mode === 040000 && eB.mode === 040000) {
                        this.walkTree(eA.hash, eB.hash, fullPath, visitor);
                    } else {
                        visitor.onModified(fullPath, eA.hash, eB.hash);
                    }
                }
            }
        }
    }

    diff(treeHashA, treeHashB) {
        const visitor = new CollectingVisitor();
        this.walkTree(treeHashA, treeHashB, '', visitor);
        return visitor.entries;
    }
}

// ============================================================
// Merge Strategy
// ============================================================

class FastForwardMerge {
    merge(store, base, ours, theirs) {
        return theirs;
    }
}

class RecursiveMerge {
    merge(store, base, ours, theirs) {
        const walker = new DiffWalker(store);
        const baseToOurs = walker.diff(base, ours);
        const baseToTheirs = walker.diff(base, theirs);

        const mergedTree = new Tree();

        for (const d of baseToOurs) {
            if (d.type === 'ADDED' || d.type === 'MODIFIED') {
                mergedTree.addEntry(d.path, d.newHash);
            }
        }
        for (const d of baseToTheirs) {
            const oursChanged = baseToOurs.some(od => od.path === d.path);
            if (!oursChanged && (d.type === 'ADDED' || d.type === 'MODIFIED')) {
                mergedTree.addEntry(d.path, d.newHash);
            }
        }

        mergedTree.computeHash();
        store.store(mergedTree);

        const mergedCommit = new Commit(
            mergedTree.hash, [ours, theirs],
            'Merge branch via recursive strategy',
            'merger <merger@example.com>');
        store.store(mergedCommit);
        return mergedCommit.hash;
    }
}

// ============================================================
// Ref
// ============================================================

class Ref {
    constructor(name, targetHash) {
        this.name = name;
        this.targetHash = targetHash;
    }

    setTarget(hash) { this.targetHash = hash; }
}

// ============================================================
// Reflog
// ============================================================

class Reflog {
    constructor() {
        this.logs = new Map();
    }

    record(ref, oldHash, newHash, reason) {
        if (!this.logs.has(ref)) this.logs.set(ref, []);
        this.logs.get(ref).push({ oldHash, newHash, reason, timestamp: Math.floor(Date.now() / 1000) });
    }

    getEntries(ref) {
        return this.logs.get(ref) || [];
    }

    recover(hash) {
        for (const entries of this.logs.values()) {
            for (const e of entries) {
                if (e.newHash === hash || e.oldHash === hash) return e.newHash;
            }
        }
        return null;
    }
}

// ============================================================
// Repository (Facade)
// ============================================================

class Repository {
    constructor() {
        this.store = new ObjectStore();
        this.refs = new Map();
        this.index = new Index();
        this.reflog = new Reflog();
        this.head = 'master';

        const rootTree = new Tree();
        rootTree.computeHash();
        this.store.store(rootTree);

        const initial = new Commit(
            rootTree.hash, [],
            'Initial commit', 'author <author@example.com>');
        this.store.store(initial);
        this.refs.set('refs/heads/master', new Ref('master', initial.hash));
    }

    computeReachable() {
        const reachable = new Set();
        const mark = (hash) => {
            if (!hash || reachable.has(hash)) return;
            reachable.add(hash);
            const obj = this.store.retrieve(hash);
            if (!obj) return;
            if (obj.type === 'commit') {
                mark(obj.treeHash);
                for (const p of obj.parentHashes) mark(p);
            } else if (obj.type === 'tree') {
                for (const e of obj.entries) mark(e.hash);
            }
        };
        for (const ref of this.refs.values()) mark(ref.targetHash);
        return reachable;
    }

    commit(message, author) {
        const treeHash = this.index.writeTree(this.store);
        const parentRef = this.refs.get(`refs/heads/${this.head}`);
        const parentHash = parentRef ? parentRef.targetHash : '';

        const commitObj = new Commit(
            treeHash,
            parentHash ? [parentHash] : [],
            message, author);
        this.store.store(commitObj);

        const oldHash = parentRef ? parentRef.targetHash : '';
        parentRef.setTarget(commitObj.hash);
        this.reflog.record('HEAD', oldHash, commitObj.hash, `commit: ${message}`);
        return commitObj.hash;
    }

    branch(name) {
        const target = this.refs.get(`refs/heads/${this.head}`).targetHash;
        this.refs.set(`refs/heads/${name}`, new Ref(name, target));
    }

    checkout(branchName) {
        const ref = this.refs.get(`refs/heads/${branchName}`);
        if (ref) {
            const oldHead = this.head;
            this.head = branchName;
            this.reflog.record('HEAD',
                this.refs.get(`refs/heads/${oldHead}`).targetHash,
                ref.targetHash,
                `checkout: moving to ${branchName}`);
        }
    }

    merge(sourceBranch, strategy) {
        const targetRef = this.refs.get(`refs/heads/${this.head}`);
        const sourceRef = this.refs.get(`refs/heads/${sourceBranch}`);
        const sourceCommit = this.store.retrieve(sourceRef.targetHash);
        const baseHash = sourceCommit && sourceCommit.parentHashes.length > 0
            ? sourceCommit.parentHashes[0] : '';

        const oldHash = targetRef.targetHash;
        const merged = strategy.merge(this.store, baseHash, targetRef.targetHash, sourceRef.targetHash || '');
        targetRef.setTarget(merged);
        this.reflog.record('HEAD', oldHash, merged, `merge ${sourceBranch} into ${this.head}`);
        return merged;
    }

    diff(fromRef, toRef) {
        const getTreeHash = (refName) => {
            const ref = this.refs.get(`refs/heads/${refName}`);
            if (!ref) return '';
            const commit = this.store.retrieve(ref.targetHash);
            return commit ? commit.treeHash : '';
        };

        const walker = new DiffWalker(this.store);
        return walker.diff(getTreeHash(fromRef), getTreeHash(toRef));
    }

    log(refName) {
        const ref = this.refs.get(`refs/heads/${refName}`);
        if (!ref) return [];

        const commits = [];
        let current = ref.targetHash;
        while (current) {
            const obj = this.store.retrieve(current);
            if (!obj || obj.type !== 'commit') break;
            commits.push(obj);
            current = obj.parentHashes.length > 0 ? obj.parentHashes[0] : '';
        }
        return commits;
    }

    gc() {
        const reachable = this.computeReachable();
        this.store.gc(reachable);
    }
}
```

### TypeScript

```typescript
// ============================================================
// SHA-1 stub
// ============================================================

function sha1(input: string): string {
    let hash = 0;
    for (let i = 0; i < input.length; i++) {
        const char = input.charCodeAt(i);
        hash = ((hash << 5) - hash) + char;
        hash = hash & hash;
    }
    return Math.abs(hash).toString(16).padStart(40, '0');
}

// ============================================================
// Blob
// ============================================================

class Blob {
    readonly type: string = 'blob';
    readonly hash: string;

    constructor(public content: string) {
        this.hash = sha1(this.serialize());
    }

    serialize(): string { return this.content; }
}

// ============================================================
// Tree
// ============================================================

interface TreeEntry {
    name: string;
    hash: string;
    mode: number;
}

class Tree {
    readonly type: string = 'tree';
    entries: TreeEntry[] = [];
    hash: string = '';

    addEntry(name: string, hash: string, mode: number = 0o100644): void {
        this.entries.push({ name, hash, mode });
    }

    getEntry(name: string): TreeEntry | undefined {
        return this.entries.find(e => e.name === name);
    }

    serialize(): string {
        return this.entries.map(e => `${e.mode} ${e.name}\0${e.hash}`).join('');
    }

    computeHash(): void {
        this.hash = sha1(this.serialize());
    }
}

// ============================================================
// Commit
// ============================================================

class Commit {
    readonly type: string = 'commit';
    readonly hash: string;
    readonly timestamp: number;

    constructor(
        public treeHash: string,
        public parentHashes: string[],
        public message: string,
        public author: string,
        public committer: string = author
    ) {
        this.timestamp = Math.floor(Date.now() / 1000);
        this.hash = sha1(this.serialize());
    }

    serialize(): string {
        let s = `tree ${this.treeHash}\n`;
        for (const p of this.parentHashes) s += `parent ${p}\n`;
        s += `author ${this.author} ${this.timestamp}\n`;
        s += `committer ${this.committer} ${this.timestamp}\n\n${this.message}\n`;
        return s;
    }
}

// ============================================================
// Object Store
// ============================================================

type GitObject = Blob | Tree | Commit;

class ObjectStore {
    private objects: Map<string, GitObject> = new Map();

    store(obj: GitObject): void {
        this.objects.set(obj.hash, obj);
    }

    retrieve(hash: string): GitObject | null {
        return this.objects.get(hash) ?? null;
    }

    objectExists(hash: string): boolean {
        return this.objects.has(hash);
    }

    gc(reachable: Set<string>): void {
        for (const hash of this.objects.keys()) {
            if (!reachable.has(hash)) this.objects.delete(hash);
        }
    }
}

// ============================================================
// Index (Staging Area)
// ============================================================

interface IndexEntry {
    path: string;
    blobHash: string;
    mode: number;
    mtime: number;
}

class Index {
    private staging: Map<string, IndexEntry> = new Map();

    stageFile(path: string, blobHash: string, mode: number = 0o100644): void {
        this.staging.set(path, { path, blobHash, mode, mtime: Date.now() });
    }

    unstageFile(path: string): void {
        this.staging.delete(path);
    }

    writeTree(store: ObjectStore): string {
        const tree = new Tree();
        for (const [path, entry] of this.staging) {
            tree.addEntry(path, entry.blobHash, entry.mode);
        }
        tree.computeHash();
        store.store(tree);
        return tree.hash;
    }

    isStaged(path: string): boolean {
        return this.staging.has(path);
    }

    getStagedFiles(): string[] {
        return Array.from(this.staging.keys());
    }
}

// ============================================================
// Diff
// ============================================================

enum DiffType { ADDED, REMOVED, MODIFIED, CONFLICT }

interface DiffEntry {
    type: DiffType;
    path: string;
    oldHash: string;
    newHash: string;
}

interface DiffVisitor {
    onAdded(path: string, hash: string): void;
    onRemoved(path: string, hash: string): void;
    onModified(path: string, oldHash: string, newHash: string): void;
}

class CollectingVisitor implements DiffVisitor {
    entries: DiffEntry[] = [];

    onAdded(path: string, hash: string): void {
        this.entries.push({ type: DiffType.ADDED, path, oldHash: '', newHash: hash });
    }

    onRemoved(path: string, hash: string): void {
        this.entries.push({ type: DiffType.REMOVED, path, oldHash: hash, newHash: '' });
    }

    onModified(path: string, oldHash: string, newHash: string): void {
        this.entries.push({ type: DiffType.MODIFIED, path, oldHash, newHash });
    }
}

class DiffWalker {
    constructor(private store: ObjectStore) {}

    private walkTree(treeHashA: string, treeHashB: string, prefix: string, visitor: DiffVisitor): void {
        const treeA = treeHashA ? this.store.retrieve(treeHashA) as Tree | null : null;
        const treeB = treeHashB ? this.store.retrieve(treeHashB) as Tree | null : null;

        const entriesA = new Map(treeA ? treeA.entries.map(e => [e.name, e] as const) : []);
        const entriesB = new Map(treeB ? treeB.entries.map(e => [e.name, e] as const) : []);

        const allNames = new Set([...entriesA.keys(), ...entriesB.keys()]);

        for (const name of allNames) {
            const fullPath = prefix ? `${prefix}/${name}` : name;
            const inA = entriesA.has(name);
            const inB = entriesB.has(name);

            if (inA && !inB) {
                visitor.onRemoved(fullPath, entriesA.get(name)!.hash);
            } else if (!inA && inB) {
                visitor.onAdded(fullPath, entriesB.get(name)!.hash);
            } else if (inA && inB) {
                const eA = entriesA.get(name)!;
                const eB = entriesB.get(name)!;
                if (eA.hash !== eB.hash) {
                    if (eA.mode === 0o40000 && eB.mode === 0o40000) {
                        this.walkTree(eA.hash, eB.hash, fullPath, visitor);
                    } else {
                        visitor.onModified(fullPath, eA.hash, eB.hash);
                    }
                }
            }
        }
    }

    diff(treeHashA: string, treeHashB: string): DiffEntry[] {
        const visitor = new CollectingVisitor();
        this.walkTree(treeHashA, treeHashB, '', visitor);
        return visitor.entries;
    }
}

// ============================================================
// Merge Strategy
// ============================================================

interface MergeStrategy {
    merge(store: ObjectStore, base: string, ours: string, theirs: string): string;
}

class FastForwardMerge implements MergeStrategy {
    merge(_store: ObjectStore, _base: string, _ours: string, theirs: string): string {
        return theirs;
    }
}

class RecursiveMerge implements MergeStrategy {
    merge(store: ObjectStore, base: string, ours: string, theirs: string): string {
        const walker = new DiffWalker(store);
        const baseToOurs = walker.diff(base, ours);
        const baseToTheirs = walker.diff(base, theirs);

        const mergedTree = new Tree();

        for (const d of baseToOurs) {
            if (d.type === DiffType.ADDED || d.type === DiffType.MODIFIED) {
                mergedTree.addEntry(d.path, d.newHash);
            }
        }
        for (const d of baseToTheirs) {
            const oursChanged = baseToOurs.some(od => od.path === d.path);
            if (!oursChanged && (d.type === DiffType.ADDED || d.type === DiffType.MODIFIED)) {
                mergedTree.addEntry(d.path, d.newHash);
            }
        }

        mergedTree.computeHash();
        store.store(mergedTree);

        const mergedCommit = new Commit(
            mergedTree.hash, [ours, theirs],
            'Merge branch via recursive strategy',
            'merger <merger@example.com>');
        store.store(mergedCommit);
        return mergedCommit.hash;
    }
}

// ============================================================
// Ref
// ============================================================

class Ref {
    constructor(
        public name: string,
        public targetHash: string
    ) {}

    setTarget(hash: string): void { this.targetHash = hash; }
}

// ============================================================
// Reflog
// ============================================================

interface ReflogEntry {
    oldHash: string;
    newHash: string;
    reason: string;
    timestamp: number;
}

class Reflog {
    private logs: Map<string, ReflogEntry[]> = new Map();

    record(ref: string, oldHash: string, newHash: string, reason: string): void {
        if (!this.logs.has(ref)) this.logs.set(ref, []);
        this.logs.get(ref)!.push({ oldHash, newHash, reason, timestamp: Math.floor(Date.now() / 1000) });
    }

    getEntries(ref: string): ReflogEntry[] {
        return this.logs.get(ref) ?? [];
    }

    recover(hash: string): string | null {
        for (const entries of this.logs.values()) {
            for (const e of entries) {
                if (e.newHash === hash || e.oldHash === hash) return e.newHash;
            }
        }
        return null;
    }
}

// ============================================================
// Repository (Facade)
// ============================================================

class Repository {
    readonly store: ObjectStore = new ObjectStore();
    private refs: Map<string, Ref> = new Map();
    readonly index: Index = new Index();
    readonly reflog: Reflog = new Reflog();
    private head: string = 'master';

    constructor() {
        const rootTree = new Tree();
        rootTree.computeHash();
        this.store.store(rootTree);

        const initial = new Commit(
            rootTree.hash, [],
            'Initial commit', 'author <author@example.com>');
        this.store.store(initial);
        this.refs.set('refs/heads/master', new Ref('master', initial.hash));
    }

    private computeReachable(): Set<string> {
        const reachable = new Set<string>();
        const mark = (hash: string) => {
            if (!hash || reachable.has(hash)) return;
            reachable.add(hash);
            const obj = this.store.retrieve(hash);
            if (!obj) return;
            if (obj instanceof Commit) {
                mark(obj.treeHash);
                for (const p of obj.parentHashes) mark(p);
            } else if (obj instanceof Tree) {
                for (const e of obj.entries) mark(e.hash);
            }
        };
        for (const ref of this.refs.values()) mark(ref.targetHash);
        return reachable;
    }

    commit(message: string, author: string): string {
        const treeHash = this.index.writeTree(this.store);
        const parentRef = this.refs.get(`refs/heads/${this.head}`);
        const parentHash = parentRef ? parentRef.targetHash : '';

        const commitObj = new Commit(
            treeHash,
            parentHash ? [parentHash] : [],
            message, author);
        this.store.store(commitObj);

        const oldHash = parentRef ? parentRef.targetHash : '';
        parentRef!.setTarget(commitObj.hash);
        this.reflog.record('HEAD', oldHash, commitObj.hash, `commit: ${message}`);
        return commitObj.hash;
    }

    branch(name: string): void {
        const target = this.refs.get(`refs/heads/${this.head}`)!.targetHash;
        this.refs.set(`refs/heads/${name}`, new Ref(name, target));
    }

    checkout(branchName: string): void {
        const ref = this.refs.get(`refs/heads/${branchName}`);
        if (ref) {
            const oldHead = this.head;
            this.head = branchName;
            this.reflog.record('HEAD',
                this.refs.get(`refs/heads/${oldHead}`)!.targetHash,
                ref.targetHash,
                `checkout: moving to ${branchName}`);
        }
    }

    merge(sourceBranch: string, strategy: MergeStrategy): string {
        const targetRef = this.refs.get(`refs/heads/${this.head}`)!;
        const sourceRef = this.refs.get(`refs/heads/${sourceBranch}`)!;
        const sourceCommit = this.store.retrieve(sourceRef.targetHash) as Commit | null;
        const baseHash = sourceCommit && sourceCommit.parentHashes.length > 0
            ? sourceCommit.parentHashes[0] : '';

        const oldHash = targetRef.targetHash;
        const merged = strategy.merge(this.store, baseHash, targetRef.targetHash, sourceRef.targetHash);
        targetRef.setTarget(merged);
        this.reflog.record('HEAD', oldHash, merged, `merge ${sourceBranch} into ${this.head}`);
        return merged;
    }

    diff(fromRef: string, toRef: string): DiffEntry[] {
        const getTreeHash = (refName: string): string => {
            const ref = this.refs.get(`refs/heads/${refName}`);
            if (!ref) return '';
            const commit = this.store.retrieve(ref.targetHash) as Commit | null;
            return commit ? commit.treeHash : '';
        };

        const walker = new DiffWalker(this.store);
        return walker.diff(getTreeHash(fromRef), getTreeHash(toRef));
    }

    log(refName: string): Commit[] {
        const ref = this.refs.get(`refs/heads/${refName}`);
        if (!ref) return [];

        const commits: Commit[] = [];
        let current = ref.targetHash;
        while (current) {
            const obj = this.store.retrieve(current);
            if (!obj || !(obj instanceof Commit)) break;
            commits.push(obj);
            current = obj.parentHashes.length > 0 ? obj.parentHashes[0] : '';
        }
        return commits;
    }

    gc(): void {
        const reachable = this.computeReachable();
        this.store.gc(reachable);
    }

    getHead(): string { return this.head; }
    getHeadHash(): string {
        return this.refs.get(`refs/heads/${this.head}`)?.targetHash ?? '';
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Dev
    participant Repo as Repository
    participant Index
    participant Store as ObjectStore
    participant Reflog
    participant Remote

    Note over Dev,Remote: --- Commit ---
    Dev->>Repo: commit("fix: resolve login bug", "alice")
    Repo->>Index: writeTree()
    Index-->>Repo: treeHash = "abc123..."
    Repo->>Store: retrieve("refs/heads/master")
    Store-->>Repo: commit parent hash "def456..."
    Repo->>Store: store(Commit{tree=abc123, parent=def456})
    Repo->>Reflog: record("HEAD", "def456", "newHash", "commit: fix...")
    Repo-->>Dev: "a1b2c3d4e5f6..."

    Note over Dev,Remote: --- Branch & Checkout ---
    Dev->>Repo: branch("feature-x")
    Repo->>Reflog: record("HEAD", ..., "branch: created feature-x")
    Dev->>Repo: checkout("feature-x")
    Repo->>Reflog: record("HEAD", ..., "checkout: moving to feature-x")

    Note over Dev,Remote: --- Three-Way Merge ---
    Dev->>Repo: merge("feature-x", recursiveMerge)
    Repo->>Store: retrieve(ours)
    Repo->>Store: retrieve(theirs)
    Repo->>Store: retrieve(base) [common ancestor]
    Repo->>Repo: DiffWalker.diff(base, ours)
    Repo->>Repo: DiffWalker.diff(base, theirs)
    Repo->>Repo: resolve conflicts, create merged tree
    Repo->>Store: store(mergedTree)
    Repo->>Store: store(Commit{parents=[ours, theirs]})
    Repo->>Reflog: record("HEAD", oldHash, mergedHash, "merge...")

    Note over Dev,Remote: --- Diff ---
    Dev->>Repo: diff("master", "feature-x")
    Repo->>Store: retrieve("master" commit)
    Store-->>Repo: commit(treeHash="abc")
    Repo->>Store: retrieve("feature-x" commit)
    Store-->>Repo: commit(treeHash="xyz")
    Repo->>Repo: DiffWalker.walk("abc", "xyz")
    Repo-->>Dev: [ADDED login.js, MODIFIED auth.js]

    Note over Dev,Remote: --- GC ---
    Dev->>Repo: gc()
    Repo->>Repo: computeReachable() ← walk from all refs
    Repo->>Store: gc(reachable)
    Store->>Store: prune unreachable blobs/trees/commits
```

## Extensibility

1. **New merge strategies** — Implement `MergeStrategy` for `Resolve` (one-parent three-way), `Ours`/`Theirs` (take one side entirely), or `Octopus` (multi-way merge for many branches at once).

2. **Pluggable storage backends** — Replace in-memory `ObjectStore` with filesystem-backed (`objects/` directory with loose objects and packfiles), SQLite, or S3-compatible storage.

3. **Reflog retention policies** — Add configurable expiry: keep entries for 90 days by default, with `gc --prune` honoring `gc.reflogExpire`.

4. **Protocol transports** — Abstract `Remote` into an interface supporting HTTP(S), SSH, and local filesystem protocols for push/pull/fetch.

5. **Worktrees** — Support multiple working trees attached to the same repository, allowing simultaneous checkout of different branches.

6. **Partial clone** — Support `--filter=blob:none` to defer blob download; fetch blobs on demand during checkout/diff.

7. **Bisect** — Implement `git bisect` as a binary search over the commit DAG using parent pointers and a predicate callback.
