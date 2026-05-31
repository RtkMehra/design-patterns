# AI Observability & Evals Platform — Monitor, Evaluate, and Debug LLM Applications

## Problem Statement

Build a comprehensive observability and evaluation platform for LLM-powered applications. The platform must trace every LLM call (capturing prompt, response, latency, token usage, model metadata), run automated evaluation suites across multiple metrics (correctness, faithfulness, relevance, tone), detect drift between baseline and current deployments, support A/B testing between model/config variants, manage datasets for regression testing on CI, and provide alerting via a configurable pipeline. The system must be extensible to new evaluation metrics, drift detection strategies, and alerting channels without modifying core infrastructure.

---

## Requirements

### Functional
- LLM call tracing: capture prompt → response → latency → token counts → model ID → timestamp
- Evaluation suites: run multiple metrics (correctness, faithfulness, relevance, tone, hallucination) against datasets
- A/B testing: compare model/config variants side-by-side on the same eval dataset
- Hallucination detection: identify factual inconsistencies in LLM outputs
- Drift monitoring: detect distribution shift, token usage shift, performance degradation over time
- Dataset management: versioned datasets for eval with metadata (split, tags, annotations)
- Regression testing: run eval suites on CI and compare against baselines
- Custom metric definitions: users can define and register new metrics
- Alerting: threshold-based alerts with severity assessment and multi-channel notification
- Dashboard: real-time visualization of traces, metrics, drift, and alerts

### Non-functional
- <100ms overhead per traced LLM call (decorator pattern must be lightweight)
- Support 10,000+ traces per minute
- Pluggable metrics, drift detectors, and alert channels
- Immutable trace and eval run storage for audit
- Concurrent-safe access to telemetry registry

---

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `LLMTrace` | Single LLM call record (prompt, response, latency, tokens, model, timestamp, metadata) |
| `TraceSpan` | Hierarchical span within a trace (pre-processing, RAG retrieval, generation, post-processing) |
| `EvaluationMetric` | Abstract metric computation (correctness, faithfulness, relevance, tone, hallucination) |
| `EvalRun` | A single evaluation run: dataset + model config + metrics → results |
| `EvalDataset` | Versioned dataset with input/expected pairs, metadata, tags |
| `EvalResult` | Per-item metric scores with aggregated statistics |
| `DriftDetector` | Abstract drift detection strategy between baseline and current |
| `DriftReport` | Comparison report with drift metrics, confidence intervals, recommendations |
| `AlertRule` | Threshold-based rule with severity, channel configuration |
| `Alert` | Fired alert with metadata, severity, timestamp |
| `DashboardWidget` | Configurable visualization component |

---

## Class Diagram

```mermaid
classDiagram
    class LLMTrace {
        -string traceId
        -string prompt
        -string response
        -int latencyMs
        -int inputTokens
        -int outputTokens
        -string modelId
        -string userId
        -timestamp createdAt
        -TraceSpan[] spans
    }

    class TraceSpan {
        -string name
        -timestamp start
        -timestamp end
        -dict metadata
    }

    class TraceCollector {
        <<singleton>>
        -instance TraceCollector
        -List~LLMTrace~ traces
        -List~Observer~ subscribers
        +getInstance() TraceCollector
        +record(trace)
        +subscribe(obs)
        +getTraces(filter) List
    }

    class TraceObserver {
        <<interface>>
        +onTrace(trace)
    }

    class EvalRegistry {
        <<singleton>>
        -instance EvalRegistry
        -Map~string, EvaluationMetric~ metrics
        +getInstance() EvalRegistry
        +registerMetric(name, metric)
        +getMetric(name) EvaluationMetric
        +getAll() List~EvaluationMetric~
    }

    class EvaluationMetric {
        <<interface>>
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(List~MetricScore~) AggregatedScore
    }

    class CorrectnessEval {
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(scores) AggregatedScore
    }

    class FaithfulnessEval {
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(scores) AggregatedScore
    }

    class RelevanceEval {
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(scores) AggregatedScore
    }

    class HallucinationDetector {
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(scores) AggregatedScore
    }

    class ToneEval {
        +name() string
        +compute(input, output, expected) MetricScore
        +aggregate(scores) AggregatedScore
    }

    class EvalDataset {
        -string id
        -string version
        -List~EvalItem~ items
        -dict metadata
    }

    class EvalItem {
        -string input
        -string expectedOutput
        -dict context
        -dict tags
    }

    class EvalPipeline {
        <<template method>>
        +execute(dataset, config) EvalReport
        #loadData(dataset) List~EvalItem~
        #runInference(item) string
        #computeMetrics(item, output) dict
        #generateReport(results) EvalReport
        +compare(baseline, current) ComparisonReport
    }

    class EvalReport {
        -string runId
        -string datasetId
        -string modelConfig
        -timestamp createdAt
        -dict metricResults
        -float overallScore
    }

    class ComparisonReport {
        -string baselineRunId
        -string currentRunId
        -dict deltas
        -bool regressionDetected
    }

    class DriftDetector {
        <<interface>>
        +name() string
        +detect(baseline, current) DriftResult
        +confidenceInterval() float
    }

    class DistributionShiftDetector {
        +name() string
        +detect(baseline, current) DriftResult
    }

    class TokenUsageShiftDetector {
        +name() string
        +detect(baseline, current) DriftResult
    }

    class PerformanceDegradationDetector {
        +name() string
        +detect(baseline, current) DriftResult
    }

    class DriftResult {
        -bool drifted
        -float magnitude
        -float pValue
        -string details
    }

    class AlertManager {
        <<singleton>>
        -instance AlertManager
        +getInstance() AlertManager
        +fireAlert(rule, context)
        +registerChannel(channel)
    }

    class AlertRule {
        -string name
        -string metricPath
        -float threshold
        -string severity
        -string channel
        -string description
    }

    class AlertPipelineHandler {
        <<interface>>
        +handle(alert) AlertResult
        +setNext(handler)
    }

    class ThresholdChecker {
        +handle(alert) AlertResult
    }

    class SeverityAssessor {
        +handle(alert) AlertResult
    }

    class Notifier {
        +handle(alert) AlertResult
    }

    class TracerDecorator {
        -LLMService wrapped
        +generate(prompt, context) Response
    }

    class EvalSnapshot {
        -EvalReport report
        -timestamp createdAt
        +getReport() EvalReport
    }

    EvalRegistry --> EvaluationMetric : registers
    EvaluationMetric <|.. CorrectnessEval
    EvaluationMetric <|.. FaithfulnessEval
    EvaluationMetric <|.. RelevanceEval
    EvaluationMetric <|.. HallucinationDetector
    EvaluationMetric <|.. ToneEval
    TraceCollector --> TraceObserver : notifies
    TraceCollector --> TraceCollector : singleton
    EvalRegistry --> EvalRegistry : singleton
    AlertManager --> AlertManager : singleton
    AlertPipelineHandler <|.. ThresholdChecker
    AlertPipelineHandler <|.. SeverityAssessor
    AlertPipelineHandler <|.. Notifier
    DriftDetector <|.. DistributionShiftDetector
    DriftDetector <|.. TokenUsageShiftDetector
    DriftDetector <|.. PerformanceDegradationDetector
    EvalPipeline --> EvalDataset : loads
    EvalPipeline --> EvaluationMetric : computes
    TracerDecorator --> LLMTrace : wraps
    EvalPipeline --> EvalSnapshot : creates
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | EvaluationMetric | Plug in different evaluation metrics (correctness, faithfulness, relevance, hallucination, tone) without changing pipeline |
| **Strategy** | DriftDetector | Swap drift detection strategies (distribution shift, token usage, performance degradation) |
| **Template Method** | EvalPipeline | Define eval skeleton (load → infer → compute → report); subclasses override specific steps |
| **Observer** | TraceCollector / TraceObserver | All LLM calls notify subscribers (dashboard, logger, drift detector) asynchronously |
| **Decorator** | TracerDecorator | Wrap any LLM call transparently with tracing, cost tracking, latency measurement |
| **Chain of Responsibility** | AlertPipeline | Alert flows through threshold check → severity assess → notify; any stage can modify/stop |
| **Memento** | EvalSnapshot | Store eval run snapshots for later regression comparison and rollback |
| **Singleton** | TraceCollector | Single trace ingestion point for the entire platform |
| **Singleton** | EvalRegistry | Central registry of all registered evaluation metrics |
| **Singleton** | AlertManager | Single alert coordinator for all channels |

---

## Implementation

### C++ Implementation

```cpp
// ============================================================
// ai_observability.cpp — C++17 AI Observability & Evals Platform
// ============================================================
#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <memory>
#include <functional>
#include <optional>
#include <sstream>
#include <chrono>
#include <mutex>
#include <algorithm>
#include <thread>
#include <cmath>
#include <random>
#include <iomanip>
#include <numeric>

// ============================================================
// Value types
// ============================================================
struct MetricScore {
    std::string metricName;
    double score;
    double confidence;
    std::string details;
};

struct AggregatedScore {
    std::string metricName;
    double mean;
    double stddev;
    double min;
    double max;
    int count;
};

struct LLMTrace {
    std::string traceId;
    std::string prompt;
    std::string response;
    int latencyMs;
    int inputTokens;
    int outputTokens;
    std::string modelId;
    std::string userId;
    std::chrono::system_clock::time_point createdAt;
};

struct TraceSpan {
    std::string name;
    std::chrono::steady_clock::time_point start;
    std::chrono::steady_clock::time_point end;
    std::map<std::string, std::string> metadata;
};

struct DriftResult {
    bool drifted;
    double magnitude;
    double pValue;
    std::string details;
};

struct AlertRule {
    std::string name;
    std::string metricPath;
    double threshold;
    std::string severity;
    std::string channel;
    std::string description;
};

struct Alert {
    std::string alertId;
    std::string ruleName;
    std::string severity;
    double currentValue;
    double threshold;
    std::string details;
    std::chrono::system_clock::time_point firedAt;
};

struct EvalReport {
    std::string runId;
    std::string datasetId;
    std::string modelConfig;
    std::chrono::system_clock::time_point createdAt;
    std::map<std::string, AggregatedScore> metricResults;
    double overallScore;
};

// ============================================================
// Memento: EvalSnapshot
// ============================================================
class EvalSnapshot {
public:
    explicit EvalSnapshot(EvalReport report)
        : report_(std::move(report)), createdAt_(std::chrono::system_clock::now()) {}
    const EvalReport& getReport() const { return report_; }
    std::chrono::system_clock::time_point getCreatedAt() const { return createdAt_; }
private:
    EvalReport report_;
    std::chrono::system_clock::time_point createdAt_;
};

// ============================================================
// Observer: TraceObserver
// ============================================================
class TraceObserver {
public:
    virtual ~TraceObserver() = default;
    virtual void onTrace(const LLMTrace& trace) = 0;
};

class DashboardUpdater : public TraceObserver {
public:
    void onTrace(const LLMTrace& trace) override {
        std::cout << "[Dashboard] New trace: " << trace.traceId
                  << " model=" << trace.modelId
                  << " latency=" << trace.latencyMs << "ms"
                  << " tokens=" << (trace.inputTokens + trace.outputTokens) << std::endl;
    }
};

class DriftMonitor : public TraceObserver {
public:
    void onTrace(const LLMTrace& trace) override {
        std::lock_guard<std::mutex> lock(mtx_);
        recentTraces_.push_back(trace);
    }
    std::vector<LLMTrace> getRecentTraces() {
        std::lock_guard<std::mutex> lock(mtx_);
        return recentTraces_;
    }
private:
    std::vector<LLMTrace> recentTraces_;
    std::mutex mtx_;
};

// ============================================================
// Singleton: TraceCollector
// ============================================================
class TraceCollector {
public:
    static TraceCollector& instance() {
        static TraceCollector inst;
        return inst;
    }

    void record(const LLMTrace& trace) {
        std::lock_guard<std::mutex> lock(mtx_);
        traces_.push_back(trace);
        for (auto& obs : subscribers_) {
            obs->onTrace(trace);
        }
    }

    void subscribe(std::shared_ptr<TraceObserver> obs) {
        std::lock_guard<std::mutex> lock(mtx_);
        subscribers_.push_back(obs);
    }

    std::vector<LLMTrace> getTraces(const std::string& modelId = "",
                                     const std::string& userId = "",
                                     int limit = 100) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<LLMTrace> result;
        for (auto& t : traces_) {
            if (!modelId.empty() && t.modelId != modelId) continue;
            if (!userId.empty() && t.userId != userId) continue;
            result.push_back(t);
            if ((int)result.size() >= limit) break;
        }
        return result;
    }

private:
    TraceCollector() = default;
    std::vector<LLMTrace> traces_;
    std::vector<std::shared_ptr<TraceObserver>> subscribers_;
    std::mutex mtx_;
};

// ============================================================
// Singleton: EvalRegistry
// ============================================================
class EvaluationMetric {
public:
    virtual ~EvaluationMetric() = default;
    virtual std::string name() const = 0;
    virtual MetricScore compute(const std::string& input,
                                 const std::string& output,
                                 const std::string& expected) = 0;
    virtual AggregatedScore aggregate(const std::vector<MetricScore>& scores) = 0;
};

class EvalRegistry {
public:
    static EvalRegistry& instance() {
        static EvalRegistry inst;
        return inst;
    }

    void registerMetric(std::shared_ptr<EvaluationMetric> metric) {
        std::lock_guard<std::mutex> lock(mtx_);
        metrics_[metric->name()] = metric;
    }

    std::shared_ptr<EvaluationMetric> getMetric(const std::string& name) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = metrics_.find(name);
        return (it != metrics_.end()) ? it->second : nullptr;
    }

    std::vector<std::shared_ptr<EvaluationMetric>> getAll() {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::shared_ptr<EvaluationMetric>> result;
        for (auto& [_, m] : metrics_) result.push_back(m);
        return result;
    }

private:
    EvalRegistry() = default;
    std::map<std::string, std::shared_ptr<EvaluationMetric>> metrics_;
    std::mutex mtx_;
};

// ============================================================
// Strategy: EvaluationMetric implementations
// ============================================================
class CorrectnessEval : public EvaluationMetric {
public:
    std::string name() const override { return "correctness"; }

    MetricScore compute(const std::string& input,
                         const std::string& output,
                         const std::string& expected) override {
        // Simplified: token overlap (BLEU-inspired)
        auto outTokens = tokenize(output);
        auto expTokens = tokenize(expected);
        int matches = 0;
        for (auto& t : outTokens) {
            if (std::find(expTokens.begin(), expTokens.end(), t) != expTokens.end()) {
                matches++;
            }
        }
        double score = expTokens.empty() ? 0.0 : (double)matches / expTokens.size();
        return {name(), score, 0.85, "Token overlap: " + std::to_string(matches) + "/" + std::to_string(expTokens.size())};
    }

    AggregatedScore aggregate(const std::vector<MetricScore>& scores) override {
        return computeStats(scores);
    }

private:
    std::vector<std::string> tokenize(const std::string& s) {
        std::istringstream iss(s);
        std::vector<std::string> tokens;
        std::string t;
        while (iss >> t) tokens.push_back(t);
        return tokens;
    }

    AggregatedScore computeStats(const std::vector<MetricScore>& scores) {
        AggregatedScore agg;
        agg.metricName = name();
        agg.count = (int)scores.size();
        if (scores.empty()) return agg;
        double sum = 0;
        for (auto& s : scores) sum += s.score;
        agg.mean = sum / scores.size();
        double sqSum = 0;
        for (auto& s : scores) sqSum += (s.score - agg.mean) * (s.score - agg.mean);
        agg.stddev = std::sqrt(sqSum / scores.size());
        agg.min = std::min_element(scores.begin(), scores.end(),
            [](auto& a, auto& b) { return a.score < b.score; })->score;
        agg.max = std::max_element(scores.begin(), scores.end(),
            [](auto& a, auto& b) { return a.score < b.score; })->score;
        return agg;
    }
};

class FaithfulnessEval : public EvaluationMetric {
public:
    std::string name() const override { return "faithfulness"; }

    MetricScore compute(const std::string& input,
                         const std::string& output,
                         const std::string& expected) override {
        // Simplified: check if output contradicts the expected source
        auto outSentences = splitSentences(output);
        auto expSentences = splitSentences(expected);
        int contradictions = 0;
        for (auto& os : outSentences) {
            for (auto& es : expSentences) {
                if (isContradictory(os, es)) contradictions++;
            }
        }
        double score = outSentences.empty() ? 1.0 : 1.0 - (double)contradictions / outSentences.size();
        return {name(), std::max(0.0, score), 0.75, "Contradictions: " + std::to_string(contradictions)};
    }

    AggregatedScore aggregate(const std::vector<MetricScore>& scores) override {
        return computeStats(scores);
    }

private:
    std::vector<std::string> splitSentences(const std::string& s) {
        std::vector<std::string> sentences;
        std::string current;
        for (char c : s) {
            current += c;
            if (c == '.' || c == '!' || c == '?') {
                sentences.push_back(current);
                current.clear();
            }
        }
        if (!current.empty()) sentences.push_back(current);
        return sentences;
    }

    bool isContradictory(const std::string& a, const std::string& b) {
        // Simplified contradiction detection
        std::vector<std::string> negators = {"not", "never", "no", "cannot", "isn't", "doesn't"};
        bool aHasNegator = false, bHasNegator = false;
        for (auto& n : negators) {
            if (a.find(n) != std::string::npos) aHasNegator = true;
            if (b.find(n) != std::string::npos) bHasNegator = true;
        }
        if (aHasNegator != bHasNegator) return true;
        return false;
    }

    AggregatedScore computeStats(const std::vector<MetricScore>& scores) {
        AggregatedScore agg;
        agg.metricName = name();
        agg.count = (int)scores.size();
        if (scores.empty()) return agg;
        double sum = 0;
        for (auto& s : scores) sum += s.score;
        agg.mean = sum / scores.size();
        double sqSum = 0;
        for (auto& s : scores) sqSum += (s.score - agg.mean) * (s.score - agg.mean);
        agg.stddev = std::sqrt(sqSum / scores.size());
        agg.min = std::min_element(scores.begin(), scores.end(),
            [](auto& a, auto& b) { return a.score < b.score; })->score;
        agg.max = std::max_element(scores.begin(), scores.end(),
            [](auto& a, auto& b) { return a.score < b.score; })->score;
        return agg;
    }
};

class RelevanceEval : public EvaluationMetric {
public:
    std::string name() const override { return "relevance"; }

    MetricScore compute(const std::string& input,
                         const std::string& output,
                         const std::string& expected) override {
        // Simplified: cosine similarity of character n-grams
        auto inputNGrams = extractNGrams(input, 3);
        auto outputNGrams = extractNGrams(output, 3);
        if (inputNGrams.empty() || outputNGrams.empty()) {
            return {name(), 0.5, 0.5, "Insufficient data"};
        }
        int intersection = 0;
        for (auto& n : outputNGrams) {
            if (inputNGrams.count(n)) intersection++;
        }
        double score = (double)intersection / outputNGrams.size();
        return {name(), score, 0.7, "NGram overlap: " + std::to_string(intersection) + "/" + std::to_string(outputNGrams.size())};
    }

    AggregatedScore aggregate(const std::vector<MetricScore>& scores) override {
        AggregatedScore agg;
        agg.metricName = name();
        agg.count = (int)scores.size();
        if (scores.empty()) return agg;
        double sum = 0;
        for (auto& s : scores) sum += s.score;
        agg.mean = sum / scores.size();
        agg.min = scores.front().score;
        agg.max = scores.front().score;
        for (auto& s : scores) {
            if (s.score < agg.min) agg.min = s.score;
            if (s.score > agg.max) agg.max = s.score;
        }
        return agg;
    }

private:
    std::set<std::string> extractNGrams(const std::string& s, int n) {
        std::set<std::string> ngrams;
        if ((int)s.size() < n) return ngrams;
        for (size_t i = 0; i <= s.size() - n; ++i) {
            ngrams.insert(s.substr(i, n));
        }
        return ngrams;
    }
};

class HallucinationDetectorEval : public EvaluationMetric {
public:
    std::string name() const override { return "hallucination"; }

    MetricScore compute(const std::string& input,
                         const std::string& output,
                         const std::string& expected) override {
        // Detect statements in output not grounded in expected/context
        auto outFacts = extractFacts(output);
        auto contextFacts = extractFacts(expected);
        if (outFacts.empty()) return {name(), 1.0, 0.9, "No facts to verify"};
        int ungrounded = 0;
        for (auto& f : outFacts) {
            bool found = false;
            for (auto& cf : contextFacts) {
                if (f == cf || contextFacts.count(f.substr(0, std::min(f.size(), size_t(20))))) {
                    found = true;
                    break;
                }
            }
            if (!found) ungrounded++;
        }
        double score = 1.0 - (double)ungrounded / outFacts.size();
        return {name(), std::max(0.0, score), 0.8,
                "Ungrounded facts: " + std::to_string(ungrounded) + "/" + std::to_string(outFacts.size())};
    }

    AggregatedScore aggregate(const std::vector<MetricScore>& scores) override {
        AggregatedScore agg;
        agg.metricName = name();
        agg.count = (int)scores.size();
        if (scores.empty()) return agg;
        double sum = 0;
        for (auto& s : scores) sum += s.score;
        agg.mean = sum / scores.size();
        return agg;
    }

private:
    std::set<std::string> extractFacts(const std::string& s) {
        std::set<std::string> facts;
        std::istringstream iss(s);
        std::string word;
        std::string fact;
        int wordCount = 0;
        while (iss >> word) {
            fact += word + " ";
            wordCount++;
            if (wordCount >= 10) {
                facts.insert(fact);
                fact.clear();
                wordCount = 0;
            }
        }
        if (!fact.empty()) facts.insert(fact);
        return facts;
    }
};

// ============================================================
// Strategy: DriftDetector
// ============================================================
class DriftDetector {
public:
    virtual ~DriftDetector() = default;
    virtual std::string name() const = 0;
    virtual DriftResult detect(const std::vector<LLMTrace>& baseline,
                                const std::vector<LLMTrace>& current) = 0;
};

class DistributionShiftDetector : public DriftDetector {
public:
    std::string name() const override { return "distribution_shift"; }

    DriftResult detect(const std::vector<LLMTrace>& baseline,
                        const std::vector<LLMTrace>& current) override {
        if (baseline.empty() || current.empty()) {
            return {false, 0.0, 1.0, "Insufficient data"};
        }
        // Simplified: compare mean response length as a distribution metric
        double baselineMean = meanResponseLength(baseline);
        double currentMean = meanResponseLength(current);
        double magnitude = std::abs(currentMean - baselineMean) / std::max(baselineMean, 1.0);
        double pValue = magnitude > 0.2 ? 0.01 : 0.5;
        return {magnitude > 0.2, magnitude, pValue,
                "Mean response length shift: " + std::to_string(baselineMean) + " -> " + std::to_string(currentMean)};
    }

private:
    double meanResponseLength(const std::vector<LLMTrace>& traces) {
        double sum = 0;
        for (auto& t : traces) sum += t.response.size();
        return sum / traces.size();
    }
};

class TokenUsageShiftDetector : public DriftDetector {
public:
    std::string name() const override { return "token_usage_shift"; }

    DriftResult detect(const std::vector<LLMTrace>& baseline,
                        const std::vector<LLMTrace>& current) override {
        if (baseline.empty() || current.empty()) {
            return {false, 0.0, 1.0, "Insufficient data"};
        }
        double baseAvg = avgTokens(baseline);
        double currAvg = avgTokens(current);
        double magnitude = std::abs(currAvg - baseAvg) / std::max(baseAvg, 1.0);
        double pValue = magnitude > 0.15 ? 0.05 : 0.5;
        return {magnitude > 0.15, magnitude, pValue,
                "Avg token usage: " + std::to_string(baseAvg) + " -> " + std::to_string(currAvg)};
    }

private:
    double avgTokens(const std::vector<LLMTrace>& traces) {
        double sum = 0;
        for (auto& t : traces) sum += (t.inputTokens + t.outputTokens);
        return sum / traces.size();
    }
};

class PerformanceDegradationDetector : public DriftDetector {
public:
    std::string name() const override { return "performance_degradation"; }

    DriftResult detect(const std::vector<LLMTrace>& baseline,
                        const std::vector<LLMTrace>& current) override {
        if (baseline.empty() || current.empty()) {
            return {false, 0.0, 1.0, "Insufficient data"};
        }
        double baseLatency = avgLatency(baseline);
        double currLatency = avgLatency(current);
        double magnitude = currLatency / std::max(baseLatency, 1.0) - 1.0;
        double pValue = magnitude > 0.25 ? 0.01 : 0.5;
        return {magnitude > 0.25, magnitude, pValue,
                "Latency change: " + std::to_string(baseLatency) + "ms -> " + std::to_string(currLatency) + "ms"};
    }

private:
    double avgLatency(const std::vector<LLMTrace>& traces) {
        double sum = 0;
        for (auto& t : traces) sum += t.latencyMs;
        return sum / traces.size();
    }
};

// ============================================================
// Template Method: EvalPipeline
// ============================================================
struct EvalConfig {
    std::string modelConfig;
    std::vector<std::string> metricNames;
    std::map<std::string, std::string> params;
};

struct EvalItem {
    std::string input;
    std::string expectedOutput;
    std::map<std::string, std::string> tags;
};

class EvalPipeline {
public:
    virtual ~EvalPipeline() = default;

    EvalReport execute(const EvalDataset& dataset, const EvalConfig& config) {
        EvalReport report;
        report.runId = generateId();
        report.datasetId = dataset.id;
        report.modelConfig = config.modelConfig;
        report.createdAt = std::chrono::system_clock::now();

        auto items = loadData(dataset);
        std::map<std::string, std::vector<MetricScore>> allScores;

        for (auto& item : items) {
            auto output = runInference(item);
            auto scores = computeMetrics(item, output, config.metricNames);
            for (auto& [name, score] : scores) {
                allScores[name].push_back(score);
            }
        }

        auto metrics = EvalRegistry::instance().getAll();
        for (auto& [name, scores] : allScores) {
            auto metric = EvalRegistry::instance().getMetric(name);
            if (metric) {
                report.metricResults[name] = metric->aggregate(scores);
            }
        }

        report.overallScore = computeOverall(report.metricResults);
        return generateReport(report);
    }

    ComparisonReport compare(const EvalSnapshot& baseline, const EvalSnapshot& current) {
        ComparisonReport comp;
        comp.baselineRunId = baseline.getReport().runId;
        comp.currentRunId = current.getReport().runId;

        for (auto& [name, baselineAgg] : baseline.getReport().metricResults) {
            auto it = current.getReport().metricResults.find(name);
            if (it != current.getReport().metricResults.end()) {
                double delta = it->second.mean - baselineAgg.mean;
                comp.deltas[name] = delta;
                if (delta < -0.05) {
                    comp.regressionDetected = true;
                }
            }
        }

        return comp;
    }

protected:
    virtual std::vector<EvalItem> loadData(const EvalDataset& dataset) = 0;
    virtual std::string runInference(const EvalItem& item) = 0;
    virtual std::map<std::string, MetricScore> computeMetrics(
        const EvalItem& item, const std::string& output,
        const std::vector<std::string>& metricNames) = 0;

    virtual EvalReport generateReport(const EvalReport& report) {
        std::cout << "[EvalPipeline] Report generated: " << report.runId
                  << " overall=" << report.overallScore << std::endl;
        return report;
    }

    double computeOverall(const std::map<std::string, AggregatedScore>& results) {
        if (results.empty()) return 0.0;
        double sum = 0;
        for (auto& [_, agg] : results) sum += agg.mean;
        return sum / results.size();
    }

    std::string generateId() {
        static std::random_device rd;
        static std::mt19937 gen(rd());
        static std::uniform_int_distribution<> dis(0, 999999);
        return "eval_" + std::to_string(dis());
    }
};

// Concrete pipeline for LLM evaluation
class LLMEvalPipeline : public EvalPipeline {
protected:
    std::vector<EvalItem> loadData(const EvalDataset& dataset) override {
        std::cout << "[LLMEvalPipeline] Loading " << dataset.items.size() << " items" << std::endl;
        return dataset.items;
    }

    std::string runInference(const EvalItem& item) override {
        std::cout << "[LLMEvalPipeline] Running inference on: " << item.input.substr(0, 50) << "..." << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
        return "The generated answer to \"" + item.input + "\" is: " + item.expectedOutput;
    }

    std::map<std::string, MetricScore> computeMetrics(
        const EvalItem& item, const std::string& output,
        const std::vector<std::string>& metricNames) override {
        std::map<std::string, MetricScore> results;
        for (auto& name : metricNames) {
            auto metric = EvalRegistry::instance().getMetric(name);
            if (metric) {
                results[name] = metric->compute(item.input, output, item.expectedOutput);
            }
        }
        return results;
    }
};

struct EvalDataset {
    std::string id;
    std::string version;
    std::vector<EvalItem> items;
    std::map<std::string, std::string> metadata;
};

struct ComparisonReport {
    std::string baselineRunId;
    std::string currentRunId;
    std::map<std::string, double> deltas;
    bool regressionDetected;
};

// ============================================================
// Chain of Responsibility: AlertPipeline
// ============================================================
struct AlertResult {
    bool shouldFire;
    std::string severity;
    std::string message;
};

class AlertPipelineHandler {
public:
    virtual ~AlertPipelineHandler() = default;
    void setNext(std::shared_ptr<AlertPipelineHandler> next) { next_ = next; }
    AlertResult handle(const Alert& alert) {
        auto result = process(alert);
        if (next_ && result.shouldFire) return next_->handle(alert);
        return result;
    }
protected:
    virtual AlertResult process(const Alert& alert) = 0;
    std::shared_ptr<AlertPipelineHandler> next_;
};

class ThresholdChecker : public AlertPipelineHandler {
protected:
    AlertResult process(const Alert& alert) override {
        bool exceeded = alert.currentValue > alert.threshold;
        std::cout << "[ThresholdCheck] value=" << alert.currentValue
                  << " threshold=" << alert.threshold
                  << " exceeded=" << (exceeded ? "yes" : "no") << std::endl;
        return {exceeded, alert.severity,
                exceeded ? "Threshold exceeded: " + alert.ruleName : ""};
    }
};

class SeverityAssessor : public AlertPipelineHandler {
protected:
    AlertResult process(const Alert& alert) override {
        std::string severity = "info";
        double ratio = alert.currentValue / std::max(alert.threshold, 0.001);
        if (ratio > 2.0) severity = "critical";
        else if (ratio > 1.5) severity = "warning";
        else severity = "info";
        std::cout << "[SeverityAssess] ratio=" << ratio << " severity=" << severity << std::endl;
        return {true, severity, "Severity assessed: " + severity};
    }
};

class Notifier : public AlertPipelineHandler {
protected:
    AlertResult process(const Alert& alert) override {
        std::cout << "[Notifier] Firing alert: " << alert.alertId
                  << " severity=" << alert.severity
                  << " rule=" << alert.ruleName
                  << " via channel=" << alert.ruleName << std::endl;
        return {true, alert.severity, "Alert sent via " + alert.ruleName};
    }
};

// ============================================================
// Singleton: AlertManager
// ============================================================
class AlertManager {
public:
    static AlertManager& instance() {
        static AlertManager inst;
        return inst;
    }

    void setAlertPipeline(std::shared_ptr<AlertPipelineHandler> pipeline) {
        pipeline_ = pipeline;
    }

    void registerRule(const AlertRule& rule) {
        std::lock_guard<std::mutex> lock(mtx_);
        rules_[rule.name] = rule;
    }

    void evaluate(const std::string& metricPath, double value) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto& [name, rule] : rules_) {
            if (rule.metricPath == metricPath && value > rule.threshold) {
                Alert alert;
                alert.alertId = generateId();
                alert.ruleName = rule.name;
                alert.severity = rule.severity;
                alert.currentValue = value;
                alert.threshold = rule.threshold;
                alert.details = metricPath + " = " + std::to_string(value);
                alert.firedAt = std::chrono::system_clock::now();

                if (pipeline_) {
                    auto result = pipeline_->handle(alert);
                    std::cout << "[AlertManager] Alert " << alert.alertId
                              << " result: " << result.message << std::endl;
                }
            }
        }
    }

private:
    AlertManager() = default;
    std::map<std::string, AlertRule> rules_;
    std::shared_ptr<AlertPipelineHandler> pipeline_;
    std::mutex mtx_;

    std::string generateId() {
        static int counter = 0;
        return "alert_" + std::to_string(++counter);
    }
};

// ============================================================
// Decorator: TracerDecorator
// ============================================================
class LLMService {
public:
    virtual ~LLMService() = default;
    virtual std::string generate(const std::string& prompt) = 0;
    virtual std::string modelId() const = 0;
};

class LLMServiceDecorator : public LLMService {
public:
    explicit LLMServiceDecorator(std::shared_ptr<LLMService> wrapped) : wrapped_(wrapped) {}
    std::string generate(const std::string& prompt) override { return wrapped_->generate(prompt); }
    std::string modelId() const override { return wrapped_->modelId(); }
protected:
    std::shared_ptr<LLMService> wrapped_;
};

class TracerDecorator : public LLMServiceDecorator {
public:
    using LLMServiceDecorator::LLMServiceDecorator;

    std::string generate(const std::string& prompt) override {
        auto start = std::chrono::steady_clock::now();

        auto response = wrapped_->generate(prompt);

        auto end = std::chrono::steady_clock::now();
        int latencyMs = std::chrono::duration_cast<std::chrono::milliseconds>(end - start).count();

        LLMTrace trace;
        trace.traceId = "trace_" + std::to_string(traceCounter_++);
        trace.prompt = prompt;
        trace.response = response;
        trace.latencyMs = latencyMs;
        trace.inputTokens = countTokens(prompt);
        trace.outputTokens = countTokens(response);
        trace.modelId = wrapped_->modelId();
        trace.userId = "unknown";
        trace.createdAt = std::chrono::system_clock::now();

        TraceCollector::instance().record(trace);

        std::cout << "[TracerDecorator] Traced: " << trace.traceId
                  << " latency=" << latencyMs << "ms"
                  << " tokens=" << (trace.inputTokens + trace.outputTokens) << std::endl;

        return response;
    }

private:
    int traceCounter_ = 0;
    int countTokens(const std::string& text) {
        int n = 0;
        bool inWord = false;
        for (char c : text) {
            if (std::isspace(c)) inWord = false;
            else if (!inWord) { inWord = true; n++; }
        }
        return n;
    }
};

class LatencyTrackingDecorator : public LLMServiceDecorator {
public:
    using LLMServiceDecorator::LLMServiceDecorator;

    std::string generate(const std::string& prompt) override {
        auto start = std::chrono::steady_clock::now();
        auto response = wrapped_->generate(prompt);
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();

        std::lock_guard<std::mutex> lock(mtx_);
        latencies_.push_back(ms);
        return response;
    }

    double averageLatency() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (latencies_.empty()) return 0;
        double sum = std::accumulate(latencies_.begin(), latencies_.end(), 0.0);
        return sum / latencies_.size();
    }

private:
    std::vector<int> latencies_;
    std::mutex mtx_;
};

// ============================================================
// Concrete LLM Service
// ============================================================
class ConcreteLLMService : public LLMService {
public:
    explicit ConcreteLLMService(std::string id) : id_(std::move(id)) {}
    std::string generate(const std::string& prompt) override {
        std::this_thread::sleep_for(std::chrono::milliseconds(50 + rand() % 100));
        return "Response from " + id_ + " to: " + prompt.substr(0, 30);
    }
    std::string modelId() const override { return id_; }
private:
    std::string id_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== AI Observability & Evals Platform ===\n\n";

    // 1. Register metrics (Strategy pattern)
    auto &registry = EvalRegistry::instance();
    registry.registerMetric(std::make_shared<CorrectnessEval>());
    registry.registerMetric(std::make_shared<FaithfulnessEval>());
    registry.registerMetric(std::make_shared<RelevanceEval>());
    registry.registerMetric(std::make_shared<HallucinationDetectorEval>());

    // 2. Setup observers (Observer pattern)
    auto dashboard = std::make_shared<DashboardUpdater>();
    auto driftMonitor = std::make_shared<DriftMonitor>();
    TraceCollector::instance().subscribe(dashboard);
    TraceCollector::instance().subscribe(driftMonitor);

    // 3. Setup alert pipeline (Chain of Responsibility)
    auto thresholdCheck = std::make_shared<ThresholdChecker>();
    auto severityAssess = std::make_shared<SeverityAssessor>();
    auto notifier = std::make_shared<Notifier>();
    thresholdCheck->setNext(severityAssess);
    severityAssess->setNext(notifier);
    AlertManager::instance().setAlertPipeline(thresholdCheck);

    // Register alert rules
    AlertManager::instance().registerRule({"latency_alert", "latency_ms", 200, "warning", "slack", "High latency"});
    AlertManager::instance().registerRule({"hallucination_alert", "hallucination_score", 0.3, "critical", "pagerduty", "Hallucination detected"});

    // 4. Use TracerDecorator to wrap an LLM service (Decorator pattern)
    auto llmService = std::make_shared<ConcreteLLMService>("gpt-4");
    auto tracedService = std::make_shared<TracerDecorator>(llmService);

    std::cout << "--- Test 1: Traced LLM calls (Decorator + Observer) ---\n";
    for (int i = 0; i < 5; ++i) {
        tracedService->generate("What is the capital of France?");
    }
    std::cout << std::endl;

    // 5. Run evaluation pipeline (Template Method + Strategy)
    std::cout << "--- Test 2: Evaluation pipeline (Template Method + Strategy) ---\n";
    EvalDataset dataset;
    dataset.id = "ds_001";
    dataset.version = "1.0";
    dataset.items = {
        {"What is 2+2?", "The answer is 4", {{"difficulty", "easy"}}},
        {"What is the capital of France?", "Paris is the capital city of France", {{"difficulty", "easy"}}},
        {"Explain gravity", "Gravity is a force of attraction between massive objects", {{"difficulty", "medium"}}}
    };

    LLMEvalPipeline pipeline;
    EvalConfig config;
    config.modelConfig = "gpt-4-v1";
    config.metricNames = {"correctness", "faithfulness", "relevance", "hallucination"};

    auto report = pipeline.execute(dataset, config);
    std::cout << "Report: " << report.runId << " overall=" << report.overallScore << std::endl;
    for (auto& [name, agg] : report.metricResults) {
        std::cout << "  " << name << ": mean=" << agg.mean << " count=" << agg.count << std::endl;
    }

    // 6. Memento: save eval snapshot and compare
    std::cout << "\n--- Test 3: Eval snapshot and comparison (Memento) ---\n";
    EvalSnapshot baseline(report);

    EvalDataset dataset2;
    dataset2.id = "ds_001";
    dataset2.version = "1.1";
    dataset2.items = dataset.items;
    dataset2.items.push_back({"What is quantum computing?", "Quantum computing uses qubits", {{"difficulty", "hard"}}});

    auto report2 = pipeline.execute(dataset2, config);
    EvalSnapshot current(report2);

    auto comparison = pipeline.compare(baseline, current);
    std::cout << "Comparison: regression=" << (comparison.regressionDetected ? "yes" : "no") << std::endl;
    for (auto& [name, delta] : comparison.deltas) {
        std::cout << "  " << name << " delta=" << delta << std::endl;
    }

    // 7. Drift detection (Strategy)
    std::cout << "\n--- Test 4: Drift detection (Strategy) ---\n";
    auto traces = TraceCollector::instance().getTraces();
    std::vector<LLMTrace> baselineTraces = traces;

    // Generate more traces to simulate drift
    for (int i = 0; i < 5; ++i) {
        tracedService->generate("What is machine learning?");
    }
    auto currentTraces = TraceCollector::instance().getTraces("gpt-4", "", 100);

    std::vector<std::shared_ptr<DriftDetector>> detectors;
    detectors.push_back(std::make_shared<DistributionShiftDetector>());
    detectors.push_back(std::make_shared<TokenUsageShiftDetector>());
    detectors.push_back(std::make_shared<PerformanceDegradationDetector>());

    for (auto& detector : detectors) {
        auto result = detector->detect(baselineTraces, currentTraces);
        std::cout << "  " << detector->name() << ": drifted=" << (result.drifted ? "yes" : "no")
                  << " magnitude=" << result.magnitude
                  << " p=" << result.pValue << std::endl;
    }

    // 8. Alert evaluation (Chain of Responsibility)
    std::cout << "\n--- Test 5: Alert pipeline (Chain of Responsibility) ---\n";
    AlertManager::instance().evaluate("latency_ms", 350);
    AlertManager::instance().evaluate("hallucination_score", 0.45);

    std::cout << "\n=== Demo complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ============================================================
// ai-observability.js — Node.js AI Observability & Evals Platform
// ============================================================

// ============================================================
// Singleton: TraceCollector
// ============================================================
class TraceCollector {
  constructor() {
    if (TraceCollector._instance) return TraceCollector._instance;
    this.traces = [];
    this.subscribers = [];
    TraceCollector._instance = this;
  }
  record(trace) {
    this.traces.push(trace);
    for (const obs of this.subscribers) obs.onTrace(trace);
  }
  subscribe(obs) {
    this.subscribers.push(obs);
  }
  getTraces({ modelId, userId, limit = 100 } = {}) {
    let result = this.traces;
    if (modelId) result = result.filter(t => t.modelId === modelId);
    if (userId) result = result.filter(t => t.userId === userId);
    return result.slice(0, limit);
  }
}
TraceCollector._instance = null;

// ============================================================
// Singleton: EvalRegistry
// ============================================================
class EvalRegistry {
  constructor() {
    if (EvalRegistry._instance) return EvalRegistry._instance;
    this.metrics = new Map();
    EvalRegistry._instance = this;
  }
  registerMetric(metric) { this.metrics.set(metric.name, metric); }
  getMetric(name) { return this.metrics.get(name) || null; }
  getAll() { return [...this.metrics.values()]; }
}
EvalRegistry._instance = null;

// ============================================================
// Singleton: AlertManager
// ============================================================
class AlertManager {
  constructor() {
    if (AlertManager._instance) return AlertManager._instance;
    this.rules = [];
    this.pipeline = null;
    AlertManager._instance = this;
  }
  setAlertPipeline(pipeline) { this.pipeline = pipeline; }
  registerRule(rule) { this.rules.push(rule); }
  evaluate(metricPath, value) {
    for (const rule of this.rules) {
      if (rule.metricPath === metricPath && value > rule.threshold) {
        const alert = {
          alertId: `alert_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
          ruleName: rule.name,
          severity: rule.severity,
          currentValue: value,
          threshold: rule.threshold,
          details: `${metricPath} = ${value}`,
          firedAt: new Date()
        };
        if (this.pipeline) {
          const result = this.pipeline.handle(alert);
          console.log(`[AlertManager] Alert ${alert.alertId}: ${result.message}`);
        }
      }
    }
  }
}
AlertManager._instance = null;

// ============================================================
// Strategy: EvaluationMetric
// ============================================================
class EvaluationMetric {
  get name() { throw new Error('Not implemented'); }
  compute(input, output, expected) { throw new Error('Not implemented'); }
  aggregate(scores) { throw new Error('Not implemented'); }
}

class CorrectnessEval extends EvaluationMetric {
  get name() { return 'correctness'; }
  compute(input, output, expected) {
    const outTokens = new Set(output.toLowerCase().split(/\s+/));
    const expTokens = expected.toLowerCase().split(/\s+/);
    const matches = expTokens.filter(t => outTokens.has(t)).length;
    const score = expTokens.length > 0 ? matches / expTokens.length : 0;
    return { metricName: this.name, score, confidence: 0.85, details: `${matches}/${expTokens.length}` };
  }
  aggregate(scores) {
    const vals = scores.map(s => s.score);
    return {
      metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length,
      min: Math.min(...vals), max: Math.max(...vals), count: vals.length
    };
  }
}

class FaithfulnessEval extends EvaluationMetric {
  get name() { return 'faithfulness'; }
  compute(input, output, expected) {
    const negators = ['not', 'never', 'no', 'cannot', "isn't", "doesn't"];
    const outHasNegator = negators.some(n => output.toLowerCase().includes(n));
    const expHasNegator = negators.some(n => expected.toLowerCase().includes(n));
    const contradictory = outHasNegator !== expHasNegator;
    return {
      metricName: this.name, score: contradictory ? 0.0 : 1.0,
      confidence: 0.75, details: contradictory ? 'Contradiction detected' : 'No contradiction'
    };
  }
  aggregate(scores) {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, count: vals.length };
  }
}

class RelevanceEval extends EvaluationMetric {
  get name() { return 'relevance'; }
  compute(input, output, expected) {
    const inputNGrams = this._nGrams(input, 3);
    const outputNGrams = this._nGrams(output, 3);
    if (inputNGrams.size === 0 || outputNGrams.size === 0) {
      return { metricName: this.name, score: 0.5, confidence: 0.5, details: 'Insufficient' };
    }
    let intersection = 0;
    for (const n of outputNGrams) { if (inputNGrams.has(n)) intersection++; }
    return { metricName: this.name, score: intersection / outputNGrams.size, confidence: 0.7, details: `${intersection}/${outputNGrams.size}` };
  }
  _nGrams(s, n) {
    const set = new Set();
    for (let i = 0; i <= s.length - n; i++) set.add(s.slice(i, i + n));
    return set;
  }
  aggregate(scores) {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, count: vals.length };
  }
}

class HallucinationDetectorEval extends EvaluationMetric {
  get name() { return 'hallucination'; }
  compute(input, output, expected) {
    const outFacts = this._extractFacts(output);
    const ctxFacts = this._extractFacts(expected);
    if (outFacts.length === 0) return { metricName: this.name, score: 1.0, confidence: 0.9, details: 'No facts' };
    let ungrounded = 0;
    for (const f of outFacts) {
      const found = ctxFacts.some(cf => f.includes(cf) || cf.includes(f));
      if (!found) ungrounded++;
    }
    return { metricName: this.name, score: 1 - ungrounded / outFacts.length, confidence: 0.8, details: `${ungrounded}/${outFacts.length} ungrounded` };
  }
  _extractFacts(s) {
    const words = s.split(/\s+/);
    const facts = [];
    for (let i = 0; i < words.length; i += 10) facts.push(words.slice(i, i + 10).join(' '));
    return facts;
  }
  aggregate(scores) {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, count: vals.length };
  }
}

// ============================================================
// Strategy: DriftDetector
// ============================================================
class DriftDetector {
  get name() { throw new Error('Not implemented'); }
  detect(baseline, current) { throw new Error('Not implemented'); }
}

class DistributionShiftDetector extends DriftDetector {
  get name() { return 'distribution_shift'; }
  detect(baseline, current) {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const baseMean = baseline.reduce((s, t) => s + t.response.length, 0) / baseline.length;
    const currMean = current.reduce((s, t) => s + t.response.length, 0) / current.length;
    const magnitude = Math.abs(currMean - baseMean) / Math.max(baseMean, 1);
    return { drifted: magnitude > 0.2, magnitude, pValue: magnitude > 0.2 ? 0.01 : 0.5, details: `${baseMean.toFixed(1)} -> ${currMean.toFixed(1)}` };
  }
}

class TokenUsageShiftDetector extends DriftDetector {
  get name() { return 'token_usage_shift'; }
  detect(baseline, current) {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const avg = t => t.reduce((s, tr) => s + tr.inputTokens + tr.outputTokens, 0) / t.length;
    const baseAvg = avg(baseline), currAvg = avg(current);
    const magnitude = Math.abs(currAvg - baseAvg) / Math.max(baseAvg, 1);
    return { drifted: magnitude > 0.15, magnitude, pValue: magnitude > 0.15 ? 0.05 : 0.5, details: `${baseAvg.toFixed(1)} -> ${currAvg.toFixed(1)}` };
  }
}

class PerformanceDegradationDetector extends DriftDetector {
  get name() { return 'performance_degradation'; }
  detect(baseline, current) {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const avg = t => t.reduce((s, tr) => s + tr.latencyMs, 0) / t.length;
    const baseLat = avg(baseline), currLat = avg(current);
    const magnitude = currLat / Math.max(baseLat, 1) - 1;
    return { drifted: magnitude > 0.25, magnitude, pValue: magnitude > 0.25 ? 0.01 : 0.5, details: `${baseLat.toFixed(0)}ms -> ${currLat.toFixed(0)}ms` };
  }
}

// ============================================================
// Observer
// ============================================================
class DashboardUpdater {
  onTrace(trace) {
    console.log(`[Dashboard] Trace ${trace.traceId} model=${trace.modelId} latency=${trace.latencyMs}ms`);
  }
}

class DriftMonitor {
  constructor() { this.recentTraces = []; }
  onTrace(trace) { this.recentTraces.push(trace); }
}

// ============================================================
// Template Method: EvalPipeline
// ============================================================
class EvalPipeline {
  execute(dataset, config) {
    const report = {
      runId: `eval_${Date.now()}`,
      datasetId: dataset.id,
      modelConfig: config.modelConfig,
      createdAt: new Date(),
      metricResults: {},
      overallScore: 0
    };

    const items = this.loadData(dataset);
    const allScores = {};

    for (const item of items) {
      const output = this.runInference(item);
      const scores = this.computeMetrics(item, output, config.metricNames);
      for (const [name, score] of Object.entries(scores)) {
        if (!allScores[name]) allScores[name] = [];
        allScores[name].push(score);
      }
    }

    const registry = new EvalRegistry();
    for (const [name, scores] of Object.entries(allScores)) {
      const metric = registry.getMetric(name);
      if (metric) report.metricResults[name] = metric.aggregate(scores);
    }

    report.overallScore = this._computeOverall(report.metricResults);
    return this.generateReport(report);
  }

  compare(baseline, current) {
    const comp = { baselineRunId: baseline.runId, currentRunId: current.runId, deltas: {}, regressionDetected: false };
    for (const [name, agg] of Object.entries(baseline.metricResults)) {
      const curr = current.metricResults[name];
      if (curr) {
        const delta = curr.mean - agg.mean;
        comp.deltas[name] = delta;
        if (delta < -0.05) comp.regressionDetected = true;
      }
    }
    return comp;
  }

  loadData(dataset) { throw new Error('Not implemented'); }
  runInference(item) { throw new Error('Not implemented'); }
  computeMetrics(item, output, metricNames) { throw new Error('Not implemented'); }
  generateReport(report) { return report; }

  _computeOverall(results) {
    const vals = Object.values(results).map(a => a.mean);
    return vals.length > 0 ? vals.reduce((a, b) => a + b, 0) / vals.length : 0;
  }
}

class LLMEvalPipeline extends EvalPipeline {
  loadData(dataset) {
    console.log(`[LLMEvalPipeline] Loading ${dataset.items.length} items`);
    return dataset.items;
  }
  runInference(item) {
    return `Generated answer for: ${item.input}`;
  }
  computeMetrics(item, output, metricNames) {
    const results = {};
    const registry = new EvalRegistry();
    for (const name of metricNames) {
      const metric = registry.getMetric(name);
      if (metric) results[name] = metric.compute(item.input, output, item.expectedOutput);
    }
    return results;
  }
}

// ============================================================
// Chain of Responsibility: AlertPipeline
// ============================================================
class AlertPipelineHandler {
  setNext(handler) { this.next = handler; return handler; }
  handle(alert) {
    const result = this.process(alert);
    if (this.next && result.shouldFire) return this.next.handle(alert);
    return result;
  }
  process(alert) { return { shouldFire: true, severity: alert.severity, message: '' }; }
}

class ThresholdChecker extends AlertPipelineHandler {
  process(alert) {
    const exceeded = alert.currentValue > alert.threshold;
    console.log(`[ThresholdCheck] value=${alert.currentValue} threshold=${alert.threshold} exceeded=${exceeded}`);
    return { shouldFire: exceeded, severity: alert.severity, message: exceeded ? `Threshold exceeded: ${alert.ruleName}` : '' };
  }
}

class SeverityAssessor extends AlertPipelineHandler {
  process(alert) {
    const ratio = alert.currentValue / Math.max(alert.threshold, 0.001);
    const severity = ratio > 2 ? 'critical' : ratio > 1.5 ? 'warning' : 'info';
    console.log(`[SeverityAssess] ratio=${ratio.toFixed(2)} severity=${severity}`);
    return { shouldFire: true, severity, message: `Severity: ${severity}` };
  }
}

class Notifier extends AlertPipelineHandler {
  process(alert) {
    console.log(`[Notifier] Alert ${alert.alertId} severity=${alert.severity} rule=${alert.ruleName}`);
    return { shouldFire: true, severity: alert.severity, message: `Sent via ${alert.ruleName}` };
  }
}

// ============================================================
// Decorator: TracerDecorator
// ============================================================
class LLMService {
  generate(prompt) { throw new Error('Not implemented'); }
  get modelId() { throw new Error('Not implemented'); }
}

class LLMServiceDecorator extends LLMService {
  constructor(wrapped) { super(); this.wrapped = wrapped; }
  generate(prompt) { return this.wrapped.generate(prompt); }
  get modelId() { return this.wrapped.modelId; }
}

class TracerDecorator extends LLMServiceDecorator {
  constructor(wrapped) { super(wrapped); this.traceCounter = 0; }

  generate(prompt) {
    const start = Date.now();
    const response = this.wrapped.generate(prompt);
    const latencyMs = Date.now() - start;

    const trace = {
      traceId: `trace_${++this.traceCounter}`,
      prompt,
      response,
      latencyMs,
      inputTokens: prompt.split(/\s+/).length,
      outputTokens: response.split(/\s+/).length,
      modelId: this.wrapped.modelId,
      userId: 'unknown',
      createdAt: new Date()
    };

    new TraceCollector().record(trace);
    console.log(`[TracerDecorator] Traced: ${trace.traceId} latency=${latencyMs}ms`);
    return response;
  }
}

class LatencyTrackingDecorator extends LLMServiceDecorator {
  constructor(wrapped) { super(wrapped); this.latencies = []; }
  generate(prompt) {
    const start = Date.now();
    const response = this.wrapped.generate(prompt);
    this.latencies.push(Date.now() - start);
    return response;
  }
  get averageLatency() { return this.latencies.reduce((a, b) => a + b, 0) / this.latencies.length; }
}

class ConcreteLLMService extends LLMService {
  constructor(id) { super(); this.id = id; }
  generate(prompt) { return `Response from ${this.id} to: ${prompt.slice(0, 30)}`; }
  get modelId() { return this.id; }
}

// ============================================================
// Demo
// ============================================================
function main() {
  console.log('=== AI Observability & Evals Platform ===\n');

  // 1. Register metrics
  const registry = new EvalRegistry();
  registry.registerMetric(new CorrectnessEval());
  registry.registerMetric(new FaithfulnessEval());
  registry.registerMetric(new RelevanceEval());
  registry.registerMetric(new HallucinationDetectorEval());

  // 2. Setup observers
  const collector = new TraceCollector();
  collector.subscribe(new DashboardUpdater());
  const driftMonitor = new DriftMonitor();
  collector.subscribe(driftMonitor);

  // 3. Alert pipeline
  const thresholdCheck = new ThresholdChecker();
  const severityAssess = new SeverityAssessor();
  const notifier = new Notifier();
  thresholdCheck.setNext(severityAssess).setNext(notifier);
  const alertMgr = new AlertManager();
  alertMgr.setAlertPipeline(thresholdCheck);
  alertMgr.registerRule({ name: 'latency_alert', metricPath: 'latency_ms', threshold: 200, severity: 'warning', channel: 'slack' });
  alertMgr.registerRule({ name: 'hallucination_alert', metricPath: 'hallucination_score', threshold: 0.3, severity: 'critical', channel: 'pagerduty' });

  // 4. Traced LLM calls
  console.log('--- Test 1: Traced LLM calls (Decorator + Observer) ---');
  const llm = new ConcreteLLMService('gpt-4');
  const traced = new TracerDecorator(llm);
  for (let i = 0; i < 5; i++) traced.generate('What is the capital of France?');
  console.log();

  // 5. Evaluation pipeline
  console.log('--- Test 2: Evaluation pipeline (Template Method + Strategy) ---');
  const dataset = {
    id: 'ds_001', version: '1.0',
    items: [
      { input: 'What is 2+2?', expectedOutput: 'The answer is 4', tags: { difficulty: 'easy' } },
      { input: 'What is the capital of France?', expectedOutput: 'Paris is the capital city of France', tags: { difficulty: 'easy' } },
      { input: 'Explain gravity', expectedOutput: 'Gravity is a force of attraction', tags: { difficulty: 'medium' } }
    ]
  };

  const pipeline = new LLMEvalPipeline();
  const config = { modelConfig: 'gpt-4-v1', metricNames: ['correctness', 'faithfulness', 'relevance', 'hallucination'] };
  const report = pipeline.execute(dataset, config);
  console.log(`Report: ${report.runId} overall=${report.overallScore.toFixed(2)}`);
  for (const [name, agg] of Object.entries(report.metricResults)) {
    console.log(`  ${name}: mean=${agg.mean.toFixed(3)} count=${agg.count}`);
  }

  // 6. Memento: snapshot comparison
  console.log('\n--- Test 3: Eval snapshot comparison (Memento) ---');
  const baseline = { ...report };
  const dataset2 = {
    id: 'ds_001', version: '1.1',
    items: [...dataset.items, { input: 'What is quantum computing?', expectedOutput: 'Quantum computing uses qubits', tags: { difficulty: 'hard' } }]
  };
  const report2 = pipeline.execute(dataset2, config);
  const comparison = pipeline.compare(baseline, report2);
  console.log(`Regression: ${comparison.regressionDetected ? 'yes' : 'no'}`);
  for (const [name, delta] of Object.entries(comparison.deltas)) {
    console.log(`  ${name}: delta=${delta.toFixed(4)}`);
  }

  // 7. Drift detection
  console.log('\n--- Test 4: Drift detection (Strategy) ---');
  const baselineTraces = collector.getTraces();
  for (let i = 0; i < 5; i++) traced.generate('What is machine learning?');
  const currentTraces = collector.getTraces();

  const detectors = [new DistributionShiftDetector(), new TokenUsageShiftDetector(), new PerformanceDegradationDetector()];
  for (const detector of detectors) {
    const result = detector.detect(baselineTraces, currentTraces);
    console.log(`  ${detector.name}: drifted=${result.drifted} magnitude=${result.magnitude.toFixed(3)}`);
  }

  // 8. Alerting
  console.log('\n--- Test 5: Alert pipeline (Chain of Responsibility) ---');
  alertMgr.evaluate('latency_ms', 350);
  alertMgr.evaluate('hallucination_score', 0.45);

  console.log('\n=== Demo complete ===');
}

main();
```

### TypeScript Implementation

```typescript
// ============================================================
// ai-observability.ts — TypeScript AI Observability & Evals Platform
// ============================================================

interface MetricScore {
  metricName: string;
  score: number;
  confidence: number;
  details: string;
}

interface AggregatedScore {
  metricName: string;
  mean: number;
  stddev: number;
  min: number;
  max: number;
  count: number;
}

interface LLMTrace {
  traceId: string;
  prompt: string;
  response: string;
  latencyMs: number;
  inputTokens: number;
  outputTokens: number;
  modelId: string;
  userId: string;
  createdAt: Date;
}

interface AlertRule {
  name: string;
  metricPath: string;
  threshold: number;
  severity: string;
  channel: string;
  description: string;
}

interface Alert {
  alertId: string;
  ruleName: string;
  severity: string;
  currentValue: number;
  threshold: number;
  details: string;
  firedAt: Date;
}

interface AlertResult {
  shouldFire: boolean;
  severity: string;
  message: string;
}

interface DriftResult {
  drifted: boolean;
  magnitude: number;
  pValue: number;
  details: string;
}

interface EvalItem {
  input: string;
  expectedOutput: string;
  tags: Record<string, string>;
}

interface EvalDataset {
  id: string;
  version: string;
  items: EvalItem[];
  metadata?: Record<string, string>;
}

interface EvalReport {
  runId: string;
  datasetId: string;
  modelConfig: string;
  createdAt: Date;
  metricResults: Map<string, AggregatedScore>;
  overallScore: number;
}

interface ComparisonReport {
  baselineRunId: string;
  currentRunId: string;
  deltas: Map<string, number>;
  regressionDetected: boolean;
}

// ============================================================
// Singleton: TraceCollector
// ============================================================
abstract class TraceObserver {
  abstract onTrace(trace: LLMTrace): void;
}

class TraceCollector {
  private static _instance: TraceCollector;
  private traces: LLMTrace[] = [];
  private subscribers: TraceObserver[] = [];

  private constructor() {}

  static getInstance(): TraceCollector {
    if (!TraceCollector._instance) TraceCollector._instance = new TraceCollector();
    return TraceCollector._instance;
  }

  record(trace: LLMTrace): void {
    this.traces.push(trace);
    for (const obs of this.subscribers) obs.onTrace(trace);
  }

  subscribe(obs: TraceObserver): void {
    this.subscribers.push(obs);
  }

  getTraces(opts?: { modelId?: string; userId?: string; limit?: number }): LLMTrace[] {
    let result = this.traces;
    if (opts?.modelId) result = result.filter(t => t.modelId === opts.modelId);
    if (opts?.userId) result = result.filter(t => t.userId === opts.userId);
    return result.slice(0, opts?.limit ?? 100);
  }
}

// ============================================================
// Singleton: EvalRegistry
// ============================================================
abstract class EvaluationMetric {
  abstract get name(): string;
  abstract compute(input: string, output: string, expected: string): MetricScore;
  abstract aggregate(scores: MetricScore[]): AggregatedScore;
}

class EvalRegistry {
  private static _instance: EvalRegistry;
  private metrics: Map<string, EvaluationMetric> = new Map();

  private constructor() {}

  static getInstance(): EvalRegistry {
    if (!EvalRegistry._instance) EvalRegistry._instance = new EvalRegistry();
    return EvalRegistry._instance;
  }

  registerMetric(metric: EvaluationMetric): void { this.metrics.set(metric.name, metric); }
  getMetric(name: string): EvaluationMetric | undefined { return this.metrics.get(name); }
  getAll(): EvaluationMetric[] { return [...this.metrics.values()]; }
}

// ============================================================
// Singleton: AlertManager
// ============================================================
class AlertManager {
  private static _instance: AlertManager;
  private rules: AlertRule[] = [];
  private pipeline: AlertPipelineHandler | null = null;

  private constructor() {}

  static getInstance(): AlertManager {
    if (!AlertManager._instance) AlertManager._instance = new AlertManager();
    return AlertManager._instance;
  }

  setAlertPipeline(pipeline: AlertPipelineHandler): void { this.pipeline = pipeline; }
  registerRule(rule: AlertRule): void { this.rules.push(rule); }

  evaluate(metricPath: string, value: number): void {
    for (const rule of this.rules) {
      if (rule.metricPath === metricPath && value > rule.threshold) {
        const alert: Alert = {
          alertId: `alert_${Date.now()}`,
          ruleName: rule.name,
          severity: rule.severity,
          currentValue: value,
          threshold: rule.threshold,
          details: `${metricPath} = ${value}`,
          firedAt: new Date()
        };
        if (this.pipeline) {
          const result = this.pipeline.handle(alert);
          console.log(`[AlertManager] ${alert.alertId}: ${result.message}`);
        }
      }
    }
  }
}

// ============================================================
// Strategy: EvaluationMetric implementations
// ============================================================
class CorrectnessEval extends EvaluationMetric {
  get name(): string { return 'correctness'; }

  compute(input: string, output: string, expected: string): MetricScore {
    const outTokens = new Set(output.toLowerCase().split(/\s+/));
    const expTokens = expected.toLowerCase().split(/\s+/);
    const matches = expTokens.filter(t => outTokens.has(t)).length;
    const score = expTokens.length > 0 ? matches / expTokens.length : 0;
    return { metricName: this.name, score, confidence: 0.85, details: `${matches}/${expTokens.length}` };
  }

  aggregate(scores: MetricScore[]): AggregatedScore {
    const vals = scores.map(s => s.score);
    const mean = vals.reduce((a, b) => a + b, 0) / vals.length;
    return { metricName: this.name, mean, stddev: 0, min: Math.min(...vals), max: Math.max(...vals), count: vals.length };
  }
}

class FaithfulnessEval extends EvaluationMetric {
  get name(): string { return 'faithfulness'; }

  compute(input: string, output: string, expected: string): MetricScore {
    const negators = ['not', 'never', 'no', 'cannot', "isn't", "doesn't"];
    const outNeg = negators.some(n => output.toLowerCase().includes(n));
    const expNeg = negators.some(n => expected.toLowerCase().includes(n));
    const score = outNeg !== expNeg ? 0 : 1;
    return { metricName: this.name, score, confidence: 0.75, details: score === 1 ? 'Faithful' : 'Contradiction' };
  }

  aggregate(scores: MetricScore[]): AggregatedScore {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, stddev: 0, min: 0, max: 1, count: vals.length };
  }
}

class RelevanceEval extends EvaluationMetric {
  get name(): string { return 'relevance'; }

  compute(input: string, output: string, expected: string): MetricScore {
    const iNGrams = this.nGrams(input, 3);
    const oNGrams = this.nGrams(output, 3);
    if (iNGrams.size === 0 || oNGrams.size === 0) {
      return { metricName: this.name, score: 0.5, confidence: 0.5, details: 'Insufficient data' };
    }
    let intersection = 0;
    for (const n of oNGrams) { if (iNGrams.has(n)) intersection++; }
    return { metricName: this.name, score: intersection / oNGrams.size, confidence: 0.7, details: `${intersection}/${oNGrams.size}` };
  }

  private nGrams(s: string, n: number): Set<string> {
    const set = new Set<string>();
    for (let i = 0; i <= s.length - n; i++) set.add(s.slice(i, i + n));
    return set;
  }

  aggregate(scores: MetricScore[]): AggregatedScore {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, stddev: 0, min: 0, max: 1, count: vals.length };
  }
}

class HallucinationDetectorEval extends EvaluationMetric {
  get name(): string { return 'hallucination'; }

  compute(input: string, output: string, expected: string): MetricScore {
    const outFacts = this.extractFacts(output);
    const ctxFacts = this.extractFacts(expected);
    if (outFacts.length === 0) return { metricName: this.name, score: 1, confidence: 0.9, details: 'No facts to verify' };
    let ungrounded = 0;
    for (const f of outFacts) {
      const found = ctxFacts.some(cf => f.includes(cf) || cf.includes(f));
      if (!found) ungrounded++;
    }
    return { metricName: this.name, score: 1 - ungrounded / outFacts.length, confidence: 0.8, details: `${ungrounded}/${outFacts.length} ungrounded` };
  }

  private extractFacts(s: string): string[] {
    const words = s.split(/\s+/);
    const facts: string[] = [];
    for (let i = 0; i < words.length; i += 10) facts.push(words.slice(i, i + 10).join(' '));
    return facts;
  }

  aggregate(scores: MetricScore[]): AggregatedScore {
    const vals = scores.map(s => s.score);
    return { metricName: this.name, mean: vals.reduce((a, b) => a + b, 0) / vals.length, stddev: 0, min: 0, max: 1, count: vals.length };
  }
}

// ============================================================
// Strategy: DriftDetector
// ============================================================
abstract class DriftDetector {
  abstract get name(): string;
  abstract detect(baseline: LLMTrace[], current: LLMTrace[]): DriftResult;
}

class DistributionShiftDetector extends DriftDetector {
  get name(): string { return 'distribution_shift'; }

  detect(baseline: LLMTrace[], current: LLMTrace[]): DriftResult {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const baseMean = baseline.reduce((s, t) => s + t.response.length, 0) / baseline.length;
    const currMean = current.reduce((s, t) => s + t.response.length, 0) / current.length;
    const magnitude = Math.abs(currMean - baseMean) / Math.max(baseMean, 1);
    return { drifted: magnitude > 0.2, magnitude, pValue: magnitude > 0.2 ? 0.01 : 0.5, details: `${baseMean.toFixed(1)} -> ${currMean.toFixed(1)}` };
  }
}

class TokenUsageShiftDetector extends DriftDetector {
  get name(): string { return 'token_usage_shift'; }

  detect(baseline: LLMTrace[], current: LLMTrace[]): DriftResult {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const avg = (t: LLMTrace[]) => t.reduce((s, tr) => s + tr.inputTokens + tr.outputTokens, 0) / t.length;
    const baseAvg = avg(baseline), currAvg = avg(current);
    const magnitude = Math.abs(currAvg - baseAvg) / Math.max(baseAvg, 1);
    return { drifted: magnitude > 0.15, magnitude, pValue: magnitude > 0.15 ? 0.05 : 0.5, details: `${baseAvg.toFixed(1)} -> ${currAvg.toFixed(1)}` };
  }
}

class PerformanceDegradationDetector extends DriftDetector {
  get name(): string { return 'performance_degradation'; }

  detect(baseline: LLMTrace[], current: LLMTrace[]): DriftResult {
    if (baseline.length === 0 || current.length === 0) return { drifted: false, magnitude: 0, pValue: 1, details: 'No data' };
    const avg = (t: LLMTrace[]) => t.reduce((s, tr) => s + tr.latencyMs, 0) / t.length;
    const baseLat = avg(baseline), currLat = avg(current);
    const magnitude = currLat / Math.max(baseLat, 1) - 1;
    return { drifted: magnitude > 0.25, magnitude, pValue: magnitude > 0.25 ? 0.01 : 0.5, details: `${baseLat.toFixed(0)}ms -> ${currLat.toFixed(0)}ms` };
  }
}

// ============================================================
// Observer: TraceObserver implementations
// ============================================================
class DashboardUpdater extends TraceObserver {
  onTrace(trace: LLMTrace): void {
    console.log(`[Dashboard] Trace ${trace.traceId} model=${trace.modelId} latency=${trace.latencyMs}ms`);
  }
}

class DriftMonitor extends TraceObserver {
  recentTraces: LLMTrace[] = [];
  onTrace(trace: LLMTrace): void { this.recentTraces.push(trace); }
}

// ============================================================
// Memento: EvalSnapshot
// ============================================================
class EvalSnapshot {
  constructor(
    public readonly report: EvalReport,
    public readonly createdAt: Date = new Date()
  ) {}
}

// ============================================================
// Template Method: EvalPipeline
// ============================================================
abstract class EvalPipeline {
  execute(dataset: EvalDataset, config: { modelConfig: string; metricNames: string[] }): EvalReport {
    const report: EvalReport = {
      runId: `eval_${Date.now()}`,
      datasetId: dataset.id,
      modelConfig: config.modelConfig,
      createdAt: new Date(),
      metricResults: new Map(),
      overallScore: 0
    };

    const items = this.loadData(dataset);
    const allScores: Map<string, MetricScore[]> = new Map();

    for (const item of items) {
      const output = this.runInference(item);
      const scores = this.computeMetrics(item, output, config.metricNames);
      for (const [name, score] of Object.entries(scores)) {
        const existing = allScores.get(name) || [];
        existing.push(score);
        allScores.set(name, existing);
      }
    }

    const registry = EvalRegistry.getInstance();
    for (const [name, scores] of allScores.entries()) {
      const metric = registry.getMetric(name);
      if (metric) report.metricResults.set(name, metric.aggregate(scores));
    }

    const vals = [...report.metricResults.values()].map(a => a.mean);
    report.overallScore = vals.length > 0 ? vals.reduce((a, b) => a + b, 0) / vals.length : 0;
    return this.generateReport(report);
  }

  compare(baseline: EvalSnapshot, current: EvalSnapshot): ComparisonReport {
    const comp: ComparisonReport = {
      baselineRunId: baseline.report.runId,
      currentRunId: current.report.runId,
      deltas: new Map(),
      regressionDetected: false
    };
    for (const [name, agg] of baseline.report.metricResults.entries()) {
      const curr = current.report.metricResults.get(name);
      if (curr) {
        const delta = curr.mean - agg.mean;
        comp.deltas.set(name, delta);
        if (delta < -0.05) comp.regressionDetected = true;
      }
    }
    return comp;
  }

  protected abstract loadData(dataset: EvalDataset): EvalItem[];
  protected abstract runInference(item: EvalItem): string;
  protected abstract computeMetrics(item: EvalItem, output: string, metricNames: string[]): Record<string, MetricScore>;
  protected generateReport(report: EvalReport): EvalReport { return report; }
}

class LLMEvalPipeline extends EvalPipeline {
  protected loadData(dataset: EvalDataset): EvalItem[] {
    console.log(`[LLMEvalPipeline] Loading ${dataset.items.length} items`);
    return dataset.items;
  }

  protected runInference(item: EvalItem): string {
    return `Generated answer for: ${item.input}`;
  }

  protected computeMetrics(item: EvalItem, output: string, metricNames: string[]): Record<string, MetricScore> {
    const results: Record<string, MetricScore> = {};
    const registry = EvalRegistry.getInstance();
    for (const name of metricNames) {
      const metric = registry.getMetric(name);
      if (metric) results[name] = metric.compute(item.input, output, item.expectedOutput);
    }
    return results;
  }
}

// ============================================================
// Chain of Responsibility: AlertPipeline
// ============================================================
abstract class AlertPipelineHandler {
  protected next: AlertPipelineHandler | null = null;

  setNext(handler: AlertPipelineHandler): AlertPipelineHandler {
    this.next = handler;
    return handler;
  }

  handle(alert: Alert): AlertResult {
    const result = this.process(alert);
    if (this.next && result.shouldFire) return this.next.handle(alert);
    return result;
  }

  protected abstract process(alert: Alert): AlertResult;
}

class ThresholdChecker extends AlertPipelineHandler {
  protected process(alert: Alert): AlertResult {
    const exceeded = alert.currentValue > alert.threshold;
    console.log(`[ThresholdCheck] value=${alert.currentValue} threshold=${alert.threshold} exceeded=${exceeded}`);
    return { shouldFire: exceeded, severity: alert.severity, message: exceeded ? `Exceeded: ${alert.ruleName}` : '' };
  }
}

class SeverityAssessor extends AlertPipelineHandler {
  protected process(alert: Alert): AlertResult {
    const ratio = alert.currentValue / Math.max(alert.threshold, 0.001);
    const severity = ratio > 2 ? 'critical' : ratio > 1.5 ? 'warning' : 'info';
    console.log(`[SeverityAssess] ratio=${ratio.toFixed(2)} severity=${severity}`);
    return { shouldFire: true, severity, message: `Assessed: ${severity}` };
  }
}

class Notifier extends AlertPipelineHandler {
  protected process(alert: Alert): AlertResult {
    console.log(`[Notifier] ${alert.alertId} severity=${alert.severity} rule=${alert.ruleName}`);
    return { shouldFire: true, severity: alert.severity, message: `Sent: ${alert.ruleName}` };
  }
}

// ============================================================
// Decorator: TracerDecorator
// ============================================================
abstract class LLMService {
  abstract generate(prompt: string): string;
  abstract get modelId(): string;
}

class LLMServiceDecorator extends LLMService {
  constructor(protected wrapped: LLMService) { super(); }
  generate(prompt: string): string { return this.wrapped.generate(prompt); }
  get modelId(): string { return this.wrapped.modelId; }
}

class TracerDecorator extends LLMServiceDecorator {
  private traceCounter = 0;

  generate(prompt: string): string {
    const start = Date.now();
    const response = this.wrapped.generate(prompt);
    const latencyMs = Date.now() - start;

    const trace: LLMTrace = {
      traceId: `trace_${++this.traceCounter}`,
      prompt,
      response,
      latencyMs,
      inputTokens: prompt.split(/\s+/).length,
      outputTokens: response.split(/\s+/).length,
      modelId: this.wrapped.modelId,
      userId: 'unknown',
      createdAt: new Date()
    };

    TraceCollector.getInstance().record(trace);
    console.log(`[TracerDecorator] ${trace.traceId} latency=${latencyMs}ms`);
    return response;
  }
}

class ConcreteLLMService extends LLMService {
  constructor(private readonly id: string) { super(); }
  generate(prompt: string): string { return `Response from ${this.id} to: ${prompt.slice(0, 30)}`; }
  get modelId(): string { return this.id; }
}

// ============================================================
// Demo
// ============================================================
function main(): void {
  console.log('=== AI Observability & Evals Platform ===\n');

  const registry = EvalRegistry.getInstance();
  registry.registerMetric(new CorrectnessEval());
  registry.registerMetric(new FaithfulnessEval());
  registry.registerMetric(new RelevanceEval());
  registry.registerMetric(new HallucinationDetectorEval());

  const collector = TraceCollector.getInstance();
  collector.subscribe(new DashboardUpdater());
  const driftMonitor = new DriftMonitor();
  collector.subscribe(driftMonitor);

  const thresholdCheck = new ThresholdChecker();
  thresholdCheck.setNext(new SeverityAssessor()).setNext(new Notifier());
  const alertMgr = AlertManager.getInstance();
  alertMgr.setAlertPipeline(thresholdCheck);
  alertMgr.registerRule({ name: 'latency_alert', metricPath: 'latency_ms', threshold: 200, severity: 'warning', channel: 'slack', description: '' });
  alertMgr.registerRule({ name: 'hallucination_alert', metricPath: 'hallucination_score', threshold: 0.3, severity: 'critical', channel: 'pagerduty', description: '' });

  console.log('--- Test 1: Traced LLM calls ---');
  const traced = new TracerDecorator(new ConcreteLLMService('gpt-4'));
  for (let i = 0; i < 5; i++) traced.generate('What is the capital of France?');
  console.log();

  console.log('--- Test 2: Evaluation pipeline ---');
  const dataset: EvalDataset = {
    id: 'ds_001', version: '1.0',
    items: [
      { input: 'What is 2+2?', expectedOutput: 'The answer is 4', tags: {} },
      { input: 'What is the capital of France?', expectedOutput: 'Paris is the capital', tags: {} },
      { input: 'Explain gravity', expectedOutput: 'Gravity is a force', tags: {} }
    ]
  };
  const pipeline = new LLMEvalPipeline();
  const report = pipeline.execute(dataset, { modelConfig: 'gpt-4', metricNames: ['correctness', 'faithfulness', 'relevance', 'hallucination'] });
  console.log(`Report: ${report.runId} overall=${report.overallScore.toFixed(3)}`);

  console.log('\n--- Test 3: Drift detection ---');
  const baselineTraces = collector.getTraces();
  for (let i = 0; i < 5; i++) traced.generate('What is machine learning?');
  const currentTraces = collector.getTraces();

  for (const detector of [new DistributionShiftDetector(), new TokenUsageShiftDetector(), new PerformanceDegradationDetector()]) {
    const r = detector.detect(baselineTraces, currentTraces);
    console.log(`  ${detector.name}: drifted=${r.drifted} magnitude=${r.magnitude.toFixed(3)}`);
  }

  console.log('\n--- Test 4: Alert pipeline ---');
  alertMgr.evaluate('latency_ms', 350);
  alertMgr.evaluate('hallucination_score', 0.45);

  console.log('\n=== Demo complete ===');
}

main();
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Application
    participant TD as TracerDecorator
    participant LLM as LLMService
    participant TC as TraceCollector
    participant DO as DashboardUpdater
    participant EP as EvalPipeline
    participant AM as AlertManager

    Note over App,AM: AI Observability & Evals Flow

    App->>TD: generate(prompt)
    TD->>LLM: generate(prompt)
    LLM-->>TD: response
    TD->>TD: measure latency, count tokens
    TD->>TC: record(trace)
    TC->>DO: onTrace(trace)
    DO-->>TC: (update dashboard)
    TD-->>App: response

    Note over App,AM: Evaluation Pipeline

    App->>EP: execute(dataset, config)
    EP->>EP: loadData(dataset)
    loop for each item
        EP->>EP: runInference(item)
        EP->>EP: computeMetrics(item, output, metrics)
    end
    EP->>EP: aggregate scores
    EP-->>App: EvalReport

    Note over App,AM: Alert Pipeline

    AM->>AM: evaluate("latency_ms", 350)
    AM->>ThresholdChecker: handle(alert)
    ThresholdChecker->>SeverityAssessor: handle(alert)
    SeverityAssessor->>Notifier: handle(alert)
    Notifier-->>AM: Alert sent
    AM-->>App: Alert fired

    Note over App,AM: Drift Detection

    App->>DistributionShiftDetector: detect(baseline, current)
    DistributionShiftDetector-->>App: DriftResult{drifted: true}
```

---

## Extensibility

| Extension Point | Mechanism | Example |
|---|---|---|
| New evaluation metric | Implement `EvaluationMetric` interface, register via `EvalRegistry` | `BLEUEval`, `ROUGEEval`, `AnswerRelevancyEval` |
| New drift detector | Implement `DriftDetector` interface | `EmbeddingShiftDetector`, `TopicDriftDetector` |
| New alert channel | Add handler to `AlertPipeline` chain | `SlackNotifier`, `PagerDutyNotifier`, `EmailNotifier` |
| Custom pipeline step | Override `EvalPipeline` template method | Override `runInference` for batch processing |
| Additional trace metadata | Extend `LLMTrace` struct | Add `requestId`, `sessionId`, `customTags` |
| New dashboard provider | Implement `TraceObserver` | `GrafanaUpdater`, `DatadogForwarder` |
| Custom aggregation | Override `aggregate` in metrics | Weighted averages, percentile-based aggregation |
