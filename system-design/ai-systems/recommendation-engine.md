# Recommendation Engine v2 — System Design

---

## Section 1: Problem Statement

Modern recommendation systems must surface relevant content from millions of items in real time while adapting to shifting user preferences. A single algorithm — collaborative filtering, content-based, or LLM-driven — is insufficient: collaborative filtering suffers from cold-start, content-based lacks serendipity, and LLM-based approaches are too expensive to run on every request. The system must fuse multiple recommendation strategies, generate and store vector embeddings for users and items, perform approximate nearest neighbor (ANN) search at low latency, inject diversity and novelty to avoid filter bubbles, learn from implicit feedback (clicks, dwell time, skips), and support A/B experimentation. The architecture must remain extensible as new embedding techniques, ANN algorithms, and ranking models emerge.

---

## Section 2: Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| F1 | Generate user embeddings from behavioral signals (clicks, purchases, dwell time) |
| F2 | Generate item embeddings from content features (title, description, category, metadata) |
| F3 | Retrieve candidate items via approximate nearest neighbor search |
| F4 | Support multiple recommendation algorithms: collaborative filtering, content-based, LLM-enhanced, hybrid |
| F5 | Hybrid recommender fuses collaborative + content-based scores with configurable weights |
| F6 | Decorate recommendation results with diversification, novelty boosting, and recency bias |
| F7 | Provide real-time personalized recommendations per user |
| F8 | Support A/B testing by assigning users to algorithm variants |
| F9 | Handle cold-start users (no history) and cold-start items (no interactions) |
| F10 | Feedback loop: implicit signals (clicks, views) trigger asynchronous re-embedding |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| N1 | Candidate retrieval in < 50ms at 10M-item scale |
| N2 | Embedding generation off the critical path (async, batched) |
| N3 | Stateless recommend service for horizontal scaling |
| N4 | Embedding cache eviction via LRU with TTL |
| N5 | Pluggable ANN backends (HNSW, IVF, ScaNN) |
| N6 | Pluggable recommendation algorithms via Strategy |

---

## Section 3: Core Entities / Domain Model

```
User
  ├── id: string
  ├── embedding: vector<float>
  ├── behaviorHistory: BehaviorEvent[]
  └── cohort: string (for A/B)

Item
  ├── id: string
  ├── embedding: vector<float>
  ├── features: ItemFeature
  └── metadata: map<string, string>

BehaviorEvent
  ├── userId: string
  ├── itemId: string
  ├── type: enum (CLICK, PURCHASE, SKIP, DWELL)
  ├── timestamp: DateTime
  └── weight: float

Recommendation
  ├── itemId: string
  ├── score: float
  ├── source: string (algorithm name)
  └── explanations: string[]

EmbeddingCache (Flyweight)
  ├── userEmbeddings: LRUCache<string, vector<float>>
  ├── itemEmbeddings: LRUCache<string, vector<float>>
  └── ttlSeconds: int
```

---

## Section 4: Class Diagram

```mermaid
classDiagram
    class RecommendService {
        +recommend(userId, context) List~Recommendation~
        +coldStartRecommend(context) List~Recommendation~
        +trackEvent(event)
    }

    class RecommendationPipeline {
        +execute(userId, context) List~Recommendation~
        #fetchUser(userId) User
        #retrieveCandidates(user, context) List~Item~
        #filterCandidates(items) List~Item~
        #rankItems(user, items) List~Recommendation~
        #diversify(recs) List~Recommendation~
        #explain(recs) List~Recommendation~
    }

    class RecommendationAlgorithm {
        <<interface>>
        +recommend(user, candidates, context) List~Recommendation~
    }

    class CollaborativeFiltering {
        +recommend(user, candidates, context) List~Recommendation~
    }

    class ContentBased {
        +recommend(user, candidates, context) List~Recommendation~
    }

    class LLMEnhanced {
        +recommend(user, candidates, context) List~Recommendation~
    }

    class HybridRecommender {
        -algorithms: List~RecommendationAlgorithm~
        -weights: List~float~
        +recommend(user, candidates, context) List~Recommendation~
    }

    class ANNStrategy {
        <<interface>>
        +search(query, topK) List~Item~
    }

    class HNSWStrategy {
        +search(query, topK) List~Item~
    }

    class IVFStrategy {
        +search(query, topK) List~Item~
    }

    class EmbeddingStrategy {
        <<interface>>
        +generate(source) vector~float~
    }

    class UserBehaviorEmbedding {
        +generate(user) vector~float~
    }

    class ItemFeatureEmbedding {
        +generate(item) vector~float~
    }

    class CollaborativeEmbedding {
        +generate(source) vector~float~
    }

    class RecommendationDecorator {
        <<interface>>
        +decorate(recs) List~Recommendation~
    }

    class DiversificationDecorator {
        +decorate(recs) List~Recommendation~
    }

    class NoveltyBoostingDecorator {
        +decorate(recs) List~Recommendation~
    }

    class RecencyBiasDecorator {
        +decorate(recs) List~Recommendation~
    }

    class FeedbackObserver {
        <<interface>>
        +onEvent(event)
    }

    class FeedbackLoop {
        +onEvent(event)
        +triggerReEmbedding(userId)
    }

    class EmbeddingManager {
        +getUserEmbedding(userId) vector~float~
        +getItemEmbedding(itemId) vector~float~
        +refreshEmbeddings(userIds)
    }

    class EmbeddingCache {
        -userCache: LRUCache
        -itemCache: LRUCache
        +getUser(id) vector~float~
        +setUser(id, embedding)
    }

    class FeatureStore {
        +getUserFeatures(userId) map
        +getItemFeatures(itemId) map
    }

    RecommendService --> RecommendationPipeline
    RecommendationPipeline --> RecommendationAlgorithm
    RecommendationPipeline --> ANNStrategy
    RecommendationAlgorithm <|.. CollaborativeFiltering
    RecommendationAlgorithm <|.. ContentBased
    RecommendationAlgorithm <|.. LLMEnhanced
    RecommendationAlgorithm <|.. HybridRecommender
    HybridRecommender o--> RecommendationAlgorithm
    ANNStrategy <|.. HNSWStrategy
    ANNStrategy <|.. IVFStrategy
    EmbeddingStrategy <|.. UserBehaviorEmbedding
    EmbeddingStrategy <|.. ItemFeatureEmbedding
    EmbeddingStrategy <|.. CollaborativeEmbedding
    RecommendationPipeline o--> RecommendationDecorator
    RecommendationDecorator <|.. DiversificationDecorator
    RecommendationDecorator <|.. NoveltyBoostingDecorator
    RecommendationDecorator <|.. RecencyBiasDecorator
    FeedbackObserver <|.. FeedbackLoop
    EmbeddingManager --> EmbeddingCache
    EmbeddingManager --> EmbeddingStrategy
    RecommendService --> FeedbackObserver
    EmbeddingManager --> FeatureStore
    RecommendService --> EmbeddingManager
```

---

## Section 5: Design Patterns Used

| Pattern | Participants | Usage |
|---------|-------------|-------|
| **Strategy** | RecommendationAlgorithm (interface), CollaborativeFiltering, ContentBased, LLMEnhanced, HybridRecommender | Pluggable recommendation algorithms; Hybrid delegates to weighted sub-strategies |
| **Strategy (x2)** | ANNStrategy (interface), HNSWStrategy, IVFStrategy, ScaNNStrategy | Interchangeable ANN backends selected by latency/recall trade-off |
| **Strategy (x3)** | EmbeddingStrategy (interface), UserBehaviorEmbedding, ItemFeatureEmbedding, CollaborativeEmbedding | Different embedding generation techniques |
| **Decorator** | RecommendationDecorator, DiversificationDecorator, NoveltyBoostingDecorator, RecencyBiasDecorator | Chain of post-processing steps applied to recommendations |
| **Observer** | FeedbackObserver (interface), FeedbackLoop | Implicit events (clicks, dwell) trigger async re-embedding |
| **Template Method** | RecommendationPipeline | Fixed skeleton: fetch → retrieve → filter → rank → diversify → explain |
| **Flyweight** | EmbeddingCache | Shared in-memory LRU cache of user/item embeddings |
| **Facade** | RecommendService | Unified entry point: recommend(), coldStartRecommend(), trackEvent() |
| **Singleton** | EmbeddingManager, FeatureStore | Single shared instances for embedding orchestration and feature access |

---

## Section 6: Implementation

### C++ Implementation (C++17)

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>
#include <unordered_set>
#include <map>
#include <set>
#include <optional>
#include <functional>
#include <algorithm>
#include <random>
#include <chrono>
#include <mutex>
#include <shared_mutex>
#include <cmath>
#include <sstream>
#include <list>
#include <any>

// ---------------------------------------------------------------------------
// Type Aliases
// ---------------------------------------------------------------------------
using FeatureMap = std::map<std::string, std::string>;
using Embedding = std::vector<float>;

enum class EventType { CLICK, PURCHASE, SKIP, DWELL };
enum class AlgorithmVariant { COLLABORATIVE, CONTENT_BASED, LLM_ENHANCED, HYBRID };

// ---------------------------------------------------------------------------
// Core Entities
// ---------------------------------------------------------------------------
struct ItemFeature {
    std::string title;
    std::string description;
    std::string category;
    std::vector<std::string> tags;
};

struct BehaviorEvent {
    std::string userId;
    std::string itemId;
    EventType type;
    int64_t timestamp;
    float weight;
};

struct User {
    std::string id;
    Embedding embedding;
    std::vector<BehaviorEvent> behaviorHistory;
    std::string cohort;
};

struct Item {
    std::string id;
    Embedding embedding;
    ItemFeature features;
    std::map<std::string, std::string> metadata;
};

struct Recommendation {
    std::string itemId;
    float score;
    std::string source;
    std::vector<std::string> explanations;
};

// ---------------------------------------------------------------------------
// EmbeddingCache — Flyweight
// ---------------------------------------------------------------------------
class EmbeddingCache {
    size_t maxSize_;
    std::unordered_map<std::string, Embedding> userCache_;
    std::unordered_map<std::string, Embedding> itemCache_;
    std::list<std::string> userAccessOrder_;
    std::list<std::string> itemAccessOrder_;
    mutable std::shared_mutex mtx_;
    int ttlSeconds_;

    void touchUser(const std::string& id) {
        auto it = std::find(userAccessOrder_.begin(), userAccessOrder_.end(), id);
        if (it != userAccessOrder_.end()) {
            userAccessOrder_.erase(it);
        }
        userAccessOrder_.push_front(id);
        if (userCache_.size() > maxSize_) {
            auto evict = userAccessOrder_.back();
            userAccessOrder_.pop_back();
            userCache_.erase(evict);
        }
    }

public:
    explicit EmbeddingCache(size_t maxSize = 10000, int ttlSec = 300)
        : maxSize_(maxSize), ttlSeconds_(ttlSec) {}

    std::optional<Embedding> getUser(const std::string& id) {
        std::shared_lock lock(mtx_);
        auto it = userCache_.find(id);
        if (it == userCache_.end()) return std::nullopt;
        return it->second;
    }

    void setUser(const std::string& id, const Embedding& emb) {
        std::unique_lock lock(mtx_);
        userCache_[id] = emb;
        touchUser(id);
    }

    std::optional<Embedding> getItem(const std::string& id) {
        std::shared_lock lock(mtx_);
        auto it = itemCache_.find(id);
        if (it == itemCache_.end()) return std::nullopt;
        return it->second;
    }

    void setItem(const std::string& id, const Embedding& emb) {
        std::unique_lock lock(mtx_);
        itemCache_[id] = emb;
        itemAccessOrder_.push_front(id);
        if (itemCache_.size() > maxSize_) {
            auto evict = itemAccessOrder_.back();
            itemAccessOrder_.pop_back();
            itemCache_.erase(evict);
        }
    }

    void invalidateUser(const std::string& id) {
        std::unique_lock lock(mtx_);
        userCache_.erase(id);
    }
};

// ---------------------------------------------------------------------------
// FeatureStore — Singleton
// ---------------------------------------------------------------------------
class FeatureStore {
    std::unordered_map<std::string, FeatureMap> userFeatures_;
    std::unordered_map<std::string, ItemFeature> itemFeatures_;
    mutable std::shared_mutex mtx_;

    FeatureStore() = default;

public:
    static FeatureStore& instance() {
        static FeatureStore store;
        return store;
    }

    void setUserFeatures(const std::string& uid, const FeatureMap& f) {
        std::unique_lock lock(mtx_);
        userFeatures_[uid] = f;
    }

    FeatureMap getUserFeatures(const std::string& uid) {
        std::shared_lock lock(mtx_);
        auto it = userFeatures_.find(uid);
        if (it == userFeatures_.end()) return {};
        return it->second;
    }

    void setItemFeatures(const std::string& iid, const ItemFeature& f) {
        std::unique_lock lock(mtx_);
        itemFeatures_[iid] = f;
    }

    std::optional<ItemFeature> getItemFeatures(const std::string& iid) {
        std::shared_lock lock(mtx_);
        auto it = itemFeatures_.find(iid);
        if (it == itemFeatures_.end()) return std::nullopt;
        return it->second;
    }
};

// ---------------------------------------------------------------------------
// EmbeddingStrategy interface and implementations
// ---------------------------------------------------------------------------
class EmbeddingStrategy {
public:
    virtual ~EmbeddingStrategy() = default;
    virtual Embedding generate(const std::any& source) = 0;
};

class UserBehaviorEmbedding : public EmbeddingStrategy {
    size_t dim_;
public:
    explicit UserBehaviorEmbedding(size_t dim = 128) : dim_(dim) {}
    Embedding generate(const std::any& source) override {
        auto& user = std::any_cast<const User&>(source);
        Embedding emb(dim_, 0.0f);
        if (user.behaviorHistory.empty()) {
            std::mt19937 rng(std::hash<std::string>{}(user.id));
            std::uniform_real_distribution<float> dist(-0.01f, 0.01f);
            for (auto& v : emb) v = dist(rng);
            return emb;
        }
        float totalWeight = 0;
        auto now = std::chrono::system_clock::now().time_since_epoch().count();
        for (const auto& ev : user.behaviorHistory) {
            float recency = std::exp(-0.001f * (now - ev.timestamp) / 1e9);
            float w = ev.weight * recency;
            totalWeight += w;
            for (size_t i = 0; i < dim_; ++i) {
                emb[i] += w * (std::sin(ev.timestamp * 0.001f + i * 0.1f));
            }
        }
        if (totalWeight > 0) {
            for (auto& v : emb) v /= totalWeight;
        }
        return emb;
    }
};

class ItemFeatureEmbedding : public EmbeddingStrategy {
    size_t dim_;
public:
    explicit ItemFeatureEmbedding(size_t dim = 128) : dim_(dim) {}
    Embedding generate(const std::any& source) override {
        auto& item = std::any_cast<const Item&>(source);
        Embedding emb(dim_, 0.0f);
        std::hash<std::string> hasher;
        size_t h = hasher(item.features.category);
        for (size_t i = 0; i < dim_; ++i) {
            emb[i] = std::sin(h * 0.01f + i * 0.5f) * 0.5f +
                     std::cos(item.features.title.size() * 0.1f + i * 0.3f) * 0.5f;
        }
        return emb;
    }
};

// ---------------------------------------------------------------------------
// EmbeddingManager — Singleton
// ---------------------------------------------------------------------------
class EmbeddingManager {
    std::unique_ptr<EmbeddingCache> cache_;
    std::vector<std::unique_ptr<EmbeddingStrategy>> strategies_;
    std::mutex mtx_;

    EmbeddingManager() : cache_(std::make_unique<EmbeddingCache>()) {
        strategies_.push_back(std::make_unique<UserBehaviorEmbedding>());
        strategies_.push_back(std::make_unique<ItemFeatureEmbedding>());
    }

public:
    static EmbeddingManager& instance() {
        static EmbeddingManager mgr;
        return mgr;
    }

    Embedding getUserEmbedding(const User& user) {
        auto cached = cache_->getUser(user.id);
        if (cached) return *cached;
        auto emb = strategies_[0]->generate(std::make_any<const User&>(user));
        cache_->setUser(user.id, emb);
        return emb;
    }

    Embedding getItemEmbedding(const Item& item) {
        auto cached = cache_->getItem(item.id);
        if (cached) return *cached;
        auto emb = strategies_[1]->generate(std::make_any<const Item&>(item));
        cache_->setItem(item.id, emb);
        return emb;
    }

    void refreshEmbeddings(const std::vector<std::string>& userIds) {
        for (const auto& uid : userIds) {
            cache_->invalidateUser(uid);
        }
    }

    void registerStrategy(std::unique_ptr<EmbeddingStrategy> s) {
        std::lock_guard<std::mutex> lock(mtx_);
        strategies_.push_back(std::move(s));
    }
};

// ---------------------------------------------------------------------------
// ANNStrategy interface and implementations
// ---------------------------------------------------------------------------
class ANNStrategy {
public:
    virtual ~ANNStrategy() = default;
    virtual std::vector<Item> search(const Embedding& query, int topK) = 0;
};

class HNSWStrategy : public ANNStrategy {
    std::vector<Item> items_;
public:
    void setItems(const std::vector<Item>& items) { items_ = items; }
    std::vector<Item> search(const Embedding& query, int topK) override {
        std::vector<std::pair<float, Item>> scored;
        for (const auto& item : items_) {
            float dot = 0;
            for (size_t i = 0; i < query.size() && i < item.embedding.size(); ++i)
                dot += query[i] * item.embedding[i];
            scored.emplace_back(dot, item);
        }
        std::partial_sort(scored.begin(), scored.begin() + std::min(topK, (int)scored.size()), scored.end(),
            [](auto& a, auto& b) { return a.first > b.first; });
        std::vector<Item> result;
        for (int i = 0; i < topK && i < (int)scored.size(); ++i)
            result.push_back(scored[i].second);
        return result;
    }
};

class IVFStrategy : public ANNStrategy {
    std::vector<Item> items_;
public:
    void setItems(const std::vector<Item>& items) { items_ = items; }
    std::vector<Item> search(const Embedding& query, int topK) override {
        std::vector<Item> candidates;
        float pivot = query.empty() ? 0 : query[0];
        for (const auto& item : items_) {
            float itemPivot = item.embedding.empty() ? 0 : item.embedding[0];
            if ((pivot >= 0 && itemPivot >= 0) || (pivot < 0 && itemPivot < 0))
                candidates.push_back(item);
        }
        HNSWStrategy hnsw;
        hnsw.setItems(candidates);
        return hnsw.search(query, topK);
    }
};

// ---------------------------------------------------------------------------
// RecommendationAlgorithm — Strategy interface
// ---------------------------------------------------------------------------
class RecommendationAlgorithm {
public:
    virtual ~RecommendationAlgorithm() = default;
    virtual std::vector<Recommendation> recommend(const User& user, const std::vector<Item>& candidates) = 0;
};

class CollaborativeFiltering : public RecommendationAlgorithm {
public:
    std::vector<Recommendation> recommend(const User& user, const std::vector<Item>& candidates) override {
        std::vector<Recommendation> recs;
        const auto& uEmb = user.embedding;
        for (const auto& item : candidates) {
            float sim = 0;
            for (size_t i = 0; i < uEmb.size() && i < item.embedding.size(); ++i)
                sim += uEmb[i] * item.embedding[i];
            recs.push_back({item.id, sim, "collaborative", {"Users similar to you liked this"}});
        }
        std::sort(recs.begin(), recs.end(), [](auto& a, auto& b) { return a.score > b.score; });
        return recs;
    }
};

class ContentBased : public RecommendationAlgorithm {
public:
    std::vector<Recommendation> recommend(const User& user, const std::vector<Item>& candidates) override {
        std::vector<Recommendation> recs;
        auto features = FeatureStore::instance().getUserFeatures(user.id);
        for (const auto& item : candidates) {
            float score = 0;
            auto itemFeat = FeatureStore::instance().getItemFeatures(item.id);
            if (itemFeat) {
                score = (itemFeat->category == features["preferred_category"]) ? 0.8f : 0.2f;
            }
            recs.push_back({item.id, score, "content-based", {"Matches your preferences"}});
        }
        std::sort(recs.begin(), recs.end(), [](auto& a, auto& b) { return a.score > b.score; });
        return recs;
    }
};

class LLMEnhanced : public RecommendationAlgorithm {
public:
    std::vector<Recommendation> recommend(const User& user, const std::vector<Item>& candidates) override {
        std::vector<Recommendation> recs;
        std::mt19937 rng(std::hash<std::string>{}(user.id));
        for (const auto& item : candidates) {
            float score = std::uniform_real_distribution<float>(0.5f, 1.0f)(rng);
            recs.push_back({item.id, score, "llm-enhanced", {"LLM judged this relevant"}});
        }
        std::sort(recs.begin(), recs.end(), [](auto& a, auto& b) { return a.score > b.score; });
        return recs;
    }
};

class HybridRecommender : public RecommendationAlgorithm {
    std::vector<std::unique_ptr<RecommendationAlgorithm>> algorithms_;
    std::vector<float> weights_;
public:
    HybridRecommender() {
        algorithms_.push_back(std::make_unique<CollaborativeFiltering>());
        algorithms_.push_back(std::make_unique<ContentBased>());
        weights_ = {0.6f, 0.4f};
    }

    std::vector<Recommendation> recommend(const User& user, const std::vector<Item>& candidates) override {
        std::unordered_map<std::string, float> fused;
        std::unordered_map<std::string, std::vector<std::string>> explanations;
        float totalW = 0;
        for (size_t i = 0; i < algorithms_.size(); ++i) {
            auto recs = algorithms_[i]->recommend(user, candidates);
            for (const auto& r : recs) {
                fused[r.itemId] += r.score * weights_[i];
                explanations[r.itemId].push_back(r.source);
            }
            totalW += weights_[i];
        }
        if (totalW > 0) {
            for (auto& [k, v] : fused) v /= totalW;
        }
        std::vector<Recommendation> result;
        for (const auto& [id, score] : fused) {
            result.push_back({id, score, "hybrid", explanations[id]});
        }
        std::sort(result.begin(), result.end(), [](auto& a, auto& b) { return a.score > b.score; });
        return result;
    }

    void setWeights(const std::vector<float>& w) { weights_ = w; }
};

// ---------------------------------------------------------------------------
// RecommendationDecorator
// ---------------------------------------------------------------------------
class RecommendationDecorator {
public:
    virtual ~RecommendationDecorator() = default;
    virtual std::vector<Recommendation> decorate(std::vector<Recommendation> recs) = 0;
};

class DiversificationDecorator : public RecommendationDecorator {
    float lambda_;
public:
    explicit DiversificationDecorator(float lambda = 0.3f) : lambda_(lambda) {}
    std::vector<Recommendation> decorate(std::vector<Recommendation> recs) override {
        std::unordered_set<std::string> seenCategories;
        std::vector<Recommendation> result;
        for (auto& r : recs) {
            auto itemFeat = FeatureStore::instance().getItemFeatures(r.itemId);
            std::string cat = itemFeat ? itemFeat->category : "unknown";
            float penalty = seenCategories.count(cat) ? lambda_ : 0.0f;
            r.score *= (1.0f - penalty);
            result.push_back(r);
            seenCategories.insert(cat);
        }
        std::sort(result.begin(), result.end(), [](auto& a, auto& b) { return a.score > b.score; });
        return result;
    }
};

class NoveltyBoostingDecorator : public RecommendationDecorator {
    float boost_;
public:
    explicit NoveltyBoostingDecorator(float boost = 0.15f) : boost_(boost) {}
    std::vector<Recommendation> decorate(std::vector<Recommendation> recs) override {
        for (auto& r : recs) {
            auto feat = FeatureStore::instance().getItemFeatures(r.itemId);
            if (feat && feat->tags.size() < 3) {
                r.score *= (1.0f + boost_);
                r.explanations.push_back("Novel item — you might discover something new");
            }
        }
        return recs;
    }
};

class RecencyBiasDecorator : public RecommendationDecorator {
    float factor_;
public:
    explicit RecencyBiasDecorator(float factor = 0.1f) : factor_(factor) {}
    std::vector<Recommendation> decorate(std::vector<Recommendation> recs) override {
        auto now = std::chrono::system_clock::now().time_since_epoch().count();
        for (auto& r : recs) {
            auto feat = FeatureStore::instance().getItemFeatures(r.itemId);
            if (feat) {
                float bias = 1.0f + factor_ * std::exp(-0.01f * (now % 1000000) / 1000000.0f);
                r.score *= bias;
            }
        }
        return recs;
    }
};

// ---------------------------------------------------------------------------
// RecommendationPipeline — Template Method
// ---------------------------------------------------------------------------
class RecommendationPipeline {
protected:
    std::unique_ptr<RecommendationAlgorithm> algorithm_;
    std::unique_ptr<ANNStrategy> ann_;
    std::vector<std::unique_ptr<RecommendationDecorator>> decorators_;

    virtual User fetchUser(const std::string& userId) {
        User u;
        u.id = userId;
        u.embedding = EmbeddingManager::instance().getUserEmbedding(u);
        return u;
    }

    virtual std::vector<Item> retrieveCandidates(const User& user, int topK) {
        return ann_->search(user.embedding, topK);
    }

    virtual std::vector<Item> filterCandidates(std::vector<Item> items, const User& user) {
        std::vector<Item> filtered;
        for (auto& item : items) {
            if (item.id != user.id) filtered.push_back(item);
        }
        return filtered;
    }

    virtual std::vector<Recommendation> rankItems(const User& user, const std::vector<Item>& candidates) {
        return algorithm_->recommend(user, candidates);
    }

    virtual std::vector<Recommendation> diversify(std::vector<Recommendation> recs) {
        for (auto& d : decorators_) {
            recs = d->decorate(std::move(recs));
        }
        return recs;
    }

    virtual std::vector<Recommendation> explain(std::vector<Recommendation> recs) {
        for (auto& r : recs) {
            if (r.explanations.empty()) {
                r.explanations.push_back("Recommended for you");
            }
        }
        return recs;
    }

public:
    RecommendationPipeline(std::unique_ptr<RecommendationAlgorithm> algo,
                           std::unique_ptr<ANNStrategy> ann)
        : algorithm_(std::move(algo)), ann_(std::move(ann)) {
        decorators_.push_back(std::make_unique<DiversificationDecorator>());
        decorators_.push_back(std::make_unique<NoveltyBoostingDecorator>());
        decorators_.push_back(std::make_unique<RecencyBiasDecorator>());
    }

    std::vector<Recommendation> execute(const std::string& userId) {
        auto user = fetchUser(userId);
        auto candidates = retrieveCandidates(user, 100);
        auto filtered = filterCandidates(std::move(candidates), user);
        auto ranked = rankItems(user, filtered);
        auto diversified = diversify(std::move(ranked));
        return explain(std::move(diversified));
    }
};

// ---------------------------------------------------------------------------
// FeedbackObserver — Observer pattern
// ---------------------------------------------------------------------------
class FeedbackObserver {
public:
    virtual ~FeedbackObserver() = default;
    virtual void onEvent(const BehaviorEvent& event) = 0;
};

class FeedbackLoop : public FeedbackObserver {
    std::vector<BehaviorEvent> buffer_;
    std::mutex mtx_;
    int batchSize_;

    void processBatch() {
        std::unordered_set<std::string> dirtyUsers;
        for (const auto& ev : buffer_) {
            dirtyUsers.insert(ev.userId);
        }
        std::vector<std::string> users(dirtyUsers.begin(), dirtyUsers.end());
        EmbeddingManager::instance().refreshEmbeddings(users);
        buffer_.clear();
    }

public:
    explicit FeedbackLoop(int batchSize = 10) : batchSize_(batchSize) {}

    void onEvent(const BehaviorEvent& event) override {
        std::lock_guard<std::mutex> lock(mtx_);
        buffer_.push_back(event);
        if ((int)buffer_.size() >= batchSize_) {
            processBatch();
        }
    }

    void forceFlush() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (!buffer_.empty()) processBatch();
    }
};

// ---------------------------------------------------------------------------
// RecommendService — Facade
// ---------------------------------------------------------------------------
class RecommendService {
    std::unique_ptr<RecommendationPipeline> pipeline_;
    std::unique_ptr<RecommendationPipeline> coldStartPipeline_;
    std::vector<std::unique_ptr<FeedbackObserver>> observers_;

public:
    RecommendService(std::unique_ptr<RecommendationPipeline> pipeline,
                     std::unique_ptr<RecommendationPipeline> coldStart)
        : pipeline_(std::move(pipeline)), coldStartPipeline_(std::move(coldStart)) {
        observers_.push_back(std::make_unique<FeedbackLoop>());
    }

    std::vector<Recommendation> recommend(const std::string& userId) {
        auto features = FeatureStore::instance().getUserFeatures(userId);
        if (features.empty()) {
            return coldStartPipeline_->execute(userId);
        }
        return pipeline_->execute(userId);
    }

    std::vector<Recommendation> coldStartRecommend() {
        return coldStartPipeline_->execute("__cold__");
    }

    void trackEvent(const BehaviorEvent& event) {
        for (auto& obs : observers_) {
            obs->onEvent(event);
        }
    }
};

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
int main() {
    auto& store = FeatureStore::instance();
    store.setUserFeatures("user1", {{"preferred_category", "electronics"}, {"tier", "premium"}});
    store.setItemFeatures("item1", ItemFeature{"Laptop", "High-end laptop", "electronics", {"tech", "laptop"}});
    store.setItemFeatures("item2", ItemFeature{"Shirt", "Cotton shirt", "apparel", {"fashion"}});

    EmbeddingManager::instance();

    std::vector<Item> catalog;
    Item i1; i1.id = "item1"; i1.embedding = Embedding(128, 0.5f); catalog.push_back(i1);
    Item i2; i2.id = "item2"; i2.embedding = Embedding(128, -0.3f); catalog.push_back(i2);

    auto hnsw = std::make_unique<HNSWStrategy>();
    hnsw->setItems(catalog);

    auto pipeline = std::make_unique<RecommendationPipeline>(
        std::make_unique<HybridRecommender>(), std::move(hnsw));

    RecommendService service(std::move(pipeline),
        std::make_unique<RecommendationPipeline>(std::make_unique<ContentBased>(),
            std::make_unique<IVFStrategy>()));

    User u1; u1.id = "user1"; u1.embedding = Embedding(128, 0.4f);
    u1.behaviorHistory.push_back({"user1", "item1", EventType::CLICK, 1000, 1.0f});
    auto emb = EmbeddingManager::instance().getUserEmbedding(u1);

    auto recs = service.recommend("user1");
    for (const auto& r : recs) {
        std::cout << "Item: " << r.itemId << " Score: " << r.score
                  << " Source: " << r.source << "\n";
    }

    service.trackEvent({"user1", "item2", EventType::CLICK, 2000, 1.5f});

    return 0;
}
```

### JavaScript Implementation (ES6+)

```javascript
// ---------------------------------------------------------------------------
// EmbeddingCache — Flyweight
// ---------------------------------------------------------------------------
class EmbeddingCache {
    constructor(maxSize = 10000) {
        this.userCache = new Map();
        this.itemCache = new Map();
        this.userAccessOrder = [];
        this.itemAccessOrder = [];
        this.maxSize = maxSize;
    }

    _touch(map, order, id) {
        const idx = order.indexOf(id);
        if (idx >= 0) order.splice(idx, 1);
        order.unshift(id);
        if (order.length > this.maxSize) {
            const evicted = order.pop();
            map.delete(evicted);
        }
    }

    getUser(id) {
        return this.userCache.get(id) ?? null;
    }

    setUser(id, embedding) {
        this.userCache.set(id, embedding);
        this._touch(this.userCache, this.userAccessOrder, id);
    }

    getItem(id) {
        return this.itemCache.get(id) ?? null;
    }

    setItem(id, embedding) {
        this.itemCache.set(id, embedding);
        this._touch(this.itemCache, this.itemAccessOrder, id);
    }

    invalidateUser(id) {
        this.userCache.delete(id);
    }
}

// ---------------------------------------------------------------------------
// FeatureStore — Singleton
// ---------------------------------------------------------------------------
class FeatureStore {
    constructor() {
        this.userFeatures = new Map();
        this.itemFeatures = new Map();
    }

    static getInstance() {
        if (!FeatureStore._instance) FeatureStore._instance = new FeatureStore();
        return FeatureStore._instance;
    }

    setUserFeatures(uid, features) {
        this.userFeatures.set(uid, features);
    }

    getUserFeatures(uid) {
        return this.userFeatures.get(uid) ?? {};
    }

    setItemFeatures(iid, features) {
        this.itemFeatures.set(iid, features);
    }

    getItemFeatures(iid) {
        return this.itemFeatures.get(iid) ?? null;
    }
}

// ---------------------------------------------------------------------------
// EmbeddingStrategy — Strategy pattern
// ---------------------------------------------------------------------------
class EmbeddingStrategy {
    generate(source) { throw new Error('Not implemented'); }
}

class UserBehaviorEmbedding extends EmbeddingStrategy {
    constructor(dim = 128) { super(); this.dim = dim; }
    generate(user) {
        const emb = new Array(this.dim).fill(0);
        if (!user.behaviorHistory || user.behaviorHistory.length === 0) {
            let hash = 0;
            for (const ch of user.id) hash = ((hash << 5) - hash) + ch.charCodeAt(0);
            const rng = () => { hash = (hash * 1103515245 + 12345) & 0x7fffffff; return hash / 0x7fffffff; };
            return emb.map(() => (rng() - 0.5) * 0.02);
        }
        const now = Date.now();
        let totalWeight = 0;
        for (const ev of user.behaviorHistory) {
            const recency = Math.exp(-0.001 * (now - ev.timestamp) / 1000);
            const w = ev.weight * recency;
            totalWeight += w;
            for (let i = 0; i < this.dim; i++) {
                emb[i] += w * Math.sin(ev.timestamp * 0.001 + i * 0.1);
            }
        }
        if (totalWeight > 0) {
            for (let i = 0; i < this.dim; i++) emb[i] /= totalWeight;
        }
        return emb;
    }
}

class ItemFeatureEmbedding extends EmbeddingStrategy {
    constructor(dim = 128) { super(); this.dim = dim; }
    generate(item) {
        const emb = new Array(this.dim).fill(0);
        let h = 0;
        for (const ch of (item.features?.category ?? '')) h = ((h << 5) - h) + ch.charCodeAt(0);
        for (let i = 0; i < this.dim; i++) {
            emb[i] = Math.sin(h * 0.01 + i * 0.5) * 0.5 +
                     Math.cos((item.features?.title?.length ?? 0) * 0.1 + i * 0.3) * 0.5;
        }
        return emb;
    }
}

// ---------------------------------------------------------------------------
// EmbeddingManager — Singleton
// ---------------------------------------------------------------------------
class EmbeddingManager {
    constructor() {
        this.cache = new EmbeddingCache();
        this.strategies = [new UserBehaviorEmbedding(), new ItemFeatureEmbedding()];
    }

    static getInstance() {
        if (!EmbeddingManager._instance) EmbeddingManager._instance = new EmbeddingManager();
        return EmbeddingManager._instance;
    }

    getUserEmbedding(user) {
        const cached = this.cache.getUser(user.id);
        if (cached) return cached;
        const emb = this.strategies[0].generate(user);
        this.cache.setUser(user.id, emb);
        return emb;
    }

    getItemEmbedding(item) {
        const cached = this.cache.getItem(item.id);
        if (cached) return cached;
        const emb = this.strategies[1].generate(item);
        this.cache.setItem(item.id, emb);
        return emb;
    }

    refreshEmbeddings(userIds) {
        for (const uid of userIds) this.cache.invalidateUser(uid);
    }
}

// ---------------------------------------------------------------------------
// ANNStrategy — Strategy pattern
// ---------------------------------------------------------------------------
class ANNStrategy {
    search(query, topK) { throw new Error('Not implemented'); }
}

class HNSWStrategy extends ANNStrategy {
    constructor(items = []) { super(); this.items = items; }
    search(query, topK) {
        const scored = this.items.map(item => {
            let dot = 0;
            for (let i = 0; i < Math.min(query.length, item.embedding.length); i++)
                dot += query[i] * item.embedding[i];
            return { score: dot, item };
        });
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.item);
    }
}

class IVFStrategy extends ANNStrategy {
    constructor(items = []) { super(); this.items = items; }
    search(query, topK) {
        const pivot = query[0] ?? 0;
        const candidates = this.items.filter(item => {
            const ip = item.embedding[0] ?? 0;
            return (pivot >= 0 && ip >= 0) || (pivot < 0 && ip < 0);
        });
        const hnsw = new HNSWStrategy(candidates);
        return hnsw.search(query, topK);
    }
}

// ---------------------------------------------------------------------------
// RecommendationAlgorithm — Strategy pattern
// ---------------------------------------------------------------------------
class RecommendationAlgorithm {
    recommend(user, candidates) { throw new Error('Not implemented'); }
}

class CollaborativeFiltering extends RecommendationAlgorithm {
    recommend(user, candidates) {
        const recs = candidates.map(item => {
            let sim = 0;
            for (let i = 0; i < Math.min(user.embedding.length, item.embedding.length); i++)
                sim += user.embedding[i] * item.embedding[i];
            return { itemId: item.id, score: sim, source: 'collaborative', explanations: ['Users similar to you liked this'] };
        });
        recs.sort((a, b) => b.score - a.score);
        return recs;
    }
}

class ContentBased extends RecommendationAlgorithm {
    recommend(user, candidates) {
        const features = FeatureStore.getInstance().getUserFeatures(user.id);
        const preferred = features.preferred_category ?? '';
        const recs = candidates.map(item => {
            const itemFeat = FeatureStore.getInstance().getItemFeatures(item.id);
            const score = itemFeat && itemFeat.category === preferred ? 0.8 : 0.2;
            return { itemId: item.id, score, source: 'content-based', explanations: ['Matches your preferences'] };
        });
        recs.sort((a, b) => b.score - a.score);
        return recs;
    }
}

class LLMEnhanced extends RecommendationAlgorithm {
    recommend(user, candidates) {
        let hash = 0;
        for (const ch of user.id) hash = ((hash << 5) - hash) + ch.charCodeAt(0);
        const rng = () => { hash = (hash * 1103515245 + 12345) & 0x7fffffff; return hash / 0x7fffffff; };
        const recs = candidates.map(item => ({
            itemId: item.id,
            score: 0.5 + rng() * 0.5,
            source: 'llm-enhanced',
            explanations: ['LLM judged this relevant']
        }));
        recs.sort((a, b) => b.score - a.score);
        return recs;
    }
}

class HybridRecommender extends RecommendationAlgorithm {
    constructor() {
        super();
        this.algorithms = [new CollaborativeFiltering(), new ContentBased()];
        this.weights = [0.6, 0.4];
    }

    recommend(user, candidates) {
        const fused = new Map();
        const explanations = new Map();
        let totalW = 0;
        for (let i = 0; i < this.algorithms.length; i++) {
            const recs = this.algorithms[i].recommend(user, candidates);
            for (const r of recs) {
                fused.set(r.itemId, (fused.get(r.itemId) ?? 0) + r.score * this.weights[i]);
                if (!explanations.has(r.itemId)) explanations.set(r.itemId, []);
                explanations.get(r.itemId).push(r.source);
            }
            totalW += this.weights[i];
        }
        if (totalW > 0) {
            for (const [id, score] of fused) fused.set(id, score / totalW);
        }
        const result = [];
        for (const [itemId, score] of fused) {
            result.push({ itemId, score, source: 'hybrid', explanations: explanations.get(itemId) ?? [] });
        }
        result.sort((a, b) => b.score - a.score);
        return result;
    }
}

// ---------------------------------------------------------------------------
// RecommendationDecorator — Decorator pattern
// ---------------------------------------------------------------------------
class RecommendationDecorator {
    decorate(recs) { throw new Error('Not implemented'); }
}

class DiversificationDecorator extends RecommendationDecorator {
    constructor(lambda = 0.3) { super(); this.lambda = lambda; }
    decorate(recs) {
        const seenCategories = new Set();
        const result = recs.map(r => {
            const itemFeat = FeatureStore.getInstance().getItemFeatures(r.itemId);
            const cat = itemFeat?.category ?? 'unknown';
            const penalty = seenCategories.has(cat) ? this.lambda : 0;
            seenCategories.add(cat);
            return { ...r, score: r.score * (1 - penalty) };
        });
        result.sort((a, b) => b.score - a.score);
        return result;
    }
}

class NoveltyBoostingDecorator extends RecommendationDecorator {
    constructor(boost = 0.15) { super(); this.boost = boost; }
    decorate(recs) {
        return recs.map(r => {
            const feat = FeatureStore.getInstance().getItemFeatures(r.itemId);
            if (feat && (feat.tags?.length ?? 0) < 3) {
                const explanations = [...r.explanations, 'Novel item — you might discover something new'];
                return { ...r, score: r.score * (1 + this.boost), explanations };
            }
            return r;
        });
    }
}

class RecencyBiasDecorator extends RecommendationDecorator {
    constructor(factor = 0.1) { super(); this.factor = factor; }
    decorate(recs) {
        const now = Date.now();
        return recs.map(r => {
            const bias = 1 + this.factor * Math.exp(-0.01 * ((now % 1000000) / 1000000));
            return { ...r, score: r.score * bias };
        });
    }
}

// ---------------------------------------------------------------------------
// RecommendationPipeline — Template Method
// ---------------------------------------------------------------------------
class RecommendationPipeline {
    constructor(algorithm, annStrategy) {
        this.algorithm = algorithm;
        this.ann = annStrategy;
        this.decorators = [new DiversificationDecorator(), new NoveltyBoostingDecorator(), new RecencyBiasDecorator()];
    }

    fetchUser(userId) {
        const user = { id: userId, behaviorHistory: [], embedding: null };
        user.embedding = EmbeddingManager.getInstance().getUserEmbedding(user);
        return user;
    }

    retrieveCandidates(user, topK = 100) {
        return this.ann.search(user.embedding, topK);
    }

    filterCandidates(items, user) {
        return items.filter(item => item.id !== user.id);
    }

    rankItems(user, candidates) {
        return this.algorithm.recommend(user, candidates);
    }

    diversify(recs) {
        for (const decorator of this.decorators) {
            recs = decorator.decorate(recs);
        }
        return recs;
    }

    explain(recs) {
        return recs.map(r => ({
            ...r,
            explanations: r.explanations.length > 0 ? r.explanations : ['Recommended for you']
        }));
    }

    execute(userId) {
        const user = this.fetchUser(userId);
        const candidates = this.retrieveCandidates(user);
        const filtered = this.filterCandidates(candidates, user);
        const ranked = this.rankItems(user, filtered);
        const diversified = this.diversify(ranked);
        return this.explain(diversified);
    }
}

// ---------------------------------------------------------------------------
// FeedbackLoop — Observer
// ---------------------------------------------------------------------------
class FeedbackObserver {
    onEvent(event) { throw new Error('Not implemented'); }
}

class FeedbackLoop extends FeedbackObserver {
    constructor(batchSize = 10) {
        super();
        this.buffer = [];
        this.batchSize = batchSize;
    }

    onEvent(event) {
        this.buffer.push(event);
        if (this.buffer.length >= this.batchSize) this.processBatch();
    }

    processBatch() {
        const dirtyUsers = new Set(this.buffer.map(ev => ev.userId));
        EmbeddingManager.getInstance().refreshEmbeddings([...dirtyUsers]);
        this.buffer = [];
    }

    forceFlush() {
        if (this.buffer.length > 0) this.processBatch();
    }
}

// ---------------------------------------------------------------------------
// RecommendService — Facade
// ---------------------------------------------------------------------------
class RecommendService {
    constructor(pipeline, coldStartPipeline) {
        this.pipeline = pipeline;
        this.coldStartPipeline = coldStartPipeline;
        this.observers = [new FeedbackLoop()];
    }

    recommend(userId) {
        const features = FeatureStore.getInstance().getUserFeatures(userId);
        if (Object.keys(features).length === 0) {
            return this.coldStartPipeline.execute(userId);
        }
        return this.pipeline.execute(userId);
    }

    coldStartRecommend() {
        return this.coldStartPipeline.execute('__cold__');
    }

    trackEvent(event) {
        for (const obs of this.observers) obs.onEvent(event);
    }
}

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
const store = FeatureStore.getInstance();
store.setUserFeatures('user1', { preferred_category: 'electronics', tier: 'premium' });
store.setItemFeatures('item1', { title: 'Laptop', description: 'High-end laptop', category: 'electronics', tags: ['tech', 'laptop'] });
store.setItemFeatures('item2', { title: 'Shirt', description: 'Cotton shirt', category: 'apparel', tags: ['fashion'] });

const catalog = [
    { id: 'item1', embedding: new Array(128).fill(0.5), features: store.getItemFeatures('item1') },
    { id: 'item2', embedding: new Array(128).fill(-0.3), features: store.getItemFeatures('item2') }
];

const ann = new HNSWStrategy(catalog);
const pipeline = new RecommendationPipeline(new HybridRecommender(), ann);
const coldStartPipeline = new RecommendationPipeline(new ContentBased(), new IVFStrategy(catalog));
const service = new RecommendService(pipeline, coldStartPipeline);

const user = { id: 'user1', behaviorHistory: [{ userId: 'user1', itemId: 'item1', type: 'CLICK', timestamp: Date.now(), weight: 1.0 }] };
EmbeddingManager.getInstance().getUserEmbedding(user);

const recs = service.recommend('user1');
console.log('Recommendations:', JSON.stringify(recs, null, 2));

service.trackEvent({ userId: 'user1', itemId: 'item2', type: 'CLICK', timestamp: Date.now(), weight: 1.5 });
```

### TypeScript Implementation

```typescript
// ---------------------------------------------------------------------------
// Type Aliases & Enums
// ---------------------------------------------------------------------------
type Embedding = number[];
type FeatureMap = Record<string, string>;

enum EventType { CLICK = 'CLICK', PURCHASE = 'PURCHASE', SKIP = 'SKIP', DWELL = 'DWELL' }

// ---------------------------------------------------------------------------
// Core Entities
// ---------------------------------------------------------------------------
interface ItemFeature {
    title: string;
    description: string;
    category: string;
    tags: string[];
}

interface BehaviorEvent {
    userId: string;
    itemId: string;
    type: EventType;
    timestamp: number;
    weight: number;
}

interface User {
    id: string;
    embedding: Embedding;
    behaviorHistory: BehaviorEvent[];
    cohort?: string;
}

interface Item {
    id: string;
    embedding: Embedding;
    features: ItemFeature;
    metadata?: Record<string, string>;
}

interface Recommendation {
    itemId: string;
    score: number;
    source: string;
    explanations: string[];
}

// ---------------------------------------------------------------------------
// EmbeddingCache — Flyweight
// ---------------------------------------------------------------------------
class EmbeddingCache {
    private userCache = new Map<string, Embedding>();
    private itemCache = new Map<string, Embedding>();
    private userAccessOrder: string[] = [];
    private itemAccessOrder: string[] = [];

    constructor(private maxSize: number = 10000) {}

    private touch(map: Map<string, Embedding>, order: string[], id: string): void {
        const idx = order.indexOf(id);
        if (idx >= 0) order.splice(idx, 1);
        order.unshift(id);
        if (order.length > this.maxSize) {
            const evicted = order.pop()!;
            map.delete(evicted);
        }
    }

    getUser(id: string): Embedding | null {
        return this.userCache.get(id) ?? null;
    }

    setUser(id: string, embedding: Embedding): void {
        this.userCache.set(id, embedding);
        this.touch(this.userCache, this.userAccessOrder, id);
    }

    getItem(id: string): Embedding | null {
        return this.itemCache.get(id) ?? null;
    }

    setItem(id: string, embedding: Embedding): void {
        this.itemCache.set(id, embedding);
        this.touch(this.itemCache, this.itemAccessOrder, id);
    }

    invalidateUser(id: string): void {
        this.userCache.delete(id);
    }

    invalidateItem(id: string): void {
        this.itemCache.delete(id);
    }
}

// ---------------------------------------------------------------------------
// FeatureStore — Singleton
// ---------------------------------------------------------------------------
class FeatureStore {
    private static _instance: FeatureStore;
    private userFeatures = new Map<string, FeatureMap>();
    private itemFeatures = new Map<string, ItemFeature>();

    private constructor() {}

    static getInstance(): FeatureStore {
        if (!FeatureStore._instance) FeatureStore._instance = new FeatureStore();
        return FeatureStore._instance;
    }

    setUserFeatures(uid: string, features: FeatureMap): void {
        this.userFeatures.set(uid, features);
    }

    getUserFeatures(uid: string): FeatureMap {
        return this.userFeatures.get(uid) ?? {};
    }

    setItemFeatures(iid: string, features: ItemFeature): void {
        this.itemFeatures.set(iid, features);
    }

    getItemFeatures(iid: string): ItemFeature | null {
        return this.itemFeatures.get(iid) ?? null;
    }
}

// ---------------------------------------------------------------------------
// EmbeddingStrategy — Strategy pattern
// ---------------------------------------------------------------------------
interface EmbeddingStrategy {
    generate(source: User | Item): Embedding;
}

class UserBehaviorEmbedding implements EmbeddingStrategy {
    constructor(private dim: number = 128) {}

    generate(source: User | Item): Embedding {
        const user = source as User;
        const emb = new Array(this.dim).fill(0);
        if (user.behaviorHistory.length === 0) {
            let hash = 0;
            for (const ch of user.id) hash = ((hash << 5) - hash) + ch.charCodeAt(0);
            const rng = (): number => {
                hash = (hash * 1103515245 + 12345) & 0x7fffffff;
                return hash / 0x7fffffff;
            };
            return emb.map(() => (rng() - 0.5) * 0.02);
        }
        const now = Date.now();
        let totalWeight = 0;
        for (const ev of user.behaviorHistory) {
            const recency = Math.exp(-0.001 * (now - ev.timestamp) / 1000);
            const w = ev.weight * recency;
            totalWeight += w;
            for (let i = 0; i < this.dim; i++) {
                emb[i] += w * Math.sin(ev.timestamp * 0.001 + i * 0.1);
            }
        }
        if (totalWeight > 0) {
            for (let i = 0; i < this.dim; i++) emb[i] /= totalWeight;
        }
        return emb;
    }
}

class ItemFeatureEmbedding implements EmbeddingStrategy {
    constructor(private dim: number = 128) {}

    generate(source: User | Item): Embedding {
        const item = source as Item;
        const emb = new Array(this.dim).fill(0);
        let h = 0;
        for (const ch of item.features.category) h = ((h << 5) - h) + ch.charCodeAt(0);
        for (let i = 0; i < this.dim; i++) {
            emb[i] = Math.sin(h * 0.01 + i * 0.5) * 0.5 +
                     Math.cos(item.features.title.length * 0.1 + i * 0.3) * 0.5;
        }
        return emb;
    }
}

// ---------------------------------------------------------------------------
// EmbeddingManager — Singleton
// ---------------------------------------------------------------------------
class EmbeddingManager {
    private static _instance: EmbeddingManager;
    private cache = new EmbeddingCache();
    private strategies: EmbeddingStrategy[] = [new UserBehaviorEmbedding(), new ItemFeatureEmbedding()];

    private constructor() {}

    static getInstance(): EmbeddingManager {
        if (!EmbeddingManager._instance) EmbeddingManager._instance = new EmbeddingManager();
        return EmbeddingManager._instance;
    }

    getUserEmbedding(user: User): Embedding {
        const cached = this.cache.getUser(user.id);
        if (cached) return cached;
        const emb = this.strategies[0].generate(user);
        this.cache.setUser(user.id, emb);
        return emb;
    }

    getItemEmbedding(item: Item): Embedding {
        const cached = this.cache.getItem(item.id);
        if (cached) return cached;
        const emb = this.strategies[1].generate(item);
        this.cache.setItem(item.id, emb);
        return emb;
    }

    refreshEmbeddings(userIds: string[]): void {
        for (const uid of userIds) this.cache.invalidateUser(uid);
    }

    registerStrategy(strategy: EmbeddingStrategy): void {
        this.strategies.push(strategy);
    }
}

// ---------------------------------------------------------------------------
// ANNStrategy — Strategy pattern
// ---------------------------------------------------------------------------
interface ANNStrategy {
    search(query: Embedding, topK: number): Item[];
}

class HNSWStrategy implements ANNStrategy {
    constructor(private items: Item[] = []) {}

    search(query: Embedding, topK: number): Item[] {
        const scored = this.items.map(item => {
            let dot = 0;
            const len = Math.min(query.length, item.embedding.length);
            for (let i = 0; i < len; i++) dot += query[i] * item.embedding[i];
            return { score: dot, item };
        });
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.item);
    }
}

class IVFStrategy implements ANNStrategy {
    constructor(private items: Item[] = []) {}

    search(query: Embedding, topK: number): Item[] {
        const pivot = query[0] ?? 0;
        const candidates = this.items.filter(item => {
            const ip = item.embedding[0] ?? 0;
            return (pivot >= 0 && ip >= 0) || (pivot < 0 && ip < 0);
        });
        return new HNSWStrategy(candidates).search(query, topK);
    }
}

// ---------------------------------------------------------------------------
// RecommendationAlgorithm — Strategy pattern
// ---------------------------------------------------------------------------
interface RecommendationAlgorithm {
    recommend(user: User, candidates: Item[]): Recommendation[];
}

class CollaborativeFiltering implements RecommendationAlgorithm {
    recommend(user: User, candidates: Item[]): Recommendation[] {
        const recs = candidates.map(item => {
            let sim = 0;
            const len = Math.min(user.embedding.length, item.embedding.length);
            for (let i = 0; i < len; i++) sim += user.embedding[i] * item.embedding[i];
            return { itemId: item.id, score: sim, source: 'collaborative', explanations: ['Users similar to you liked this'] };
        });
        return recs.sort((a, b) => b.score - a.score);
    }
}

class ContentBased implements RecommendationAlgorithm {
    recommend(user: User, candidates: Item[]): Recommendation[] {
        const features = FeatureStore.getInstance().getUserFeatures(user.id);
        const preferred = features.preferred_category ?? '';
        const recs = candidates.map(item => {
            const itemFeat = FeatureStore.getInstance().getItemFeatures(item.id);
            const score = itemFeat && itemFeat.category === preferred ? 0.8 : 0.2;
            return { itemId: item.id, score, source: 'content-based', explanations: ['Matches your preferences'] };
        });
        return recs.sort((a, b) => b.score - a.score);
    }
}

class LLMEnhanced implements RecommendationAlgorithm {
    recommend(user: User, candidates: Item[]): Recommendation[] {
        let hash = 0;
        for (const ch of user.id) hash = ((hash << 5) - hash) + ch.charCodeAt(0);
        const rng = (): number => {
            hash = (hash * 1103515245 + 12345) & 0x7fffffff;
            return hash / 0x7fffffff;
        };
        const recs = candidates.map(item => ({
            itemId: item.id,
            score: 0.5 + rng() * 0.5,
            source: 'llm-enhanced',
            explanations: ['LLM judged this relevant']
        }));
        return recs.sort((a, b) => b.score - a.score);
    }
}

class HybridRecommender implements RecommendationAlgorithm {
    private algorithms: RecommendationAlgorithm[] = [new CollaborativeFiltering(), new ContentBased()];
    private weights: number[] = [0.6, 0.4];

    recommend(user: User, candidates: Item[]): Recommendation[] {
        const fused = new Map<string, number>();
        const explanations = new Map<string, string[]>();
        let totalW = 0;
        for (let i = 0; i < this.algorithms.length; i++) {
            const recs = this.algorithms[i].recommend(user, candidates);
            for (const r of recs) {
                fused.set(r.itemId, (fused.get(r.itemId) ?? 0) + r.score * this.weights[i]);
                if (!explanations.has(r.itemId)) explanations.set(r.itemId, []);
                explanations.get(r.itemId)!.push(r.source);
            }
            totalW += this.weights[i];
        }
        if (totalW > 0) {
            for (const [id, score] of fused) fused.set(id, score / totalW);
        }
        const result: Recommendation[] = [];
        for (const [itemId, score] of fused) {
            result.push({ itemId, score, source: 'hybrid', explanations: explanations.get(itemId) ?? [] });
        }
        return result.sort((a, b) => b.score - a.score);
    }
}

// ---------------------------------------------------------------------------
// RecommendationDecorator — Decorator pattern
// ---------------------------------------------------------------------------
interface RecommendationDecorator {
    decorate(recs: Recommendation[]): Recommendation[];
}

class DiversificationDecorator implements RecommendationDecorator {
    constructor(private lambda: number = 0.3) {}

    decorate(recs: Recommendation[]): Recommendation[] {
        const seenCategories = new Set<string>();
        const result = recs.map(r => {
            const itemFeat = FeatureStore.getInstance().getItemFeatures(r.itemId);
            const cat = itemFeat?.category ?? 'unknown';
            const penalty = seenCategories.has(cat) ? this.lambda : 0;
            seenCategories.add(cat);
            return { ...r, score: r.score * (1 - penalty) };
        });
        return result.sort((a, b) => b.score - a.score);
    }
}

class NoveltyBoostingDecorator implements RecommendationDecorator {
    constructor(private boost: number = 0.15) {}

    decorate(recs: Recommendation[]): Recommendation[] {
        return recs.map(r => {
            const feat = FeatureStore.getInstance().getItemFeatures(r.itemId);
            if (feat && feat.tags.length < 3) {
                return {
                    ...r,
                    score: r.score * (1 + this.boost),
                    explanations: [...r.explanations, 'Novel item — you might discover something new']
                };
            }
            return r;
        });
    }
}

class RecencyBiasDecorator implements RecommendationDecorator {
    constructor(private factor: number = 0.1) {}

    decorate(recs: Recommendation[]): Recommendation[] {
        const now = Date.now();
        return recs.map(r => {
            const bias = 1 + this.factor * Math.exp(-0.01 * ((now % 1000000) / 1000000));
            return { ...r, score: r.score * bias };
        });
    }
}

// ---------------------------------------------------------------------------
// RecommendationPipeline — Template Method
// ---------------------------------------------------------------------------
class RecommendationPipeline {
    private decorators: RecommendationDecorator[] = [
        new DiversificationDecorator(),
        new NoveltyBoostingDecorator(),
        new RecencyBiasDecorator()
    ];

    constructor(
        private algorithm: RecommendationAlgorithm,
        private ann: ANNStrategy
    ) {}

    protected fetchUser(userId: string): User {
        const user: User = { id: userId, behaviorHistory: [], embedding: [] };
        user.embedding = EmbeddingManager.getInstance().getUserEmbedding(user);
        return user;
    }

    protected retrieveCandidates(user: User, topK: number = 100): Item[] {
        return this.ann.search(user.embedding, topK);
    }

    protected filterCandidates(items: Item[], user: User): Item[] {
        return items.filter(item => item.id !== user.id);
    }

    protected rankItems(user: User, candidates: Item[]): Recommendation[] {
        return this.algorithm.recommend(user, candidates);
    }

    protected diversify(recs: Recommendation[]): Recommendation[] {
        for (const decorator of this.decorators) {
            recs = decorator.decorate(recs);
        }
        return recs;
    }

    protected explain(recs: Recommendation[]): Recommendation[] {
        return recs.map(r => ({
            ...r,
            explanations: r.explanations.length > 0 ? r.explanations : ['Recommended for you']
        }));
    }

    execute(userId: string): Recommendation[] {
        const user = this.fetchUser(userId);
        const candidates = this.retrieveCandidates(user);
        const filtered = this.filterCandidates(candidates, user);
        const ranked = this.rankItems(user, filtered);
        const diversified = this.diversify(ranked);
        return this.explain(diversified);
    }
}

// ---------------------------------------------------------------------------
// FeedbackObserver — Observer
// ---------------------------------------------------------------------------
interface FeedbackObserver {
    onEvent(event: BehaviorEvent): void;
}

class FeedbackLoop implements FeedbackObserver {
    private buffer: BehaviorEvent[] = [];

    constructor(private batchSize: number = 10) {}

    onEvent(event: BehaviorEvent): void {
        this.buffer.push(event);
        if (this.buffer.length >= this.batchSize) this.processBatch();
    }

    private processBatch(): void {
        const dirtyUsers = new Set(this.buffer.map(ev => ev.userId));
        EmbeddingManager.getInstance().refreshEmbeddings([...dirtyUsers]);
        this.buffer = [];
    }

    forceFlush(): void {
        if (this.buffer.length > 0) this.processBatch();
    }
}

// ---------------------------------------------------------------------------
// RecommendService — Facade
// ---------------------------------------------------------------------------
class RecommendService {
    private observers: FeedbackObserver[] = [new FeedbackLoop()];

    constructor(
        private pipeline: RecommendationPipeline,
        private coldStartPipeline: RecommendationPipeline
    ) {}

    recommend(userId: string): Recommendation[] {
        const features = FeatureStore.getInstance().getUserFeatures(userId);
        if (Object.keys(features).length === 0) {
            return this.coldStartPipeline.execute(userId);
        }
        return this.pipeline.execute(userId);
    }

    coldStartRecommend(): Recommendation[] {
        return this.coldStartPipeline.execute('__cold__');
    }

    trackEvent(event: BehaviorEvent): void {
        for (const obs of this.observers) obs.onEvent(event);
    }
}

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
const store = FeatureStore.getInstance();
store.setUserFeatures('user1', { preferred_category: 'electronics', tier: 'premium' });
store.setItemFeatures('item1', { title: 'Laptop', description: 'High-end laptop', category: 'electronics', tags: ['tech', 'laptop'] });
store.setItemFeatures('item2', { title: 'Shirt', description: 'Cotton shirt', category: 'apparel', tags: ['fashion'] });

const catalog: Item[] = [
    { id: 'item1', embedding: new Array(128).fill(0.5), features: store.getItemFeatures('item1')! },
    { id: 'item2', embedding: new Array(128).fill(-0.3), features: store.getItemFeatures('item2')! }
];

const ann: ANNStrategy = new HNSWStrategy(catalog);
const pipeline = new RecommendationPipeline(new HybridRecommender(), ann);
const coldStartPipeline = new RecommendationPipeline(new ContentBased(), new IVFStrategy(catalog));
const service = new RecommendService(pipeline, coldStartPipeline);

const user: User = {
    id: 'user1',
    embedding: [],
    behaviorHistory: [{ userId: 'user1', itemId: 'item1', type: EventType.CLICK, timestamp: Date.now(), weight: 1.0 }]
};
EmbeddingManager.getInstance().getUserEmbedding(user);

const recs = service.recommend('user1');
console.log('Recommendations:', JSON.stringify(recs, null, 2));

service.trackEvent({ userId: 'user1', itemId: 'item2', type: EventType.CLICK, timestamp: Date.now(), weight: 1.5 });
```

---

## Section 7: Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant RecommendService as RecommendService (Facade)
    participant Pipeline as RecommendationPipeline (Template)
    participant Algo as HybridRecommender (Strategy)
    participant ANN as HNSWStrategy (Strategy)
    participant EmbedMgr as EmbeddingManager (Singleton)
    participant Cache as EmbeddingCache (Flyweight)
    participant FeatureStore as FeatureStore (Singleton)
    participant Decorator as DiversificationDecorator (Decorator)
    participant Feedback as FeedbackLoop (Observer)

    Client->>RecommendService: recommend(userId)
    RecommendService->>FeatureStore: getUserFeatures(userId)
    FeatureStore-->>RecommendService: features (or empty)
    alt features empty (cold start)
        RecommendService->>Pipeline: execute(userId)
    else has features
        RecommendService->>Pipeline: execute(userId)
    end

    Pipeline->>EmbedMgr: getUserEmbedding(userId)
    EmbedMgr->>Cache: getUser(userId)
    alt cache miss
        Cache-->>EmbedMgr: null
        EmbedMgr->>EmbedMgr: generate embedding via Strategy
        EmbedMgr->>Cache: setUser(id, embedding)
    end
    Cache-->>EmbedMgr: embedding
    EmbedMgr-->>Pipeline: user with embedding

    Pipeline->>ANN: search(queryEmbedding, topK=100)
    ANN-->>Pipeline: candidateItems[]

    Pipeline->>Pipeline: filterCandidates(items, user)

    Pipeline->>Algo: recommend(user, candidates)
    Algo->>Algo: CollaborativeFiltering.recommend()
    Algo->>Algo: ContentBased.recommend()
    Algo->>Algo: fuse scores with weights
    Algo-->>Pipeline: rankedRecommendations[]

    Pipeline->>Decorator: decorate(rankedRecs)
    Decorator->>FeatureStore: getItemFeatures(itemId)
    FeatureStore-->>Decorator: item features
    Decorator-->>Pipeline: diversifiedRecs[]

    Pipeline->>Pipeline: explain(recs)
    Pipeline-->>RecommendService: finalRecommendations[]
    RecommendService-->>Client: recommendations[]

    Client->>RecommendService: trackEvent(click)
    RecommendService->>Feedback: onEvent(event)
    Feedback->>Feedback: buffer.push(event)
    Note over Feedback: batch size reached?
    Feedback->>EmbedMgr: refreshEmbeddings(dirtyUserIds)
    EmbedMgr->>Cache: invalidateUser(userId)
```

---

## Section 8: Extensibility

| Extension Point | Mechanism | Example |
|----------------|-----------|---------|
| New recommendation algorithm | Implement `RecommendationAlgorithm` interface | LLM-enhanced recommender |
| New ANN backend | Implement `ANNStrategy` interface | ScaNN, FAISS |
| New embedding technique | Implement `EmbeddingStrategy` interface | Graph-based collaborative embedding |
| New decorator | Implement `RecommendationDecorator` interface | Geographic bias, popularity penalty |
| New observer | Implement `FeedbackObserver` interface | Analytics tracking, real-time dashboard |
| New feature source | Add methods to `FeatureStore` | Third-party API enrichment |
| A/B test cohort | Read `user.cohort` in pipeline | Route cohort-A to Collab, cohort-B to Hybrid |
| Cold-start strategy | Swap into `coldStartPipeline` constructor | Popularity-based fallback, demographic |
| Re-ranking model | Insert step in pipeline template | Neural ranking before diversification |
| Batch embedding refresh | Add cron-triggered method on `EmbeddingManager` | Nightly re-indexing of stale embeddings |
---
