# RAG-Powered Search Engine — Perplexity-like AI Search

## Problem Statement

Build a search engine that combines traditional information retrieval with LLM-powered answer synthesis. The system must ingest and index web documents using various chunking strategies, generate embeddings via multiple providers, support hybrid search (vector + BM25 keyword), re-rank results, extract citations, synthesize answers with sources, handle follow-up questions, maintain index freshness, and support multi-modal (text + image) search. The architecture must be extensible to new chunking methods, embedding models, and search strategies.

---

## Requirements

### Functional
- Web/document indexing pipeline: crawl → chunk → embed → index
- Configurable chunking strategies (fixed-size, semantic, recursive token)
- Multiple embedding providers (OpenAI, Cohere, local)
- Hybrid search: vector similarity + BM25 keyword scoring with RRF (Reciprocal Rank Fusion)
- Result re-ranking, deduplication, and filtering
- Answer synthesis with cited sources
- Follow-up question generation
- Index freshness monitoring and re-crawling
- Multi-modal search (text + image embeddings)

### Non-functional
- <1s search latency for top-10 results
- Pluggable chunking, embedding, and search strategies
- Incremental indexing (no full re-index on update)
- Graceful degradation if embedding provider is down
- Transparent caching of frequent queries

---

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Document` | Source web page or file with metadata |
| `Chunk` | Segmented piece of document text |
| `Embedding` | Vector representation of a chunk |
| `IndexRecord` | Stored chunk + embedding + metadata in vector DB |
| `SearchQuery` | User query with filters and parameters |
| `SearchResult` | Ranked result with chunk, score, source, citation |
| `Answer` | LLM-synthesized response with inline citations |
| `ChunkingStrategy` | Algorithm for splitting documents into chunks |
| `SearchStrategy` | Algorithm for combining retrieval methods |
| `EmbeddingProvider` | Interface for generating vector embeddings |

---

## Class Diagram

```mermaid
classDiagram
    class Document {
        -string id
        -string url
        -string content
        -string contentType
        -timestamp crawledAt
        -int version
    }

    class Chunk {
        -string id
        -string documentId
        -string text
        -int index
        -int tokenCount
    }

    class IndexRecord {
        -string chunkId
        -float[] embedding
        -string text
        -string source
        -timestamp indexedAt
    }

    class ChunkingStrategy {
        <<interface>>
        +chunk(document) Chunk[]
    }

    class FixedSizeChunking {
        -int chunkSize
        -int overlap
        +chunk(document) Chunk[]
    }

    class SemanticChunking {
        -float threshold
        +chunk(document) Chunk[]
    }

    class RecursiveTokenChunking {
        -int maxTokens
        -int overlap
        +chunk(document) Chunk[]
    }

    class EmbeddingProvider {
        <<interface>>
        +embed(text) float[]
        +embedBatch(texts) float[][]
        +dimensions() int
    }

    class OpenAIEmbeddingProvider {
        -string model
        +embed(text) float[]
    }

    class CohereEmbeddingProvider {
        -string model
        +embed(text) float[]
    }

    class LocalEmbeddingProvider {
        -string modelPath
        +embed(text) float[]
    }

    class SearchStrategy {
        <<interface>>
        +search(query, topK) SearchResult[]
    }

    class VectorOnlySearch {
        -VectorStore vectorDB
        +search(query, topK) SearchResult[]
    }

    class BM25KeywordSearch {
        -BM25Index index
        +search(query, topK) SearchResult[]
    }

    class HybridSearchRRF {
        -VectorOnlySearch vectorSearch
        -BM25KeywordSearch keywordSearch
        -float rrfK
        +search(query, topK) SearchResult[]
    }

    class SearchEngine {
        -SearchStrategy strategy
        -EmbeddingProvider embedder
        -ChunkingStrategy chunker
        -PostProcessingChain postProcess
        +search(query) SearchResult[]
        +synthesize(results) Answer
        +indexDocument(doc) void
    }

    class DocumentIngestionPipeline {
        +execute(document) void
    }

    class IndexUpdateNotifier {
        +subscribe(observer)
        +notify(event)
    }

    class PostProcessingHandler {
        <<interface>>
        +process(results) SearchResult[]
        +setNext(handler)
    }

    class DeduplicationHandler {
        +process(results) SearchResult[]
    }

    class ReRankingHandler {
        -CrossEncoder reranker
        +process(results) SearchResult[]
    }

    class CitationExtractor {
        +process(results) SearchResult[]
    }

    class EmbeddingCache {
        -instance EmbeddingCache
        +get(text) float[]
        +set(text, embedding)
    }

    class IndexManager {
        -instance IndexManager
        +getIndex(name) Index
        +refreshIndex(name) void
    }

    SearchEngine o-- SearchStrategy
    SearchEngine o-- EmbeddingProvider
    SearchEngine o-- ChunkingStrategy
    SearchEngine o-- PostProcessingHandler
    SearchEngine --> EmbeddingCache
    SearchEngine --> IndexManager
    DocumentIngestionPipeline o-- ChunkingStrategy
    DocumentIngestionPipeline o-- EmbeddingProvider
    ChunkingStrategy <|.. FixedSizeChunking
    ChunkingStrategy <|.. SemanticChunking
    ChunkingStrategy <|.. RecursiveTokenChunking
    EmbeddingProvider <|.. OpenAIEmbeddingProvider
    EmbeddingProvider <|.. CohereEmbeddingProvider
    EmbeddingProvider <|.. LocalEmbeddingProvider
    SearchStrategy <|.. VectorOnlySearch
    SearchStrategy <|.. BM25KeywordSearch
    SearchStrategy <|.. HybridSearchRRF
    PostProcessingHandler <|.. DeduplicationHandler
    PostProcessingHandler <|.. ReRankingHandler
    PostProcessingHandler <|.. CitationExtractor
    EmbeddingCache --> EmbeddingCache : singleton
    IndexManager --> IndexManager : singleton
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | ChunkingStrategy | Swap chunking approaches (FixedSize, Semantic, RecursiveToken) per document type |
| **Strategy** | SearchStrategy | Swap retrieval algorithms (VectorOnly, BM25, Hybrid/RRF) |
| **Strategy** | EmbeddingProvider | Swap embedding backends (OpenAI, Cohere, local) |
| **Template Method** | DocumentIngestionPipeline | Fixed skeleton (crawl → chunk → embed → index) with hook methods for each step |
| **Facade** | SearchEngine | Unified interface: `search(query)` hides retrieval → rerank → synthesize internally |
| **Observer** | IndexUpdateNotifier | Notify subscribers (search replicas, cache warmer) when index changes |
| **Chain of Responsibility** | PostProcessingChain | Dedup → rerank → filter → cite in sequence; each handler can skip/reorder |
| **Decorator** | Pipeline decorators | Wrap pipeline steps with logging, metrics, caching transparently |
| **Singleton** | EmbeddingCache | Single LRU cache for embedding results to avoid redundant API calls |
| **Singleton** | IndexManager | Single source of truth for index metadata and refresh coordination |

---

## Implementation

### C++ Implementation

```cpp
// ============================================================
// rag_search_engine.cpp — C++ RAG Search Engine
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

// ============================================================
// Core types
// ============================================================
struct Document {
    std::string id;
    std::string url;
    std::string content;
    std::string contentType;
    std::chrono::system_clock::time_point crawledAt;
    int version = 1;
};

struct Chunk {
    std::string id;
    std::string documentId;
    std::string text;
    int index;
    int tokenCount;
};

struct SearchResult {
    std::string chunkId;
    std::string text;
    std::string source;
    float vectorScore;
    float keywordScore;
    float finalScore;
    std::map<std::string, std::string> metadata;
};

struct Answer {
    std::string content;
    std::vector<std::string> citations;
    std::vector<std::string> followUpQuestions;
    std::vector<SearchResult> supportingResults;
};

// ============================================================
// Singleton: EmbeddingCache
// ============================================================
class EmbeddingCache {
public:
    static EmbeddingCache& instance() {
        static EmbeddingCache inst;
        return inst;
    }
    std::optional<std::vector<float>> get(const std::string& text) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = cache_.find(text);
        if (it != cache_.end()) return it->second;
        return std::nullopt;
    }
    void set(const std::string& text, const std::vector<float>& embedding) {
        std::lock_guard<std::mutex> lock(mtx_);
        if (cache_.size() >= maxSize_) cache_.clear();
        cache_[text] = embedding;
    }
private:
    EmbeddingCache() = default;
    std::unordered_map<std::string, std::vector<float>> cache_;
    size_t maxSize_ = 10000;
    std::mutex mtx_;
};

// ============================================================
// Singleton: IndexManager
// ============================================================
class IndexManager {
public:
    static IndexManager& instance() {
        static IndexManager inst;
        return inst;
    }
    void registerIndex(const std::string& name) {
        indices_[name] = std::chrono::steady_clock::now();
    }
    std::chrono::steady_clock::time_point lastUpdated(const std::string& name) {
        return indices_[name];
    }
    void refreshIndex(const std::string& name) {
        indices_[name] = std::chrono::steady_clock::now();
        std::cout << "[IndexManager] Refreshed index: " << name << std::endl;
    }
private:
    IndexManager() = default;
    std::map<std::string, std::chrono::steady_clock::time_point> indices_;
};

// ============================================================
// Vector store simulation
// ============================================================
class VectorStore {
public:
    void addRecord(const std::string& chunkId, const std::vector<float>& embedding,
                   const std::string& text, const std::string& source) {
        std::lock_guard<std::mutex> lock(mtx_);
        records_[chunkId] = {embedding, text, source};
    }
    std::vector<SearchResult> query(const std::vector<float>& queryEmbedding, int topK) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::pair<float, std::string>> scored;
        for (auto& [id, rec] : records_) {
            float sim = cosineSimilarity(queryEmbedding, rec.embedding);
            scored.push_back({sim, id});
        }
        std::sort(scored.begin(), scored.end(), std::greater<>());
        std::vector<SearchResult> results;
        for (int i = 0; i < topK && i < scored.size(); ++i) {
            auto& [score, id] = scored[i];
            auto& rec = records_[id];
            results.push_back({id, rec.text, rec.source, score, 0.0f, score, {}});
        }
        return results;
    }
    int size() {
        std::lock_guard<std::mutex> lock(mtx_);
        return records_.size();
    }
private:
    struct Record {
        std::vector<float> embedding;
        std::string text;
        std::string source;
    };
    std::unordered_map<std::string, Record> records_;
    std::mutex mtx_;

    float cosineSimilarity(const std::vector<float>& a, const std::vector<float>& b) {
        float dot = 0, na = 0, nb = 0;
        for (size_t i = 0; i < a.size() && i < b.size(); ++i) {
            dot += a[i] * b[i];
            na += a[i] * a[i];
            nb += b[i] * b[i];
        }
        return dot / (std::sqrt(na) * std::sqrt(nb) + 1e-10f);
    }
};

// ============================================================
// BM25 Index simulation
// ============================================================
class BM25Index {
public:
    void addDocument(const std::string& chunkId, const std::string& text) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto tokens = tokenize(text);
        docTokens_[chunkId] = tokens;
        for (auto& t : tokens) {
            termFreq_[t][chunkId]++;
            totalTerms_++;
        }
        docCount_ = docTokens_.size();
    }
    std::vector<SearchResult> search(const std::string& query, int topK) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto queryTokens = tokenize(query);
        std::map<std::string, float> scores;
        for (auto& qt : queryTokens) {
            float idf = computeIDF(qt);
            for (auto& [docId, freq] : termFreq_[qt]) {
                scores[docId] += idf * (freq * 1.5f) / (freq + 1.5f * (1 - 0.75f + 0.75f * docTokens_[docId].size() / avgDocLen()));
            }
        }
        std::vector<std::pair<float, std::string>> sorted;
        for (auto& [docId, score] : scores) {
            sorted.push_back({score, docId});
        }
        std::sort(sorted.begin(), sorted.end(), std::greater<>());
        std::vector<SearchResult> results;
        for (int i = 0; i < topK && i < sorted.size(); ++i) {
            results.push_back({sorted[i].second, "", "", 0.0f, sorted[i].first, sorted[i].first, {}});
        }
        return results;
    }
private:
    std::unordered_map<std::string, std::vector<std::string>> docTokens_;
    std::unordered_map<std::string, std::unordered_map<std::string, int>> termFreq_;
    int totalTerms_ = 0;
    size_t docCount_ = 0;
    std::mutex mtx_;

    std::vector<std::string> tokenize(const std::string& text) {
        std::vector<std::string> tokens;
        std::string current;
        for (char c : text) {
            if (std::isalnum(c)) { current += std::tolower(c); }
            else if (!current.empty()) { tokens.push_back(current); current.clear(); }
        }
        if (!current.empty()) tokens.push_back(current);
        return tokens;
    }
    float computeIDF(const std::string& term) {
        auto it = termFreq_.find(term);
        if (it == termFreq_.end()) return 0;
        float df = it->second.size();
        return std::log((docCount_ - df + 0.5f) / (df + 0.5f) + 1.0f);
    }
    float avgDocLen() {
        if (docTokens_.empty()) return 100;
        int total = 0;
        for (auto& [id, toks] : docTokens_) total += toks.size();
        return static_cast<float>(total) / docTokens_.size();
    }
};

// ============================================================
// Strategy: EmbeddingProvider
// ============================================================
class EmbeddingProvider {
public:
    virtual ~EmbeddingProvider() = default;
    virtual std::string name() const = 0;
    virtual std::vector<float> embed(const std::string& text) = 0;
    virtual std::vector<std::vector<float>> embedBatch(const std::vector<std::string>& texts) {
        std::vector<std::vector<float>> results;
        for (auto& t : texts) results.push_back(embed(t));
        return results;
    }
    virtual int dimensions() const = 0;
};

class OpenAIEmbeddingProvider : public EmbeddingProvider {
public:
    std::string name() const override { return "openai"; }
    std::vector<float> embed(const std::string& text) override {
        auto cached = EmbeddingCache::instance().get(text);
        if (cached) return *cached;
        std::vector<float> emb(dimensions(), 0.0f);
        std::hash<std::string> h;
        for (int i = 0; i < dimensions(); ++i) {
            emb[i] = static_cast<float>(h(text + "_openai_" + std::to_string(i))) / 100000.0f;
        }
        float norm = 0;
        for (auto v : emb) norm += v * v;
        norm = std::sqrt(norm);
        for (auto& v : emb) v /= norm;
        EmbeddingCache::instance().set(text, emb);
        return emb;
    }
    int dimensions() const override { return 1536; }
};

class CohereEmbeddingProvider : public EmbeddingProvider {
public:
    std::string name() const override { return "cohere"; }
    std::vector<float> embed(const std::string& text) override {
        auto cached = EmbeddingCache::instance().get(text);
        if (cached) return *cached;
        std::vector<float> emb(dimensions(), 0.0f);
        std::hash<std::string> h;
        for (int i = 0; i < dimensions(); ++i) {
            emb[i] = static_cast<float>(h(text + "_cohere_" + std::to_string(i))) / 50000.0f;
        }
        float norm = 0;
        for (auto v : emb) norm += v * v;
        norm = std::sqrt(norm);
        for (auto& v : emb) v /= norm;
        EmbeddingCache::instance().set(text, emb);
        return emb;
    }
    int dimensions() const override { return 1024; }
};

// ============================================================
// Strategy: ChunkingStrategy
// ============================================================
class ChunkingStrategy {
public:
    virtual ~ChunkingStrategy() = default;
    virtual std::string name() const = 0;
    virtual std::vector<Chunk> chunk(const Document& doc) = 0;
};

class FixedSizeChunking : public ChunkingStrategy {
public:
    explicit FixedSizeChunking(int chunkSize = 500, int overlap = 50)
        : chunkSize_(chunkSize), overlap_(overlap) {}
    std::string name() const override { return "fixed"; }
    std::vector<Chunk> chunk(const Document& doc) override {
        std::vector<Chunk> chunks;
        int pos = 0;
        int idx = 0;
        while (pos < doc.content.size()) {
            int end = std::min(pos + chunkSize_, (int)doc.content.size());
            std::string text = doc.content.substr(pos, end - pos);
            chunks.push_back({
                doc.id + "_chunk_" + std::to_string(idx),
                doc.id, text, idx++, (int)text.size() / 5
            });
            pos += chunkSize_ - overlap_;
        }
        return chunks;
    }
private:
    int chunkSize_;
    int overlap_;
};

class SemanticChunking : public ChunkingStrategy {
public:
    explicit SemanticChunking(float threshold = 0.7f) : threshold_(threshold) {}
    std::string name() const override { return "semantic"; }
    std::vector<Chunk> chunk(const Document& doc) override {
        std::vector<Chunk> chunks;
        std::vector<std::string> sentences = splitSentences(doc.content);
        std::string currentChunk;
        int idx = 0;
        for (auto& sentence : sentences) {
            if (currentChunk.empty()) {
                currentChunk = sentence;
            } else {
                float sim = sentenceSimilarity(currentChunk, sentence);
                if (sim > threshold_ || currentChunk.size() + sentence.size() < 100) {
                    currentChunk += " " + sentence;
                } else {
                    chunks.push_back({doc.id + "_chunk_" + std::to_string(idx), doc.id,
                                      currentChunk, idx++, (int)currentChunk.size() / 5});
                    currentChunk = sentence;
                }
            }
        }
        if (!currentChunk.empty()) {
            chunks.push_back({doc.id + "_chunk_" + std::to_string(idx), doc.id,
                               currentChunk, idx++, (int)currentChunk.size() / 5});
        }
        return chunks;
    }
private:
    float threshold_;
    std::vector<std::string> splitSentences(const std::string& text) {
        std::vector<std::string> sentences;
        std::string current;
        for (char c : text) {
            current += c;
            if (c == '.' || c == '!' || c == '?') {
                sentences.push_back(current);
                current.clear();
            }
        }
        if (!current.empty()) sentences.push_back(current);
        return sentences;
    }
    float sentenceSimilarity(const std::string& a, const std::string& b) {
        auto wordsA = wordSet(a);
        auto wordsB = wordSet(b);
        int intersection = 0;
        for (auto& w : wordsA) if (wordsB.count(w)) intersection++;
        int unionSize = wordsA.size() + wordsB.size() - intersection;
        return unionSize > 0 ? (float)intersection / unionSize : 0;
    }
    std::set<std::string> wordSet(const std::string& text) {
        std::set<std::string> words;
        std::string w;
        for (char c : text) {
            if (std::isalnum(c)) w += std::tolower(c);
            else if (!w.empty()) { words.insert(w); w.clear(); }
        }
        if (!w.empty()) words.insert(w);
        return words;
    }
};

class RecursiveTokenChunking : public ChunkingStrategy {
public:
    explicit RecursiveTokenChunking(int maxTokens = 512, int overlap = 50)
        : maxTokens_(maxTokens), overlap_(overlap) {}
    std::string name() const override { return "recursive"; }
    std::vector<Chunk> chunk(const Document& doc) override {
        std::vector<Chunk> chunks;
        std::vector<std::string> paragraphs = splitParagraphs(doc.content);
        std::string currentChunk;
        int currentTokens = 0;
        int idx = 0;
        for (auto& p : paragraphs) {
            int pTokens = (int)p.size() / 5;
            if (currentTokens + pTokens > maxTokens_ && !currentChunk.empty()) {
                chunks.push_back({doc.id + "_chunk_" + std::to_string(idx), doc.id,
                                  currentChunk, idx++, currentTokens});
                size_t overlapChars = std::min(currentChunk.size(), (size_t)(overlap_ * 5));
                currentChunk = currentChunk.substr(currentChunk.size() - overlapChars);
                currentTokens = (int)currentChunk.size() / 5;
            }
            currentChunk += (currentChunk.empty() ? "" : "\n") + p;
            currentTokens += pTokens;
        }
        if (!currentChunk.empty()) {
            chunks.push_back({doc.id + "_chunk_" + std::to_string(idx), doc.id,
                              currentChunk, idx++, currentTokens});
        }
        return chunks;
    }
private:
    int maxTokens_;
    int overlap_;
    std::vector<std::string> splitParagraphs(const std::string& text) {
        std::vector<std::string> paragraphs;
        std::string current;
        std::istringstream stream(text);
        std::string line;
        while (std::getline(stream, line)) {
            if (line.empty() && !current.empty()) {
                paragraphs.push_back(current);
                current.clear();
            } else {
                current += (current.empty() ? "" : " ") + line;
            }
        }
        if (!current.empty()) paragraphs.push_back(current);
        return paragraphs;
    }
};

// ============================================================
// Strategy: SearchStrategy
// ============================================================
class SearchStrategy {
public:
    virtual ~SearchStrategy() = default;
    virtual std::string name() const = 0;
    virtual std::vector<SearchResult> search(const std::string& query, int topK) = 0;
};

class VectorOnlySearch : public SearchStrategy {
public:
    VectorOnlySearch(std::shared_ptr<VectorStore> store, std::shared_ptr<EmbeddingProvider> embedder)
        : store_(store), embedder_(embedder) {}
    std::string name() const override { return "vector"; }
    std::vector<SearchResult> search(const std::string& query, int topK) override {
        auto queryEmb = embedder_->embed(query);
        return store_->query(queryEmb, topK);
    }
private:
    std::shared_ptr<VectorStore> store_;
    std::shared_ptr<EmbeddingProvider> embedder_;
};

class BM25KeywordSearch : public SearchStrategy {
public:
    explicit BM25KeywordSearch(std::shared_ptr<BM25Index> index) : index_(index) {}
    std::string name() const override { return "bm25"; }
    std::vector<SearchResult> search(const std::string& query, int topK) override {
        return index_->search(query, topK);
    }
private:
    std::shared_ptr<BM25Index> index_;
};

class HybridSearchRRF : public SearchStrategy {
public:
    HybridSearchRRF(std::shared_ptr<VectorOnlySearch> vectorSearch,
                    std::shared_ptr<BM25KeywordSearch> keywordSearch, float rrfK = 60.0f)
        : vectorSearch_(vectorSearch), keywordSearch_(keywordSearch), rrfK_(rrfK) {}
    std::string name() const override { return "hybrid_rrf"; }
    std::vector<SearchResult> search(const std::string& query, int topK) override {
        auto vectorResults = vectorSearch_->search(query, topK * 2);
        auto keywordResults = keywordSearch_->search(query, topK * 2);
        std::map<std::string, SearchResult> fused;
        for (int i = 0; i < vectorResults.size(); ++i) {
            vectorResults[i].finalScore = 1.0f / (rrfK_ + i + 1);
            fused[vectorResults[i].chunkId] = vectorResults[i];
        }
        for (int i = 0; i < keywordResults.size(); ++i) {
            float rrfScore = 1.0f / (rrfK_ + i + 1);
            auto it = fused.find(keywordResults[i].chunkId);
            if (it != fused.end()) {
                it->second.finalScore += rrfScore;
                it->second.keywordScore = keywordResults[i].keywordScore;
            } else {
                keywordResults[i].finalScore = rrfScore;
                fused[keywordResults[i].chunkId] = keywordResults[i];
            }
        }
        std::vector<SearchResult> results;
        for (auto& [id, res] : fused) results.push_back(res);
        std::sort(results.begin(), results.end(),
                  [](auto& a, auto& b) { return a.finalScore > b.finalScore; });
        if (results.size() > topK) results.resize(topK);
        return results;
    }
private:
    std::shared_ptr<VectorOnlySearch> vectorSearch_;
    std::shared_ptr<BM25KeywordSearch> keywordSearch_;
    float rrfK_;
};

// ============================================================
// Chain of Responsibility: PostProcessing
// ============================================================
class PostProcessingHandler {
public:
    virtual ~PostProcessingHandler() = default;
    void setNext(std::shared_ptr<PostProcessingHandler> next) { next_ = next; }
    virtual std::vector<SearchResult> process(std::vector<SearchResult> results) {
        auto processed = handle(results);
        if (next_) return next_->process(processed);
        return processed;
    }
protected:
    virtual std::vector<SearchResult> handle(std::vector<SearchResult>& results) = 0;
    std::shared_ptr<PostProcessingHandler> next_;
};

class DeduplicationHandler : public PostProcessingHandler {
protected:
    std::vector<SearchResult> handle(std::vector<SearchResult>& results) override {
        std::set<std::string> seen;
        std::vector<SearchResult> deduped;
        for (auto& r : results) {
            if (seen.find(r.text) == seen.end()) {
                seen.insert(r.text);
                deduped.push_back(r);
            }
        }
        return deduped;
    }
};

class ReRankingHandler : public PostProcessingHandler {
public:
    explicit ReRankingHandler(bool enabled = true) : enabled_(enabled) {}
protected:
    std::vector<SearchResult> handle(std::vector<SearchResult>& results) override {
        if (!enabled_) return results;
        for (auto& r : results) {
            r.finalScore *= 1.0f + (r.vectorScore * 0.3f + r.keywordScore * 0.1f);
        }
        std::sort(results.begin(), results.end(),
                  [](auto& a, auto& b) { return a.finalScore > b.finalScore; });
        return results;
    }
private:
    bool enabled_;
};

class CitationExtractorHandler : public PostProcessingHandler {
protected:
    std::vector<SearchResult> handle(std::vector<SearchResult>& results) override {
        for (auto& r : results) {
            r.metadata["citation"] = "[" + r.source + "]";
            r.metadata["is_cited"] = "true";
        }
        return results;
    }
};

// ============================================================
// Template Method: DocumentIngestionPipeline
// ============================================================
class DocumentIngestionPipeline {
public:
    DocumentIngestionPipeline(std::shared_ptr<ChunkingStrategy> chunker,
                              std::shared_ptr<EmbeddingProvider> embedder,
                              std::shared_ptr<VectorStore> store,
                              std::shared_ptr<BM25Index> bm25)
        : chunker_(chunker), embedder_(embedder), store_(store), bm25_(bm25) {}
    virtual ~DocumentIngestionPipeline() = default;
    void execute(const Document& doc) {
        std::cout << "[Pipeline] Ingesting " << doc.url << std::endl;
        auto chunks = preprocess(doc);
        auto embedded = embed(chunks);
        index(doc, chunks, embedded);
        auto indexed = postIndex(doc, chunks);
        notify(doc, indexed);
        std::cout << "[Pipeline] Done: " << chunks.size() << " chunks" << std::endl;
    }
protected:
    virtual std::vector<Chunk> preprocess(const Document& doc) {
        std::cout << "[Pipeline] Chunking with " << chunker_->name() << std::endl;
        return chunker_->chunk(doc);
    }
    virtual std::vector<std::vector<float>> embed(const std::vector<Chunk>& chunks) {
        std::cout << "[Pipeline] Embedding with " << embedder_->name() << std::endl;
        std::vector<std::string> texts;
        for (auto& c : chunks) texts.push_back(c.text);
        return embedder_->embedBatch(texts);
    }
    virtual void index(const Document& doc, const std::vector<Chunk>& chunks,
                       const std::vector<std::vector<float>>& embeddings) {
        std::cout << "[Pipeline] Indexing " << chunks.size() << " records" << std::endl;
        for (size_t i = 0; i < chunks.size(); ++i) {
            store_->addRecord(chunks[i].id, embeddings[i], chunks[i].text, doc.url);
            bm25_->addDocument(chunks[i].id, chunks[i].text);
        }
    }
    virtual std::vector<Chunk> postIndex(const Document& doc, const std::vector<Chunk>& chunks) {
        std::cout << "[Pipeline] Post-index: marking version " << doc.version << std::endl;
        return chunks;
    }
    virtual void notify(const Document& doc, const std::vector<Chunk>& chunks) {
        std::cout << "[Pipeline] Notification: index updated for " << doc.id << std::endl;
    }
    std::shared_ptr<ChunkingStrategy> chunker_;
    std::shared_ptr<EmbeddingProvider> embedder_;
    std::shared_ptr<VectorStore> store_;
    std::shared_ptr<BM25Index> bm25_;
};

class FreshnessAwarePipeline : public DocumentIngestionPipeline {
public:
    using DocumentIngestionPipeline::DocumentIngestionPipeline;
protected:
    void notify(const Document& doc, const std::vector<Chunk>& chunks) override {
        IndexManager::instance().refreshIndex("main");
        std::cout << "[FreshnessPipeline] Freshness updated for " << doc.id << std::endl;
    }
};

// ============================================================
// Observer: IndexUpdateNotifier
// ============================================================
class IndexObserver {
public:
    virtual ~IndexObserver() = default;
    virtual void onIndexUpdate(const std::string& indexName, int chunkCount) = 0;
};

class SearchReplicaObserver : public IndexObserver {
public:
    void onIndexUpdate(const std::string& indexName, int chunkCount) override {
        std::cout << "[Observer] Search replica reloading " << indexName
                  << " with " << chunkCount << " new chunks" << std::endl;
    }
};

class CacheWarmerObserver : public IndexObserver {
public:
    void onIndexUpdate(const std::string& indexName, int chunkCount) override {
        std::cout << "[Observer] Cache warmer pre-loading top queries for " << indexName << std::endl;
    }
};

class IndexUpdateNotifier {
public:
    void subscribe(std::shared_ptr<IndexObserver> obs) {
        observers_.push_back(obs);
    }
    void notify(const std::string& indexName, int chunkCount) {
        for (auto& obs : observers_) obs->onIndexUpdate(indexName, chunkCount);
    }
private:
    std::vector<std::shared_ptr<IndexObserver>> observers_;
};

// ============================================================
// Facade: SearchEngine
// ============================================================
class SearchEngine {
public:
    SearchEngine(std::shared_ptr<SearchStrategy> strategy,
                 std::shared_ptr<PostProcessingHandler> postProcess,
                 std::shared_ptr<EmbeddingProvider> embedder)
        : strategy_(strategy), postProcess_(postProcess), embedder_(embedder) {}

    std::vector<SearchResult> search(const std::string& query, int topK = 10) {
        std::cout << "[SearchEngine] Searching: \"" << query << "\"" << std::endl;
        auto results = strategy_->search(query, topK * 2);
        if (postProcess_) results = postProcess_->process(results);
        if (results.size() > topK) results.resize(topK);
        return results;
    }

    Answer synthesize(const std::string& query, const std::vector<SearchResult>& results) {
        std::cout << "[SearchEngine] Synthesizing answer from " << results.size() << " results" << std::endl;
        Answer answer;
        std::ostringstream oss;
        oss << "Based on the search results, here is what I found about \"" << query << "\":\n\n";
        int citeIdx = 1;
        std::vector<std::string> seenSources;
        for (auto& r : results) {
            if (r.text.empty()) continue;
            oss << r.text.substr(0, 100) << " [" << citeIdx << "] ";
            if (std::find(seenSources.begin(), seenSources.end(), r.source) == seenSources.end()) {
                answer.citations.push_back("[" + std::to_string(citeIdx) + "] " + r.source);
                seenSources.push_back(r.source);
            }
            citeIdx++;
        }
        answer.content = oss.str();
        answer.supportingResults = results;
        answer.followUpQuestions = {
            "Can you tell me more about " + query + "?",
            "What are the latest developments in " + query + "?",
            "How does " + query + " compare to alternatives?"
        };
        return answer;
    }

    void setSearchStrategy(std::shared_ptr<SearchStrategy> strategy) {
        strategy_ = strategy;
    }

private:
    std::shared_ptr<SearchStrategy> strategy_;
    std::shared_ptr<PostProcessingHandler> postProcess_;
    std::shared_ptr<EmbeddingProvider> embedder_;
};

// ============================================================
// Decorator: Pipeline decorators
// ============================================================
class PipelineDecorator : public DocumentIngestionPipeline {
public:
    using DocumentIngestionPipeline::DocumentIngestionPipeline;
};

class LoggingPipelineDecorator : public PipelineDecorator {
public:
    using PipelineDecorator::PipelineDecorator;
    void execute(const Document& doc) override {
        auto start = std::chrono::steady_clock::now();
        std::cout << "[LogDecorator] Starting ingestion of " << doc.id << std::endl;
        DocumentIngestionPipeline::execute(doc);
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();
        std::cout << "[LogDecorator] Completed in " << ms << "ms" << std::endl;
    }
};

class MetricsPipelineDecorator : public PipelineDecorator {
public:
    using PipelineDecorator::PipelineDecorator;
    void execute(const Document& doc) override {
        size_t before = store_->size();
        DocumentIngestionPipeline::execute(doc);
        size_t after = store_->size();
        std::cout << "[Metrics] Index grew from " << before << " to " << after << " records" << std::endl;
    }
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== RAG Search Engine Demo ===\n\n";

    auto store = std::make_shared<VectorStore>();
    auto bm25 = std::make_shared<BM25Index>();
    auto embedder = std::make_shared<OpenAIEmbeddingProvider>();

    auto fixedChunker = std::make_shared<FixedSizeChunking>(200, 20);
    auto semanticChunker = std::make_shared<SemanticChunking>(0.6f);
    auto recursiveChunker = std::make_shared<RecursiveTokenChunking>(100, 20);

    std::cout << "--- Ingestion with FixedSizeChunking ---\n";
    auto fixedPipeline = std::make_shared<LoggingPipelineDecorator>(
        std::make_shared<FreshnessAwarePipeline>(fixedChunker, embedder, store, bm25));
    fixedPipeline->execute({"doc_1", "https://example.com/rag",
        "Retrieval Augmented Generation combines retrieval and generation. "
        "It enhances LLMs with external knowledge. The retriever finds relevant documents. "
        "The generator produces answers grounded in those documents. "
        "RAG reduces hallucinations and improves factual accuracy.", "text",
        std::chrono::system_clock::now(), 1});

    std::cout << "\n--- Ingestion with SemanticChunking ---\n";
    auto semanticPipeline = std::make_shared<MetricsPipelineDecorator>(
        std::make_shared<DocumentIngestionPipeline>(semanticChunker, embedder, store, bm25));
    semanticPipeline->execute({"doc_2", "https://example.com/vectors",
        "Vector databases store embeddings. They enable similarity search. "
        "Pinecone is a managed vector database. Weaviate is open source. "
        "Chroma is lightweight for prototyping. Cosine similarity measures vector distance.",
        "text", std::chrono::system_clock::now(), 1});

    std::cout << "\n--- Ingestion with RecursiveTokenChunking ---\n";
    auto recursivePipeline = std::make_shared<DocumentIngestionPipeline>(recursiveChunker, embedder, store, bm25);
    recursivePipeline->execute({"doc_3", "https://example.com/llm",
        "Large Language Models are neural networks trained on text. "
        "GPT-4 by OpenAI is multimodal. Claude by Anthropic focuses on safety. "
        "Llama by Meta is open source. Mixtral by Mistral uses mixture of experts. "
        "These models excel at understanding and generating human language.",
        "text", std::chrono::system_clock::now(), 1});

    std::cout << "\n--- Search strategies ---\n";
    auto dedup = std::make_shared<DeduplicationHandler>();
    auto rerank = std::make_shared<ReRankingHandler>(true);
    auto cite = std::make_shared<CitationExtractorHandler>();
    dedup->setNext(rerank);
    rerank->setNext(cite);

    auto vectorOnly = std::make_shared<VectorOnlySearch>(store, embedder);
    auto bm25Only = std::make_shared<BM25KeywordSearch>(bm25);
    auto hybrid = std::make_shared<HybridSearchRRF>(vectorOnly, bm25Only, 60.0f);

    SearchEngine engine(hybrid, dedup, embedder);

    std::cout << "--- Test 1: Hybrid search ---\n";
    auto results = engine.search("What is RAG and how does vector search work?", 5);
    for (auto& r : results) {
        std::cout << "  Score=" << r.finalScore << " src=" << r.source
                  << " text=" << r.text.substr(0, 60) << "..." << std::endl;
    }

    std::cout << "\n--- Test 2: Answer synthesis ---\n";
    auto answer = engine.synthesize("vector databases", results);
    std::cout << "Answer: " << answer.content.substr(0, 200) << "...\n";
    std::cout << "Citations: ";
    for (auto& c : answer.citations) std::cout << c << " ";
    std::cout << "\nFollow-ups:\n";
    for (auto& fq : answer.followUpQuestions) std::cout << "  - " << fq << "\n";

    std::cout << "\n--- Test 3: Strategy swap (VectorOnly) ---\n";
    engine.setSearchStrategy(vectorOnly);
    auto vecResults = engine.search("vector databases", 3);
    for (auto& r : vecResults) {
        std::cout << "  VectorScore=" << r.vectorScore << " text=" << r.text.substr(0, 50) << std::endl;
    }

    std::cout << "\n--- Test 4: Strategy swap (BM25) ---\n";
    engine.setSearchStrategy(bm25Only);
    auto kwResults = engine.search("vector databases", 3);
    for (auto& r : kwResults) {
        std::cout << "  KeywordScore=" << r.keywordScore << " id=" << r.chunkId << std::endl;
    }

    std::cout << "\n--- Test 5: Index Update Notifier (Observer) ---\n";
    IndexUpdateNotifier notifier;
    auto replicaObs = std::make_shared<SearchReplicaObserver>();
    auto cacheObs = std::make_shared<CacheWarmerObserver>();
    notifier.subscribe(replicaObs);
    notifier.subscribe(cacheObs);
    notifier.notify("main", 42);

    std::cout << "\n=== Demo complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ============================================================
// rag-search-engine.js — Node.js RAG Search Engine
// ============================================================
const crypto = require('crypto');

// ============================================================
// Singleton: EmbeddingCache
// ============================================================
class EmbeddingCache {
  constructor() {
    if (EmbeddingCache._instance) return EmbeddingCache._instance;
    this.cache = new Map();
    this.maxSize = 10000;
    EmbeddingCache._instance = this;
  }
  get(text) { return this.cache.get(text) || null; }
  set(text, embedding) {
    if (this.cache.size >= this.maxSize) this.cache.clear();
    this.cache.set(text, embedding);
  }
}
EmbeddingCache._instance = null;

// ============================================================
// Singleton: IndexManager
// ============================================================
class IndexManager {
  constructor() {
    if (IndexManager._instance) return IndexManager._instance;
    this.indices = new Map();
    IndexManager._instance = this;
  }
  registerIndex(name) { this.indices.set(name, Date.now()); }
  lastUpdated(name) { return this.indices.get(name); }
  refreshIndex(name) {
    this.indices.set(name, Date.now());
    console.log(`[IndexManager] Refreshed: ${name}`);
  }
}
IndexManager._instance = null;

// ============================================================
// Vector Store
// ============================================================
class VectorStore {
  constructor() { this.records = new Map(); }
  addRecord(chunkId, embedding, text, source) {
    this.records.set(chunkId, { embedding, text, source });
  }
  cosineSimilarity(a, b) {
    let dot = 0, na = 0, nb = 0;
    for (let i = 0; i < a.length; i++) {
      dot += a[i] * b[i]; na += a[i] * a[i]; nb += b[i] * b[i];
    }
    return dot / (Math.sqrt(na) * Math.sqrt(nb) + 1e-10);
  }
  query(queryEmbedding, topK = 10) {
    const scored = [];
    for (const [id, rec] of this.records) {
      const sim = this.cosineSimilarity(queryEmbedding, rec.embedding);
      scored.push({ chunkId: id, text: rec.text, source: rec.source,
        vectorScore: sim, keywordScore: 0, finalScore: sim, metadata: {} });
    }
    scored.sort((a, b) => b.finalScore - a.finalScore);
    return scored.slice(0, topK);
  }
  get size() { return this.records.size; }
}

// ============================================================
// BM25 Index
// ============================================================
class BM25Index {
  constructor() {
    this.docTokens = new Map();
    this.termFreq = new Map();
    this.totalTerms = 0;
  }
  tokenize(text) { return text.toLowerCase().match(/[a-z0-9]+/g) || []; }
  addDocument(chunkId, text) {
    const tokens = this.tokenize(text);
    this.docTokens.set(chunkId, tokens);
    for (const t of tokens) {
      if (!this.termFreq.has(t)) this.termFreq.set(t, new Map());
      this.termFreq.get(t).set(chunkId, (this.termFreq.get(t).get(chunkId) || 0) + 1);
      this.totalTerms++;
    }
  }
  avgDocLen() {
    if (this.docTokens.size === 0) return 100;
    let total = 0;
    for (const [, toks] of this.docTokens) total += toks.length;
    return total / this.docTokens.size;
  }
  computeIDF(term) {
    const tf = this.termFreq.get(term);
    if (!tf) return 0;
    return Math.log((this.docTokens.size - tf.size + 0.5) / (tf.size + 0.5) + 1);
  }
  search(query, topK = 10) {
    const queryTokens = this.tokenize(query);
    const scores = {};
    const avgdl = this.avgDocLen();
    for (const qt of queryTokens) {
      const idf = this.computeIDF(qt);
      const tf = this.termFreq.get(qt) || new Map();
      for (const [docId, freq] of tf) {
        const docLen = (this.docTokens.get(docId) || []).length;
        const bm25Score = idf * (freq * 1.5) / (freq + 1.5 * (1 - 0.75 + 0.75 * docLen / avgdl));
        scores[docId] = (scores[docId] || 0) + bm25Score;
      }
    }
    return Object.entries(scores)
      .sort((a, b) => b[1] - a[1])
      .slice(0, topK)
      .map(([chunkId, score]) => ({
        chunkId, text: '', source: '',
        vectorScore: 0, keywordScore: score, finalScore: score, metadata: {}
      }));
  }
}

// ============================================================
// Strategy: EmbeddingProvider
// ============================================================
class EmbeddingProvider {
  embed(text) { throw new Error('Not implemented'); }
  embedBatch(texts) { return texts.map(t => this.embed(t)); }
}

class OpenAIEmbeddingProvider extends EmbeddingProvider {
  get name() { return 'openai'; }
  embed(text) {
    const cache = new EmbeddingCache();
    const cached = cache.get(text);
    if (cached) return cached;
    const dims = 1536;
    const emb = new Array(dims).fill(0).map((_, i) => {
      const h = crypto.createHash('sha256').update(text + '_openai_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    const norm = Math.sqrt(emb.reduce((s, v) => s + v * v, 0));
    const normalized = emb.map(v => v / norm);
    cache.set(text, normalized);
    return normalized;
  }
  get dimensions() { return 1536; }
}

class CohereEmbeddingProvider extends EmbeddingProvider {
  get name() { return 'cohere'; }
  embed(text) {
    const cache = new EmbeddingCache();
    const cached = cache.get(text);
    if (cached) return cached;
    const dims = 1024;
    const emb = new Array(dims).fill(0).map((_, i) => {
      const h = crypto.createHash('sha256').update(text + '_cohere_' + i).digest();
      return (h.readUInt32BE(0) % 50000) / 50000;
    });
    const norm = Math.sqrt(emb.reduce((s, v) => s + v * v, 0));
    const normalized = emb.map(v => v / norm);
    cache.set(text, normalized);
    return normalized;
  }
  get dimensions() { return 1024; }
}

// ============================================================
// Strategy: ChunkingStrategy
// ============================================================
class ChunkingStrategy {
  chunk(document) { throw new Error('Not implemented'); }
}

class FixedSizeChunking extends ChunkingStrategy {
  constructor(chunkSize = 500, overlap = 50) { super(); this.chunkSize = chunkSize; this.overlap = overlap; }
  get name() { return 'fixed'; }
  chunk(doc) {
    const chunks = [];
    let pos = 0, idx = 0;
    while (pos < doc.content.length) {
      const end = Math.min(pos + this.chunkSize, doc.content.length);
      const text = doc.content.slice(pos, end);
      chunks.push({ id: doc.id + '_chunk_' + idx, documentId: doc.id, text, index: idx++, tokenCount: Math.floor(text.length / 5) });
      pos += this.chunkSize - this.overlap;
    }
    return chunks;
  }
}

class SemanticChunking extends ChunkingStrategy {
  constructor(threshold = 0.7) { super(); this.threshold = threshold; }
  get name() { return 'semantic'; }
  splitSentences(text) { return text.split(/(?<=[.!?])\s+/).filter(Boolean); }
  wordSet(text) { return new Set(text.toLowerCase().match(/[a-z0-9]+/g) || []); }
  sentenceSimilarity(a, b) {
    const wa = this.wordSet(a), wb = this.wordSet(b);
    let intersection = 0;
    for (const w of wa) if (wb.has(w)) intersection++;
    const union = wa.size + wb.size - intersection;
    return union > 0 ? intersection / union : 0;
  }
  chunk(doc) {
    const sentences = this.splitSentences(doc.content);
    const chunks = [];
    let current = '', idx = 0;
    for (const sentence of sentences) {
      if (!current) { current = sentence; continue; }
      const sim = this.sentenceSimilarity(current, sentence);
      if (sim > this.threshold || (current.length + sentence.length < 100)) {
        current += ' ' + sentence;
      } else {
        chunks.push({ id: doc.id + '_chunk_' + idx, documentId: doc.id, text: current, index: idx++, tokenCount: Math.floor(current.length / 5) });
        current = sentence;
      }
    }
    if (current) chunks.push({ id: doc.id + '_chunk_' + idx, documentId: doc.id, text: current, index: idx++, tokenCount: Math.floor(current.length / 5) });
    return chunks;
  }
}

class RecursiveTokenChunking extends ChunkingStrategy {
  constructor(maxTokens = 512, overlap = 50) { super(); this.maxTokens = maxTokens; this.overlap = overlap; }
  get name() { return 'recursive'; }
  chunk(doc) {
    const paragraphs = doc.content.split(/\n\s*\n/).filter(Boolean);
    const chunks = [];
    let current = '', currentTokens = 0, idx = 0;
    for (const p of paragraphs) {
      const pTokens = Math.floor(p.length / 5);
      if (currentTokens + pTokens > this.maxTokens && current) {
        chunks.push({ id: doc.id + '_chunk_' + idx, documentId: doc.id, text: current, index: idx++, tokenCount: currentTokens });
        const overlapChars = Math.min(current.length, this.overlap * 5);
        current = current.slice(-overlapChars);
        currentTokens = Math.floor(current.length / 5);
      }
      current += (current ? '\n' : '') + p;
      currentTokens += pTokens;
    }
    if (current) chunks.push({ id: doc.id + '_chunk_' + idx, documentId: doc.id, text: current, index: idx++, tokenCount: currentTokens });
    return chunks;
  }
}

// ============================================================
// Strategy: SearchStrategy
// ============================================================
class SearchStrategy {
  search(query, topK) { throw new Error('Not implemented'); }
}

class VectorOnlySearch extends SearchStrategy {
  constructor(store, embedder) { super(); this.store = store; this.embedder = embedder; }
  get name() { return 'vector'; }
  search(query, topK = 10) { return this.store.query(this.embedder.embed(query), topK); }
}

class BM25KeywordSearch extends SearchStrategy {
  constructor(index) { super(); this.index = index; }
  get name() { return 'bm25'; }
  search(query, topK = 10) { return this.index.search(query, topK); }
}

class HybridSearchRRF extends SearchStrategy {
  constructor(vectorSearch, keywordSearch, rrfK = 60) {
    super();
    this.vectorSearch = vectorSearch;
    this.keywordSearch = keywordSearch;
    this.rrfK = rrfK;
  }
  get name() { return 'hybrid_rrf'; }
  search(query, topK = 10) {
    const vectorResults = this.vectorSearch.search(query, topK * 2);
    const keywordResults = this.keywordSearch.search(query, topK * 2);
    const fused = new Map();
    vectorResults.forEach((r, i) => {
      r.finalScore = 1 / (this.rrfK + i + 1);
      fused.set(r.chunkId, { ...r });
    });
    keywordResults.forEach((r, i) => {
      const rrfScore = 1 / (this.rrfK + i + 1);
      const existing = fused.get(r.chunkId);
      if (existing) {
        existing.finalScore += rrfScore;
        existing.keywordScore = r.keywordScore;
      } else {
        r.finalScore = rrfScore;
        fused.set(r.chunkId, { ...r });
      }
    });
    return [...fused.values()].sort((a, b) => b.finalScore - a.finalScore).slice(0, topK);
  }
}

// ============================================================
// Chain of Responsibility: PostProcessing
// ============================================================
class PostProcessingHandler {
  setNext(handler) { this.next = handler; return handler; }
  process(results) {
    const processed = this.handle(results);
    if (this.next) return this.next.process(processed);
    return processed;
  }
  handle(results) { return results; }
}

class DeduplicationHandler extends PostProcessingHandler {
  handle(results) {
    const seen = new Set();
    return results.filter(r => { if (seen.has(r.text)) return false; seen.add(r.text); return true; });
  }
}

class ReRankingHandler extends PostProcessingHandler {
  constructor(enabled = true) { super(); this.enabled = enabled; }
  handle(results) {
    if (!this.enabled) return results;
    for (const r of results) r.finalScore *= (1 + r.vectorScore * 0.3 + r.keywordScore * 0.1);
    return results.sort((a, b) => b.finalScore - a.finalScore);
  }
}

class CitationExtractorHandler extends PostProcessingHandler {
  handle(results) {
    return results.map(r => ({ ...r, metadata: { ...r.metadata, citation: '[' + r.source + ']', is_cited: 'true' } }));
  }
}

// ============================================================
// Template Method: DocumentIngestionPipeline
// ============================================================
class DocumentIngestionPipeline {
  constructor(chunker, embedder, store, bm25) {
    this.chunker = chunker; this.embedder = embedder; this.store = store; this.bm25 = bm25;
  }
  execute(doc) {
    console.log('[Pipeline] Ingesting ' + doc.url);
    const chunks = this.preprocess(doc);
    const embeddings = this.embed(chunks);
    this.index(doc, chunks, embeddings);
    const indexed = this.postIndex(doc, chunks);
    this.notify(doc, indexed);
    console.log('[Pipeline] Done: ' + chunks.length + ' chunks');
  }
  preprocess(doc) { console.log('[Pipeline] Chunking with ' + this.chunker.name); return this.chunker.chunk(doc); }
  embed(chunks) { console.log('[Pipeline] Embedding...'); return this.embedder.embedBatch(chunks.map(c => c.text)); }
  index(doc, chunks, embeddings) {
    console.log('[Pipeline] Indexing ' + chunks.length + ' records');
    for (let i = 0; i < chunks.length; i++) {
      this.store.addRecord(chunks[i].id, embeddings[i], chunks[i].text, doc.url);
      this.bm25.addDocument(chunks[i].id, chunks[i].text);
    }
  }
  postIndex(doc, chunks) { console.log('[Pipeline] Post-index version ' + doc.version); return chunks; }
  notify(doc, chunks) { console.log('[Pipeline] Notification for ' + doc.id); }
}

class FreshnessAwarePipeline extends DocumentIngestionPipeline {
  notify(doc, chunks) {
    new IndexManager().refreshIndex('main');
    console.log('[Freshness] Updated for ' + doc.id);
  }
}

// ============================================================
// Observer
// ============================================================
class IndexObserver {
  onIndexUpdate(indexName, chunkCount) {}
}
class SearchReplicaObserver extends IndexObserver {
  onIndexUpdate(indexName, chunkCount) { console.log('[Observer] Replica reloading ' + indexName); }
}
class CacheWarmerObserver extends IndexObserver {
  onIndexUpdate(indexName, chunkCount) { console.log('[Observer] Cache warming ' + indexName); }
}
class IndexUpdateNotifier {
  constructor() { this.observers = []; }
  subscribe(obs) { this.observers.push(obs); }
  notify(indexName, chunkCount) { this.observers.forEach(o => o.onIndexUpdate(indexName, chunkCount)); }
}

// ============================================================
// Facade: SearchEngine
// ============================================================
class SearchEngine {
  constructor(strategy, postProcess, embedder) {
    this.strategy = strategy; this.postProcess = postProcess; this.embedder = embedder;
  }
  search(query, topK = 10) {
    console.log('[SearchEngine] Searching: "' + query + '"');
    let results = this.strategy.search(query, topK * 2);
    if (this.postProcess) results = this.postProcess.process(results);
    return results.slice(0, topK);
  }
  synthesize(query, results) {
    const answer = { content: '', citations: [], followUpQuestions: [], supportingResults: results };
    let text = 'Based on results about "' + query + '":\n';
    const seenSources = new Set();
    let citeIdx = 1;
    for (const r of results) {
      if (!r.text) continue;
      text += r.text.substring(0, 100) + ' [' + citeIdx + ']\n';
      if (!seenSources.has(r.source)) {
        answer.citations.push('[' + citeIdx + '] ' + r.source);
        seenSources.add(r.source);
      }
      citeIdx++;
    }
    answer.content = text;
    answer.followUpQuestions = [
      'Tell me more about ' + query,
      'Latest developments in ' + query + '?',
      'How does ' + query + ' compare?'
    ];
    return answer;
  }
  setSearchStrategy(strategy) { this.strategy = strategy; }
}

// ============================================================
// Decorator
// ============================================================
class PipelineDecorator extends DocumentIngestionPipeline {}
class LoggingPipelineDecorator extends PipelineDecorator {
  execute(doc) {
    const start = Date.now();
    console.log('[LogDecorator] Start ' + doc.id);
    super.execute(doc);
    console.log('[LogDecorator] Done in ' + (Date.now() - start) + 'ms');
  }
}

// ============================================================
// Demo
// ============================================================
async function main() {
  console.log('=== RAG Search Engine Demo ===\n');
  const store = new VectorStore();
  const bm25 = new BM25Index();
  const embedder = new OpenAIEmbeddingProvider();

  const fixedChunker = new FixedSizeChunking(200, 20);
  const semanticChunker = new SemanticChunking(0.6);
  const recursiveChunker = new RecursiveTokenChunking(100, 20);

  console.log('--- Ingestion ---');
  const pipeline = new LoggingPipelineDecorator(
    new FreshnessAwarePipeline(fixedChunker, embedder, store, bm25));
  pipeline.execute({ id: 'doc_1', url: 'https://example.com/rag', version: 1,
    content: 'Retrieval Augmented Generation combines retrieval and generation. It enhances LLMs. RAG reduces hallucinations.',
    contentType: 'text', crawledAt: new Date() });

  const semanticPipeline = new DocumentIngestionPipeline(semanticChunker, embedder, store, bm25);
  semanticPipeline.execute({ id: 'doc_2', url: 'https://example.com/vectors', version: 1,
    content: 'Vector databases store embeddings. They enable similarity search. Pinecone is managed. Weaviate is open source.',
    contentType: 'text', crawledAt: new Date() });

  console.log('\n--- Search ---');
  const dedup = new DeduplicationHandler();
  const rerank = new ReRankingHandler(true);
  const cite = new CitationExtractorHandler();
  dedup.setNext(rerank).setNext(cite);

  const vectorOnly = new VectorOnlySearch(store, embedder);
  const bm25Only = new BM25KeywordSearch(bm25);
  const hybrid = new HybridSearchRRF(vectorOnly, bm25Only, 60);

  const engine = new SearchEngine(hybrid, dedup, embedder);
  console.log('--- Hybrid search ---');
  let results = engine.search('RAG vector search', 5);
  results.forEach(r => console.log('  Score=' + r.finalScore.toFixed(4) + ' ' + (r.text || '').substring(0, 50)));

  console.log('\n--- Answer synthesis ---');
  const answer = engine.synthesize('vector databases', results);
  console.log(answer.content.substring(0, 200) + '...');
  console.log('Citations:', answer.citations.join(', '));

  console.log('\n--- Strategy swap ---');
  engine.setSearchStrategy(vectorOnly);
  engine.search('vector search', 3).forEach(r => console.log('  Vector: ' + r.vectorScore));

  console.log('\n--- Observer notification ---');
  const notifier = new IndexUpdateNotifier();
  notifier.subscribe(new SearchReplicaObserver());
  notifier.subscribe(new CacheWarmerObserver());
  notifier.notify('main', 42);

  console.log('\n=== Demo complete ===');
}
main();
```

### TypeScript Implementation

```typescript
// ============================================================
// rag-search-engine.ts — TypeScript RAG Search Engine
// ============================================================
import * as crypto from 'crypto';

// ============================================================
// Types
// ============================================================
interface Document {
  id: string;
  url: string;
  content: string;
  contentType: string;
  crawledAt: Date;
  version: number;
}

interface Chunk {
  id: string;
  documentId: string;
  text: string;
  index: number;
  tokenCount: number;
}

interface SearchResult {
  chunkId: string;
  text: string;
  source: string;
  vectorScore: number;
  keywordScore: number;
  finalScore: number;
  metadata: Record<string, string>;
}

interface Answer {
  content: string;
  citations: string[];
  followUpQuestions: string[];
  supportingResults: SearchResult[];
}

// ============================================================
// Singleton: EmbeddingCache
// ============================================================
class EmbeddingCache {
  private static _instance: EmbeddingCache;
  private cache = new Map<string, number[]>();
  private maxSize = 10000;

  static getInstance(): EmbeddingCache {
    if (!EmbeddingCache._instance) EmbeddingCache._instance = new EmbeddingCache();
    return EmbeddingCache._instance;
  }
  get(text: string): number[] | null { return this.cache.get(text) ?? null; }
  set(text: string, embedding: number[]): void {
    if (this.cache.size >= this.maxSize) this.cache.clear();
    this.cache.set(text, embedding);
  }
}

// ============================================================
// Singleton: IndexManager
// ============================================================
class IndexManager {
  private static _instance: IndexManager;
  private indices = new Map<string, number>();
  static getInstance(): IndexManager {
    if (!IndexManager._instance) IndexManager._instance = new IndexManager();
    return IndexManager._instance;
  }
  registerIndex(name: string): void { this.indices.set(name, Date.now()); }
  lastUpdated(name: string): number | undefined { return this.indices.get(name); }
  refreshIndex(name: string): void {
    this.indices.set(name, Date.now());
    console.log(`[IndexManager] Refreshed: ${name}`);
  }
}

// ============================================================
// Vector Store
// ============================================================
class VectorStore {
  private records = new Map<string, { embedding: number[]; text: string; source: string }>();
  addRecord(chunkId: string, embedding: number[], text: string, source: string): void {
    this.records.set(chunkId, { embedding, text, source });
  }
  private cosineSimilarity(a: number[], b: number[]): number {
    let dot = 0, na = 0, nb = 0;
    for (let i = 0; i < a.length; i++) {
      dot += a[i] * b[i]; na += a[i] * a[i]; nb += b[i] * b[i];
    }
    return dot / (Math.sqrt(na) * Math.sqrt(nb) + 1e-10);
  }
  query(queryEmbedding: number[], topK: number = 10): SearchResult[] {
    const scored: SearchResult[] = [];
    for (const [id, rec] of this.records) {
      const sim = this.cosineSimilarity(queryEmbedding, rec.embedding);
      scored.push({ chunkId: id, text: rec.text, source: rec.source, vectorScore: sim, keywordScore: 0, finalScore: sim, metadata: {} });
    }
    return scored.sort((a, b) => b.finalScore - a.finalScore).slice(0, topK);
  }
  get size(): number { return this.records.size; }
}

// ============================================================
// BM25 Index
// ============================================================
class BM25Index {
  private docTokens = new Map<string, string[]>();
  private termFreq = new Map<string, Map<string, number>>();
  private totalTerms = 0;
  private tokenize(text: string): string[] { return text.toLowerCase().match(/[a-z0-9]+/g) || []; }
  addDocument(chunkId: string, text: string): void {
    const tokens = this.tokenize(text);
    this.docTokens.set(chunkId, tokens);
    for (const t of tokens) {
      if (!this.termFreq.has(t)) this.termFreq.set(t, new Map());
      const tf = this.termFreq.get(t)!;
      tf.set(chunkId, (tf.get(chunkId) || 0) + 1);
      this.totalTerms++;
    }
  }
  private avgDocLen(): number {
    if (this.docTokens.size === 0) return 100;
    let total = 0;
    for (const [, toks] of this.docTokens) total += toks.length;
    return total / this.docTokens.size;
  }
  private computeIDF(term: string): number {
    const tf = this.termFreq.get(term);
    if (!tf) return 0;
    return Math.log((this.docTokens.size - tf.size + 0.5) / (tf.size + 0.5) + 1);
  }
  search(query: string, topK: number = 10): SearchResult[] {
    const queryTokens = this.tokenize(query);
    const scores = new Map<string, number>();
    const avgdl = this.avgDocLen();
    for (const qt of queryTokens) {
      const idf = this.computeIDF(qt);
      const tf = this.termFreq.get(qt) || new Map();
      for (const [docId, freq] of tf) {
        const docLen = (this.docTokens.get(docId) || []).length;
        const bm25Score = idf * (freq * 1.5) / (freq + 1.5 * (1 - 0.75 + 0.75 * docLen / avgdl));
        scores.set(docId, (scores.get(docId) || 0) + bm25Score);
      }
    }
    return [...scores.entries()]
      .sort((a, b) => b[1] - a[1])
      .slice(0, topK)
      .map(([chunkId, score]) => ({
        chunkId, text: '', source: '', vectorScore: 0, keywordScore: score, finalScore: score, metadata: {}
      }));
  }
}

// ============================================================
// Strategy: EmbeddingProvider
// ============================================================
interface IEmbeddingProvider {
  readonly name: string;
  embed(text: string): number[];
  embedBatch(texts: string[]): number[][];
  readonly dimensions: number;
}

class OpenAIEmbeddingProvider implements IEmbeddingProvider {
  readonly name = 'openai';
  readonly dimensions = 1536;
  embed(text: string): number[] {
    const cache = EmbeddingCache.getInstance();
    const cached = cache.get(text);
    if (cached) return cached;
    const emb = Array.from({ length: this.dimensions }, (_, i) => {
      const h = crypto.createHash('sha256').update(text + '_openai_' + i).digest();
      return (h.readUInt32BE(0) % 100000) / 100000;
    });
    const norm = Math.sqrt(emb.reduce((s, v) => s + v * v, 0));
    const normalized = emb.map(v => v / norm);
    cache.set(text, normalized);
    return normalized;
  }
  embedBatch(texts: string[]): number[][] { return texts.map(t => this.embed(t)); }
}

class CohereEmbeddingProvider implements IEmbeddingProvider {
  readonly name = 'cohere';
  readonly dimensions = 1024;
  embed(text: string): number[] {
    const cache = EmbeddingCache.getInstance();
    const cached = cache.get(text);
    if (cached) return cached;
    const emb = Array.from({ length: this.dimensions }, (_, i) => {
      const h = crypto.createHash('sha256').update(text + '_cohere_' + i).digest();
      return (h.readUInt32BE(0) % 50000) / 50000;
    });
    const norm = Math.sqrt(emb.reduce((s, v) => s + v * v, 0));
    const normalized = emb.map(v => v / norm);
    cache.set(text, normalized);
    return normalized;
  }
  embedBatch(texts: string[]): number[][] { return texts.map(t => this.embed(t)); }
}

// ============================================================
// Strategy: ChunkingStrategy
// ============================================================
interface IChunkingStrategy {
  readonly name: string;
  chunk(doc: Document): Chunk[];
}

class FixedSizeChunking implements IChunkingStrategy {
  readonly name = 'fixed';
  constructor(private chunkSize: number = 500, private overlap: number = 50) {}
  chunk(doc: Document): Chunk[] {
    const chunks: Chunk[] = [];
    let pos = 0, idx = 0;
    while (pos < doc.content.length) {
      const end = Math.min(pos + this.chunkSize, doc.content.length);
      const text = doc.content.slice(pos, end);
      chunks.push({ id: `${doc.id}_chunk_${idx}`, documentId: doc.id, text, index: idx++, tokenCount: Math.floor(text.length / 5) });
      pos += this.chunkSize - this.overlap;
    }
    return chunks;
  }
}

class SemanticChunking implements IChunkingStrategy {
  readonly name = 'semantic';
  constructor(private threshold: number = 0.7) {}
  private splitSentences(text: string): string[] { return text.split(/(?<=[.!?])\s+/).filter(Boolean); }
  private wordSet(text: string): Set<string> { return new Set(text.toLowerCase().match(/[a-z0-9]+/g) || []); }
  private sentenceSimilarity(a: string, b: string): number {
    const wa = this.wordSet(a), wb = this.wordSet(b);
    let intersection = 0;
    for (const w of wa) if (wb.has(w)) intersection++;
    const union = wa.size + wb.size - intersection;
    return union > 0 ? intersection / union : 0;
  }
  chunk(doc: Document): Chunk[] {
    const sentences = this.splitSentences(doc.content);
    const chunks: Chunk[] = [];
    let current = '', idx = 0;
    for (const sentence of sentences) {
      if (!current) { current = sentence; continue; }
      const sim = this.sentenceSimilarity(current, sentence);
      if (sim > this.threshold || current.length + sentence.length < 100) {
        current += ' ' + sentence;
      } else {
        chunks.push({ id: `${doc.id}_chunk_${idx}`, documentId: doc.id, text: current, index: idx++, tokenCount: Math.floor(current.length / 5) });
        current = sentence;
      }
    }
    if (current) chunks.push({ id: `${doc.id}_chunk_${idx}`, documentId: doc.id, text: current, index: idx++, tokenCount: Math.floor(current.length / 5) });
    return chunks;
  }
}

class RecursiveTokenChunking implements IChunkingStrategy {
  readonly name = 'recursive';
  constructor(private maxTokens: number = 512, private overlap: number = 50) {}
  chunk(doc: Document): Chunk[] {
    const paragraphs = doc.content.split(/\n\s*\n/).filter(Boolean);
    const chunks: Chunk[] = [];
    let current = '', currentTokens = 0, idx = 0;
    for (const p of paragraphs) {
      const pTokens = Math.floor(p.length / 5);
      if (currentTokens + pTokens > this.maxTokens && current) {
        chunks.push({ id: `${doc.id}_chunk_${idx}`, documentId: doc.id, text: current, index: idx++, tokenCount: currentTokens });
        current = current.slice(-Math.min(current.length, this.overlap * 5));
        currentTokens = Math.floor(current.length / 5);
      }
      current += (current ? '\n' : '') + p;
      currentTokens += pTokens;
    }
    if (current) chunks.push({ id: `${doc.id}_chunk_${idx}`, documentId: doc.id, text: current, index: idx++, tokenCount: currentTokens });
    return chunks;
  }
}

// ============================================================
// Strategy: SearchStrategy
// ============================================================
interface ISearchStrategy {
  readonly name: string;
  search(query: string, topK: number): SearchResult[];
}

class VectorOnlySearch implements ISearchStrategy {
  readonly name = 'vector';
  constructor(private store: VectorStore, private embedder: IEmbeddingProvider) {}
  search(query: string, topK: number = 10): SearchResult[] {
    return this.store.query(this.embedder.embed(query), topK);
  }
}

class BM25KeywordSearch implements ISearchStrategy {
  readonly name = 'bm25';
  constructor(private index: BM25Index) {}
  search(query: string, topK: number = 10): SearchResult[] { return this.index.search(query, topK); }
}

class HybridSearchRRF implements ISearchStrategy {
  readonly name = 'hybrid_rrf';
  constructor(private vectorSearch: VectorOnlySearch, private keywordSearch: BM25KeywordSearch, private rrfK: number = 60) {}
  search(query: string, topK: number = 10): SearchResult[] {
    const vectorResults = this.vectorSearch.search(query, topK * 2);
    const keywordResults = this.keywordSearch.search(query, topK * 2);
    const fused = new Map<string, SearchResult>();
    vectorResults.forEach((r, i) => {
      r.finalScore = 1 / (this.rrfK + i + 1);
      fused.set(r.chunkId, { ...r });
    });
    keywordResults.forEach((r, i) => {
      const rrfScore = 1 / (this.rrfK + i + 1);
      const existing = fused.get(r.chunkId);
      if (existing) {
        existing.finalScore += rrfScore;
        existing.keywordScore = r.keywordScore;
      } else {
        r.finalScore = rrfScore;
        fused.set(r.chunkId, { ...r });
      }
    });
    return [...fused.values()].sort((a, b) => b.finalScore - a.finalScore).slice(0, topK);
  }
}

// ============================================================
// Chain of Responsibility: PostProcessing
// ============================================================
abstract class PostProcessingHandler {
  protected next: PostProcessingHandler | null = null;
  setNext(handler: PostProcessingHandler): PostProcessingHandler { this.next = handler; return handler; }
  process(results: SearchResult[]): SearchResult[] {
    const processed = this.handle(results);
    return this.next ? this.next.process(processed) : processed;
  }
  protected abstract handle(results: SearchResult[]): SearchResult[];
}

class DeduplicationHandler extends PostProcessingHandler {
  protected handle(results: SearchResult[]): SearchResult[] {
    const seen = new Set<string>();
    return results.filter(r => { if (seen.has(r.text)) return false; seen.add(r.text); return true; });
  }
}

class ReRankingHandler extends PostProcessingHandler {
  constructor(private enabled: boolean = true) { super(); }
  protected handle(results: SearchResult[]): SearchResult[] {
    if (!this.enabled) return results;
    for (const r of results) r.finalScore *= (1 + r.vectorScore * 0.3 + r.keywordScore * 0.1);
    return results.sort((a, b) => b.finalScore - a.finalScore);
  }
}

class CitationExtractor extends PostProcessingHandler {
  protected handle(results: SearchResult[]): SearchResult[] {
    return results.map(r => ({ ...r, metadata: { ...r.metadata, citation: `[${r.source}]`, is_cited: 'true' } }));
  }
}

// ============================================================
// Template Method: DocumentIngestionPipeline
// ============================================================
class DocumentIngestionPipeline {
  constructor(
    protected chunker: IChunkingStrategy,
    protected embedder: IEmbeddingProvider,
    protected store: VectorStore,
    protected bm25: BM25Index
  ) {}
  execute(doc: Document): void {
    console.log(`[Pipeline] Ingesting ${doc.url}`);
    const chunks = this.preprocess(doc);
    const embeddings = this.embed(chunks);
    this.index(doc, chunks, embeddings);
    this.postIndex(doc, chunks);
    this.notify(doc, chunks);
    console.log(`[Pipeline] Done: ${chunks.length} chunks`);
  }
  protected preprocess(doc: Document): Chunk[] {
    console.log(`[Pipeline] Chunking with ${this.chunker.name}`);
    return this.chunker.chunk(doc);
  }
  protected embed(chunks: Chunk[]): number[][] {
    console.log(`[Pipeline] Embedding...`);
    return this.embedder.embedBatch(chunks.map(c => c.text));
  }
  protected index(doc: Document, chunks: Chunk[], embeddings: number[][]): void {
    console.log(`[Pipeline] Indexing ${chunks.length} records`);
    for (let i = 0; i < chunks.length; i++) {
      this.store.addRecord(chunks[i].id, embeddings[i], chunks[i].text, doc.url);
      this.bm25.addDocument(chunks[i].id, chunks[i].text);
    }
  }
  protected postIndex(doc: Document, chunks: Chunk[]): void {
    console.log(`[Pipeline] Post-index v${doc.version}`);
  }
  protected notify(doc: Document, chunks: Chunk[]): void {
    console.log(`[Pipeline] Notification for ${doc.id}`);
  }
}

// ============================================================
// Observer
// ============================================================
interface IIndexObserver {
  onIndexUpdate(indexName: string, chunkCount: number): void;
}
class SearchReplicaObserver implements IIndexObserver {
  onIndexUpdate(indexName: string, chunkCount: number): void {
    console.log(`[Observer] Replica reloading ${indexName} (${chunkCount} chunks)`);
  }
}
class CacheWarmerObserver implements IIndexObserver {
  onIndexUpdate(indexName: string, chunkCount: number): void {
    console.log(`[Observer] Cache warming for ${indexName}`);
  }
}
class IndexUpdateNotifier {
  private observers: IIndexObserver[] = [];
  subscribe(obs: IIndexObserver): void { this.observers.push(obs); }
  notify(indexName: string, chunkCount: number): void {
    this.observers.forEach(o => o.onIndexUpdate(indexName, chunkCount));
  }
}

// ============================================================
// Facade: SearchEngine
// ============================================================
class SearchEngine {
  constructor(
    private strategy: ISearchStrategy,
    private postProcess: PostProcessingHandler | null,
    private embedder: IEmbeddingProvider
  ) {}
  search(query: string, topK: number = 10): SearchResult[] {
    console.log(`[SearchEngine] "${query}"`);
    let results = this.strategy.search(query, topK * 2);
    if (this.postProcess) results = this.postProcess.process(results);
    return results.slice(0, topK);
  }
  synthesize(query: string, results: SearchResult[]): Answer {
    let text = `Based on results about "${query}":\n`;
    const seenSources = new Set<string>();
    const citations: string[] = [];
    let citeIdx = 1;
    for (const r of results) {
      if (!r.text) continue;
      text += `${r.text.substring(0, 100)} [${citeIdx}]\n`;
      if (!seenSources.has(r.source)) { citations.push(`[${citeIdx}] ${r.source}`); seenSources.add(r.source); }
      citeIdx++;
    }
    return {
      content: text, citations,
      followUpQuestions: [`Tell me more about ${query}`, `Latest in ${query}?`, `Compare ${query}`],
      supportingResults: results
    };
  }
  setSearchStrategy(strategy: ISearchStrategy): void { this.strategy = strategy; }
}

// ============================================================
// Decorator
// ============================================================
class LoggingPipelineDecorator extends DocumentIngestionPipeline {
  execute(doc: Document): void {
    const start = Date.now();
    console.log(`[LogDecorator] Start ${doc.id}`);
    super.execute(doc);
    console.log(`[LogDecorator] Done in ${Date.now() - start}ms`);
  }
}

// ============================================================
// Demo
// ============================================================
async function main(): Promise<void> {
  console.log('=== RAG Search Engine (TypeScript) ===\n');
  const store = new VectorStore();
  const bm25 = new BM25Index();
  const embedder = new OpenAIEmbeddingProvider();
  const pipeline = new LoggingPipelineDecorator(new DocumentIngestionPipeline(
    new FixedSizeChunking(200, 20), embedder, store, bm25));
  pipeline.execute({ id: 'doc1', url: 'https://x.com/rag', version: 1,
    content: 'RAG combines retrieval with generation. It reduces hallucinations in LLMs. Vector search finds relevant docs.',
    contentType: 'text', crawledAt: new Date() });

  const dedup = new DeduplicationHandler();
  const rerank = new ReRankingHandler(true);
  dedup.setNext(rerank).setNext(new CitationExtractor());
  const engine = new SearchEngine(new HybridSearchRRF(new VectorOnlySearch(store, embedder), new BM25KeywordSearch(bm25), 60), dedup, embedder);
  const results = engine.search('RAG retrieval', 5);
  results.forEach(r => console.log(` ${r.finalScore.toFixed(4)}: ${(r.text || '').substring(0, 60)}`));
  const answer = engine.synthesize('RAG', results);
  console.log(`\nAnswer: ${answer.content.substring(0, 200)}...`);
  console.log(`Citations: ${answer.citations.join(', ')}`);
}
main();
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant API as Search API
    participant Engine as SearchEngine
    participant Strategy as SearchStrategy
    participant Rerank as PostProcess Chain
    participant Embedder as Embedding Provider
    participant VectorDB as Vector Store
    participant BM25 as BM25 Index
    participant Synthesizer as Answer Synthesizer

    User->>API: GET /search?q=what+is+RAG
    API->>Engine: search("what is RAG", topK=10)

    Engine->>Strategy: search(query)
    Strategy->>Embedder: embed(query)
    Embedder-->>Strategy: query embedding

    Strategy->>VectorDB: query(embedding)
    VectorDB-->>Strategy: vector results (score, text, source)

    Strategy->>BM25: search(query tokens)
    BM25-->>Strategy: keyword results (score, docId)

    Strategy->>Strategy: RRF fusion (vector + keyword)
    Strategy-->>Engine: fused results

    Engine->>Rerank: process(results)
    Rerank->>DeduplicationHandler: remove duplicates
    DeduplicationHandler->>ReRankingHandler: boost scores
    ReRankingHandler->>CitationExtractor: add source citations
    CitationExtractor-->>Engine: processed results

    Engine->>Synthesizer: synthesize(query, results)
    Synthesizer-->>Engine: Answer { text, citations, followUps }

    Engine-->>API: SearchResponse { results, answer, citations }
    API-->>User: JSON { query, answer, sources, follow_up_questions }
```

---

## Extensibility

| Extension Point | Mechanism | Example |
|---|---|---|
| **New chunking strategy** | Implement `IChunkingStrategy` | Add `MarkdownHeaderChunking`, `CodeSplitChunking` |
| **New embedding provider** | Implement `IEmbeddingProvider` | Add `VoyageEmbed`, `JinaEmbed`, `GoogleEmbed` |
| **New search strategy** | Implement `ISearchStrategy` | Add `DenseOnly`, `SparseOnly`, `LearnedSparse` |
| **New post-processing** | Extend `PostProcessingHandler` | Add `LLMReRanker`, `DateFilter`, `DomainFilter` |
| **Pipeline customization** | Override Template Method hooks | Add `validateSource`, `extractMetadata` in `preprocess` |
| **New index observer** | Implement `IIndexObserver` | Add `SlackNotifier`, `MetricsCollector` |
| **Multi-modal support** | Extend `EmbeddingProvider` | Add `ImageEmbeddingProvider` for visual search |
