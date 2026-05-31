# AI Agent Memory System — Conversational Agent with Persistent Memory

## Problem Statement

Build a memory system for AI agents that supports multiple memory types (episodic, semantic, working), persistent storage and retrieval, memory consolidation (short-term to long-term), RAG-based retrieval over past memories, memory decay and forgetting, conflict resolution between contradictory memories, and shared memory across multiple agents. The system must be extensible to different retrieval strategies, consolidation policies, and memory storage backends.

---

## Requirements

### Functional
- Episodic memory: store and retrieve past conversation turns and events
- Semantic memory: extract and store facts/knowledge about the user and world
- Working memory: maintain current conversation context and state
- Memory consolidation: migrate short-term memories to long-term storage
- RAG retrieval over memories: given a query, find relevant past memories
- Memory decay: deprecate and forget unused or low-importance memories
- Conflict resolution: handle contradictory facts (e.g., user's stated preference vs. observed behavior)
- Multi-agent shared memory: multiple agents can read/write to shared memory with notifications

### Non-functional
- <100ms memory retrieval for working memory
- Pluggable retrieval strategies (vector, graph, hybrid)
- Pluggable consolidation strategies (immediate, scheduled, importance-based)
- Support for 100k+ episodic memories per user
- Efficient deduplication of shared knowledge

---

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Memory` | Base unit with type, content, importance, timestamp |
| `EpisodicMemory` | Specific event or conversation turn |
| `SemanticMemory` | Extracted fact or knowledge statement |
| `WorkingMemory` | Current active context (transient) |
| `MemorySnapshot` | Memento checkpoint of all memory states |
| `MemoryConsolidationStrategy` | Policy for short-term → long-term migration |
| `MemoryRetrievalStrategy` | Algorithm for finding relevant memories |
| `KnowledgeFact` | Immutable, deduplicated fact in shared knowledge graph |
| `Agent` | Entity that reads/writes memories |
| `MemoryPipeline` | Template for perceive → encode → store → consolidate → retrieve |

---

## Class Diagram

```mermaid
classDiagram
    class Memory {
        <<abstract>>
        -string id
        -string agentId
        -string content
        -float importance
        -timestamp createdAt
        -timestamp lastAccessedAt
        +getAge() duration
    }

    class EpisodicMemory {
        -string conversationId
        -string turnId
        -string role
    }

    class SemanticMemory {
        -string fact
        -float confidence
        -string category
    }

    class WorkingMemory {
        -string currentContext
        -int tokenBudget
        -string[] activeEntities
    }

    class Memento {
        -Map~string, Memory~ state
    }

    class MemoryRetrievalStrategy {
        <<interface>>
        +retrieve(query, topK) Memory[]
    }

    class VectorSimilarityRetrieval {
        -VectorStore vectorDB
        +retrieve(query, topK) Memory[]
    }

    class GraphTraversalRetrieval {
        -KnowledgeGraph graph
        +retrieve(query, topK) Memory[]
    }

    class HybridRetrieval {
        -VectorSimilarityRetrieval vector
        -GraphTraversalRetrieval graph
        +retrieve(query, topK) Memory[]
    }

    class MemoryConsolidationStrategy {
        <<interface>>
        +consolidate(memories) Memory[]
    }

    class ImmediateConsolidation {
        +consolidate(memories) Memory[]
    }

    class ScheduledConsolidation {
        -int intervalMinutes
        +consolidate(memories) Memory[]
    }

    class ImportanceBasedConsolidation {
        -float threshold
        +consolidate(memories) Memory[]
    }

    class MemoryOperationCommand {
        <<interface>>
        +execute() void
        +undo() void
    }

    class SaveMemoryCommand {
        +execute() void
        +undo() void
    }

    class RecallMemoryCommand {
        +execute() void
        +undo() void
    }

    class ForgetMemoryCommand {
        +execute() void
        +undo() void
    }

    class ConsolidateMemoryCommand {
        +execute() void
        +undo() void
    }

    class KnowledgeFact {
        -string id
        -string fact
        -float confidence
        -string source
        -string[] verifiedBy
    }

    class FlyweightKnowledgeFactory {
        -Map~string, KnowledgeFact~ pool
        +getFact(key) KnowledgeFact
        +factCount() int
    }

    class MemoryUpdateNotifier {
        +subscribe(observer)
        +notify(event)
    }

    class Agent {
        -string id
        -MemoryPipeline pipeline
        +remember(event)
        +recall(query) Memory[]
        +forget(memoryId)
    }

    class MemoryPipeline {
        +execute(event) Memory
    }

    Memory <|-- EpisodicMemory
    Memory <|-- SemanticMemory
    Memory <|-- WorkingMemory
    MemoryRetrievalStrategy <|.. VectorSimilarityRetrieval
    MemoryRetrievalStrategy <|.. GraphTraversalRetrieval
    MemoryRetrievalStrategy <|.. HybridRetrieval
    MemoryConsolidationStrategy <|.. ImmediateConsolidation
    MemoryConsolidationStrategy <|.. ScheduledConsolidation
    MemoryConsolidationStrategy <|.. ImportanceBasedConsolidation
    MemoryOperationCommand <|.. SaveMemoryCommand
    MemoryOperationCommand <|.. RecallMemoryCommand
    MemoryOperationCommand <|.. ForgetMemoryCommand
    MemoryOperationCommand <|.. ConsolidateMemoryCommand
    Agent --> MemoryPipeline
    Agent --> FlyweightKnowledgeFactory
    MemoryPipeline --> MemoryRetrievalStrategy
    MemoryPipeline --> MemoryConsolidationStrategy
    MemoryUpdateNotifier o-- Agent
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | MemoryRetrievalStrategy | Swap retrieval algorithms (vector, graph, hybrid) depending on query type |
| **Strategy** | MemoryConsolidationStrategy | Swap consolidation policies (immediate, scheduled, importance-based) |
| **Memento** | MemorySnapshot | Save/restore full agent memory state for rollback, debugging, branching |
| **Observer** | MemoryUpdateNotifier | Notify agents when shared memory changes (pub/sub) |
| **Command** | MemoryOperationCommand | Encapsulate memory operations as objects (save, recall, forget, consolidate) for undo/logging |
| **Flyweight** | FlyweightKnowledgeFactory | Share immutable knowledge facts across agents, deduplicate by content |
| **Template Method** | MemoryPipeline | Fixed skeleton: perceive → encode → store → consolidate → retrieve |
| **Singleton** | VectorStoreConnection | Single connection to vector database |
| **Singleton** | KnowledgeGraph | Single shared knowledge graph instance |

---

## Implementation

### C++ Implementation

```cpp
// ============================================================
// ai_agent_memory.cpp — C++ Agent Memory System
// ============================================================
#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <memory>
#include <algorithm>
#include <cmath>
#include <sstream>
#include <mutex>
#include <functional>
#include <chrono>
#include <queue>
#include <set>
#include <unordered_map>
#include <optional>
#include <random>
#include <iomanip>

// ============================================================
// Core types
// ============================================================
class Memory {
public:
    std::string id;
    std::string agentId;
    std::string content;
    float importance = 0.5f;
    std::chrono::system_clock::time_point createdAt;
    std::chrono::system_clock::time_point lastAccessedAt;

    Memory(const std::string& id, const std::string& agentId, const std::string& content, float importance = 0.5f)
        : id(id), agentId(agentId), content(content), importance(importance),
          createdAt(std::chrono::system_clock::now()),
          lastAccessedAt(std::chrono::system_clock::now()) {}

    virtual ~Memory() = default;
    virtual std::string type() const = 0;
    virtual std::string serialize() const = 0;

    double getAgeHours() const {
        auto now = std::chrono::system_clock::now();
        return std::chrono::duration<double>(now - createdAt).count() / 3600.0;
    }

    void access() {
        lastAccessedAt = std::chrono::system_clock::now();
    }
};

class EpisodicMemory : public Memory {
public:
    std::string conversationId;
    std::string turnId;
    std::string role;

    EpisodicMemory(const std::string& id, const std::string& agentId, const std::string& content,
                   const std::string& conversationId, const std::string& turnId,
                   const std::string& role, float importance = 0.5f)
        : Memory(id, agentId, content, importance), conversationId(conversationId),
          turnId(turnId), role(role) {}

    std::string type() const override { return "episodic"; }
    std::string serialize() const override {
        std::ostringstream oss;
        oss << "Episodic[" << id << "] conv=" << conversationId
            << " turn=" << turnId << " role=" << role
            << " content=" << content << " importance=" << importance;
        return oss.str();
    }
};

class SemanticMemory : public Memory {
public:
    std::string fact;
    float confidence;
    std::string category;

    SemanticMemory(const std::string& id, const std::string& agentId, const std::string& fact,
                   float confidence, const std::string& category, float importance = 0.7f)
        : Memory(id, agentId, fact, importance), fact(fact), confidence(confidence), category(category) {}

    std::string type() const override { return "semantic"; }
    std::string serialize() const override {
        std::ostringstream oss;
        oss << "Semantic[" << id << "] fact=" << fact
            << " confidence=" << confidence << " category=" << category;
        return oss.str();
    }
};

class WorkingMemory : public Memory {
public:
    std::string currentContext;
    int tokenBudget;
    std::vector<std::string> activeEntities;

    WorkingMemory(const std::string& id, const std::string& agentId,
                  const std::string& context, int tokenBudget = 4096)
        : Memory(id, agentId, context, 1.0f), currentContext(context),
          tokenBudget(tokenBudget) {
        importance = 1.0f; // Working memory is always high importance
    }

    std::string type() const override { return "working"; }
    std::string serialize() const override {
        std::ostringstream oss;
        oss << "Working[" << id << "] context=" << currentContext
            << " budget=" << tokenBudget;
        return oss.str();
    }

    void addEntity(const std::string& entity) {
        activeEntities.push_back(entity);
    }
};

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
class VectorStoreConnection {
public:
    static VectorStoreConnection& instance() {
        static VectorStoreConnection inst;
        return inst;
    }
    void upsert(const std::string& id, const std::vector<float>& embedding, const std::string& metadata) {
        std::lock_guard<std::mutex> lock(mtx_);
        records_[id] = {embedding, metadata};
    }
    std::vector<std::pair<std::string, float>> query(const std::vector<float>& embedding, int topK) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::pair<float, std::string>> scored;
        for (auto& [id, rec] : records_) {
            float sim = cosineSimilarity(embedding, rec.embedding);
            scored.push_back({sim, id});
        }
        std::sort(scored.begin(), scored.end(), std::greater<>());
        std::vector<std::pair<std::string, float>> results;
        for (int i = 0; i < topK && i < scored.size(); ++i) {
            results.push_back({scored[i].second, scored[i].first});
        }
        return results;
    }
    void remove(const std::string& id) {
        std::lock_guard<std::mutex> lock(mtx_);
        records_.erase(id);
    }
private:
    VectorStoreConnection() = default;
    struct Record { std::vector<float> embedding; std::string metadata; };
    std::unordered_map<std::string, Record> records_;
    std::mutex mtx_;

    float cosineSimilarity(const std::vector<float>& a, const std::vector<float>& b) {
        float dot = 0, na = 0, nb = 0;
        for (size_t i = 0; i < a.size() && i < b.size(); ++i) {
            dot += a[i] * b[i]; na += a[i] * a[i]; nb += b[i] * b[i];
        }
        return dot / (std::sqrt(na) * std::sqrt(nb) + 1e-10f);
    }
};

// ============================================================
// Singleton: KnowledgeGraph
// ============================================================
class KnowledgeGraph {
public:
    static KnowledgeGraph& instance() {
        static KnowledgeGraph inst;
        return inst;
    }
    void addFact(const std::string& subject, const std::string& predicate, const std::string& object) {
        std::lock_guard<std::mutex> lock(mtx_);
        facts_[subject][predicate] = object;
    }
    std::optional<std::string> query(const std::string& subject, const std::string& predicate) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = facts_.find(subject);
        if (it != facts_.end()) {
            auto pit = it->second.find(predicate);
            if (pit != it->second.end()) return pit->second;
        }
        return std::nullopt;
    }
    std::vector<std::pair<std::string, std::string>> getAllFacts(const std::string& subject) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::pair<std::string, std::string>> results;
        auto it = facts_.find(subject);
        if (it != facts_.end()) {
            for (auto& [pred, obj] : it->second) {
                results.push_back({pred, obj});
            }
        }
        return results;
    }
private:
    KnowledgeGraph() = default;
    std::unordered_map<std::string, std::unordered_map<std::string, std::string>> facts_;
    std::mutex mtx_;
};

// ============================================================
// Flyweight: KnowledgeFact
// ============================================================
struct KnowledgeFact {
    std::string id;
    std::string fact;
    float confidence;
    std::string source;
    std::vector<std::string> verifiedBy;
};

class FlyweightKnowledgeFactory {
public:
    static FlyweightKnowledgeFactory& instance() {
        static FlyweightKnowledgeFactory inst;
        return inst;
    }
    std::shared_ptr<KnowledgeFact> getFact(const std::string& factText) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = pool_.find(factText);
        if (it != pool_.end()) {
            return it->second;
        }
        auto fact = std::make_shared<KnowledgeFact>();
        fact->id = "fact_" + std::to_string(pool_.size());
        fact->fact = factText;
        fact->confidence = 0.5f;
        fact->source = "system";
        pool_[factText] = fact;
        return fact;
    }
    size_t factCount() {
        std::lock_guard<std::mutex> lock(mtx_);
        return pool_.size();
    }
private:
    FlyweightKnowledgeFactory() = default;
    std::unordered_map<std::string, std::shared_ptr<KnowledgeFact>> pool_;
    std::mutex mtx_;
};

// ============================================================
// Memento: MemorySnapshot
// ============================================================
struct MemorySnapshot {
    std::vector<std::shared_ptr<Memory>> episodicMemories;
    std::vector<std::shared_ptr<Memory>> semanticMemories;
    std::shared_ptr<WorkingMemory> workingMemory;
    std::chrono::system_clock::time_point timestamp;
};

// ============================================================
// Strategy: MemoryRetrievalStrategy
// ============================================================
class MemoryRetrievalStrategy {
public:
    virtual ~MemoryRetrievalStrategy() = default;
    virtual std::string name() const = 0;
    virtual std::vector<std::shared_ptr<Memory>> retrieve(
        const std::string& query, const std::vector<std::shared_ptr<Memory>>& memories, int topK) = 0;
};

class VectorSimilarityRetrieval : public MemoryRetrievalStrategy {
public:
    std::string name() const override { return "vector"; }
    std::vector<std::shared_ptr<Memory>> retrieve(
        const std::string& query, const std::vector<std::shared_ptr<Memory>>& memories, int topK) override {
        auto& vec = VectorStoreConnection::instance();
        std::vector<float> queryEmb = embed(query);
        auto results = vec.query(queryEmb, topK);
        // Map result IDs back to memory objects
        std::unordered_map<std::string, std::shared_ptr<Memory>> memMap;
        for (auto& m : memories) memMap[m->id] = m;
        std::vector<std::shared_ptr<Memory>> retrieved;
        for (auto& [id, score] : results) {
            auto it = memMap.find(id);
            if (it != memMap.end()) {
                retrieved.push_back(it->second);
            }
        }
        return retrieved;
    }
private:
    std::vector<float> embed(const std::string& text) {
        std::vector<float> emb(128, 0.0f);
        std::hash<std::string> h;
        for (int i = 0; i < 128; ++i) {
            emb[i] = static_cast<float>(h(text + "_mem_" + std::to_string(i))) / 100000.0f;
        }
        return emb;
    }
};

class GraphTraversalRetrieval : public MemoryRetrievalStrategy {
public:
    std::string name() const override { return "graph"; }
    std::vector<std::shared_ptr<Memory>> retrieve(
        const std::string& query, const std::vector<std::shared_ptr<Memory>>& memories, int topK) override {
        auto& kg = KnowledgeGraph::instance();
        std::vector<std::shared_ptr<Memory>> results;
        std::vector<std::string> subjects = extractSubjects(query);
        for (auto& subject : subjects) {
            auto facts = kg.getAllFacts(subject);
            for (auto& [pred, obj] : facts) {
                for (auto& m : memories) {
                    if (m->content.find(obj) != std::string::npos ||
                        m->content.find(subject) != std::string::npos) {
                        results.push_back(m);
                        if (results.size() >= topK) break;
                    }
                }
                if (results.size() >= topK) break;
            }
            if (results.size() >= topK) break;
        }
        return results;
    }
private:
    std::vector<std::string> extractSubjects(const std::string& query) {
        std::vector<std::string> subjects;
        std::string current;
        for (char c : query) {
            if (std::isalnum(c)) { current += std::tolower(c); }
            else if (!current.empty()) {
                if (current.size() > 2) subjects.push_back(current);
                current.clear();
            }
        }
        if (!current.empty() && current.size() > 2) subjects.push_back(current);
        return subjects;
    }
};

class HybridRetrieval : public MemoryRetrievalStrategy {
public:
    HybridRetrieval(std::shared_ptr<VectorSimilarityRetrieval> vector,
                    std::shared_ptr<GraphTraversalRetrieval> graph, float weight = 0.7f)
        : vector_(vector), graph_(graph), weight_(weight) {}
    std::string name() const override { return "hybrid"; }
    std::vector<std::shared_ptr<Memory>> retrieve(
        const std::string& query, const std::vector<std::shared_ptr<Memory>>& memories, int topK) override {
        auto vecResults = vector_->retrieve(query, memories, topK);
        auto graphResults = graph_->retrieve(query, memories, topK);
        // Interleave with priority to vector
        std::set<std::string> seen;
        std::vector<std::shared_ptr<Memory>> merged;
        for (auto& m : vecResults) {
            if (seen.find(m->id) == seen.end()) {
                merged.push_back(m);
                seen.insert(m->id);
            }
        }
        for (auto& m : graphResults) {
            if (seen.find(m->id) == seen.end() && merged.size() < topK) {
                merged.push_back(m);
                seen.insert(m->id);
            }
        }
        return merged;
    }
private:
    std::shared_ptr<VectorSimilarityRetrieval> vector_;
    std::shared_ptr<GraphTraversalRetrieval> graph_;
    float weight_;
};

// ============================================================
// Strategy: MemoryConsolidationStrategy
// ============================================================
class MemoryConsolidationStrategy {
public:
    virtual ~MemoryConsolidationStrategy() = default;
    virtual std::string name() const = 0;
    virtual std::vector<std::shared_ptr<Memory>> consolidate(
        std::vector<std::shared_ptr<Memory>>& shortTerm,
        std::vector<std::shared_ptr<Memory>>& longTerm) = 0;
};

class ImmediateConsolidation : public MemoryConsolidationStrategy {
public:
    std::string name() const override { return "immediate"; }
    std::vector<std::shared_ptr<Memory>> consolidate(
        std::vector<std::shared_ptr<Memory>>& shortTerm,
        std::vector<std::shared_ptr<Memory>>& longTerm) override {
        std::vector<std::shared_ptr<Memory>> migrated;
        for (auto& mem : shortTerm) {
            if (mem->importance > 0.3f) {
                longTerm.push_back(mem);
                migrated.push_back(mem);
            }
        }
        // Remove migrated from short-term
        auto it = std::remove_if(shortTerm.begin(), shortTerm.end(),
            [&](auto& m) { return m->importance > 0.3f; });
        shortTerm.erase(it, shortTerm.end());
        std::cout << "[Consolidation] Immediate: migrated " << migrated.size() << " memories" << std::endl;
        return migrated;
    }
};

class ScheduledConsolidation : public MemoryConsolidationStrategy {
public:
    explicit ScheduledConsolidation(int intervalMinutes = 60)
        : intervalMinutes_(intervalMinutes) {}
    std::string name() const override { return "scheduled"; }
    std::vector<std::shared_ptr<Memory>> consolidate(
        std::vector<std::shared_ptr<Memory>>& shortTerm,
        std::vector<std::shared_ptr<Memory>>& longTerm) override {
        auto now = std::chrono::system_clock::now();
        auto elapsed = std::chrono::duration<double>(now - lastRun_).count();
        if (elapsed < intervalMinutes_ * 60) {
            return {};
        }
        lastRun_ = now;
        std::vector<std::shared_ptr<Memory>> migrated;
        for (auto& mem : shortTerm) {
            if (mem->importance > 0.2f || mem->getAgeHours() > 1.0) {
                longTerm.push_back(mem);
                migrated.push_back(mem);
            }
        }
        auto it = std::remove_if(shortTerm.begin(), shortTerm.end(),
            [&](auto& m) {
                return m->importance > 0.2f || m->getAgeHours() > 1.0;
            });
        shortTerm.erase(it, shortTerm.end());
        std::cout << "[Consolidation] Scheduled: migrated " << migrated.size() << " memories" << std::endl;
        return migrated;
    }
private:
    int intervalMinutes_;
    std::chrono::system_clock::time_point lastRun_ = std::chrono::system_clock::time_point::min();
};

class ImportanceBasedConsolidation : public MemoryConsolidationStrategy {
public:
    explicit ImportanceBasedConsolidation(float threshold = 0.6f) : threshold_(threshold) {}
    std::string name() const override { return "importance"; }
    std::vector<std::shared_ptr<Memory>> consolidate(
        std::vector<std::shared_ptr<Memory>>& shortTerm,
        std::vector<std::shared_ptr<Memory>>& longTerm) override {
        std::vector<std::shared_ptr<Memory>> migrated;
        for (auto& mem : shortTerm) {
            if (mem->importance >= threshold_ || mem->getAgeHours() > 2.0) {
                longTerm.push_back(mem);
                migrated.push_back(mem);
            }
        }
        auto it = std::remove_if(shortTerm.begin(), shortTerm.end(),
            [&](auto& m) { return m->importance >= threshold_ || m->getAgeHours() > 2.0; });
        shortTerm.erase(it, shortTerm.end());

        // Decay importance of remaining short-term memories
        for (auto& m : shortTerm) {
            m->importance *= 0.95f;
        }
        // Decay long-term memories that are rarely accessed
        for (auto& m : longTerm) {
            double hoursSinceAccess = std::chrono::duration<double>(
                std::chrono::system_clock::now() - m->lastAccessedAt).count() / 3600.0;
            if (hoursSinceAccess > 24.0) {
                m->importance *= 0.99f;
            }
        }
        // Forget memories below threshold for too long
        auto forgetIt = std::remove_if(longTerm.begin(), longTerm.end(),
            [&](auto& m) { return m->importance < 0.1f; });
        longTerm.erase(forgetIt, longTerm.end());

        std::cout << "[Consolidation] Importance: migrated " << migrated.size()
                  << ", shortTerm=" << shortTerm.size()
                  << ", longTerm=" << longTerm.size() << std::endl;
        return migrated;
    }
private:
    float threshold_;
};

// ============================================================
// Command: MemoryOperationCommand
// ============================================================
class MemoryOperationCommand {
public:
    virtual ~MemoryOperationCommand() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual std::string description() const = 0;
};

class SaveMemoryCommand : public MemoryOperationCommand {
public:
    SaveMemoryCommand(std::shared_ptr<Memory> memory,
                      std::vector<std::shared_ptr<Memory>>& shortTerm,
                      VectorStoreConnection& vec)
        : memory_(memory), shortTerm_(shortTerm), vec_(vec) {}
    void execute() override {
        shortTerm_.push_back(memory_);
        // Also upsert to vector store
        std::vector<float> embedding(128, 0.0f);
        std::hash<std::string> h;
        for (int i = 0; i < 128; ++i) {
            embedding[i] = static_cast<float>(h(memory_->content + "_" + std::to_string(i))) / 100000.0f;
        }
        vec_.upsert(memory_->id, embedding, memory_->content);
        actionLogged_ = true;
        std::cout << "[Command] Saved memory: " << memory_->id << std::endl;
    }
    void undo() override {
        if (actionLogged_) {
            auto it = std::remove_if(shortTerm_.begin(), shortTerm_.end(),
                [&](auto& m) { return m->id == memory_->id; });
            shortTerm_.erase(it, shortTerm_.end());
            vec_.remove(memory_->id);
            std::cout << "[Command] Undo save: " << memory_->id << std::endl;
        }
    }
    std::string description() const override {
        return "SaveMemory: " + memory_->id;
    }
private:
    std::shared_ptr<Memory> memory_;
    std::vector<std::shared_ptr<Memory>>& shortTerm_;
    VectorStoreConnection& vec_;
    bool actionLogged_ = false;
};

class ForgetMemoryCommand : public MemoryOperationCommand {
public:
    ForgetMemoryCommand(const std::string& memoryId,
                        std::vector<std::shared_ptr<Memory>>& shortTerm,
                        std::vector<std::shared_ptr<Memory>>& longTerm,
                        VectorStoreConnection& vec)
        : memoryId_(memoryId), shortTerm_(shortTerm), longTerm_(longTerm), vec_(vec) {}
    void execute() override {
        // Find and remove from whichever store it's in
        auto findAndRemove = [&](std::vector<std::shared_ptr<Memory>>& store) -> bool {
            auto it = std::remove_if(store.begin(), store.end(),
                [&](auto& m) { return m->id == memoryId_; });
            if (it != store.end()) {
                removedMemory_ = *std::find_if(store.begin(), store.end(),
                    [&](auto& m) { return m->id == memoryId_; });
                // Wait, remove_if already moved it, let me redo
                return false;
            }
            return false;
        };
        // Simpler approach
        for (size_t i = 0; i < shortTerm_.size(); ++i) {
            if (shortTerm_[i]->id == memoryId_) {
                removedMemory_ = shortTerm_[i];
                shortTerm_.erase(shortTerm_.begin() + i);
                vec_.remove(memoryId_);
                actionLogged_ = true;
                std::cout << "[Command] Forgotten: " << memoryId_ << std::endl;
                return;
            }
        }
        for (size_t i = 0; i < longTerm_.size(); ++i) {
            if (longTerm_[i]->id == memoryId_) {
                removedMemory_ = longTerm_[i];
                longTerm_.erase(longTerm_.begin() + i);
                vec_.remove(memoryId_);
                actionLogged_ = true;
                std::cout << "[Command] Forgotten: " << memoryId_ << std::endl;
                return;
            }
        }
        std::cout << "[Command] Memory not found: " << memoryId_ << std::endl;
    }
    void undo() override {
        if (actionLogged_ && removedMemory_) {
            shortTerm_.push_back(removedMemory_);
            std::vector<float> embedding(128, 0.0f);
            std::hash<std::string> h;
            for (int i = 0; i < 128; ++i) {
                embedding[i] = static_cast<float>(h(removedMemory_->content + "_" + std::to_string(i))) / 100000.0f;
            }
            vec_.upsert(removedMemory_->id, embedding, removedMemory_->content);
            std::cout << "[Command] Undo forget: " << memoryId_ << std::endl;
        }
    }
    std::string description() const override { return "ForgetMemory: " + memoryId_; }
private:
    std::string memoryId_;
    std::vector<std::shared_ptr<Memory>>& shortTerm_;
    std::vector<std::shared_ptr<Memory>>& longTerm_;
    VectorStoreConnection& vec_;
    std::shared_ptr<Memory> removedMemory_;
    bool actionLogged_ = false;
};

// ============================================================
// Observer: MemoryUpdateNotifier
// ============================================================
struct MemoryEvent {
    std::string type; // "saved", "consolidated", "forgotten", "updated"
    std::string memoryId;
    std::string agentId;
    std::string summary;
};

class MemoryObserver {
public:
    virtual ~MemoryObserver() = default;
    virtual void onMemoryEvent(const MemoryEvent& event) = 0;
};

class AgentMemoryObserver : public MemoryObserver {
public:
    explicit AgentMemoryObserver(const std::string& agentId) : agentId_(agentId) {}
    void onMemoryEvent(const MemoryEvent& event) override {
        if (event.agentId != agentId_) {
            std::cout << "[Observer] Agent " << agentId_
                      << " notified: " << event.type << " by "
                      << event.agentId << " -> " << event.summary << std::endl;
        }
    }
private:
    std::string agentId_;
};

class LoggingMemoryObserver : public MemoryObserver {
public:
    void onMemoryEvent(const MemoryEvent& event) override {
        std::cout << "[MemoryLog] " << event.type << " | "
                  << "memory=" << event.memoryId << " | "
                  << "agent=" << event.agentId << " | "
                  << event.summary << std::endl;
    }
};

class MemoryUpdateNotifier {
public:
    void subscribe(std::shared_ptr<MemoryObserver> obs) {
        observers_.push_back(obs);
    }
    void notify(const MemoryEvent& event) {
        for (auto& obs : observers_) obs->onMemoryEvent(event);
    }
private:
    std::vector<std::shared_ptr<MemoryObserver>> observers_;
};

// ============================================================
// Template Method: MemoryPipeline
// ============================================================
class MemoryPipeline {
public:
    MemoryPipeline(std::shared_ptr<MemoryRetrievalStrategy> retriever,
                   std::shared_ptr<MemoryConsolidationStrategy> consolidator,
                   MemoryUpdateNotifier& notifier)
        : retriever_(retriever), consolidator_(consolidator), notifier_(notifier) {}

    virtual ~MemoryPipeline() = default;

    std::shared_ptr<Memory> execute(const std::string& agentId, const std::string& rawInput) {
        auto perceived = perceive(rawInput);                        // Hook
        auto encoded = encode(agentId, perceived);                  // Hook
        auto stored = store(encoded);                               // Hook
        consolidate();                                              // Hook
        return stored;
    }

    void consolidate() {
        consolidator_->consolidate(shortTermMemories_, longTermMemories_);
    }

    std::vector<std::shared_ptr<Memory>> retrieve(const std::string& query, int topK) {
        // Search both short and long term
        std::vector<std::shared_ptr<Memory>> all;
        all.insert(all.end(), shortTermMemories_.begin(), shortTermMemories_.end());
        all.insert(all.end(), longTermMemories_.begin(), longTermMemories_.end());
        return retriever_->retrieve(query, all, topK);
    }

    // Exposed for snapshot/memento
    std::vector<std::shared_ptr<Memory>>& shortTerm() { return shortTermMemories_; }
    std::vector<std::shared_ptr<Memory>>& longTerm() { return longTermMemories_; }
    std::shared_ptr<WorkingMemory> working() { return workingMemory_; }
    void setWorking(std::shared_ptr<WorkingMemory> wm) { workingMemory_ = wm; }

protected:
    virtual std::string perceive(const std::string& rawInput) {
        std::cout << "[Pipeline] Perceiving input: " << rawInput.substr(0, 50) << "..." << std::endl;
        return rawInput;
    }
    virtual std::shared_ptr<Memory> encode(const std::string& agentId, const std::string& perceived) {
        std::cout << "[Pipeline] Encoding as episodic memory" << std::endl;
        auto mem = std::make_shared<EpisodicMemory>(
            "mem_" + std::to_string(rand()),
            agentId, perceived,
            "conv_" + std::to_string(rand() % 1000),
            "turn_" + std::to_string(rand() % 100),
            "user",
            0.5f + static_cast<float>(rand()) / RAND_MAX * 0.5f
        );
        return mem;
    }
    virtual std::shared_ptr<Memory> store(std::shared_ptr<Memory> memory) {
        std::cout << "[Pipeline] Storing in short-term memory" << std::endl;
        shortTermMemories_.push_back(memory);
        // Also store in vector DB
        std::vector<float> embedding(128, 0.0f);
        std::hash<std::string> h;
        for (int i = 0; i < 128; ++i) {
            embedding[i] = static_cast<float>(h(memory->content + "_pipeline_" + std::to_string(i))) / 100000.0f;
        }
        VectorStoreConnection::instance().upsert(memory->id, embedding, memory->content);
        // Notify
        notifier_.notify({"saved", memory->id, memory->agentId, memory->content.substr(0, 50)});
        return memory;
    }

    std::vector<std::shared_ptr<Memory>> shortTermMemories_;
    std::vector<std::shared_ptr<Memory>> longTermMemories_;
    std::shared_ptr<WorkingMemory> workingMemory_;
    std::shared_ptr<MemoryRetrievalStrategy> retriever_;
    std::shared_ptr<MemoryConsolidationStrategy> consolidator_;
    MemoryUpdateNotifier& notifier_;
};

// ============================================================
// Agent
// ============================================================
class Agent {
public:
    Agent(const std::string& id, std::shared_ptr<MemoryPipeline> pipeline,
          MemoryUpdateNotifier& notifier)
        : id_(id), pipeline_(pipeline), notifier_(notifier) {
        observer_ = std::make_shared<AgentMemoryObserver>(id_);
        notifier_.subscribe(observer_);
    }

    void perceive(const std::string& input) {
        auto memory = pipeline_->execute(id_, input);
        std::cout << "[Agent " << id_ << "] Perceived -> " << memory->id << std::endl;
    }

    std::vector<std::shared_ptr<Memory>> recall(const std::string& query, int topK = 5) {
        auto results = pipeline_->retrieve(query, topK);
        std::cout << "[Agent " << id_ << "] Recalled " << results.size() << " memories for \"" << query << "\"" << std::endl;
        return results;
    }

    void consolidate() {
        pipeline_->consolidate();
    }

    MemorySnapshot saveSnapshot() {
        MemorySnapshot snap;
        snap.episodicMemories = pipeline_->shortTerm();
        snap.semanticMemories = pipeline_->longTerm();
        snap.workingMemory = pipeline_->working();
        snap.timestamp = std::chrono::system_clock::now();
        return snap;
    }

    void restoreSnapshot(const MemorySnapshot& snap) {
        pipeline_->shortTerm() = snap.episodicMemories;
        pipeline_->longTerm() = snap.semanticMemories;
        pipeline_->setWorking(snap.workingMemory);
        std::cout << "[Agent " << id_ << "] Restored snapshot from "
                  << std::chrono::duration_cast<std::chrono::seconds>(
                         std::chrono::system_clock::now() - snap.timestamp).count()
                  << "s ago" << std::endl;
    }

    std::string id() const { return id_; }

private:
    std::string id_;
    std::shared_ptr<MemoryPipeline> pipeline_;
    MemoryUpdateNotifier& notifier_;
    std::shared_ptr<AgentMemoryObserver> observer_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== AI Agent Memory System Demo ===\n\n";

    MemoryUpdateNotifier globalNotifier;
    auto logObserver = std::make_shared<LoggingMemoryObserver>();
    globalNotifier.subscribe(logObserver);

    auto retriever = std::make_shared<HybridRetrieval>(
        std::make_shared<VectorSimilarityRetrieval>(),
        std::make_shared<GraphTraversalRetrieval>());

    auto consolidator = std::make_shared<ImportanceBasedConsolidation>(0.5f);

    // Create agents with shared memory pipeline
    auto pipeline1 = std::make_shared<MemoryPipeline>(retriever, consolidator, globalNotifier);
    auto pipeline2 = std::make_shared<MemoryPipeline>(retriever, consolidator, globalNotifier);

    Agent agent1("assistant_main", pipeline1, globalNotifier);
    Agent agent2("assistant_research", pipeline2, globalNotifier);

    // Working memory
    auto wm = std::make_shared<WorkingMemory>("wm_001", "assistant_main", "Current task: help user with AI questions", 4096);
    wm->addEntity("user_42");
    wm->addEntity("project_rag");
    pipeline1->setWorking(wm);

    std::cout << "--- Agent 1: Perceiving events ---\n";
    agent1.perceive("User asked about RAG architecture");
    agent1.perceive("User prefers Python over JavaScript");
    agent1.perceive("User mentioned they work at a healthcare company");
    agent1.perceive("User's project deadline is next month");

    std::cout << "\n--- Agent 2: Perceiving different events ---\n";
    agent2.perceive("Research agent found new vector DB benchmarks");
    agent2.perceive("Evaluated Pinecone vs Weaviate for production");

    std::cout << "\n--- Recall test ---\n";
    auto results = agent1.recall("What does the user prefer?", 3);
    for (auto& m : results) {
        std::cout << "  [" << m->id << "] " << m->content << " (imp=" << m->importance << ")" << std::endl;
    }

    std::cout << "\n--- Consolidation ---\n";
    agent1.consolidate();

    std::cout << "\n--- Flyweight: Shared knowledge facts ---\n";
    auto& factory = FlyweightKnowledgeFactory::instance();
    auto fact1 = factory.getFact("RAG combines retrieval and generation");
    auto fact2 = factory.getFact("Vector databases store embeddings");
    auto fact3 = factory.getFact("RAG combines retrieval and generation"); // duplicate
    std::cout << "Knowledge facts: " << factory.factCount() << " unique (requested 3, stored " << factory.factCount() << ")\n";
    std::cout << "fact1 == fact3: " << (fact1 == fact3 ? "same instance (Flyweight)" : "different instances") << std::endl;

    std::cout << "\n--- Memento: Save and restore ---\n";
    auto snapshot = agent1.saveSnapshot();
    agent1.perceive("This memory will be rolled back");
    std::cout << "After extra perceive, short-term count: " << pipeline1->shortTerm().size() << std::endl;
    agent1.restoreSnapshot(snapshot);
    std::cout << "After restore, short-term count: " << pipeline1->shortTerm().size() << std::endl;

    std::cout << "\n--- Knowledge Graph ---\n";
    auto& kg = KnowledgeGraph::instance();
    kg.addFact("user_42", "prefers", "Python");
    kg.addFact("user_42", "works_in", "healthcare");
    kg.addFact("user_42", "deadline", "next_month");
    auto userFacts = kg.getAllFacts("user_42");
    for (auto& [pred, obj] : userFacts) {
        std::cout << "  user_42 --[" << pred << "]--> " << obj << std::endl;
    }

    std::cout << "\n--- Graph retrieval ---\n";
    auto graphRetriever = std::make_shared<GraphTraversalRetrieval>();
    auto graphResults = graphRetriever->retrieve("user_42 preference", {}, 5);
    std::cout << "Graph traversal found " << graphResults.size() << " related memories\n";

    std::cout << "\n=== Demo complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ============================================================
// ai-agent-memory.js — Node.js Agent Memory System
// ============================================================
const crypto = require('crypto');
const EventEmitter = require('events');

// ============================================================
// Base Memory class
// ============================================================
class Memory {
  constructor(id, agentId, content, importance = 0.5) {
    this.id = id;
    this.agentId = agentId;
    this.content = content;
    this.importance = importance;
    this.createdAt = new Date();
    this.lastAccessedAt = new Date();
  }
  get ageHours() { return (Date.now() - this.createdAt) / 3600000; }
  access() { this.lastAccessedAt = new Date(); }
}

class EpisodicMemory extends Memory {
  constructor(id, agentId, content, conversationId, turnId, role, importance = 0.5) {
    super(id, agentId, content, importance);
    this.conversationId = conversationId;
    this.turnId = turnId;
    this.role = role;
  }
  get type() { return 'episodic'; }
}

class SemanticMemory extends Memory {
  constructor(id, agentId, fact, confidence, category, importance = 0.7) {
    super(id, agentId, fact, importance);
    this.fact = fact;
    this.confidence = confidence;
    this.category = category;
  }
  get type() { return 'semantic'; }
}

class WorkingMemory extends Memory {
  constructor(id, agentId, context, tokenBudget = 4096) {
    super(id, agentId, context, 1.0);
    this.currentContext = context;
    this.tokenBudget = tokenBudget;
    this.activeEntities = [];
  }
  get type() { return 'working'; }
  addEntity(entity) { this.activeEntities.push(entity); }
}

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
class VectorStoreConnection {
  constructor() {
    if (VectorStoreConnection._instance) return VectorStoreConnection._instance;
    this.records = new Map();
    VectorStoreConnection._instance = this;
  }
  cosineSimilarity(a, b) {
    let dot = 0, na = 0, nb = 0;
    for (let i = 0; i < a.length; i++) { dot += a[i] * b[i]; na += a[i] * a[i]; nb += b[i] * b[i]; }
    return dot / (Math.sqrt(na) * Math.sqrt(nb) + 1e-10);
  }
  upsert(id, embedding, metadata) { this.records.set(id, { embedding, metadata }); }
  query(embedding, topK = 5) {
    const scored = [];
    for (const [id, rec] of this.records) {
      scored.push({ id, score: this.cosineSimilarity(embedding, rec.embedding) });
    }
    return scored.sort((a, b) => b.score - a.score).slice(0, topK);
  }
  remove(id) { this.records.delete(id); }
}
VectorStoreConnection._instance = null;

// ============================================================
// Singleton: KnowledgeGraph
// ============================================================
class KnowledgeGraph {
  constructor() {
    if (KnowledgeGraph._instance) return KnowledgeGraph._instance;
    this.facts = new Map();
    KnowledgeGraph._instance = this;
  }
  addFact(subject, predicate, object) {
    if (!this.facts.has(subject)) this.facts.set(subject, new Map());
    this.facts.get(subject).set(predicate, object);
  }
  query(subject, predicate) {
    const s = this.facts.get(subject);
    return s ? s.get(predicate) : null;
  }
  getAllFacts(subject) {
    const s = this.facts.get(subject);
    return s ? [...s.entries()] : [];
  }
}
KnowledgeGraph._instance = null;

// ============================================================
// Flyweight: KnowledgeFact
// ============================================================
class FlyweightKnowledgeFactory {
  constructor() {
    if (FlyweightKnowledgeFactory._instance) return FlyweightKnowledgeFactory._instance;
    this.pool = new Map();
    FlyweightKnowledgeFactory._instance = this;
  }
  getFact(factText) {
    if (this.pool.has(factText)) return this.pool.get(factText);
    const fact = { id: 'fact_' + this.pool.size, fact: factText, confidence: 0.5, source: 'system', verifiedBy: [] };
    this.pool.set(factText, fact);
    return fact;
  }
  get factCount() { return this.pool.size; }
}
FlyweightKnowledgeFactory._instance = null;

// ============================================================
// Strategy: MemoryRetrievalStrategy
// ============================================================
class MemoryRetrievalStrategy {
  retrieve(query, memories, topK) { throw new Error('Not implemented'); }
}

class VectorSimilarityRetrieval extends MemoryRetrievalStrategy {
  get name() { return 'vector'; }
  embed(text) {
    const dims = 128;
    return new Array(dims).fill(0).map((_, i) => {
      const h = crypto.createHash('sha256').update(text + '_mem_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
  }
  retrieve(query, memories, topK = 5) {
    const vec = new VectorStoreConnection();
    const queryEmb = this.embed(query);
    const results = vec.query(queryEmb, topK);
    const memMap = {};
    for (const m of memories) memMap[m.id] = m;
    return results.map(r => memMap[r.id]).filter(Boolean).slice(0, topK);
  }
}

class GraphTraversalRetrieval extends MemoryRetrievalStrategy {
  get name() { return 'graph'; }
  extractSubjects(query) {
    return (query.toLowerCase().match(/[a-z]{3,}/g) || []);
  }
  retrieve(query, memories, topK = 5) {
    const kg = new KnowledgeGraph();
    const subjects = this.extractSubjects(query);
    const results = [];
    for (const subject of subjects) {
      const facts = kg.getAllFacts(subject);
      for (const [pred, obj] of facts) {
        for (const m of memories) {
          if (m.content.includes(obj) || m.content.includes(subject)) {
            results.push(m);
            if (results.length >= topK) break;
          }
        }
        if (results.length >= topK) break;
      }
      if (results.length >= topK) break;
    }
    return results.slice(0, topK);
  }
}

class HybridRetrieval extends MemoryRetrievalStrategy {
  constructor(vectorRetriever, graphRetriever, weight = 0.7) {
    super();
    this.vectorRetriever = vectorRetriever;
    this.graphRetriever = graphRetriever;
    this.weight = weight;
  }
  get name() { return 'hybrid'; }
  retrieve(query, memories, topK = 5) {
    const vecResults = this.vectorRetriever.retrieve(query, memories, topK);
    const graphResults = this.graphRetriever.retrieve(query, memories, topK);
    const seen = new Set();
    const merged = [];
    for (const m of [...vecResults, ...graphResults]) {
      if (!seen.has(m.id) && merged.length < topK) {
        merged.push(m);
        seen.add(m.id);
      }
    }
    return merged;
  }
}

// ============================================================
// Strategy: MemoryConsolidationStrategy
// ============================================================
class MemoryConsolidationStrategy {
  consolidate(shortTerm, longTerm) { throw new Error('Not implemented'); }
}

class ImmediateConsolidation extends MemoryConsolidationStrategy {
  get name() { return 'immediate'; }
  consolidate(shortTerm, longTerm) {
    const migrated = [];
    for (let i = shortTerm.length - 1; i >= 0; i--) {
      if (shortTerm[i].importance > 0.3) {
        longTerm.push(shortTerm[i]);
        migrated.push(shortTerm[i]);
        shortTerm.splice(i, 1);
      }
    }
    console.log('[Consolidation] Immediate: migrated ' + migrated.length);
    return migrated;
  }
}

class ScheduledConsolidation extends MemoryConsolidationStrategy {
  constructor(intervalMinutes = 60) {
    super();
    this.intervalMinutes = intervalMinutes;
    this.lastRun = 0;
  }
  get name() { return 'scheduled'; }
  consolidate(shortTerm, longTerm) {
    const elapsed = (Date.now() - this.lastRun) / 60000;
    if (elapsed < this.intervalMinutes) return [];
    this.lastRun = Date.now();
    const migrated = [];
    for (let i = shortTerm.length - 1; i >= 0; i--) {
      const m = shortTerm[i];
      if (m.importance > 0.2 || m.ageHours > 1) {
        longTerm.push(m);
        migrated.push(m);
        shortTerm.splice(i, 1);
      }
    }
    console.log('[Consolidation] Scheduled: migrated ' + migrated.length);
    return migrated;
  }
}

class ImportanceBasedConsolidation extends MemoryConsolidationStrategy {
  constructor(threshold = 0.6) { super(); this.threshold = threshold; }
  get name() { return 'importance'; }
  consolidate(shortTerm, longTerm) {
    const migrated = [];
    for (let i = shortTerm.length - 1; i >= 0; i--) {
      const m = shortTerm[i];
      if (m.importance >= this.threshold || m.ageHours > 2) {
        longTerm.push(m);
        migrated.push(m);
        shortTerm.splice(i, 1);
      }
    }
    // Decay remaining
    for (const m of shortTerm) m.importance *= 0.95;
    for (const m of longTerm) {
      const hoursSinceAccess = (Date.now() - m.lastAccessedAt) / 3600000;
      if (hoursSinceAccess > 24) m.importance *= 0.99;
    }
    // Forget very low importance
    for (let i = longTerm.length - 1; i >= 0; i--) {
      if (longTerm[i].importance < 0.1) longTerm.splice(i, 1);
    }
    console.log('[Consolidation] Importance: migrated ' + migrated.length +
      ' shortTerm=' + shortTerm.length + ' longTerm=' + longTerm.length);
    return migrated;
  }
}

// ============================================================
// Command
// ============================================================
class MemoryOperationCommand {
  execute() { throw new Error('Not implemented'); }
  undo() { throw new Error('Not implemented'); }
}

class SaveMemoryCommand extends MemoryOperationCommand {
  constructor(memory, shortTerm) {
    super();
    this.memory = memory;
    this.shortTerm = shortTerm;
    this.executed = false;
  }
  execute() {
    this.shortTerm.push(this.memory);
    const vec = new VectorStoreConnection();
    const dims = 128;
    const embedding = new Array(dims).fill(0).map((_, i) => {
      const h = crypto.createHash('sha256').update(this.memory.content + '_cmd_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    vec.upsert(this.memory.id, embedding, this.memory.content);
    this.executed = true;
    console.log('[Cmd] Saved: ' + this.memory.id);
  }
  undo() {
    if (!this.executed) return;
    const idx = this.shortTerm.indexOf(this.memory);
    if (idx >= 0) this.shortTerm.splice(idx, 1);
    new VectorStoreConnection().remove(this.memory.id);
    console.log('[Cmd] Undo save: ' + this.memory.id);
  }
}

// ============================================================
// Observer
// ============================================================
class MemoryObserver {
  onMemoryEvent(event) {}
}

class AgentMemoryObserver extends MemoryObserver {
  constructor(agentId) { super(); this.agentId = agentId; }
  onMemoryEvent(event) {
    if (event.agentId !== this.agentId) {
      console.log('[Observer] Agent ' + this.agentId + ' notified: ' +
        event.type + ' by ' + event.agentId + ' -> ' + event.summary);
    }
  }
}

class LoggingMemoryObserver extends MemoryObserver {
  onMemoryEvent(event) {
    console.log('[MemoryLog] ' + event.type + ' | memory=' + event.memoryId + ' | agent=' + event.agentId + ' | ' + event.summary);
  }
}

class MemoryUpdateNotifier {
  constructor() { this.observers = []; }
  subscribe(obs) { this.observers.push(obs); }
  notify(event) { this.observers.forEach(o => o.onMemoryEvent(event)); }
}

// ============================================================
// Template Method: MemoryPipeline
// ============================================================
class MemoryPipeline {
  constructor(retriever, consolidator, notifier) {
    this.retriever = retriever;
    this.consolidator = consolidator;
    this.notifier = notifier;
    this.shortTermMemories = [];
    this.longTermMemories = [];
    this.workingMemory = null;
  }
  execute(agentId, rawInput) {
    const perceived = this.perceive(rawInput);
    const encoded = this.encode(agentId, perceived);
    const stored = this.store(encoded);
    this.consolidate();
    return stored;
  }
  perceive(rawInput) {
    console.log('[Pipeline] Perceiving: ' + rawInput.substring(0, 50) + '...');
    return rawInput;
  }
  encode(agentId, perceived) {
    console.log('[Pipeline] Encoding as episodic');
    const id = 'mem_' + Date.now() + '_' + Math.floor(Math.random() * 1000);
    return new EpisodicMemory(id, agentId, perceived,
      'conv_' + Math.floor(Math.random() * 1000),
      'turn_' + Math.floor(Math.random() * 100),
      'user', 0.5 + Math.random() * 0.5);
  }
  store(memory) {
    console.log('[Pipeline] Storing in short-term');
    this.shortTermMemories.push(memory);
    const vec = new VectorStoreConnection();
    const embedding = new Array(128).fill(0).map((_, i) => {
      const h = crypto.createHash('sha256').update(memory.content + '_pipe_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    vec.upsert(memory.id, embedding, memory.content);
    this.notifier.notify({ type: 'saved', memoryId: memory.id, agentId: memory.agentId, summary: memory.content.substring(0, 50) });
    return memory;
  }
  consolidate() {
    this.consolidator.consolidate(this.shortTermMemories, this.longTermMemories);
  }
  retrieve(query, topK = 5) {
    const all = [...this.shortTermMemories, ...this.longTermMemories];
    return this.retriever.retrieve(query, all, topK);
  }
}

// ============================================================
// Agent
// ============================================================
class Agent {
  constructor(id, pipeline, notifier) {
    this.id = id;
    this.pipeline = pipeline;
    this.notifier = notifier;
    this.observer = new AgentMemoryObserver(id);
    notifier.subscribe(this.observer);
  }
  perceive(input) {
    const memory = this.pipeline.execute(this.id, input);
    console.log('[Agent ' + this.id + '] Perceived -> ' + memory.id);
  }
  recall(query, topK = 5) {
    const results = this.pipeline.retrieve(query, topK);
    console.log('[Agent ' + this.id + '] Recalled ' + results.length + ' for "' + query + '"');
    return results;
  }
  consolidate() { this.pipeline.consolidate(); }
  saveSnapshot() {
    return {
      episodicMemories: [...this.pipeline.shortTermMemories],
      semanticMemories: [...this.pipeline.longTermMemories],
      workingMemory: this.pipeline.workingMemory,
      timestamp: new Date()
    };
  }
  restoreSnapshot(snap) {
    this.pipeline.shortTermMemories = snap.episodicMemories;
    this.pipeline.longTermMemories = snap.semanticMemories;
    this.pipeline.workingMemory = snap.workingMemory;
    console.log('[Agent ' + this.id + '] Restored snapshot');
  }
}

// ============================================================
// Demo
// ============================================================
function main() {
  console.log('=== AI Agent Memory System Demo ===\n');
  const notifier = new MemoryUpdateNotifier();
  notifier.subscribe(new LoggingMemoryObserver());

  const retriever = new HybridRetrieval(new VectorSimilarityRetrieval(), new GraphTraversalRetrieval());
  const consolidator = new ImportanceBasedConsolidation(0.5);

  const agent1 = new Agent('assistant_main', new MemoryPipeline(retriever, consolidator, notifier), notifier);
  const agent2 = new Agent('assistant_research', new MemoryPipeline(retriever, consolidator, notifier), notifier);

  const wm = new WorkingMemory('wm_001', 'assistant_main', 'Help with AI questions', 4096);
  wm.addEntity('user_42');
  wm.addEntity('project_rag');
  agent1.pipeline.workingMemory = wm;

  console.log('--- Agent 1: Perceiving ---');
  agent1.perceive('User asked about RAG architecture');
  agent1.perceive('User prefers Python over JavaScript');
  agent1.perceive('User mentioned healthcare company');

  console.log('\n--- Agent 2: Perceiving ---');
  agent2.perceive('Research found new vector DB benchmarks');

  console.log('\n--- Recall ---');
  const results = agent1.recall('What does user prefer?', 3);
  results.forEach(m => console.log('  [' + m.id + '] ' + m.content + ' (imp=' + m.importance.toFixed(2) + ')'));

  console.log('\n--- Consolidation ---');
  agent1.consolidate();

  console.log('\n--- Flyweight ---');
  const factory = new FlyweightKnowledgeFactory();
  const f1 = factory.getFact('RAG combines retrieval and generation');
  const f2 = factory.getFact('Vector databases store embeddings');
  const f3 = factory.getFact('RAG combines retrieval and generation');
  console.log('Unique facts: ' + factory.factCount + ' (3 requests, ' + factory.factCount + ' stored)');
  console.log('f1 === f3: ' + (f1 === f3 ? 'same (Flyweight)' : 'different'));

  console.log('\n--- Memento ---');
  const snap = agent1.saveSnapshot();
  agent1.perceive('Temporary memory');
  console.log('After extra: ' + agent1.pipeline.shortTermMemories.length + ' short-term');
  agent1.restoreSnapshot(snap);
  console.log('After restore: ' + agent1.pipeline.shortTermMemories.length + ' short-term');

  console.log('\n--- Knowledge Graph ---');
  const kg = new KnowledgeGraph();
  kg.addFact('user_42', 'prefers', 'Python');
  kg.addFact('user_42', 'works_in', 'healthcare');
  kg.getAllFacts('user_42').forEach(([p, o]) => console.log('  user_42 --[' + p + ']--> ' + o));

  console.log('\n=== Demo complete ===');
}
main();
```

### TypeScript Implementation

```typescript
// ============================================================
// ai-agent-memory.ts — TypeScript Agent Memory System
// ============================================================
import * as crypto from 'crypto';

// ============================================================
// Types & Base classes
// ============================================================
interface MemoryEvent {
  type: string;
  memoryId: string;
  agentId: string;
  summary: string;
}

interface MemorySnapshot {
  episodicMemories: Memory[];
  semanticMemories: Memory[];
  workingMemory: WorkingMemory | null;
  timestamp: Date;
}

abstract class Memory {
  readonly id: string;
  readonly agentId: string;
  content: string;
  importance: number;
  readonly createdAt: Date;
  lastAccessedAt: Date;

  constructor(id: string, agentId: string, content: string, importance: number = 0.5) {
    this.id = id;
    this.agentId = agentId;
    this.content = content;
    this.importance = importance;
    this.createdAt = new Date();
    this.lastAccessedAt = new Date();
  }
  get ageHours(): number { return (Date.now() - this.createdAt.getTime()) / 3600000; }
  access(): void { this.lastAccessedAt = new Date(); }
  abstract readonly type: string;
}

class EpisodicMemory extends Memory {
  readonly type = 'episodic';
  constructor(id: string, agentId: string, content: string,
              public conversationId: string, public turnId: string,
              public role: string, importance: number = 0.5) {
    super(id, agentId, content, importance);
  }
}

class SemanticMemory extends Memory {
  readonly type = 'semantic';
  constructor(id: string, agentId: string, public fact: string,
              public confidence: number, public category: string,
              importance: number = 0.7) {
    super(id, agentId, fact, importance);
  }
}

class WorkingMemory extends Memory {
  readonly type = 'working';
  activeEntities: string[] = [];
  constructor(id: string, agentId: string, public currentContext: string, public tokenBudget: number = 4096) {
    super(id, agentId, currentContext, 1.0);
  }
  addEntity(entity: string): void { this.activeEntities.push(entity); }
}

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
class VectorStoreConnection {
  private static _instance: VectorStoreConnection;
  private records = new Map<string, { embedding: number[]; metadata: string }>();
  static getInstance(): VectorStoreConnection {
    if (!VectorStoreConnection._instance) VectorStoreConnection._instance = new VectorStoreConnection();
    return VectorStoreConnection._instance;
  }
  private cosineSimilarity(a: number[], b: number[]): number {
    let dot = 0, na = 0, nb = 0;
    for (let i = 0; i < a.length; i++) { dot += a[i] * b[i]; na += a[i] * a[i]; nb += b[i] * b[i]; }
    return dot / (Math.sqrt(na) * Math.sqrt(nb) + 1e-10);
  }
  upsert(id: string, embedding: number[], metadata: string): void {
    this.records.set(id, { embedding, metadata });
  }
  query(embedding: number[], topK: number = 5): Array<{ id: string; score: number }> {
    return [...this.records.entries()]
      .map(([id, rec]) => ({ id, score: this.cosineSimilarity(embedding, rec.embedding) }))
      .sort((a, b) => b.score - a.score)
      .slice(0, topK);
  }
  remove(id: string): void { this.records.delete(id); }
}

// ============================================================
// Singleton: KnowledgeGraph
// ============================================================
class KnowledgeGraph {
  private static _instance: KnowledgeGraph;
  private facts = new Map<string, Map<string, string>>();
  static getInstance(): KnowledgeGraph {
    if (!KnowledgeGraph._instance) KnowledgeGraph._instance = new KnowledgeGraph();
    return KnowledgeGraph._instance;
  }
  addFact(subject: string, predicate: string, object: string): void {
    if (!this.facts.has(subject)) this.facts.set(subject, new Map());
    this.facts.get(subject)!.set(predicate, object);
  }
  query(subject: string, predicate: string): string | undefined {
    return this.facts.get(subject)?.get(predicate);
  }
  getAllFacts(subject: string): Array<[string, string]> {
    return [...this.facts.get(subject)?.entries() ?? []];
  }
}

// ============================================================
// Flyweight: KnowledgeFact
// ============================================================
interface IKnowledgeFact {
  id: string;
  fact: string;
  confidence: number;
  source: string;
  verifiedBy: string[];
}

class FlyweightKnowledgeFactory {
  private static _instance: FlyweightKnowledgeFactory;
  private pool = new Map<string, IKnowledgeFact>();
  static getInstance(): FlyweightKnowledgeFactory {
    if (!FlyweightKnowledgeFactory._instance) FlyweightKnowledgeFactory._instance = new FlyweightKnowledgeFactory();
    return FlyweightKnowledgeFactory._instance;
  }
  getFact(factText: string): IKnowledgeFact {
    const existing = this.pool.get(factText);
    if (existing) return existing;
    const fact: IKnowledgeFact = { id: `fact_${this.pool.size}`, fact: factText, confidence: 0.5, source: 'system', verifiedBy: [] };
    this.pool.set(factText, fact);
    return fact;
  }
  get factCount(): number { return this.pool.size; }
}

// ============================================================
// Strategy: MemoryRetrievalStrategy
// ============================================================
interface IMemoryRetrievalStrategy {
  readonly name: string;
  retrieve(query: string, memories: Memory[], topK: number): Memory[];
}

class VectorSimilarityRetrieval implements IMemoryRetrievalStrategy {
  readonly name = 'vector';
  private embed(text: string): number[] {
    return Array.from({ length: 128 }, (_, i) => {
      const h = crypto.createHash('sha256').update(text + '_mem_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
  }
  retrieve(query: string, memories: Memory[], topK: number = 5): Memory[] {
    const vec = VectorStoreConnection.getInstance();
    const queryEmb = this.embed(query);
    const results = vec.query(queryEmb, topK);
    const memMap = new Map(memories.map(m => [m.id, m]));
    return results.map(r => memMap.get(r.id)).filter(Boolean) as Memory[];
  }
}

class GraphTraversalRetrieval implements IMemoryRetrievalStrategy {
  readonly name = 'graph';
  private extractSubjects(query: string): string[] {
    return query.toLowerCase().match(/[a-z]{3,}/g) || [];
  }
  retrieve(query: string, memories: Memory[], topK: number = 5): Memory[] {
    const kg = KnowledgeGraph.getInstance();
    const subjects = this.extractSubjects(query);
    const results: Memory[] = [];
    for (const subject of subjects) {
      const facts = kg.getAllFacts(subject);
      for (const [pred, obj] of facts) {
        for (const m of memories) {
          if (m.content.includes(obj) || m.content.includes(subject)) {
            results.push(m);
            if (results.length >= topK) break;
          }
        }
        if (results.length >= topK) break;
      }
      if (results.length >= topK) break;
    }
    return results.slice(0, topK);
  }
}

class HybridRetrieval implements IMemoryRetrievalStrategy {
  readonly name = 'hybrid';
  constructor(private vectorRetriever: VectorSimilarityRetrieval, private graphRetriever: GraphTraversalRetrieval) {}
  retrieve(query: string, memories: Memory[], topK: number = 5): Memory[] {
    const vecResults = this.vectorRetriever.retrieve(query, memories, topK);
    const graphResults = this.graphRetriever.retrieve(query, memories, topK);
    const seen = new Set<string>();
    const merged: Memory[] = [];
    for (const m of [...vecResults, ...graphResults]) {
      if (!seen.has(m.id) && merged.length < topK) { merged.push(m); seen.add(m.id); }
    }
    return merged;
  }
}

// ============================================================
// Strategy: MemoryConsolidationStrategy
// ============================================================
interface IMemoryConsolidationStrategy {
  readonly name: string;
  consolidate(shortTerm: Memory[], longTerm: Memory[]): Memory[];
}

class ImmediateConsolidation implements IMemoryConsolidationStrategy {
  readonly name = 'immediate';
  consolidate(shortTerm: Memory[], longTerm: Memory[]): Memory[] {
    const migrated: Memory[] = [];
    for (let i = shortTerm.length - 1; i >= 0; i--) {
      if (shortTerm[i].importance > 0.3) { longTerm.push(shortTerm[i]); migrated.push(shortTerm[i]); shortTerm.splice(i, 1); }
    }
    return migrated;
  }
}

class ImportanceBasedConsolidation implements IMemoryConsolidationStrategy {
  readonly name = 'importance';
  constructor(private threshold: number = 0.6) {}
  consolidate(shortTerm: Memory[], longTerm: Memory[]): Memory[] {
    const migrated: Memory[] = [];
    for (let i = shortTerm.length - 1; i >= 0; i--) {
      const m = shortTerm[i];
      if (m.importance >= this.threshold || m.ageHours > 2) { longTerm.push(m); migrated.push(m); shortTerm.splice(i, 1); }
    }
    for (const m of shortTerm) m.importance *= 0.95;
    for (const m of longTerm) {
      const hoursSinceAccess = (Date.now() - m.lastAccessedAt.getTime()) / 3600000;
      if (hoursSinceAccess > 24) m.importance *= 0.99;
    }
    for (let i = longTerm.length - 1; i >= 0; i--) {
      if (longTerm[i].importance < 0.1) longTerm.splice(i, 1);
    }
    console.log(`[Consolidation] Migrated ${migrated.length} | short=${shortTerm.length} long=${longTerm.length}`);
    return migrated;
  }
}

// ============================================================
// Command
// ============================================================
interface ICommand {
  execute(): void;
  undo(): void;
}

class SaveMemoryCommand implements ICommand {
  private executed = false;
  constructor(private memory: Memory, private shortTerm: Memory[]) {}
  execute(): void {
    this.shortTerm.push(this.memory);
    const vec = VectorStoreConnection.getInstance();
    const embedding = Array.from({ length: 128 }, (_, i) => {
      const h = crypto.createHash('sha256').update(this.memory.content + '_cmd_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    vec.upsert(this.memory.id, embedding, this.memory.content);
    this.executed = true;
  }
  undo(): void {
    if (!this.executed) return;
    const idx = this.shortTerm.indexOf(this.memory);
    if (idx >= 0) this.shortTerm.splice(idx, 1);
    VectorStoreConnection.getInstance().remove(this.memory.id);
  }
}

// ============================================================
// Observer
// ============================================================
interface IMemoryObserver {
  onMemoryEvent(event: MemoryEvent): void;
}

class AgentMemoryObserver implements IMemoryObserver {
  constructor(private agentId: string) {}
  onMemoryEvent(event: MemoryEvent): void {
    if (event.agentId !== this.agentId) {
      console.log(`[Observer] Agent ${this.agentId} notified: ${event.type} by ${event.agentId} -> ${event.summary}`);
    }
  }
}

class MemoryUpdateNotifier {
  private observers: IMemoryObserver[] = [];
  subscribe(obs: IMemoryObserver): void { this.observers.push(obs); }
  notify(event: MemoryEvent): void { this.observers.forEach(o => o.onMemoryEvent(event)); }
}

// ============================================================
// Template Method: MemoryPipeline
// ============================================================
class MemoryPipeline {
  shortTermMemories: Memory[] = [];
  longTermMemories: Memory[] = [];
  workingMemory: WorkingMemory | null = null;
  constructor(
    private retriever: IMemoryRetrievalStrategy,
    private consolidator: IMemoryConsolidationStrategy,
    private notifier: MemoryUpdateNotifier
  ) {}
  execute(agentId: string, rawInput: string): Memory {
    const perceived = this.perceive(rawInput);
    const encoded = this.encode(agentId, perceived);
    return this.store(encoded);
  }
  protected perceive(rawInput: string): string { return rawInput; }
  protected encode(agentId: string, perceived: string): Memory {
    return new EpisodicMemory(`mem_${Date.now()}_${Math.floor(Math.random() * 1000)}`, agentId, perceived,
      `conv_${Math.floor(Math.random() * 1000)}`, `turn_${Math.floor(Math.random() * 100)}`, 'user');
  }
  protected store(memory: Memory): Memory {
    this.shortTermMemories.push(memory);
    const vec = VectorStoreConnection.getInstance();
    const embedding = Array.from({ length: 128 }, (_, i) => {
      const h = crypto.createHash('sha256').update(memory.content + '_pipe_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    vec.upsert(memory.id, embedding, memory.content);
    this.notifier.notify({ type: 'saved', memoryId: memory.id, agentId: memory.agentId, summary: memory.content.substring(0, 50) });
    return memory;
  }
  consolidate(): void { this.consolidator.consolidate(this.shortTermMemories, this.longTermMemories); }
  retrieve(query: string, topK: number = 5): Memory[] {
    return this.retriever.retrieve(query, [...this.shortTermMemories, ...this.longTermMemories], topK);
  }
}

// ============================================================
// Agent
// ============================================================
class Agent {
  private observer: AgentMemoryObserver;
  constructor(public readonly id: string, public pipeline: MemoryPipeline, private notifier: MemoryUpdateNotifier) {
    this.observer = new AgentMemoryObserver(id);
    notifier.subscribe(this.observer);
  }
  perceive(input: string): void {
    const memory = this.pipeline.execute(this.id, input);
    console.log(`[Agent ${this.id}] Perceived -> ${memory.id}`);
  }
  recall(query: string, topK: number = 5): Memory[] {
    const results = this.pipeline.retrieve(query, topK);
    console.log(`[Agent ${this.id}] Recalled ${results.length} for "${query}"`);
    return results;
  }
  consolidate(): void { this.pipeline.consolidate(); }
  saveSnapshot(): MemorySnapshot {
    return {
      episodicMemories: [...this.pipeline.shortTermMemories],
      semanticMemories: [...this.pipeline.longTermMemories],
      workingMemory: this.pipeline.workingMemory,
      timestamp: new Date()
    };
  }
  restoreSnapshot(snap: MemorySnapshot): void {
    this.pipeline.shortTermMemories = snap.episodicMemories;
    this.pipeline.longTermMemories = snap.semanticMemories;
    this.pipeline.workingMemory = snap.workingMemory;
    console.log(`[Agent ${this.id}] Restored snapshot`);
  }
}

// ============================================================
// Demo
// ============================================================
async function main(): Promise<void> {
  console.log('=== AI Agent Memory System (TypeScript) ===\n');
  const notifier = new MemoryUpdateNotifier();
  const retriever = new HybridRetrieval(new VectorSimilarityRetrieval(), new GraphTraversalRetrieval());
  const consolidator = new ImportanceBasedConsolidation(0.5);
  const agent = new Agent('assistant', new MemoryPipeline(retriever, consolidator, notifier), notifier);
  agent.perceive('User prefers TypeScript over JavaScript');
  agent.perceive('User works at a fintech company');
  const results = agent.recall('What does user prefer?');
  results.forEach(m => console.log(` [${m.id}] ${m.content} (imp=${m.importance.toFixed(2)})`));
  agent.consolidate();
  const snap = agent.saveSnapshot();
  agent.perceive('Temporary');
  agent.restoreSnapshot(snap);
  console.log(`Final short-term count: ${agent.pipeline.shortTermMemories.length}`);
  const factory = FlyweightKnowledgeFactory.getInstance();
  const f1 = factory.getFact('RAG reduces hallucinations');
  const f2 = factory.getFact('RAG reduces hallucinations');
  console.log(`Flyweight: f1===f2 = ${f1 === f2}`);
}
main();
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Agent as AI Agent
    participant Pipeline as Memory Pipeline
    participant STM as Short-Term Memory
    participant LTM as Long-Term Memory
    participant VectorDB as Vector Store
    participant KG as Knowledge Graph
    participant Consolidator as Consolidation Strategy
    participant Notifier as Memory Update Notifier

    User->>Agent: "I prefer Python"

    Agent->>Pipeline: execute("user_42", "I prefer Python")
    Pipeline->>Pipeline: perceive(rawInput)
    Pipeline->>Pipeline: encode(agentId, perceived)
    Pipeline->>Pipeline: store(episodicMemory)

    Pipeline->>STM: add(memory)
    Pipeline->>VectorDB: upsert(embedding, metadata)

    Pipeline->>Notifier: notify({saved, memoryId, agentId})

    Note over Consolidator: On schedule or threshold
    Consolidator->>STM: scan low-importance / old memories
    Consolidator->>LTM: migrate (importance >= 0.6)
    Consolidator->>KG: extract facts for graph
    Consolidator->>Notifier: notify({consolidated})

    Agent->>Pipeline: retrieve("What does user prefer?")
    Pipeline->>RetrievalStrategy: retrieve(query, all memories)
    RetrievalStrategy->>VectorDB: query(embedding)
    VectorDB-->>RetrievalStrategy: top-K memory IDs
    RetrievalStrategy->>KG: traverse related entities
    KG-->>RetrievalStrategy: related facts

    alt Hybrid
        RetrievalStrategy->>RetrievalStrategy: interleave vector + graph results
    end

    RetrievalStrategy-->>Pipeline: Memory[]
    Pipeline-->>Agent: relevant memories

    Agent->>User: "User prefers Python (I recall from our conversation on...)"
```

---

## Extensibility

| Extension Point | Mechanism | Example |
|---|---|---|
| **New retrieval strategy** | Implement `IMemoryRetrievalStrategy` | Add `TemporalRetrieval` (recency-weighted), `EmotionalRetrieval` (sentiment-based) |
| **New consolidation policy** | Implement `IMemoryConsolidationStrategy` | Add `SleepConsolidation` (batch during idle), `ContextualConsolidation` (topic-based) |
| **New memory type** | Extend `Memory` | Add `ProceduralMemory` (how-to knowledge), `SpatialMemory` (location-based) |
| **New command operation** | Implement `ICommand` | Add `BatchUpdateCommand`, `MergeMemoryCommand` |
| **New memory observer** | Implement `IMemoryObserver` | Add `AnalyticsObserver`, `PersistenceObserver` |
| **Flyweight fact enrichment** | Decorate `KnowledgeFact` | Add source verification, confidence scoring |
| **Pipeline customization** | Override Template Method hooks | Add `validateInput`, `extractEntities`, `summarizeForStorage` |
| **Conflict resolution** | Add resolver in consolidation | Rule-based: more recent or higher confidence fact wins |
