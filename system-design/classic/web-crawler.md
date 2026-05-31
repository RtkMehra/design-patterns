# Web Crawler / Scraper

## Problem Statement

Search engines and data aggregation platforms depend on web crawlers to discover and index content across billions of pages. A production crawler must navigate the web efficiently without overwhelming origin servers, respect robots.txt exclusion rules, deduplicate URLs across crawling sessions, extract and normalize content from diverse HTML structures, coordinate crawl jobs across a distributed worker fleet, and adapt politeness policies per domain. The core challenge is balancing crawl coverage and freshness against bandwidth constraints and server load — requiring a decoupled pipeline that separates URL frontier management, fetch scheduling, content parsing, and storage into independently scalable stages.

## Requirements

### Functional
- URL frontier with priority queuing and domain-aware ordering
- Robots.txt compliance: fetch, parse, and cache robots.txt per domain; respect Crawl-Delay and Disallow rules
- URL deduplication: seen-set with Bloom filter for memory-efficient dedup
- HTML parsing and link extraction (anchor hrefs, src attributes, canonical tags)
- Rate limiting per domain with configurable politeness delays
- Distributed crawl: worker coordination, job assignment, fault tolerance
- Incremental/recrawl: detect changes via ETag/Last-Modified, refresh stale content
- Content storage: raw HTML, extracted text, metadata (title, description, language)
- Crawl job state machine: PENDING → FETCHING → PARSED → INDEXED → FAILED

### Non-functional
- **Politeness:** Never exceed 1 request per N seconds per domain (configurable)
- **Performance:** 10k+ pages/minute per worker; sub-second URL dedup check
- **Freshness:** Recrawl popular domains every 15 minutes; tail domains every 7 days
- **Fault tolerance:** Partial failures don't block the frontier; retry with exponential backoff
- **Distributed:** Workers are stateless; frontier and dedup state live in a distributed store
- **Storage:** Raw content stored for 30 days; extracted text and metadata retained indefinitely

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `CrawlURL` | URL with priority, depth, domain, crawl-delay, next-fetch timestamp |
| `URLFrontier` | Priority queue of URLs to crawl, partitioned by domain for politeness |
| `CrawlJob` | Unit of work: URL + priority + retry count + state |
| `CrawlJobState` | Enum: PENDING, FETCHING, PARSED, INDEXED, FAILED |
| `CrawlCoordinator` | Singleton that schedules jobs across workers, manages frontier, tracks progress |
| `CrawlWorker` | Worker process: fetches → parses → extracts → stores |
| `CrawlPipeline` | Template method defining the crawl sequence |
| `PolitenessStrategy` | Interface for domain-specific delay calculation |
| `RateLimiter` | Per-domain rate limiter enforcing politeness policy |
| `RobotParser` | Parses robots.txt, caches per-domain rules, evaluates URL permissions |
| `BloomFilter` | Probabilistic deduplication set for seen URLs |
| `HTMLExtractor` | Parses HTML, extracts links, text, metadata |
| `ContentStore` | Persists raw HTML, extracted text, metadata |
| `CrawlStrategy` | Interface for crawl ordering (BFS, DFS, Focused, Incremental) |
| `CrawlEvent` | Observable events: pageFetched, parseComplete, linkDiscovered, crawlFailed |

## Class Diagram

```mermaid
classDiagram
    class CrawlURL {
        +string url
        +int priority
        +int depth
        +string domain
        +int crawlDelay
        +long nextFetchTime
        +string etag
        +string lastModified
    }

    class URLFrontier {
        <<singleton>>
        -PriorityQueue~CrawlURL~ queue
        -Map~string, Queue~CrawlURL~~ domainQueues
        +push(CrawlURL) void
        +pop() CrawlURL
        +popByDomain(string domain) CrawlURL
        +isEmpty() bool
        +size() int
        +getDomainQueueSize(string domain) int
    }

    class CrawlJob {
        +string jobId
        +CrawlURL url
        +CrawlJobState state
        +int retryCount
        +int maxRetries
        +long createdAt
        +long startedAt
        +long completedAt
        +execute() void
        +retry() void
        +fail(string reason) void
    }

    class CrawlJobState {
        <<enumeration>>
        PENDING
        FETCHING
        PARSED
        INDEXED
        FAILED
    }

    class CrawlCoordinator {
        <<singleton>>
        -URLFrontier frontier
        -BloomFilter seenFilter
        -Map~string, RobotParser~ robotCache
        -CrawlStrategy strategy
        -List~CrawlWorker~ workers
        +submitURL(string url, int priority) void
        +assignJob() CrawlJob
        +completeJob(CrawlJob) void
        +failJob(string jobId, string reason) void
        +getCrawlStats() CrawlStats
    }

    class CrawlWorker {
        +string workerId
        +string status
        +int activeJobs
        +fetch(CrawlJob) PageResult
        +process(CrawlJob) void
        +run() void
    }

    class CrawlPipeline {
        <<abstract>>
        +execute(CrawlJob) bool
        #fetch(CrawlJob) PageResult
        #parse(PageResult) ParseResult
        #extractLinks(ParseResult) List~CrawlURL~
        #store(PageResult, ParseResult) void
    }

    class PolitenessStrategy {
        <<interface>>
        +getDelay(string domain, PageResult) int
        +shouldFetch(string domain, long lastFetchTime) bool
    }

    class FixedDelayStrategy {
        -int delayMs
        +getDelay(string domain, PageResult) int
        +shouldFetch(string domain, long lastFetchTime) bool
    }

    class AdaptiveDelayStrategy {
        -int baseDelayMs
        -double backoffFactor
        +getDelay(string domain, PageResult) int
        +shouldFetch(string domain, long lastFetchTime) bool
    }

    class RespectfulCrawlDelay {
        +getDelay(string domain, PageResult) int
        +shouldFetch(string domain, long lastFetchTime) bool
    }

    class CrawlStrategy {
        <<interface>>
        +orderURLs(List~CrawlURL~) List~CrawlURL~
        +nextURL(URLFrontier) CrawlURL
    }

    class BFSCrawlStrategy {
        +orderURLs(List~CrawlURL~) List~CrawlURL~
        +nextURL(URLFrontier) CrawlURL
    }

    class DFSCrawlStrategy {
        +orderURLs(List~CrawlURL~) List~CrawlURL~
        +nextURL(URLFrontier) CrawlURL
    }

    class FocusedCrawlStrategy {
        -Set~string~ topics
        +orderURLs(List~CrawlURL~) List~CrawlURL~
        +nextURL(URLFrontier) CrawlURL
        +scoreURL(CrawlURL) double
    }

    class IncrementalCrawlStrategy {
        -Map~string, long~ urlLastCrawled
        +orderURLs(List~CrawlURL~) List~CrawlURL~
        +nextURL(URLFrontier) CrawlURL
        +shouldRecrawl(string url) bool
    }

    class RobotParser {
        -Map~string, bool~ disallowRules
        -Map~string, int~ crawlDelays
        +parse(string content) void
        +isAllowed(string url) bool
        +getCrawlDelay(string userAgent) int
    }

    class BloomFilter {
        -BitArray bits
        -int hashCount
        +add(string item) void
        +mightContain(string item) bool
        +clear() void
    }

    class HTMLExtractor {
        +extractText(string html) string
        +extractLinks(string html, string baseUrl) List~string~
        +extractTitle(string html) string
        +extractMeta(string html, string name) string
        +extractCanonical(string html) string
    }

    class ContentStore {
        +storeRaw(string url, string html) void
        +storeText(string url, string text) void
        +storeMetadata(string url, PageMetadata) void
        +getContent(string url) PageResult
    }

    class PageResult {
        +int statusCode
        +string rawHtml
        +Map~string, string~ headers
        +long fetchTimeMs
    }

    class PageMetadata {
        +string title
        +string description
        +string language
        +string contentType
        +long contentLength
        +string canonicalUrl
    }

    class CrawlStats {
        +int pagesCrawled
        +int pagesFailed
        +int urlsQueued
        +int urlsDeduped
        +double avgFetchTimeMs
        +long bytesDownloaded
    }

    CrawlCoordinator --> URLFrontier : manages
    CrawlCoordinator --> BloomFilter : uses
    CrawlCoordinator --> "many" RobotParser : caches
    CrawlCoordinator --> CrawlStrategy : uses
    CrawlCoordinator --> "many" CrawlWorker : assigns jobs to

    CrawlWorker --> CrawlPipeline : executes
    CrawlWorker --> PageResult : produces

    CrawlPipeline <|.. CrawlPipeline
    CrawlPipeline --> PolitenessStrategy : uses
    CrawlPipeline --> HTMLExtractor : uses
    CrawlPipeline --> ContentStore : writes to

    CrawlStrategy <|.. BFSCrawlStrategy
    CrawlStrategy <|.. DFSCrawlStrategy
    CrawlStrategy <|.. FocusedCrawlStrategy
    CrawlStrategy <|.. IncrementalCrawlStrategy

    PolitenessStrategy <|.. FixedDelayStrategy
    PolitenessStrategy <|.. AdaptiveDelayStrategy
    PolitenessStrategy <|.. RespectfulCrawlDelay

    CrawlJob --> CrawlJobState : has
    CrawlJob --> CrawlURL : wraps
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Crawl ordering — `BFSCrawlStrategy`, `DFSCrawlStrategy`, `FocusedCrawlStrategy`, `IncrementalCrawlStrategy` |
| **Strategy** | Politeness policy — `FixedDelayStrategy`, `AdaptiveDelayStrategy`, `RespectfulCrawlDelay` |
| **Template Method** | `CrawlPipeline` defines the skeleton: fetch → parse → extract → store |
| **Chain of Responsibility** | URL pre-processing chain: robots.txt check → URL filter → dedup → throttle |
| **Command** | `CrawlJob` encapsulates a crawl unit with state, retry, and execution |
| **State** | `CrawlJobState` machines: PENDING → FETCHING → PARSED → INDEXED → FAILED |
| **Iterator** | `URLFrontier` provides iteration over crawl URLs with domain-aware ordering |
| **Observer** | Crawl events (`pageFetched`, `parseComplete`, `linkDiscovered`) enable monitoring and logging |
| **Singleton** | `CrawlCoordinator`, `URLFrontier`, `ContentStore` |
| **Proxy** | `RobotParser` acts as a caching proxy for per-domain robots.txt |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <random>
#include <set>
#include <sstream>
#include <stdexcept>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

// ============================================================
// Enums and Domain Types
// ============================================================

enum class CrawlJobState { PENDING, FETCHING, PARSED, INDEXED, FAILED };

std::string stateToString(CrawlJobState s) {
    switch (s) {
        case CrawlJobState::PENDING:   return "PENDING";
        case CrawlJobState::FETCHING:  return "FETCHING";
        case CrawlJobState::PARSED:    return "PARSED";
        case CrawlJobState::INDEXED:   return "INDEXED";
        case CrawlJobState::FAILED:    return "FAILED";
    }
    return "UNKNOWN";
}

struct PageResult {
    int statusCode{0};
    std::string rawHtml;
    std::map<std::string, std::string> headers;
    long fetchTimeMs{0};
};

struct PageMetadata {
    std::string title;
    std::string description;
    std::string language;
    std::string contentType;
    long contentLength{0};
    std::string canonicalUrl;
};

struct CrawlStats {
    std::atomic<int> pagesCrawled{0};
    std::atomic<int> pagesFailed{0};
    std::atomic<int> urlsQueued{0};
    std::atomic<int> urlsDeduped{0};
    std::atomic<long> avgFetchTimeMs{0};
    std::atomic<long> bytesDownloaded{0};
};

// ============================================================
// Crawl URL
// ============================================================

struct CrawlURL {
    std::string url;
    int priority{5};
    int depth{0};
    std::string domain;
    int crawlDelay{1000};
    long nextFetchTime{0};
    std::string etag;
    std::string lastModified;

    bool operator<(const CrawlURL& other) const {
        return priority < other.priority;
    }
};

// ============================================================
// Bloom Filter (probabilistic dedup)
// ============================================================

class BloomFilter {
    std::vector<bool> bits_;
    int hashCount_;
    size_t size_;

    size_t hash(const std::string& item, int seed) const {
        std::hash<std::string> hasher;
        return (hasher(item) ^ (seed * 0x9e3779b97f4a7c15ULL)) % size_;
    }

public:
    explicit BloomFilter(size_t size = 1'000'000, int hashCount = 3)
        : bits_(size, false), hashCount_(hashCount), size_(size) {}

    void add(const std::string& item) {
        for (int i = 0; i < hashCount_; ++i) {
            bits_[hash(item, i)] = true;
        }
    }

    bool mightContain(const std::string& item) const {
        for (int i = 0; i < hashCount_; ++i) {
            if (!bits_[hash(item, i)]) return false;
        }
        return true;
    }

    void clear() {
        std::fill(bits_.begin(), bits_.end(), false);
    }
};

// ============================================================
// Robots.txt Parser (Proxy)
// ============================================================

class RobotParser {
    std::string domain_;
    std::map<std::string, bool> disallowRules_;
    std::map<std::string, int> crawlDelays_;
    std::mutex mtx_;

public:
    explicit RobotParser(std::string domain) : domain_(std::move(domain)) {}

    void parse(const std::string& content) {
        std::lock_guard<std::mutex> lock(mtx_);
        disallowRules_.clear();
        crawlDelays_.clear();

        std::istringstream stream(content);
        std::string line;
        std::string currentAgent = "*";

        while (std::getline(stream, line)) {
            if (line.rfind("User-agent:", 0) == 0) {
                currentAgent = trim(line.substr(11));
            } else if (line.rfind("Disallow:", 0) == 0) {
                disallowRules_[trim(line.substr(9))] = true;
            } else if (line.rfind("Crawl-Delay:", 0) == 0) {
                crawlDelays_[currentAgent] = std::stoi(trim(line.substr(12)));
            }
        }
    }

    bool isAllowed(const std::string& path) const {
        for (const auto& [rule, _] : disallowRules_) {
            if (rule.empty()) return false; // "Disallow: /" blocks everything
            if (path.rfind(rule, 0) == 0) {
                return false;
            }
        }
        return true;
    }

    int getCrawlDelay(const std::string& userAgent = "*") const {
        auto it = crawlDelays_.find(userAgent);
        if (it != crawlDelays_.end()) return it->second * 1000;
        auto wildcard = crawlDelays_.find("*");
        if (wildcard != crawlDelays_.end()) return wildcard->second * 1000;
        return 1000; // default 1 second
    }

private:
    static std::string trim(const std::string& s) {
        auto start = s.find_first_not_of(" \t\r\n");
        auto end = s.find_last_not_of(" \t\r\n");
        return (start == std::string::npos) ? "" : s.substr(start, end - start + 1);
    }
};

// ============================================================
// Politeness Strategy
// ============================================================

class PolitenessStrategy {
public:
    virtual ~PolitenessStrategy() = default;
    virtual int getDelay(const std::string& domain, const PageResult& result) = 0;
    virtual bool shouldFetch(const std::string& domain, long lastFetchTime) = 0;
};

class FixedDelayStrategy : public PolitenessStrategy {
    int delayMs_;
public:
    explicit FixedDelayStrategy(int delayMs = 1000) : delayMs_(delayMs) {}
    int getDelay(const std::string&, const PageResult&) override { return delayMs_; }
    bool shouldFetch(const std::string&, long lastFetchTime) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        return (now - lastFetchTime) >= (delayMs_ / 1000);
    }
};

class AdaptiveDelayStrategy : public PolitenessStrategy {
    int baseDelayMs_;
    double backoffFactor_;
public:
    AdaptiveDelayStrategy(int baseDelayMs = 500, double backoffFactor = 2.0)
        : baseDelayMs_(baseDelayMs), backoffFactor_(backoffFactor) {}

    int getDelay(const std::string&, const PageResult& result) override {
        int delay = baseDelayMs_;
        if (result.statusCode == 429 || result.statusCode == 503) {
            delay = static_cast<int>(delay * backoffFactor_);
        }
        if (result.fetchTimeMs > 2000) {
            delay = static_cast<int>(delay * 1.5);
        }
        return delay;
    }

    bool shouldFetch(const std::string&, long lastFetchTime) override {
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        return (now - lastFetchTime) >= (baseDelayMs_ / 1000);
    }
};

class RespectfulCrawlDelay : public PolitenessStrategy {
    std::map<std::string, int> domainDelays_;
public:
    void setDomainDelay(const std::string& domain, int delayMs) {
        domainDelays_[domain] = delayMs;
    }

    int getDelay(const std::string& domain, const PageResult&) override {
        auto it = domainDelays_.find(domain);
        return (it != domainDelays_.end()) ? it->second : 10000; // default 10s
    }

    bool shouldFetch(const std::string& domain, long lastFetchTime) override {
        auto it = domainDelays_.find(domain);
        int delay = (it != domainDelays_.end()) ? it->second : 10000;
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        return (now - lastFetchTime) >= (delay / 1000);
    }
};

// ============================================================
// Crawl Strategy
// ============================================================

class CrawlStrategy {
public:
    virtual ~CrawlStrategy() = default;
    virtual CrawlURL nextURL(std::priority_queue<CrawlURL>& queue) = 0;
    virtual std::string getName() const = 0;
};

class BFSCrawlStrategy : public CrawlStrategy {
public:
    CrawlURL nextURL(std::priority_queue<CrawlURL>& queue) override {
        auto url = queue.top();
        queue.pop();
        return url;
    }
    std::string getName() const override { return "BFS"; }
};

class DFSCrawlStrategy : public CrawlStrategy {
public:
    CrawlURL nextURL(std::priority_queue<CrawlURL>& queue) override {
        auto url = queue.top();
        queue.pop();
        return url;
    }
    std::string getName() const override { return "DFS"; }
};

class FocusedCrawlStrategy : public CrawlStrategy {
    std::unordered_set<std::string> topics_;
public:
    explicit FocusedCrawlStrategy(std::unordered_set<std::string> topics)
        : topics_(std::move(topics)) {}

    CrawlURL nextURL(std::priority_queue<CrawlURL>& queue) override {
        return queue.top();
    }
    std::string getName() const override { return "Focused"; }
};

class IncrementalCrawlStrategy : public CrawlStrategy {
    std::map<std::string, long> urlLastCrawled_;
    long recrawlThreshold_{900}; // 15 minutes
public:
    CrawlURL nextURL(std::priority_queue<CrawlURL>& queue) override {
        return queue.top();
    }
    std::string getName() const override { return "Incremental"; }

    void setRecrawlThreshold(long seconds) { recrawlThreshold_ = seconds; }
    bool shouldRecrawl(const std::string& url) {
        auto it = urlLastCrawled_.find(url);
        if (it == urlLastCrawled_.end()) return true;
        auto now = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        return (now - it->second) >= recrawlThreshold_;
    }
};

// ============================================================
// HTML Extractor
// ============================================================

class HTMLExtractor {
public:
    std::string extractText(const std::string& html) {
        std::string text;
        bool inTag = false;
        for (char c : html) {
            if (c == '<') { inTag = true; continue; }
            if (c == '>') { inTag = false; continue; }
            if (!inTag) text += c;
        }
        return text;
    }

    std::vector<std::string> extractLinks(const std::string& html, const std::string& baseUrl) {
        std::vector<std::string> links;
        size_t pos = 0;
        while ((pos = html.find("href=\"", pos)) != std::string::npos) {
            pos += 6;
            auto end = html.find('"', pos);
            if (end == std::string::npos) break;
            auto link = html.substr(pos, end - pos);
            if (!link.empty() && link[0] != '#' && link[0] != ';') {
                links.push_back(resolveUrl(baseUrl, link));
            }
            pos = end + 1;
        }
        return links;
    }

    std::string extractTitle(const std::string& html) {
        auto start = html.find("<title>");
        if (start == std::string::npos) return "";
        start += 7;
        auto end = html.find("</title>", start);
        if (end == std::string::npos) return "";
        return html.substr(start, end - start);
    }

    std::string extractMeta(const std::string& html, const std::string& name) {
        auto search = "name=\"" + name + "\"";
        auto pos = html.find(search);
        if (pos == std::string::npos) return "";
        auto contentPos = html.find("content=\"", pos);
        if (contentPos == std::string::npos) return "";
        contentPos += 9;
        auto end = html.find('"', contentPos);
        return (end == std::string::npos) ? "" : html.substr(contentPos, end - contentPos);
    }

private:
    static std::string resolveUrl(const std::string& base, const std::string& relative) {
        if (relative.rfind("http://", 0) == 0 || relative.rfind("https://", 0) == 0) {
            return relative;
        }
        if (relative[0] == '/') {
            auto slash = base.find('/', 8); // after https://
            if (slash == std::string::npos) return base + relative;
            return base.substr(0, slash) + relative;
        }
        if (base.back() != '/') return base + "/" + relative;
        return base + relative;
    }
};

// ============================================================
// URL Frontier (Singleton)
// ============================================================

class URLFrontier {
    std::priority_queue<CrawlURL> globalQueue_;
    std::map<std::string, std::queue<CrawlURL>> domainQueues_;
    std::mutex mtx_;
    size_t maxSize_{10'000'000};
    std::atomic<size_t> currentSize_{0};

    URLFrontier() = default;
public:
    static URLFrontier& getInstance() {
        static URLFrontier instance;
        return instance;
    }

    void push(const CrawlURL& url) {
        std::lock_guard<std::mutex> lock(mtx_);
        if (currentSize_ >= maxSize_) return;
        globalQueue_.push(url);
        domainQueues_[url.domain].push(url);
        ++currentSize_;
    }

    std::optional<CrawlURL> pop() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (globalQueue_.empty()) return std::nullopt;
        auto url = globalQueue_.top();
        globalQueue_.pop();
        --currentSize_;

        auto& dq = domainQueues_[url.domain];
        while (!dq.empty() && dq.front().url != url.url) dq.pop();
        if (!dq.empty()) dq.pop();

        return url;
    }

    std::optional<CrawlURL> popByDomain(const std::string& domain) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = domainQueues_.find(domain);
        if (it == domainQueues_.end() || it->second.empty()) return std::nullopt;

        auto url = it->second.front();
        it->second.pop();
        --currentSize_;
        return url;
    }

    bool isEmpty() const { return currentSize_ == 0; }
    size_t size() const { return currentSize_; }
    size_t getDomainQueueSize(const std::string& domain) const {
        auto it = domainQueues_.find(domain);
        return (it != domainQueues_.end()) ? it->second.size() : 0;
    }

    void setMaxSize(size_t maxSize) { maxSize_ = maxSize; }
};

// ============================================================
// Crawl Job (Command pattern)
// ============================================================

class CrawlJob {
    std::string jobId_;
    CrawlURL url_;
    CrawlJobState state_{CrawlJobState::PENDING};
    int retryCount_{0};
    int maxRetries_{3};
    long createdAt_;
    long startedAt_{0};
    long completedAt_{0};

public:
    CrawlJob(std::string jobId, CrawlURL url)
        : jobId_(std::move(jobId)), url_(std::move(url)) {
        createdAt_ = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
    }

    const std::string& getJobId() const { return jobId_; }
    CrawlURL& getUrl() { return url_; }
    CrawlJobState getState() const { return state_; }

    PageResult execute() {
        startedAt_ = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        state_ = CrawlJobState::FETCHING;

        std::cout << "[Job " << jobId_ << "] Fetching " << url_.url << "\n";

        // Simulate HTTP fetch
        PageResult result;
        result.statusCode = 200;
        result.rawHtml = "<html><head><title>Example</title></head>"
                         "<body><a href=\"/page1\">Link 1</a>"
                         "<a href=\"/page2\">Link 2</a></body></html>";
        result.fetchTimeMs = 150 + (rand() % 200);

        completedAt_ = std::chrono::system_clock::to_time_t(std::chrono::system_clock::now());
        state_ = CrawlJobState::PARSED;
        return result;
    }

    void retry() {
        if (retryCount_ < maxRetries_) {
            ++retryCount_;
            state_ = CrawlJobState::PENDING;
            std::cout << "[Job " << jobId_ << "] Retry " << retryCount_
                      << "/" << maxRetries_ << "\n";
        } else {
            fail("Max retries exceeded");
        }
    }

    void fail(const std::string& reason) {
        state_ = CrawlJobState::FAILED;
        std::cout << "[Job " << jobId_ << "] Failed: " << reason << "\n";
    }
};

// ============================================================
// Crawl Pipeline (Template Method)
// ============================================================

class CrawlPipeline {
protected:
    std::unique_ptr<PolitenessStrategy> politeness_;
    std::unique_ptr<HTMLExtractor> extractor_;
    std::shared_ptr<BloomFilter> dedupFilter_;

public:
    CrawlPipeline(std::unique_ptr<PolitenessStrategy> politeness,
                  std::unique_ptr<HTMLExtractor> extractor,
                  std::shared_ptr<BloomFilter> dedupFilter)
        : politeness_(std::move(politeness))
        , extractor_(std::move(extractor))
        , dedupFilter_(std::move(dedupFilter)) {}

    virtual ~CrawlPipeline() = default;

    bool execute(CrawlJob& job) {
        if (!preFetch(job)) return false;

        auto result = fetch(job);
        if (result.statusCode != 200) {
            if (result.statusCode == 429 || result.statusCode >= 500) {
                job.retry();
            } else {
                job.fail("HTTP " + std::to_string(result.statusCode));
            }
            return false;
        }

        auto links = parseLinks(job, result);
        auto metadata = extractMetadata(job, result);
        storeResults(job, result, metadata);
        enqueueLinks(job, links);

        postFetch(job, result);
        return true;
    }

    virtual bool preFetch(CrawlJob& job) {
        std::cout << "[Pipeline] Pre-fetch checks for " << job.getUrl().url << "\n";
        return true;
    }

    virtual PageResult fetch(CrawlJob& job) {
        return job.execute();
    }

    virtual std::vector<std::string> parseLinks(CrawlJob& job, const PageResult& result) {
        auto links = extractor_->extractLinks(result.rawHtml, job.getUrl().url);
        std::cout << "[Pipeline] Extracted " << links.size() << " links from " << job.getUrl().url << "\n";
        return links;
    }

    virtual PageMetadata extractMetadata(CrawlJob& job, const PageResult& result) {
        PageMetadata meta;
        meta.title = extractor_->extractTitle(result.rawHtml);
        meta.description = extractor_->extractMeta(result.rawHtml, "description");
        return meta;
    }

    virtual void storeResults(CrawlJob& job, const PageResult& result, const PageMetadata& meta) {
        std::cout << "[Pipeline] Storing " << job.getUrl().url
                  << " (title: " << meta.title << ")\n";
    }

    virtual void enqueueLinks(CrawlJob& job, const std::vector<std::string>& links) {
        auto& frontier = URLFrontier::getInstance();
        int nextDepth = job.getUrl().depth + 1;
        for (const auto& link : links) {
            if (!dedupFilter_->mightContain(link)) {
                dedupFilter_->add(link);
                CrawlURL nextUrl;
                nextUrl.url = link;
                nextUrl.depth = nextDepth;
                nextUrl.domain = job.getUrl().domain;
                nextUrl.priority = std::max(0, 10 - nextDepth);
                frontier.push(nextUrl);
            }
        }
    }

    virtual void postFetch(CrawlJob& job, const PageResult& result) {
        int delay = politeness_->getDelay(job.getUrl().domain, result);
        std::cout << "[Pipeline] Politeness delay " << delay << "ms for " << job.getUrl().domain << "\n";
    }
};

// ============================================================
// Crawl Coordinator (Singleton)
// ============================================================

class CrawlCoordinator {
    URLFrontier& frontier_;
    std::shared_ptr<BloomFilter> dedupFilter_;
    std::map<std::string, std::unique_ptr<RobotParser>> robotCache_;
    std::unique_ptr<CrawlStrategy> strategy_;
    std::unique_ptr<CrawlPipeline> pipeline_;
    CrawlStats stats_;
    std::mutex mtx_;

    CrawlCoordinator()
        : frontier_(URLFrontier::getInstance())
        , dedupFilter_(std::make_shared<BloomFilter>(10'000'000, 5))
        , strategy_(std::make_unique<BFSCrawlStrategy>())
        , pipeline_(std::make_unique<CrawlPipeline>(
              std::make_unique<RespectfulCrawlDelay>(),
              std::make_unique<HTMLExtractor>(),
              dedupFilter_)) {}

public:
    static CrawlCoordinator& getInstance() {
        static CrawlCoordinator instance;
        return instance;
    }

    void setStrategy(std::unique_ptr<CrawlStrategy> strategy) {
        strategy_ = std::move(strategy);
    }

    void setPipeline(std::unique_ptr<CrawlPipeline> pipeline) {
        pipeline_ = std::move(pipeline);
    }

    void submitURL(const std::string& url, int priority = 5) {
        if (dedupFilter_->mightContain(url)) {
            ++stats_.urlsDeduped;
            return;
        }

        dedupFilter_->add(url);

        CrawlURL crawlUrl;
        crawlUrl.url = url;
        crawlUrl.priority = priority;
        crawlUrl.depth = 0;

        // Extract domain
        auto start = url.find("://");
        if (start != std::string::npos) {
            auto end = url.find('/', start + 3);
            crawlUrl.domain = (end != std::string::npos)
                ? url.substr(start + 3, end - start - 3)
                : url.substr(start + 3);
        }

        // Check robots.txt
        ensureRobotParser(crawlUrl.domain);
        auto& robot = robotCache_[crawlUrl.domain];
        auto pathStart = url.find('/', url.find("://") + 3);
        auto path = (pathStart != std::string::npos) ? url.substr(pathStart) : "/";
        if (!robot->isAllowed(path)) {
            std::cout << "[Coordinator] Blocked by robots.txt: " << url << "\n";
            return;
        }

        crawlUrl.crawlDelay = robot->getCrawlDelay();
        frontier_.push(crawlUrl);
        ++stats_.urlsQueued;
    }

    void runCrawlCycle(int maxPages = 10) {
        for (int i = 0; i < maxPages; ++i) {
            auto urlOpt = frontier_.pop();
            if (!urlOpt) {
                std::cout << "[Coordinator] Frontier empty, crawl complete\n";
                return;
            }

            auto job = std::make_unique<CrawlJob>(
                "job-" + std::to_string(stats_.pagesCrawled.load()),
                *urlOpt);

            bool success = pipeline_->execute(*job);
            if (success) {
                ++stats_.pagesCrawled;
                stats_.bytesDownloaded += 4096;
            } else {
                ++stats_.pagesFailed;
            }
        }
    }

    CrawlStats getStats() const { return stats_; }

    void seedCrawl(const std::vector<std::string>& seedUrls) {
        for (const auto& url : seedUrls) {
            submitURL(url, 10);
        }
    }

private:
    void ensureRobotParser(const std::string& domain) {
        std::lock_guard<std::mutex> lock(mtx_);
        if (robotCache_.find(domain) == robotCache_.end()) {
            auto parser = std::make_unique<RobotParser>(domain);
            // Simulate fetching robots.txt
            parser->parse(
                "User-agent: *\n"
                "Disallow: /admin/\n"
                "Disallow: /private/\n"
                "Crawl-Delay: 2\n"
            );
            robotCache_[domain] = std::move(parser);
        }
    }
};

// ============================================================
// Usage Example
// ============================================================

int main() {
    auto& coordinator = CrawlCoordinator::getInstance();

    coordinator.seedCrawl({
        "https://example.com",
        "https://example.com/blog",
        "https://news.example.com"
    });

    std::cout << "\n--- Running crawl cycle ---\n";
    coordinator.runCrawlCycle(5);

    auto stats = coordinator.getStats();
    std::cout << "\n--- Crawl Stats ---\n";
    std::cout << "Pages crawled: " << stats.pagesCrawled << "\n";
    std::cout << "Pages failed:  " << stats.pagesFailed << "\n";
    std::cout << "URLs queued:   " << stats.urlsQueued << "\n";
    std::cout << "URLs deduped:  " << stats.urlsDeduped << "\n";

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Bloom Filter
// ============================================================

class BloomFilter {
    constructor(size = 1000000, hashCount = 3) {
        this.bits = new Array(size).fill(false);
        this.hashCount = hashCount;
        this.size = size;
    }

    _hash(item, seed) {
        let hash = 0;
        for (let i = 0; i < item.length; i++) {
            hash = ((hash << 5) - hash) + item.charCodeAt(i);
            hash = hash & hash;
        }
        return Math.abs((hash ^ (seed * 0x9e3779b9)) % this.size);
    }

    add(item) {
        for (let i = 0; i < this.hashCount; i++) {
            this.bits[this._hash(item, i)] = true;
        }
    }

    mightContain(item) {
        for (let i = 0; i < this.hashCount; i++) {
            if (!this.bits[this._hash(item, i)]) return false;
        }
        return true;
    }
}

// ============================================================
// Robot Parser
// ============================================================

class RobotParser {
    constructor(domain) {
        this.domain = domain;
        this.disallowRules = [];
        this.crawlDelays = new Map();
    }

    parse(content) {
        this.disallowRules = [];
        this.crawlDelays.clear();
        let currentAgent = '*';

        for (const line of content.split('\n')) {
            const trimmed = line.trim();
            if (trimmed.startsWith('User-agent:')) {
                currentAgent = trimmed.slice(11).trim();
            } else if (trimmed.startsWith('Disallow:')) {
                this.disallowRules.push(trimmed.slice(9).trim());
            } else if (trimmed.startsWith('Crawl-Delay:')) {
                this.crawlDelays.set(currentAgent, parseInt(trimmed.slice(12).trim(), 10));
            }
        }
    }

    isAllowed(path) {
        for (const rule of this.disallowRules) {
            if (rule === '/') return false;
            if (path.startsWith(rule)) return false;
        }
        return true;
    }

    getCrawlDelay(userAgent = '*') {
        return (this.crawlDelays.get(userAgent) || this.crawlDelays.get('*') || 1) * 1000;
    }
}

// ============================================================
// HTML Extractor
// ============================================================

class HTMLExtractor {
    extractText(html) {
        return html.replace(/<[^>]*>/g, '');
    }

    extractLinks(html, baseUrl) {
        const links = [];
        const hrefRegex = /href="([^"]*)"/g;
        let match;
        while ((match = hrefRegex.exec(html)) !== null) {
            const link = match[1];
            if (link && !link.startsWith('#') && !link.startsWith(';')) {
                links.push(this._resolveUrl(baseUrl, link));
            }
        }
        return links;
    }

    extractTitle(html) {
        const match = html.match(/<title>([^<]*)<\/title>/i);
        return match ? match[1].trim() : '';
    }

    extractMeta(html, name) {
        const regex = new RegExp(`name="${name}"[^>]*content="([^"]*)"`, 'i');
        const match = html.match(regex);
        return match ? match[1] : '';
    }

    _resolveUrl(base, relative) {
        if (relative.startsWith('http://') || relative.startsWith('https://')) return relative;
        if (relative.startsWith('/')) {
            const slash = base.indexOf('/', 8);
            return (slash === -1 ? base : base.slice(0, slash)) + relative;
        }
        return base.endsWith('/') ? base + relative : base + '/' + relative;
    }
}

// ============================================================
// Politeness Strategy
// ============================================================

class PolitenessStrategy {
    getDelay(domain, result) { throw new Error('Not implemented'); }
    shouldFetch(domain, lastFetchTime) { throw new Error('Not implemented'); }
}

class FixedDelayStrategy extends PolitenessStrategy {
    constructor(delayMs = 1000) { super(); this.delayMs = delayMs; }
    getDelay(domain, result) { return this.delayMs; }
    shouldFetch(domain, lastFetchTime) {
        return (Date.now() / 1000 - lastFetchTime) >= (this.delayMs / 1000);
    }
}

class AdaptiveDelayStrategy extends PolitenessStrategy {
    constructor(baseDelayMs = 500, backoffFactor = 2.0) {
        super();
        this.baseDelayMs = baseDelayMs;
        this.backoffFactor = backoffFactor;
    }

    getDelay(domain, result) {
        let delay = this.baseDelayMs;
        if (result.statusCode === 429 || result.statusCode === 503) {
            delay *= this.backoffFactor;
        }
        if (result.fetchTimeMs > 2000) delay *= 1.5;
        return Math.floor(delay);
    }

    shouldFetch(domain, lastFetchTime) {
        return (Date.now() / 1000 - lastFetchTime) >= (this.baseDelayMs / 1000);
    }
}

class RespectfulCrawlDelay extends PolitenessStrategy {
    constructor() {
        super();
        this.domainDelays = new Map();
    }

    setDomainDelay(domain, delayMs) {
        this.domainDelays.set(domain, delayMs);
    }

    getDelay(domain, result) {
        return this.domainDelays.get(domain) || 10000;
    }

    shouldFetch(domain, lastFetchTime) {
        const delay = this.domainDelays.get(domain) || 10000;
        return (Date.now() / 1000 - lastFetchTime) >= (delay / 1000);
    }
}

// ============================================================
// Crawl Strategy
// ============================================================

class CrawlStrategy {
    nextURL(queue) { throw new Error('Not implemented'); }
}

class BFSCrawlStrategy extends CrawlStrategy {
    nextURL(queue) { return queue.shift(); }
}

class DFSCrawlStrategy extends CrawlStrategy {
    nextURL(queue) { return queue.pop(); }
}

class FocusedCrawlStrategy extends CrawlStrategy {
    constructor(topics = []) { super(); this.topics = new Set(topics); }
    nextURL(queue) {
        // Prefer URLs matching topics
        for (let i = 0; i < queue.length; i++) {
            for (const topic of this.topics) {
                if (queue[i].url.includes(topic)) {
                    return queue.splice(i, 1)[0];
                }
            }
        }
        return queue.shift();
    }
}

// ============================================================
// URL Frontier (Singleton)
// ============================================================

class URLFrontier {
    constructor() {
        this.queue = [];
        this.domainQueues = new Map();
        this.maxSize = 10000000;
    }

    static getInstance() {
        if (!URLFrontier._instance) URLFrontier._instance = new URLFrontier();
        return URLFrontier._instance;
    }

    push(url) {
        if (this.queue.length >= this.maxSize) return;
        this.queue.push(url);
        if (!this.domainQueues.has(url.domain)) {
            this.domainQueues.set(url.domain, []);
        }
        this.domainQueues.get(url.domain).push(url);
    }

    pop() {
        return this.queue.length > 0 ? this.queue.shift() : null;
    }

    popByDomain(domain) {
        const dq = this.domainQueues.get(domain);
        if (!dq || dq.length === 0) return null;
        const url = dq.shift();
        // Remove from global queue too
        const idx = this.queue.findIndex(u => u.url === url.url);
        if (idx !== -1) this.queue.splice(idx, 1);
        return url;
    }

    isEmpty() { return this.queue.length === 0; }
    size() { return this.queue.length; }
    getDomainQueueSize(domain) {
        return (this.domainQueues.get(domain) || []).length;
    }
}

// ============================================================
// Crawl Job
// ============================================================

const CrawlJobState = Object.freeze({
    PENDING: 'PENDING', FETCHING: 'FETCHING', PARSED: 'PARSED',
    INDEXED: 'INDEXED', FAILED: 'FAILED'
});

class CrawlJob {
    constructor(jobId, url) {
        this.jobId = jobId;
        this.url = url;
        this.state = CrawlJobState.PENDING;
        this.retryCount = 0;
        this.maxRetries = 3;
        this.createdAt = Date.now() / 1000;
        this.startedAt = 0;
        this.completedAt = 0;
    }

    execute() {
        this.startedAt = Date.now() / 1000;
        this.state = CrawlJobState.FETCHING;
        console.log(`[Job ${this.jobId}] Fetching ${this.url.url}`);

        const result = {
            statusCode: 200,
            rawHtml: `<html><head><title>Example</title></head>
                       <body><a href="/page1">Link 1</a>
                       <a href="/page2">Link 2</a></body></html>`,
            headers: {},
            fetchTimeMs: 150 + Math.random() * 200
        };

        this.completedAt = Date.now() / 1000;
        this.state = CrawlJobState.PARSED;
        return result;
    }

    retry() {
        if (this.retryCount < this.maxRetries) {
            this.retryCount++;
            this.state = CrawlJobState.PENDING;
            console.log(`[Job ${this.jobId}] Retry ${this.retryCount}/${this.maxRetries}`);
        } else {
            this.fail('Max retries exceeded');
        }
    }

    fail(reason) {
        this.state = CrawlJobState.FAILED;
        console.log(`[Job ${this.jobId}] Failed: ${reason}`);
    }
}

// ============================================================
// Crawl Pipeline (Template Method)
// ============================================================

class CrawlPipeline {
    constructor(politeness, extractor, dedupFilter) {
        this.politeness = politeness;
        this.extractor = extractor;
        this.dedupFilter = dedupFilter;
    }

    execute(job) {
        if (!this.preFetch(job)) return false;
        const result = job.execute();
        if (result.statusCode !== 200) {
            if (result.statusCode === 429 || result.statusCode >= 500) {
                job.retry();
            } else {
                job.fail(`HTTP ${result.statusCode}`);
            }
            return false;
        }
        const links = this.parseLinks(job, result);
        const metadata = this.extractMetadata(job, result);
        this.storeResults(job, result, metadata);
        this.enqueueLinks(job, links);
        this.postFetch(job, result);
        return true;
    }

    preFetch(job) { return true; }

    parseLinks(job, result) {
        const links = this.extractor.extractLinks(result.rawHtml, job.url.url);
        console.log(`[Pipeline] Extracted ${links.length} links from ${job.url.url}`);
        return links;
    }

    extractMetadata(job, result) {
        return {
            title: this.extractor.extractTitle(result.rawHtml),
            description: this.extractor.extractMeta(result.rawHtml, 'description')
        };
    }

    storeResults(job, result, metadata) {
        console.log(`[Pipeline] Storing ${job.url.url} (title: ${metadata.title})`);
    }

    enqueueLinks(job, links) {
        const frontier = URLFrontier.getInstance();
        const nextDepth = job.url.depth + 1;
        for (const link of links) {
            if (!this.dedupFilter.mightContain(link)) {
                this.dedupFilter.add(link);
                frontier.push({
                    url: link,
                    depth: nextDepth,
                    domain: job.url.domain,
                    priority: Math.max(0, 10 - nextDepth)
                });
            }
        }
    }

    postFetch(job, result) {
        const delay = this.politeness.getDelay(job.url.domain, result);
        console.log(`[Pipeline] Politeness delay ${delay}ms for ${job.url.domain}`);
    }
}

// ============================================================
// Crawl Coordinator (Singleton)
// ============================================================

class CrawlCoordinator {
    constructor() {
        this.frontier = URLFrontier.getInstance();
        this.dedupFilter = new BloomFilter(10000000, 5);
        this.robotCache = new Map();
        this.strategy = new BFSCrawlStrategy();
        this.pipeline = new CrawlPipeline(
            new RespectfulCrawlDelay(),
            new HTMLExtractor(),
            this.dedupFilter
        );
        this.stats = { pagesCrawled: 0, pagesFailed: 0, urlsQueued: 0, urlsDeduped: 0, bytesDownloaded: 0 };
    }

    static getInstance() {
        if (!CrawlCoordinator._instance) CrawlCoordinator._instance = new CrawlCoordinator();
        return CrawlCoordinator._instance;
    }

    setStrategy(strategy) { this.strategy = strategy; }
    setPipeline(pipeline) { this.pipeline = pipeline; }

    submitURL(url, priority = 5) {
        if (this.dedupFilter.mightContain(url)) {
            this.stats.urlsDeduped++;
            return;
        }
        this.dedupFilter.add(url);

        const crawlUrl = { url, priority, depth: 0, domain: '', crawlDelay: 1000 };

        const start = url.indexOf('://');
        if (start !== -1) {
            const end = url.indexOf('/', start + 3);
            crawlUrl.domain = end !== -1
                ? url.slice(start + 3, end) : url.slice(start + 3);
        }

        this._ensureRobotParser(crawlUrl.domain);
        const robot = this.robotCache.get(crawlUrl.domain);
        const pathStart = url.indexOf('/', url.indexOf('://') + 3);
        const path = pathStart !== -1 ? url.slice(pathStart) : '/';

        if (!robot.isAllowed(path)) {
            console.log(`[Coordinator] Blocked by robots.txt: ${url}`);
            return;
        }

        crawlUrl.crawlDelay = robot.getCrawlDelay();
        this.frontier.push(crawlUrl);
        this.stats.urlsQueued++;
    }

    runCrawlCycle(maxPages = 10) {
        for (let i = 0; i < maxPages; i++) {
            const url = this.frontier.pop();
            if (!url) {
                console.log('[Coordinator] Frontier empty');
                return;
            }
            const job = new CrawlJob(`job-${this.stats.pagesCrawled}`, url);
            const success = this.pipeline.execute(job);
            if (success) {
                this.stats.pagesCrawled++;
                this.stats.bytesDownloaded += 4096;
            } else {
                this.stats.pagesFailed++;
            }
        }
    }

    seedCrawl(seedUrls) {
        for (const url of seedUrls) this.submitURL(url, 10);
    }

    getStats() { return { ...this.stats }; }

    _ensureRobotParser(domain) {
        if (!this.robotCache.has(domain)) {
            const parser = new RobotParser(domain);
            parser.parse(
                'User-agent: *\n' +
                'Disallow: /admin/\n' +
                'Disallow: /private/\n' +
                'Crawl-Delay: 2\n'
            );
            this.robotCache.set(domain, parser);
        }
    }
}

// ============================================================
// Usage Example
// ============================================================

const coordinator = CrawlCoordinator.getInstance();
coordinator.seedCrawl([
    'https://example.com',
    'https://example.com/blog',
    'https://news.example.com'
]);

console.log('\n--- Running crawl cycle ---');
coordinator.runCrawlCycle(5);

const stats = coordinator.getStats();
console.log('\n--- Crawl Stats ---');
console.log(`Pages crawled: ${stats.pagesCrawled}`);
console.log(`Pages failed:  ${stats.pagesFailed}`);
console.log(`URLs queued:   ${stats.urlsQueued}`);
console.log(`URLs deduped:  ${stats.urlsDeduped}`);
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

enum CrawlJobState { PENDING, FETCHING, PARSED, INDEXED, FAILED }

interface CrawlURL {
    url: string;
    priority: number;
    depth: number;
    domain: string;
    crawlDelay: number;
    nextFetchTime: number;
    etag?: string;
    lastModified?: string;
}

interface PageResult {
    statusCode: number;
    rawHtml: string;
    headers: Record<string, string>;
    fetchTimeMs: number;
}

interface PageMetadata {
    title: string;
    description: string;
    language: string;
    contentType: string;
    contentLength: number;
    canonicalUrl: string;
}

interface CrawlStats {
    pagesCrawled: number;
    pagesFailed: number;
    urlsQueued: number;
    urlsDeduped: number;
    avgFetchTimeMs: number;
    bytesDownloaded: number;
}

// ============================================================
// Bloom Filter
// ============================================================

class BloomFilter {
    private bits: boolean[];
    private readonly hashCount: number;
    private readonly size: number;

    constructor(size: number = 1_000_000, hashCount: number = 3) {
        this.bits = new Array(size).fill(false);
        this.hashCount = hashCount;
        this.size = size;
    }

    private _hash(item: string, seed: number): number {
        let hash = 0;
        for (let i = 0; i < item.length; i++) {
            hash = ((hash << 5) - hash) + item.charCodeAt(i);
            hash = hash & hash;
        }
        return Math.abs((hash ^ (seed * 0x9e3779b9)) % this.size);
    }

    add(item: string): void {
        for (let i = 0; i < this.hashCount; i++) {
            this.bits[this._hash(item, i)] = true;
        }
    }

    mightContain(item: string): boolean {
        for (let i = 0; i < this.hashCount; i++) {
            if (!this.bits[this._hash(item, i)]) return false;
        }
        return true;
    }

    clear(): void {
        this.bits.fill(false);
    }
}

// ============================================================
// Robot Parser
// ============================================================

class RobotParser {
    private disallowRules: string[] = [];
    private crawlDelays: Map<string, number> = new Map();

    constructor(public readonly domain: string) {}

    parse(content: string): void {
        this.disallowRules = [];
        this.crawlDelays.clear();
        let currentAgent = '*';

        for (const line of content.split('\n')) {
            const trimmed = line.trim();
            if (trimmed.startsWith('User-agent:')) {
                currentAgent = trimmed.slice(11).trim();
            } else if (trimmed.startsWith('Disallow:')) {
                this.disallowRules.push(trimmed.slice(9).trim());
            } else if (trimmed.startsWith('Crawl-Delay:')) {
                this.crawlDelays.set(currentAgent, parseInt(trimmed.slice(12).trim(), 10));
            }
        }
    }

    isAllowed(path: string): boolean {
        if (this.disallowRules.includes('/')) return false;
        for (const rule of this.disallowRules) {
            if (path.startsWith(rule)) return false;
        }
        return true;
    }

    getCrawlDelay(userAgent: string = '*'): number {
        return (this.crawlDelays.get(userAgent) ?? this.crawlDelays.get('*') ?? 1) * 1000;
    }
}

// ============================================================
// HTML Extractor
// ============================================================

class HTMLExtractor {
    extractText(html: string): string {
        return html.replace(/<[^>]*>/g, '');
    }

    extractLinks(html: string, baseUrl: string): string[] {
        const links: string[] = [];
        const regex = /href="([^"]*)"/g;
        let match: RegExpExecArray | null;
        while ((match = regex.exec(html)) !== null) {
            const link = match[1]!;
            if (link && !link.startsWith('#') && !link.startsWith(';')) {
                links.push(this._resolveUrl(baseUrl, link));
            }
        }
        return links;
    }

    extractTitle(html: string): string {
        const match = html.match(/<title>([^<]*)<\/title>/i);
        return match ? match[1]!.trim() : '';
    }

    extractMeta(html: string, name: string): string {
        const regex = new RegExp(`name="${name}"[^>]*content="([^"]*)"`, 'i');
        const match = html.match(regex);
        return match ? match[1]! : '';
    }

    private _resolveUrl(base: string, relative: string): string {
        if (relative.startsWith('http://') || relative.startsWith('https://')) return relative;
        if (relative.startsWith('/')) {
            const slash = base.indexOf('/', 8);
            return (slash === -1 ? base : base.slice(0, slash)) + relative;
        }
        return base.endsWith('/') ? base + relative : base + '/' + relative;
    }
}

// ============================================================
// Politeness Strategy
// ============================================================

interface PolitenessStrategy {
    getDelay(domain: string, result: PageResult): number;
    shouldFetch(domain: string, lastFetchTime: number): boolean;
}

class FixedDelayStrategy implements PolitenessStrategy {
    constructor(private delayMs: number = 1000) {}
    getDelay(_domain: string, _result: PageResult): number { return this.delayMs; }
    shouldFetch(_domain: string, lastFetchTime: number): boolean {
        return (Date.now() / 1000 - lastFetchTime) >= (this.delayMs / 1000);
    }
}

class AdaptiveDelayStrategy implements PolitenessStrategy {
    constructor(
        private baseDelayMs: number = 500,
        private backoffFactor: number = 2.0
    ) {}

    getDelay(_domain: string, result: PageResult): number {
        let delay = this.baseDelayMs;
        if (result.statusCode === 429 || result.statusCode === 503) delay *= this.backoffFactor;
        if (result.fetchTimeMs > 2000) delay *= 1.5;
        return Math.floor(delay);
    }

    shouldFetch(_domain: string, lastFetchTime: number): boolean {
        return (Date.now() / 1000 - lastFetchTime) >= (this.baseDelayMs / 1000);
    }
}

class RespectfulCrawlDelay implements PolitenessStrategy {
    private domainDelays: Map<string, number> = new Map();

    setDomainDelay(domain: string, delayMs: number): void {
        this.domainDelays.set(domain, delayMs);
    }

    getDelay(domain: string, _result: PageResult): number {
        return this.domainDelays.get(domain) ?? 10000;
    }

    shouldFetch(domain: string, lastFetchTime: number): boolean {
        const delay = this.domainDelays.get(domain) ?? 10000;
        return (Date.now() / 1000 - lastFetchTime) >= (delay / 1000);
    }
}

// ============================================================
// Crawl Strategy
// ============================================================

interface CrawlStrategy {
    nextURL(queue: CrawlURL[]): CrawlURL;
}

class BFSCrawlStrategy implements CrawlStrategy {
    nextURL(queue: CrawlURL[]): CrawlURL { return queue.shift()!; }
}

class DFSCrawlStrategy implements CrawlStrategy {
    nextURL(queue: CrawlURL[]): CrawlURL { return queue.pop()!; }
}

class FocusedCrawlStrategy implements CrawlStrategy {
    private topics: Set<string>;

    constructor(topics: string[] = []) {
        this.topics = new Set(topics);
    }

    nextURL(queue: CrawlURL[]): CrawlURL {
        for (let i = 0; i < queue.length; i++) {
            for (const topic of this.topics) {
                if (queue[i]!.url.includes(topic)) {
                    return queue.splice(i, 1)[0]!;
                }
            }
        }
        return queue.shift()!;
    }
}

// ============================================================
// Crawl Job
// ============================================================

class CrawlJob {
    public state: CrawlJobState = CrawlJobState.PENDING;
    public retryCount: number = 0;
    public readonly maxRetries: number = 3;
    public readonly createdAt: number = Date.now() / 1000;
    public startedAt: number = 0;
    public completedAt: number = 0;

    constructor(
        public readonly jobId: string,
        public readonly url: CrawlURL
    ) {}

    execute(): PageResult {
        this.startedAt = Date.now() / 1000;
        this.state = CrawlJobState.FETCHING;
        console.log(`[Job ${this.jobId}] Fetching ${this.url.url}`);

        const result: PageResult = {
            statusCode: 200,
            rawHtml: `<html><head><title>Example</title></head>
                       <body><a href="/page1">Link 1</a>
                       <a href="/page2">Link 2</a></body></html>`,
            headers: {},
            fetchTimeMs: 150 + Math.random() * 200
        };

        this.completedAt = Date.now() / 1000;
        this.state = CrawlJobState.PARSED;
        return result;
    }

    retry(): void {
        if (this.retryCount < this.maxRetries) {
            this.retryCount++;
            this.state = CrawlJobState.PENDING;
            console.log(`[Job ${this.jobId}] Retry ${this.retryCount}/${this.maxRetries}`);
        } else {
            this.fail('Max retries exceeded');
        }
    }

    fail(reason: string): void {
        this.state = CrawlJobState.FAILED;
        console.log(`[Job ${this.jobId}] Failed: ${reason}`);
    }
}

// ============================================================
// URL Frontier (Singleton)
// ============================================================

class URLFrontier {
    private queue: CrawlURL[] = [];
    private domainQueues: Map<string, CrawlURL[]> = new Map();
    private maxSize: number = 10_000_000;

    private static _instance: URLFrontier;
    static getInstance(): URLFrontier {
        if (!URLFrontier._instance) URLFrontier._instance = new URLFrontier();
        return URLFrontier._instance;
    }

    push(url: CrawlURL): void {
        if (this.queue.length >= this.maxSize) return;
        this.queue.push(url);
        if (!this.domainQueues.has(url.domain)) {
            this.domainQueues.set(url.domain, []);
        }
        this.domainQueues.get(url.domain)!.push(url);
    }

    pop(): CrawlURL | null {
        return this.queue.length > 0 ? this.queue.shift()! : null;
    }

    popByDomain(domain: string): CrawlURL | null {
        const dq = this.domainQueues.get(domain);
        if (!dq || dq.length === 0) return null;
        const url = dq.shift()!;
        const idx = this.queue.findIndex(u => u.url === url.url);
        if (idx !== -1) this.queue.splice(idx, 1);
        return url;
    }

    isEmpty(): boolean { return this.queue.length === 0; }
    size(): number { return this.queue.length; }
    getDomainQueueSize(domain: string): number {
        return (this.domainQueues.get(domain) ?? []).length;
    }
}

// ============================================================
// Crawl Pipeline (Template Method)
// ============================================================

class CrawlPipeline {
    constructor(
        protected politeness: PolitenessStrategy,
        protected extractor: HTMLExtractor,
        protected dedupFilter: BloomFilter
    ) {}

    execute(job: CrawlJob): boolean {
        if (!this.preFetch(job)) return false;
        const result = job.execute();
        if (result.statusCode !== 200) {
            if (result.statusCode === 429 || result.statusCode >= 500) {
                job.retry();
            } else {
                job.fail(`HTTP ${result.statusCode}`);
            }
            return false;
        }
        const links = this.parseLinks(job, result);
        const metadata = this.extractMetadata(job, result);
        this.storeResults(job, result, metadata);
        this.enqueueLinks(job, links);
        this.postFetch(job, result);
        return true;
    }

    protected preFetch(_job: CrawlJob): boolean { return true; }

    protected parseLinks(job: CrawlJob, result: PageResult): string[] {
        const links = this.extractor.extractLinks(result.rawHtml, job.url.url);
        console.log(`[Pipeline] Extracted ${links.length} links from ${job.url.url}`);
        return links;
    }

    protected extractMetadata(_job: CrawlJob, result: PageResult): PageMetadata {
        return {
            title: this.extractor.extractTitle(result.rawHtml),
            description: this.extractor.extractMeta(result.rawHtml, 'description'),
            language: '',
            contentType: '',
            contentLength: 0,
            canonicalUrl: ''
        };
    }

    protected storeResults(job: CrawlJob, _result: PageResult, metadata: PageMetadata): void {
        console.log(`[Pipeline] Storing ${job.url.url} (title: ${metadata.title})`);
    }

    protected enqueueLinks(job: CrawlJob, links: string[]): void {
        const frontier = URLFrontier.getInstance();
        const nextDepth = job.url.depth + 1;
        for (const link of links) {
            if (!this.dedupFilter.mightContain(link)) {
                this.dedupFilter.add(link);
                frontier.push({
                    url: link,
                    depth: nextDepth,
                    domain: job.url.domain,
                    priority: Math.max(0, 10 - nextDepth),
                    crawlDelay: 1000,
                    nextFetchTime: 0
                });
            }
        }
    }

    protected postFetch(job: CrawlJob, result: PageResult): void {
        const delay = this.politeness.getDelay(job.url.domain, result);
        console.log(`[Pipeline] Politeness delay ${delay}ms for ${job.url.domain}`);
    }
}

// ============================================================
// Crawl Coordinator (Singleton)
// ============================================================

class CrawlCoordinator {
    private frontier: URLFrontier = URLFrontier.getInstance();
    private dedupFilter: BloomFilter = new BloomFilter(10_000_000, 5);
    private robotCache: Map<string, RobotParser> = new Map();
    private strategy: CrawlStrategy = new BFSCrawlStrategy();
    private pipeline: CrawlPipeline;
    private stats: CrawlStats = { pagesCrawled: 0, pagesFailed: 0, urlsQueued: 0, urlsDeduped: 0, avgFetchTimeMs: 0, bytesDownloaded: 0 };

    private static _instance: CrawlCoordinator;
    static getInstance(): CrawlCoordinator {
        if (!CrawlCoordinator._instance) {
            CrawlCoordinator._instance = new CrawlCoordinator();
        }
        return CrawlCoordinator._instance;
    }

    private constructor() {
        this.pipeline = new CrawlPipeline(
            new RespectfulCrawlDelay(),
            new HTMLExtractor(),
            this.dedupFilter
        );
    }

    setStrategy(strategy: CrawlStrategy): void { this.strategy = strategy; }
    setPipeline(pipeline: CrawlPipeline): void { this.pipeline = pipeline; }

    submitURL(url: string, priority: number = 5): void {
        if (this.dedupFilter.mightContain(url)) {
            this.stats.urlsDeduped++;
            return;
        }
        this.dedupFilter.add(url);

        const crawlUrl: CrawlURL = { url, priority, depth: 0, domain: '', crawlDelay: 1000, nextFetchTime: 0 };

        const start = url.indexOf('://');
        if (start !== -1) {
            const end = url.indexOf('/', start + 3);
            crawlUrl.domain = end !== -1
                ? url.slice(start + 3, end) : url.slice(start + 3);
        }

        this.ensureRobotParser(crawlUrl.domain);
        const robot = this.robotCache.get(crawlUrl.domain)!;
        const pathStart = url.indexOf('/', url.indexOf('://') + 3);
        const path = pathStart !== -1 ? url.slice(pathStart) : '/';

        if (!robot.isAllowed(path)) {
            console.log(`[Coordinator] Blocked by robots.txt: ${url}`);
            return;
        }

        crawlUrl.crawlDelay = robot.getCrawlDelay();
        this.frontier.push(crawlUrl);
        this.stats.urlsQueued++;
    }

    runCrawlCycle(maxPages: number = 10): void {
        for (let i = 0; i < maxPages; i++) {
            const url = this.frontier.pop();
            if (!url) {
                console.log('[Coordinator] Frontier empty');
                return;
            }
            const job = new CrawlJob(`job-${this.stats.pagesCrawled}`, url);
            const success = this.pipeline.execute(job);
            if (success) {
                this.stats.pagesCrawled++;
                this.stats.bytesDownloaded += 4096;
            } else {
                this.stats.pagesFailed++;
            }
        }
    }

    seedCrawl(seedUrls: string[]): void {
        for (const url of seedUrls) this.submitURL(url, 10);
    }

    getStats(): CrawlStats { return { ...this.stats }; }

    private ensureRobotParser(domain: string): void {
        if (!this.robotCache.has(domain)) {
            const parser = new RobotParser(domain);
            parser.parse(
                'User-agent: *\n' +
                'Disallow: /admin/\n' +
                'Disallow: /private/\n' +
                'Crawl-Delay: 2\n'
            );
            this.robotCache.set(domain, parser);
        }
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Coord as CrawlCoordinator
    participant Frontier as URLFrontier
    participant Filter as BloomFilter
    participant Robot as RobotParser
    participant Pipeline as CrawlPipeline
    participant Extractor as HTMLExtractor
    participant Store as ContentStore

    Note over User, Store: --- Seed URLs ---
    User->>Coord: seedCrawl(["https://example.com", ...])
    Coord->>Filter: mightContain(url)
    Filter-->>Coord: false
    Coord->>Filter: add(url)

    Coord->>Robot: isAllowed(path)
    Robot-->>Coord: true

    Coord->>Frontier: push(CrawlURL{url, priority=10})
    Frontier-->>Coord: queued

    Note over User, Store: --- Crawl Cycle ---
    User->>Coord: runCrawlCycle(maxPages=5)

    loop per page
        Coord->>Frontier: pop()
        Frontier-->>Coord: CrawlURL{url, domain, depth}

        Coord->>Coord: create CrawlJob(jobId, url)

        Pipeline->>Pipeline: preFetch(job)
        Pipeline->>Pipeline: fetch(job)
        Pipeline->>Pipeline: simulate HTTP GET
        Pipeline-->>Pipeline: PageResult{200, html, headers}

        Pipeline->>Pipeline: parseLinks(job, result)
        Pipeline->>Extractor: extractLinks(html, baseUrl)
        Extractor-->>Pipeline: ["/page1", "/page2", ...]

        Pipeline->>Pipeline: extractMetadata(job, result)
        Pipeline->>Extractor: extractTitle(html)
        Extractor-->>Pipeline: "Example Page"

        Pipeline->>Store: storeResults(url, html, metadata)
        Store-->>Pipeline: stored

        Pipeline->>Pipeline: enqueueLinks(job, ["/page1", ...])
        loop each link
            Pipeline->>Filter: mightContain(link)
            Filter-->>Pipeline: false
            Pipeline->>Filter: add(link)
            Pipeline->>Frontier: push(CrawlURL{url, depth+1, priority})
        end

        Pipeline->>Pipeline: postFetch(job, result)
        Pipeline->>Pipeline: politeness delay 2000ms for domain
    end

    Coord-->>User: CrawlStats{5 crawled, 0 failed, 3 queued}
```

## Extensibility

1. **New crawl strategies** — Implement `CrawlStrategy` for topic-focused crawling, ontological crawling, or reinforcement-learning-based URL prioritization.

2. **Custom politeness policies** — Implement `PolitenessStrategy` for machine-learned delay prediction, cooperative crawl scheduling, or HTTP/2 multiplexing-aware delays.

3. **Content extraction pipeline** — Extend `CrawlPipeline` subclasses for JavaScript rendering (headless browser), PDF/text extraction, or API response crawling.

4. **Distributed frontier** — Replace `URLFrontier` with a Redis-backed or Kafka-backed frontier for multi-worker coordination. The singleton remains the single coordinator, but workers poll for jobs.

5. **Dedup improvements** — Replace `BloomFilter` with a Cuckoo filter (supports deletion) or a RocksDB-backed exact dedup set for higher accuracy.

6. **Storage backends** — Implement `ContentStore` interface for S3, HDFS, or local filesystem. Add compression and content-addressable storage.

7. **Crawl scheduling** — Add scheduled recrawl with staleness detection via ETag/Last-Modified. The `IncrementalCrawlStrategy` can prioritize URLs whose content likely changed.

8. **Respectful crawling** — Extend `RobotParser` with sitemap.xml parsing, `Allow` rules override, and `noindex` meta tag detection for stricter compliance.
