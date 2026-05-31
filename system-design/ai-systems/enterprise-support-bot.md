# Enterprise Support Bot — System Design

---

## Section 1: Problem Statement

Enterprises receive thousands of support tickets daily across knowledge bases, wikis, Slack archives, and CRM systems. Human agents spend 60% of their time answering repetitive questions while complex issues languish. A modern support system must ingest heterogeneous knowledge sources, answer users conversationally via RAG (Retrieval-Augmented Generation), escalate intelligently when confidence is low, monitor sentiment in real time, track SLA compliance, and learn from feedback. The system must handle multi-step conversations, maintain per-session state, and integrate with ticketing infrastructure without requiring agents to toggle between tools.

---

## Section 2: Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| F1 | Ingest and index knowledge from multiple sources: knowledge base articles, past tickets, wikis, Slack history |
| F2 | Answer user queries conversationally using RAG with multi-source retrieval fusion |
| F3 | Escalate unresolved issues through a chain: bot → L1 agent → L2 agent → engineering |
| F4 | Detect user sentiment (frustrated, neutral, satisfied) from message text |
| F5 | Suggest response drafts to human agents during escalation |
| F6 | Maintain conversation memory across turns (per-session state) |
| F7 | Track SLA per ticket (time to first response, time to resolution) |
| F8 | Provide analytics dashboard data (ticket volume, resolution rate, sentiment trends) |
| F9 | Feedback loop: user ratings and resolution outcomes improve retrieval and generation |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| N1 | Answer latency < 2s for bot-handled queries |
| N2 | Knowledge index refresh within 5 minutes of source update |
| N3 | Escalation chain is configurable without modifying core logic |
| N4 | Ticket state machine enforces valid transitions |
| N5 | SLA watchers fire asynchronously without blocking the request path |
| N6 | Knowledge base proxy caches popular articles to reduce retrieval cost |

---

## Section 3: Core Entities / Domain Model

```
Ticket
  ├── id: string
  ├── userId: string
  ├── subject: string
  ├── description: string
  ├── state: TicketState (OPEN, IN_PROGRESS, ESCALATED, RESOLVED, CLOSED, REOPENED)
  ├── priority: enum (LOW, MEDIUM, HIGH, CRITICAL)
  ├── assignedTo: string | null
  ├── escalationLevel: int
  ├── createdAt: DateTime
  ├── slaDeadline: DateTime
  └── messages: Message[]

Message
  ├── id: string
  ├── ticketId: string
  ├── author: string (user | bot | agent)
  ├── content: string
  ├── sentiment: float (-1 to 1)
  └── timestamp: DateTime

KnowledgeArticle
  ├── id: string
  ├── title: string
  ├── body: string
  ├── source: string (KB | WIKI | TICKET | SLACK)
  ├── embedding: vector<float>
  └── popularity: int

EscalationRule
  ├── level: int
  ├── condition: (confidence < threshold) OR (sentiment < threshold)
  └── targetRole: string (L1 | L2 | ENGINEERING)

SessionState
  ├── sessionId: string
  ├── userId: string
  ├── conversationHistory: Message[]
  ├── context: map<string, string>
  └── ticketId: string | null
```

---

## Section 4: Class Diagram

```mermaid
classDiagram
    class SupportBot {
        +handle(message) Response
        +createTicket(userId, subject) Ticket
        +escalateIfNeeded(ticket)
    }

    class SupportPipeline {
        +process(message, session) Response
        #classifyIntent(message) Intent
        #retrieveKnowledge(intent, session) List~KnowledgeArticle~
        #generateResponse(context, articles) Response
        #validateResponse(response) bool
        #sendResponse(response)
    }

    class RetrievalStrategy {
        <<interface>>
        +retrieve(query, topK) List~KnowledgeArticle~
    }

    class KGRetrieval {
        +retrieve(query, topK) List~KnowledgeArticle~
    }

    class VectorRetrieval {
        +retrieve(query, topK) List~KnowledgeArticle~
    }

    class HybridRetrieval {
        -strategies: List~RetrievalStrategy~
        +retrieve(query, topK) List~KnowledgeArticle~
    }

    class MultiSourceFusion {
        +retrieve(query, topK) List~KnowledgeArticle~
    }

    class EscalationHandler {
        <<interface>>
        +handle(ticket) bool
        +setNext(handler)
    }

    class BotHandler {
        +handle(ticket) bool
    }

    class Level1Handler {
        +handle(ticket) bool
    }

    class Level2Handler {
        +handle(ticket) bool
    }

    class EngineeringHandler {
        +handle(ticket) bool
    }

    class TicketState {
        <<enumeration>>
        OPEN
        IN_PROGRESS
        ESCALATED
        RESOLVED
        CLOSED
        REOPENED
    }

    class TicketStateMachine {
        -state: TicketState
        +transition(newState)
        -isValidTransition(from, to) bool
    }

    class TicketOperation {
        <<interface>>
        +execute(ticket)
    }

    class CreateTicketOp {
        +execute(ticket)
    }

    class EscalateTicketOp {
        +execute(ticket)
    }

    class ResolveTicketOp {
        +execute(ticket)
    }

    class ReopenTicketOp {
        +execute(ticket)
    }

    class SLAWatcher {
        +onTicketCreated(ticket)
        +checkSLA(ticket) bool
    }

    class SentimentMonitor {
        +onMessageReceived(message)
        +getTicketSentiment(ticketId) float
    }

    class AnalyticsTracker {
        +onTicketCreated(ticket)
        +onTicketResolved(ticket)
        +onEscalation(ticket)
        +getMetrics() AnalyticsReport
    }

    class KnowledgeBaseProxy {
        -cache: LRUCache
        +getArticle(id) KnowledgeArticle
        +search(query) List~KnowledgeArticle~
    }

    class KnowledgeIndex {
        +indexArticle(article)
        +search(query, topK) List~KnowledgeArticle~
        +refresh()
    }

    class TicketManager {
        +createTicket(userId, subject) Ticket
        +getTicket(id) Ticket
        +updateState(ticketId, state)
        +getTicketsByUser(userId) List~Ticket~
    }

    SupportBot --> SupportPipeline
    SupportBot --> EscalationHandler
    SupportPipeline --> RetrievalStrategy
    RetrievalStrategy <|.. KGRetrieval
    RetrievalStrategy <|.. VectorRetrieval
    RetrievalStrategy <|.. HybridRetrieval
    RetrievalStrategy <|.. MultiSourceFusion
    EscalationHandler <|.. BotHandler
    EscalationHandler <|.. Level1Handler
    EscalationHandler <|.. Level2Handler
    EscalationHandler <|.. EngineeringHandler
    BotHandler --> Level1Handler
    Level1Handler --> Level2Handler
    Level2Handler --> EngineeringHandler
    TicketStateMachine --> TicketState
    TicketOperation <|.. CreateTicketOp
    TicketOperation <|.. EscalateTicketOp
    TicketOperation <|.. ResolveTicketOp
    TicketOperation <|.. ReopenTicketOp
    SupportBot --> TicketStateMachine
    SupportBot --> TicketOperation
    SLAWatcher ..> SupportBot : observes
    SentimentMonitor ..> SupportBot : observes
    AnalyticsTracker ..> SupportBot : observes
    KnowledgeBaseProxy --> KnowledgeIndex
    SupportBot --> TicketManager
    TicketManager --> TicketStateMachine
```

---

## Section 5: Design Patterns Used

| Pattern | Participants | Usage |
|---------|-------------|-------|
| **Strategy** | RetrievalStrategy (interface), KGRetrieval, VectorRetrieval, HybridRetrieval, MultiSourceFusion | Interchangeable retrieval backends; Hybrid fuses multiple strategies |
| **Chain of Responsibility** | EscalationHandler, BotHandler, Level1Handler, Level2Handler, EngineeringHandler | Ticket escalates through handler chain until resolved |
| **Template Method** | SupportPipeline | Fixed skeleton: classify → retrieve → generate → validate → respond |
| **Observer** | SLAWatcher, SentimentMonitor, AnalyticsTracker | Async observers react to ticket and message events |
| **State** | TicketStateMachine, TicketState enum | Validated state transitions for ticket lifecycle |
| **Command** | TicketOperation, CreateTicketOp, EscalateTicketOp, ResolveTicketOp, ReopenTicketOp | Encapsulated ticket operations with undo potential |
| **Proxy** | KnowledgeBaseProxy | Caches popular articles, defers to KnowledgeIndex on miss |
| **Facade** | SupportBot | Unified entry point: handle(message), createTicket(), escalateIfNeeded() |
| **Singleton** | KnowledgeIndex, TicketManager | Single shared instances for index and ticket DB |

---

## Section 6: Implementation

### C++ Implementation (C++17)

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <unordered_map>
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
#include <queue>
#include <ctime>

// ---------------------------------------------------------------------------
// Type Aliases & Enums
// ---------------------------------------------------------------------------
enum class TicketState { OPEN, IN_PROGRESS, ESCALATED, RESOLVED, CLOSED, REOPENED };
enum class Priority { LOW, MEDIUM, HIGH, CRITICAL };
enum class Intent { GREETING, ACCOUNT, BILLING, TECHNICAL, GENERAL, ESCALATE };

struct Message {
    std::string id;
    std::string ticketId;
    std::string author;
    std::string content;
    float sentiment;
    int64_t timestamp;
};

struct KnowledgeArticle {
    std::string id;
    std::string title;
    std::string body;
    std::string source;
    std::vector<float> embedding;
    int popularity;
};

struct Ticket {
    std::string id;
    std::string userId;
    std::string subject;
    std::string description;
    TicketState state;
    Priority priority;
    std::string assignedTo;
    int escalationLevel;
    int64_t createdAt;
    int64_t slaDeadline;
    std::vector<Message> messages;
};

struct SessionState {
    std::string sessionId;
    std::string userId;
    std::vector<Message> conversationHistory;
    std::map<std::string, std::string> context;
    std::string ticketId;
};

struct Response {
    std::string text;
    std::vector<std::string> suggestedArticles;
    bool needsEscalation;
    float confidence;
};

// ---------------------------------------------------------------------------
// KnowledgeIndex — Singleton
// ---------------------------------------------------------------------------
class KnowledgeIndex {
    std::unordered_map<std::string, KnowledgeArticle> articles_;
    std::vector<KnowledgeArticle> articleList_;
    mutable std::shared_mutex mtx_;

    KnowledgeIndex() = default;

public:
    static KnowledgeIndex& instance() {
        static KnowledgeIndex idx;
        return idx;
    }

    void indexArticle(const KnowledgeArticle& article) {
        std::unique_lock lock(mtx_);
        articles_[article.id] = article;
        articleList_.push_back(article);
    }

    std::optional<KnowledgeArticle> getArticle(const std::string& id) {
        std::shared_lock lock(mtx_);
        auto it = articles_.find(id);
        if (it == articles_.end()) return std::nullopt;
        return it->second;
    }

    std::vector<KnowledgeArticle> searchByText(const std::string& query, int topK = 5) {
        std::shared_lock lock(mtx_);
        std::vector<std::pair<float, KnowledgeArticle>> scored;
        for (const auto& article : articleList_) {
            float score = 0;
            if (article.title.find(query) != std::string::npos) score += 2.0f;
            if (article.body.find(query) != std::string::npos) score += 1.0f;
            score += article.popularity * 0.01f;
            scored.emplace_back(score, article);
        }
        std::sort(scored.begin(), scored.end(),
            [](auto& a, auto& b) { return a.first > b.first; });
        std::vector<KnowledgeArticle> result;
        for (int i = 0; i < topK && i < (int)scored.size(); ++i)
            result.push_back(scored[i].second);
        return result;
    }

    void refresh() {
        std::unique_lock lock(mtx_);
        // In production: re-index from source
    }
};

// ---------------------------------------------------------------------------
// TicketManager — Singleton
// ---------------------------------------------------------------------------
class TicketManager {
    std::unordered_map<std::string, Ticket> tickets_;
    mutable std::shared_mutex mtx_;
    int counter_ = 0;

    TicketManager() = default;

    bool isValidTransition(TicketState from, TicketState to) {
        static const std::map<TicketState, std::set<TicketState>> valid = {
            {TicketState::OPEN, {TicketState::IN_PROGRESS, TicketState::ESCALATED, TicketState::CLOSED}},
            {TicketState::IN_PROGRESS, {TicketState::ESCALATED, TicketState::RESOLVED, TicketState::CLOSED}},
            {TicketState::ESCALATED, {TicketState::IN_PROGRESS, TicketState::RESOLVED, TicketState::CLOSED}},
            {TicketState::RESOLVED, {TicketState::CLOSED, TicketState::REOPENED}},
            {TicketState::CLOSED, {TicketState::REOPENED}},
            {TicketState::REOPENED, {TicketState::IN_PROGRESS, TicketState::ESCALATED}}
        };
        auto it = valid.find(from);
        if (it == valid.end()) return false;
        return it->second.count(to) > 0;
    }

public:
    static TicketManager& instance() {
        static TicketManager mgr;
        return mgr;
    }

    Ticket createTicket(const std::string& userId, const std::string& subject,
                        Priority priority = Priority::MEDIUM) {
        std::unique_lock lock(mtx_);
        Ticket t;
        t.id = "TKT-" + std::to_string(++counter_);
        t.userId = userId;
        t.subject = subject;
        t.state = TicketState::OPEN;
        t.priority = priority;
        t.escalationLevel = 0;
        t.createdAt = std::chrono::system_clock::now().time_since_epoch().count();
        t.slaDeadline = t.createdAt + (priority == Priority::CRITICAL ? 3600 : 86400) * 1000000000LL;
        tickets_[t.id] = t;
        return t;
    }

    std::optional<Ticket> getTicket(const std::string& id) {
        std::shared_lock lock(mtx_);
        auto it = tickets_.find(id);
        if (it == tickets_.end()) return std::nullopt;
        return it->second;
    }

    bool updateState(const std::string& ticketId, TicketState newState) {
        std::unique_lock lock(mtx_);
        auto it = tickets_.find(ticketId);
        if (it == tickets_.end()) return false;
        if (!isValidTransition(it->second.state, newState)) return false;
        it->second.state = newState;
        return true;
    }

    void addMessage(const std::string& ticketId, const Message& msg) {
        std::unique_lock lock(mtx_);
        auto it = tickets_.find(ticketId);
        if (it != tickets_.end()) {
            it->second.messages.push_back(msg);
        }
    }

    std::vector<Ticket> getTicketsByUser(const std::string& userId) {
        std::shared_lock lock(mtx_);
        std::vector<Ticket> result;
        for (const auto& [id, t] : tickets_) {
            if (t.userId == userId) result.push_back(t);
        }
        return result;
    }
};

// ---------------------------------------------------------------------------
// RetrievalStrategy — Strategy pattern
// ---------------------------------------------------------------------------
class RetrievalStrategy {
public:
    virtual ~RetrievalStrategy() = default;
    virtual std::vector<KnowledgeArticle> retrieve(const std::string& query, int topK) = 0;
};

class VectorRetrieval : public RetrievalStrategy {
public:
    std::vector<KnowledgeArticle> retrieve(const std::string& query, int topK) override {
        return KnowledgeIndex::instance().searchByText(query, topK);
    }
};

class KGRetrieval : public RetrievalStrategy {
public:
    std::vector<KnowledgeArticle> retrieve(const std::string& query, int topK) override {
        auto results = KnowledgeIndex::instance().searchByText(query, topK);
        results.erase(std::remove_if(results.begin(), results.end(),
            [](const KnowledgeArticle& a) { return a.source != "KB" && a.source != "WIKI"; }),
            results.end());
        return results;
    }
};

class HybridRetrieval : public RetrievalStrategy {
    std::vector<std::unique_ptr<RetrievalStrategy>> strategies_;
    std::vector<float> weights_;
public:
    HybridRetrieval() {
        strategies_.push_back(std::make_unique<VectorRetrieval>());
        strategies_.push_back(std::make_unique<KGRetrieval>());
        weights_ = {0.7f, 0.3f};
    }

    std::vector<KnowledgeArticle> retrieve(const std::string& query, int topK) override {
        std::unordered_map<std::string, float> fused;
        std::unordered_map<std::string, KnowledgeArticle> articleMap;
        float totalW = 0;
        for (size_t i = 0; i < strategies_.size(); ++i) {
            auto results = strategies_[i]->retrieve(query, topK);
            for (const auto& a : results) {
                fused[a.id] += 1.0f * weights_[i];
                articleMap[a.id] = a;
            }
            totalW += weights_[i];
        }
        std::vector<std::pair<float, KnowledgeArticle>> scored;
        for (const auto& [id, score] : fused) {
            scored.emplace_back(score / totalW, articleMap[id]);
        }
        std::sort(scored.begin(), scored.end(),
            [](auto& a, auto& b) { return a.first > b.first; });
        std::vector<KnowledgeArticle> result;
        for (int i = 0; i < topK && i < (int)scored.size(); ++i)
            result.push_back(scored[i].second);
        return result;
    }
};

// ---------------------------------------------------------------------------
// KnowledgeBaseProxy — Proxy pattern
// ---------------------------------------------------------------------------
class KnowledgeBaseProxy {
    KnowledgeIndex& target_;
    std::unordered_map<std::string, KnowledgeArticle> cache_;
    std::list<std::string> accessOrder_;
    size_t maxSize_;

    void touch(const std::string& id) {
        auto it = std::find(accessOrder_.begin(), accessOrder_.end(), id);
        if (it != accessOrder_.end()) accessOrder_.erase(it);
        accessOrder_.push_front(id);
        if (cache_.size() > maxSize_) {
            auto evict = accessOrder_.back();
            accessOrder_.pop_back();
            cache_.erase(evict);
        }
    }

public:
    explicit KnowledgeBaseProxy(size_t maxSize = 100)
        : target_(KnowledgeIndex::instance()), maxSize_(maxSize) {}

    std::optional<KnowledgeArticle> getArticle(const std::string& id) {
        auto it = cache_.find(id);
        if (it != cache_.end()) {
            touch(id);
            return it->second;
        }
        auto article = target_.getArticle(id);
        if (article) {
            cache_[id] = *article;
            touch(id);
        }
        return article;
    }

    std::vector<KnowledgeArticle> search(const std::string& query, int topK = 5) {
        auto results = target_.searchByText(query, topK);
        for (auto& a : results) {
            if (cache_.find(a.id) == cache_.end() && cache_.size() < maxSize_) {
                cache_[a.id] = a;
                touch(a.id);
            }
        }
        return results;
    }
};

// ---------------------------------------------------------------------------
// EscalationHandler — Chain of Responsibility
// ---------------------------------------------------------------------------
class EscalationHandler {
protected:
    std::unique_ptr<EscalationHandler> next_;
public:
    virtual ~EscalationHandler() = default;
    void setNext(std::unique_ptr<EscalationHandler> next) { next_ = std::move(next); }
    virtual bool handle(Ticket& ticket) = 0;
};

class BotHandler : public EscalationHandler {
    float confidenceThreshold_;
public:
    explicit BotHandler(float threshold = 0.7f) : confidenceThreshold_(threshold) {}
    bool handle(Ticket& ticket) override {
        auto lastMsg = ticket.messages.empty() ? Message{} : ticket.messages.back();
        float confidence = 0.5f;
        auto results = KnowledgeIndex::instance().searchByText(lastMsg.content, 1);
        if (!results.empty()) {
            float overlap = 0;
            if (results[0].body.find(lastMsg.content.substr(0, 20)) != std::string::npos)
                overlap = 0.3f;
            confidence = std::min(1.0f, 0.5f + overlap);
        }
        if (confidence >= confidenceThreshold_) {
            std::cout << "[BotHandler] Resolved with confidence " << confidence << "\n";
            ticket.state = TicketState::RESOLVED;
            return true;
        }
        std::cout << "[BotHandler] Confidence " << confidence << " < threshold. Escalating.\n";
        ticket.state = TicketState::ESCALATED;
        ticket.escalationLevel = 1;
        if (next_) return next_->handle(ticket);
        return false;
    }
};

class Level1Handler : public EscalationHandler {
public:
    bool handle(Ticket& ticket) override {
        std::cout << "[L1Handler] Agent reviewing ticket " << ticket.id << "\n";
        if (ticket.priority != Priority::CRITICAL && ticket.messages.size() < 5) {
            ticket.state = TicketState::RESOLVED;
            std::cout << "[L1Handler] Resolved at L1.\n";
            return true;
        }
        std::cout << "[L1Handler] Escalating to L2.\n";
        ticket.escalationLevel = 2;
        if (next_) return next_->handle(ticket);
        return false;
    }
};

class Level2Handler : public EscalationHandler {
public:
    bool handle(Ticket& ticket) override {
        std::cout << "[L2Handler] Senior agent reviewing ticket " << ticket.id << "\n";
        if (ticket.priority != Priority::CRITICAL) {
            ticket.state = TicketState::RESOLVED;
            std::cout << "[L2Handler] Resolved at L2.\n";
            return true;
        }
        std::cout << "[L2Handler] Critical issue. Escalating to Engineering.\n";
        ticket.escalationLevel = 3;
        if (next_) return next_->handle(ticket);
        return false;
    }
};

class EngineeringHandler : public EscalationHandler {
public:
    bool handle(Ticket& ticket) override {
        std::cout << "[EngineeringHandler] Engineering team assigned to ticket " << ticket.id << "\n";
        ticket.state = TicketState::IN_PROGRESS;
        ticket.assignedTo = "eng-team";
        return true;
    }
};

// ---------------------------------------------------------------------------
// SupportPipeline — Template Method
// ---------------------------------------------------------------------------
class SupportPipeline {
protected:
    std::unique_ptr<RetrievalStrategy> retriever_;

    virtual Intent classifyIntent(const std::string& message) {
        std::string lower = message;
        std::transform(lower.begin(), lower.end(), lower.begin(), ::tolower);
        if (lower.find("hello") != std::string::npos || lower.find("hi") != std::string::npos)
            return Intent::GREETING;
        if (lower.find("account") != std::string::npos || lower.find("login") != std::string::npos)
            return Intent::ACCOUNT;
        if (lower.find("bill") != std::string::npos || lower.find("pay") != std::string::npos)
            return Intent::BILLING;
        if (lower.find("error") != std::string::npos || lower.find("bug") != std::string::npos ||
            lower.find("crash") != std::string::npos)
            return Intent::TECHNICAL;
        if (lower.find("agent") != std::string::npos || lower.find("human") != std::string::npos)
            return Intent::ESCALATE;
        return Intent::GENERAL;
    }

    virtual std::vector<KnowledgeArticle> retrieveKnowledge(Intent intent, const std::string& query) {
        if (intent == Intent::GREETING) return {};
        return retriever_->retrieve(query, 3);
    }

    virtual Response generateResponse(const std::string& message, Intent intent,
                                       const std::vector<KnowledgeArticle>& articles) {
        Response resp;
        resp.needsEscalation = false;
        resp.confidence = 1.0f;

        if (intent == Intent::GREETING) {
            resp.text = "Hello! How can I help you today?";
            return resp;
        }

        if (articles.empty()) {
            resp.text = "I'm not sure about that. Let me find an agent to help.";
            resp.needsEscalation = true;
            resp.confidence = 0.2f;
            return resp;
        }

        resp.text = "Based on our knowledge base:\n";
        for (const auto& a : articles) {
            resp.text += "- " + a.title + ": " + a.body.substr(0, 100) + "...\n";
            resp.suggestedArticles.push_back(a.id);
        }
        resp.confidence = std::min(1.0f, 0.5f + articles.size() * 0.15f);
        return resp;
    }

    virtual bool validateResponse(const Response& resp) {
        return !resp.text.empty();
    }

    virtual void sendResponse(const Response& resp) {
        std::cout << "Bot: " << resp.text << "\n";
    }

public:
    explicit SupportPipeline(std::unique_ptr<RetrievalStrategy> retriever)
        : retriever_(std::move(retriever)) {}

    Response process(const std::string& message, SessionState& session) {
        auto intent = classifyIntent(message);
        auto articles = retrieveKnowledge(intent, message);
        auto response = generateResponse(message, intent, articles);
        if (!validateResponse(response)) {
            response.text = "I'm sorry, I couldn't process that. Let me connect you with an agent.";
            response.needsEscalation = true;
        }
        session.conversationHistory.push_back({"", session.ticketId, "user", message, 0.0f,
            std::chrono::system_clock::now().time_since_epoch().count()});
        sendResponse(response);
        return response;
    }
};

// ---------------------------------------------------------------------------
// TicketStateMachine — State pattern
// ---------------------------------------------------------------------------
class TicketStateMachine {
    TicketState state_;
public:
    explicit TicketStateMachine(TicketState initial = TicketState::OPEN) : state_(initial) {}

    bool transition(TicketState newState) {
        static const std::map<TicketState, std::set<TicketState>> valid = {
            {TicketState::OPEN, {TicketState::IN_PROGRESS, TicketState::ESCALATED, TicketState::CLOSED}},
            {TicketState::IN_PROGRESS, {TicketState::ESCALATED, TicketState::RESOLVED, TicketState::CLOSED}},
            {TicketState::ESCALATED, {TicketState::IN_PROGRESS, TicketState::RESOLVED, TicketState::CLOSED}},
            {TicketState::RESOLVED, {TicketState::CLOSED, TicketState::REOPENED}},
            {TicketState::CLOSED, {TicketState::REOPENED}},
            {TicketState::REOPENED, {TicketState::IN_PROGRESS, TicketState::ESCALATED}}
        };
        auto it = valid.find(state_);
        if (it == valid.end()) return false;
        if (it->second.count(newState) == 0) return false;
        state_ = newState;
        return true;
    }

    TicketState current() const { return state_; }
};

// ---------------------------------------------------------------------------
// TicketOperation — Command pattern
// ---------------------------------------------------------------------------
class TicketOperation {
public:
    virtual ~TicketOperation() = default;
    virtual bool execute(Ticket& ticket) = 0;
};

class CreateTicketOp : public TicketOperation {
    std::string userId_;
    std::string subject_;
    Priority priority_;
public:
    CreateTicketOp(const std::string& userId, const std::string& subject, Priority p)
        : userId_(userId), subject_(subject), priority_(p) {}
    bool execute(Ticket& ticket) override {
        ticket = TicketManager::instance().createTicket(userId_, subject_, priority_);
        std::cout << "[Command] Created ticket " << ticket.id << "\n";
        return true;
    }
};

class EscalateTicketOp : public TicketOperation {
public:
    bool execute(Ticket& ticket) override {
        TicketStateMachine sm(ticket.state);
        if (!sm.transition(TicketState::ESCALATED)) return false;
        ticket.state = TicketState::ESCALATED;
        std::cout << "[Command] Escalated ticket " << ticket.id << "\n";
        return true;
    }
};

class ResolveTicketOp : public TicketOperation {
public:
    bool execute(Ticket& ticket) override {
        TicketStateMachine sm(ticket.state);
        if (!sm.transition(TicketState::RESOLVED)) return false;
        ticket.state = TicketState::RESOLVED;
        std::cout << "[Command] Resolved ticket " << ticket.id << "\n";
        return true;
    }
};

// ---------------------------------------------------------------------------
// Observer interfaces and implementations
// ---------------------------------------------------------------------------
class TicketObserver {
public:
    virtual ~TicketObserver() = default;
    virtual void onTicketCreated(const Ticket& ticket) = 0;
    virtual void onTicketResolved(const Ticket& ticket) = 0;
    virtual void onEscalation(const Ticket& ticket) = 0;
    virtual void onMessageReceived(const Message& msg) = 0;
};

class SLAWatcher : public TicketObserver {
public:
    void onTicketCreated(const Ticket& ticket) override {
        std::cout << "[SLA] Ticket " << ticket.id << " created. Deadline: "
                  << ticket.slaDeadline << "\n";
    }

    void onTicketResolved(const Ticket& ticket) override {
        auto now = std::chrono::system_clock::now().time_since_epoch().count();
        bool met = now <= ticket.slaDeadline;
        std::cout << "[SLA] Ticket " << ticket.id << " resolved. SLA "
                  << (met ? "MET" : "BREACHED") << "\n";
    }

    void onEscalation(const Ticket& ticket) override {
        std::cout << "[SLA] Ticket " << ticket.id << " escalated at level "
                  << ticket.escalationLevel << "\n";
    }

    void onMessageReceived(const Message&) override {}
};

class SentimentMonitor : public TicketObserver {
    std::unordered_map<std::string, float> ticketSentiment_;
public:
    void onMessageReceived(const Message& msg) override {
        std::string lower = msg.content;
        std::transform(lower.begin(), lower.end(), lower.begin(), ::tolower);
        float score = 0;
        std::vector<std::string> positive = {"thanks", "great", "helpful", "works", "perfect", "love"};
        std::vector<std::string> negative = {"broken", "terrible", "useless", "angry", "frustrated", "awful"};
        for (const auto& w : positive) {
            if (lower.find(w) != std::string::npos) score += 0.3f;
        }
        for (const auto& w : negative) {
            if (lower.find(w) != std::string::npos) score -= 0.4f;
        }
        score = std::max(-1.0f, std::min(1.0f, score));
        ticketSentiment_[msg.ticketId] = score;
        std::cout << "[Sentiment] Ticket " << msg.ticketId << " sentiment: " << score << "\n";
    }

    float getTicketSentiment(const std::string& ticketId) {
        auto it = ticketSentiment_.find(ticketId);
        return it != ticketSentiment_.end() ? it->second : 0.0f;
    }

    void onTicketCreated(const Ticket&) override {}
    void onTicketResolved(const Ticket&) override {}
    void onEscalation(const Ticket&) override {}
};

class AnalyticsTracker : public TicketObserver {
    int totalTickets_ = 0;
    int resolvedTickets_ = 0;
    int escalations_ = 0;
public:
    void onTicketCreated(const Ticket&) override { totalTickets_++; }
    void onTicketResolved(const Ticket&) override { resolvedTickets_++; }
    void onEscalation(const Ticket&) override { escalations_++; }
    void onMessageReceived(const Message&) override {}

    void report() {
        std::cout << "[Analytics] Tickets: " << totalTickets_
                  << " Resolved: " << resolvedTickets_
                  << " Escalations: " << escalations_
                  << " Resolution rate: "
                  << (totalTickets_ > 0 ? (resolvedTickets_ * 100 / totalTickets_) : 0) << "%\n";
    }
};

// ---------------------------------------------------------------------------
// SupportBot — Facade
// ---------------------------------------------------------------------------
class SupportBot {
    std::unique_ptr<SupportPipeline> pipeline_;
    std::unique_ptr<EscalationHandler> escalationChain_;
    std::vector<std::unique_ptr<TicketObserver>> observers_;

public:
    SupportBot(std::unique_ptr<SupportPipeline> pipeline,
               std::unique_ptr<EscalationHandler> chain)
        : pipeline_(std::move(pipeline)), escalationChain_(std::move(chain)) {
        observers_.push_back(std::make_unique<SLAWatcher>());
        observers_.push_back(std::make_unique<SentimentMonitor>());
        observers_.push_back(std::make_unique<AnalyticsTracker>());
    }

    Response handle(const std::string& userId, const std::string& message) {
        SessionState session;
        session.userId = userId;
        session.sessionId = "sess_" + userId;

        if (TicketManager::instance().getTicketsByUser(userId).empty()) {
            auto ticket = TicketManager::instance().createTicket(userId, message.substr(0, 50));
            session.ticketId = ticket.id;
        } else {
            auto tickets = TicketManager::instance().getTicketsByUser(userId);
            session.ticketId = tickets.back().id;
        }

        Message msg{"msg_" + std::to_string(std::rand()), session.ticketId, userId, message, 0.0f,
            std::chrono::system_clock::now().time_since_epoch().count()};
        for (auto& obs : observers_) obs->onMessageReceived(msg);
        TicketManager::instance().addMessage(session.ticketId, msg);

        auto resp = pipeline_->process(message, session);

        if (resp.needsEscalation) {
            auto ticketOpt = TicketManager::instance().getTicket(session.ticketId);
            if (ticketOpt) {
                for (auto& obs : observers_) obs->onEscalation(*ticketOpt);
                escalationChain_->handle(*ticketOpt);
            }
        }

        return resp;
    }
};

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
int main() {
    auto& idx = KnowledgeIndex::instance();
    idx.indexArticle({"KB-1", "Password Reset", "To reset your password, go to Settings > Security > Reset Password. Follow the email link.", "KB", {}, 85});
    idx.indexArticle({"KB-2", "Billing Inquiry", "Billing questions? Check your invoice under Account > Billing > Invoices.", "KB", {}, 72});
    idx.indexArticle({"TKT-100", "Login Error 500", "User reported 500 error on login. Fixed by clearing session cache.", "TICKET", {}, 45});

    auto pipeline = std::make_unique<SupportPipeline>(std::make_unique<HybridRetrieval>());

    auto bot = std::make_unique<BotHandler>(0.6f);
    auto l1 = std::make_unique<Level1Handler>();
    auto l2 = std::make_unique<Level2Handler>();
    auto eng = std::make_unique<EngineeringHandler>();
    l2->setNext(std::move(eng));
    l1->setNext(std::move(l2));
    bot->setNext(std::move(l1));

    SupportBot supportBot(std::move(pipeline), std::move(bot));

    auto r1 = supportBot.handle("user1", "How do I reset my password?");
    std::cout << "---\n";

    auto r2 = supportBot.handle("user1", "I keep getting a 500 error when I try to log in. This is critical for my business!");
    std::cout << "---\n";

    auto r3 = supportBot.handle("user2", "Hello");
    std::cout << "---\n";

    return 0;
}
```

### JavaScript Implementation (ES6+)

```javascript
// ---------------------------------------------------------------------------
// Enums
// ---------------------------------------------------------------------------
const TicketState = Object.freeze({
    OPEN: 'OPEN',
    IN_PROGRESS: 'IN_PROGRESS',
    ESCALATED: 'ESCALATED',
    RESOLVED: 'RESOLVED',
    CLOSED: 'CLOSED',
    REOPENED: 'REOPENED'
});

const Priority = Object.freeze({ LOW: 'LOW', MEDIUM: 'MEDIUM', HIGH: 'HIGH', CRITICAL: 'CRITICAL' });
const Intent = Object.freeze({
    GREETING: 'GREETING', ACCOUNT: 'ACCOUNT', BILLING: 'BILLING',
    TECHNICAL: 'TECHNICAL', GENERAL: 'GENERAL', ESCALATE: 'ESCALATE'
});

// ---------------------------------------------------------------------------
// KnowledgeIndex — Singleton
// ---------------------------------------------------------------------------
class KnowledgeIndex {
    constructor() {
        this.articles = new Map();
        this.articleList = [];
    }

    static getInstance() {
        if (!KnowledgeIndex._instance) KnowledgeIndex._instance = new KnowledgeIndex();
        return KnowledgeIndex._instance;
    }

    indexArticle(article) {
        this.articles.set(article.id, article);
        this.articleList.push(article);
    }

    getArticle(id) {
        return this.articles.get(id) ?? null;
    }

    searchByText(query, topK = 5) {
        const scored = this.articleList.map(a => {
            let score = 0;
            if (a.title.toLowerCase().includes(query.toLowerCase())) score += 2;
            if (a.body.toLowerCase().includes(query.toLowerCase())) score += 1;
            score += (a.popularity ?? 0) * 0.01;
            return { score, article: a };
        });
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.article);
    }

    refresh() {
        // In production: re-index from source
    }
}

// ---------------------------------------------------------------------------
// TicketManager — Singleton
// ---------------------------------------------------------------------------
class TicketManager {
    constructor() {
        this.tickets = new Map();
        this.counter = 0;
        this.validTransitions = {
            [TicketState.OPEN]: [TicketState.IN_PROGRESS, TicketState.ESCALATED, TicketState.CLOSED],
            [TicketState.IN_PROGRESS]: [TicketState.ESCALATED, TicketState.RESOLVED, TicketState.CLOSED],
            [TicketState.ESCALATED]: [TicketState.IN_PROGRESS, TicketState.RESOLVED, TicketState.CLOSED],
            [TicketState.RESOLVED]: [TicketState.CLOSED, TicketState.REOPENED],
            [TicketState.CLOSED]: [TicketState.REOPENED],
            [TicketState.REOPENED]: [TicketState.IN_PROGRESS, TicketState.ESCALATED]
        };
    }

    static getInstance() {
        if (!TicketManager._instance) TicketManager._instance = new TicketManager();
        return TicketManager._instance;
    }

    createTicket(userId, subject, priority = Priority.MEDIUM) {
        const ticket = {
            id: `TKT-${++this.counter}`,
            userId,
            subject,
            description: subject,
            state: TicketState.OPEN,
            priority,
            assignedTo: null,
            escalationLevel: 0,
            createdAt: Date.now(),
            slaDeadline: Date.now() + (priority === Priority.CRITICAL ? 3600000 : 86400000),
            messages: []
        };
        this.tickets.set(ticket.id, ticket);
        return ticket;
    }

    getTicket(id) {
        return this.tickets.get(id) ?? null;
    }

    updateState(ticketId, newState) {
        const ticket = this.tickets.get(ticketId);
        if (!ticket) return false;
        const allowed = this.validTransitions[ticket.state] ?? [];
        if (!allowed.includes(newState)) return false;
        ticket.state = newState;
        return true;
    }

    addMessage(ticketId, message) {
        const ticket = this.tickets.get(ticketId);
        if (ticket) ticket.messages.push(message);
    }

    getTicketsByUser(userId) {
        return [...this.tickets.values()].filter(t => t.userId === userId);
    }
}

// ---------------------------------------------------------------------------
// RetrievalStrategy — Strategy
// ---------------------------------------------------------------------------
class RetrievalStrategy {
    retrieve(query, topK) { throw new Error('Not implemented'); }
}

class VectorRetrieval extends RetrievalStrategy {
    retrieve(query, topK = 5) {
        return KnowledgeIndex.getInstance().searchByText(query, topK);
    }
}

class KGRetrieval extends RetrievalStrategy {
    retrieve(query, topK = 5) {
        return KnowledgeIndex.getInstance().searchByText(query, topK)
            .filter(a => a.source === 'KB' || a.source === 'WIKI');
    }
}

class HybridRetrieval extends RetrievalStrategy {
    constructor() {
        super();
        this.strategies = [new VectorRetrieval(), new KGRetrieval()];
        this.weights = [0.7, 0.3];
    }

    retrieve(query, topK = 5) {
        const fused = new Map();
        const articleMap = new Map();
        let totalW = 0;
        for (let i = 0; i < this.strategies.length; i++) {
            const results = this.strategies[i].retrieve(query, topK);
            for (const a of results) {
                fused.set(a.id, (fused.get(a.id) ?? 0) + this.weights[i]);
                articleMap.set(a.id, a);
            }
            totalW += this.weights[i];
        }
        const scored = [];
        for (const [id, score] of fused) {
            scored.push({ score: score / totalW, article: articleMap.get(id) });
        }
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.article);
    }
}

// ---------------------------------------------------------------------------
// KnowledgeBaseProxy — Proxy
// ---------------------------------------------------------------------------
class KnowledgeBaseProxy {
    constructor(maxSize = 100) {
        this.target = KnowledgeIndex.getInstance();
        this.cache = new Map();
        this.accessOrder = [];
        this.maxSize = maxSize;
    }

    _touch(id) {
        const idx = this.accessOrder.indexOf(id);
        if (idx >= 0) this.accessOrder.splice(idx, 1);
        this.accessOrder.unshift(id);
        if (this.accessOrder.length > this.maxSize) {
            const evicted = this.accessOrder.pop();
            this.cache.delete(evicted);
        }
    }

    getArticle(id) {
        if (this.cache.has(id)) {
            this._touch(id);
            return this.cache.get(id);
        }
        const article = this.target.getArticle(id);
        if (article) {
            this.cache.set(id, article);
            this._touch(id);
        }
        return article;
    }

    search(query, topK = 5) {
        const results = this.target.searchByText(query, topK);
        for (const a of results) {
            if (!this.cache.has(a.id) && this.cache.size < this.maxSize) {
                this.cache.set(a.id, a);
                this._touch(a.id);
            }
        }
        return results;
    }
}

// ---------------------------------------------------------------------------
// EscalationHandler — Chain of Responsibility
// ---------------------------------------------------------------------------
class EscalationHandler {
    setNext(handler) { this.next = handler; return handler; }
    handle(ticket) { throw new Error('Not implemented'); }
}

class BotHandler extends EscalationHandler {
    constructor(threshold = 0.7) { super(); this.threshold = threshold; }

    handle(ticket) {
        const lastMsg = ticket.messages.length > 0 ? ticket.messages[ticket.messages.length - 1] : null;
        let confidence = 0.5;
        if (lastMsg) {
            const results = KnowledgeIndex.getInstance().searchByText(lastMsg.content, 1);
            if (results.length > 0) {
                const overlap = results[0].body.includes(lastMsg.content.substring(0, 20)) ? 0.3 : 0;
                confidence = Math.min(1, 0.5 + overlap);
            }
        }
        if (confidence >= this.threshold) {
            console.log(`[BotHandler] Resolved with confidence ${confidence}`);
            ticket.state = TicketState.RESOLVED;
            return true;
        }
        console.log(`[BotHandler] Confidence ${confidence} < threshold. Escalating.`);
        ticket.state = TicketState.ESCALATED;
        ticket.escalationLevel = 1;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class Level1Handler extends EscalationHandler {
    handle(ticket) {
        console.log(`[L1Handler] Agent reviewing ticket ${ticket.id}`);
        if (ticket.priority !== Priority.CRITICAL && ticket.messages.length < 5) {
            ticket.state = TicketState.RESOLVED;
            console.log('[L1Handler] Resolved at L1.');
            return true;
        }
        console.log('[L1Handler] Escalating to L2.');
        ticket.escalationLevel = 2;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class Level2Handler extends EscalationHandler {
    handle(ticket) {
        console.log(`[L2Handler] Senior agent reviewing ticket ${ticket.id}`);
        if (ticket.priority !== Priority.CRITICAL) {
            ticket.state = TicketState.RESOLVED;
            console.log('[L2Handler] Resolved at L2.');
            return true;
        }
        console.log('[L2Handler] Critical issue. Escalating to Engineering.');
        ticket.escalationLevel = 3;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class EngineeringHandler extends EscalationHandler {
    handle(ticket) {
        console.log(`[EngineeringHandler] Engineering assigned to ticket ${ticket.id}`);
        ticket.state = TicketState.IN_PROGRESS;
        ticket.assignedTo = 'eng-team';
        return true;
    }
}

// ---------------------------------------------------------------------------
// SupportPipeline — Template Method
// ---------------------------------------------------------------------------
class SupportPipeline {
    constructor(retriever) {
        this.retriever = retriever;
    }

    classifyIntent(message) {
        const lower = message.toLowerCase();
        if (lower.includes('hello') || lower.includes('hi')) return Intent.GREETING;
        if (lower.includes('account') || lower.includes('login')) return Intent.ACCOUNT;
        if (lower.includes('bill') || lower.includes('pay')) return Intent.BILLING;
        if (lower.includes('error') || lower.includes('bug') || lower.includes('crash')) return Intent.TECHNICAL;
        if (lower.includes('agent') || lower.includes('human')) return Intent.ESCALATE;
        return Intent.GENERAL;
    }

    retrieveKnowledge(intent, query) {
        if (intent === Intent.GREETING) return [];
        return this.retriever.retrieve(query, 3);
    }

    generateResponse(message, intent, articles) {
        const resp = { text: '', suggestedArticles: [], needsEscalation: false, confidence: 1 };
        if (intent === Intent.GREETING) {
            resp.text = 'Hello! How can I help you today?';
            return resp;
        }
        if (articles.length === 0) {
            resp.text = "I'm not sure about that. Let me find an agent to help.";
            resp.needsEscalation = true;
            resp.confidence = 0.2;
            return resp;
        }
        resp.text = 'Based on our knowledge base:\n';
        for (const a of articles) {
            resp.text += `- ${a.title}: ${a.body.substring(0, 100)}...\n`;
            resp.suggestedArticles.push(a.id);
        }
        resp.confidence = Math.min(1, 0.5 + articles.length * 0.15);
        return resp;
    }

    validateResponse(resp) {
        return resp.text.length > 0;
    }

    sendResponse(resp) {
        console.log(`Bot: ${resp.text}`);
    }

    process(message, session) {
        const intent = this.classifyIntent(message);
        const articles = this.retrieveKnowledge(intent, message);
        const response = this.generateResponse(message, intent, articles);
        if (!this.validateResponse(response)) {
            response.text = "I'm sorry, I couldn't process that. Let me connect you with an agent.";
            response.needsEscalation = true;
        }
        session.conversationHistory.push({
            id: `msg_${Date.now()}`, ticketId: session.ticketId,
            author: 'user', content: message, sentiment: 0, timestamp: Date.now()
        });
        this.sendResponse(response);
        return response;
    }
}

// ---------------------------------------------------------------------------
// TicketStateMachine — State
// ---------------------------------------------------------------------------
class TicketStateMachine {
    constructor(initial = TicketState.OPEN) {
        this.state = initial;
        this.validTransitions = {
            [TicketState.OPEN]: [TicketState.IN_PROGRESS, TicketState.ESCALATED, TicketState.CLOSED],
            [TicketState.IN_PROGRESS]: [TicketState.ESCALATED, TicketState.RESOLVED, TicketState.CLOSED],
            [TicketState.ESCALATED]: [TicketState.IN_PROGRESS, TicketState.RESOLVED, TicketState.CLOSED],
            [TicketState.RESOLVED]: [TicketState.CLOSED, TicketState.REOPENED],
            [TicketState.CLOSED]: [TicketState.REOPENED],
            [TicketState.REOPENED]: [TicketState.IN_PROGRESS, TicketState.ESCALATED]
        };
    }

    transition(newState) {
        const allowed = this.validTransitions[this.state] ?? [];
        if (!allowed.includes(newState)) return false;
        this.state = newState;
        return true;
    }

    current() { return this.state; }
}

// ---------------------------------------------------------------------------
// TicketOperation — Command
// ---------------------------------------------------------------------------
class TicketOperation {
    execute(ticket) { throw new Error('Not implemented'); }
}

class CreateTicketOp extends TicketOperation {
    constructor(userId, subject, priority) { super(); this.userId = userId; this.subject = subject; this.priority = priority; }
    execute(ticket) {
        Object.assign(ticket, TicketManager.getInstance().createTicket(this.userId, this.subject, this.priority));
        console.log(`[Command] Created ticket ${ticket.id}`);
        return true;
    }
}

class EscalateTicketOp extends TicketOperation {
    execute(ticket) {
        const sm = new TicketStateMachine(ticket.state);
        if (!sm.transition(TicketState.ESCALATED)) return false;
        ticket.state = TicketState.ESCALATED;
        console.log(`[Command] Escalated ticket ${ticket.id}`);
        return true;
    }
}

class ResolveTicketOp extends TicketOperation {
    execute(ticket) {
        const sm = new TicketStateMachine(ticket.state);
        if (!sm.transition(TicketState.RESOLVED)) return false;
        ticket.state = TicketState.RESOLVED;
        console.log(`[Command] Resolved ticket ${ticket.id}`);
        return true;
    }
}

// ---------------------------------------------------------------------------
// Observers
// ---------------------------------------------------------------------------
class TicketObserver {
    onTicketCreated(ticket) {}
    onTicketResolved(ticket) {}
    onEscalation(ticket) {}
    onMessageReceived(msg) {}
}

class SLAWatcher extends TicketObserver {
    onTicketCreated(ticket) {
        console.log(`[SLA] Ticket ${ticket.id} created. Deadline: ${new Date(ticket.slaDeadline).toISOString()}`);
    }
    onTicketResolved(ticket) {
        const met = Date.now() <= ticket.slaDeadline;
        console.log(`[SLA] Ticket ${ticket.id} resolved. SLA ${met ? 'MET' : 'BREACHED'}`);
    }
    onEscalation(ticket) {
        console.log(`[SLA] Ticket ${ticket.id} escalated at level ${ticket.escalationLevel}`);
    }
}

class SentimentMonitor extends TicketObserver {
    constructor() { super(); this.ticketSentiment = new Map(); }
    onMessageReceived(msg) {
        const lower = msg.content.toLowerCase();
        let score = 0;
        const positive = ['thanks', 'great', 'helpful', 'works', 'perfect', 'love'];
        const negative = ['broken', 'terrible', 'useless', 'angry', 'frustrated', 'awful'];
        for (const w of positive) { if (lower.includes(w)) score += 0.3; }
        for (const w of negative) { if (lower.includes(w)) score -= 0.4; }
        score = Math.max(-1, Math.min(1, score));
        this.ticketSentiment.set(msg.ticketId, score);
        console.log(`[Sentiment] Ticket ${msg.ticketId} sentiment: ${score}`);
    }
    getTicketSentiment(ticketId) { return this.ticketSentiment.get(ticketId) ?? 0; }
}

class AnalyticsTracker extends TicketObserver {
    constructor() { super(); this.totalTickets = 0; this.resolvedTickets = 0; this.escalations = 0; }
    onTicketCreated() { this.totalTickets++; }
    onTicketResolved() { this.resolvedTickets++; }
    onEscalation() { this.escalations++; }
    report() {
        const rate = this.totalTickets > 0 ? (this.resolvedTickets * 100 / this.totalTickets) : 0;
        console.log(`[Analytics] Tickets: ${this.totalTickets} Resolved: ${this.resolvedTickets} Escalations: ${this.escalations} Rate: ${rate}%`);
    }
}

// ---------------------------------------------------------------------------
// SupportBot — Facade
// ---------------------------------------------------------------------------
class SupportBot {
    constructor(pipeline, escalationChain) {
        this.pipeline = pipeline;
        this.escalationChain = escalationChain;
        this.observers = [new SLAWatcher(), new SentimentMonitor(), new AnalyticsTracker()];
    }

    handle(userId, message) {
        const session = { sessionId: `sess_${userId}`, userId, conversationHistory: [], context: {}, ticketId: null };
        const userTickets = TicketManager.getInstance().getTicketsByUser(userId);
        if (userTickets.length === 0) {
            const ticket = TicketManager.getInstance().createTicket(userId, message.substring(0, 50));
            session.ticketId = ticket.id;
        } else {
            session.ticketId = userTickets[userTickets.length - 1].id;
        }

        const msg = { id: `msg_${Date.now()}`, ticketId: session.ticketId, author: userId, content: message, sentiment: 0, timestamp: Date.now() };
        for (const obs of this.observers) obs.onMessageReceived(msg);
        TicketManager.getInstance().addMessage(session.ticketId, msg);

        const resp = this.pipeline.process(message, session);

        if (resp.needsEscalation) {
            const ticket = TicketManager.getInstance().getTicket(session.ticketId);
            if (ticket) {
                for (const obs of this.observers) obs.onEscalation(ticket);
                this.escalationChain.handle(ticket);
            }
        }
        return resp;
    }
}

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
const idx = KnowledgeIndex.getInstance();
idx.indexArticle({ id: 'KB-1', title: 'Password Reset', body: 'To reset your password, go to Settings > Security > Reset Password. Follow the email link.', source: 'KB', embedding: [], popularity: 85 });
idx.indexArticle({ id: 'KB-2', title: 'Billing Inquiry', body: 'Billing questions? Check your invoice under Account > Billing > Invoices.', source: 'KB', embedding: [], popularity: 72 });
idx.indexArticle({ id: 'TKT-100', title: 'Login Error 500', body: 'User reported 500 error on login. Fixed by clearing session cache.', source: 'TICKET', embedding: [], popularity: 45 });

const pipeline = new SupportPipeline(new HybridRetrieval());
const bot = new BotHandler(0.6);
const l1 = new Level1Handler();
const l2 = new Level2Handler();
const eng = new EngineeringHandler();
l2.setNext(eng);
l1.setNext(l2);
bot.setNext(l1);

const supportBot = new SupportBot(pipeline, bot);

supportBot.handle('user1', 'How do I reset my password?');
console.log('---');
supportBot.handle('user1', 'I keep getting a 500 error when I try to log in. This is critical!');
console.log('---');
supportBot.handle('user2', 'Hello');
```

### TypeScript Implementation

```typescript
// ---------------------------------------------------------------------------
// Enums & Types
// ---------------------------------------------------------------------------
enum TicketState { OPEN = 'OPEN', IN_PROGRESS = 'IN_PROGRESS', ESCALATED = 'ESCALATED', RESOLVED = 'RESOLVED', CLOSED = 'CLOSED', REOPENED = 'REOPENED' }
enum Priority { LOW = 'LOW', MEDIUM = 'MEDIUM', HIGH = 'HIGH', CRITICAL = 'CRITICAL' }
enum Intent { GREETING = 'GREETING', ACCOUNT = 'ACCOUNT', BILLING = 'BILLING', TECHNICAL = 'TECHNICAL', GENERAL = 'GENERAL', ESCALATE = 'ESCALATE' }

interface KnowledgeArticle {
    id: string;
    title: string;
    body: string;
    source: string;
    embedding: number[];
    popularity: number;
}

interface Message {
    id: string;
    ticketId: string;
    author: string;
    content: string;
    sentiment: number;
    timestamp: number;
}

interface Ticket {
    id: string;
    userId: string;
    subject: string;
    description: string;
    state: TicketState;
    priority: Priority;
    assignedTo: string | null;
    escalationLevel: number;
    createdAt: number;
    slaDeadline: number;
    messages: Message[];
}

interface SessionState {
    sessionId: string;
    userId: string;
    conversationHistory: Message[];
    context: Map<string, string>;
    ticketId: string | null;
}

interface Response {
    text: string;
    suggestedArticles: string[];
    needsEscalation: boolean;
    confidence: number;
}

// ---------------------------------------------------------------------------
// KnowledgeIndex — Singleton
// ---------------------------------------------------------------------------
class KnowledgeIndex {
    private static _instance: KnowledgeIndex;
    private articles = new Map<string, KnowledgeArticle>();
    private articleList: KnowledgeArticle[] = [];

    private constructor() {}

    static getInstance(): KnowledgeIndex {
        if (!KnowledgeIndex._instance) KnowledgeIndex._instance = new KnowledgeIndex();
        return KnowledgeIndex._instance;
    }

    indexArticle(article: KnowledgeArticle): void {
        this.articles.set(article.id, article);
        this.articleList.push(article);
    }

    getArticle(id: string): KnowledgeArticle | null {
        return this.articles.get(id) ?? null;
    }

    searchByText(query: string, topK: number = 5): KnowledgeArticle[] {
        const lowerQuery = query.toLowerCase();
        const scored = this.articleList.map(a => {
            let score = 0;
            if (a.title.toLowerCase().includes(lowerQuery)) score += 2;
            if (a.body.toLowerCase().includes(lowerQuery)) score += 1;
            score += (a.popularity ?? 0) * 0.01;
            return { score, article: a };
        });
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.article);
    }
}

// ---------------------------------------------------------------------------
// TicketManager — Singleton
// ---------------------------------------------------------------------------
class TicketManager {
    private static _instance: TicketManager;
    private tickets = new Map<string, Ticket>();
    private counter = 0;
    private validTransitions: Record<TicketState, TicketState[]> = {
        [TicketState.OPEN]: [TicketState.IN_PROGRESS, TicketState.ESCALATED, TicketState.CLOSED],
        [TicketState.IN_PROGRESS]: [TicketState.ESCALATED, TicketState.RESOLVED, TicketState.CLOSED],
        [TicketState.ESCALATED]: [TicketState.IN_PROGRESS, TicketState.RESOLVED, TicketState.CLOSED],
        [TicketState.RESOLVED]: [TicketState.CLOSED, TicketState.REOPENED],
        [TicketState.CLOSED]: [TicketState.REOPENED],
        [TicketState.REOPENED]: [TicketState.IN_PROGRESS, TicketState.ESCALATED]
    };

    private constructor() {}

    static getInstance(): TicketManager {
        if (!TicketManager._instance) TicketManager._instance = new TicketManager();
        return TicketManager._instance;
    }

    createTicket(userId: string, subject: string, priority: Priority = Priority.MEDIUM): Ticket {
        const ticket: Ticket = {
            id: `TKT-${++this.counter}`,
            userId,
            subject,
            description: subject,
            state: TicketState.OPEN,
            priority,
            assignedTo: null,
            escalationLevel: 0,
            createdAt: Date.now(),
            slaDeadline: Date.now() + (priority === Priority.CRITICAL ? 3600000 : 86400000),
            messages: []
        };
        this.tickets.set(ticket.id, ticket);
        return ticket;
    }

    getTicket(id: string): Ticket | null {
        return this.tickets.get(id) ?? null;
    }

    updateState(ticketId: string, newState: TicketState): boolean {
        const ticket = this.tickets.get(ticketId);
        if (!ticket) return false;
        const allowed = this.validTransitions[ticket.state] ?? [];
        if (!allowed.includes(newState)) return false;
        ticket.state = newState;
        return true;
    }

    addMessage(ticketId: string, message: Message): void {
        const ticket = this.tickets.get(ticketId);
        if (ticket) ticket.messages.push(message);
    }

    getTicketsByUser(userId: string): Ticket[] {
        return [...this.tickets.values()].filter(t => t.userId === userId);
    }
}

// ---------------------------------------------------------------------------
// RetrievalStrategy — Strategy
// ---------------------------------------------------------------------------
interface RetrievalStrategy {
    retrieve(query: string, topK: number): KnowledgeArticle[];
}

class VectorRetrieval implements RetrievalStrategy {
    retrieve(query: string, topK: number = 5): KnowledgeArticle[] {
        return KnowledgeIndex.getInstance().searchByText(query, topK);
    }
}

class KGRetrieval implements RetrievalStrategy {
    retrieve(query: string, topK: number = 5): KnowledgeArticle[] {
        return KnowledgeIndex.getInstance().searchByText(query, topK)
            .filter(a => a.source === 'KB' || a.source === 'WIKI');
    }
}

class HybridRetrieval implements RetrievalStrategy {
    private strategies: RetrievalStrategy[] = [new VectorRetrieval(), new KGRetrieval()];
    private weights: number[] = [0.7, 0.3];

    retrieve(query: string, topK: number = 5): KnowledgeArticle[] {
        const fused = new Map<string, number>();
        const articleMap = new Map<string, KnowledgeArticle>();
        let totalW = 0;
        for (let i = 0; i < this.strategies.length; i++) {
            const results = this.strategies[i].retrieve(query, topK);
            for (const a of results) {
                fused.set(a.id, (fused.get(a.id) ?? 0) + this.weights[i]);
                articleMap.set(a.id, a);
            }
            totalW += this.weights[i];
        }
        const scored: Array<{ score: number; article: KnowledgeArticle }> = [];
        for (const [id, score] of fused) {
            scored.push({ score: score / totalW, article: articleMap.get(id)! });
        }
        scored.sort((a, b) => b.score - a.score);
        return scored.slice(0, topK).map(s => s.article);
    }
}

// ---------------------------------------------------------------------------
// KnowledgeBaseProxy — Proxy
// ---------------------------------------------------------------------------
class KnowledgeBaseProxy {
    private cache = new Map<string, KnowledgeArticle>();
    private accessOrder: string[] = [];

    constructor(private maxSize: number = 100) {}

    private touch(id: string): void {
        const idx = this.accessOrder.indexOf(id);
        if (idx >= 0) this.accessOrder.splice(idx, 1);
        this.accessOrder.unshift(id);
        if (this.accessOrder.length > this.maxSize) {
            const evicted = this.accessOrder.pop()!;
            this.cache.delete(evicted);
        }
    }

    getArticle(id: string): KnowledgeArticle | null {
        if (this.cache.has(id)) {
            this.touch(id);
            return this.cache.get(id)!;
        }
        const article = KnowledgeIndex.getInstance().getArticle(id);
        if (article) {
            this.cache.set(id, article);
            this.touch(id);
        }
        return article;
    }

    search(query: string, topK: number = 5): KnowledgeArticle[] {
        const results = KnowledgeIndex.getInstance().searchByText(query, topK);
        for (const a of results) {
            if (!this.cache.has(a.id) && this.cache.size < this.maxSize) {
                this.cache.set(a.id, a);
                this.touch(a.id);
            }
        }
        return results;
    }
}

// ---------------------------------------------------------------------------
// EscalationHandler — Chain of Responsibility
// ---------------------------------------------------------------------------
abstract class EscalationHandler {
    protected next: EscalationHandler | null = null;

    setNext(handler: EscalationHandler): EscalationHandler {
        this.next = handler;
        return handler;
    }

    abstract handle(ticket: Ticket): boolean;
}

class BotHandler extends EscalationHandler {
    constructor(private threshold: number = 0.7) { super(); }

    handle(ticket: Ticket): boolean {
        const lastMsg = ticket.messages.length > 0 ? ticket.messages[ticket.messages.length - 1] : null;
        let confidence = 0.5;
        if (lastMsg) {
            const results = KnowledgeIndex.getInstance().searchByText(lastMsg.content, 1);
            if (results.length > 0) {
                const overlap = results[0].body.includes(lastMsg.content.substring(0, 20)) ? 0.3 : 0;
                confidence = Math.min(1, 0.5 + overlap);
            }
        }
        if (confidence >= this.threshold) {
            console.log(`[BotHandler] Resolved with confidence ${confidence}`);
            ticket.state = TicketState.RESOLVED;
            return true;
        }
        console.log(`[BotHandler] Confidence ${confidence} < threshold. Escalating.`);
        ticket.state = TicketState.ESCALATED;
        ticket.escalationLevel = 1;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class Level1Handler extends EscalationHandler {
    handle(ticket: Ticket): boolean {
        console.log(`[L1Handler] Agent reviewing ticket ${ticket.id}`);
        if (ticket.priority !== Priority.CRITICAL && ticket.messages.length < 5) {
            ticket.state = TicketState.RESOLVED;
            console.log('[L1Handler] Resolved at L1.');
            return true;
        }
        console.log('[L1Handler] Escalating to L2.');
        ticket.escalationLevel = 2;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class Level2Handler extends EscalationHandler {
    handle(ticket: Ticket): boolean {
        console.log(`[L2Handler] Senior agent reviewing ticket ${ticket.id}`);
        if (ticket.priority !== Priority.CRITICAL) {
            ticket.state = TicketState.RESOLVED;
            console.log('[L2Handler] Resolved at L2.');
            return true;
        }
        console.log('[L2Handler] Critical issue. Escalating to Engineering.');
        ticket.escalationLevel = 3;
        return this.next ? this.next.handle(ticket) : false;
    }
}

class EngineeringHandler extends EscalationHandler {
    handle(ticket: Ticket): boolean {
        console.log(`[EngineeringHandler] Engineering assigned to ticket ${ticket.id}`);
        ticket.state = TicketState.IN_PROGRESS;
        ticket.assignedTo = 'eng-team';
        return true;
    }
}

// ---------------------------------------------------------------------------
// SupportPipeline — Template Method
// ---------------------------------------------------------------------------
class SupportPipeline {
    constructor(private retriever: RetrievalStrategy) {}

    protected classifyIntent(message: string): Intent {
        const lower = message.toLowerCase();
        if (lower.includes('hello') || lower.includes('hi')) return Intent.GREETING;
        if (lower.includes('account') || lower.includes('login')) return Intent.ACCOUNT;
        if (lower.includes('bill') || lower.includes('pay')) return Intent.BILLING;
        if (lower.includes('error') || lower.includes('bug') || lower.includes('crash')) return Intent.TECHNICAL;
        if (lower.includes('agent') || lower.includes('human')) return Intent.ESCALATE;
        return Intent.GENERAL;
    }

    protected retrieveKnowledge(intent: Intent, query: string): KnowledgeArticle[] {
        if (intent === Intent.GREETING) return [];
        return this.retriever.retrieve(query, 3);
    }

    protected generateResponse(message: string, intent: Intent, articles: KnowledgeArticle[]): Response {
        const resp: Response = { text: '', suggestedArticles: [], needsEscalation: false, confidence: 1 };
        if (intent === Intent.GREETING) {
            resp.text = 'Hello! How can I help you today?';
            return resp;
        }
        if (articles.length === 0) {
            resp.text = "I'm not sure about that. Let me find an agent to help.";
            resp.needsEscalation = true;
            resp.confidence = 0.2;
            return resp;
        }
        resp.text = 'Based on our knowledge base:\n';
        for (const a of articles) {
            resp.text += `- ${a.title}: ${a.body.substring(0, 100)}...\n`;
            resp.suggestedArticles.push(a.id);
        }
        resp.confidence = Math.min(1, 0.5 + articles.length * 0.15);
        return resp;
    }

    protected validateResponse(resp: Response): boolean {
        return resp.text.length > 0;
    }

    protected sendResponse(resp: Response): void {
        console.log(`Bot: ${resp.text}`);
    }

    process(message: string, session: SessionState): Response {
        const intent = this.classifyIntent(message);
        const articles = this.retrieveKnowledge(intent, message);
        const response = this.generateResponse(message, intent, articles);
        if (!this.validateResponse(response)) {
            response.text = "I'm sorry, I couldn't process that. Let me connect you with an agent.";
            response.needsEscalation = true;
        }
        session.conversationHistory.push({
            id: `msg_${Date.now()}`, ticketId: session.ticketId ?? '',
            author: 'user', content: message, sentiment: 0, timestamp: Date.now()
        });
        this.sendResponse(response);
        return response;
    }
}

// ---------------------------------------------------------------------------
// TicketStateMachine — State
// ---------------------------------------------------------------------------
class TicketStateMachine {
    private state: TicketState;
    private validTransitions: Record<TicketState, TicketState[]> = {
        [TicketState.OPEN]: [TicketState.IN_PROGRESS, TicketState.ESCALATED, TicketState.CLOSED],
        [TicketState.IN_PROGRESS]: [TicketState.ESCALATED, TicketState.RESOLVED, TicketState.CLOSED],
        [TicketState.ESCALATED]: [TicketState.IN_PROGRESS, TicketState.RESOLVED, TicketState.CLOSED],
        [TicketState.RESOLVED]: [TicketState.CLOSED, TicketState.REOPENED],
        [TicketState.CLOSED]: [TicketState.REOPENED],
        [TicketState.REOPENED]: [TicketState.IN_PROGRESS, TicketState.ESCALATED]
    };

    constructor(initial: TicketState = TicketState.OPEN) {
        this.state = initial;
    }

    transition(newState: TicketState): boolean {
        const allowed = this.validTransitions[this.state] ?? [];
        if (!allowed.includes(newState)) return false;
        this.state = newState;
        return true;
    }

    current(): TicketState { return this.state; }
}

// ---------------------------------------------------------------------------
// TicketOperation — Command
// ---------------------------------------------------------------------------
interface TicketOperation {
    execute(ticket: Ticket): boolean;
}

class CreateTicketOp implements TicketOperation {
    constructor(private userId: string, private subject: string, private priority: Priority) {}
    execute(ticket: Ticket): boolean {
        Object.assign(ticket, TicketManager.getInstance().createTicket(this.userId, this.subject, this.priority));
        console.log(`[Command] Created ticket ${ticket.id}`);
        return true;
    }
}

class EscalateTicketOp implements TicketOperation {
    execute(ticket: Ticket): boolean {
        const sm = new TicketStateMachine(ticket.state);
        if (!sm.transition(TicketState.ESCALATED)) return false;
        ticket.state = TicketState.ESCALATED;
        console.log(`[Command] Escalated ticket ${ticket.id}`);
        return true;
    }
}

class ResolveTicketOp implements TicketOperation {
    execute(ticket: Ticket): boolean {
        const sm = new TicketStateMachine(ticket.state);
        if (!sm.transition(TicketState.RESOLVED)) return false;
        ticket.state = TicketState.RESOLVED;
        console.log(`[Command] Resolved ticket ${ticket.id}`);
        return true;
    }
}

// ---------------------------------------------------------------------------
// Observers
// ---------------------------------------------------------------------------
interface TicketObserver {
    onTicketCreated(ticket: Ticket): void;
    onTicketResolved(ticket: Ticket): void;
    onEscalation(ticket: Ticket): void;
    onMessageReceived(msg: Message): void;
}

class SLAWatcher implements TicketObserver {
    onTicketCreated(ticket: Ticket): void {
        console.log(`[SLA] Ticket ${ticket.id} created. Deadline: ${new Date(ticket.slaDeadline).toISOString()}`);
    }
    onTicketResolved(ticket: Ticket): void {
        const met = Date.now() <= ticket.slaDeadline;
        console.log(`[SLA] Ticket ${ticket.id} resolved. SLA ${met ? 'MET' : 'BREACHED'}`);
    }
    onEscalation(ticket: Ticket): void {
        console.log(`[SLA] Ticket ${ticket.id} escalated at level ${ticket.escalationLevel}`);
    }
    onMessageReceived(_msg: Message): void {}
}

class SentimentMonitor implements TicketObserver {
    private ticketSentiment = new Map<string, number>();

    onMessageReceived(msg: Message): void {
        const lower = msg.content.toLowerCase();
        let score = 0;
        const positive = ['thanks', 'great', 'helpful', 'works', 'perfect', 'love'];
        const negative = ['broken', 'terrible', 'useless', 'angry', 'frustrated', 'awful'];
        for (const w of positive) { if (lower.includes(w)) score += 0.3; }
        for (const w of negative) { if (lower.includes(w)) score -= 0.4; }
        score = Math.max(-1, Math.min(1, score));
        this.ticketSentiment.set(msg.ticketId, score);
        console.log(`[Sentiment] Ticket ${msg.ticketId} sentiment: ${score}`);
    }

    getTicketSentiment(ticketId: string): number {
        return this.ticketSentiment.get(ticketId) ?? 0;
    }

    onTicketCreated(_ticket: Ticket): void {}
    onTicketResolved(_ticket: Ticket): void {}
    onEscalation(_ticket: Ticket): void {}
}

class AnalyticsTracker implements TicketObserver {
    private totalTickets = 0;
    private resolvedTickets = 0;
    private escalations = 0;

    onTicketCreated(_ticket: Ticket): void { this.totalTickets++; }
    onTicketResolved(_ticket: Ticket): void { this.resolvedTickets++; }
    onEscalation(_ticket: Ticket): void { this.escalations++; }
    onMessageReceived(_msg: Message): void {}

    report(): void {
        const rate = this.totalTickets > 0 ? (this.resolvedTickets * 100 / this.totalTickets) : 0;
        console.log(`[Analytics] Tickets: ${this.totalTickets} Resolved: ${this.resolvedTickets} Escalations: ${this.escalations} Rate: ${rate}%`);
    }
}

// ---------------------------------------------------------------------------
// SupportBot — Facade
// ---------------------------------------------------------------------------
class SupportBot {
    private observers: TicketObserver[] = [new SLAWatcher(), new SentimentMonitor(), new AnalyticsTracker()];

    constructor(
        private pipeline: SupportPipeline,
        private escalationChain: EscalationHandler
    ) {}

    handle(userId: string, message: string): Response {
        const session: SessionState = {
            sessionId: `sess_${userId}`,
            userId,
            conversationHistory: [],
            context: new Map(),
            ticketId: null
        };

        const userTickets = TicketManager.getInstance().getTicketsByUser(userId);
        if (userTickets.length === 0) {
            const ticket = TicketManager.getInstance().createTicket(userId, message.substring(0, 50));
            session.ticketId = ticket.id;
        } else {
            session.ticketId = userTickets[userTickets.length - 1].id;
        }

        const msg: Message = {
            id: `msg_${Date.now()}`, ticketId: session.ticketId!,
            author: userId, content: message, sentiment: 0, timestamp: Date.now()
        };
        for (const obs of this.observers) obs.onMessageReceived(msg);
        TicketManager.getInstance().addMessage(session.ticketId!, msg);

        const resp = this.pipeline.process(message, session);

        if (resp.needsEscalation) {
            const ticket = TicketManager.getInstance().getTicket(session.ticketId!);
            if (ticket) {
                for (const obs of this.observers) obs.onEscalation(ticket);
                this.escalationChain.handle(ticket);
            }
        }
        return resp;
    }
}

// ---------------------------------------------------------------------------
// Demo
// ---------------------------------------------------------------------------
const idx = KnowledgeIndex.getInstance();
idx.indexArticle({ id: 'KB-1', title: 'Password Reset', body: 'To reset your password, go to Settings > Security > Reset Password. Follow the email link.', source: 'KB', embedding: [], popularity: 85 });
idx.indexArticle({ id: 'KB-2', title: 'Billing Inquiry', body: 'Billing questions? Check your invoice under Account > Billing > Invoices.', source: 'KB', embedding: [], popularity: 72 });
idx.indexArticle({ id: 'TKT-100', title: 'Login Error 500', body: 'User reported 500 error on login. Fixed by clearing session cache.', source: 'TICKET', embedding: [], popularity: 45 });

const pipeline = new SupportPipeline(new HybridRetrieval());
const bot = new BotHandler(0.6);
const l1 = new Level1Handler();
const l2 = new Level2Handler();
const eng = new EngineeringHandler();
l2.setNext(eng);
l1.setNext(l2);
bot.setNext(l1);

const supportBot = new SupportBot(pipeline, bot);

supportBot.handle('user1', 'How do I reset my password?');
console.log('---');
supportBot.handle('user1', 'I keep getting a 500 error when I try to log in. This is critical!');
console.log('---');
supportBot.handle('user2', 'Hello');
```

---

## Section 7: Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant SupportBot as SupportBot (Facade)
    participant Pipeline as SupportPipeline (Template)
    participant Retriever as HybridRetrieval (Strategy)
    participant Index as KnowledgeIndex (Singleton)
    participant Proxy as KnowledgeBaseProxy (Proxy)
    participant SM as TicketStateMachine (State)
    participant Chain as EscalationChain (CoR)
    participant SLA as SLAWatcher (Observer)
    participant Sentiment as SentimentMonitor (Observer)
    participant Analytics as AnalyticsTracker (Observer)

    User->>SupportBot: handle(userId, message)
    SupportBot->>SupportBot: createTicket() or get existing

    SupportBot->>SLA: onTicketCreated(ticket)
    SupportBot->>Sentiment: onMessageReceived(msg)

    SupportBot->>Pipeline: process(message, session)
    Pipeline->>Pipeline: classifyIntent(message)
    Pipeline->>Retriever: retrieve(query, topK=3)
    Retriever->>Index: searchByText(query)
    Index->>Proxy: getArticle / search
    Proxy-->>Index: cached or fresh article
    Index-->>Retriever: KnowledgeArticle[]
    Retriever-->>Pipeline: fused results

    Pipeline->>Pipeline: generateResponse(intent, articles)
    alt greeting
        Pipeline-->>SupportBot: greeting response
    else no articles found
        Pipeline-->>SupportBot: escalation needed, low confidence
    else articles found
        Pipeline-->>SupportBot: answer from KB with articles
    end

    SupportBot->>SupportBot: check needsEscalation
    alt escalation needed
        SupportBot->>SLA: onEscalation(ticket)
        SupportBot->>Analytics: onEscalation(ticket)
        SupportBot->>Chain: handle(ticket)
        Chain->>Chain: BotHandler → L1 → L2 → Engineering
        Chain-->>SupportBot: ticket resolved or assigned
        SupportBot->>SM: transition(state)
        SM-->>SupportBot: new state
    end

    SupportBot-->>User: response text
    User->>SupportBot: follow-up message
    SupportBot->>Pipeline: process with session context
    Pipeline->>Retriever: retrieve (with conversation context)
    Note over Pipeline,Retriever: Multi-turn conversation memory

    User->>SupportBot: rate / feedback
    SupportBot->>Analytics: onTicketResolved(ticket)
    SupportBot->>SLA: onTicketResolved(ticket) — check SLA met/breached
    SLA-->>SupportBot: SLA status
```

---

## Section 8: Extensibility

| Extension Point | Mechanism | Example |
|----------------|-----------|---------|
| New retrieval strategy | Implement `RetrievalStrategy` interface | BM25, neural reranking, hybrid fusion |
| New escalation tier | Extend `EscalationHandler` and add to chain | ManagerHandler before Engineering |
| New ticket state | Add value to `TicketState` enum + update transition map | ON_HOLD, AWAITING_CUSTOMER |
| New ticket operation | Implement `TicketOperation` interface | MergeTicketOp, SplitTicketOp |
| New observer | Implement `TicketObserver` interface | CSAT score tracker, real-time dashboard |
| New knowledge source | Add source-specific retriever | ConfluenceRetrieval, ZendeskRetrieval |
| Sentiment model upgrade | Replace logic in `SentimentMonitor.onMessageReceived` | ML model call vs keyword matching |
| SLA policy change | Update `SLAWatcher` conditions | Different deadlines per priority |
| Response generation | Override `generateResponse` in pipeline subclass | Agent response suggestions, email templates |
| Feedback loop | Add batch processor in `SupportBot` | Re-index KB based on resolved ticket patterns |
---
