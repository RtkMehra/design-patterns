# Multi-Model AI Gateway

## Problem Statement

Modern applications need to interact with multiple LLM providers (OpenAI, Anthropic, Google, open-source models) to balance cost, latency, and capability. Without a unified gateway, teams hardcode provider-specific logic, duplicate prompt engineering work, miss fallback opportunities when models fail, and lack visibility into usage costs. A Multi-Model AI Gateway provides a single entry point that routes requests intelligently, handles failures gracefully, tracks every cost, and enables experimentation between models.

## Requirements

### Functional
- Route requests to the cheapest or fastest capable model based on query requirements
- Fallback chains: if primary model fails, try fallback, then emergency fallback
- Cost tracking and per-team/per-user budgeting with hard and soft limits
- Latency optimization with timeout and retry policies
- A/B testing between models for systematic evaluation
- Prompt templating with reusable system prompts, context injection, and output formatting
- Response caching for identical requests within configurable TTL
- Usage quotas and rate limiting per team, user, and API key
- Provider credential management and key rotation

### Non-functional
- <200ms routing overhead (excluding model inference time)
- 99.9% availability with multi-region deployment
- Transparent to downstream consumers — single unified response format
- Pluggable provider architecture — add a new model in days, not weeks
- Real-time metrics exposed via Prometheus/OpenTelemetry
- Budget enforcement within 1 second of exceeding limits

## Core Entities / Domain Model

```
Provider         — LLM provider (OpenAI, Anthropic, Google, Ollama)
Model            — Specific model within a provider (gpt-4o, claude-3-opus)
ModelCapability  — What a model can do (code, reasoning, vision, JSON mode)
PromptTemplate   — Reusable prompt with parameterized slots
ModelRequest     — Incoming request with query, capabilities needed, priority
ModelResponse    — Normalized response from any provider
FallbackChain    — Ordered list of models to try
UsageRecord      — Token count, cost, latency for a single call
Budget           — Spending limit per team/user/period
RouteStrategy    — Algorithm for selecting which model to use
CacheEntry       — Cached response with TTL and hit count
```

## Class Diagram

```mermaid
classDiagram
    class AIGateway {
        +call(query, context) ModelResponse
        -router ModelRouter
        -providerRegistry ProviderRegistry
        -costManager CostManager
        -cache ResponseCache
    }

    class ModelRouter {
        <<interface>>
        +selectModel(request) Model
    }

    class CostOptimizedRouter {
        +selectModel(request) Model
        -providerRegistry ProviderRegistry
    }

    class LatencyOptimizedRouter {
        +selectModel(request) Model
        -latencyHistory map
    }

    class CapabilityBasedRouter {
        +selectModel(request) Model
        -capabilityMap map
    }

    class FallbackChain {
        +execute(request) ModelResponse
        -chain vector~ModelProvider~
        -currentIndex int
    }

    class PromptPipeline {
        <<abstract>>
        +build(request) string
        +applySystemPrompt(base string) string
        +injectContext(base string) string*
        +formatOutput(base string) string
    }

    class ModelProvider {
        <<interface>>
        +execute(request) ModelResponse
    }

    class LoggingDecorator {
        +execute(request) ModelResponse
        -wrapped ModelProvider
    }

    class CachingDecorator {
        +execute(request) ModelResponse
        -wrapped ModelProvider
        -cache ResponseCache
    }

    class CostTrackingDecorator {
        +execute(request) ModelResponse
        -wrapped ModelProvider
        -costManager CostManager
    }

    class RateLimitingDecorator {
        +execute(request) ModelResponse
        -wrapped ModelProvider
        -limiter RateLimiter
    }

    class ResponseCache {
        +get(key) optional~ModelResponse~
        +set(key, response) void
        -store map
        -ttl int
    }

    class CostManager {
        +getInstance() CostManager
        +track(record) void
        +checkBudget(teamId) BudgetStatus
        -records vector~UsageRecord~
        -budgets map
    }

    class ProviderRegistry {
        +getInstance() ProviderRegistry
        +registerProvider(provider) void
        +getAvailableModels() vector~Model~
    }

    class UsageMetrics {
        +onModelResponse(response) void
        +getLatencyP50() float
    }

    class CostTracker {
        +onModelResponse(response) void
    }

    ModelRouter <|-- CostOptimizedRouter
    ModelRouter <|-- LatencyOptimizedRouter
    ModelRouter <|-- CapabilityBasedRouter
    AIGateway o--> ModelRouter
    AIGateway o--> FallbackChain
    AIGateway o--> PromptPipeline
    AIGateway o--> ResponseCache
    AIGateway --> ProviderRegistry
    AIGateway --> CostManager
    FallbackChain o--> ModelProvider
    ModelProvider <|-- LoggingDecorator
    ModelProvider <|-- CachingDecorator
    ModelProvider <|-- CostTrackingDecorator
    ModelProvider <|-- RateLimitingDecorator
    LoggingDecorator o--> ModelProvider
    CachingDecorator o--> ModelProvider
    CostTrackingDecorator o--> ModelProvider
    RateLimitingDecorator o--> ModelProvider
    CostManager --> UsageMetrics
    CostManager --> CostTracker
    ResponseCache --> CachingDecorator
    UsageMetrics ..|> Observer
    CostTracker ..|> Observer
```

## Design Patterns Used

| Pattern | Usage | Rationale |
|---------|-------|-----------|
| **Strategy** | ModelRouter | Swap routing algorithms (cost, latency, capability) at runtime |
| **Chain of Responsibility** | FallbackChain | Each fallback handler decides to handle or pass to next |
| **Template Method** | PromptPipeline | Fixed prompt-building skeleton with overridable steps |
| **Decorator** | ModelProvider wrapping | Stack cross-cutting concerns (caching → logging → cost tracking → rate limiting) |
| **Facade** | AIGateway | Single `call()` method hiding routing, fallback, caching, metrics |
| **Observer** | UsageMetrics, CostTracker | Subscribe to model responses for async metric collection |
| **Proxy** | ResponseCache | Intercept identical requests before they reach providers |
| **Singleton** | CostManager, ProviderRegistry | Single source of truth for costs and available models |

## Implementation

### C++17

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <map>
#include <optional>
#include <functional>
#include <chrono>
#include <random>
#include <sstream>
#include <mutex>
#include <algorithm>
#include <thread>

// ─── Core Types ───────────────────────────────────────────────────────────

struct ModelRequest {
    std::string query;
    std::string userId;
    std::string teamId;
    std::vector<std::string> requiredCapabilities;
    int maxTokens = 2048;
    double temperature = 0.7;
    int priority = 0; // higher = more important
};

struct ModelResponse {
    std::string content;
    std::string modelName;
    std::string provider;
    int promptTokens = 0;
    int completionTokens = 0;
    double costUsd = 0.0;
    double latencyMs = 0.0;
    bool success = false;
    std::string errorMessage;
};

struct Model {
    std::string name;
    std::string provider;
    std::vector<std::string> capabilities;
    double costPer1kPromptTokens;
    double costPer1kCompletionTokens;
    double avgLatencyMs;
    bool isAvailable;
};

struct UsageRecord {
    std::string userId;
    std::string teamId;
    std::string modelName;
    int promptTokens;
    int completionTokens;
    double costUsd;
    double latencyMs;
    std::chrono::system_clock::time_point timestamp;
};

struct Budget {
    double softLimit;
    double hardLimit;
    double currentSpend;
    std::string period; // "daily", "monthly"
};

enum class BudgetStatus { OK, SOFT_EXCEEDED, HARD_EXCEEDED };

struct CacheEntry {
    ModelResponse response;
    std::chrono::steady_clock::time_point expiresAt;
    int hitCount = 0;
};

// ─── Observer Pattern ─────────────────────────────────────────────────────

class Observer {
public:
    virtual ~Observer() = default;
    virtual void onModelResponse(const ModelResponse& response) = 0;
};

class Observable {
private:
    std::vector<std::shared_ptr<Observer>> observers_;
    std::mutex mtx_;
public:
    void subscribe(std::shared_ptr<Observer> obs) {
        std::lock_guard<std::mutex> lock(mtx_);
        observers_.push_back(obs);
    }
    void notify(const ModelResponse& response) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto& obs : observers_) {
            obs->onModelResponse(response);
        }
    }
};

// ─── UsageMetrics (Observer) ──────────────────────────────────────────────

class UsageMetrics : public Observer {
private:
    std::vector<double> latencies_;
    std::map<std::string, int> modelCallCount_;
public:
    void onModelResponse(const ModelResponse& response) override {
        latencies_.push_back(response.latencyMs);
        modelCallCount_[response.modelName]++;
    }
    double getLatencyP50() {
        if (latencies_.empty()) return 0.0;
        auto sorted = latencies_;
        std::sort(sorted.begin(), sorted.end());
        return sorted[sorted.size() / 2];
    }
    double getLatencyP99() {
        if (latencies_.empty()) return 0.0;
        auto sorted = latencies_;
        std::sort(sorted.begin(), sorted.end());
        return sorted[static_cast<size_t>(sorted.size() * 0.99)];
    }
    int getModelCallCount(const std::string& model) {
        auto it = modelCallCount_.find(model);
        return it != modelCallCount_.end() ? it->second : 0;
    }
};

// ─── CostTracker (Observer) ──────────────────────────────────────────────

class CostTracker : public Observer {
private:
    double totalCost_ = 0.0;
    std::map<std::string, double> costByTeam_;
public:
    void onModelResponse(const ModelResponse& response) override {
        totalCost_ += response.costUsd;
        // In production, extract team from request metadata
    }
    double getTotalCost() const { return totalCost_; }
};

// ─── Singleton: ProviderRegistry ─────────────────────────────────────────

class ProviderRegistry {
private:
    std::map<std::string, Model> models_;
    static ProviderRegistry* instance_;
    static std::mutex mutex_;
    ProviderRegistry() = default;

public:
    static ProviderRegistry* getInstance() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!instance_) {
            instance_ = new ProviderRegistry();
        }
        return instance_;
    }

    void registerModel(const Model& model) {
        models_[model.name] = model;
    }

    std::optional<Model> getModel(const std::string& name) {
        auto it = models_.find(name);
        if (it != models_.end()) return it->second;
        return std::nullopt;
    }

    std::vector<Model> getModelsByCapability(const std::string& capability) {
        std::vector<Model> result;
        for (const auto& [name, model] : models_) {
            if (std::find(model.capabilities.begin(), model.capabilities.end(), capability) != model.capabilities.end()) {
                result.push_back(model);
            }
        }
        return result;
    }

    std::vector<Model> getAllModels() {
        std::vector<Model> result;
        for (const auto& [name, model] : models_) {
            result.push_back(model);
        }
        return result;
    }
};

ProviderRegistry* ProviderRegistry::instance_ = nullptr;
std::mutex ProviderRegistry::mutex_;

// ─── Singleton: CostManager ──────────────────────────────────────────────

class CostManager {
private:
    std::vector<UsageRecord> records_;
    std::map<std::string, Budget> budgets_;
    static CostManager* instance_;
    static std::mutex mutex_;
    CostManager() = default;

public:
    static CostManager* getInstance() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!instance_) {
            instance_ = new CostManager();
        }
        return instance_;
    }

    void track(const UsageRecord& record) {
        std::lock_guard<std::mutex> lock(mutex_);
        records_.push_back(record);

        auto it = budgets_.find(record.teamId);
        if (it != budgets_.end()) {
            it->second.currentSpend += record.costUsd;
        }
    }

    void setBudget(const std::string& teamId, const Budget& budget) {
        budgets_[teamId] = budget;
    }

    BudgetStatus checkBudget(const std::string& teamId) {
        auto it = budgets_.find(teamId);
        if (it == budgets_.end()) return BudgetStatus::OK;
        if (it->second.currentSpend >= it->second.hardLimit)
            return BudgetStatus::HARD_EXCEEDED;
        if (it->second.currentSpend >= it->second.softLimit)
            return BudgetStatus::SOFT_EXCEEDED;
        return BudgetStatus::OK;
    }

    double getTeamSpend(const std::string& teamId) {
        auto it = budgets_.find(teamId);
        if (it != budgets_.end()) return it->second.currentSpend;
        return 0.0;
    }
};

CostManager* CostManager::instance_ = nullptr;
std::mutex CostManager::mutex_;

// ─── Strategy: ModelRouter ────────────────────────────────────────────────

class ModelRouter {
public:
    virtual ~ModelRouter() = default;
    virtual std::optional<Model> selectModel(const ModelRequest& request) = 0;
};

class CostOptimizedRouter : public ModelRouter {
public:
    std::optional<Model> selectModel(const ModelRequest& request) override {
        auto registry = ProviderRegistry::getInstance();
        std::vector<Model> candidates;

        for (const auto& cap : request.requiredCapabilities) {
            auto models = registry->getModelsByCapability(cap);
            candidates.insert(candidates.end(), models.begin(), models.end());
        }

        if (candidates.empty()) {
            candidates = registry->getAllModels();
        }

        // Remove duplicates and unavailable models
        std::sort(candidates.begin(), candidates.end(),
            [](const Model& a, const Model& b) {
                return a.name < b.name;
            });
        candidates.erase(std::unique(candidates.begin(), candidates.end(),
            [](const Model& a, const Model& b) {
                return a.name == b.name;
            }), candidates.end());
        candidates.erase(std::remove_if(candidates.begin(), candidates.end(),
            [](const Model& m) { return !m.isAvailable; }), candidates.end());

        if (candidates.empty()) return std::nullopt;

        // Pick the cheapest
        auto cheapest = std::min_element(candidates.begin(), candidates.end(),
            [](const Model& a, const Model& b) {
                return (a.costPer1kPromptTokens + a.costPer1kCompletionTokens) <
                       (b.costPer1kPromptTokens + b.costPer1kCompletionTokens);
            });

        return *cheapest;
    }
};

class LatencyOptimizedRouter : public ModelRouter {
public:
    std::optional<Model> selectModel(const ModelRequest& request) override {
        auto registry = ProviderRegistry::getInstance();
        auto models = registry->getAllModels();

        models.erase(std::remove_if(models.begin(), models.end(),
            [](const Model& m) { return !m.isAvailable; }), models.end());

        if (models.empty()) return std::nullopt;

        auto fastest = std::min_element(models.begin(), models.end(),
            [](const Model& a, const Model& b) {
                return a.avgLatencyMs < b.avgLatencyMs;
            });

        return *fastest;
    }
};

class CapabilityBasedRouter : public ModelRouter {
public:
    std::optional<Model> selectModel(const ModelRequest& request) override {
        auto registry = ProviderRegistry::getInstance();
        std::vector<Model> candidates;

        for (const auto& cap : request.requiredCapabilities) {
            auto models = registry->getModelsByCapability(cap);
            candidates.insert(candidates.end(), models.begin(), models.end());
        }

        if (candidates.empty()) return std::nullopt;

        // Prefer models that match ALL required capabilities
        std::map<std::string, int> matchCount;
        for (const auto& model : candidates) {
            matchCount[model.name]++;
        }

        std::string bestModel;
        int bestCount = 0;
        for (const auto& [name, count] : matchCount) {
            if (count > bestCount) {
                bestCount = count;
                bestModel = name;
            }
        }

        return registry->getModel(bestModel);
    }
};

// ─── Interface: ModelProvider ─────────────────────────────────────────────

class ModelProvider {
public:
    virtual ~ModelProvider() = default;
    virtual ModelResponse execute(const ModelRequest& request) = 0;
    virtual std::string getModelName() const = 0;
};

// ─── Concrete Model Provider ──────────────────────────────────────────────

class OpenAIProvider : public ModelProvider {
private:
    std::string apiKey_;
    std::string modelName_;
public:
    OpenAIProvider(const std::string& apiKey, const std::string& modelName)
        : apiKey_(apiKey), modelName_(modelName) {}

    ModelResponse execute(const ModelRequest& request) override {
        auto start = std::chrono::steady_clock::now();

        // Simulate API call
        std::this_thread::sleep_for(std::chrono::milliseconds(200 + rand() % 400));

        auto end = std::chrono::steady_clock::now();
        double latencyMs = std::chrono::duration<double, std::milli>(end - start).count();

        // Simulate occasional failure
        if (rand() % 100 < 5) {
            return ModelResponse{
                .success = false,
                .errorMessage = "OpenAI API rate limit exceeded",
                .modelName = modelName_,
                .provider = "openai",
                .latencyMs = latencyMs
            };
        }

        int promptTokens = request.query.size() / 4;
        int completionTokens = 150 + rand() % 200;

        auto modelOpt = ProviderRegistry::getInstance()->getModel(modelName_);
        double cost = 0.0;
        if (modelOpt) {
            cost = (promptTokens / 1000.0) * modelOpt->costPer1kPromptTokens +
                   (completionTokens / 1000.0) * modelOpt->costPer1kCompletionTokens;
        }

        return ModelResponse{
            .content = "Response from " + modelName_ + ": " + request.query.substr(0, 50) + "...",
            .modelName = modelName_,
            .provider = "openai",
            .promptTokens = promptTokens,
            .completionTokens = completionTokens,
            .costUsd = cost,
            .latencyMs = latencyMs,
            .success = true
        };
    }

    std::string getModelName() const override { return modelName_; }
};

class AnthropicProvider : public ModelProvider {
private:
    std::string apiKey_;
    std::string modelName_;
public:
    AnthropicProvider(const std::string& apiKey, const std::string& modelName)
        : apiKey_(apiKey), modelName_(modelName) {}

    ModelResponse execute(const ModelRequest& request) override {
        auto start = std::chrono::steady_clock::now();
        std::this_thread::sleep_for(std::chrono::milliseconds(300 + rand() % 500));
        auto end = std::chrono::steady_clock::now();
        double latencyMs = std::chrono::duration<double, std::milli>(end - start).count();

        if (rand() % 100 < 3) {
            return ModelResponse{
                .success = false,
                .errorMessage = "Anthropic API overloaded",
                .modelName = modelName_,
                .provider = "anthropic",
                .latencyMs = latencyMs
            };
        }

        int promptTokens = request.query.size() / 4;
        int completionTokens = 200 + rand() % 300;

        auto modelOpt = ProviderRegistry::getInstance()->getModel(modelName_);
        double cost = 0.0;
        if (modelOpt) {
            cost = (promptTokens / 1000.0) * modelOpt->costPer1kPromptTokens +
                   (completionTokens / 1000.0) * modelOpt->costPer1kCompletionTokens;
        }

        return ModelResponse{
            .content = "Response from " + modelName_ + ": " + request.query.substr(0, 50) + "...",
            .modelName = modelName_,
            .provider = "anthropic",
            .promptTokens = promptTokens,
            .completionTokens = completionTokens,
            .costUsd = cost,
            .latencyMs = latencyMs,
            .success = true
        };
    }

    std::string getModelName() const override { return modelName_; }
};

// ─── Proxy: ResponseCache ─────────────────────────────────────────────────

class ResponseCache {
private:
    std::map<std::string, CacheEntry> cache_;
    std::chrono::seconds defaultTtl_{300};
    std::mutex mtx_;

    std::string makeKey(const ModelRequest& request) {
        return request.query + "|" + std::to_string(request.maxTokens);
    }

public:
    std::optional<ModelResponse> get(const ModelRequest& request) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto key = makeKey(request);
        auto it = cache_.find(key);
        if (it == cache_.end()) return std::nullopt;
        if (std::chrono::steady_clock::now() > it->second.expiresAt) {
            cache_.erase(it);
            return std::nullopt;
        }
        it->second.hitCount++;
        return it->second.response;
    }

    void set(const ModelRequest& request, const ModelResponse& response) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto key = makeKey(request);
        cache_[key] = CacheEntry{
            .response = response,
            .expiresAt = std::chrono::steady_clock::now() + defaultTtl_,
            .hitCount = 0
        };
    }

    int getCacheSize() {
        std::lock_guard<std::mutex> lock(mtx_);
        return cache_.size();
    }
};

// ─── Template Method: PromptPipeline ──────────────────────────────────────

class PromptPipeline {
public:
    virtual ~PromptPipeline() = default;

    std::string build(const ModelRequest& request) {
        std::string prompt;
        prompt = applySystemPrompt(prompt);
        prompt = injectContext(prompt);
        prompt = injectUserPrompt(prompt, request.query);
        prompt = formatOutput(prompt);
        return prompt;
    }

protected:
    virtual std::string applySystemPrompt(const std::string& base) = 0;
    virtual std::string injectContext(const std::string& base) = 0;
    virtual std::string injectUserPrompt(const std::string& base, const std::string& query) = 0;
    virtual std::string formatOutput(const std::string& base) = 0;
};

class CodeAssistantPrompt : public PromptPipeline {
protected:
    std::string applySystemPrompt(const std::string& base) override {
        return base + "You are an expert software engineer. ";
    }
    std::string injectContext(const std::string& base) override {
        return base + "The user is working in C++17. ";
    }
    std::string injectUserPrompt(const std::string& base, const std::string& query) override {
        return base + "User request: " + query + "\n";
    }
    std::string formatOutput(const std::string& base) override {
        return base + "Provide code examples. Format with markdown code blocks.";
    }
};

class GeneralAssistantPrompt : public PromptPipeline {
protected:
    std::string applySystemPrompt(const std::string& base) override {
        return base + "You are a helpful assistant. ";
    }
    std::string injectContext(const std::string& base) override {
        return base + "Current date: 2026-05-31. ";
    }
    std::string injectUserPrompt(const std::string& base, const std::string& query) override {
        return base + "User says: " + query + "\n";
    }
    std::string formatOutput(const std::string& base) override {
        return base + "Respond concisely and accurately.";
    }
};

// ─── Decorator Pattern ────────────────────────────────────────────────────

class ModelProviderDecorator : public ModelProvider {
protected:
    std::shared_ptr<ModelProvider> wrapped_;
public:
    ModelProviderDecorator(std::shared_ptr<ModelProvider> wrapped)
        : wrapped_(std::move(wrapped)) {}
    std::string getModelName() const override { return wrapped_->getModelName(); }
};

class LoggingDecorator : public ModelProviderDecorator {
public:
    using ModelProviderDecorator::ModelProviderDecorator;

    ModelResponse execute(const ModelRequest& request) override {
        std::cout << "[LOG] Calling " << wrapped_->getModelName()
                  << " for user " << request.userId << std::endl;
        auto response = wrapped_->execute(request);
        std::cout << "[LOG] Response from " << wrapped_->getModelName()
                  << ": success=" << response.success
                  << " latency=" << response.latencyMs << "ms" << std::endl;
        return response;
    }
};

class CachingDecorator : public ModelProviderDecorator {
private:
    std::shared_ptr<ResponseCache> cache_;
public:
    CachingDecorator(std::shared_ptr<ModelProvider> wrapped,
                     std::shared_ptr<ResponseCache> cache)
        : ModelProviderDecorator(std::move(wrapped)), cache_(std::move(cache)) {}

    ModelResponse execute(const ModelRequest& request) override {
        auto cached = cache_->get(request);
        if (cached) {
            std::cout << "[CACHE] HIT for " << wrapped_->getModelName() << std::endl;
            return *cached;
        }
        auto response = wrapped_->execute(request);
        if (response.success) {
            cache_->set(request, response);
        }
        return response;
    }
};

class CostTrackingDecorator : public ModelProviderDecorator {
public:
    using ModelProviderDecorator::ModelProviderDecorator;

    ModelResponse execute(const ModelRequest& request) override {
        auto response = wrapped_->execute(request);
        if (response.success) {
            UsageRecord record{
                .userId = request.userId,
                .teamId = request.teamId,
                .modelName = response.modelName,
                .promptTokens = response.promptTokens,
                .completionTokens = response.completionTokens,
                .costUsd = response.costUsd,
                .latencyMs = response.latencyMs,
                .timestamp = std::chrono::system_clock::now()
            };
            CostManager::getInstance()->track(record);
        }
        return response;
    }
};

class RateLimitingDecorator : public ModelProviderDecorator {
private:
    int maxRequestsPerMinute_;
    std::vector<std::chrono::steady_clock::time_point> requestTimes_;
public:
    RateLimitingDecorator(std::shared_ptr<ModelProvider> wrapped, int maxRpm)
        : ModelProviderDecorator(std::move(wrapped)), maxRequestsPerMinute_(maxRpm) {}

    ModelResponse execute(const ModelRequest& request) override {
        auto now = std::chrono::steady_clock::now();
        // Remove requests older than 1 minute
        auto cutoff = now - std::chrono::minutes(1);
        requestTimes_.erase(
            std::remove_if(requestTimes_.begin(), requestTimes_.end(),
                [cutoff](const auto& t) { return t < cutoff; }),
            requestTimes_.end());

        if (requestTimes_.size() >= static_cast<size_t>(maxRequestsPerMinute_)) {
            ModelResponse limitResponse;
            limitResponse.success = false;
            limitResponse.errorMessage = "Rate limit exceeded for " + wrapped_->getModelName();
            limitResponse.modelName = wrapped_->getModelName();
            return limitResponse;
        }

        requestTimes_.push_back(now);
        return wrapped_->execute(request);
    }
};

// ─── Chain of Responsibility: FallbackChain ───────────────────────────────

class FallbackChain {
private:
    std::vector<std::shared_ptr<ModelProvider>> chain_;
    int maxRetries_;

public:
    explicit FallbackChain(int maxRetries = 2) : maxRetries_(maxRetries) {}

    void addProvider(std::shared_ptr<ModelProvider> provider) {
        chain_.push_back(std::move(provider));
    }

    ModelResponse execute(const ModelRequest& request) {
        for (size_t i = 0; i < chain_.size(); ++i) {
            std::cout << "[FALLBACK] Attempt " << (i + 1) << "/" << chain_.size()
                      << " with " << chain_[i]->getModelName() << std::endl;

            for (int retry = 0; retry < maxRetries_; ++retry) {
                if (retry > 0) {
                    std::cout << "[FALLBACK] Retry " << retry << "/" << maxRetries_
                              << " for " << chain_[i]->getModelName() << std::endl;
                }
                auto response = chain_[i]->execute(request);
                if (response.success) {
                    std::cout << "[FALLBACK] Success with " << chain_[i]->getModelName() << std::endl;
                    return response;
                }
                std::cout << "[FALLBACK] " << chain_[i]->getModelName()
                          << " failed: " << response.errorMessage << std::endl;
                if (retry < maxRetries_ - 1) {
                    std::this_thread::sleep_for(std::chrono::milliseconds(100 * (retry + 1)));
                }
            }
        }

        ModelResponse failed;
        failed.success = false;
        failed.errorMessage = "All providers in fallback chain failed";
        return failed;
    }
};

// ─── Facade: AIGateway ────────────────────────────────────────────────────

class AIGateway : public Observable {
private:
    std::shared_ptr<ModelRouter> router_;
    std::shared_ptr<FallbackChain> fallbackChain_;
    std::shared_ptr<PromptPipeline> promptPipeline_;
    std::shared_ptr<ResponseCache> cache_;
    std::shared_ptr<UsageMetrics> metrics_;
    std::shared_ptr<CostTracker> costTracker_;

public:
    AIGateway(std::shared_ptr<ModelRouter> router,
              std::shared_ptr<FallbackChain> fallback,
              std::shared_ptr<PromptPipeline> pipeline)
        : router_(std::move(router))
        , fallbackChain_(std::move(fallback))
        , promptPipeline_(std::move(pipeline))
        , cache_(std::make_shared<ResponseCache>())
        , metrics_(std::make_shared<UsageMetrics>())
        , costTracker_(std::make_shared<CostTracker>())
    {
        subscribe(metrics_);
        subscribe(costTracker_);
    }

    ModelResponse call(ModelRequest request) {
        auto budgetStatus = CostManager::getInstance()->checkBudget(request.teamId);
        if (budgetStatus == BudgetStatus::HARD_EXCEEDED) {
            ModelResponse blocked;
            blocked.success = false;
            blocked.errorMessage = "Budget exceeded for team " + request.teamId;
            return blocked;
        }

        if (budgetStatus == BudgetStatus::SOFT_EXCEEDED) {
            std::cout << "[WARN] Soft budget exceeded for team " << request.teamId << std::endl;
        }

        // Check cache first
        auto cached = cache_->get(request);
        if (cached) {
            return *cached;
        }

        // Build prompt via Template Method
        std::string builtPrompt = promptPipeline_->build(request);
        std::cout << "[GATEWAY] Built prompt (" << builtPrompt.size() << " chars)" << std::endl;

        // Route to best model via Strategy
        auto selectedModel = router_->selectModel(request);
        if (!selectedModel) {
            ModelResponse failed;
            failed.success = false;
            failed.errorMessage = "No suitable model found";
            return failed;
        }

        std::cout << "[GATEWAY] Selected model: " << selectedModel->name << std::endl;

        // Build decorated provider
        // Inner: actual provider → CostTrackingDecorator → LoggingDecorator → CachingDecorator → RateLimitingDecorator
        auto registry = ProviderRegistry::getInstance();

        std::shared_ptr<ModelProvider> provider;
        if (selectedModel->provider == "openai") {
            provider = std::make_shared<OpenAIProvider>("sk-..." , selectedModel->name);
        } else {
            provider = std::make_shared<AnthropicProvider>("sk-ant-...", selectedModel->name);
        }

        // Wrap with decorators
        provider = std::make_shared<CostTrackingDecorator>(provider);
        provider = std::make_shared<LoggingDecorator>(provider);
        provider = std::make_shared<CachingDecorator>(provider, cache_);
        provider = std::make_shared<RateLimitingDecorator>(provider, 60);

        // Execute through fallback chain
        request.query = builtPrompt;
        fallbackChain_->addProvider(provider);
        auto response = fallbackChain_->execute(request);

        // Notify observers
        notify(response);

        return response;
    }

    std::shared_ptr<UsageMetrics> getMetrics() const { return metrics_; }
    std::shared_ptr<CostTracker> getCostTracker() const { return costTracker_; }
};

// ─── Demo ─────────────────────────────────────────────────────────────────

int main() {
    srand(time(nullptr));

    // Register models
    auto registry = ProviderRegistry::getInstance();
    registry->registerModel({"gpt-4o", "openai", {"code", "reasoning", "vision"},
                             2.50, 10.00, 800.0, true});
    registry->registerModel({"gpt-4o-mini", "openai", {"code", "reasoning"},
                             0.15, 0.60, 400.0, true});
    registry->registerModel({"claude-3-opus", "anthropic", {"code", "reasoning", "vision"},
                             3.00, 15.00, 1200.0, true});
    registry->registerModel({"claude-3-haiku", "anthropic", {"code"},
                             0.25, 1.25, 300.0, true});

    // Set budget
    CostManager::getInstance()->setBudget("team-alpha", Budget{50.0, 100.0, 0.0, "monthly"});

    // Build gateway
    auto costRouter = std::make_shared<CostOptimizedRouter>();
    auto fallback = std::make_shared<FallbackChain>(2);
    auto promptPipeline = std::make_shared<CodeAssistantPrompt>();

    AIGateway gateway(costRouter, fallback, promptPipeline);

    // Make requests
    for (int i = 0; i < 3; ++i) {
        std::cout << "\n--- Request " << (i + 1) << " ---" << std::endl;
        ModelRequest req{
            .query = "Write a function to merge two sorted linked lists",
            .userId = "user-42",
            .teamId = "team-alpha",
            .requiredCapabilities = {"code"},
            .priority = i
        };

        auto response = gateway.call(req);

        std::cout << "Result: "
                  << (response.success ? "SUCCESS" : "FAILED")
                  << " | Model: " << response.modelName
                  << " | Cost: $" << response.costUsd
                  << " | Latency: " << response.latencyMs << "ms"
                  << std::endl;
    }

    std::cout << "\n--- Metrics ---" << std::endl;
    std::cout << "P50 Latency: " << gateway.getMetrics()->getLatencyP50() << "ms" << std::endl;
    std::cout << "Total Cost: $" << gateway.getCostTracker()->getTotalCost() << std::endl;
    std::cout << "Cache entries: " << gateway.getMetrics()->getModelCallCount("gpt-4o-mini") << std::endl;

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ─── Core Types (JSDoc) ─────────────────────────────────────────────────

/**
 * @typedef {Object} ModelRequest
 * @property {string} query
 * @property {string} userId
 * @property {string} teamId
 * @property {string[]} requiredCapabilities
 * @property {number} maxTokens
 * @property {number} temperature
 * @property {number} priority
 */

/**
 * @typedef {Object} ModelResponse
 * @property {string} content
 * @property {string} modelName
 * @property {string} provider
 * @property {number} promptTokens
 * @property {number} completionTokens
 * @property {number} costUsd
 * @property {number} latencyMs
 * @property {boolean} success
 * @property {string} errorMessage
 */

/**
 * @typedef {Object} Model
 * @property {string} name
 * @property {string} provider
 * @property {string[]} capabilities
 * @property {number} costPer1kPromptTokens
 * @property {number} costPer1kCompletionTokens
 * @property {number} avgLatencyMs
 * @property {boolean} isAvailable
 */

// ─── Observable (Observer Pattern Support) ───────────────────────────────

class Observable {
  constructor() {
    this.observers = [];
  }

  subscribe(observer) {
    this.observers.push(observer);
  }

  notify(response) {
    for (const obs of this.observers) {
      obs.onModelResponse(response);
    }
  }
}

// ─── Observers ───────────────────────────────────────────────────────────

class UsageMetrics {
  constructor() {
    this.latencies = [];
    this.modelCallCount = new Map();
  }

  onModelResponse(response) {
    this.latencies.push(response.latencyMs);
    const count = this.modelCallCount.get(response.modelName) || 0;
    this.modelCallCount.set(response.modelName, count + 1);
  }

  getLatencyP50() {
    if (this.latencies.length === 0) return 0;
    const sorted = [...this.latencies].sort((a, b) => a - b);
    return sorted[Math.floor(sorted.length / 2)];
  }

  getLatencyP99() {
    if (this.latencies.length === 0) return 0;
    const sorted = [...this.latencies].sort((a, b) => a - b);
    return sorted[Math.floor(sorted.length * 0.99)];
  }

  getModelCallCount(modelName) {
    return this.modelCallCount.get(modelName) || 0;
  }
}

class CostTracker {
  constructor() {
    this.totalCost = 0;
    this.costByTeam = new Map();
  }

  onModelResponse(response) {
    this.totalCost += response.costUsd;
  }

  getTotalCost() {
    return this.totalCost;
  }
}

// ─── Singleton: ProviderRegistry ────────────────────────────────────────

class ProviderRegistry {
  constructor() {
    this.models = new Map();
  }

  static getInstance() {
    if (!ProviderRegistry._instance) {
      ProviderRegistry._instance = new ProviderRegistry();
    }
    return ProviderRegistry._instance;
  }

  registerModel(model) {
    this.models.set(model.name, model);
  }

  getModel(name) {
    return this.models.get(name);
  }

  getModelsByCapability(capability) {
    return [...this.models.values()].filter(m =>
      m.capabilities.includes(capability) && m.isAvailable
    );
  }

  getAllModels() {
    return [...this.models.values()].filter(m => m.isAvailable);
  }
}

ProviderRegistry._instance = null;

// ─── Singleton: CostManager ─────────────────────────────────────────────

class CostManager {
  constructor() {
    this.records = [];
    this.budgets = new Map();
  }

  static getInstance() {
    if (!CostManager._instance) {
      CostManager._instance = new CostManager();
    }
    return CostManager._instance;
  }

  track(record) {
    this.records.push(record);
    const budget = this.budgets.get(record.teamId);
    if (budget) {
      budget.currentSpend += record.costUsd;
    }
  }

  setBudget(teamId, softLimit, hardLimit, period) {
    this.budgets.set(teamId, {
      softLimit,
      hardLimit,
      currentSpend: 0,
      period
    });
  }

  checkBudget(teamId) {
    const budget = this.budgets.get(teamId);
    if (!budget) return 'OK';
    if (budget.currentSpend >= budget.hardLimit) return 'HARD_EXCEEDED';
    if (budget.currentSpend >= budget.softLimit) return 'SOFT_EXCEEDED';
    return 'OK';
  }

  getTeamSpend(teamId) {
    const budget = this.budgets.get(teamId);
    return budget ? budget.currentSpend : 0;
  }
}

CostManager._instance = null;

// ─── Strategy: ModelRouter ──────────────────────────────────────────────

class ModelRouter {
  selectModel(request) {
    throw new Error('selectModel() must be implemented');
  }
}

class CostOptimizedRouter extends ModelRouter {
  selectModel(request) {
    const registry = ProviderRegistry.getInstance();
    let candidates = [];

    for (const cap of request.requiredCapabilities) {
      candidates.push(...registry.getModelsByCapability(cap));
    }

    if (candidates.length === 0) {
      candidates = registry.getAllModels();
    }

    // Deduplicate by name
    const seen = new Set();
    candidates = candidates.filter(m => {
      const dup = seen.has(m.name);
      seen.add(m.name);
      return !dup;
    });

    if (candidates.length === 0) return null;

    const costKey = m => m.costPer1kPromptTokens + m.costPer1kCompletionTokens;
    return candidates.reduce((best, m) => costKey(m) < costKey(best) ? m : best);
  }
}

class LatencyOptimizedRouter extends ModelRouter {
  selectModel(request) {
    const models = ProviderRegistry.getInstance().getAllModels();
    if (models.length === 0) return null;
    return models.reduce((fastest, m) => m.avgLatencyMs < fastest.avgLatencyMs ? m : fastest);
  }
}

class CapabilityBasedRouter extends ModelRouter {
  selectModel(request) {
    const registry = ProviderRegistry.getInstance();
    if (request.requiredCapabilities.length === 0) {
      return registry.getAllModels()[0] || null;
    }

    const candidates = [];
    for (const cap of request.requiredCapabilities) {
      candidates.push(...registry.getModelsByCapability(cap));
    }

    if (candidates.length === 0) return null;

    // Find model matching most capabilities
    const matchCount = new Map();
    for (const m of candidates) {
      matchCount.set(m.name, (matchCount.get(m.name) || 0) + 1);
    }

    let bestName = null;
    let bestCount = 0;
    for (const [name, count] of matchCount) {
      if (count > bestCount) {
        bestCount = count;
        bestName = name;
      }
    }

    return registry.getModel(bestName);
  }
}

// ─── ModelProvider Interface ─────────────────────────────────────────────

class ModelProvider {
  execute(request) {
    throw new Error('execute() must be implemented');
  }
  getModelName() {
    throw new Error('getModelName() must be implemented');
  }
}

// ─── Concrete Providers ──────────────────────────────────────────────────

class OpenAIProvider extends ModelProvider {
  constructor(apiKey, modelName) {
    super();
    this.apiKey = apiKey;
    this.modelName = modelName;
  }

  async execute(request) {
    const start = Date.now();
    await new Promise(r => setTimeout(r, 200 + Math.random() * 400));
    const latencyMs = Date.now() - start;

    if (Math.random() < 0.05) {
      return { success: false, errorMessage: 'OpenAI rate limit', modelName: this.modelName, provider: 'openai', latencyMs };
    }

    const promptTokens = Math.ceil(request.query.length / 4);
    const completionTokens = 150 + Math.floor(Math.random() * 200);
    const model = ProviderRegistry.getInstance().getModel(this.modelName);
    const cost = model
      ? (promptTokens / 1000) * model.costPer1kPromptTokens +
        (completionTokens / 1000) * model.costPer1kCompletionTokens
      : 0;

    return {
      content: `Response from ${this.modelName}: ${request.query.slice(0, 50)}...`,
      modelName: this.modelName,
      provider: 'openai',
      promptTokens,
      completionTokens,
      costUsd: cost,
      latencyMs,
      success: true
    };
  }

  getModelName() { return this.modelName; }
}

class AnthropicProvider extends ModelProvider {
  constructor(apiKey, modelName) {
    super();
    this.apiKey = apiKey;
    this.modelName = modelName;
  }

  async execute(request) {
    const start = Date.now();
    await new Promise(r => setTimeout(r, 300 + Math.random() * 500));
    const latencyMs = Date.now() - start;

    if (Math.random() < 0.03) {
      return { success: false, errorMessage: 'Anthropic overloaded', modelName: this.modelName, provider: 'anthropic', latencyMs };
    }

    const promptTokens = Math.ceil(request.query.length / 4);
    const completionTokens = 200 + Math.floor(Math.random() * 300);
    const model = ProviderRegistry.getInstance().getModel(this.modelName);
    const cost = model
      ? (promptTokens / 1000) * model.costPer1kPromptTokens +
        (completionTokens / 1000) * model.costPer1kCompletionTokens
      : 0;

    return {
      content: `Response from ${this.modelName}: ${request.query.slice(0, 50)}...`,
      modelName: this.modelName,
      provider: 'anthropic',
      promptTokens,
      completionTokens,
      costUsd: cost,
      latencyMs,
      success: true
    };
  }

  getModelName() { return this.modelName; }
}

// ─── Proxy: ResponseCache ───────────────────────────────────────────────

class ResponseCache {
  constructor(ttlSeconds = 300) {
    this.cache = new Map();
    this.ttlMs = ttlSeconds * 1000;
  }

  _makeKey(request) {
    return `${request.query}|${request.maxTokens}`;
  }

  get(request) {
    const key = this._makeKey(request);
    const entry = this.cache.get(key);
    if (!entry) return null;
    if (Date.now() > entry.expiresAt) {
      this.cache.delete(key);
      return null;
    }
    entry.hitCount++;
    return entry.response;
  }

  set(request, response) {
    const key = this._makeKey(request);
    this.cache.set(key, {
      response,
      expiresAt: Date.now() + this.ttlMs,
      hitCount: 0
    });
  }

  size() {
    return this.cache.size;
  }
}

// ─── Template Method: PromptPipeline ─────────────────────────────────────

class PromptPipeline {
  build(request) {
    let prompt = '';
    prompt = this.applySystemPrompt(prompt);
    prompt = this.injectContext(prompt);
    prompt = this.injectUserPrompt(prompt, request.query);
    prompt = this.formatOutput(prompt);
    return prompt;
  }

  applySystemPrompt(base) { throw new Error('Must implement'); }
  injectContext(base) { throw new Error('Must implement'); }
  injectUserPrompt(base, query) { throw new Error('Must implement'); }
  formatOutput(base) { throw new Error('Must implement'); }
}

class CodeAssistantPrompt extends PromptPipeline {
  applySystemPrompt(base) { return base + 'You are an expert software engineer. '; }
  injectContext(base) { return base + 'The user works in JavaScript. '; }
  injectUserPrompt(base, query) { return base + `User request: ${query}\n`; }
  formatOutput(base) { return base + 'Provide code examples.'; }
}

class GeneralAssistantPrompt extends PromptPipeline {
  applySystemPrompt(base) { return base + 'You are a helpful assistant. '; }
  injectContext(base) { return base + 'Current date: 2026-05-31. '; }
  injectUserPrompt(base, query) { return base + `User says: ${query}\n`; }
  formatOutput(base) { return base + 'Respond concisely.'; }
}

// ─── Decorator Pattern ──────────────────────────────────────────────────

class ModelProviderDecorator extends ModelProvider {
  constructor(wrapped) {
    super();
    this.wrapped = wrapped;
  }
  getModelName() { return this.wrapped.getModelName(); }
}

class LoggingDecorator extends ModelProviderDecorator {
  async execute(request) {
    console.log(`[LOG] Calling ${this.wrapped.getModelName()} for user ${request.userId}`);
    const response = await this.wrapped.execute(request);
    console.log(`[LOG] Response: success=${response.success} latency=${response.latencyMs}ms`);
    return response;
  }
}

class CachingDecorator extends ModelProviderDecorator {
  constructor(wrapped, cache) {
    super(wrapped);
    this.cache = cache;
  }

  async execute(request) {
    const cached = this.cache.get(request);
    if (cached) {
      console.log(`[CACHE] HIT for ${this.wrapped.getModelName()}`);
      return cached;
    }
    const response = await this.wrapped.execute(request);
    if (response.success) {
      this.cache.set(request, response);
    }
    return response;
  }
}

class CostTrackingDecorator extends ModelProviderDecorator {
  async execute(request) {
    const response = await this.wrapped.execute(request);
    if (response.success) {
      CostManager.getInstance().track({
        userId: request.userId,
        teamId: request.teamId,
        modelName: response.modelName,
        promptTokens: response.promptTokens,
        completionTokens: response.completionTokens,
        costUsd: response.costUsd,
        latencyMs: response.latencyMs,
        timestamp: new Date()
      });
    }
    return response;
  }
}

class RateLimitingDecorator extends ModelProviderDecorator {
  constructor(wrapped, maxRpm = 60) {
    super(wrapped);
    this.maxRpm = maxRpm;
    this.requestTimes = [];
  }

  async execute(request) {
    const now = Date.now();
    const cutoff = now - 60000;
    this.requestTimes = this.requestTimes.filter(t => t >= cutoff);

    if (this.requestTimes.length >= this.maxRpm) {
      return {
        success: false,
        errorMessage: `Rate limit exceeded for ${this.wrapped.getModelName()}`,
        modelName: this.wrapped.getModelName()
      };
    }

    this.requestTimes.push(now);
    return this.wrapped.execute(request);
  }
}

// ─── Chain of Responsibility: FallbackChain ──────────────────────────────

class FallbackChain {
  constructor(maxRetries = 2) {
    this.chain = [];
    this.maxRetries = maxRetries;
  }

  addProvider(provider) {
    this.chain.push(provider);
  }

  async execute(request) {
    for (let i = 0; i < this.chain.length; i++) {
      console.log(`[FALLBACK] Attempt ${i + 1}/${this.chain.length} with ${this.chain[i].getModelName()}`);

      for (let retry = 0; retry < this.maxRetries; retry++) {
        if (retry > 0) {
          console.log(`[FALLBACK] Retry ${retry}/${this.maxRetries}`);
        }

        const response = await this.chain[i].execute(request);
        if (response.success) {
          console.log(`[FALLBACK] Success with ${this.chain[i].getModelName()}`);
          return response;
        }

        console.log(`[FALLBACK] Failed: ${response.errorMessage}`);
        if (retry < this.maxRetries - 1) {
          await new Promise(r => setTimeout(r, 100 * (retry + 1)));
        }
      }
    }

    return { success: false, errorMessage: 'All providers failed' };
  }
}

// ─── Facade: AIGateway ───────────────────────────────────────────────────

class AIGateway extends Observable {
  constructor(router, fallback, pipeline) {
    super();
    this.router = router;
    this.fallback = fallback;
    this.pipeline = pipeline;
    this.cache = new ResponseCache();
    this.metrics = new UsageMetrics();
    this.costTracker = new CostTracker();
    this.subscribe(this.metrics);
    this.subscribe(this.costTracker);
  }

  async call(request) {
    const budgetStatus = CostManager.getInstance().checkBudget(request.teamId);
    if (budgetStatus === 'HARD_EXCEEDED') {
      return { success: false, errorMessage: `Budget exceeded for team ${request.teamId}` };
    }
    if (budgetStatus === 'SOFT_EXCEEDED') {
      console.log(`[WARN] Soft budget exceeded for team ${request.teamId}`);
    }

    const cached = this.cache.get(request);
    if (cached) return cached;

    const builtPrompt = this.pipeline.build(request);
    console.log(`[GATEWAY] Built prompt (${builtPrompt.length} chars)`);

    const selectedModel = this.router.selectModel(request);
    if (!selectedModel) {
      return { success: false, errorMessage: 'No suitable model found' };
    }

    console.log(`[GATEWAY] Selected model: ${selectedModel.name}`);

    let provider;
    if (selectedModel.provider === 'openai') {
      provider = new OpenAIProvider('sk-...', selectedModel.name);
    } else {
      provider = new AnthropicProvider('sk-ant-...', selectedModel.name);
    }

    provider = new CostTrackingDecorator(provider);
    provider = new LoggingDecorator(provider);
    provider = new CachingDecorator(provider, this.cache);
    provider = new RateLimitingDecorator(provider, 60);

    request.query = builtPrompt;
    this.fallback.chain = [];
    this.fallback.addProvider(provider);
    const response = await this.fallback.execute(request);

    this.notify(response);
    return response;
  }

  getMetrics() { return this.metrics; }
  getCostTracker() { return this.costTracker; }
}

// ─── Demo ───────────────────────────────────────────────────────────────

async function main() {
  const registry = ProviderRegistry.getInstance();
  registry.registerModel({ name: 'gpt-4o', provider: 'openai', capabilities: ['code', 'reasoning', 'vision'], costPer1kPromptTokens: 2.50, costPer1kCompletionTokens: 10.00, avgLatencyMs: 800, isAvailable: true });
  registry.registerModel({ name: 'gpt-4o-mini', provider: 'openai', capabilities: ['code', 'reasoning'], costPer1kPromptTokens: 0.15, costPer1kCompletionTokens: 0.60, avgLatencyMs: 400, isAvailable: true });
  registry.registerModel({ name: 'claude-3-opus', provider: 'anthropic', capabilities: ['code', 'reasoning', 'vision'], costPer1kPromptTokens: 3.00, costPer1kCompletionTokens: 15.00, avgLatencyMs: 1200, isAvailable: true });
  registry.registerModel({ name: 'claude-3-haiku', provider: 'anthropic', capabilities: ['code'], costPer1kPromptTokens: 0.25, costPer1kCompletionTokens: 1.25, avgLatencyMs: 300, isAvailable: true });

  CostManager.getInstance().setBudget('team-alpha', 50, 100, 'monthly');

  const costRouter = new CostOptimizedRouter();
  const fallback = new FallbackChain(2);
  const promptPipeline = new CodeAssistantPrompt();
  const gateway = new AIGateway(costRouter, fallback, promptPipeline);

  for (let i = 0; i < 3; i++) {
    console.log(`\n--- Request ${i + 1} ---`);
    const response = await gateway.call({
      query: 'Write a function to merge two sorted linked lists',
      userId: 'user-42',
      teamId: 'team-alpha',
      requiredCapabilities: ['code'],
      maxTokens: 2048,
      temperature: 0.7,
      priority: i
    });

    console.log(`Result: ${response.success ? 'SUCCESS' : 'FAILED'} | Model: ${response.modelName} | Cost: $${response.costUsd?.toFixed(4)} | Latency: ${response.latencyMs?.toFixed(0)}ms`);
  }

  console.log('\n--- Metrics ---');
  console.log(`P50 Latency: ${gateway.getMetrics().getLatencyP50().toFixed(0)}ms`);
  console.log(`Total Cost: $${gateway.getCostTracker().getTotalCost().toFixed(4)}`);
}

main().catch(console.error);
```

### TypeScript

```typescript
// ─── Core Types ──────────────────────────────────────────────────────────

interface ModelRequest {
  query: string;
  userId: string;
  teamId: string;
  requiredCapabilities: string[];
  maxTokens: number;
  temperature: number;
  priority: number;
}

interface ModelResponse {
  content: string;
  modelName: string;
  provider: string;
  promptTokens: number;
  completionTokens: number;
  costUsd: number;
  latencyMs: number;
  success: boolean;
  errorMessage?: string;
}

interface Model {
  name: string;
  provider: string;
  capabilities: string[];
  costPer1kPromptTokens: number;
  costPer1kCompletionTokens: number;
  avgLatencyMs: number;
  isAvailable: boolean;
}

interface UsageRecord {
  userId: string;
  teamId: string;
  modelName: string;
  promptTokens: number;
  completionTokens: number;
  costUsd: number;
  latencyMs: number;
  timestamp: Date;
}

interface Budget {
  softLimit: number;
  hardLimit: number;
  currentSpend: number;
  period: 'daily' | 'monthly';
}

type BudgetStatus = 'OK' | 'SOFT_EXCEEDED' | 'HARD_EXCEEDED';

interface CacheEntry {
  response: ModelResponse;
  expiresAt: number;
  hitCount: number;
}

// ─── Observer Pattern ────────────────────────────────────────────────────

interface Observer {
  onModelResponse(response: ModelResponse): void;
}

class Observable {
  private observers: Observer[] = [];

  subscribe(observer: Observer): void {
    this.observers.push(observer);
  }

  protected notify(response: ModelResponse): void {
    for (const obs of this.observers) {
      obs.onModelResponse(response);
    }
  }
}

// ─── Observers ───────────────────────────────────────────────────────────

class UsageMetrics implements Observer {
  private latencies: number[] = [];
  private modelCallCount: Map<string, number> = new Map();

  onModelResponse(response: ModelResponse): void {
    this.latencies.push(response.latencyMs);
    const count = this.modelCallCount.get(response.modelName) ?? 0;
    this.modelCallCount.set(response.modelName, count + 1);
  }

  getLatencyP50(): number {
    if (this.latencies.length === 0) return 0;
    const sorted = [...this.latencies].sort((a, b) => a - b);
    return sorted[Math.floor(sorted.length / 2)];
  }

  getLatencyP99(): number {
    if (this.latencies.length === 0) return 0;
    const sorted = [...this.latencies].sort((a, b) => a - b);
    return sorted[Math.floor(sorted.length * 0.99)];
  }

  getModelCallCount(modelName: string): number {
    return this.modelCallCount.get(modelName) ?? 0;
  }
}

class CostTracker implements Observer {
  private totalCost: number = 0;

  onModelResponse(response: ModelResponse): void {
    this.totalCost += response.costUsd;
  }

  getTotalCost(): number {
    return this.totalCost;
  }
}

// ─── Singleton: ProviderRegistry ────────────────────────────────────────

class ProviderRegistry {
  private models: Map<string, Model> = new Map();
  private static instance: ProviderRegistry | null = null;

  private constructor() {}

  static getInstance(): ProviderRegistry {
    if (!ProviderRegistry.instance) {
      ProviderRegistry.instance = new ProviderRegistry();
    }
    return ProviderRegistry.instance;
  }

  registerModel(model: Model): void {
    this.models.set(model.name, model);
  }

  getModel(name: string): Model | undefined {
    return this.models.get(name);
  }

  getModelsByCapability(capability: string): Model[] {
    return [...this.models.values()].filter(
      m => m.capabilities.includes(capability) && m.isAvailable
    );
  }

  getAllModels(): Model[] {
    return [...this.models.values()].filter(m => m.isAvailable);
  }
}

// ─── Singleton: CostManager ─────────────────────────────────────────────

class CostManager {
  private records: UsageRecord[] = [];
  private budgets: Map<string, Budget> = new Map();
  private static instance: CostManager | null = null;

  private constructor() {}

  static getInstance(): CostManager {
    if (!CostManager.instance) {
      CostManager.instance = new CostManager();
    }
    return CostManager.instance;
  }

  track(record: UsageRecord): void {
    this.records.push(record);
    const budget = this.budgets.get(record.teamId);
    if (budget) {
      budget.currentSpend += record.costUsd;
    }
  }

  setBudget(teamId: string, softLimit: number, hardLimit: number, period: 'daily' | 'monthly'): void {
    this.budgets.set(teamId, { softLimit, hardLimit, currentSpend: 0, period });
  }

  checkBudget(teamId: string): BudgetStatus {
    const budget = this.budgets.get(teamId);
    if (!budget) return 'OK';
    if (budget.currentSpend >= budget.hardLimit) return 'HARD_EXCEEDED';
    if (budget.currentSpend >= budget.softLimit) return 'SOFT_EXCEEDED';
    return 'OK';
  }

  getTeamSpend(teamId: string): number {
    return this.budgets.get(teamId)?.currentSpend ?? 0;
  }
}

// ─── Strategy: ModelRouter ──────────────────────────────────────────────

interface ModelRouter {
  selectModel(request: ModelRequest): Model | null;
}

class CostOptimizedRouter implements ModelRouter {
  selectModel(request: ModelRequest): Model | null {
    const registry = ProviderRegistry.getInstance();
    let candidates: Model[] = [];

    for (const cap of request.requiredCapabilities) {
      candidates.push(...registry.getModelsByCapability(cap));
    }

    if (candidates.length === 0) {
      candidates = registry.getAllModels();
    }

    const seen = new Set<string>();
    candidates = candidates.filter(m => {
      const dup = seen.has(m.name);
      seen.add(m.name);
      return !dup;
    });

    if (candidates.length === 0) return null;

    const costKey = (m: Model) => m.costPer1kPromptTokens + m.costPer1kCompletionTokens;
    return candidates.reduce((best, m) => costKey(m) < costKey(best) ? m : best);
  }
}

class LatencyOptimizedRouter implements ModelRouter {
  selectModel(request: ModelRequest): Model | null {
    const models = ProviderRegistry.getInstance().getAllModels();
    if (models.length === 0) return null;
    return models.reduce((fastest, m) => m.avgLatencyMs < fastest.avgLatencyMs ? m : fastest);
  }
}

class CapabilityBasedRouter implements ModelRouter {
  selectModel(request: ModelRequest): Model | null {
    const registry = ProviderRegistry.getInstance();
    if (request.requiredCapabilities.length === 0) {
      return registry.getAllModels()[0] ?? null;
    }

    const candidates: Model[] = [];
    for (const cap of request.requiredCapabilities) {
      candidates.push(...registry.getModelsByCapability(cap));
    }

    if (candidates.length === 0) return null;

    const matchCount = new Map<string, number>();
    for (const m of candidates) {
      matchCount.set(m.name, (matchCount.get(m.name) ?? 0) + 1);
    }

    let bestName: string | null = null;
    let bestCount = 0;
    for (const [name, count] of matchCount) {
      if (count > bestCount) {
        bestCount = count;
        bestName = name;
      }
    }

    return bestName ? registry.getModel(bestName) ?? null : null;
  }
}

// ─── ModelProvider Interface ─────────────────────────────────────────────

interface ModelProvider {
  execute(request: ModelRequest): Promise<ModelResponse>;
  getModelName(): string;
}

// ─── Concrete Providers ──────────────────────────────────────────────────

class OpenAIProvider implements ModelProvider {
  constructor(
    private apiKey: string,
    private modelName: string
  ) {}

  async execute(request: ModelRequest): Promise<ModelResponse> {
    const start = Date.now();
    await new Promise(r => setTimeout(r, 200 + Math.random() * 400));
    const latencyMs = Date.now() - start;

    if (Math.random() < 0.05) {
      return { success: false, errorMessage: 'OpenAI rate limit', modelName: this.modelName, provider: 'openai', latencyMs, content: '', promptTokens: 0, completionTokens: 0, costUsd: 0 };
    }

    const promptTokens = Math.ceil(request.query.length / 4);
    const completionTokens = 150 + Math.floor(Math.random() * 200);
    const model = ProviderRegistry.getInstance().getModel(this.modelName);
    const cost = model
      ? (promptTokens / 1000) * model.costPer1kPromptTokens +
        (completionTokens / 1000) * model.costPer1kCompletionTokens
      : 0;

    return {
      content: `Response from ${this.modelName}: ${request.query.slice(0, 50)}...`,
      modelName: this.modelName,
      provider: 'openai',
      promptTokens,
      completionTokens,
      costUsd: cost,
      latencyMs,
      success: true
    };
  }

  getModelName(): string { return this.modelName; }
}

class AnthropicProvider implements ModelProvider {
  constructor(
    private apiKey: string,
    private modelName: string
  ) {}

  async execute(request: ModelRequest): Promise<ModelResponse> {
    const start = Date.now();
    await new Promise(r => setTimeout(r, 300 + Math.random() * 500));
    const latencyMs = Date.now() - start;

    if (Math.random() < 0.03) {
      return { success: false, errorMessage: 'Anthropic overloaded', modelName: this.modelName, provider: 'anthropic', latencyMs, content: '', promptTokens: 0, completionTokens: 0, costUsd: 0 };
    }

    const promptTokens = Math.ceil(request.query.length / 4);
    const completionTokens = 200 + Math.floor(Math.random() * 300);
    const model = ProviderRegistry.getInstance().getModel(this.modelName);
    const cost = model
      ? (promptTokens / 1000) * model.costPer1kPromptTokens +
        (completionTokens / 1000) * model.costPer1kCompletionTokens
      : 0;

    return {
      content: `Response from ${this.modelName}: ${request.query.slice(0, 50)}...`,
      modelName: this.modelName,
      provider: 'anthropic',
      promptTokens,
      completionTokens,
      costUsd: cost,
      latencyMs,
      success: true
    };
  }

  getModelName(): string { return this.modelName; }
}

// ─── Proxy: ResponseCache ───────────────────────────────────────────────

class ResponseCache {
  private cache: Map<string, CacheEntry> = new Map();

  constructor(private ttlMs: number = 300_000) {}

  private makeKey(request: ModelRequest): string {
    return `${request.query}|${request.maxTokens}`;
  }

  get(request: ModelRequest): ModelResponse | null {
    const key = this.makeKey(request);
    const entry = this.cache.get(key);
    if (!entry) return null;
    if (Date.now() > entry.expiresAt) {
      this.cache.delete(key);
      return null;
    }
    entry.hitCount++;
    return entry.response;
  }

  set(request: ModelRequest, response: ModelResponse): void {
    const key = this.makeKey(request);
    this.cache.set(key, { response, expiresAt: Date.now() + this.ttlMs, hitCount: 0 });
  }

  size(): number {
    return this.cache.size;
  }
}

// ─── Template Method: PromptPipeline ─────────────────────────────────────

abstract class PromptPipeline {
  build(request: ModelRequest): string {
    let prompt = '';
    prompt = this.applySystemPrompt(prompt);
    prompt = this.injectContext(prompt);
    prompt = this.injectUserPrompt(prompt, request.query);
    prompt = this.formatOutput(prompt);
    return prompt;
  }

  protected abstract applySystemPrompt(base: string): string;
  protected abstract injectContext(base: string): string;
  protected abstract injectUserPrompt(base: string, query: string): string;
  protected abstract formatOutput(base: string): string;
}

class CodeAssistantPrompt extends PromptPipeline {
  protected applySystemPrompt(base: string): string { return base + 'You are an expert software engineer. '; }
  protected injectContext(base: string): string { return base + 'The user works in TypeScript. '; }
  protected injectUserPrompt(base: string, query: string): string { return base + `User request: ${query}\n`; }
  protected formatOutput(base: string): string { return base + 'Provide code examples with types.'; }
}

class GeneralAssistantPrompt extends PromptPipeline {
  protected applySystemPrompt(base: string): string { return base + 'You are a helpful assistant. '; }
  protected injectContext(base: string): string { return base + 'Current date: 2026-05-31. '; }
  protected injectUserPrompt(base: string, query: string): string { return base + `User says: ${query}\n`; }
  protected formatOutput(base: string): string { return base + 'Respond concisely.'; }
}

// ─── Decorator Pattern ──────────────────────────────────────────────────

abstract class ModelProviderDecorator implements ModelProvider {
  constructor(protected wrapped: ModelProvider) {}
  getModelName(): string { return this.wrapped.getModelName(); }
  abstract execute(request: ModelRequest): Promise<ModelResponse>;
}

class LoggingDecorator extends ModelProviderDecorator {
  async execute(request: ModelRequest): Promise<ModelResponse> {
    console.log(`[LOG] Calling ${this.wrapped.getModelName()} for user ${request.userId}`);
    const response = await this.wrapped.execute(request);
    console.log(`[LOG] Response: success=${response.success} latency=${response.latencyMs}ms`);
    return response;
  }
}

class CachingDecorator extends ModelProviderDecorator {
  constructor(wrapped: ModelProvider, private cache: ResponseCache) {
    super(wrapped);
  }

  async execute(request: ModelRequest): Promise<ModelResponse> {
    const cached = this.cache.get(request);
    if (cached) {
      console.log(`[CACHE] HIT for ${this.wrapped.getModelName()}`);
      return cached;
    }
    const response = await this.wrapped.execute(request);
    if (response.success) {
      this.cache.set(request, response);
    }
    return response;
  }
}

class CostTrackingDecorator extends ModelProviderDecorator {
  async execute(request: ModelRequest): Promise<ModelResponse> {
    const response = await this.wrapped.execute(request);
    if (response.success) {
      CostManager.getInstance().track({
        userId: request.userId,
        teamId: request.teamId,
        modelName: response.modelName,
        promptTokens: response.promptTokens,
        completionTokens: response.completionTokens,
        costUsd: response.costUsd,
        latencyMs: response.latencyMs,
        timestamp: new Date()
      });
    }
    return response;
  }
}

class RateLimitingDecorator extends ModelProviderDecorator {
  private requestTimes: number[] = [];

  constructor(wrapped: ModelProvider, private maxRpm: number = 60) {
    super(wrapped);
  }

  async execute(request: ModelRequest): Promise<ModelResponse> {
    const now = Date.now();
    const cutoff = now - 60_000;
    this.requestTimes = this.requestTimes.filter(t => t >= cutoff);

    if (this.requestTimes.length >= this.maxRpm) {
      return {
        success: false,
        errorMessage: `Rate limit exceeded for ${this.wrapped.getModelName()}`,
        modelName: this.wrapped.getModelName(),
        content: '',
        provider: '',
        promptTokens: 0,
        completionTokens: 0,
        costUsd: 0,
        latencyMs: 0
      };
    }

    this.requestTimes.push(now);
    return this.wrapped.execute(request);
  }
}

// ─── Chain of Responsibility: FallbackChain ──────────────────────────────

class FallbackChain {
  private chain: ModelProvider[] = [];

  constructor(private maxRetries: number = 2) {}

  addProvider(provider: ModelProvider): void {
    this.chain.push(provider);
  }

  clear(): void {
    this.chain = [];
  }

  async execute(request: ModelRequest): Promise<ModelResponse> {
    for (let i = 0; i < this.chain.length; i++) {
      console.log(`[FALLBACK] Attempt ${i + 1}/${this.chain.length} with ${this.chain[i].getModelName()}`);

      for (let retry = 0; retry < this.maxRetries; retry++) {
        if (retry > 0) {
          console.log(`[FALLBACK] Retry ${retry}/${this.maxRetries}`);
        }

        const response = await this.chain[i].execute(request);
        if (response.success) {
          console.log(`[FALLBACK] Success with ${this.chain[i].getModelName()}`);
          return response;
        }

        console.log(`[FALLBACK] Failed: ${response.errorMessage}`);
        if (retry < this.maxRetries - 1) {
          await new Promise(r => setTimeout(r, 100 * (retry + 1)));
        }
      }
    }

    return {
      success: false,
      errorMessage: 'All providers in fallback chain failed',
      content: '',
      modelName: '',
      provider: '',
      promptTokens: 0,
      completionTokens: 0,
      costUsd: 0,
      latencyMs: 0
    };
  }
}

// ─── Facade: AIGateway ───────────────────────────────────────────────────

class AIGateway extends Observable {
  private cache: ResponseCache = new ResponseCache();
  private metrics: UsageMetrics = new UsageMetrics();
  private costTracker: CostTracker = new CostTracker();

  constructor(
    private router: ModelRouter,
    private fallback: FallbackChain,
    private pipeline: PromptPipeline
  ) {
    super();
    this.subscribe(this.metrics);
    this.subscribe(this.costTracker);
  }

  async call(request: ModelRequest): Promise<ModelResponse> {
    const budgetStatus = CostManager.getInstance().checkBudget(request.teamId);
    if (budgetStatus === 'HARD_EXCEEDED') {
      return {
        success: false,
        errorMessage: `Budget exceeded for team ${request.teamId}`,
        content: '',
        modelName: '',
        provider: '',
        promptTokens: 0,
        completionTokens: 0,
        costUsd: 0,
        latencyMs: 0
      };
    }
    if (budgetStatus === 'SOFT_EXCEEDED') {
      console.log(`[WARN] Soft budget exceeded for team ${request.teamId}`);
    }

    const cached = this.cache.get(request);
    if (cached) return cached;

    const builtPrompt = this.pipeline.build(request);
    console.log(`[GATEWAY] Built prompt (${builtPrompt.length} chars)`);

    const selectedModel = this.router.selectModel(request);
    if (!selectedModel) {
      return { success: false, errorMessage: 'No suitable model found', content: '', modelName: '', provider: '', promptTokens: 0, completionTokens: 0, costUsd: 0, latencyMs: 0 };
    }

    console.log(`[GATEWAY] Selected model: ${selectedModel.name}`);

    let provider: ModelProvider;
    if (selectedModel.provider === 'openai') {
      provider = new OpenAIProvider('sk-...', selectedModel.name);
    } else {
      provider = new AnthropicProvider('sk-ant-...', selectedModel.name);
    }

    provider = new CostTrackingDecorator(provider);
    provider = new LoggingDecorator(provider);
    provider = new CachingDecorator(provider, this.cache);
    provider = new RateLimitingDecorator(provider, 60);

    request.query = builtPrompt;
    this.fallback.clear();
    this.fallback.addProvider(provider);
    const response = await this.fallback.execute(request);

    this.notify(response);
    return response;
  }

  getMetrics(): UsageMetrics { return this.metrics; }
  getCostTracker(): CostTracker { return this.costTracker; }
}

// ─── Demo ───────────────────────────────────────────────────────────────

async function main(): Promise<void> {
  const registry = ProviderRegistry.getInstance();
  registry.registerModel({ name: 'gpt-4o', provider: 'openai', capabilities: ['code', 'reasoning', 'vision'], costPer1kPromptTokens: 2.50, costPer1kCompletionTokens: 10.00, avgLatencyMs: 800, isAvailable: true });
  registry.registerModel({ name: 'gpt-4o-mini', provider: 'openai', capabilities: ['code', 'reasoning'], costPer1kPromptTokens: 0.15, costPer1kCompletionTokens: 0.60, avgLatencyMs: 400, isAvailable: true });
  registry.registerModel({ name: 'claude-3-opus', provider: 'anthropic', capabilities: ['code', 'reasoning', 'vision'], costPer1kPromptTokens: 3.00, costPer1kCompletionTokens: 15.00, avgLatencyMs: 1200, isAvailable: true });
  registry.registerModel({ name: 'claude-3-haiku', provider: 'anthropic', capabilities: ['code'], costPer1kPromptTokens: 0.25, costPer1kCompletionTokens: 1.25, avgLatencyMs: 300, isAvailable: true });

  CostManager.getInstance().setBudget('team-alpha', 50, 100, 'monthly');

  const costRouter = new CostOptimizedRouter();
  const fallback = new FallbackChain(2);
  const pipeline = new CodeAssistantPrompt();
  const gateway = new AIGateway(costRouter, fallback, pipeline);

  for (let i = 0; i < 3; i++) {
    console.log(`\n--- Request ${i + 1} ---`);
    const response = await gateway.call({
      query: 'Write a function to merge two sorted linked lists',
      userId: 'user-42',
      teamId: 'team-alpha',
      requiredCapabilities: ['code'],
      maxTokens: 2048,
      temperature: 0.7,
      priority: i
    });

    console.log(`Result: ${response.success ? 'SUCCESS' : 'FAILED'} | Model: ${response.modelName} | Cost: $${response.costUsd.toFixed(4)} | Latency: ${response.latencyMs.toFixed(0)}ms`);
  }

  console.log('\n--- Metrics ---');
  console.log(`P50 Latency: ${gateway.getMetrics().getLatencyP50().toFixed(0)}ms`);
  console.log(`Total Cost: $${gateway.getCostTracker().getTotalCost().toFixed(4)}`);
}

main().catch(console.error);
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Client
    participant AIGateway as AIGateway (Facade)
    participant Cache as ResponseCache (Proxy)
    participant Router as ModelRouter (Strategy)
    participant Pipeline as PromptPipeline (Template)
    participant Fallback as FallbackChain (CoR)
    participant Provider as ModelProvider (Decorated)
    participant Metrics as UsageMetrics (Observer)

    Client->>AIGateway: call(request)
    AIGateway->>CostManager: checkBudget(teamId)
    CostManager-->>AIGateway: OK | SOFT_EXCEEDED | HARD_EXCEEDED
    alt HARD_EXCEEDED
        AIGateway-->>Client: Budget exceeded error
    end

    AIGateway->>Cache: get(request)
    alt Cache Hit
        Cache-->>AIGateway: cached response
        AIGateway-->>Client: cached response
    end

    AIGateway->>Router: selectModel(request)
    Router-->>AIGateway: cheapest/fastest capable model

    AIGateway->>Pipeline: build(request)
    Pipeline->>Pipeline: applySystemPrompt()
    Pipeline->>Pipeline: injectContext()
    Pipeline->>Pipeline: injectUserPrompt()
    Pipeline->>Pipeline: formatOutput()
    Pipeline-->>AIGateway: built prompt string

    AIGateway->>Fallback: execute(request)
    loop for each provider in chain
        Fallback->>Provider: execute(request)
        Provider->>Provider: CostTrackingDecorator
        Provider->>Provider: LoggingDecorator
        Provider->>Provider: CachingDecorator
        Provider->>Provider: RateLimitingDecorator
        Provider->>Provider: actual provider call
        Provider-->>Fallback: response
        alt success
            Fallback-->>AIGateway: response
        else failure + retries remaining
            Fallback->>Provider: retry
        end
    end

    AIGateway->>Metrics: onModelResponse(response)
    AIGateway->>CostTracker: onModelResponse(response)
    AIGateway->>Cache: set(request, response)
    AIGateway-->>Client: ModelResponse
```

## Extensibility

- **New provider**: Implement `ModelProvider` interface, register model in `ProviderRegistry`
- **New routing strategy**: Implement `ModelRouter` interface, swap via constructor injection
- **New prompt pipeline**: Extend `PromptPipeline`, override template methods
- **New decorator**: Extend `ModelProviderDecorator`, add cross-cutting concern
- **New observer**: Implement `Observer`, subscribe to `AIGateway`
- **New cache backend**: Swap `ResponseCache` implementation (Redis, in-memory, disk)
- **Budget enforcement**: Add auto-stop, downgrade to cheaper model, or notify on soft exceed
- **A/B testing**: Add `ExperimentRouter` that splits traffic between two models and compares metrics
- **Multi-region**: Add latency-based regional routing in `LatencyOptimizedRouter`
