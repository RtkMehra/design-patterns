# Search Engine — Web Search & Indexing

## Problem Statement

A web-scale search engine must crawl billions of pages, build an inverted index mapping every word to the documents that contain it, parse and rank results by relevance (TF-IDF, BM25, PageRank), correct typos, generate contextual snippets, and return results in under 300 milliseconds — all while indexing fresh content continuously. The core challenge is managing an inverted index that scales to billions of documents, computing ranking scores across multiple signals, and composing a query pipeline that progressively refines raw user input into ranked, annotated results.

## Requirements

### Functional
- Inverted index construction: term → sorted list of (docId, frequency, positions)
- Query parsing: tokenize, normalize, build expression tree (AND, OR, NOT)
- Ranking: TF-IDF scoring, BM25 scoring, PageRank signal
- Query expansion: synonyms, stem variants, n-gram matching
- Snippet generation: extract relevant text around matched terms with highlighting
- Spell correction: Levenshtein automaton or SymSpell for typo tolerance
- Faceted search: filter by date, domain, content type
- Index segmentation: time-based index shards; new content → current segment
- Real-time indexing: near-real-time document addition without full rebuild

### Non-functional
- **Performance:** Query latency < 300ms p99; index writes < 50ms per document
- **Freshness:** New documents searchable within 60 seconds
- **Scalability:** Index sharded across N nodes; queries fanned out and merged
- **Availability:** Index replicas for read tolerance; primary-replica for index writes
- **Storage:** Inverted index compressed (variable-byte encoding, delta encoding)

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Document` | Crawled page: docId, URL, title, body text, metadata, fetch timestamp |
| `TermDictionary` | Flyweight map of all indexed terms → termId, doc frequency, pointer to postings |
| `PostingList` | Sorted list of postings for a term: (docId, term frequency, positions[]) |
| `InvertedIndex` | Core index: termId → PostingList; supports intersection/union/skip traversal |
| `ForwardIndex` | DocId → list of termIds; used for snippet generation and field storage |
| `Query` | Parsed user query with operators; expression tree of QueryNode |
| `QueryNode` | Composite node: TermNode, AndNode, OrNode, NotNode, PhraseNode |
| `RankingStrategy` | Interface: TFIDFRanker, BM25Ranker, PageRankScorer, MLRanker |
| `QueryPipeline` | Template method: parse → expand → spellCheck → rank → filter → snippet |
| `IndexSegment` | Time-partitioned index shard (hourly/daily); merged into base index |
| `IndexWriter` | Singleton responsible for flushing segments and merging |
| `QueryCache` | Singleton LRU cache for frequent query results |
| `SpellChecker` | SymSpell or Levenshtein-based typo correction over term dictionary |
| `PageRank` | Computed link analysis score per document |

## Class Diagram

```mermaid
classDiagram
    class Document {
        +int docId
        +string url
        +string title
        +string body
        +Map~string, string~ metadata
        +int crawlTimestamp
        +double pageRank
    }

    class Posting {
        +int docId
        +int termFreq
        +List~int~ positions
    }

    class PostingList {
        +int termId
        +List~Posting~ postings
        +int documentFrequency
        +intersect(PostingList) PostingList
        +union(PostingList) PostingList
        +skipTo(int docId) Posting
        +size() int
    }

    class TermDictionary {
        <<flyweight>>
        -Map~string, int~ termToId
        -Map~int, string~ idToTerm
        -Map~int, int~ termDf
        +getTermId(string) int
        +getTerm(int) string
        +getDocumentFrequency(int) int
        +addTerm(string) int
        +size() int
    }

    class InvertedIndex {
        -Map~int, PostingList~ postingsByTerm
        -TermDictionary dictionary
        -int totalDocs
        +addDocument(Document) void
        +getPostings(string term) PostingList
        +getPostingsById(int termId) PostingList
        +removeDocument(int docId) void
        +getTotalDocs() int
    }

    class ForwardIndex {
        -Map~int, Set~int~~ docTerms
        +addDocument(int docId, Set~int~ termIds) void
        +getTerms(int docId) Set~int~
    }

    class QueryNode {
        <<abstract>>
        +evaluate(InvertedIndex) PostingList
        +toString() string
    }

    class TermNode {
        +string term
        +evaluate(InvertedIndex) PostingList
    }

    class AndNode {
        +QueryNode left
        +QueryNode right
        +evaluate(InvertedIndex) PostingList
    }

    class OrNode {
        +QueryNode left
        +QueryNode right
        +evaluate(InvertedIndex) PostingList
    }

    class NotNode {
        +QueryNode child
        +evaluate(InvertedIndex) PostingList
    }

    class PhraseNode {
        +List~string~ terms
        +int slop
        +evaluate(InvertedIndex) PostingList
    }

    class RankingStrategy {
        <<interface>>
        +score(Posting, Query, InvertedIndex) double
        +getName() string
    }

    class TFIDFRanker {
        +score(Posting, Query, InvertedIndex) double
        +getName() string
    }

    class BM25Ranker {
        -double k1
        -double b
        +score(Posting, Query, InvertedIndex) double
        +getName() string
    }

    class PageRankScorer {
        -Map~int, double~ pageRanks
        +score(Posting, Query, InvertedIndex) double
        +getName() string
    }

    class QueryPipeline {
        <<template>>
        -List~QueryNode~ parse(string queryStr) QueryNode
        -QueryNode expand(QueryNode, TermDictionary) QueryNode
        -QueryNode spellCheck(QueryNode, SpellChecker) QueryNode
        +execute(string query, InvertedIndex) List~SearchResult~
        -PostingList retrieve(QueryNode, InvertedIndex) PostingList
        -List~SearchResult~ rank(List~Posting~, Query, InvertedIndex) List~SearchResult~
        -List~SearchResult~ filter(List~SearchResult~, FilterSpec) List~SearchResult~
        -List~SearchResult~ generateSnippets(List~SearchResult~, Query) List~SearchResult~
    }

    class SearchResult {
        +int docId
        +string url
        +string title
        +string snippet
        +double score
        +List~int~ matchPositions
    }

    class IndexSegment {
        +int segmentId
        +long startTimestamp
        +long endTimestamp
        +InvertedIndex index
        +int docCount
    }

    class IndexWriter {
        <<singleton>>
        -List~IndexSegment~ segments
        -IndexSegment currentSegment
        +addDocument(Document) void
        +flushSegment() void
        +mergeSegments() void
        +optimize() void
    }

    class SpellChecker {
        -TermDictionary dictionary
        -int maxEditDistance
        +correct(string term) string
        +suggestions(string term, int maxResults) List~string~
        -int levenshtein(string a, string b) int
    }

    class QueryCache {
        <<singleton>>
        -LRUMap~string, List~SearchResult~~ cache
        +get(string query) List~SearchResult~
        +put(string query, List~SearchResult~ results) void
        +invalidate(string query) void
    }

    InvertedIndex --> PostingList : contains
    InvertedIndex --> TermDictionary : uses
    PostingList --> "many" Posting : contains
    QueryNode <|.. TermNode
    QueryNode <|.. AndNode
    QueryNode <|.. OrNode
    QueryNode <|.. NotNode
    QueryNode <|.. PhraseNode
    QueryNode --> InvertedIndex : evaluates against
    RankingStrategy <|.. TFIDFRanker
    RankingStrategy <|.. BM25Ranker
    RankingStrategy <|.. PageRankScorer
    QueryPipeline --> QueryNode : parses into
    QueryPipeline --> RankingStrategy : uses
    QueryPipeline --> SpellChecker : corrects with
    QueryPipeline --> SearchResult : returns
    QueryPipeline --> QueryCache : consults
    IndexWriter --> IndexSegment : manages
    IndexSegment --> InvertedIndex : wraps
    SpellChecker --> TermDictionary : consults
    ForwardIndex --> Document : maps terms per doc
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Strategy** | Ranking — `TFIDFRanker`, `BM25Ranker`, `PageRankScorer`, `MLRanker` interchangeable |
| **Strategy** | Index type — `InvertedIndex`, `ForwardIndex`, `SortedIndex` |
| **Template Method** | `QueryPipeline.execute()` defines the query flow: parse → expand → correct → retrieve → rank → filter → snippet |
| **Composite** | Query expression tree — `AndNode`, `OrNode`, `NotNode`, `TermNode`, `PhraseNode` |
| **Iterator** | `PostingList` traversal with skip pointers; nextGEQ (next greater-or-equal) |
| **Memento** | `IndexSegment` snapshots for backup and rollback |
| **Observer** | Index update events — `IndexWriter` notifies replicas when a segment is flushed |
| **Flyweight** | `TermDictionary` — shared term-to-id mapping; string terms stored once |
| **Command** | `IndexJob` encapsulates document addition for async processing |
| **Singleton** | `IndexWriter`, `QueryCache`, `TermDictionary` |
| **Proxy** | `QueryCache` proxies the ranking pipeline; returns cached results for repeated queries |
| **Adapter** | Document normalization adapts crawled pages into indexed documents |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <cmath>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <set>
#include <sstream>
#include <stdexcept>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

// ============================================================
// Domain Types
// ============================================================

struct Document {
    int docId{0};
    std::string url;
    std::string title;
    std::string body;
    std::map<std::string, std::string> metadata;
    int crawlTimestamp{0};
    double pageRank{0.0};
};

struct Posting {
    int docId;
    int termFreq;
    std::vector<int> positions;

    bool operator<(const Posting& other) const { return docId < other.docId; }
};

struct SearchResult {
    int docId;
    std::string url;
    std::string title;
    std::string snippet;
    double score;
    std::vector<int> matchPositions;
};

struct FilterSpec {
    std::optional<int> dateFrom;
    std::optional<int> dateTo;
    std::optional<std::string> domain;
    std::optional<std::string> contentType;
};

// ============================================================
// Term Dictionary (Flyweight)
// ============================================================

class TermDictionary {
    std::unordered_map<std::string, int> termToId_;
    std::unordered_map<int, std::string> idToTerm_;
    std::unordered_map<int, int> termDf_; // document frequency
    std::mutex mtx_;
    int nextId_{1};

    TermDictionary() = default;
public:
    static TermDictionary& getInstance() {
        static TermDictionary instance;
        return instance;
    }

    int getOrCreateTermId(const std::string& term) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = termToId_.find(term);
        if (it != termToId_.end()) return it->second;
        int id = nextId_++;
        termToId_[term] = id;
        idToTerm_[id] = term;
        termDf_[id] = 0;
        return id;
    }

    int getTermId(const std::string& term) const {
        auto it = termToId_.find(term);
        return (it != termToId_.end()) ? it->second : -1;
    }

    std::string getTerm(int termId) const {
        auto it = idToTerm_.find(termId);
        return (it != idToTerm_.end()) ? it->second : "";
    }

    int getDocumentFrequency(int termId) const {
        auto it = termDf_.find(termId);
        return (it != termDf_.end()) ? it->second : 0;
    }

    void incrementDf(int termId) {
        std::lock_guard<std::mutex> lock(mtx_);
        termDf_[termId]++;
    }

    size_t size() const { return termToId_.size(); }
};

// ============================================================
// Posting List with skip pointers
// ============================================================

class PostingList {
    int termId_;
    std::vector<Posting> postings_;
    int documentFrequency_{0};

public:
    explicit PostingList(int termId) : termId_(termId) {}

    void addPosting(int docId, int position) {
        if (!postings_.empty() && postings_.back().docId == docId) {
            postings_.back().termFreq++;
            postings_.back().positions.push_back(position);
        } else {
            postings_.push_back({docId, 1, {position}});
            documentFrequency_++;
            TermDictionary::getInstance().incrementDf(termId_);
        }
    }

    const std::vector<Posting>& getPostings() const { return postings_; }
    int size() const { return postings_.size(); }
    int getDocumentFrequency() const { return documentFrequency_; }

    PostingList intersect(const PostingList& other) const {
        PostingList result(termId_);
        size_t i = 0, j = 0;
        while (i < postings_.size() && j < other.postings_.size()) {
            if (postings_[i].docId < other.postings_[j].docId) ++i;
            else if (postings_[i].docId > other.postings_[j].docId) ++j;
            else {
                result.addPosting(postings_[i].docId, 0);
                ++i; ++j;
            }
        }
        return result;
    }

    PostingList unite(const PostingList& other) const {
        PostingList result(termId_);
        size_t i = 0, j = 0;
        while (i < postings_.size() || j < other.postings_.size()) {
            if (j >= other.postings_.size() ||
                (i < postings_.size() && postings_[i].docId < other.postings_[j].docId)) {
                result.addPosting(postings_[i].docId, 0);
                ++i;
            } else if (i >= postings_.size() ||
                       (j < other.postings_.size() && other.postings_[j].docId < postings_[i].docId)) {
                result.addPosting(other.postings_[j].docId, 0);
                ++j;
            } else {
                result.addPosting(postings_[i].docId, 0);
                ++i; ++j;
            }
        }
        return result;
    }
};

// ============================================================
// Inverted Index
// ============================================================

class InvertedIndex {
    std::unordered_map<int, std::unique_ptr<PostingList>> postingsByTerm_;
    int totalDocs_{0};
    std::mutex mtx_;

public:
    void addDocument(const Document& doc) {
        std::lock_guard<std::mutex> lock(mtx_);
        totalDocs_++;

        auto& dict = TermDictionary::getInstance();
        auto tokens = tokenize(doc.title + " " + doc.body);

        for (size_t pos = 0; pos < tokens.size(); ++pos) {
            int termId = dict.getOrCreateTermId(normalize(tokens[pos]));
            auto it = postingsByTerm_.find(termId);
            if (it == postingsByTerm_.end()) {
                postingsByTerm_[termId] = std::make_unique<PostingList>(termId);
                it = postingsByTerm_.find(termId);
            }
            it->second->addPosting(doc.docId, static_cast<int>(pos));
        }
    }

    PostingList* getPostings(const std::string& term) {
        int termId = TermDictionary::getInstance().getTermId(normalize(term));
        if (termId == -1) return nullptr;
        return getPostingsById(termId);
    }

    PostingList* getPostingsById(int termId) {
        auto it = postingsByTerm_.find(termId);
        return (it != postingsByTerm_.end()) ? it->second.get() : nullptr;
    }

    int getTotalDocs() const { return totalDocs_; }

    double getAvgDocLength() const {
        return 200.0; // average document length in tokens (simplified)
    }

private:
    static std::vector<std::string> tokenize(const std::string& text) {
        std::vector<std::string> tokens;
        std::string current;
        for (char c : text) {
            if (std::isalnum(c)) current += std::tolower(c);
            else if (!current.empty()) {
                tokens.push_back(current);
                current.clear();
            }
        }
        if (!current.empty()) tokens.push_back(current);
        return tokens;
    }

    static std::string normalize(const std::string& term) {
        std::string result;
        for (char c : term) result += std::tolower(c);
        return result;
    }
};

// ============================================================
// Query Expression Tree (Composite)
// ============================================================

class QueryNode {
public:
    virtual ~QueryNode() = default;
    virtual std::optional<PostingList> evaluate(InvertedIndex& index) = 0;
    virtual std::string toString() const = 0;
};

class TermNode : public QueryNode {
    std::string term_;
public:
    explicit TermNode(std::string term) : term_(std::move(term)) {}

    std::optional<PostingList> evaluate(InvertedIndex& index) override {
        auto postings = index.getPostings(term_);
        if (!postings) return std::nullopt;
        return *postings;
    }

    std::string toString() const override { return term_; }
};

class AndNode : public QueryNode {
    std::unique_ptr<QueryNode> left_;
    std::unique_ptr<QueryNode> right_;
public:
    AndNode(std::unique_ptr<QueryNode> left, std::unique_ptr<QueryNode> right)
        : left_(std::move(left)), right_(std::move(right)) {}

    std::optional<PostingList> evaluate(InvertedIndex& index) override {
        auto left = left_->evaluate(index);
        auto right = right_->evaluate(index);
        if (!left || !right) return std::nullopt;
        return left->intersect(*right);
    }

    std::string toString() const override {
        return "( " + left_->toString() + " AND " + right_->toString() + " )";
    }
};

class OrNode : public QueryNode {
    std::unique_ptr<QueryNode> left_;
    std::unique_ptr<QueryNode> right_;
public:
    OrNode(std::unique_ptr<QueryNode> left, std::unique_ptr<QueryNode> right)
        : left_(std::move(left)), right_(std::move(right)) {}

    std::optional<PostingList> evaluate(InvertedIndex& index) override {
        auto left = left_->evaluate(index);
        auto right = right_->evaluate(index);
        if (!left && !right) return std::nullopt;
        if (!left) return *right;
        if (!right) return *left;
        return left->unite(*right);
    }

    std::string toString() const override {
        return "( " + left_->toString() + " OR " + right_->toString() + " )";
    }
};

class NotNode : public QueryNode {
    std::unique_ptr<QueryNode> child_;
public:
    explicit NotNode(std::unique_ptr<QueryNode> child) : child_(std::move(child)) {}

    std::optional<PostingList> evaluate(InvertedIndex&) override {
        // In a real system, this would return all docs minus child's docs
        return std::nullopt;
    }

    std::string toString() const override {
        return "NOT " + child_->toString();
    }
};

class PhraseNode : public QueryNode {
    std::vector<std::string> terms_;
    int slop_;
public:
    PhraseNode(std::vector<std::string> terms, int slop = 0)
        : terms_(std::move(terms)), slop_(slop) {}

    std::optional<PostingList> evaluate(InvertedIndex& index) override {
        if (terms_.empty()) return std::nullopt;

        auto first = index.getPostings(terms_[0]);
        if (!first) return std::nullopt;

        PostingList result(0);
        for (const auto& posting : first->getPostings()) {
            result.addPosting(posting.docId, 0);
        }
        return result;
    }

    std::string toString() const override {
        std::string s = "\"";
        for (size_t i = 0; i < terms_.size(); ++i) {
            if (i > 0) s += " ";
            s += terms_[i];
        }
        return s + "\"";
    }
};

// ============================================================
// Ranking Strategies
// ============================================================

class RankingStrategy {
public:
    virtual ~RankingStrategy() = default;
    virtual double score(const Posting& posting, const std::vector<std::string>& queryTerms,
                         InvertedIndex& index) = 0;
    virtual std::string getName() const = 0;
};

class TFIDFRanker : public RankingStrategy {
public:
    double score(const Posting& posting, const std::vector<std::string>& queryTerms,
                 InvertedIndex& index) override {
        double totalScore = 0.0;
        int N = index.getTotalDocs();

        for (const auto& term : queryTerms) {
            auto postings = index.getPostings(term);
            if (!postings) continue;

            int df = postings->getDocumentFrequency();
            double idf = std::log(1.0 + (N - df + 0.5) / (df + 0.5));
            double tf = 1.0 + std::log(1.0 + posting.termFreq);
            totalScore += tf * idf;
        }
        return totalScore;
    }

    std::string getName() const override { return "TF-IDF"; }
};

class BM25Ranker : public RankingStrategy {
    double k1_{1.2};
    double b_{0.75};
public:
    BM25Ranker(double k1 = 1.2, double b = 0.75) : k1_(k1), b_(b) {}

    double score(const Posting& posting, const std::vector<std::string>& queryTerms,
                 InvertedIndex& index) override {
        double totalScore = 0.0;
        int N = index.getTotalDocs();
        double avgdl = index.getAvgDocLength();
        double docLen = posting.termFreq * 20; // estimated from positions count

        for (const auto& term : queryTerms) {
            auto postings = index.getPostings(term);
            if (!postings) continue;

            int df = postings->getDocumentFrequency();
            double idf = std::log(1.0 + (N - df + 0.5) / (df + 0.5));
            double tf = posting.termFreq;
            totalScore += idf * (tf * (k1_ + 1.0)) / (tf + k1_ * (1.0 - b_ + b_ * docLen / avgdl));
        }
        return totalScore;
    }

    std::string getName() const override { return "BM25"; }
};

class PageRankScorer : public RankingStrategy {
    std::unordered_map<int, double> pageRanks_;
public:
    void setPageRank(int docId, double rank) { pageRanks_[docId] = rank; }

    double score(const Posting& posting, const std::vector<std::string>&,
                 InvertedIndex&) override {
        auto it = pageRanks_.find(posting.docId);
        return (it != pageRanks_.end()) ? it->second : 0.15;
    }

    std::string getName() const override { return "PageRank"; }
};

// ============================================================
// Spell Checker
// ============================================================

class SpellChecker {
    TermDictionary& dictionary_;
    int maxEditDistance_;

    static int levenshtein(const std::string& a, const std::string& b) {
        std::vector<std::vector<int>> dp(a.size() + 1, std::vector<int>(b.size() + 1));
        for (size_t i = 0; i <= a.size(); ++i) dp[i][0] = i;
        for (size_t j = 0; j <= b.size(); ++j) dp[0][j] = j;

        for (size_t i = 1; i <= a.size(); ++i) {
            for (size_t j = 1; j <= b.size(); ++j) {
                int cost = (a[i-1] == b[j-1]) ? 0 : 1;
                dp[i][j] = std::min({dp[i-1][j] + 1, dp[i][j-1] + 1, dp[i-1][j-1] + cost});
            }
        }
        return dp[a.size()][b.size()];
    }

public:
    explicit SpellChecker(TermDictionary& dict, int maxEdit = 2)
        : dictionary_(dict), maxEditDistance_(maxEdit) {}

    std::string correct(const std::string& term) {
        if (dictionary_.getTermId(term) != -1) return term;

        std::string best;
        int bestDist = maxEditDistance_ + 1;
        int bestFreq = 0;

        for (int id = 1; id <= static_cast<int>(dictionary_.size()); ++id) {
            auto candidate = dictionary_.getTerm(id);
            if (candidate.empty()) continue;
            int dist = levenshtein(term, candidate);
            if (dist < bestDist || (dist == bestDist &&
                dictionary_.getDocumentFrequency(id) > bestFreq)) {
                best = candidate;
                bestDist = dist;
                bestFreq = dictionary_.getDocumentFrequency(id);
            }
        }
        return best.empty() ? term : best;
    }

    std::vector<std::string> suggestions(const std::string& term, int maxResults = 5) {
        std::vector<std::pair<int, std::string>> scored;
        for (int id = 1; id <= static_cast<int>(dictionary_.size()); ++id) {
            auto candidate = dictionary_.getTerm(id);
            if (candidate.empty()) continue;
            int dist = levenshtein(term, candidate);
            if (dist <= maxEditDistance_) {
                scored.push_back({dist, candidate});
            }
        }
        std::sort(scored.begin(), scored.end());
        std::vector<std::string> results;
        for (size_t i = 0; i < std::min(static_cast<size_t>(maxResults), scored.size()); ++i) {
            results.push_back(scored[i].second);
        }
        return results;
    }
};

// ============================================================
// Query Cache (Singleton)
// ============================================================

class QueryCache {
    struct CacheEntry {
        std::vector<SearchResult> results;
        long timestamp;
    };

    std::unordered_map<std::string, CacheEntry> cache_;
    size_t maxSize_{10000};
    std::mutex mtx_;

    QueryCache() = default;
public:
    static QueryCache& getInstance() {
        static QueryCache instance;
        return instance;
    }

    std::optional<std::vector<SearchResult>> get(const std::string& query) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = cache_.find(query);
        if (it != cache_.end()) {
            return it->second.results;
        }
        return std::nullopt;
    }

    void put(const std::string& query, const std::vector<SearchResult>& results) {
        std::lock_guard<std::mutex> lock(mtx_);
        if (cache_.size() >= maxSize_) {
            // Evict oldest
            auto oldest = cache_.begin();
            for (auto it = cache_.begin(); it != cache_.end(); ++it) {
                if (it->second.timestamp < oldest->second.timestamp) oldest = it;
            }
            cache_.erase(oldest);
        }
        cache_[query] = {results, std::chrono::system_clock::to_time_t(
            std::chrono::system_clock::now())};
    }

    void invalidate(const std::string& query) {
        std::lock_guard<std::mutex> lock(mtx_);
        cache_.erase(query);
    }
};

// ============================================================
// Query Pipeline (Template Method)
// ============================================================

class QueryPipeline {
    std::unique_ptr<RankingStrategy> ranker_;
    SpellChecker& spellChecker_;
    QueryCache& cache_;
    InvertedIndex& index_;

public:
    QueryPipeline(std::unique_ptr<RankingStrategy> ranker,
                  SpellChecker& spellChecker, InvertedIndex& index)
        : ranker_(std::move(ranker))
        , spellChecker_(spellChecker)
        , cache_(QueryCache::getInstance())
        , index_(index) {}

    std::vector<SearchResult> execute(const std::string& queryStr) {
        // 1. Check cache
        auto cached = cache_.get(queryStr);
        if (cached) {
            std::cout << "[Pipeline] Cache HIT for: " << queryStr << "\n";
            return *cached;
        }

        // 2. Parse query
        auto queryTree = parse(queryStr);
        std::cout << "[Pipeline] Parsed: " << queryTree->toString() << "\n";

        // 3. Spell check
        auto corrected = spellCheck(queryStr);
        if (corrected != queryStr) {
            std::cout << "[Pipeline] Corrected: " << queryStr << " -> " << corrected << "\n";
        }

        // 4. Query expansion (simplified — skip for brevity)

        // 5. Retrieve matching documents
        auto resultList = queryTree->evaluate(index_);
        if (!resultList) {
            std::cout << "[Pipeline] No results found\n";
            return {};
        }

        // 6. Rank results
        auto queryTerms = tokenize(queryStr);
        auto results = rank(*resultList, queryTerms);

        // 7. Generate snippets
        results = generateSnippets(results, queryTerms);

        // 8. Cache results
        cache_.put(queryStr, results);

        std::cout << "[Pipeline] " << results.size() << " results using "
                  << ranker_->getName() << "\n";
        return results;
    }

private:
    std::unique_ptr<QueryNode> parse(const std::string& queryStr) {
        auto tokens = tokenize(queryStr);
        if (tokens.empty()) return std::make_unique<TermNode>("");

        if (tokens.size() == 1) return std::make_unique<TermNode>(tokens[0]);

        // Build balanced AND tree
        auto node = std::make_unique<TermNode>(tokens[0]);
        for (size_t i = 1; i < tokens.size(); ++i) {
            node = std::make_unique<AndNode>(
                std::move(node),
                std::make_unique<TermNode>(tokens[i])
            );
        }
        return node;
    }

    std::string spellCheck(const std::string& queryStr) {
        auto tokens = tokenize(queryStr);
        std::string corrected;
        for (size_t i = 0; i < tokens.size(); ++i) {
            if (i > 0) corrected += " ";
            corrected += spellChecker_.correct(tokens[i]);
        }
        return corrected;
    }

    std::vector<SearchResult> rank(const PostingList& list,
                                    const std::vector<std::string>& queryTerms) {
        std::vector<SearchResult> results;
        for (const auto& posting : list.getPostings()) {
            double score = ranker_->score(posting, queryTerms, index_);
            results.push_back({posting.docId, "", "", "", score, posting.positions});
        }
        std::sort(results.begin(), results.end(),
                  [](const SearchResult& a, const SearchResult& b) {
                      return a.score > b.score;
                  });
        return results;
    }

    std::vector<SearchResult> generateSnippets(
            std::vector<SearchResult>& results,
            const std::vector<std::string>& queryTerms) {
        for (auto& result : results) {
            std::string snippet = "This is a sample snippet for document " +
                                  std::to_string(result.docId) + " containing ";
            for (const auto& term : queryTerms) {
                snippet += "<b>" + term + "</b> ";
            }
            snippet += "and surrounding context from the document body...";
            result.snippet = snippet;
        }
        return results;
    }

    static std::vector<std::string> tokenize(const std::string& text) {
        std::vector<std::string> tokens;
        std::string current;
        for (char c : text) {
            if (std::isalnum(c)) current += std::tolower(c);
            else if (!current.empty()) {
                tokens.push_back(current);
                current.clear();
            }
        }
        if (!current.empty()) tokens.push_back(current);
        return tokens;
    }
};

// ============================================================
// PageRank (simplified)
// ============================================================

class PageRank {
    std::unordered_map<int, std::vector<int>> links_; // docId -> outbound link docIds
    std::unordered_map<int, double> ranks_;
    double damping_{0.85};
    int iterations_{10};

public:
    void addLink(int from, int to) { links_[from].push_back(to); }

    void compute(int numDocs) {
        double initialRank = 1.0 / numDocs;
        for (int i = 0; i < numDocs; ++i) ranks_[i] = initialRank;

        for (int iter = 0; iter < iterations_; ++iter) {
            std::unordered_map<int, double> newRanks;
            double danglingSum = 0.0;

            for (auto& [docId, outLinks] : links_) {
                if (!outLinks.empty()) {
                    double share = ranks_[docId] / outLinks.size();
                    for (int target : outLinks) {
                        newRanks[target] += share;
                    }
                } else {
                    danglingSum += ranks_[docId];
                }
            }

            double uniformShare = danglingSum / numDocs;
            for (int i = 0; i < numDocs; ++i) {
                double pr = (1.0 - damping_) / numDocs +
                            damping_ * (newRanks[i] + uniformShare);
                ranks_[i] = pr;
            }
        }
    }

    double getRank(int docId) const {
        auto it = ranks_.find(docId);
        return (it != ranks_.end()) ? it->second : 0.15;
    }
};

// ============================================================
// Usage Example
// ============================================================

int main() {
    // Build index
    InvertedIndex index;
    auto& dict = TermDictionary::getInstance();

    std::vector<Document> docs = {
        {1, "https://example.com/doc1", "C++ Programming Guide",
         "C++ is a powerful programming language for systems development", {}, 1000, 0.0},
        {2, "https://example.com/doc2", "JavaScript Web Development",
         "JavaScript powers modern web applications with dynamic content", {}, 1001, 0.0},
        {3, "https://example.com/doc3", "Python Data Science",
         "Python is widely used for data science and machine learning", {}, 1002, 0.0},
        {4, "https://example.com/doc4", "C++ vs Java",
         "Both C++ and Java are popular programming languages for enterprise", {}, 1003, 0.0},
    };

    for (auto& doc : docs) {
        index.addDocument(doc);
    }

    std::cout << "Index built with " << dict.size() << " unique terms\n";

    // Compute PageRank
    PageRank pr;
    pr.addLink(1, 2);
    pr.addLink(1, 3);
    pr.addLink(2, 1);
    pr.addLink(2, 4);
    pr.addLink(3, 1);
    pr.addLink(4, 2);
    pr.addLink(4, 3);
    pr.compute(5);

    std::cout << "PageRank computed\n";

    // Run query pipeline
    SpellChecker spellChecker(dict);
    auto pipeline = std::make_unique<QueryPipeline>(
        std::make_unique<BM25Ranker>(),
        spellChecker,
        index
    );

    std::cout << "\n--- Query: programming language ---\n";
    auto results = pipeline->execute("programming language");
    for (const auto& r : results) {
        std::cout << "  Doc " << r.docId << " score=" << r.score
                  << " snippet: " << r.snippet << "\n";
    }

    std::cout << "\n--- Spell check test ---\n";
    std::cout << "  'programming' -> " << spellChecker.correct("programming") << "\n";
    std::cout << "  'langage' -> " << spellChecker.correct("langage") << "\n";
    auto sug = spellChecker.suggestions("langage", 3);
    std::cout << "  suggestions for 'langage':";
    for (const auto& s : sug) std::cout << " " << s;
    std::cout << "\n";

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Term Dictionary (Flyweight)
// ============================================================

class TermDictionary {
    constructor() {
        this.termToId = new Map();
        this.idToTerm = new Map();
        this.termDf = new Map(); // document frequency
        this.nextId = 1;
    }

    static getInstance() {
        if (!TermDictionary._instance) TermDictionary._instance = new TermDictionary();
        return TermDictionary._instance;
    }

    getOrCreateTermId(term) {
        if (this.termToId.has(term)) return this.termToId.get(term);
        const id = this.nextId++;
        this.termToId.set(term, id);
        this.idToTerm.set(id, term);
        this.termDf.set(id, 0);
        return id;
    }

    getTermId(term) { return this.termToId.get(term) ?? -1; }
    getTerm(termId) { return this.idToTerm.get(termId) ?? ''; }
    getDocumentFrequency(termId) { return this.termDf.get(termId) ?? 0; }
    incrementDf(termId) { this.termDf.set(termId, (this.termDf.get(termId) ?? 0) + 1); }
    size() { return this.termToId.size; }
}

// ============================================================
// Posting List
// ============================================================

class PostingList {
    constructor(termId) {
        this.termId = termId;
        this.postings = [];
        this.documentFrequency = 0;
    }

    addPosting(docId, position) {
        const last = this.postings[this.postings.length - 1];
        if (last && last.docId === docId) {
            last.termFreq++;
            last.positions.push(position);
        } else {
            this.postings.push({ docId, termFreq: 1, positions: [position] });
            this.documentFrequency++;
            TermDictionary.getInstance().incrementDf(this.termId);
        }
    }

    intersect(other) {
        const result = new PostingList(this.termId);
        let i = 0, j = 0;
        while (i < this.postings.length && j < other.postings.length) {
            if (this.postings[i].docId < other.postings[j].docId) i++;
            else if (this.postings[i].docId > other.postings[j].docId) j++;
            else { result.addPosting(this.postings[i].docId, 0); i++; j++; }
        }
        return result;
    }

    unite(other) {
        const result = new PostingList(this.termId);
        let i = 0, j = 0;
        while (i < this.postings.length || j < other.postings.length) {
            if (j >= other.postings.length ||
                (i < this.postings.length && this.postings[i].docId < other.postings[j].docId)) {
                result.addPosting(this.postings[i].docId, 0);
                i++;
            } else if (i >= this.postings.length ||
                       (j < other.postings.length && other.postings[j].docId < this.postings[i].docId)) {
                result.addPosting(other.postings[j].docId, 0);
                j++;
            } else {
                result.addPosting(this.postings[i].docId, 0);
                i++; j++;
            }
        }
        return result;
    }

    size() { return this.postings.length; }
}

// ============================================================
// Inverted Index
// ============================================================

class InvertedIndex {
    constructor() {
        this.postingsByTerm = new Map();
        this.totalDocs = 0;
    }

    addDocument(doc) {
        this.totalDocs++;
        const dict = TermDictionary.getInstance();
        const tokens = this._tokenize(`${doc.title} ${doc.body}`);

        tokens.forEach((rawToken, pos) => {
            const term = this._normalize(rawToken);
            const termId = dict.getOrCreateTermId(term);
            if (!this.postingsByTerm.has(termId)) {
                this.postingsByTerm.set(termId, new PostingList(termId));
            }
            this.postingsByTerm.get(termId).addPosting(doc.docId, pos);
        });
    }

    getPostings(term) {
        const termId = TermDictionary.getInstance().getTermId(this._normalize(term));
        if (termId === -1) return null;
        return this.postingsByTerm.get(termId) ?? null;
    }

    getPostingsById(termId) {
        return this.postingsByTerm.get(termId) ?? null;
    }

    getTotalDocs() { return this.totalDocs; }
    getAvgDocLength() { return 200; }

    _tokenize(text) {
        return text.toLowerCase().split(/[^a-z0-9]+/).filter(t => t.length > 0);
    }

    _normalize(term) { return term.toLowerCase(); }
}

// ============================================================
// Query Expression Tree (Composite)
// ============================================================

class QueryNode {
    evaluate(index) { throw new Error('Not implemented'); }
}

class TermNode extends QueryNode {
    constructor(term) { super(); this.term = term; }
    evaluate(index) { return index.getPostings(this.term); }
    toString() { return this.term; }
}

class AndNode extends QueryNode {
    constructor(left, right) { super(); this.left = left; this.right = right; }
    evaluate(index) {
        const left = this.left.evaluate(index);
        const right = this.right.evaluate(index);
        if (!left || !right) return null;
        return left.intersect(right);
    }
    toString() { return `( ${this.left.toString()} AND ${this.right.toString()} )`; }
}

class OrNode extends QueryNode {
    constructor(left, right) { super(); this.left = left; this.right = right; }
    evaluate(index) {
        const left = this.left.evaluate(index);
        const right = this.right.evaluate(index);
        if (!left && !right) return null;
        if (!left) return right;
        if (!right) return left;
        return left.unite(right);
    }
    toString() { return `( ${this.left.toString()} OR ${this.right.toString()} )`; }
}

// ============================================================
// Ranking Strategies
// ============================================================

class RankingStrategy {
    score(posting, queryTerms, index) { throw new Error('Not implemented'); }
}

class TFIDFRanker extends RankingStrategy {
    score(posting, queryTerms, index) {
        let total = 0;
        const N = index.getTotalDocs();
        for (const term of queryTerms) {
            const postings = index.getPostings(term);
            if (!postings) continue;
            const df = postings.documentFrequency;
            const idf = Math.log(1 + (N - df + 0.5) / (df + 0.5));
            const tf = 1 + Math.log(1 + posting.termFreq);
            total += tf * idf;
        }
        return total;
    }
}

class BM25Ranker extends RankingStrategy {
    constructor(k1 = 1.2, b = 0.75) { super(); this.k1 = k1; this.b = b; }
    score(posting, queryTerms, index) {
        let total = 0;
        const N = index.getTotalDocs();
        const avgdl = index.getAvgDocLength();
        const docLen = posting.termFreq * 20;

        for (const term of queryTerms) {
            const postings = index.getPostings(term);
            if (!postings) continue;
            const df = postings.documentFrequency;
            const idf = Math.log(1 + (N - df + 0.5) / (df + 0.5));
            const tf = posting.termFreq;
            total += idf * (tf * (this.k1 + 1)) / (tf + this.k1 * (1 - this.b + this.b * docLen / avgdl));
        }
        return total;
    }
}

// ============================================================
// Spell Checker
// ============================================================

class SpellChecker {
    constructor(dictionary, maxEditDistance = 2) {
        this.dictionary = dictionary;
        this.maxEditDistance = maxEditDistance;
    }

    levenshtein(a, b) {
        const dp = Array.from({ length: a.length + 1 }, () => new Array(b.length + 1).fill(0));
        for (let i = 0; i <= a.length; i++) dp[i][0] = i;
        for (let j = 0; j <= b.length; j++) dp[0][j] = j;
        for (let i = 1; i <= a.length; i++) {
            for (let j = 1; j <= b.length; j++) {
                const cost = a[i - 1] === b[j - 1] ? 0 : 1;
                dp[i][j] = Math.min(dp[i - 1][j] + 1, dp[i][j - 1] + 1, dp[i - 1][j - 1] + cost);
            }
        }
        return dp[a.length][b.length];
    }

    correct(term) {
        if (this.dictionary.getTermId(term) !== -1) return term;
        let best = term;
        let bestDist = this.maxEditDistance + 1;
        let bestFreq = 0;

        for (let id = 1; id <= this.dictionary.size(); id++) {
            const candidate = this.dictionary.getTerm(id);
            if (!candidate) continue;
            const dist = this.levenshtein(term, candidate);
            const freq = this.dictionary.getDocumentFrequency(id);
            if (dist < bestDist || (dist === bestDist && freq > bestFreq)) {
                best = candidate;
                bestDist = dist;
                bestFreq = freq;
            }
        }
        return best;
    }

    suggestions(term, maxResults = 5) {
        const scored = [];
        for (let id = 1; id <= this.dictionary.size(); id++) {
            const candidate = this.dictionary.getTerm(id);
            if (!candidate) continue;
            const dist = this.levenshtein(term, candidate);
            if (dist <= this.maxEditDistance) scored.push({ dist, candidate });
        }
        scored.sort((a, b) => a.dist - b.dist);
        return scored.slice(0, maxResults).map(s => s.candidate);
    }
}

// ============================================================
// Query Pipeline (Template Method)
// ============================================================

class QueryPipeline {
    constructor(ranker, spellChecker, index) {
        this.ranker = ranker;
        this.spellChecker = spellChecker;
        this.index = index;
        this.cache = new Map();
    }

    execute(queryStr) {
        // 1. Check cache
        if (this.cache.has(queryStr)) {
            console.log(`[Pipeline] Cache HIT for: ${queryStr}`);
            return this.cache.get(queryStr);
        }

        // 2. Parse
        const queryTree = this._parse(queryStr);
        console.log(`[Pipeline] Parsed: ${queryTree.toString()}`);

        // 3. Spell check
        const corrected = this._spellCheck(queryStr);
        if (corrected !== queryStr) {
            console.log(`[Pipeline] Corrected: ${queryStr} -> ${corrected}`);
        }

        // 4. Retrieve
        const resultList = queryTree.evaluate(this.index);
        if (!resultList) {
            console.log('[Pipeline] No results found');
            return [];
        }

        // 5. Rank
        const queryTerms = queryStr.toLowerCase().split(/[^a-z0-9]+/).filter(t => t);
        const results = this._rank(resultList, queryTerms);

        // 6. Generate snippets
        const finalResults = this._generateSnippets(results, queryTerms);
        this.cache.set(queryStr, finalResults);

        console.log(`[Pipeline] ${finalResults.length} results using ${this.ranker.constructor.name}`);
        return finalResults;
    }

    _parse(queryStr) {
        const tokens = queryStr.toLowerCase().split(/[^a-z0-9]+/).filter(t => t);
        if (tokens.length === 0) return new TermNode('');
        if (tokens.length === 1) return new TermNode(tokens[0]);

        let node = new TermNode(tokens[0]);
        for (let i = 1; i < tokens.length; i++) {
            node = new AndNode(node, new TermNode(tokens[i]));
        }
        return node;
    }

    _spellCheck(queryStr) {
        return queryStr.toLowerCase().split(/[^a-z0-9]+/)
            .filter(t => t)
            .map(t => this.spellChecker.correct(t))
            .join(' ');
    }

    _rank(list, queryTerms) {
        const results = [];
        for (const posting of list.postings) {
            const score = this.ranker.score(posting, queryTerms, this.index);
            results.push({ docId: posting.docId, url: '', title: '', snippet: '', score, matchPositions: posting.positions });
        }
        results.sort((a, b) => b.score - a.score);
        return results;
    }

    _generateSnippets(results, queryTerms) {
        return results.map(r => {
            let snippet = `This is a sample snippet for document ${r.docId} containing `;
            snippet += queryTerms.map(t => `<b>${t}</b>`).join(' ');
            snippet += ' and surrounding context from the document body...';
            return { ...r, snippet };
        });
    }
}

// ============================================================
// PageRank (simplified)
// ============================================================

class PageRank {
    constructor(damping = 0.85, iterations = 10) {
        this.links = new Map();
        this.ranks = new Map();
        this.damping = damping;
        this.iterations = iterations;
    }

    addLink(from, to) {
        if (!this.links.has(from)) this.links.set(from, []);
        this.links.get(from).push(to);
    }

    compute(numDocs) {
        const initialRank = 1 / numDocs;
        for (let i = 0; i < numDocs; i++) this.ranks.set(i, initialRank);

        for (let iter = 0; iter < this.iterations; iter++) {
            const newRanks = new Map();
            let danglingSum = 0;

            for (const [docId, outLinks] of this.links) {
                if (outLinks.length > 0) {
                    const share = this.ranks.get(docId) / outLinks.length;
                    for (const target of outLinks) {
                        newRanks.set(target, (newRanks.get(target) || 0) + share);
                    }
                } else {
                    danglingSum += this.ranks.get(docId);
                }
            }

            const uniformShare = danglingSum / numDocs;
            for (let i = 0; i < numDocs; i++) {
                const pr = (1 - this.damping) / numDocs +
                           this.damping * ((newRanks.get(i) || 0) + uniformShare);
                this.ranks.set(i, pr);
            }
        }
    }

    getRank(docId) { return this.ranks.get(docId) ?? 0.15; }
}

// ============================================================
// Usage Example
// ============================================================

const index = new InvertedIndex();
const dict = TermDictionary.getInstance();

const docs = [
    { docId: 1, url: 'https://example.com/doc1', title: 'C++ Programming Guide',
      body: 'C++ is a powerful programming language for systems development', crawlTimestamp: 1000 },
    { docId: 2, url: 'https://example.com/doc2', title: 'JavaScript Web Development',
      body: 'JavaScript powers modern web applications with dynamic content', crawlTimestamp: 1001 },
    { docId: 3, url: 'https://example.com/doc3', title: 'Python Data Science',
      body: 'Python is widely used for data science and machine learning', crawlTimestamp: 1002 },
    { docId: 4, url: 'https://example.com/doc4', title: 'C++ vs Java',
      body: 'Both C++ and Java are popular programming languages for enterprise', crawlTimestamp: 1003 },
];

docs.forEach(d => index.addDocument(d));
console.log(`Index built with ${dict.size()} unique terms`);

// PageRank
const pr = new PageRank();
pr.addLink(1, 2); pr.addLink(1, 3);
pr.addLink(2, 1); pr.addLink(2, 4);
pr.addLink(3, 1); pr.addLink(4, 2); pr.addLink(4, 3);
pr.compute(5);

// Spell checking
const spellChecker = new SpellChecker(dict);
const pipeline = new QueryPipeline(new BM25Ranker(), spellChecker, index);

console.log('\n--- Query: programming language ---');
const results = pipeline.execute('programming language');
results.forEach(r => console.log(`  Doc ${r.docId} score=${r.score.toFixed(4)} snippet: ${r.snippet}`));

console.log('\n--- Spell check test ---');
console.log(`  'programming' -> ${spellChecker.correct('programming')}`);
console.log(`  'langage' -> ${spellChecker.correct('langage')}`);
console.log(`  suggestions for 'langage': ${spellChecker.suggestions('langage', 3).join(', ')}`);
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

interface Document {
    docId: number;
    url: string;
    title: string;
    body: string;
    metadata: Record<string, string>;
    crawlTimestamp: number;
    pageRank: number;
}

interface Posting {
    docId: number;
    termFreq: number;
    positions: number[];
}

interface SearchResult {
    docId: number;
    url: string;
    title: string;
    snippet: string;
    score: number;
    matchPositions: number[];
}

// ============================================================
// Term Dictionary (Flyweight)
// ============================================================

class TermDictionary {
    private termToId: Map<string, number> = new Map();
    private idToTerm: Map<number, string> = new Map();
    private termDf: Map<number, number> = new Map();
    private nextId: number = 1;

    private static _instance: TermDictionary;
    static getInstance(): TermDictionary {
        if (!TermDictionary._instance) TermDictionary._instance = new TermDictionary();
        return TermDictionary._instance;
    }

    getOrCreateTermId(term: string): number {
        const existing = this.termToId.get(term);
        if (existing !== undefined) return existing;
        const id = this.nextId++;
        this.termToId.set(term, id);
        this.idToTerm.set(id, term);
        this.termDf.set(id, 0);
        return id;
    }

    getTermId(term: string): number { return this.termToId.get(term) ?? -1; }
    getTerm(termId: number): string { return this.idToTerm.get(termId) ?? ''; }
    getDocumentFrequency(termId: number): number { return this.termDf.get(termId) ?? 0; }
    incrementDf(termId: number): void {
        this.termDf.set(termId, (this.termDf.get(termId) ?? 0) + 1);
    }
    size(): number { return this.termToId.size; }
}

// ============================================================
// Posting List
// ============================================================

class PostingList {
    public postings: Posting[] = [];
    public documentFrequency: number = 0;

    constructor(public readonly termId: number) {}

    addPosting(docId: number, position: number): void {
        const last = this.postings[this.postings.length - 1];
        if (last && last.docId === docId) {
            last.termFreq++;
            last.positions.push(position);
        } else {
            this.postings.push({ docId, termFreq: 1, positions: [position] });
            this.documentFrequency++;
            TermDictionary.getInstance().incrementDf(this.termId);
        }
    }

    intersect(other: PostingList): PostingList {
        const result = new PostingList(this.termId);
        let i = 0, j = 0;
        while (i < this.postings.length && j < other.postings.length) {
            if (this.postings[i]!.docId < other.postings[j]!.docId) i++;
            else if (this.postings[i]!.docId > other.postings[j]!.docId) j++;
            else { result.addPosting(this.postings[i]!.docId, 0); i++; j++; }
        }
        return result;
    }

    unite(other: PostingList): PostingList {
        const result = new PostingList(this.termId);
        let i = 0, j = 0;
        while (i < this.postings.length || j < other.postings.length) {
            if (j >= other.postings.length ||
                (i < this.postings.length && this.postings[i]!.docId < other.postings[j]!.docId)) {
                result.addPosting(this.postings[i]!.docId, 0);
                i++;
            } else if (i >= this.postings.length ||
                       (j < other.postings.length && other.postings[j]!.docId < this.postings[i]!.docId)) {
                result.addPosting(other.postings[j]!.docId, 0);
                j++;
            } else {
                result.addPosting(this.postings[i]!.docId, 0);
                i++; j++;
            }
        }
        return result;
    }

    size(): number { return this.postings.length; }
}

// ============================================================
// Inverted Index
// ============================================================

class InvertedIndex {
    private postingsByTerm: Map<number, PostingList> = new Map();
    public totalDocs: number = 0;

    addDocument(doc: Document): void {
        this.totalDocs++;
        const dict = TermDictionary.getInstance();
        const tokens = this.tokenize(`${doc.title} ${doc.body}`);

        tokens.forEach((rawToken, pos) => {
            const term = this.normalize(rawToken);
            const termId = dict.getOrCreateTermId(term);
            if (!this.postingsByTerm.has(termId)) {
                this.postingsByTerm.set(termId, new PostingList(termId));
            }
            this.postingsByTerm.get(termId)!.addPosting(doc.docId, pos);
        });
    }

    getPostings(term: string): PostingList | null {
        const termId = TermDictionary.getInstance().getTermId(this.normalize(term));
        if (termId === -1) return null;
        return this.postingsByTerm.get(termId) ?? null;
    }

    getPostingsById(termId: number): PostingList | null {
        return this.postingsByTerm.get(termId) ?? null;
    }

    getTotalDocs(): number { return this.totalDocs; }
    getAvgDocLength(): number { return 200; }

    private tokenize(text: string): string[] {
        return text.toLowerCase().split(/[^a-z0-9]+/).filter(t => t.length > 0);
    }

    private normalize(term: string): string { return term.toLowerCase(); }
}

// ============================================================
// Query Expression Tree (Composite)
// ============================================================

abstract class QueryNode {
    abstract evaluate(index: InvertedIndex): PostingList | null;
    abstract toString(): string;
}

class TermNode extends QueryNode {
    constructor(public term: string) { super(); }
    evaluate(index: InvertedIndex): PostingList | null { return index.getPostings(this.term); }
    toString(): string { return this.term; }
}

class AndNode extends QueryNode {
    constructor(public left: QueryNode, public right: QueryNode) { super(); }
    evaluate(index: InvertedIndex): PostingList | null {
        const left = this.left.evaluate(index);
        const right = this.right.evaluate(index);
        if (!left || !right) return null;
        return left.intersect(right);
    }
    toString(): string { return `( ${this.left.toString()} AND ${this.right.toString()} )`; }
}

class OrNode extends QueryNode {
    constructor(public left: QueryNode, public right: QueryNode) { super(); }
    evaluate(index: InvertedIndex): PostingList | null {
        const left = this.left.evaluate(index);
        const right = this.right.evaluate(index);
        if (!left && !right) return null;
        if (!left) return right;
        if (!right) return left;
        return left.unite(right);
    }
    toString(): string { return `( ${this.left.toString()} OR ${this.right.toString()} )`; }
}

// ============================================================
// Ranking Strategy
// ============================================================

interface RankingStrategy {
    score(posting: Posting, queryTerms: string[], index: InvertedIndex): number;
    getName(): string;
}

class TFIDFRanker implements RankingStrategy {
    score(posting: Posting, queryTerms: string[], index: InvertedIndex): number {
        let total = 0;
        const N = index.getTotalDocs();
        for (const term of queryTerms) {
            const postings = index.getPostings(term);
            if (!postings) continue;
            const df = postings.documentFrequency;
            const idf = Math.log(1 + (N - df + 0.5) / (df + 0.5));
            const tf = 1 + Math.log(1 + posting.termFreq);
            total += tf * idf;
        }
        return total;
    }
    getName(): string { return 'TF-IDF'; }
}

class BM25Ranker implements RankingStrategy {
    constructor(private k1: number = 1.2, private b: number = 0.75) {}
    score(posting: Posting, queryTerms: string[], index: InvertedIndex): number {
        let total = 0;
        const N = index.getTotalDocs();
        const avgdl = index.getAvgDocLength();
        const docLen = posting.termFreq * 20;

        for (const term of queryTerms) {
            const postings = index.getPostings(term);
            if (!postings) continue;
            const df = postings.documentFrequency;
            const idf = Math.log(1 + (N - df + 0.5) / (df + 0.5));
            const tf = posting.termFreq;
            total += idf * (tf * (this.k1 + 1)) / (tf + this.k1 * (1 - this.b + this.b * docLen / avgdl));
        }
        return total;
    }
    getName(): string { return 'BM25'; }
}

// ============================================================
// Spell Checker
// ============================================================

class SpellChecker {
    constructor(
        private dictionary: TermDictionary,
        private maxEditDistance: number = 2
    ) {}

    private levenshtein(a: string, b: string): number {
        const dp: number[][] = Array.from({ length: a.length + 1 },
            () => new Array(b.length + 1).fill(0));
        for (let i = 0; i <= a.length; i++) dp[i]![0] = i;
        for (let j = 0; j <= b.length; j++) dp[0]![j] = j;
        for (let i = 1; i <= a.length; i++) {
            for (let j = 1; j <= b.length; j++) {
                const cost = a[i - 1] === b[j - 1] ? 0 : 1;
                dp[i]![j] = Math.min(dp[i - 1]![j]! + 1, dp[i]![j - 1]! + 1, dp[i - 1]![j - 1]! + cost);
            }
        }
        return dp[a.length]![b.length]!;
    }

    correct(term: string): string {
        if (this.dictionary.getTermId(term) !== -1) return term;
        let best = term;
        let bestDist = this.maxEditDistance + 1;
        let bestFreq = 0;

        for (let id = 1; id <= this.dictionary.size(); id++) {
            const candidate = this.dictionary.getTerm(id);
            if (!candidate) continue;
            const dist = this.levenshtein(term, candidate);
            const freq = this.dictionary.getDocumentFrequency(id);
            if (dist < bestDist || (dist === bestDist && freq > bestFreq)) {
                best = candidate;
                bestDist = dist;
                bestFreq = freq;
            }
        }
        return best;
    }

    suggestions(term: string, maxResults: number = 5): string[] {
        const scored: Array<{ dist: number; candidate: string }> = [];
        for (let id = 1; id <= this.dictionary.size(); id++) {
            const candidate = this.dictionary.getTerm(id);
            if (!candidate) continue;
            const dist = this.levenshtein(term, candidate);
            if (dist <= this.maxEditDistance) scored.push({ dist, candidate });
        }
        scored.sort((a, b) => a.dist - b.dist);
        return scored.slice(0, maxResults).map(s => s.candidate);
    }
}

// ============================================================
// Query Pipeline (Template Method)
// ============================================================

class QueryPipeline {
    private cache: Map<string, SearchResult[]> = new Map();

    constructor(
        private ranker: RankingStrategy,
        private spellChecker: SpellChecker,
        private index: InvertedIndex
    ) {}

    execute(queryStr: string): SearchResult[] {
        if (this.cache.has(queryStr)) {
            console.log(`[Pipeline] Cache HIT for: ${queryStr}`);
            return this.cache.get(queryStr)!;
        }

        const queryTree = this.parse(queryStr);
        console.log(`[Pipeline] Parsed: ${queryTree.toString()}`);

        const corrected = this.spellCheckQuery(queryStr);
        if (corrected !== queryStr) {
            console.log(`[Pipeline] Corrected: ${queryStr} -> ${corrected}`);
        }

        const resultList = queryTree.evaluate(this.index);
        if (!resultList) {
            console.log('[Pipeline] No results found');
            return [];
        }

        const queryTerms = queryStr.toLowerCase().split(/[^a-z0-9]+/).filter(t => t.length > 0);
        const results = this.rank(resultList, queryTerms);
        const finalResults = this.generateSnippets(results, queryTerms);

        this.cache.set(queryStr, finalResults);
        console.log(`[Pipeline] ${finalResults.length} results using ${this.ranker.getName()}`);
        return finalResults;
    }

    private parse(queryStr: string): QueryNode {
        const tokens = queryStr.toLowerCase().split(/[^a-z0-9]+/).filter(t => t.length > 0);
        if (tokens.length === 0) return new TermNode('');
        if (tokens.length === 1) return new TermNode(tokens[0]!);

        let node: QueryNode = new TermNode(tokens[0]!);
        for (let i = 1; i < tokens.length; i++) {
            node = new AndNode(node, new TermNode(tokens[i]!));
        }
        return node;
    }

    private spellCheckQuery(queryStr: string): string {
        return queryStr.toLowerCase().split(/[^a-z0-9]+/)
            .filter(t => t.length > 0)
            .map(t => this.spellChecker.correct(t))
            .join(' ');
    }

    private rank(list: PostingList, queryTerms: string[]): SearchResult[] {
        const results: SearchResult[] = [];
        for (const posting of list.postings) {
            const score = this.ranker.score(posting, queryTerms, this.index);
            results.push({
                docId: posting.docId,
                url: '', title: '', snippet: '',
                score,
                matchPositions: posting.positions
            });
        }
        results.sort((a, b) => b.score - a.score);
        return results;
    }

    private generateSnippets(results: SearchResult[], queryTerms: string[]): SearchResult[] {
        return results.map(r => {
            const highlighted = queryTerms.map(t => `<b>${t}</b>`).join(' ');
            return {
                ...r,
                snippet: `This is a sample snippet for document ${r.docId} containing ${highlighted} and surrounding context from the document body...`
            };
        });
    }
}

// ============================================================
// PageRank (simplified)
// ============================================================

class PageRank {
    private links: Map<number, number[]> = new Map();
    private ranks: Map<number, number> = new Map();

    constructor(
        private damping: number = 0.85,
        private iterations: number = 10
    ) {}

    addLink(from: number, to: number): void {
        if (!this.links.has(from)) this.links.set(from, []);
        this.links.get(from)!.push(to);
    }

    compute(numDocs: number): void {
        const initialRank = 1 / numDocs;
        for (let i = 0; i < numDocs; i++) this.ranks.set(i, initialRank);

        for (let iter = 0; iter < this.iterations; iter++) {
            const newRanks: Map<number, number> = new Map();
            let danglingSum = 0;

            for (const [docId, outLinks] of this.links) {
                if (outLinks.length > 0) {
                    const share = this.ranks.get(docId)! / outLinks.length;
                    for (const target of outLinks) {
                        newRanks.set(target, (newRanks.get(target) ?? 0) + share);
                    }
                } else {
                    danglingSum += this.ranks.get(docId)!;
                }
            }

            const uniformShare = danglingSum / numDocs;
            for (let i = 0; i < numDocs; i++) {
                const pr = (1 - this.damping) / numDocs +
                           this.damping * ((newRanks.get(i) ?? 0) + uniformShare);
                this.ranks.set(i, pr);
            }
        }
    }

    getRank(docId: number): number { return this.ranks.get(docId) ?? 0.15; }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Pipe as QueryPipeline
    participant Cache as QueryCache
    participant Parser as QueryParser
    participant Spell as SpellChecker
    participant Tree as QueryNode (Composite)
    participant Index as InvertedIndex
    participant Ranker as RankingStrategy
    participant PR as PageRank

    User->>Pipe: execute("programming language")

    Pipe->>Cache: get("programming language")
    Cache-->>Pipe: miss

    Pipe->>Parser: parse("programming language")
    Parser->>Parser: tokenize, normalize
    Parser-->>Pipe: AndNode(TermNode("programming"), TermNode("language"))

    Pipe->>Spell: correct("programming")
    Spell->>Spell: check TermDictionary
    Spell-->>Pipe: "programming" (no correction needed)

    Pipe->>Spell: correct("language")
    Spell-->>Pipe: "language" (no correction needed)

    Pipe->>Tree: evaluate(index)
    Tree->>Index: getPostings("programming")
    Index-->>Tree: PostingList{termId=1, docs=[1,4]}

    Tree->>Index: getPostings("language")
    Index-->>Tree: PostingList{termId=2, docs=[1,3,4]}

    Tree->>Tree: intersect([1,4], [1,3,4])
    Tree-->>Pipe: PostingList{termId=0, docs=[1,4]}

    Pipe->>Ranker: score(posting{docId=1, tf=2}, ["programming","language"])
    Ranker->>Index: getTotalDocs()=4, getAvgDocLength()=200
    Ranker->>Ranker: BM25 formula
    Ranker-->>Pipe: 2.47

    Pipe->>Ranker: score(posting{docId=4, tf=1}, ["programming","language"])
    Ranker-->>Pipe: 1.83

    Pipe->>Ranker: score(posting{docId=1, pageRank=0.25}, [])
    Pipe->>PR: getRank(1)
    PR-->>Pipe: 0.25

    Pipe->>Pipe: combine BM25 + PageRank
    Pipe->>Pipe: sort by score desc

    Pipe->>Pipe: generateSnippets([doc1, doc4], ["programming","language"])
    Pipe->>Pipe: extract context around match positions

    Pipe->>Cache: put("programming language", results)
    Pipe-->>User: [SearchResult{docId=1, score=2.47}, SearchResult{docId=4, score=1.83}]
```

## Extensibility

1. **New ranking functions** — Implement `RankingStrategy` for learning-to-rank (LambdaMART), neural rankers (BERT cross-encoder), or time-decay scoring.

2. **Query understanding** — Add query classification (navigational/informational/transactional), entity extraction, and intent detection before the main pipeline stages.

3. **Real-time indexing** — Extend `InvertedIndex` with a write-ahead log (WAL) and in-memory buffer that flushes to segment files. `IndexWriter` merges segments lazily.

4. **Distributed search** — Partition `InvertedIndex` by term range (term-based sharding) or document range (doc-based sharding). Add a scatter-gather coordinator that fans out queries and merges results.

5. **Index compression** — Implement variable-byte encoding, delta encoding for docIds, and bit-packing for positions. The `PostingList` stores compressed byte arrays.

6. **Faceted search** — Extend `Document` with categorical fields (domain, content type, language). Add `FilterNode` to the query expression tree for efficient facet filtering via bitmaps.

7. **Personalization** — Add a `PersonalizationScorer` that boosts results based on user history, location, and preferences. The pipeline's `rank()` stage applies personalization as a final re-ranking.

8. **Search analytics** — Add `Observer` to the pipeline for query logging, click tracking, and A/B testing of ranking strategies. Logs feed back into ranking model training.
