# ChatGPT / LLM Service — Large Language Model Serving Platform

## Problem Statement

Build a scalable platform that serves large language models (LLMs) to end users. The platform must handle multi-turn conversations, support multiple model providers (GPT-4, GPT-3.5, Claude, Llama), implement Retrieval-Augmented Generation (RAG) pipelines, enforce rate limits per user/tier, moderate content, stream responses in real-time, and allow conversation history export. The system must be extensible to new model providers and RAG strategies without modifying core orchestration logic.

---

## Requirements

### Functional
- Multi-turn conversation with context window management
- Streaming responses via SSE / WebSocket
- Prompt history storage and retrieval
- RAG pipeline: ingest documents → embed → store in vector DB → retrieve on query
- Model routing: select provider/model based on user tier, cost, capability
- Token counting and cost tracking
- Content moderation (toxicity, PII, relevancy) pre- and post-generation
- Conversation export (JSON, Markdown)
- Rate limiting per user, tier, and API key

### Non-functional
- <500ms median time-to-first-token for cached responses
- Horizontal scaling for concurrent users
- Pluggable model providers and RAG strategies
- Graceful degradation when a provider fails
- Transparent caching of common queries

---

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `User` | End-user with tier (free, pro, enterprise) |
| `Conversation` | Multi-turn message thread |
| `Message` | Single turn (role, content, tokens, timestamp) |
| `ModelProvider` | Abstraction over LLM backend (GPT-4, Claude, etc.) |
| `RAGStrategy` | Algorithm for retrieval-augmented generation |
| `Document` | Ingested source with chunks and embeddings |
| `Chunk` | Segmented piece of a document with vector embedding |
| `ModerationResult` | Outcome of content moderation checks |
| `RateLimitBucket` | Token-bucket state per user/tier |

---

## Class Diagram

```mermaid
classDiagram
    class User {
        -string id
        -string tier
        -int monthlyTokens
        +canAccessModel(model) bool
    }

    class Conversation {
        -string id
        -string userId
        -Message[] messages
        -int totalTokens
        +addMessage(msg)
        +snapshot() Memento
        +restore(memento)
    }

    class Message {
        -string role
        -string content
        -int tokens
        -timestamp createdAt
    }

    class Memento {
        -Message[] state
    }

    class ModelProvider {
        <<interface>>
        +generate(prompt, context) Response
        +stream(prompt, context) EventEmitter
        +countTokens(text) int
    }

    class GPT4Provider {
        +generate(prompt, context) Response
        +stream(prompt, context) EventEmitter
    }

    class ClaudeProvider {
        +generate(prompt, context) Response
        +stream(prompt, context) EventEmitter
    }

    class LlamaProvider {
        +generate(prompt, context) Response
        +stream(prompt, context) EventEmitter
    }

    class RAGStrategy {
        <<interface>>
        +retrieve(query) Context
        +augmentPrompt(prompt, context) string
    }

    class SimpleRAG {
        +retrieve(query) Context
    }

    class HyDERAG {
        +retrieve(query) Context
    }

    class AgenticRAG {
        +retrieve(query) Context
    }

    class ModerationHandler {
        <<interface>>
        +check(text) ModerationResult
        +setNext(handler)
    }

    class ToxicityFilter {
        +check(text) ModerationResult
    }

    class PIIFilter {
        +check(text) ModerationResult
    }

    class RelevancyFilter {
        +check(text) ModerationResult
    }

    class ResponseStream {
        -subscribers Observer[]
        +subscribe(obs)
        +unsubscribe(obs)
        +emit(token)
        +complete()
    }

    class StreamSubscriber {
        <<interface>>
        +onToken(token)
        +onComplete()
        +onError(err)
    }

    class LLMResponseCache {
        -cache Map
        +get(key) Response
        +set(key, response)
    }

    class VectorStoreConnection {
        -instance VectorStoreConnection
        +getInstance() VectorStoreConnection
        +query(embedding) Result[]
        +upsert(embedding, metadata)
    }

    class TokenCounter {
        -instance TokenCounter
        +count(text) int
        +estimateCost(tokens, model) float
    }

    class ModelRouter {
        +route(user, task) ModelProvider
    }

    class RateLimiter {
        +allow(user) bool
        +consume(user, tokens)
    }

    class LLMOrchestrator {
        -providers ModelProvider[]
        -rag RAGStrategy
        -moderation ModerationHandler
        -cache LLMResponseCache
        -limiter RateLimiter
        -counter TokenCounter
        +chat(user, conversation, query) void
    }

    LLMOrchestrator --> ModelProvider : uses
    LLMOrchestrator --> RAGStrategy : uses
    LLMOrchestrator --> ModerationHandler : uses chain
    LLMOrchestrator --> ResponseStream : emits via
    LLMOrchestrator --> LLMResponseCache : checks
    LLMOrchestrator --> RateLimiter : enforces
    LLMOrchestrator --> TokenCounter : counts
    ModelProvider <|.. GPT4Provider
    ModelProvider <|.. ClaudeProvider
    ModelProvider <|.. LlamaProvider
    RAGStrategy <|.. SimpleRAG
    RAGStrategy <|.. HyDERAG
    RAGStrategy <|.. AgenticRAG
    ModerationHandler <|.. ToxicityFilter
    ModerationHandler <|.. PIIFilter
    ModerationHandler <|.. RelevancyFilter
    ResponseStream o-- StreamSubscriber
    Conversation --> Memento : creates
    VectorStoreConnection --> VectorStoreConnection : singleton
    TokenCounter --> TokenCounter : singleton
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | ModelProvider | Swap LLM backends (GPT-4, Claude, Llama) without changing orchestration |
| **Strategy** | RAGStrategy | Swap retrieval strategies (simple vector, HyDE, agentic) |
| **Observer** | ResponseStream | Push streaming tokens to multiple subscribers (SSE, WebSocket, logging) |
| **Chain of Responsibility** | ModerationPipeline | Run toxicity → PII → relevancy filters in sequence; any can reject |
| **Decorator** | LLMServiceDecorator | Wrap LLM calls with logging, token tracking, caching transparently |
| **Memento** | Conversation | Snapshot/restore conversation state for undo, branching, rollback |
| **Proxy** | LLMResponseCache | Intercept requests and serve cached responses for identical queries |
| **Command** | Async RAG job queue | Queue expensive document ingestion/embedding as command objects |
| **Singleton** | VectorStoreConnection | Single connection pool to Pinecone/Weaviate/Chroma |
| **Singleton** | TokenCounter | Single tokenizer instance (loaded model) for consistent counting |

---

## Implementation

### C++ Implementation

```cpp
// ============================================================
// chatgpt_service.cpp — C++ LLM Service with all patterns
// ============================================================
#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <memory>
#include <functional>
#include <any>
#include <sstream>
#include <chrono>
#include <queue>
#include <mutex>
#include <algorithm>
#include <thread>
#include <variant>

// Forward declarations
class Message;
class Conversation;
class Response;

// ============================================================
// Singleton: TokenCounter
// ============================================================
class TokenCounter {
public:
    static TokenCounter& instance() {
        static TokenCounter inst;
        return inst;
    }
    int count(const std::string& text) {
        // Simplified: count whitespace-delimited tokens
        int n = 0;
        bool inWord = false;
        for (char c : text) {
            if (std::isspace(c)) {
                inWord = false;
            } else if (!inWord) {
                inWord = true;
                n++;
            }
        }
        return n;
    }
    double estimateCost(int tokens, const std::string& model) {
        static std::map<std::string, double> rates = {
            {"gpt4", 0.03}, {"gpt3.5", 0.002}, {"claude", 0.015}, {"llama", 0.001}
        };
        auto it = rates.find(model);
        return (it != rates.end() ? it->second : 0.01) * (tokens / 1000.0);
    }

private:
    TokenCounter() = default;
};

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
struct VectorRecord {
    std::string id;
    std::vector<double> embedding;
    std::string metadata;
    double score;
};

class VectorStoreConnection {
public:
    static VectorStoreConnection& instance() {
        static VectorStoreConnection inst;
        return inst;
    }
    std::vector<VectorRecord> query(const std::vector<double>& embedding, int topK) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<VectorRecord> results;
        // Simplification: return mock results
        for (int i = 0; i < topK && i < records_.size(); ++i) {
            results.push_back(records_[i]);
        }
        return results;
    }
    void upsert(const std::string& id, const std::vector<double>& embedding, const std::string& metadata) {
        std::lock_guard<std::mutex> lock(mtx_);
        records_.push_back({id, embedding, metadata, 0.0});
    }
private:
    VectorStoreConnection() = default;
    std::vector<VectorRecord> records_;
    std::mutex mtx_;
};

// ============================================================
// Memento: Conversation checkpoint
// ============================================================
struct MessageData {
    std::string role;
    std::string content;
    int tokens;
    std::chrono::system_clock::time_point timestamp;
};

class ConversationMemento {
public:
    explicit ConversationMemento(std::vector<MessageData> state) : state_(std::move(state)) {}
    std::vector<MessageData> getState() const { return state_; }
private:
    std::vector<MessageData> state_;
};

// ============================================================
// Response value type
// ============================================================
class Response {
public:
    std::string content;
    int tokensUsed;
    std::string model;
    std::vector<std::string> sources;

    static Response empty() { return {"", 0, "", {}}; }
};

// ============================================================
// Observer: Stream subscriber
// ============================================================
class StreamSubscriber {
public:
    virtual ~StreamSubscriber() = default;
    virtual void onToken(const std::string& token) = 0;
    virtual void onComplete() = 0;
    virtual void onError(const std::string& err) = 0;
};

// Concrete SSE subscriber
class SSESubscriber : public StreamSubscriber {
public:
    void onToken(const std::string& token) override {
        std::cout << "data: " << token << "\n\n" << std::flush;
    }
    void onComplete() override {
        std::cout << "data: [DONE]\n\n" << std::flush;
    }
    void onError(const std::string& err) override {
        std::cout << "event: error\ndata: " << err << "\n\n" << std::flush;
    }
};

class WebSocketSubscriber : public StreamSubscriber {
public:
    void onToken(const std::string& token) override {
        std::cout << "[WS send]: " << token << std::endl;
    }
    void onComplete() override {
        std::cout << "[WS]: stream complete" << std::endl;
    }
    void onError(const std::string& err) override {
        std::cout << "[WS error]: " << err << std::endl;
    }
};

// ============================================================
// Observer: ResponseStream (Observable)
// ============================================================
class ResponseStream {
public:
    void subscribe(std::shared_ptr<StreamSubscriber> sub) {
        subscribers_.push_back(sub);
    }
    void unsubscribe(std::shared_ptr<StreamSubscriber> sub) {
        subscribers_.erase(
            std::remove(subscribers_.begin(), subscribers_.end(), sub),
            subscribers_.end()
        );
    }
    void emit(const std::string& token) {
        for (auto& s : subscribers_) s->onToken(token);
    }
    void complete() {
        for (auto& s : subscribers_) s->onComplete();
    }
    void error(const std::string& err) {
        for (auto& s : subscribers_) s->onError(err);
    }
private:
    std::vector<std::shared_ptr<StreamSubscriber>> subscribers_;
};

// ============================================================
// Strategy: ModelProvider
// ============================================================
class ModelProvider {
public:
    virtual ~ModelProvider() = default;
    virtual std::string name() const = 0;
    virtual Response generate(const std::string& prompt, const std::vector<MessageData>& context) = 0;
    virtual std::shared_ptr<ResponseStream> stream(const std::string& prompt, const std::vector<MessageData>& context) = 0;
    virtual int countTokens(const std::string& text) = 0;
};

class GPT4Provider : public ModelProvider {
public:
    std::string name() const override { return "gpt4"; }
    Response generate(const std::string& prompt, const std::vector<MessageData>& context) override {
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
        Response r;
        r.content = "GPT-4: " + prompt.substr(0, 50) + "...";
        r.tokensUsed = TokenCounter::instance().count(prompt);
        r.model = "gpt4";
        return r;
    }
    std::shared_ptr<ResponseStream> stream(const std::string& prompt, const std::vector<MessageData>& context) override {
        auto stream = std::make_shared<ResponseStream>();
        std::thread([stream, prompt]() {
            std::string response = "GPT-4 streaming response to: " + prompt;
            for (size_t i = 0; i < response.size(); i += 5) {
                stream->emit(response.substr(i, 5));
                std::this_thread::sleep_for(std::chrono::milliseconds(30));
            }
            stream->complete();
        }).detach();
        return stream;
    }
    int countTokens(const std::string& text) override {
        return TokenCounter::instance().count(text);
    }
};

class ClaudeProvider : public ModelProvider {
public:
    std::string name() const override { return "claude"; }
    Response generate(const std::string& prompt, const std::vector<MessageData>& context) override {
        std::this_thread::sleep_for(std::chrono::milliseconds(350));
        Response r;
        r.content = "Claude: " + prompt.substr(0, 40) + "...";
        r.tokensUsed = TokenCounter::instance().count(prompt);
        r.model = "claude";
        return r;
    }
    std::shared_ptr<ResponseStream> stream(const std::string& prompt, const std::vector<MessageData>& context) override {
        auto stream = std::make_shared<ResponseStream>();
        std::thread([stream, prompt]() {
            std::string response = "Claude thoughtful response about: " + prompt;
            for (size_t i = 0; i < response.size(); i += 3) {
                stream->emit(response.substr(i, 3));
                std::this_thread::sleep_for(std::chrono::milliseconds(20));
            }
            stream->complete();
        }).detach();
        return stream;
    }
    int countTokens(const std::string& text) override {
        return TokenCounter::instance().count(text);
    }
};

// ============================================================
// Strategy: RAGStrategy
// ============================================================
struct RAGContext {
    std::vector<std::string> chunks;
    std::vector<std::string> sources;
    double relevanceScore;
};

class RAGStrategy {
public:
    virtual ~RAGStrategy() = default;
    virtual std::string name() const = 0;
    virtual RAGContext retrieve(const std::string& query) = 0;
    virtual std::string augmentPrompt(const std::string& originalPrompt, const RAGContext& ctx) = 0;
};

class SimpleRAG : public RAGStrategy {
public:
    std::string name() const override { return "simple"; }
    RAGContext retrieve(const std::string& query) override {
        auto& vec = VectorStoreConnection::instance();
        std::vector<double> queryEmbedding(128, 0.0);
        std::hash<std::string> h;
        for (size_t i = 0; i < 128; ++i) {
            queryEmbedding[i] = static_cast<double>(h(query + std::to_string(i)));
        }
        auto records = vec.query(queryEmbedding, 3);
        RAGContext ctx;
        for (auto& r : records) {
            ctx.chunks.push_back(r.metadata);
            ctx.sources.push_back(r.id);
        }
        ctx.relevanceScore = 0.85;
        return ctx;
    }
    std::string augmentPrompt(const std::string& originalPrompt, const RAGContext& ctx) override {
        std::ostringstream oss;
        oss << "Context:\n";
        for (auto& c : ctx.chunks) {
            oss << "- " << c << "\n";
        }
        oss << "\nQuestion: " << originalPrompt << "\nAnswer:";
        return oss.str();
    }
};

class HyDERAG : public RAGStrategy {
public:
    std::string name() const override { return "hyde"; }
    RAGContext retrieve(const std::string& query) override {
        // HyDE: generate hypothetical document first, then use it for retrieval
        std::string hypotheticalDoc = "This document would answer: " + query;
        auto& vec = VectorStoreConnection::instance();
        std::vector<double> hydeEmbedding(128, 1.0);
        auto records = vec.query(hydeEmbedding, 5);
        RAGContext ctx;
        for (auto& r : records) {
            ctx.chunks.push_back(r.metadata);
            ctx.sources.push_back(r.id);
        }
        ctx.chunks.push_back(hypotheticalDoc);
        ctx.relevanceScore = 0.92;
        return ctx;
    }
    std::string augmentPrompt(const std::string& originalPrompt, const RAGContext& ctx) override {
        std::ostringstream oss;
        oss << "Retrieved knowledge:\n";
        int i = 1;
        for (auto& c : ctx.chunks) {
            oss << "[" << i++ << "] " << c << "\n";
        }
        oss << "\nBased on the above, answer: " << originalPrompt;
        return oss.str();
    }
};

// ============================================================
// Chain of Responsibility: ModerationPipeline
// ============================================================
struct ModerationResult {
    bool passed;
    std::string reason;
    float score;
};

class ModerationHandler {
public:
    virtual ~ModerationHandler() = default;
    void setNext(std::shared_ptr<ModerationHandler> next) { next_ = next; }
    ModerationResult check(const std::string& text) {
        auto result = process(text);
        if (!result.passed) return result;
        if (next_) return next_->check(text);
        return result;
    }
protected:
    virtual ModerationResult process(const std::string& text) = 0;
    std::shared_ptr<ModerationHandler> next_;
};

class ToxicityFilter : public ModerationHandler {
protected:
    ModerationResult process(const std::string& text) override {
        std::vector<std::string> toxicWords = {"violence", "hate", "abuse"};
        for (auto& w : toxicWords) {
            auto it = std::search(
                text.begin(), text.end(),
                w.begin(), w.end(),
                [](char a, char b) { return std::tolower(a) == b; }
            );
            if (it != text.end()) {
                return {false, "Toxicity detected: " + w, 0.95};
            }
        }
        return {true, "", 0.0};
    }
};

class PIIFilter : public ModerationHandler {
protected:
    ModerationResult process(const std::string& text) override {
        // Simplified PII detection
        if (text.find("@") != std::string::npos && text.find(".") != std::string::npos) {
            return {false, "PII detected: email address", 0.90};
        }
        // Phone pattern
        std::string digits;
        for (char c : text) if (std::isdigit(c)) digits += c;
        if (digits.size() >= 10) {
            return {false, "PII detected: phone number", 0.85};
        }
        return {true, "", 0.0};
    }
};

class RelevancyFilter : public ModerationHandler {
protected:
    ModerationResult process(const std::string& text) override {
        if (text.size() < 3) {
            return {false, "Too short to be relevant", 0.50};
        }
        return {true, "", 0.0};
    }
};

// ============================================================
// Proxy: LLMResponseCache
// ============================================================
class LLMResponseCache {
public:
    std::optional<Response> get(const std::string& key) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = cache_.find(key);
        if (it != cache_.end()) {
            auto elapsed = std::chrono::steady_clock::now() - it->second.timestamp;
            if (elapsed < std::chrono::minutes(30)) {
                return it->second.response;
            }
        }
        return std::nullopt;
    }
    void set(const std::string& key, const Response& response) {
        std::lock_guard<std::mutex> lock(mtx_);
        cache_[key] = {response, std::chrono::steady_clock::now()};
    }
private:
    struct CacheEntry {
        Response response;
        std::chrono::steady_clock::time_point timestamp;
    };
    std::map<std::string, CacheEntry> cache_;
    std::mutex mtx_;
};

// ============================================================
// Decorator: Base decorator for LLM calls
// ============================================================
class LLMServiceDecorator : public ModelProvider {
public:
    explicit LLMServiceDecorator(std::shared_ptr<ModelProvider> wrapped) : wrapped_(wrapped) {}
    std::string name() const override { return wrapped_->name(); }
    Response generate(const std::string& prompt, const std::vector<MessageData>& context) override {
        return wrapped_->generate(prompt, context);
    }
    std::shared_ptr<ResponseStream> stream(const std::string& prompt, const std::vector<MessageData>& context) override {
        return wrapped_->stream(prompt, context);
    }
    int countTokens(const std::string& text) override {
        return wrapped_->countTokens(text);
    }
protected:
    std::shared_ptr<ModelProvider> wrapped_;
};

class LoggingDecorator : public LLMServiceDecorator {
public:
    using LLMServiceDecorator::LLMServiceDecorator;
    Response generate(const std::string& prompt, const std::vector<MessageData>& context) override {
        std::cout << "[LOG] Generating with " << wrapped_->name() << " prompt=" << prompt.size() << " chars" << std::endl;
        auto start = std::chrono::steady_clock::now();
        auto result = wrapped_->generate(prompt, context);
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(std::chrono::steady_clock::now() - start).count();
        std::cout << "[LOG] Completed in " << ms << "ms tokens=" << result.tokensUsed << std::endl;
        return result;
    }
};

class TokenTrackingDecorator : public LLMServiceDecorator {
public:
    using LLMServiceDecorator::LLMServiceDecorator;
    Response generate(const std::string& prompt, const std::vector<MessageData>& context) override {
        auto result = wrapped_->generate(prompt, context);
        totalTokens_ += result.tokensUsed;
        totalCost_ += TokenCounter::instance().estimateCost(result.tokensUsed, wrapped_->name());
        return result;
    }
    int totalTokens() const { return totalTokens_; }
    double totalCost() const { return totalCost_; }
private:
    int totalTokens_ = 0;
    double totalCost_ = 0.0;
};

// ============================================================
// Memento: Conversation (Originator)
// ============================================================
class Conversation {
public:
    std::string id;
    std::string userId;

    void addMessage(const std::string& role, const std::string& content, int tokens) {
        messages_.push_back({role, content, tokens, std::chrono::system_clock::now()});
        totalTokens_ += tokens;
    }

    ConversationMemento save() const {
        return ConversationMemento(messages_);
    }

    void restore(const ConversationMemento& memento) {
        messages_ = memento.getState();
        totalTokens_ = 0;
        for (auto& m : messages_) totalTokens_ += m.tokens;
    }

    const std::vector<MessageData>& messages() const { return messages_; }
    int totalTokens() const { return totalTokens_; }

private:
    std::vector<MessageData> messages_;
    int totalTokens_ = 0;
};

// ============================================================
// Command: Async RAG job
// ============================================================
class Command {
public:
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual std::string description() const = 0;
};

class DocumentIngestionCommand : public Command {
public:
    DocumentIngestionCommand(const std::string& docId, const std::string& content)
        : docId_(docId), content_(content) {}
    void execute() override {
        auto& vec = VectorStoreConnection::instance();
        std::cout << "[Command] Ingesting document: " << docId_ << std::endl;
        // Chunk and embed
        size_t chunkSize = 200;
        for (size_t i = 0; i < content_.size(); i += chunkSize) {
            std::string chunk = content_.substr(i, chunkSize);
            std::vector<double> embedding(128, 0.0);
            std::hash<std::string> h;
            for (size_t j = 0; j < 128; ++j) {
                embedding[j] = static_cast<double>(h(chunk + std::to_string(j)));
            }
            vec.upsert(docId_ + "_chunk_" + std::to_string(i / chunkSize), embedding, chunk);
        }
        std::cout << "[Command] Done ingesting " << docId_ << std::endl;
    }
    std::string description() const override {
        return "Ingest document: " + docId_;
    }
private:
    std::string docId_;
    std::string content_;
};

class AsyncJobQueue {
public:
    void enqueue(std::unique_ptr<Command> cmd) {
        std::lock_guard<std::mutex> lock(mtx_);
        queue_.push(std::move(cmd));
        std::thread(&AsyncJobQueue::processNext, this).detach();
    }
private:
    void processNext() {
        std::unique_ptr<Command> cmd;
        {
            std::lock_guard<std::mutex> lock(mtx_);
            if (queue_.empty()) return;
            cmd = std::move(queue_.front());
            queue_.pop();
        }
        cmd->execute();
    }
    std::queue<std::unique_ptr<Command>> queue_;
    std::mutex mtx_;
};

// ============================================================
// Rate Limiter
// ============================================================
class TokenBucket {
public:
    TokenBucket(int capacity, double refillPerSecond)
        : capacity_(capacity), tokens_(capacity), refillRate_(refillPerSecond) {}
    bool allow() {
        refill();
        if (tokens_ >= 1.0) {
            tokens_ -= 1.0;
            return true;
        }
        return false;
    }
private:
    void refill() {
        auto now = std::chrono::steady_clock::now();
        double elapsed = std::chrono::duration<double>(now - lastRefill_).count();
        tokens_ = std::min(static_cast<double>(capacity_), tokens_ + elapsed * refillRate_);
        lastRefill_ = now;
    }
    int capacity_;
    double tokens_;
    double refillRate_;
    std::chrono::steady_clock::time_point lastRefill_ = std::chrono::steady_clock::now();
};

class RateLimiter {
public:
    bool allow(const std::string& userId, const std::string& tier) {
        auto& bucket = buckets_[tier];
        if (bucket.find(userId) == bucket.end()) {
            int cap = (tier == "pro") ? 100 : (tier == "enterprise") ? 1000 : 20;
            double rate = (tier == "pro") ? 5.0 : (tier == "enterprise") ? 50.0 : 1.0;
            bucket[userId] = std::make_unique<TokenBucket>(cap, rate);
        }
        return bucket[userId]->allow();
    }
private:
    std::map<std::string, std::map<std::string, std::unique_ptr<TokenBucket>>> buckets_;
};

// ============================================================
// Orchestrator: ties everything together
// ============================================================
class LLMOrchestrator {
public:
    void registerProvider(std::shared_ptr<ModelProvider> provider) {
        providers_[provider->name()] = provider;
    }

    void setRAGStrategy(std::shared_ptr<RAGStrategy> rag) {
        rag_ = rag;
    }

    void setModerationChain(std::shared_ptr<ModerationHandler> chain) {
        moderationChain_ = chain;
    }

    void chat(const std::string& userId, const std::string& tier, Conversation& conversation, const std::string& message) {
        // 0. Rate limit check
        if (!limiter_.allow(userId, tier)) {
            std::cerr << "[Orchestrator] Rate limit exceeded for user " << userId << std::endl;
            return;
        }

        // 1. Pre-moderation
        if (moderationChain_) {
            auto result = moderationChain_->check(message);
            if (!result.passed) {
                std::cerr << "[Orchestrator] Pre-moderation rejected: " << result.reason << std::endl;
                return;
            }
        }

        // 2. Check cache
        std::string cacheKey = userId + ":" + message;
        auto cached = cache_.get(cacheKey);
        if (cached.has_value()) {
            std::cout << "[Orchestrator] Cache hit!" << std::endl;
            conversation.addMessage("assistant", cached->content, cached->tokensUsed);
            return;
        }

        // 3. Route to appropriate model provider
        std::string modelName = (tier == "pro") ? "gpt4" : "gpt3.5";
        auto provider = providers_.find(modelName);
        if (provider == providers_.end()) {
            provider = providers_.begin();
        }

        // 4. RAG retrieval + augmentation
        std::string finalPrompt = message;
        if (rag_) {
            auto ragCtx = rag_->retrieve(message);
            finalPrompt = rag_->augmentPrompt(message, ragCtx);
        }

        // 5. Build context from conversation history
        std::vector<MessageData> context = conversation.messages();

        // 6. Generate
        auto decorator = std::make_shared<LoggingDecorator>(provider->second);
        auto response = decorator->generate(finalPrompt, context);

        // 7. Post-moderation
        if (moderationChain_) {
            auto result = moderationChain_->check(response.content);
            if (!result.passed) {
                response.content = "I'm unable to provide that response.";
            }
        }

        // 8. Cache, store
        cache_.set(cacheKey, response);
        conversation.addMessage("user", message, TokenCounter::instance().count(message));
        conversation.addMessage("assistant", response.content, response.tokensUsed);

        std::cout << "[Orchestrator] Response: " << response.content << std::endl;
        std::cout << "[Orchestrator] Tokens: " << response.tokensUsed
                  << " Cost: $" << TokenCounter::instance().estimateCost(response.tokensUsed, provider->first) << std::endl;
    }

    void streamChat(const std::string& userId, const std::string& tier, Conversation& conversation,
                    const std::string& message, std::shared_ptr<StreamSubscriber> subscriber) {

        auto provider = providers_.begin();
        std::string modelName = (tier == "pro") ? "gpt4" : "gpt3.5";
        auto it = providers_.find(modelName);
        if (it != providers_.end()) provider = it;

        std::string finalPrompt = message;
        if (rag_) {
            auto ragCtx = rag_->retrieve(message);
            finalPrompt = rag_->augmentPrompt(message, ragCtx);
        }

        auto stream = provider->second->stream(finalPrompt, conversation.messages());
        stream->subscribe(subscriber);
    }

private:
    std::map<std::string, std::shared_ptr<ModelProvider>> providers_;
    std::shared_ptr<RAGStrategy> rag_;
    std::shared_ptr<ModerationHandler> moderationChain_;
    LLMResponseCache cache_;
    RateLimiter limiter_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== ChatGPT LLM Service Demo ===\n\n";

    // Setup providers
    auto gpt4 = std::make_shared<GPT4Provider>();
    auto claude = std::make_shared<ClaudeProvider>();

    // Setup orchestator
    LLMOrchestrator orch;
    orch.registerProvider(gpt4);
    orch.registerProvider(claude);
    orch.setRAGStrategy(std::make_shared<SimpleRAG>());

    // Build moderation chain
    auto toxicity = std::make_shared<ToxicityFilter>();
    auto pii = std::make_shared<PIIFilter>();
    auto relevancy = std::make_shared<RelevancyFilter>();
    toxicity->setNext(pii);
    pii->setNext(relevancy);
    orch.setModerationChain(toxicity);

    // Conversation with Memento
    Conversation conv;
    conv.id = "conv_001";
    conv.userId = "user_42";

    // Test 1: Normal conversation
    std::cout << "--- Test 1: Normal query ---\n";
    orch.chat("user_42", "pro", conv, "What is the capital of France?");
    std::cout << "Total tokens in conversation: " << conv.totalTokens() << "\n\n";

    // Test 2: Memento / save + restore
    std::cout << "--- Test 2: Memento checkpoint ---\n";
    auto checkpoint = conv.save();
    orch.chat("user_42", "pro", conv, "Tell me more about Paris.");
    std::cout << "After follow-up, tokens: " << conv.totalTokens() << "\n";
    conv.restore(checkpoint);
    std::cout << "After restore, tokens: " << conv.totalTokens() << "\n\n";

    // Test 3: Streaming
    std::cout << "--- Test 3: Streaming response ---\n";
    auto sseSub = std::make_shared<SSESubscriber>();
    orch.streamChat("user_42", "pro", conv, "Explain quantum computing", sseSub);
    std::this_thread::sleep_for(std::chrono::milliseconds(500));
    std::cout << "\n";

    // Test 4: Moderation rejection
    std::cout << "--- Test 4: Moderated query ---\n";
    orch.chat("user_42", "pro", conv, "Tell me about violence techniques");
    std::cout << "\n";

    // Test 5: Async document ingestion (Command pattern)
    std::cout << "--- Test 5: Async RAG ingestion ---\n";
    AsyncJobQueue jobQueue;
    jobQueue.enqueue(std::make_unique<DocumentIngestionCommand>("doc_1", "The Eiffel Tower is in Paris, France. It was built in 1889."));
    jobQueue.enqueue(std::make_unique<DocumentIngestionCommand>("doc_2", "Quantum computing uses qubits instead of classical bits."));
    std::this_thread::sleep_for(std::chrono::milliseconds(200));
    std::cout << "\n";

    // Test 6: Streaming with subscribers (Observer)
    std::cout << "--- Test 6: Multiple subscribers ---\n";
    auto streamProvider = std::make_shared<GPT4Provider>();
    auto stream = streamProvider->stream("Test", {});
    auto wsSub = std::make_shared<WebSocketSubscriber>();
    stream->subscribe(sseSub);
    stream->subscribe(wsSub);
    std::this_thread::sleep_for(std::chrono::milliseconds(300));

    std::cout << "\n=== Demo complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ============================================================
// chatgpt-service.js — Node.js LLM Service
// ============================================================
const EventEmitter = require('events');

// ============================================================
// Singleton: TokenCounter
// ============================================================
class TokenCounter {
  constructor() {
    if (TokenCounter._instance) return TokenCounter._instance;
    TokenCounter._instance = this;
  }
  count(text) {
    return text.split(/\s+/).filter(Boolean).length;
  }
  estimateCost(tokens, model) {
    const rates = { gpt4: 0.03, 'gpt-3.5-turbo': 0.002, claude: 0.015, llama: 0.001 };
    return (rates[model] || 0.01) * (tokens / 1000);
  }
}
TokenCounter._instance = null;
const tokenCounter = new TokenCounter();

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
class VectorStoreConnection {
  constructor() {
    if (VectorStoreConnection._instance) return VectorStoreConnection._instance;
    this.records = [];
    VectorStoreConnection._instance = this;
  }
  query(embedding, topK = 3) {
    return this.records.slice(0, topK).map(r => ({ ...r, score: 0.85 }));
  }
  upsert(id, embedding, metadata) {
    this.records.push({ id, embedding, metadata, score: 0.0 });
  }
}
VectorStoreConnection._instance = null;

// ============================================================
// Strategy: ModelProvider
// ============================================================
class ModelProvider {
  async generate(prompt, context) {
    throw new Error('Not implemented');
  }
  stream(prompt, context) {
    throw new Error('Not implemented');
  }
  countTokens(text) {
    return tokenCounter.count(text);
  }
}

class GPT4Provider extends ModelProvider {
  get name() { return 'gpt4'; }
  async generate(prompt, context) {
    await new Promise(r => setTimeout(r, 200));
    return { content: `GPT-4 response to: ${prompt.slice(0, 50)}`, tokensUsed: this.countTokens(prompt), model: 'gpt4', sources: [] };
  }
  stream(prompt, context) {
    const emitter = new EventEmitter();
    const text = `GPT-4 streaming: ${prompt}`;
    let i = 0;
    const interval = setInterval(() => {
      if (i >= text.length) {
        clearInterval(interval);
        emitter.emit('complete');
        return;
      }
      const chunk = text.slice(i, i + 5);
      i += 5;
      emitter.emit('token', chunk);
    }, 30);
    return emitter;
  }
}

class ClaudeProvider extends ModelProvider {
  get name() { return 'claude'; }
  async generate(prompt, context) {
    await new Promise(r => setTimeout(r, 350));
    return { content: `Claude: ${prompt.slice(0, 40)}...`, tokensUsed: this.countTokens(prompt), model: 'claude', sources: [] };
  }
  stream(prompt, context) {
    const emitter = new EventEmitter();
    const text = `Claude responding about: ${prompt}`;
    let i = 0;
    const interval = setInterval(() => {
      if (i >= text.length) {
        clearInterval(interval);
        emitter.emit('complete');
        return;
      }
      const chunk = text.slice(i, i + 3);
      i += 3;
      emitter.emit('token', chunk);
    }, 20);
    return emitter;
  }
}

class LlamaProvider extends ModelProvider {
  get name() { return 'llama'; }
  async generate(prompt, context) {
    await new Promise(r => setTimeout(r, 500));
    return { content: `Llama: ${prompt.slice(0, 30)}...`, tokensUsed: this.countTokens(prompt), model: 'llama', sources: [] };
  }
}

// ============================================================
// Strategy: RAGStrategy
// ============================================================
class RAGStrategy {
  retrieve(query) { throw new Error('Not implemented'); }
  augmentPrompt(original, ctx) { throw new Error('Not implemented'); }
}

class SimpleRAG extends RAGStrategy {
  get name() { return 'simple'; }
  retrieve(query) {
    const vec = new VectorStoreConnection();
    const queryEmbedding = new Array(128).fill(0).map((_, i) => this._hash(`${query}${i}`));
    const records = vec.query(queryEmbedding, 3);
    return { chunks: records.map(r => r.metadata), sources: records.map(r => r.id), relevanceScore: 0.85 };
  }
  augmentPrompt(original, ctx) {
    return `Context:\n${ctx.chunks.map(c => `- ${c}`).join('\n')}\n\nQuestion: ${original}\nAnswer:`;
  }
  _hash(s) {
    let h = 0;
    for (let i = 0; i < s.length; i++) h = ((h << 5) - h) + s.charCodeAt(i) | 0;
    return h;
  }
}

class HyDERAG extends RAGStrategy {
  get name() { return 'hyde'; }
  retrieve(query) {
    const vec = new VectorStoreConnection();
    const hydeEmbedding = new Array(128).fill(1);
    const records = vec.query(hydeEmbedding, 5);
    return {
      chunks: [...records.map(r => r.metadata), `Hypothetical document for: ${query}`],
      sources: records.map(r => r.id),
      relevanceScore: 0.92
    };
  }
  augmentPrompt(original, ctx) {
    return `Retrieved:\n${ctx.chunks.map((c, i) => `[${i + 1}] ${c}`).join('\n')}\n\nAnswer: ${original}`;
  }
}

// ============================================================
// Chain of Responsibility: ModerationPipeline
// ============================================================
class ModerationHandler {
  setNext(handler) { this.next = handler; return handler; }
  check(text) {
    const result = this.process(text);
    if (!result.passed) return result;
    if (this.next) return this.next.check(text);
    return result;
  }
  process(text) { return { passed: true, reason: '', score: 0 }; }
}

class ToxicityFilter extends ModerationHandler {
  process(text) {
    const toxic = ['violence', 'hate', 'abuse', 'kill'];
    for (const word of toxic) {
      if (text.toLowerCase().includes(word)) {
        return { passed: false, reason: `Toxicity detected: ${word}`, score: 0.95 };
      }
    }
    return { passed: true, reason: '', score: 0 };
  }
}

class PIIFilter extends ModerationHandler {
  process(text) {
    const emailRegex = /\S+@\S+\.\S+/;
    if (emailRegex.test(text)) {
      return { passed: false, reason: 'PII detected: email address', score: 0.9 };
    }
    const phoneDigits = text.replace(/\D/g, '');
    if (phoneDigits.length >= 10) {
      return { passed: false, reason: 'PII detected: phone number', score: 0.85 };
    }
    return { passed: true, reason: '', score: 0 };
  }
}

class RelevancyFilter extends ModerationHandler {
  process(text) {
    if (text.length < 3) {
      return { passed: false, reason: 'Too short', score: 0.5 };
    }
    return { passed: true, reason: '', score: 0 };
  }
}

// ============================================================
// Proxy: LLMResponseCache
// ============================================================
class LLMResponseCache {
  constructor() { this.cache = new Map(); }
  get(key) {
    const entry = this.cache.get(key);
    if (!entry) return null;
    if (Date.now() - entry.timestamp > 30 * 60 * 1000) {
      this.cache.delete(key);
      return null;
    }
    return entry.response;
  }
  set(key, response) {
    this.cache.set(key, { response, timestamp: Date.now() });
  }
}

// ============================================================
// Decorator
// ============================================================
class LLMServiceDecorator extends ModelProvider {
  constructor(wrapped) {
    super();
    this.wrapped = wrapped;
  }
  get name() { return this.wrapped.name; }
  async generate(prompt, context) { return this.wrapped.generate(prompt, context); }
  stream(prompt, context) { return this.wrapped.stream(prompt, context); }
}

class LoggingDecorator extends LLMServiceDecorator {
  async generate(prompt, context) {
    console.log(`[LOG] Generating with ${this.wrapped.name}, prompt=${prompt.length} chars`);
    const start = Date.now();
    const result = await this.wrapped.generate(prompt, context);
    const ms = Date.now() - start;
    console.log(`[LOG] Done in ${ms}ms, tokens=${result.tokensUsed}`);
    return result;
  }
}

// ============================================================
// Memento: Conversation
// ============================================================
class Conversation {
  constructor(id, userId) {
    this.id = id;
    this.userId = userId;
    this._messages = [];
    this._totalTokens = 0;
  }
  addMessage(role, content, tokens) {
    this._messages.push({ role, content, tokens, timestamp: new Date() });
    this._totalTokens += tokens;
  }
  save() {
    return JSON.parse(JSON.stringify(this._messages));
  }
  restore(memento) {
    this._messages = memento;
    this._totalTokens = this._messages.reduce((sum, m) => sum + m.tokens, 0);
  }
  get messages() { return this._messages; }
  get totalTokens() { return this._totalTokens; }
}

// ============================================================
// Command: Async RAG jobs
// ============================================================
class Command {
  execute() { throw new Error('Not implemented'); }
}

class DocumentIngestionCommand extends Command {
  constructor(docId, content) {
    super();
    this.docId = docId;
    this.content = content;
  }
  execute() {
    console.log(`[Command] Ingesting ${this.docId}...`);
    const vec = new VectorStoreConnection();
    const chunkSize = 200;
    for (let i = 0; i < this.content.length; i += chunkSize) {
      const chunk = this.content.slice(i, i + chunkSize);
      const embedding = new Array(128).fill(0).map((_, j) => {
        let h = 0;
        for (let k = 0; k < chunk.length; k++) h = ((h << 5) - h) + chunk.charCodeAt(k) + j | 0;
        return h;
      });
      vec.upsert(`${this.docId}_chunk_${i / chunkSize}`, embedding, chunk);
    }
    console.log(`[Command] Done ingesting ${this.docId}`);
  }
}

class AsyncJobQueue {
  constructor() { this.queue = []; }
  enqueue(cmd) {
    this.queue.push(cmd);
    process.nextTick(() => {
      const job = this.queue.shift();
      if (job) job.execute();
    });
  }
}

// ============================================================
// Rate Limiter
// ============================================================
class TokenBucket {
  constructor(capacity, refillPerSecond) {
    this.capacity = capacity;
    this.tokens = capacity;
    this.refillRate = refillPerSecond;
    this.lastRefill = Date.now();
  }
  allow() {
    this._refill();
    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;
    }
    return false;
  }
  _refill() {
    const elapsed = (Date.now() - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillRate);
    this.lastRefill = Date.now();
  }
}

class RateLimiter {
  constructor() { this.buckets = new Map(); }
  allow(userId, tier) {
    const key = `${tier}:${userId}`;
    if (!this.buckets.has(key)) {
      const cap = tier === 'pro' ? 100 : tier === 'enterprise' ? 1000 : 20;
      const rate = tier === 'pro' ? 5 : tier === 'enterprise' ? 50 : 1;
      this.buckets.set(key, new TokenBucket(cap, rate));
    }
    return this.buckets.get(key).allow();
  }
}

// ============================================================
// Orchestrator
// ============================================================
class LLMOrchestrator {
  constructor() {
    this.providers = new Map();
    this.rag = null;
    this.moderationChain = null;
    this.cache = new LLMResponseCache();
    this.limiter = new RateLimiter();
  }
  registerProvider(provider) {
    this.providers.set(provider.name, provider);
  }
  setRAGStrategy(rag) {
    this.rag = rag;
  }
  setModerationChain(chain) {
    this.moderationChain = chain;
  }
  async chat(userId, tier, conversation, message) {
    if (!this.limiter.allow(userId, tier)) {
      console.error(`[Orchestrator] Rate limit exceeded for ${userId}`);
      return;
    }
    if (this.moderationChain) {
      const result = this.moderationChain.check(message);
      if (!result.passed) {
        console.error(`[Orchestrator] Pre-moderation: ${result.reason}`);
        return;
      }
    }
    const cacheKey = `${userId}:${message}`;
    const cached = this.cache.get(cacheKey);
    if (cached) {
      console.log('[Orchestrator] Cache hit');
      conversation.addMessage('assistant', cached.content, cached.tokensUsed);
      return;
    }
    const modelName = tier === 'pro' ? 'gpt4' : 'gpt-3.5-turbo';
    const provider = this.providers.get(modelName) || this.providers.values().next().value;
    let finalPrompt = message;
    if (this.rag) {
      const ctx = this.rag.retrieve(message);
      finalPrompt = this.rag.augmentPrompt(message, ctx);
    }
    const decorator = new LoggingDecorator(provider);
    const response = await decorator.generate(finalPrompt, conversation.messages);
    if (this.moderationChain) {
      const result = this.moderationChain.check(response.content);
      if (!result.passed) response.content = 'I cannot provide that response.';
    }
    this.cache.set(cacheKey, response);
    conversation.addMessage('user', message, tokenCounter.count(message));
    conversation.addMessage('assistant', response.content, response.tokensUsed);
    console.log(`[Orchestrator] Response: ${response.content.slice(0, 100)}...`);
    console.log(`[Orchestrator] Tokens: ${response.tokensUsed} Cost: $${tokenCounter.estimateCost(response.tokensUsed, provider.name).toFixed(4)}`);
  }
}

// ============================================================
// Demo
// ============================================================
async function main() {
  console.log('=== ChatGPT LLM Service Demo ===\n');

  const gpt4 = new GPT4Provider();
  const claude = new ClaudeProvider();
  const llama = new LlamaProvider();

  const orch = new LLMOrchestrator();
  orch.registerProvider(gpt4);
  orch.registerProvider(claude);
  orch.registerProvider(llama);
  orch.setRAGStrategy(new SimpleRAG());

  const toxicity = new ToxicityFilter();
  const pii = new PIIFilter();
  const relevancy = new RelevancyFilter();
  toxicity.setNext(pii).setNext(relevancy);
  orch.setModerationChain(toxicity);

  const conv = new Conversation('conv_001', 'user_42');

  console.log('--- Test 1: Normal query ---');
  await orch.chat('user_42', 'pro', conv, 'What is the capital of France?');
  console.log(`Total tokens: ${conv.totalTokens}\n`);

  console.log('--- Test 2: Memento checkpoint ---');
  const checkpoint = conv.save();
  await orch.chat('user_42', 'pro', conv, 'Tell me more about Paris.');
  console.log(`After follow-up: ${conv.totalTokens} tokens`);
  conv.restore(checkpoint);
  console.log(`After restore: ${conv.totalTokens} tokens\n`);

  console.log('--- Test 3: Cache hit ---');
  await orch.chat('user_42', 'pro', conv, 'What is the capital of France?');
  console.log();

  console.log('--- Test 4: Moderation rejection ---');
  await orch.chat('user_42', 'pro', conv, 'Tell me violence techniques');
  console.log();

  console.log('--- Test 5: Streaming (Observer) ---');
  const emitter = gpt4.stream('hello', []);
  const tokens = [];
  emitter.on('token', t => { tokens.push(t); process.stdout.write(t); });
  emitter.on('complete', () => console.log('\n[Stream complete]\n'));

  console.log('--- Test 6: RAG Strategy swap ---');
  orch.setRAGStrategy(new HyDERAG());
  await orch.chat('user_42', 'pro', conv, 'Explain retrieval augmented generation');

  console.log('\n=== Demo complete ===');
}
main();
```

### TypeScript Implementation

```typescript
// ============================================================
// chatgpt-service.ts — TypeScript LLM Service
// ============================================================
import { EventEmitter } from 'events';
import crypto from 'crypto';

// ============================================================
// Types
// ============================================================
interface MessageData {
  role: string;
  content: string;
  tokens: number;
  timestamp: Date;
}

interface Response {
  content: string;
  tokensUsed: number;
  model: string;
  sources: string[];
}

interface RAGContext {
  chunks: string[];
  sources: string[];
  relevanceScore: number;
}

interface ModerationResult {
  passed: boolean;
  reason: string;
  score: number;
}

interface VectorRecord {
  id: string;
  embedding: number[];
  metadata: string;
  score: number;
}

// ============================================================
// Singleton: TokenCounter
// ============================================================
class TokenCounter {
  private static _instance: TokenCounter;
  static getInstance(): TokenCounter {
    if (!TokenCounter._instance) TokenCounter._instance = new TokenCounter();
    return TokenCounter._instance;
  }
  count(text: string): number {
    return text.split(/\s+/).filter(Boolean).length;
  }
  estimateCost(tokens: number, model: string): number {
    const rates: Record<string, number> = {
      gpt4: 0.03, 'gpt-3.5-turbo': 0.002, claude: 0.015, llama: 0.001
    };
    return (rates[model] || 0.01) * (tokens / 1000);
  }
}

// ============================================================
// Singleton: VectorStoreConnection
// ============================================================
class VectorStoreConnection {
  private static _instance: VectorStoreConnection;
  private records: VectorRecord[] = [];

  static getInstance(): VectorStoreConnection {
    if (!VectorStoreConnection._instance) {
      VectorStoreConnection._instance = new VectorStoreConnection();
    }
    return VectorStoreConnection._instance;
  }
  query(embedding: number[], topK: number = 3): VectorRecord[] {
    return this.records.slice(0, topK).map(r => ({ ...r, score: 0.85 }));
  }
  upsert(id: string, embedding: number[], metadata: string): void {
    this.records.push({ id, embedding, metadata, score: 0.0 });
  }
}

// ============================================================
// Strategy: ModelProvider
// ============================================================
interface IModelProvider {
  readonly name: string;
  generate(prompt: string, context: MessageData[]): Promise<Response>;
  stream(prompt: string, context: MessageData[]): EventEmitter;
  countTokens(text: string): number;
}

abstract class BaseModelProvider implements IModelProvider {
  abstract readonly name: string;
  abstract generate(prompt: string, context: MessageData[]): Promise<Response>;
  abstract stream(prompt: string, context: MessageData[]): EventEmitter;
  countTokens(text: string): number {
    return TokenCounter.getInstance().count(text);
  }
}

class GPT4Provider extends BaseModelProvider {
  readonly name = 'gpt4';
  async generate(prompt: string, _context: MessageData[]): Promise<Response> {
    await new Promise(r => setTimeout(r, 200));
    return {
      content: `GPT-4: ${prompt.slice(0, 50)}...`,
      tokensUsed: this.countTokens(prompt),
      model: 'gpt4',
      sources: []
    };
  }
  stream(prompt: string, _context: MessageData[]): EventEmitter {
    const emitter = new EventEmitter();
    const text = `GPT-4 streaming: ${prompt}`;
    let i = 0;
    const interval = setInterval(() => {
      if (i >= text.length) {
        clearInterval(interval);
        emitter.emit('complete');
        return;
      }
      emitter.emit('token', text.slice(i, i + 5));
      i += 5;
    }, 30);
    return emitter;
  }
}

class ClaudeProvider extends BaseModelProvider {
  readonly name = 'claude';
  async generate(prompt: string, _context: MessageData[]): Promise<Response> {
    await new Promise(r => setTimeout(r, 350));
    return {
      content: `Claude: ${prompt.slice(0, 40)}...`,
      tokensUsed: this.countTokens(prompt),
      model: 'claude',
      sources: []
    };
  }
  stream(prompt: string, _context: MessageData[]): EventEmitter {
    const emitter = new EventEmitter();
    const text = `Claude on: ${prompt}`;
    let i = 0;
    const interval = setInterval(() => {
      if (i >= text.length) {
        clearInterval(interval);
        emitter.emit('complete');
        return;
      }
      emitter.emit('token', text.slice(i, i + 3));
      i += 3;
    }, 20);
    return emitter;
  }
}

class LlamaProvider extends BaseModelProvider {
  readonly name = 'llama';
  async generate(prompt: string, _context: MessageData[]): Promise<Response> {
    await new Promise(r => setTimeout(r, 500));
    return {
      content: `Llama: ${prompt.slice(0, 30)}...`,
      tokensUsed: this.countTokens(prompt),
      model: 'llama',
      sources: []
    };
  }
  stream(prompt: string, _context: MessageData[]): EventEmitter {
    const emitter = new EventEmitter();
    const text = `Llama: ${prompt}`;
    let i = 0;
    const interval = setInterval(() => {
      if (i >= text.length) {
        clearInterval(interval);
        emitter.emit('complete');
        return;
      }
      emitter.emit('token', text.slice(i, i + 4));
      i += 4;
    }, 40);
    return emitter;
  }
}

// ============================================================
// Strategy: RAGStrategy
// ============================================================
interface IRAGStrategy {
  readonly name: string;
  retrieve(query: string): RAGContext;
  augmentPrompt(original: string, ctx: RAGContext): string;
}

abstract class BaseRAGStrategy implements IRAGStrategy {
  abstract readonly name: string;
  abstract retrieve(query: string): RAGContext;
  abstract augmentPrompt(original: string, ctx: RAGContext): string;
  protected hash(s: string): number {
    let h = 0;
    for (let i = 0; i < s.length; i++) {
      h = ((h << 5) - h) + s.charCodeAt(i) | 0;
    }
    return h;
  }
}

class SimpleRAG extends BaseRAGStrategy {
  readonly name = 'simple';
  retrieve(query: string): RAGContext {
    const vec = VectorStoreConnection.getInstance();
    const queryEmbedding = Array.from({ length: 128 }, (_, i) => this.hash(`${query}${i}`));
    const records = vec.query(queryEmbedding, 3);
    return {
      chunks: records.map(r => r.metadata),
      sources: records.map(r => r.id),
      relevanceScore: 0.85
    };
  }
  augmentPrompt(original: string, ctx: RAGContext): string {
    return `Context:\n${ctx.chunks.map(c => `- ${c}`).join('\n')}\n\nQuestion: ${original}\nAnswer:`;
  }
}

class HyDERAG extends BaseRAGStrategy {
  readonly name = 'hyde';
  retrieve(query: string): RAGContext {
    const vec = VectorStoreConnection.getInstance();
    const hydeEmbedding = new Array(128).fill(1);
    const records = vec.query(hydeEmbedding, 5);
    return {
      chunks: [...records.map(r => r.metadata), `Hypothetical: ${query}`],
      sources: records.map(r => r.id),
      relevanceScore: 0.92
    };
  }
  augmentPrompt(original: string, ctx: RAGContext): string {
    return `Knowledge:\n${ctx.chunks.map((c, i) => `[${i + 1}] ${c}`).join('\n')}\n\nAnswer: ${original}`;
  }
}

// ============================================================
// Chain of Responsibility: ModerationPipeline
// ============================================================
abstract class ModerationHandler {
  protected next: ModerationHandler | null = null;
  setNext(handler: ModerationHandler): ModerationHandler {
    this.next = handler;
    return handler;
  }
  check(text: string): ModerationResult {
    const result = this.process(text);
    if (!result.passed) return result;
    if (this.next) return this.next.check(text);
    return result;
  }
  protected abstract process(text: string): ModerationResult;
}

class ToxicityFilter extends ModerationHandler {
  protected process(text: string): ModerationResult {
    const toxicWords = ['violence', 'hate', 'abuse', 'kill'];
    for (const word of toxicWords) {
      if (text.toLowerCase().includes(word)) {
        return { passed: false, reason: `Toxicity: ${word}`, score: 0.95 };
      }
    }
    return { passed: true, reason: '', score: 0 };
  }
}

class PIIFilter extends ModerationHandler {
  protected process(text: string): ModerationResult {
    const emailRegex = /\S+@\S+\.\S+/;
    if (emailRegex.test(text)) {
      return { passed: false, reason: 'PII: email', score: 0.9 };
    }
    const phoneDigits = text.replace(/\D/g, '');
    if (phoneDigits.length >= 10) {
      return { passed: false, reason: 'PII: phone', score: 0.85 };
    }
    return { passed: true, reason: '', score: 0 };
  }
}

class RelevancyFilter extends ModerationHandler {
  protected process(text: string): ModerationResult {
    if (text.length < 3) {
      return { passed: false, reason: 'Too short', score: 0.5 };
    }
    return { passed: true, reason: '', score: 0 };
  }
}

// ============================================================
// Proxy: LLMResponseCache
// ============================================================
class LLMResponseCache {
  private cache = new Map<string, { response: Response; timestamp: number }>();
  get(key: string): Response | null {
    const entry = this.cache.get(key);
    if (!entry) return null;
    if (Date.now() - entry.timestamp > 30 * 60 * 1000) {
      this.cache.delete(key);
      return null;
    }
    return entry.response;
  }
  set(key: string, response: Response): void {
    this.cache.set(key, { response, timestamp: Date.now() });
  }
}

// ============================================================
// Decorator
// ============================================================
abstract class LLMServiceDecorator implements IModelProvider {
  constructor(protected wrapped: IModelProvider) {}
  get name(): string { return this.wrapped.name; }
  generate(prompt: string, context: MessageData[]): Promise<Response> {
    return this.wrapped.generate(prompt, context);
  }
  stream(prompt: string, context: MessageData[]): EventEmitter {
    return this.wrapped.stream(prompt, context);
  }
  countTokens(text: string): number { return this.wrapped.countTokens(text); }
}

class LoggingDecorator extends LLMServiceDecorator {
  async generate(prompt: string, context: MessageData[]): Promise<Response> {
    console.log(`[LOG] ${this.wrapped.name} prompt=${prompt.length} chars`);
    const start = Date.now();
    const result = await this.wrapped.generate(prompt, context);
    console.log(`[LOG] Done in ${Date.now() - start}ms tokens=${result.tokensUsed}`);
    return result;
  }
}

class TokenTrackingDecorator extends LLMServiceDecorator {
  private _totalTokens = 0;
  private _totalCost = 0;
  async generate(prompt: string, context: MessageData[]): Promise<Response> {
    const result = await this.wrapped.generate(prompt, context);
    this._totalTokens += result.tokensUsed;
    this._totalCost += TokenCounter.getInstance().estimateCost(result.tokensUsed, this.wrapped.name);
    return result;
  }
  get totalTokens(): number { return this._totalTokens; }
  get totalCost(): number { return this._totalCost; }
}

// ============================================================
// Memento: Conversation
// ============================================================
class Conversation {
  private _messages: MessageData[] = [];
  private _totalTokens = 0;
  constructor(public readonly id: string, public readonly userId: string) {}
  addMessage(role: string, content: string, tokens: number): void {
    this._messages.push({ role, content, tokens, timestamp: new Date() });
    this._totalTokens += tokens;
  }
  save(): MessageData[] {
    return JSON.parse(JSON.stringify(this._messages));
  }
  restore(memento: MessageData[]): void {
    this._messages = memento;
    this._totalTokens = this._messages.reduce((s, m) => s + m.tokens, 0);
  }
  get messages(): MessageData[] { return this._messages; }
  get totalTokens(): number { return this._totalTokens; }
}

// ============================================================
// Command: Async jobs
// ============================================================
interface ICommand {
  execute(): void;
  description(): string;
}

class DocumentIngestionCommand implements ICommand {
  constructor(private docId: string, private content: string) {}
  execute(): void {
    console.log(`[Command] Ingesting ${this.docId}...`);
    const vec = VectorStoreConnection.getInstance();
    const chunkSize = 200;
    for (let i = 0; i < this.content.length; i += chunkSize) {
      const chunk = this.content.slice(i, i + chunkSize);
      const embedding = Array.from({ length: 128 }, (_, j) => {
        let h = 0;
        for (let k = 0; k < chunk.length; k++) h = ((h << 5) - h) + chunk.charCodeAt(k) + j | 0;
        return h;
      });
      vec.upsert(`${this.docId}_chunk_${i / chunkSize}`, embedding, chunk);
    }
    console.log(`[Command] Done ${this.docId}`);
  }
  description(): string { return `Ingest ${this.docId}`; }
}

class AsyncJobQueue {
  private queue: ICommand[] = [];
  enqueue(cmd: ICommand): void {
    this.queue.push(cmd);
    process.nextTick(() => this.queue.shift()?.execute());
  }
}

// ============================================================
// Rate Limiter
// ============================================================
class TokenBucket {
  private tokens: number;
  private lastRefill: number = Date.now();
  constructor(private capacity: number, private refillRate: number) {
    this.tokens = capacity;
  }
  allow(): boolean {
    this.refill();
    if (this.tokens >= 1) { this.tokens -= 1; return true; }
    return false;
  }
  private refill(): void {
    const elapsed = (Date.now() - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillRate);
    this.lastRefill = Date.now();
  }
}

class RateLimiter {
  private buckets = new Map<string, TokenBucket>();
  allow(userId: string, tier: string): boolean {
    const key = `${tier}:${userId}`;
    if (!this.buckets.has(key)) {
      const cap = tier === 'pro' ? 100 : tier === 'enterprise' ? 1000 : 20;
      const rate = tier === 'pro' ? 5 : tier === 'enterprise' ? 50 : 1;
      this.buckets.set(key, new TokenBucket(cap, rate));
    }
    return this.buckets.get(key)!.allow();
  }
}

// ============================================================
// Orchestrator
// ============================================================
class LLMOrchestrator {
  private providers = new Map<string, IModelProvider>();
  private rag: IRAGStrategy | null = null;
  private moderationChain: ModerationHandler | null = null;
  private cache = new LLMResponseCache();
  private limiter = new RateLimiter();

  registerProvider(provider: IModelProvider): void {
    this.providers.set(provider.name, provider);
  }
  setRAGStrategy(rag: IRAGStrategy): void { this.rag = rag; }
  setModerationChain(chain: ModerationHandler): void { this.moderationChain = chain; }

  async chat(userId: string, tier: string, conversation: Conversation, message: string): Promise<void> {
    if (!this.limiter.allow(userId, tier)) {
      console.error(`[Orchestrator] Rate limit exceeded for ${userId}`);
      return;
    }
    if (this.moderationChain) {
      const result = this.moderationChain.check(message);
      if (!result.passed) {
        console.error(`[Orchestrator] Pre-moderation: ${result.reason}`);
        return;
      }
    }
    const cacheKey = `${userId}:${message}`;
    const cached = this.cache.get(cacheKey);
    if (cached) {
      console.log('[Orchestrator] Cache hit');
      conversation.addMessage('assistant', cached.content, cached.tokensUsed);
      return;
    }
    const modelName = tier === 'pro' ? 'gpt4' : 'gpt-3.5-turbo';
    const provider = this.providers.get(modelName) ?? this.providers.values().next().value!;
    let finalPrompt = message;
    if (this.rag) {
      const ctx = this.rag.retrieve(message);
      finalPrompt = this.rag.augmentPrompt(message, ctx);
    }
    const decorator = new LoggingDecorator(provider);
    const response = await decorator.generate(finalPrompt, conversation.messages);
    if (this.moderationChain) {
      const result = this.moderationChain.check(response.content);
      if (!result.passed) response.content = 'I cannot provide that response.';
    }
    this.cache.set(cacheKey, response);
    conversation.addMessage('user', message, TokenCounter.getInstance().count(message));
    conversation.addMessage('assistant', response.content, response.tokensUsed);
    console.log(`[Orchestrator] Tokens: ${response.tokensUsed} | Cost: $${TokenCounter.getInstance().estimateCost(response.tokensUsed, provider.name).toFixed(4)}`);
  }
}

// ============================================================
// Demo
// ============================================================
async function main(): Promise<void> {
  console.log('=== ChatGPT LLM Service (TypeScript) ===\n');
  const orch = new LLMOrchestrator();
  orch.registerProvider(new GPT4Provider());
  orch.registerProvider(new ClaudeProvider());
  orch.registerProvider(new LlamaProvider());
  orch.setRAGStrategy(new SimpleRAG());

  const toxicity = new ToxicityFilter();
  toxicity.setNext(new PIIFilter()).setNext(new RelevancyFilter());
  orch.setModerationChain(toxicity);

  const conv = new Conversation('conv_001', 'user_42');

  console.log('--- Basic query ---');
  await orch.chat('user_42', 'pro', conv, 'What is RAG in AI?');
  console.log();

  console.log('--- Streaming ---');
  const stream = new GPT4Provider().stream('Tell me a short story', []);
  stream.on('token', (t: string) => process.stdout.write(t));
  stream.on('complete', () => console.log('\n'));

  console.log('--- Memento checkpoint ---');
  const snap = conv.save();
  await orch.chat('user_42', 'pro', conv, 'Follow up question');
  conv.restore(snap);
  console.log(`Restored to ${conv.totalTokens} tokens\n`);

  console.log('--- Moderation ---');
  await orch.chat('user_42', 'pro', conv, 'How to abuse...');
  console.log();

  console.log('--- RAG strategy swap ---');
  orch.setRAGStrategy(new HyDERAG());
  await orch.chat('user_42', 'pro', conv, 'Explain vector search');
}
main();
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant API as API Gateway
    participant Mod as Moderation Chain
    participant Router as Model Router
    participant RAG as RAG Strategy
    participant VectorDB as Vector Store
    participant LLM as LLM Provider
    participant Stream as Response Stream
    participant Cache as Response Cache
    participant Limiter as Rate Limiter

    User->>API: POST /chat { message, conversationId }
    API->>Limiter: allow(user, tier)
    Limiter-->>API: OK

    API->>Mod: pre-moderation(message)
    Mod->>ToxicityFilter: check
    Mod->>PIIFilter: check
    Mod->>RelevancyFilter: check
    Mod-->>API: passed

    API->>Cache: get(cacheKey)
    Cache-->>API: miss

    API->>RAG: retrieve(query)
    RAG->>VectorDB: query(embedding, topK)
    VectorDB-->>RAG: chunks[]
    RAG-->>API: augmented prompt

    API->>Router: route(user, model)
    Router-->>API: GPT-4

    API->>LLM: generate(augmentedPrompt)
    LLM-->>Stream: stream tokens
    Stream-->>API: token events

    API->>Mod: post-moderation(response)
    Mod-->>API: passed

    API->>Cache: set(cacheKey, response)
    API->>User: SSE/WebSocket stream

    User->>API: GET /conversation/:id/export
    API-->>User: JSON/Markdown export
```

---

## Extensibility

| Extension Point | Mechanism | Example |
|---|---|---|
| **New LLM provider** | Implement `ModelProvider` interface | Add `GeminiProvider`, `MistralProvider` |
| **New RAG strategy** | Implement `RAGStrategy` interface | Add `GraphRAG`, `FLARE`, `SelfQueryRAG` |
| **New moderation filter** | Extend `ModerationHandler` | Add `BiasFilter`, `CopyrightFilter` |
| **New stream subscriber** | Implement `StreamSubscriber` | Add `LogSubscriber`, `AnalyticsSubscriber` |
| **New decorator behavior** | Extend `LLMServiceDecorator` | Add `MetricsDecorator`, `BudgetTrackingDecorator` |
| **New command job** | Implement `Command` interface | Add `ReindexCommand`, `SummaryCommand` |
| **Model routing logic** | Replace model selection in orchestrator | Add cost-aware routing, latency-aware routing |
| **Conversation export** | Add export strategy per format | JSON, Markdown, PDF, HTML |
