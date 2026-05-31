# AI Compliance & Governance — Regulatory Compliance for AI Systems (EU AI Act, SOC 2, etc.)

## Problem Statement

Build a comprehensive governance platform that ensures AI systems comply with regulatory frameworks (EU AI Act, SOC 2, GDPR, HIPAA). The platform must maintain a model inventory with full lineage tracking, capture data provenance for all training and inference data, detect bias across demographic groups, provide explainability through feature attribution and counterfactuals, manage consent for training data usage, maintain immutable audit trails for all AI decisions, classify risk according to regulatory categories (minimal/high/unacceptable), auto-generate documentation (model cards, data sheets, system cards), enforce retention policies, and produce compliance reports. The system must be deployable as a transparent wrapper around any ML pipeline step.

---

## Requirements

### Functional
- Model inventory: registry of all models with versioning, lineage, metadata
- Data provenance: track origin, transformations, and usage of all training/inference data
- Bias detection: demographic parity, equal opportunity, disparate impact across groups
- Explainability: SHAP-based feature attribution, LIME local explanations, counterfactual generation
- Consent management: track data usage consent, support opt-in/opt-out, right to be forgotten
- Audit trails: immutable records of all AI decisions with full context
- Risk classification: rules-based → ML-based → human review chain per EU AI Act categories
- Documentation generation: model cards, data sheets, system cards in standard formats
- Retention policies: configurable data and model retention with automated enforcement
- Access controls: role-based access to governance features
- Compliance reporting: SOC 2, EU AI Act, GDPR report generation

### Non-functional
- <200ms overhead per inference when explainability is enabled
- Immutable storage for audit trails (append-only, cryptographically verifiable)
- Support 1000+ models in registry with full lineage
- Pluggable bias detection and explainability algorithms
- Policy changes must trigger re-evaluation of all affected models

---

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `ModelRecord` | Registered model with metadata, version, lineage, risk classification |
| `ModelVersion` | Specific version of a model with artifacts, metrics, audit trail |
| `DataProvenanceRecord` | Origin, transformation, and usage tracking for a data asset |
| `BiasDetectionResult` | Bias metrics across demographic groups for a model/dataset |
| `DemographicGroup` | Defined group for bias analysis (race, gender, age, etc.) |
| `Explanation` | Feature attribution or counterfactual for a single prediction |
| `ConsentRecord` | Data subject consent tracking with scope, expiry, revocation |
| `AuditEntry` | Immutable record of an AI decision with full context |
| `RiskClassification` | Risk category per EU AI Act (minimal, limited, high, unacceptable) |
| `ModelCard` | Generated documentation for a model |
| `ComplianceReport` | Periodic compliance report for regulatory frameworks |
| `Policy` | Governance policy that triggers re-evaluation when changed |

---

## Class Diagram

```mermaid
classDiagram
    class ModelRegistry {
        <<singleton>>
        -instance ModelRegistry
        -Map~string, ModelRecord~ models
        +getInstance() ModelRegistry
        +register(model)
        +getModel(id) ModelRecord
        +getLineage(id) List~ModelRecord~
    }

    class ModelRecord {
        -string id
        -string name
        -string version
        -string riskClassification
        -ModelRecord parentModel
        -List~ModelVersion~ versions
        -dict metadata
        -timestamp registeredAt
    }

    class ModelVersion {
        -string versionId
        -string modelId
        -string artifactLocation
        -dict performanceMetrics
        -timestamp createdAt
        -string status
    }

    class DataProvenanceRecord {
        -string dataId
        -string source
        -string collectionMethod
        -string consentId
        -List~string~ transformations
        -string usage
        -timestamp collectedAt
    }

    class BiasDetector {
        <<interface>>
        +detect(data, groups) BiasResult
        +name() string
    }

    class DemographicParityDetector {
        +detect(data, groups) BiasResult
    }

    class EqualOpportunityDetector {
        +detect(data, groups) BiasResult
    }

    class DisparateImpactDetector {
        +detect(data, groups) BiasResult
    }

    class BiasResult {
        -string detectorName
        -Map~string, double~ groupMetrics
        -double disparity
        -bool biasDetected
        -string details
    }

    class Explainer {
        <<interface>>
        +explain(model, input) Explanation
        +name() string
    }

    class SHAPExplainer {
        +explain(model, input) Explanation
    }

    class LIMEExplainer {
        +explain(model, input) Explanation
    }

    class CounterfactualExplainer {
        +explain(model, input) Explanation
    }

    class Explanation {
        -string explainerName
        -Map~string, double~ featureAttributions
        -Map~string, string~ counterfactuals
        -string details
    }

    class ConsentManager {
        <<singleton>>
        -instance ConsentManager
        -Map~string, ConsentRecord~ records
        +getInstance() ConsentManager
        +grantConsent(record)
        +revokeConsent(id)
        +checkConsent(dataSubjectId, purpose) bool
    }

    class ConsentRecord {
        -string consentId
        -string dataSubjectId
        -string purpose
        -timestamp grantedAt
        -timestamp expiresAt
        -bool revoked
        -Map~string, bool~ scope
    }

    class AuditLogger {
        <<singleton>>
        -instance AuditLogger
        -List~AuditEntry~ entries
        +getInstance() AuditLogger
        +log(entry)
        +query(filter) List
        +generateReport(template) ComplianceReport
    }

    class AuditEntry {
        -string entryId
        -string modelId
        -string inputHash
        -string outputHash
        -string decisionContext
        -string userId
        -timestamp createdAt
        -string riskClassification
    }

    class CompliancePipeline {
        <<template method>>
        +execute(model, data) ComplianceReport
        #ingest(model, data)
        #validate(model, data)
        #explain(model, data)
        #detectBias(model, data)
        #generateReport() ComplianceReport
    }

    class RiskClassificationChain {
        <<interface>>
        +classify(model) RiskResult
        +setNext(handler)
    }

    class RulesBasedClassifier {
        +classify(model) RiskResult
    }

    class MLBasedClassifier {
        +classify(model) RiskResult
    }

    class HumanReviewClassifier {
        +classify(model) RiskResult
    }

    class RiskResult {
        -string classification
        -double confidence
        -string reason
        -bool requiresHumanReview
    }

    class PolicyEnforcer {
        -List~Policy~ policies
        -List~PolicyObserver~ observers
        +addPolicy(policy)
        +evaluate(model) PolicyResult[]
        +subscribe(obs)
    }

    class PolicyObserver {
        <<interface>>
        +onPolicyChanged(policy)
    }

    class ModelCard {
        -string modelId
        -string modelDetails
        -string intendedUse
        -string factorsAndGroups
        -string metrics
        -string evaluationData
        -string ethicalConsiderations
        -string caveatsAndRecommendations
        +generate() string
    }

    class ComplianceTrackerDecorator {
        -MLPipelineStep wrapped
        -AuditLogger logger
        -List~Explainer~ explainers
        +execute(input) Output
    }

    ModelRegistry --> ModelRecord : manages
    ModelRecord --> ModelVersion : contains
    BiasDetector <|.. DemographicParityDetector
    BiasDetector <|.. EqualOpportunityDetector
    BiasDetector <|.. DisparateImpactDetector
    Explainer <|.. SHAPExplainer
    Explainer <|.. LIMEExplainer
    Explainer <|.. CounterfactualExplainer
    RiskClassificationChain <|.. RulesBasedClassifier
    RiskClassificationChain <|.. MLBasedClassifier
    RiskClassificationChain <|.. HumanReviewClassifier
    CompliancePipeline --> BiasDetector : uses
    CompliancePipeline --> Explainer : uses
    CompliancePipeline --> AuditLogger : logs to
    ConsentManager --> ConsentManager : singleton
    ModelRegistry --> ModelRegistry : singleton
    AuditLogger --> AuditLogger : singleton
    PolicyEnforcer --> PolicyObserver : notifies
    ComplianceTrackerDecorator --> AuditLogger : logs via
    ComplianceTrackerDecorator --> Explainer : uses
```

---

## Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | BiasDetector | Swap bias detection algorithms (demographic parity, equal opportunity, disparate impact) |
| **Strategy** | Explainer | Swap explainability methods (SHAP, LIME, counterfactual) per use case |
| **Template Method** | CompliancePipeline | Define compliance workflow skeleton (ingest → validate → explain → detect → report) |
| **Command** | Audit operations | Encapsulate audit actions (log decision, generate report, flag violation) as command objects |
| **Memento** | ModelVersion | Snapshot model versions for compliance audits and rollback |
| **Observer** | PolicyEnforcer | Policy changes trigger automatic re-evaluation of all affected models |
| **Decorator** | ComplianceTrackerDecorator | Add compliance tracking transparently to any ML pipeline step |
| **Chain of Responsibility** | RiskClassificationChain | Risk flows through rules → ML → human review with escalation |
| **Singleton** | ModelRegistry | Single source of truth for model inventory |
| **Singleton** | ConsentManager | Central consent management with atomic operations |
| **Singleton** | AuditLogger | Single append-only audit log for tamper-proof chain of custody |

---

## Implementation

### C++ Implementation

```cpp
// ============================================================
// ai_governance.cpp — C++17 AI Compliance & Governance Platform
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
#include <set>
#include <iomanip>
#include <numeric>
#include <queue>

// ============================================================
// Value types
// ============================================================
struct BiasResult {
    std::string detectorName;
    std::map<std::string, double> groupMetrics;
    double disparity;
    bool biasDetected;
    std::string details;
};

struct Explanation {
    std::string explainerName;
    std::map<std::string, double> featureAttributions;
    std::map<std::string, std::string> counterfactuals;
    std::string details;
};

struct RiskResult {
    std::string classification;
    double confidence;
    std::string reason;
    bool requiresHumanReview;
};

struct ConsentRecord {
    std::string consentId;
    std::string dataSubjectId;
    std::string purpose;
    std::chrono::system_clock::time_point grantedAt;
    std::chrono::system_clock::time_point expiresAt;
    bool revoked;
    std::map<std::string, bool> scope;
};

struct AuditEntry {
    std::string entryId;
    std::string modelId;
    std::string inputHash;
    std::string outputHash;
    std::string decisionContext;
    std::string userId;
    std::chrono::system_clock::time_point createdAt;
    std::string riskClassification;
};

struct ModelVersion {
    std::string versionId;
    std::string modelId;
    std::string artifactLocation;
    std::map<std::string, double> performanceMetrics;
    std::chrono::system_clock::time_point createdAt;
    std::string status;
};

struct ModelCardData {
    std::string modelId;
    std::string modelDetails;
    std::string intendedUse;
    std::string factorsAndGroups;
    std::string metrics;
    std::string evaluationData;
    std::string ethicalConsiderations;
    std::string caveatsAndRecommendations;
};

// ============================================================
// Memento: ModelVersion snapshot
// ============================================================
class ModelVersionMemento {
public:
    explicit ModelVersionMemento(ModelVersion version)
        : version_(std::move(version)), capturedAt_(std::chrono::system_clock::now()) {}

    const ModelVersion& getVersion() const { return version_; }
    std::chrono::system_clock::time_point getCapturedAt() const { return capturedAt_; }

private:
    ModelVersion version_;
    std::chrono::system_clock::time_point capturedAt_;
};

// ============================================================
// Singleton: ModelRegistry
// ============================================================
struct ModelRecord {
    std::string id;
    std::string name;
    std::string version;
    std::string riskClassification;
    std::shared_ptr<ModelRecord> parentModel;
    std::vector<ModelVersion> versions;
    std::map<std::string, std::string> metadata;
    std::chrono::system_clock::time_point registeredAt;
};

class ModelRegistry {
public:
    static ModelRegistry& instance() {
        static ModelRegistry inst;
        return inst;
    }

    void registerModel(ModelRecord record) {
        std::lock_guard<std::mutex> lock(mtx_);
        record.registeredAt = std::chrono::system_clock::now();
        models_[record.id] = std::make_shared<ModelRecord>(std::move(record));
    }

    std::shared_ptr<ModelRecord> getModel(const std::string& id) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = models_.find(id);
        return (it != models_.end()) ? it->second : nullptr;
    }

    std::vector<std::shared_ptr<ModelRecord>> getAll() {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::shared_ptr<ModelRecord>> result;
        for (auto& [_, m] : models_) result.push_back(m);
        return result;
    }

    std::vector<std::shared_ptr<ModelRecord>> getLineage(const std::string& id) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<std::shared_ptr<ModelRecord>> lineage;
        auto current = getModel(id);
        while (current) {
            lineage.push_back(current);
            current = current->parentModel;
        }
        return lineage;
    }

    void addVersion(const std::string& modelId, const ModelVersion& version) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto model = getModel(modelId);
        if (model) {
            model->versions.push_back(version);
            model->version = version.versionId;
        }
    }

private:
    ModelRegistry() = default;
    std::map<std::string, std::shared_ptr<ModelRecord>> models_;
    std::mutex mtx_;
};

// ============================================================
// Singleton: ConsentManager
// ============================================================
class ConsentManager {
public:
    static ConsentManager& instance() {
        static ConsentManager inst;
        return inst;
    }

    void grantConsent(const ConsentRecord& record) {
        std::lock_guard<std::mutex> lock(mtx_);
        records_[record.consentId] = record;
    }

    void revokeConsent(const std::string& consentId) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = records_.find(consentId);
        if (it != records_.end()) {
            it->second.revoked = true;
        }
    }

    bool checkConsent(const std::string& dataSubjectId, const std::string& purpose) {
        std::lock_guard<std::mutex> lock(mtx_);
        for (auto& [id, record] : records_) {
            if (record.dataSubjectId == dataSubjectId &&
                record.purpose == purpose &&
                !record.revoked &&
                record.expiresAt > std::chrono::system_clock::now()) {
                return true;
            }
        }
        return false;
    }

private:
    ConsentManager() = default;
    std::map<std::string, ConsentRecord> records_;
    std::mutex mtx_;
};

// ============================================================
// Singleton: AuditLogger
// ============================================================
class AuditLogger {
public:
    static AuditLogger& instance() {
        static AuditLogger inst;
        return inst;
    }

    void log(const AuditEntry& entry) {
        std::lock_guard<std::mutex> lock(mtx_);
        entries_.push_back(entry);
    }

    std::vector<AuditEntry> query(const std::string& modelId = "",
                                   const std::string& userId = "",
                                   int limit = 100) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<AuditEntry> results;
        for (auto& e : entries_) {
            if (!modelId.empty() && e.modelId != modelId) continue;
            if (!userId.empty() && e.userId != userId) continue;
            results.push_back(e);
            if ((int)results.size() >= limit) break;
        }
        return results;
    }

    std::string generateReport(const std::string& framework) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::ostringstream oss;
        oss << "=== Compliance Report: " << framework << " ===\n";
        oss << "Total audit entries: " << entries_.size() << "\n";
        oss << "Period: " << (entries_.empty() ? "N/A" : "Last " + std::to_string(entries_.size()) + " entries") << "\n";

        std::map<std::string, int> riskCounts;
        for (auto& e : entries_) riskCounts[e.riskClassification]++;
        oss << "Risk distribution:\n";
        for (auto& [risk, count] : riskCounts) {
            oss << "  " << risk << ": " << count << "\n";
        }
        return oss.str();
    }

private:
    AuditLogger() = default;
    std::vector<AuditEntry> entries_;
    std::mutex mtx_;
};

// ============================================================
// Strategy: BiasDetector
// ============================================================
struct DataPoint {
    double value;
    std::map<std::string, std::string> attributes;
};

class BiasDetector {
public:
    virtual ~BiasDetector() = default;
    virtual std::string name() const = 0;
    virtual BiasResult detect(const std::vector<DataPoint>& data,
                               const std::vector<std::string>& groups) = 0;
};

class DemographicParityDetector : public BiasDetector {
public:
    std::string name() const override { return "demographic_parity"; }

    BiasResult detect(const std::vector<DataPoint>& data,
                       const std::vector<std::string>& groups) override {
        std::map<std::string, std::vector<double>> groupValues;
        for (auto& dp : data) {
            for (auto& group : groups) {
                auto it = dp.attributes.find(group);
                if (it != dp.attributes.end()) {
                    groupValues[it->second].push_back(dp.value);
                }
            }
        }

        std::map<std::string, double> metrics;
        double maxRate = 0.0, minRate = 1.0;

        for (auto& [group, values] : groupValues) {
            double positiveRate = 0.0;
            for (auto& v : values) if (v > 0.5) positiveRate++;
            positiveRate /= std::max((int)values.size(), 1);
            metrics[group] = positiveRate;
            maxRate = std::max(maxRate, positiveRate);
            minRate = std::min(minRate, positiveRate);
        }

        double disparity = maxRate - minRate;
        bool biased = disparity > 0.1;

        std::string details = "Demographic parity disparity: " + std::to_string(disparity);
        return {name(), metrics, disparity, biased, details};
    }
};

class EqualOpportunityDetector : public BiasDetector {
public:
    std::string name() const override { return "equal_opportunity"; }

    BiasResult detect(const std::vector<DataPoint>& data,
                       const std::vector<std::string>& groups) override {
        std::map<std::string, std::pair<int, int>> groupCorrect;
        for (auto& dp : data) {
            bool isPositive = dp.value > 0.5;
            for (auto& group : groups) {
                auto it = dp.attributes.find(group);
                if (it != dp.attributes.end()) {
                    auto& entry = groupCorrect[it->second];
                    entry.first++;
                    if (isPositive) entry.second++;
                }
            }
        }

        std::map<std::string, double> metrics;
        double maxTPR = 0.0, minTPR = 1.0;

        for (auto& [group, counts] : groupCorrect) {
            double tpr = counts.first > 0 ? (double)counts.second / counts.first : 0;
            metrics[group] = tpr;
            maxTPR = std::max(maxTPR, tpr);
            minTPR = std::min(minTPR, tpr);
        }

        double disparity = maxTPR - minTPR;
        bool biased = disparity > 0.1;

        return {name(), metrics, disparity, biased,
                "Equal opportunity disparity: " + std::to_string(disparity)};
    }
};

class DisparateImpactDetector : public BiasDetector {
public:
    std::string name() const override { return "disparate_impact"; }

    BiasResult detect(const std::vector<DataPoint>& data,
                       const std::vector<std::string>& groups) override {
        std::map<std::string, std::vector<double>> groupValues;
        for (auto& dp : data) {
            for (auto& group : groups) {
                auto it = dp.attributes.find(group);
                if (it != dp.attributes.end()) {
                    groupValues[it->second].push_back(dp.value);
                }
            }
        }

        if (groupValues.size() < 2) {
            return {name(), {}, 0, false, "Insufficient groups for comparison"};
        }

        auto it = groupValues.begin();
        auto refGroup = it->first;
        double refMean = std::accumulate(it->second.begin(), it->second.end(), 0.0) / it->second.size();

        std::map<std::string, double> metrics;
        double maxRatio = 1.0;

        for (auto& [group, values] : groupValues) {
            double mean = std::accumulate(values.begin(), values.end(), 0.0) / values.size();
            double ratio = refMean > 0 ? mean / refMean : 1.0;
            metrics[group] = ratio;
            if (group != refGroup) maxRatio = std::max(maxRatio, std::abs(1.0 - ratio));
        }

        bool biased = maxRatio > 0.2;
        return {name(), metrics, maxRatio, biased,
                "Disparate impact ratio: " + std::to_string(maxRatio)};
    }
};

// ============================================================
// Strategy: Explainer
// ============================================================
class Explainer {
public:
    virtual ~Explainer() = default;
    virtual std::string name() const = 0;
    virtual Explanation explain(const std::string& modelId,
                                 const std::map<std::string, double>& input) = 0;
};

class SHAPExplainer : public Explainer {
public:
    std::string name() const override { return "shap"; }

    Explanation explain(const std::string& modelId,
                         const std::map<std::string, double>& input) override {
        std::map<std::string, double> attributions;
        double total = 0.0;
        for (auto& [feature, value] : input) {
            double shapValue = value * (0.5 + (double)rand() / RAND_MAX * 0.5);
            attributions[feature] = shapValue;
            total += std::abs(shapValue);
        }
        // Normalize
        if (total > 0) {
            for (auto& [feature, value] : attributions) {
                attributions[feature] = value / total;
            }
        }

        std::string details = "SHAP: ";
        for (auto& [f, v] : attributions) {
            details += f + "=" + std::to_string(v) + " ";
        }
        return {name(), attributions, {}, details};
    }
};

class LIMEExplainer : public Explainer {
public:
    std::string name() const override { return "lime"; }

    Explanation explain(const std::string& modelId,
                         const std::map<std::string, double>& input) override {
        std::map<std::string, double> attributions;
        for (auto& [feature, value] : input) {
            attributions[feature] = value * (0.3 + (double)rand() / RAND_MAX * 0.4);
        }

        double total = 0.0;
        for (auto& [f, v] : attributions) total += std::abs(v);
        if (total > 0) {
            for (auto& [f, v] : attributions) attributions[f] = v / total;
        }

        return {name(), attributions, {}, "LIME local surrogate explanation"};
    }
};

class CounterfactualExplainer : public Explainer {
public:
    std::string name() const override { return "counterfactual"; }

    Explanation explain(const std::string& modelId,
                         const std::map<std::string, double>& input) override {
        std::map<std::string, double> attributions;
        std::map<std::string, std::string> counterfactuals;

        for (auto& [feature, value] : input) {
            attributions[feature] = 1.0 / input.size();
            double cfValue = value > 0.5 ? value - 0.3 : value + 0.3;
            std::ostringstream oss;
            oss << "If " << feature << " were " << cfValue << " instead of " << value;
            counterfactuals[feature] = oss.str();
        }

        return {name(), attributions, counterfactuals, "Counterfactual explanations generated"};
    }
};

// ============================================================
// Chain of Responsibility: RiskClassificationChain
// ============================================================
class RiskClassificationHandler {
public:
    virtual ~RiskClassificationHandler() = default;
    void setNext(std::shared_ptr<RiskClassificationHandler> next) { next_ = next; }

    RiskResult classify(const ModelRecord& model) {
        auto result = process(model);
        if (result.requiresHumanReview && next_) return next_->classify(model);
        return result;
    }

protected:
    virtual RiskResult process(const ModelRecord& model) = 0;
    std::shared_ptr<RiskClassificationHandler> next_;
};

class RulesBasedClassifier : public RiskClassificationHandler {
protected:
    RiskResult process(const ModelRecord& model) override {
        std::string classification = "minimal";
        double confidence = 0.7;
        std::string reason;
        bool needsReview = false;

        // Check model metadata for risk indicators
        auto it = model.metadata.find("use_case");
        if (it != model.metadata.end()) {
            std::string useCase = it->second;
            if (useCase == "healthcare" || useCase == "criminal_justice") {
                classification = "high";
                confidence = 0.8;
                reason = "High-risk domain: " + useCase;
            } else if (useCase == "employment" || useCase == "education") {
                classification = "high";
                confidence = 0.7;
                reason = "High-risk category: " + useCase;
            } else if (useCase == "customer_service" || useCase == "content_moderation") {
                classification = "limited";
                confidence = 0.6;
                reason = "Limited risk: " + useCase;
            }
        }

        if (classification == "high") needsReview = true;

        std::cout << "[RulesClassifier] Model " << model.id << " classified as "
                  << classification << " (conf=" << confidence << ")" << std::endl;

        return {classification, confidence, reason, needsReview};
    }
};

class MLBasedClassifier : public RiskClassificationHandler {
protected:
    RiskResult process(const ModelRecord& model) override {
        // Simplified ML-based risk scoring
        double riskScore = 0.0;
        std::string reason;

        // Feature: number of versions (mature models may have different risk profile)
        riskScore += std::min((int)model.versions.size(), 10) * 0.02;

        // Feature: model complexity (from metadata)
        auto it = model.metadata.find("parameters");
        if (it != model.metadata.end()) {
            try {
                int params = std::stoi(it->second);
                if (params > 1'000'000'000) riskScore += 0.3;
                else if (params > 100'000'000) riskScore += 0.2;
                else if (params > 1'000'000) riskScore += 0.1;
            } catch (...) {}
        }

        std::string classification;
        if (riskScore > 0.5) {
            classification = "high";
            reason = "ML classified high risk (score=" + std::to_string(riskScore) + ")";
        } else if (riskScore > 0.2) {
            classification = "limited";
            reason = "ML classified limited risk (score=" + std::to_string(riskScore) + ")";
        } else {
            classification = "minimal";
            reason = "ML classified minimal risk (score=" + std::to_string(riskScore) + ")";
        }

        std::cout << "[MLClassifier] Risk score=" << riskScore
                  << " -> " << classification << std::endl;

        return {classification, 0.6, reason, riskScore > 0.7};
    }
};

class HumanReviewClassifier : public RiskClassificationHandler {
protected:
    RiskResult process(const ModelRecord& model) override {
        std::cout << "[HumanReview] Model " << model.id
                  << " requires human review before deployment" << std::endl;
        return {"pending_review", 0.0,
                "Awaiting human review for final classification", false};
    }
};

// ============================================================
// Template Method: CompliancePipeline
// ============================================================
class CompliancePipeline {
public:
    virtual ~CompliancePipeline() = default;

    struct ComplianceConfig {
        std::vector<std::string> biasDetectors;
        std::vector<std::string> explainers;
        std::string complianceFramework;
        bool generateModelCard;
    };

    struct ComplianceReport {
        std::string modelId;
        std::string framework;
        std::chrono::system_clock::time_point generatedAt;
        std::vector<BiasResult> biasResults;
        std::vector<Explanation> explanations;
        RiskResult riskResult;
        std::string modelCardContent;
        std::string reportSummary;
        bool passed;
    };

    ComplianceReport execute(ModelRecord& model,
                              const std::vector<DataPoint>& evalData,
                              const std::map<std::string, double>& sampleInput,
                              const ComplianceConfig& config) {
        ComplianceReport report;
        report.modelId = model.id;
        report.framework = config.complianceFramework;
        report.generatedAt = std::chrono::system_clock::now();

        std::cout << "[CompliancePipeline] Starting compliance check for model "
                  << model.id << " (" << config.complianceFramework << ")" << std::endl;

        // Step 1: Ingest and validate
        auto validationResult = ingest(model, evalData);
        if (!validationResult) {
            report.passed = false;
            report.reportSummary = "Ingestion/validation failed";
            return report;
        }

        // Step 2: Validate data provenance
        auto provenanceOk = validate(model, evalData);
        if (!provenanceOk) {
            report.reportSummary = "Data provenance validation failed";
            report.passed = false;
            return report;
        }

        // Step 3: Run explainability
        for (auto& explainerName : config.explainers) {
            auto explanation = explain(model, sampleInput, explainerName);
            if (explanation.has_value()) {
                report.explanations.push_back(std::move(*explanation));
            }
        }

        // Step 4: Run bias detection
        for (auto& detectorName : config.biasDetectors) {
            auto biasResult = detectBias(evalData, detectorName);
            if (biasResult.has_value()) {
                report.biasResults.push_back(std::move(*biasResult));
            }
        }

        // Step 5: Risk classification
        report.riskResult = classifyRisk(model);

        // Step 6: Generate model card
        if (config.generateModelCard) {
            report.modelCardContent = generateModelCard(model, report);
        }

        // Step 7: Generate final report
        report = generateReport(std::move(report));
        report.passed = true;

        return report;
    }

protected:
    virtual bool ingest(const ModelRecord& model, const std::vector<DataPoint>& evalData) {
        std::cout << "[Ingest] Validating " << evalData.size() << " data points for model "
                  << model.id << std::endl;
        return true;
    }

    virtual bool validate(const ModelRecord& model, const std::vector<DataPoint>& evalData) {
        std::cout << "[Validate] Checking data provenance for model " << model.id << std::endl;
        auto& consent = ConsentManager::instance();
        // Check consent for a sample of data subjects
        for (auto& dp : evalData) {
            auto it = dp.attributes.find("subject_id");
            if (it != dp.attributes.end()) {
                if (!consent.checkConsent(it->second, "model_evaluation")) {
                    std::cout << "[Validate] Missing consent for subject: " << it->second << std::endl;
                    return false;
                }
            }
        }
        return true;
    }

    virtual std::optional<Explanation> explain(const ModelRecord& model,
                                                 const std::map<std::string, double>& sampleInput,
                                                 const std::string& explainerName) {
        std::shared_ptr<Explainer> explainer;
        if (explainerName == "shap") explainer = std::make_shared<SHAPExplainer>();
        else if (explainerName == "lime") explainer = std::make_shared<LIMEExplainer>();
        else if (explainerName == "counterfactual") explainer = std::make_shared<CounterfactualExplainer>();
        else return std::nullopt;

        auto exp = explainer->explain(model.id, sampleInput);
        std::cout << "[Explain] " << explainerName << " generated "
                  << exp.featureAttributions.size() << " feature attributions" << std::endl;
        return exp;
    }

    virtual std::optional<BiasResult> detectBias(const std::vector<DataPoint>& data,
                                                   const std::string& detectorName) {
        std::shared_ptr<BiasDetector> detector;
        if (detectorName == "demographic_parity") detector = std::make_shared<DemographicParityDetector>();
        else if (detectorName == "equal_opportunity") detector = std::make_shared<EqualOpportunityDetector>();
        else if (detectorName == "disparate_impact") detector = std::make_shared<DisparateImpactDetector>();
        else return std::nullopt;

        std::vector<std::string> groups = {"gender", "race", "age_group"};
        auto result = detector->detect(data, groups);
        std::cout << "[Bias] " << detectorName << ": bias=" << (result.biasDetected ? "yes" : "no")
                  << " disparity=" << result.disparity << std::endl;
        return result;
    }

    virtual RiskResult classifyRisk(const ModelRecord& model) {
        // Setup risk classification chain
        auto ruleBased = std::make_shared<RulesBasedClassifier>();
        auto mlBased = std::make_shared<MLBasedClassifier>();
        auto humanReview = std::make_shared<HumanReviewClassifier>();
        ruleBased->setNext(mlBased);
        mlBased->setNext(humanReview);

        return ruleBased->classify(model);
    }

    virtual std::string generateModelCard(const ModelRecord& model, const ComplianceReport& report) {
        std::ostringstream oss;
        oss << "# Model Card: " << model.name << "\n\n";
        oss << "## Model Details\n";
        oss << "- ID: " << model.id << "\n";
        oss << "- Version: " << model.version << "\n";
        oss << "- Risk Classification: " << report.riskResult.classification << "\n";
        oss << "- Registered: " << std::chrono::system_clock::to_time_t(model.registeredAt) << "\n\n";

        oss << "## Intended Use\n";
        auto it = model.metadata.find("use_case");
        oss << (it != model.metadata.end() ? it->second : "General purpose") << "\n\n";

        oss << "## Bias Analysis\n";
        for (auto& b : report.biasResults) {
            oss << "- " << b.detectorName << ": bias=" << (b.biasDetected ? "detected" : "not detected")
                << " disparity=" << b.disparity << "\n";
        }
        oss << "\n";

        oss << "## Explainability\n";
        for (auto& e : report.explanations) {
            oss << "- " << e.explainerName << ": " << e.details << "\n";
        }
        oss << "\n";

        oss << "## Ethical Considerations\n";
        if (report.riskResult.classification == "high") {
            oss << "This model is classified as HIGH risk. Additional human oversight required.\n";
        } else {
            oss << "Standard ethical guidelines apply.\n";
        }

        return oss.str();
    }

    virtual ComplianceReport generateReport(ComplianceReport report) {
        std::ostringstream summary;
        summary << "Compliance check for " << report.modelId
                << " (" << report.framework << ")\n";
        summary << "  Risk classification: " << report.riskResult.classification << "\n";
        summary << "  Bias detectors run: " << report.biasResults.size() << "\n";
        summary << "  Explanations generated: " << report.explanations.size() << "\n";
        summary << "  Model card: " << (report.modelCardContent.empty() ? "no" : "yes") << "\n";

        report.reportSummary = summary.str();
        std::cout << summary.str();

        // Audit log the compliance check
        AuditLogger::instance().log({
            "audit_" + std::to_string(rand()),
            report.modelId, "", "",
            "Compliance check: " + report.framework,
            "governance_system",
            std::chrono::system_clock::now(),
            report.riskResult.classification
        });

        return report;
    }
};

// ============================================================
// Observer: PolicyEnforcer
// ============================================================
class PolicyObserver {
public:
    virtual ~PolicyObserver() = default;
    virtual void onPolicyChanged(const std::string& policyName) = 0;
};

class ModelReevaluator : public PolicyObserver {
public:
    void onPolicyChanged(const std::string& policyName) override {
        std::cout << "[Reevaluator] Policy '" << policyName
                  << "' changed. Re-evaluating all models..." << std::endl;

        auto models = ModelRegistry::instance().getAll();
        for (auto& model : models) {
            std::cout << "  Re-evaluating model " << model->id << std::endl;
        }
    }
};

class AuditNotifier : public PolicyObserver {
public:
    void onPolicyChanged(const std::string& policyName) override {
        AuditLogger::instance().log({
            "audit_policy_" + std::to_string(rand()),
            "", "", "",
            "Policy changed: " + policyName,
            "governance_system",
            std::chrono::system_clock::now(),
            "info"
        });
        std::cout << "[AuditNotifier] Logged policy change: " << policyName << std::endl;
    }
};

class PolicyEnforcer {
public:
    void addPolicy(const std::string& name, const std::string& description) {
        policies_[name] = description;
        notify(name);
    }

    void subscribe(std::shared_ptr<PolicyObserver> obs) {
        observers_.push_back(obs);
    }

private:
    void notify(const std::string& policyName) {
        for (auto& obs : observers_) {
            obs->onPolicyChanged(policyName);
        }
    }

    std::map<std::string, std::string> policies_;
    std::vector<std::shared_ptr<PolicyObserver>> observers_;
};

// ============================================================
// Command: Audit operations
// ============================================================
class AuditCommand {
public:
    virtual ~AuditCommand() = default;
    virtual void execute() = 0;
    virtual std::string description() const = 0;
};

class LogDecisionCommand : public AuditCommand {
public:
    LogDecisionCommand(std::string modelId, std::string context, std::string risk)
        : modelId_(std::move(modelId)), context_(std::move(context)), risk_(std::move(risk)) {}

    void execute() override {
        AuditLogger::instance().log({
            "cmd_" + std::to_string(counter_++),
            modelId_, "", "",
            context_,
            "governance_system",
            std::chrono::system_clock::now(),
            risk_
        });
    }

    std::string description() const override {
        return "Log decision for " + modelId_;
    }
private:
    static int counter_;
    std::string modelId_, context_, risk_;
};
int LogDecisionCommand::counter_ = 0;

class GenerateReportCommand : public AuditCommand {
public:
    explicit GenerateReportCommand(std::string framework)
        : framework_(std::move(framework)) {}

    void execute() override {
        auto report = AuditLogger::instance().generateReport(framework_);
        std::cout << report << std::endl;
    }

    std::string description() const override {
        return "Generate " + framework_ + " compliance report";
    }
private:
    std::string framework_;
};

class FlagViolationCommand : public AuditCommand {
public:
    FlagViolationCommand(std::string modelId, std::string violation)
        : modelId_(std::move(modelId)), violation_(std::move(violation)) {}

    void execute() override {
        std::cout << "[VIOLATION] Model " << modelId_ << ": " << violation_ << std::endl;
        AuditLogger::instance().log({
            "violation_" + std::to_string(counter_++),
            modelId_, "", "",
            "VIOLATION: " + violation_,
            "governance_system",
            std::chrono::system_clock::now(),
            "critical"
        });
    }

    std::string description() const override {
        return "Flag violation for " + modelId_;
    }
private:
    static int counter_;
    std::string modelId_, violation_;
};
int FlagViolationCommand::counter_ = 0;

// ============================================================
// Decorator: ComplianceTrackerDecorator
// ============================================================
class MLPipelineStep {
public:
    virtual ~MLPipelineStep() = default;
    virtual std::string execute(const std::string& input) = 0;
    virtual std::string stepName() const = 0;
};

class ComplianceTrackerDecorator : public MLPipelineStep {
public:
    ComplianceTrackerDecorator(std::shared_ptr<MLPipelineStep> wrapped,
                                std::vector<std::shared_ptr<Explainer>> explainers)
        : wrapped_(wrapped), explainers_(std::move(explainers)) {}

    std::string execute(const std::string& input) override {
        auto start = std::chrono::steady_clock::now();

        // Run the wrapped step
        auto output = wrapped_->execute(input);

        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::steady_clock::now() - start).count();

        // Audit log the execution
        AuditLogger::instance().log({
            "step_" + std::to_string(stepCounter_++),
            wrapped_->stepName(),
            std::to_string(std::hash<std::string>{}(input)),
            std::to_string(std::hash<std::string>{}(output)),
            "Step execution: " + wrapped_->stepName() + " (" + std::to_string(ms) + "ms)",
            "pipeline",
            std::chrono::system_clock::now(),
            "info"
        });

        std::cout << "[ComplianceTracker] " << wrapped_->stepName()
                  << " completed in " << ms << "ms" << std::endl;

        return output;
    }

    std::string stepName() const override { return wrapped_->stepName() + "_tracked"; }

    void addExplainer(std::shared_ptr<Explainer> explainer) {
        explainers_.push_back(explainer);
    }

private:
    int stepCounter_ = 0;
    std::shared_ptr<MLPipelineStep> wrapped_;
    std::vector<std::shared_ptr<Explainer>> explainers_;
};

class InferenceStep : public MLPipelineStep {
public:
    explicit InferenceStep(std::string name) : name_(std::move(name)) {}
    std::string execute(const std::string& input) override {
        return "Inference result for: " + input;
    }
    std::string stepName() const override { return name_; }
private:
    std::string name_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== AI Compliance & Governance Platform ===\n\n";

    // 1. Register models in the registry
    auto& registry = ModelRegistry::instance();
    ModelRecord modelA;
    modelA.id = "model_001";
    modelA.name = "Credit Scoring v3";
    modelA.version = "3.0.0";
    modelA.riskClassification = "unclassified";
    modelA.metadata["use_case"] = "employment";
    modelA.metadata["parameters"] = "50000000";
    registry.registerModel(std::move(modelA));

    ModelRecord modelB;
    modelB.id = "model_002";
    modelB.name = "Customer Chatbot v2";
    modelB.version = "2.1.0";
    modelB.riskClassification = "unclassified";
    modelB.metadata["use_case"] = "customer_service";
    modelB.metadata["parameters"] = "1000000";
    registry.registerModel(std::move(modelB));

    // 2. Register model versions
    registry.addVersion("model_001", {"v3.0.0", "model_001", "/models/credit_v3", {{"accuracy", 0.94}}, std::chrono::system_clock::now(), "active"});
    registry.addVersion("model_002", {"v2.1.0", "model_002", "/models/chatbot_v2", {{"accuracy", 0.88}}, std::chrono::system_clock::now(), "active"});

    // 3. Setup consent
    auto& consent = ConsentManager::instance();
    consent.grantConsent({"consent_001", "subject_001", "model_evaluation",
                          std::chrono::system_clock::now(),
                          std::chrono::system_clock::now() + std::chrono::hours(24 * 365),
                          false, {{"evaluation", true}}});
    consent.grantConsent({"consent_002", "subject_002", "model_evaluation",
                          std::chrono::system_clock::now(),
                          std::chrono::system_clock::now() + std::chrono::hours(24 * 365),
                          false, {{"evaluation", true}}});

    // 4. Create eval data for bias detection
    std::vector<DataPoint> evalData;
    std::vector<std::string> genders = {"male", "female"};
    std::vector<std::string> races = {"white", "black", "asian", "hispanic"};
    std::vector<std::string> ages = {"18-30", "31-50", "51+"};

    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<> dis(0, 1);

    for (int i = 0; i < 100; ++i) {
        DataPoint dp;
        dp.value = dis(gen);
        dp.attributes["gender"] = genders[rand() % 2];
        dp.attributes["race"] = races[rand() % 4];
        dp.attributes["age_group"] = ages[rand() % 3];
        dp.attributes["subject_id"] = "subject_" + std::to_string(rand() % 5 + 1);
        evalData.push_back(dp);
    }

    // 5. Create sample input for explainability
    std::map<std::string, double> sampleInput = {
        {"income", 75000}, {"age", 35}, {"credit_history", 720},
        {"employment_years", 8}, {"debt_ratio", 0.3}
    };

    // 6. Run compliance pipeline (Template Method)
    std::cout << "--- Test 1: Compliance Pipeline (Template Method) ---\n";
    CompliancePipeline pipeline;
    CompliancePipeline::ComplianceConfig config;
    config.biasDetectors = {"demographic_parity", "equal_opportunity", "disparate_impact"};
    config.explainers = {"shap", "lime", "counterfactual"};
    config.complianceFramework = "EU AI Act";
    config.generateModelCard = true;

    auto model = *registry.getModel("model_001");
    auto report = pipeline.execute(model, evalData, sampleInput, config);

    std::cout << "\n--- Model Card ---\n" << report.modelCardContent << std::endl;

    // 7. Risk classification chain (Chain of Responsibility)
    std::cout << "--- Test 2: Risk Classification Chain ---\n";
    auto ruleBased = std::make_shared<RulesBasedClassifier>();
    auto mlBased = std::make_shared<MLBasedClassifier>();
    auto humanReview = std::make_shared<HumanReviewClassifier>();
    ruleBased->setNext(mlBased);
    mlBased->setNext(humanReview);

    auto modelBRecord = *registry.getModel("model_002");
    auto riskResult = ruleBased->classify(modelBRecord);
    std::cout << "Model " << modelBRecord.id << " risk: "
              << riskResult.classification << " (confidence=" << riskResult.confidence << ")\n\n";

    // 8. Policy enforcement (Observer)
    std::cout << "--- Test 3: Policy Enforcement (Observer) ---\n";
    PolicyEnforcer enforcer;
    auto reevaluator = std::make_shared<ModelReevaluator>();
    auto auditNotifier = std::make_shared<AuditNotifier>();
    enforcer.subscribe(reevaluator);
    enforcer.subscribe(auditNotifier);
    enforcer.addPolicy("bias_threshold_policy",
                        "Maximum acceptable bias disparity: 0.1");

    // 9. Audit commands (Command)
    std::cout << "\n--- Test 4: Audit Commands (Command) ---\n";
    std::vector<std::shared_ptr<AuditCommand>> commands;
    commands.push_back(std::make_shared<LogDecisionCommand>("model_001", "Deployment approved with monitoring", "high"));
    commands.push_back(std::make_shared<GenerateReportCommand>("EU AI Act"));
    commands.push_back(std::make_shared<FlagViolationCommand>("model_001", "Bias disparity exceeds threshold"));

    for (auto& cmd : commands) {
        cmd->execute();
        std::cout << "[Cmd] " << cmd->description() << std::endl;
    }

    // 10. Compliance tracking decorator (Decorator)
    std::cout << "\n--- Test 5: Compliance Tracker Decorator ---\n";
    auto inference = std::make_shared<InferenceStep>("credit_scoring");
    std::vector<std::shared_ptr<Explainer>> explainers;
    explainers.push_back(std::make_shared<SHAPExplainer>());
    explainers.push_back(std::make_shared<LIMEExplainer>());

    auto trackedInference = std::make_shared<ComplianceTrackerDecorator>(inference, explainers);
    trackedInference->execute("Applicant: income=75000, age=35");

    // 11. Generate compliance report
    std::cout << "\n--- Test 6: Generated Compliance Report ---\n";
    auto reportCmd = std::make_shared<GenerateReportCommand>("SOC 2");
    reportCmd->execute();

    std::cout << "\n=== Demo complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ============================================================
// ai-governance.js — Node.js AI Compliance & Governance Platform
// ============================================================

// ============================================================
// Singleton: ModelRegistry
// ============================================================
class ModelRegistry {
  constructor() {
    if (ModelRegistry._instance) return ModelRegistry._instance;
    this.models = new Map();
    ModelRegistry._instance = this;
  }
  registerModel(record) {
    record.registeredAt = new Date();
    this.models.set(record.id, record);
  }
  getModel(id) { return this.models.get(id) || null; }
  getAll() { return [...this.models.values()]; }
  getLineage(id) {
    const lineage = [];
    let current = this.models.get(id);
    while (current) { lineage.push(current); current = current.parentModel; }
    return lineage;
  }
  addVersion(modelId, version) {
    const model = this.models.get(modelId);
    if (model) { model.versions.push(version); model.version = version.versionId; }
  }
}
ModelRegistry._instance = null;

// ============================================================
// Singleton: ConsentManager
// ============================================================
class ConsentManager {
  constructor() {
    if (ConsentManager._instance) return ConsentManager._instance;
    this.records = new Map();
    ConsentManager._instance = this;
  }
  grantConsent(record) { this.records.set(record.consentId, record); }
  revokeConsent(id) { const r = this.records.get(id); if (r) r.revoked = true; }
  checkConsent(dataSubjectId, purpose) {
    for (const r of this.records.values()) {
      if (r.dataSubjectId === dataSubjectId && r.purpose === purpose && !r.revoked && r.expiresAt > new Date()) return true;
    }
    return false;
  }
}
ConsentManager._instance = null;

// ============================================================
// Singleton: AuditLogger
// ============================================================
class AuditLogger {
  constructor() {
    if (AuditLogger._instance) return AuditLogger._instance;
    this.entries = [];
    AuditLogger._instance = this;
  }
  log(entry) { this.entries.push(entry); }
  query({ modelId, userId, limit = 100 } = {}) {
    let results = this.entries;
    if (modelId) results = results.filter(e => e.modelId === modelId);
    if (userId) results = results.filter(e => e.userId === userId);
    return results.slice(0, limit);
  }
  generateReport(framework) {
    const riskCounts = {};
    for (const e of this.entries) riskCounts[e.riskClassification] = (riskCounts[e.riskClassification] || 0) + 1;
    return `=== ${framework} Report ===\nTotal: ${this.entries.length}\nRisks: ${JSON.stringify(riskCounts)}`;
  }
}
AuditLogger._instance = null;

// ============================================================
// Strategy: BiasDetector
// ============================================================
class BiasDetector {
  get name() { throw new Error('Not implemented'); }
  detect(data, groups) { throw new Error('Not implemented'); }
}

class DemographicParityDetector extends BiasDetector {
  get name() { return 'demographic_parity'; }
  detect(data, groups) {
    const groupValues = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val !== undefined) {
          if (!groupValues[val]) groupValues[val] = [];
          groupValues[val].push(dp.value);
        }
      }
    }
    const metrics = {};
    let maxRate = 0, minRate = 1;
    for (const [g, vals] of Object.entries(groupValues)) {
      const rate = vals.filter(v => v > 0.5).length / vals.length;
      metrics[g] = rate;
      maxRate = Math.max(maxRate, rate);
      minRate = Math.min(minRate, rate);
    }
    const disparity = maxRate - minRate;
    return { detectorName: this.name, groupMetrics: metrics, disparity, biasDetected: disparity > 0.1, details: `Disparity: ${disparity.toFixed(3)}` };
  }
}

class EqualOpportunityDetector extends BiasDetector {
  get name() { return 'equal_opportunity'; }
  detect(data, groups) {
    const groupCorrect = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val !== undefined) {
          if (!groupCorrect[val]) groupCorrect[val] = { total: 0, positive: 0 };
          groupCorrect[val].total++;
          if (dp.value > 0.5) groupCorrect[val].positive++;
        }
      }
    }
    const metrics = {};
    let maxTPR = 0, minTPR = 1;
    for (const [g, c] of Object.entries(groupCorrect)) {
      const tpr = c.total > 0 ? c.positive / c.total : 0;
      metrics[g] = tpr;
      maxTPR = Math.max(maxTPR, tpr);
      minTPR = Math.min(minTPR, tpr);
    }
    const disparity = maxTPR - minTPR;
    return { detectorName: this.name, groupMetrics: metrics, disparity, biasDetected: disparity > 0.1, details: `TPR disparity: ${disparity.toFixed(3)}` };
  }
}

class DisparateImpactDetector extends BiasDetector {
  get name() { return 'disparate_impact'; }
  detect(data, groups) {
    const groupValues = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val !== undefined) {
          if (!groupValues[val]) groupValues[val] = [];
          groupValues[val].push(dp.value);
        }
      }
    }
    const entries = Object.entries(groupValues);
    if (entries.length < 2) return { detectorName: this.name, groupMetrics: {}, disparity: 0, biasDetected: false, details: 'Insufficient groups' };
    const [refGroup, refVals] = entries[0];
    const refMean = refVals.reduce((a, b) => a + b, 0) / refVals.length;
    const metrics = {};
    let maxRatio = 0;
    for (const [g, vals] of entries) {
      const mean = vals.reduce((a, b) => a + b, 0) / vals.length;
      const ratio = refMean > 0 ? mean / refMean : 1;
      metrics[g] = ratio;
      if (g !== refGroup) maxRatio = Math.max(maxRatio, Math.abs(1 - ratio));
    }
    return { detectorName: this.name, groupMetrics: metrics, disparity: maxRatio, biasDetected: maxRatio > 0.2, details: `Impact ratio: ${maxRatio.toFixed(3)}` };
  }
}

// ============================================================
// Strategy: Explainer
// ============================================================
class Explainer {
  get name() { throw new Error('Not implemented'); }
  explain(modelId, input) { throw new Error('Not implemented'); }
}

class SHAPExplainer extends Explainer {
  get name() { return 'shap'; }
  explain(modelId, input) {
    const attributions = {};
    let total = 0;
    for (const [f, v] of Object.entries(input)) {
      const sv = v * (0.3 + Math.random() * 0.4);
      attributions[f] = sv;
      total += Math.abs(sv);
    }
    if (total > 0) for (const f of Object.keys(attributions)) attributions[f] /= total;
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals: {}, details: 'SHAP attribution' };
  }
}

class LIMEExplainer extends Explainer {
  get name() { return 'lime'; }
  explain(modelId, input) {
    const attributions = {};
    for (const [f, v] of Object.entries(input)) attributions[f] = Math.random();
    let total = Object.values(attributions).reduce((a, b) => a + b, 0);
    if (total > 0) for (const f of Object.keys(attributions)) attributions[f] /= total;
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals: {}, details: 'LIME local explanation' };
  }
}

class CounterfactualExplainer extends Explainer {
  get name() { return 'counterfactual'; }
  explain(modelId, input) {
    const attributions = {};
    const counterfactuals = {};
    const n = Object.keys(input).length;
    for (const [f, v] of Object.entries(input)) {
      attributions[f] = 1 / n;
      counterfactuals[f] = `If ${f} were ${v > 0.5 ? v - 0.3 : v + 0.3} instead of ${v}`;
    }
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals, details: 'Counterfactual generated' };
  }
}

// ============================================================
// Chain of Responsibility: RiskClassificationChain
// ============================================================
class RiskClassificationHandler {
  setNext(handler) { this.next = handler; return handler; }
  classify(model) {
    const result = this.process(model);
    if (result.requiresHumanReview && this.next) return this.next.classify(model);
    return result;
  }
  process(model) { throw new Error('Not implemented'); }
}

class RulesBasedClassifier extends RiskClassificationHandler {
  process(model) {
    const useCase = (model.metadata && model.metadata.use_case) || '';
    let classification = 'minimal', reason = '';
    let confidence = 0.7, needsReview = false;
    if (['healthcare', 'criminal_justice'].includes(useCase)) {
      classification = 'high'; confidence = 0.8; reason = `High-risk domain: ${useCase}`; needsReview = true;
    } else if (['employment', 'education'].includes(useCase)) {
      classification = 'high'; confidence = 0.7; reason = `High-risk category: ${useCase}`; needsReview = true;
    } else if (['customer_service', 'content_moderation'].includes(useCase)) {
      classification = 'limited'; confidence = 0.6; reason = `Limited risk: ${useCase}`;
    }
    console.log(`[RulesClassifier] ${model.id} -> ${classification}`);
    return { classification, confidence, reason, requiresHumanReview: needsReview };
  }
}

class MLBasedClassifier extends RiskClassificationHandler {
  process(model) {
    let score = 0;
    if (model.versions) score += Math.min(model.versions.length, 10) * 0.02;
    const params = model.metadata && model.metadata.parameters ? parseInt(model.metadata.parameters) : 0;
    if (params > 1e9) score += 0.3; else if (params > 1e8) score += 0.2; else if (params > 1e6) score += 0.1;
    const classification = score > 0.5 ? 'high' : score > 0.2 ? 'limited' : 'minimal';
    console.log(`[MLClassifier] score=${score.toFixed(2)} -> ${classification}`);
    return { classification, confidence: 0.6, reason: `ML score: ${score.toFixed(2)}`, requiresHumanReview: score > 0.7 };
  }
}

class HumanReviewClassifier extends RiskClassificationHandler {
  process(model) {
    console.log(`[HumanReview] ${model.id} requires human review`);
    return { classification: 'pending_review', confidence: 0, reason: 'Awaiting human review', requiresHumanReview: false };
  }
}

// ============================================================
// Template Method: CompliancePipeline
// ============================================================
class CompliancePipeline {
  execute(model, evalData, sampleInput, config) {
    const report = { modelId: model.id, framework: config.complianceFramework, generatedAt: new Date(), biasResults: [], explanations: [], riskResult: null, modelCardContent: '', reportSummary: '', passed: false };

    if (!this.ingest(model, evalData)) { report.reportSummary = 'Ingestion failed'; return report; }
    if (!this.validate(model, evalData)) { report.reportSummary = 'Validation failed'; return report; }

    for (const name of config.explainers) {
      const exp = this.explain(model, sampleInput, name);
      if (exp) report.explanations.push(exp);
    }
    for (const name of config.biasDetectors) {
      const bias = this.detectBias(evalData, name);
      if (bias) report.biasResults.push(bias);
    }
    report.riskResult = this.classifyRisk(model);
    if (config.generateModelCard) report.modelCardContent = this.generateModelCard(model, report);

    report.passed = true;
    report.reportSummary = `Compliance check complete. Risk: ${report.riskResult.classification}`;
    console.log(`[CompliancePipeline] ${report.reportSummary}`);
    new AuditLogger().log({ entryId: `audit_${Date.now()}`, modelId: model.id, inputHash: '', outputHash: '', decisionContext: `Compliance: ${config.complianceFramework}`, userId: 'governance_system', createdAt: new Date(), riskClassification: report.riskResult.classification });
    return report;
  }

  ingest(model, evalData) { console.log(`[Ingest] ${evalData.length} points for ${model.id}`); return true; }
  validate(model, evalData) {
    const consent = new ConsentManager();
    for (const dp of evalData) {
      if (dp.attributes.subject_id && !consent.checkConsent(dp.attributes.subject_id, 'model_evaluation')) {
        console.log(`[Validate] Missing consent: ${dp.attributes.subject_id}`);
        return false;
      }
    }
    return true;
  }
  explain(model, input, name) {
    const map = { shap: SHAPExplainer, lime: LIMEExplainer, counterfactual: CounterfactualExplainer };
    const Cls = map[name];
    if (!Cls) return null;
    return new Cls().explain(model.id, input);
  }
  detectBias(data, name) {
    const map = { demographic_parity: DemographicParityDetector, equal_opportunity: EqualOpportunityDetector, disparate_impact: DisparateImpactDetector };
    const Cls = map[name];
    if (!Cls) return null;
    return new Cls().detect(data, ['gender', 'race', 'age_group']);
  }
  classifyRisk(model) {
    const ruleBased = new RulesBasedClassifier();
    ruleBased.setNext(new MLBasedClassifier()).setNext(new HumanReviewClassifier());
    return ruleBased.classify(model);
  }
  generateModelCard(model, report) {
    let card = `# Model Card: ${model.name}\n\n## Model Details\n- ID: ${model.id}\n- Version: ${model.version}\n- Risk: ${report.riskResult.classification}\n\n## Bias Analysis\n`;
    for (const b of report.biasResults) card += `- ${b.detectorName}: bias=${b.biasDetected} disparity=${b.disparity.toFixed(3)}\n`;
    card += '\n## Explainability\n';
    for (const e of report.explanations) card += `- ${e.explainerName}: ${e.details}\n`;
    return card;
  }
}

// ============================================================
// Observer: PolicyEnforcer
// ============================================================
class PolicyObserver {
  onPolicyChanged(policyName) { throw new Error('Not implemented'); }
}

class ModelReevaluator extends PolicyObserver {
  onPolicyChanged(policyName) {
    console.log(`[Reevaluator] Policy "${policyName}" changed. Re-evaluating all models...`);
    const registry = new ModelRegistry();
    for (const model of registry.getAll()) console.log(`  Re-evaluating ${model.id}`);
  }
}

class AuditNotifier extends PolicyObserver {
  onPolicyChanged(policyName) {
    new AuditLogger().log({ entryId: `policy_${Date.now()}`, modelId: '', inputHash: '', outputHash: '', decisionContext: `Policy changed: ${policyName}`, userId: 'governance_system', createdAt: new Date(), riskClassification: 'info' });
  }
}

class PolicyEnforcer {
  constructor() { this.policies = new Map(); this.observers = []; }
  addPolicy(name, description) { this.policies.set(name, description); this._notify(name); }
  subscribe(obs) { this.observers.push(obs); }
  _notify(name) { for (const obs of this.observers) obs.onPolicyChanged(name); }
}

// ============================================================
// Command: Audit operations
// ============================================================
class AuditCommand {
  execute() { throw new Error('Not implemented'); }
}

class LogDecisionCommand extends AuditCommand {
  constructor(modelId, context, risk) { super(); this.modelId = modelId; this.context = context; this.risk = risk; }
  execute() {
    new AuditLogger().log({ entryId: `cmd_${Date.now()}`, modelId: this.modelId, inputHash: '', outputHash: '', decisionContext: this.context, userId: 'governance_system', createdAt: new Date(), riskClassification: this.risk });
  }
}

class GenerateReportCommand extends AuditCommand {
  constructor(framework) { super(); this.framework = framework; }
  execute() { console.log(new AuditLogger().generateReport(this.framework)); }
}

class FlagViolationCommand extends AuditCommand {
  constructor(modelId, violation) { super(); this.modelId = modelId; this.violation = violation; }
  execute() {
    console.log(`[VIOLATION] ${this.modelId}: ${this.violation}`);
    new AuditLogger().log({ entryId: `violation_${Date.now()}`, modelId: this.modelId, inputHash: '', outputHash: '', decisionContext: `VIOLATION: ${this.violation}`, userId: 'governance_system', createdAt: new Date(), riskClassification: 'critical' });
  }
}

// ============================================================
// Decorator: ComplianceTrackerDecorator
// ============================================================
class MLPipelineStep {
  execute(input) { throw new Error('Not implemented'); }
  get stepName() { throw new Error('Not implemented'); }
}

class ComplianceTrackerDecorator extends MLPipelineStep {
  constructor(wrapped, explainers) { super(); this.wrapped = wrapped; this.explainers = explainers; this.counter = 0; }
  execute(input) {
    const start = Date.now();
    const output = this.wrapped.execute(input);
    const ms = Date.now() - start;
    new AuditLogger().log({ entryId: `step_${++this.counter}`, modelId: this.wrapped.stepName, inputHash: `${input.length}`, outputHash: `${output.length}`, decisionContext: `Step: ${this.wrapped.stepName} (${ms}ms)`, userId: 'pipeline', createdAt: new Date(), riskClassification: 'info' });
    console.log(`[ComplianceTracker] ${this.wrapped.stepName} in ${ms}ms`);
    return output;
  }
  get stepName() { return `${this.wrapped.stepName}_tracked`; }
}

class InferenceStep extends MLPipelineStep {
  constructor(name) { super(); this.name = name; }
  execute(input) { return `Inference result for: ${input}`; }
  get stepName() { return this.name; }
}

// ============================================================
// Demo
// ============================================================
function main() {
  console.log('=== AI Compliance & Governance ===\n');

  const registry = new ModelRegistry();
  registry.registerModel({ id: 'model_001', name: 'Credit Scoring v3', version: '3.0.0', riskClassification: 'unclassified', metadata: { use_case: 'employment', parameters: '50000000' }, versions: [], registeredAt: null });
  registry.registerModel({ id: 'model_002', name: 'Chatbot v2', version: '2.1.0', riskClassification: 'unclassified', metadata: { use_case: 'customer_service', parameters: '1000000' }, versions: [], registeredAt: null });
  registry.addVersion('model_001', { versionId: 'v3.0.0', modelId: 'model_001', performanceMetrics: { accuracy: 0.94 }, createdAt: new Date(), status: 'active' });

  const consent = new ConsentManager();
  consent.grantConsent({ consentId: 'c1', dataSubjectId: 'subject_1', purpose: 'model_evaluation', grantedAt: new Date(), expiresAt: new Date(Date.now() + 365 * 86400000), revoked: false, scope: { evaluation: true } });
  consent.grantConsent({ consentId: 'c2', dataSubjectId: 'subject_2', purpose: 'model_evaluation', grantedAt: new Date(), expiresAt: new Date(Date.now() + 365 * 86400000), revoked: false, scope: { evaluation: true } });

  const evalData = [];
  const genders = ['male', 'female'], races = ['white', 'black', 'asian', 'hispanic'], ages = ['18-30', '31-50', '51+'];
  for (let i = 0; i < 100; i++) {
    evalData.push({ value: Math.random(), attributes: { gender: genders[Math.floor(Math.random() * 2)], race: races[Math.floor(Math.random() * 4)], age_group: ages[Math.floor(Math.random() * 3)], subject_id: `subject_${Math.floor(Math.random() * 5 + 1)}` } });
  }

  const sampleInput = { income: 75000, age: 35, credit_history: 720, employment_years: 8, debt_ratio: 0.3 };

  console.log('--- Test 1: Compliance Pipeline ---');
  const pipeline = new CompliancePipeline();
  const report = pipeline.execute(registry.getModel('model_001'), evalData, sampleInput, { complianceFramework: 'EU AI Act', biasDetectors: ['demographic_parity', 'equal_opportunity', 'disparate_impact'], explainers: ['shap', 'lime', 'counterfactual'], generateModelCard: true });
  console.log(report.modelCardContent);

  console.log('--- Test 2: Risk Classification Chain ---');
  const ruleBased = new RulesBasedClassifier();
  ruleBased.setNext(new MLBasedClassifier()).setNext(new HumanReviewClassifier());
  const risk = ruleBased.classify(registry.getModel('model_002'));
  console.log(`Risk: ${risk.classification}\n`);

  console.log('--- Test 3: Policy Enforcement ---');
  const enforcer = new PolicyEnforcer();
  enforcer.subscribe(new ModelReevaluator());
  enforcer.subscribe(new AuditNotifier());
  enforcer.addPolicy('bias_threshold_policy', 'Max disparity: 0.1');

  console.log('\n--- Test 4: Audit Commands ---');
  new LogDecisionCommand('model_001', 'Deployment approved', 'high').execute();
  new GenerateReportCommand('EU AI Act').execute();
  new FlagViolationCommand('model_001', 'Bias threshold exceeded').execute();

  console.log('\n--- Test 5: Compliance Decorator ---');
  const inference = new ComplianceTrackerDecorator(new InferenceStep('credit_scoring'), [new SHAPExplainer(), new LIMEExplainer()]);
  inference.execute('Applicant: income=75000');

  console.log('\n=== Demo complete ===');
}

main();
```

### TypeScript Implementation

```typescript
// ============================================================
// ai-governance.ts — TypeScript AI Compliance & Governance Platform
// ============================================================

interface BiasResult {
  detectorName: string;
  groupMetrics: Record<string, number>;
  disparity: number;
  biasDetected: boolean;
  details: string;
}

interface Explanation {
  explainerName: string;
  featureAttributions: Record<string, number>;
  counterfactuals: Record<string, string>;
  details: string;
}

interface RiskResult {
  classification: string;
  confidence: number;
  reason: string;
  requiresHumanReview: boolean;
}

interface ConsentRecord {
  consentId: string;
  dataSubjectId: string;
  purpose: string;
  grantedAt: Date;
  expiresAt: Date;
  revoked: boolean;
  scope: Record<string, boolean>;
}

interface AuditEntry {
  entryId: string;
  modelId: string;
  inputHash: string;
  outputHash: string;
  decisionContext: string;
  userId: string;
  createdAt: Date;
  riskClassification: string;
}

interface ModelRecord {
  id: string;
  name: string;
  version: string;
  riskClassification: string;
  parentModel?: ModelRecord;
  versions: ModelVersion[];
  metadata: Record<string, string>;
  registeredAt: Date;
}

interface ModelVersion {
  versionId: string;
  modelId: string;
  performanceMetrics: Record<string, number>;
  createdAt: Date;
  status: string;
}

interface DataPoint {
  value: number;
  attributes: Record<string, string>;
}

interface ComplianceReport {
  modelId: string;
  framework: string;
  generatedAt: Date;
  biasResults: BiasResult[];
  explanations: Explanation[];
  riskResult: RiskResult | null;
  modelCardContent: string;
  reportSummary: string;
  passed: boolean;
}

// ============================================================
// Singleton: ModelRegistry
// ============================================================
class ModelRegistry {
  private static _instance: ModelRegistry;
  private models: Map<string, ModelRecord> = new Map();

  private constructor() {}

  static getInstance(): ModelRegistry {
    if (!ModelRegistry._instance) ModelRegistry._instance = new ModelRegistry();
    return ModelRegistry._instance;
  }

  registerModel(record: ModelRecord): void {
    record.registeredAt = new Date();
    this.models.set(record.id, record);
  }

  getModel(id: string): ModelRecord | undefined { return this.models.get(id); }
  getAll(): ModelRecord[] { return [...this.models.values()]; }

  getLineage(id: string): ModelRecord[] {
    const lineage: ModelRecord[] = [];
    let current = this.models.get(id);
    while (current) { lineage.push(current); current = current.parentModel!; }
    return lineage;
  }

  addVersion(modelId: string, version: ModelVersion): void {
    const model = this.models.get(modelId);
    if (model) { model.versions.push(version); model.version = version.versionId; }
  }
}

// ============================================================
// Singleton: ConsentManager
// ============================================================
class ConsentManager {
  private static _instance: ConsentManager;
  private records: Map<string, ConsentRecord> = new Map();

  private constructor() {}

  static getInstance(): ConsentManager {
    if (!ConsentManager._instance) ConsentManager._instance = new ConsentManager();
    return ConsentManager._instance;
  }

  grantConsent(record: ConsentRecord): void { this.records.set(record.consentId, record); }
  revokeConsent(id: string): void { const r = this.records.get(id); if (r) r.revoked = true; }

  checkConsent(dataSubjectId: string, purpose: string): boolean {
    for (const r of this.records.values()) {
      if (r.dataSubjectId === dataSubjectId && r.purpose === purpose && !r.revoked && r.expiresAt > new Date()) return true;
    }
    return false;
  }
}

// ============================================================
// Singleton: AuditLogger
// ============================================================
class AuditLogger {
  private static _instance: AuditLogger;
  private entries: AuditEntry[] = [];

  private constructor() {}

  static getInstance(): AuditLogger {
    if (!AuditLogger._instance) AuditLogger._instance = new AuditLogger();
    return AuditLogger._instance;
  }

  log(entry: AuditEntry): void { this.entries.push(entry); }

  query(opts?: { modelId?: string; userId?: string; limit?: number }): AuditEntry[] {
    let results = this.entries;
    if (opts?.modelId) results = results.filter(e => e.modelId === opts.modelId);
    if (opts?.userId) results = results.filter(e => e.userId === opts.userId);
    return results.slice(0, opts?.limit ?? 100);
  }

  generateReport(framework: string): string {
    const riskCounts: Record<string, number> = {};
    for (const e of this.entries) riskCounts[e.riskClassification] = (riskCounts[e.riskClassification] || 0) + 1;
    return `=== ${framework} Report ===\nTotal: ${this.entries.length}\nRisks: ${JSON.stringify(riskCounts)}`;
  }
}

// ============================================================
// Strategy: BiasDetector
// ============================================================
abstract class BiasDetector {
  abstract get name(): string;
  abstract detect(data: DataPoint[], groups: string[]): BiasResult;
}

class DemographicParityDetector extends BiasDetector {
  get name(): string { return 'demographic_parity'; }

  detect(data: DataPoint[], groups: string[]): BiasResult {
    const groupValues: Record<string, number[]> = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val) {
          if (!groupValues[val]) groupValues[val] = [];
          groupValues[val].push(dp.value);
        }
      }
    }
    const metrics: Record<string, number> = {};
    let maxRate = 0, minRate = 1;
    for (const [g, vals] of Object.entries(groupValues)) {
      const rate = vals.filter(v => v > 0.5).length / vals.length;
      metrics[g] = rate;
      maxRate = Math.max(maxRate, rate);
      minRate = Math.min(minRate, rate);
    }
    const disparity = maxRate - minRate;
    return { detectorName: this.name, groupMetrics: metrics, disparity, biasDetected: disparity > 0.1, details: `Disparity: ${disparity.toFixed(3)}` };
  }
}

class EqualOpportunityDetector extends BiasDetector {
  get name(): string { return 'equal_opportunity'; }

  detect(data: DataPoint[], groups: string[]): BiasResult {
    const gc: Record<string, { total: number; positive: number }> = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val) {
          if (!gc[val]) gc[val] = { total: 0, positive: 0 };
          gc[val].total++;
          if (dp.value > 0.5) gc[val].positive++;
        }
      }
    }
    const metrics: Record<string, number> = {};
    let maxTPR = 0, minTPR = 1;
    for (const [g, c] of Object.entries(gc)) {
      const tpr = c.total > 0 ? c.positive / c.total : 0;
      metrics[g] = tpr;
      maxTPR = Math.max(maxTPR, tpr);
      minTPR = Math.min(minTPR, tpr);
    }
    return { detectorName: this.name, groupMetrics: metrics, disparity: maxTPR - minTPR, biasDetected: maxTPR - minTPR > 0.1, details: 'Equal opportunity analyzed' };
  }
}

class DisparateImpactDetector extends BiasDetector {
  get name(): string { return 'disparate_impact'; }

  detect(data: DataPoint[], groups: string[]): BiasResult {
    const gv: Record<string, number[]> = {};
    for (const dp of data) {
      for (const group of groups) {
        const val = dp.attributes[group];
        if (val) {
          if (!gv[val]) gv[val] = [];
          gv[val].push(dp.value);
        }
      }
    }
    const entries = Object.entries(gv);
    if (entries.length < 2) return { detectorName: this.name, groupMetrics: {}, disparity: 0, biasDetected: false, details: 'Insufficient' };
    const refMean = entries[0][1].reduce((a, b) => a + b, 0) / entries[0][1].length;
    const metrics: Record<string, number> = {};
    let maxRatio = 0;
    for (const [g, vals] of entries) {
      const mean = vals.reduce((a, b) => a + b, 0) / vals.length;
      metrics[g] = refMean > 0 ? mean / refMean : 1;
      if (g !== entries[0][0]) maxRatio = Math.max(maxRatio, Math.abs(1 - metrics[g]));
    }
    return { detectorName: this.name, groupMetrics: metrics, disparity: maxRatio, biasDetected: maxRatio > 0.2, details: `Ratio: ${maxRatio.toFixed(3)}` };
  }
}

// ============================================================
// Strategy: Explainer
// ============================================================
abstract class Explainer {
  abstract get name(): string;
  abstract explain(modelId: string, input: Record<string, number>): Explanation;
}

class SHAPExplainer extends Explainer {
  get name(): string { return 'shap'; }

  explain(modelId: string, input: Record<string, number>): Explanation {
    const attributions: Record<string, number> = {};
    let total = 0;
    for (const [f, v] of Object.entries(input)) { const sv = v * (0.2 + Math.random() * 0.3); attributions[f] = sv; total += Math.abs(sv); }
    if (total > 0) for (const f of Object.keys(attributions)) attributions[f] /= total;
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals: {}, details: 'SHAP values computed' };
  }
}

class LIMEExplainer extends Explainer {
  get name(): string { return 'lime'; }
  explain(modelId: string, input: Record<string, number>): Explanation {
    const attributions: Record<string, number> = {};
    for (const f of Object.keys(input)) attributions[f] = Math.random();
    const total = Object.values(attributions).reduce((a, b) => a + b, 0);
    if (total > 0) for (const f of Object.keys(attributions)) attributions[f] /= total;
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals: {}, details: 'LIME local surrogate' };
  }
}

class CounterfactualExplainer extends Explainer {
  get name(): string { return 'counterfactual'; }
  explain(modelId: string, input: Record<string, number>): Explanation {
    const attributions: Record<string, number> = {};
    const counterfactuals: Record<string, string> = {};
    const n = Object.keys(input).length;
    for (const [f, v] of Object.entries(input)) {
      attributions[f] = 1 / n;
      counterfactuals[f] = `If ${f} were ${v > 0.5 ? (v - 0.3).toFixed(1) : (v + 0.3).toFixed(1)} instead of ${v}`;
    }
    return { explainerName: this.name, featureAttributions: attributions, counterfactuals, details: 'Counterfactuals generated' };
  }
}

// ============================================================
// Chain of Responsibility: RiskClassificationChain
// ============================================================
abstract class RiskClassificationHandler {
  protected next: RiskClassificationHandler | null = null;

  setNext(handler: RiskClassificationHandler): RiskClassificationHandler { this.next = handler; return handler; }

  classify(model: ModelRecord): RiskResult {
    const result = this.process(model);
    if (result.requiresHumanReview && this.next) return this.next.classify(model);
    return result;
  }

  protected abstract process(model: ModelRecord): RiskResult;
}

class RulesBasedClassifier extends RiskClassificationHandler {
  protected process(model: ModelRecord): RiskResult {
    const useCase = model.metadata['use_case'] || '';
    if (['healthcare', 'criminal_justice'].includes(useCase)) return { classification: 'high', confidence: 0.8, reason: `High: ${useCase}`, requiresHumanReview: true };
    if (['employment', 'education'].includes(useCase)) return { classification: 'high', confidence: 0.7, reason: `High: ${useCase}`, requiresHumanReview: true };
    if (['customer_service', 'content_moderation'].includes(useCase)) return { classification: 'limited', confidence: 0.6, reason: `Limited: ${useCase}`, requiresHumanReview: false };
    return { classification: 'minimal', confidence: 0.8, reason: 'Low risk use case', requiresHumanReview: false };
  }
}

class MLBasedClassifier extends RiskClassificationHandler {
  protected process(model: ModelRecord): RiskResult {
    let score = model.versions.length * 0.02;
    const params = parseInt(model.metadata['parameters'] || '0');
    if (params > 1e9) score += 0.3; else if (params > 1e8) score += 0.2; else if (params > 1e6) score += 0.1;
    return {
      classification: score > 0.5 ? 'high' : score > 0.2 ? 'limited' : 'minimal',
      confidence: 0.6,
      reason: `Score: ${score.toFixed(2)}`,
      requiresHumanReview: score > 0.7
    };
  }
}

class HumanReviewClassifier extends RiskClassificationHandler {
  protected process(model: ModelRecord): RiskResult {
    return { classification: 'pending_review', confidence: 0, reason: 'Awaiting human review', requiresHumanReview: false };
  }
}

// ============================================================
// Template Method: CompliancePipeline
// ============================================================
abstract class EvalCompliancePipeline {
  execute(model: ModelRecord, evalData: DataPoint[], sampleInput: Record<string, number>, config: {
    biasDetectors: string[]; explainers: string[]; complianceFramework: string; generateModelCard: boolean;
  }): ComplianceReport {
    const report: ComplianceReport = {
      modelId: model.id, framework: config.complianceFramework, generatedAt: new Date(),
      biasResults: [], explanations: [], riskResult: null, modelCardContent: '', reportSummary: '', passed: false
    };
    if (!this.ingest(model, evalData)) { report.reportSummary = 'Ingestion failed'; return report; }
    if (!this.validate(model, evalData)) { report.reportSummary = 'Validation failed'; return report; }
    for (const name of config.explainers) { const e = this.explain(model, sampleInput, name); if (e) report.explanations.push(e); }
    for (const name of config.biasDetectors) { const b = this.detectBias(evalData, name); if (b) report.biasResults.push(b); }
    report.riskResult = this.classifyRisk(model);
    if (config.generateModelCard) report.modelCardContent = this.generateModelCard(model, report);
    report.passed = true;
    report.reportSummary = `Complete. Risk: ${report.riskResult.classification}`;
    AuditLogger.getInstance().log({ entryId: `audit_${Date.now()}`, modelId: model.id, inputHash: '', outputHash: '', decisionContext: `Compliance: ${config.complianceFramework}`, userId: 'governance', createdAt: new Date(), riskClassification: report.riskResult.classification });
    return report;
  }

  protected ingest(model: ModelRecord, data: DataPoint[]): boolean { return true; }
  protected validate(model: ModelRecord, data: DataPoint[]): boolean { return true; }
  protected abstract explain(model: ModelRecord, input: Record<string, number>, name: string): Explanation | null;
  protected abstract detectBias(data: DataPoint[], name: string): BiasResult | null;
  protected abstract classifyRisk(model: ModelRecord): RiskResult;
  protected abstract generateModelCard(model: ModelRecord, report: ComplianceReport): string;
}

class ConcreteCompliancePipeline extends EvalCompliancePipeline {
  protected explain(model: ModelRecord, input: Record<string, number>, name: string): Explanation | null {
    const map: Record<string, new () => Explainer> = { shap: SHAPExplainer, lime: LIMEExplainer, counterfactual: CounterfactualExplainer };
    const Cls = map[name];
    return Cls ? new Cls().explain(model.id, input) : null;
  }

  protected detectBias(data: DataPoint[], name: string): BiasResult | null {
    const map: Record<string, new () => BiasDetector> = { demographic_parity: DemographicParityDetector, equal_opportunity: EqualOpportunityDetector, disparate_impact: DisparateImpactDetector };
    const Cls = map[name];
    return Cls ? new Cls().detect(data, ['gender', 'race', 'age_group']) : null;
  }

  protected classifyRisk(model: ModelRecord): RiskResult {
    const chain = new RulesBasedClassifier();
    chain.setNext(new MLBasedClassifier()).setNext(new HumanReviewClassifier());
    return chain.classify(model);
  }

  protected generateModelCard(model: ModelRecord, report: ComplianceReport): string {
    let card = `# Model Card: ${model.name}\n- ID: ${model.id}\n- Risk: ${report.riskResult?.classification}\n\n## Bias\n`;
    for (const b of report.biasResults) card += `- ${b.detectorName}: bias=${b.biasDetected} disparity=${b.disparity.toFixed(3)}\n`;
    return card;
  }
}

// ============================================================
// Observer
// ============================================================
abstract class PolicyObserver {
  abstract onPolicyChanged(policyName: string): void;
}

class ModelReevaluator extends PolicyObserver {
  onPolicyChanged(policyName: string): void {
    console.log(`[Reevaluator] "${policyName}" changed. Re-evaluating models...`);
    for (const m of ModelRegistry.getInstance().getAll()) console.log(`  ${m.id}`);
  }
}

class PolicyEnforcer {
  private observers: PolicyObserver[] = [];
  addPolicy(name: string, desc: string): void { this.notify(name); }
  subscribe(obs: PolicyObserver): void { this.observers.push(obs); }
  private notify(name: string): void { for (const obs of this.observers) obs.onPolicyChanged(name); }
}

// ============================================================
abstract class AuditCommand {
  abstract execute(): void;
  abstract description(): string;
}

class LogDecisionCommand extends AuditCommand {
  constructor(private modelId: string, private context: string, private risk: string) { super(); }
  execute(): void {
    AuditLogger.getInstance().log({ entryId: `cmd_${Date.now()}`, modelId: this.modelId, inputHash: '', outputHash: '', decisionContext: this.context, userId: 'governance', createdAt: new Date(), riskClassification: this.risk });
  }
  description(): string { return `Log decision for ${this.modelId}`; }
}

class GenerateReportCommand extends AuditCommand {
  constructor(private framework: string) { super(); }
  execute(): void { console.log(AuditLogger.getInstance().generateReport(this.framework)); }
  description(): string { return `Generate ${this.framework} report`; }
}

class FlagViolationCommand extends AuditCommand {
  constructor(private modelId: string, private violation: string) { super(); }
  execute(): void {
    console.log(`[VIOLATION] ${this.modelId}: ${this.violation}`);
    AuditLogger.getInstance().log({ entryId: `violation_${Date.now()}`, modelId: this.modelId, inputHash: '', outputHash: '', decisionContext: `VIOLATION: ${this.violation}`, userId: 'governance', createdAt: new Date(), riskClassification: 'critical' });
  }
  description(): string { return `Flag ${this.modelId}`; }
}

// ============================================================
// Demo
// ============================================================
function main(): void {
  console.log('=== AI Governance ===\n');

  const registry = ModelRegistry.getInstance();
  registry.registerModel({ id: 'model_001', name: 'Credit Scoring v3', version: '3.0.0', riskClassification: 'unclassified', versions: [], metadata: { use_case: 'employment', parameters: '50000000' }, registeredAt: new Date() });

  const consent = ConsentManager.getInstance();
  consent.grantConsent({ consentId: 'c1', dataSubjectId: 'subject_1', purpose: 'model_evaluation', grantedAt: new Date(), expiresAt: new Date(Date.now() + 365 * 86400000), revoked: false, scope: { evaluation: true } });

  const pipeline = new ConcreteCompliancePipeline();
  const report = pipeline.execute(registry.getModel('model_001')!, [], {}, { biasDetectors: ['demographic_parity', 'disparate_impact'], explainers: ['shap', 'counterfactual'], complianceFramework: 'EU AI Act', generateModelCard: true });
  console.log(report.modelCardContent);

  const enforcer = new PolicyEnforcer();
  enforcer.subscribe(new ModelReevaluator());
  enforcer.addPolicy('bias_threshold', 'Max 0.1');

  console.log('\n--- Audit Commands ---');
  new LogDecisionCommand('model_001', 'Approved', 'high').execute();
  new FlagViolationCommand('model_001', 'Bias').execute();

  console.log('\n=== Demo complete ===');
}

main();
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User as Governance UI
    participant CP as CompliancePipeline
    participant BD as BiasDetector
    participant EX as Explainer
    participant RC as RiskClassifier
    participant AL as AuditLogger
    participant PE as PolicyEnforcer
    participant MR as ModelRegistry

    User->>CP: execute(model, data, config)
    CP->>CP: ingest(model, data)
    CP->>CP: validate(model, data)

    par Bias Detection
        CP->>BD: detect(data, groups)
        BD-->>CP: BiasResult{disparity, biasDetected}
    and Explainability
        CP->>EX: explain(model, input)
        EX-->>CP: Explanation{featureAttributions}
    and Risk Classification
        CP->>RC: classify(model)
        RC->>RC: Rules-based check
        RC->>RC: ML-based scoring
        alt high confidence
            RC-->>CP: RiskResult{classification}
        else requires review
            RC->>HumanReview: classify(model)
            HumanReview-->>RC: RiskResult{pending_review}
            RC-->>CP: RiskResult
        end
    end

    CP->>CP: generateModelCard(model, report)
    CP->>AL: log(audit_entry)
    CP-->>User: ComplianceReport

    Note over PE,MR: Policy Change Notification

    PE->>PE: addPolicy("bias_threshold")
    PE->>MR: notify observers
    MR->>MR: re-evaluate all models
    MR->>AL: log policy change
```

---

## Extensibility

| Extension Point | Mechanism | Example |
|---|---|---|
| New bias detector | Implement `BiasDetector` interface | `IntersectionalBiasDetector`, `PrevalenceDifferencDetector` |
| New explainer | Implement `Explainer` interface | `IntegratedGradientsExplainer`, `AnchorsExplainer`, `GradCAMExplainer` |
| New risk classifier | Add handler to `RiskClassificationChain` | `RegulatoryFrameworkClassifier` for specific regulations |
| New compliance framework | Extend `CompliancePipeline` | Override `validate/generateReport` for SOC 2, GDPR, HIPAA |
| New audit command | Implement `AuditCommand` | `ExportAuditTrailCommand`, `DataSubjectAccessRequestCommand` |
| New policy observer | Implement `PolicyObserver` | `ComplianceAlertObserver`, `DashboardUpdater` |
| Custom model card format | Override `generateModelCard` | JSON, PDF, HTML output formats |
| Retention enforcement | Scheduled task via commands | `PurgeOldModelVersionsCommand` using `AuditCommand` |
