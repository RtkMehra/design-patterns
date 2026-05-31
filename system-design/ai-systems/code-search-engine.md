# Code Search Engine

## Problem Statement

Developers need to search across large codebases spanning many repositories to find relevant code, understand usage patterns, navigate symbol definitions, and discover APIs. Traditional regex search is insufficient for semantic queries like "find the function that handles user authentication" or "show me all implementations of the Observer pattern." A code search engine combines lexical search (regex, exact match), structural search (AST-based querying), and semantic search (embeddings-based similarity) to provide comprehensive code intelligence across repositories.

## Requirements

### Functional
- Index code from multiple languages (JS, TS, Python, Go, Rust, C++, Java)
- AST parsing for structural search (find all function declarations, find all classes extending a base)
- Code embedding generation for semantic search ("find similar code to this")
- Regex search across indexed files with context snippets
- Cross-repo navigation and symbol reference tracking
- Go-to-definition and find-all-references for symbols
- Relevance-ranked results using hybrid scoring
- Incremental indexing — detect and index only changed files

### Non-functional
- Index 10M+ lines of code across 1000+ repos
- Search latency <500ms for regex, <2s for semantic search
- Index freshness within 30 seconds of git push
- Storage efficient — deduplicate identical files across repos
- Embedding cache with LRU eviction

## Core Entities / Domain Model

```
File             — Source file with path, language, content
Repository       — Git repo with clone URL, default branch
Symbol           — Named entity (function, class, variable, type, interface)
SymbolReference  — Usage of a symbol at a specific location
ASTNode          — Node in the parsed syntax tree
IndexEntry       — Mapping from symbol/file to its indexed representation
EmbeddingVector  — Dense vector representation of code
SearchQuery      — User query with type (regex, semantic, ast)
SearchResult     — Ranked hit with file, line, context, score
IndexingJob      — Unit of indexing work (a file or repo)
```

## Class Diagram

```mermaid
classDiagram
    class SearchEngine {
        +search(query) SearchResult[]
        +indexRepository(repo) void
        +getSymbols(file) Symbol[]
    }

    class SearchStrategy {
        <<interface>>
        +search(query) SearchResult[]
    }

    class RegexSearch {
        +search(query) SearchResult[]
        -regexIndex map
    }

    class SemanticSearch {
        +search(query) SearchResult[]
        -embeddingCache EmbeddingCache
        -embeddings Store
    }

    class ASTSearch {
        +search(query) SearchResult[]
        -astIndex map
    }

    class HybridSearch {
        +search(query) SearchResult[]
        -strategies vector~SearchStrategy~
        +addStrategy(strategy) void
    }

    class EmbeddingStrategy {
        <<interface>>
        +embed(code) vector~float~
    }

    class CodeBERTEmbedding {
        +embed(code) vector~float~
    }

    class UniXCoderEmbedding {
        +embed(code) vector~float~
    }

    class OpenAIEmbedding {
        +embed(code) vector~float~
    }

    class IndexingPipeline {
        <<abstract>>
        +run(job) void
        +parse(file) ASTNode*
        +extractSymbols(ast) vector~Symbol~*
        +embed(symbols) void*
        +store(symbols) void*
    }

    class ASTVisitor {
        +visit(node) void
        +visitFunctionDef(node) void
        +visitClassDef(node) void
        +visitVariableDecl(node) void
        -symbols vector~Symbol~
    }

    class Symbol {
        +name string
        +kind SymbolKind
        +file string
        +line int
        +column int
        +references vector~SymbolReference~
    }

    class RepoNode {
        +name string
        +url string
        +children vector~TreeNode~
    }

    class FolderNode {
        +path string
        +children vector~TreeNode~
    }

    class FileNode {
        +path string
        +language string
        +content LazyContent
    }

    class TreeNode {
        <<interface>>
        +getName() string
        +getChildren() vector~TreeNode~
    }

    class IndexManager {
        +getInstance() IndexManager
        +scheduleJob(job) void
        +getJobStatus(id) JobStatus
        -queue vector~IndexingJob~
    }

    class EmbeddingCache {
        +getInstance() EmbeddingCache
        +get(key) optional~vector~float~~
        +set(key, vec) void
        -cache LRUCache
    }

    class FileProxy {
        +getContent() string
        -realPath string
        -gitRepo string
        -content string
    }

    SearchStrategy <|-- RegexSearch
    SearchStrategy <|-- SemanticSearch
    SearchStrategy <|-- ASTSearch
    SearchStrategy <|-- HybridSearch
    HybridSearch o--> SearchStrategy
    EmbeddingStrategy <|-- CodeBERTEmbedding
    EmbeddingStrategy <|-- UniXCoderEmbedding
    EmbeddingStrategy <|-- OpenAIEmbedding
    IndexingPipeline <|-- ConcreteIndexingPipeline
    ASTVisitor --> Symbol
    TreeNode <|-- RepoNode
    TreeNode <|-- FolderNode
    TreeNode <|-- FileNode
    RepoNode o--> TreeNode
    FolderNode o--> TreeNode
    FileNode --> FileProxy
    IndexManager o--> IndexingJob
    SearchEngine o--> SearchStrategy
    SearchEngine o--> IndexManager
    SemanticSearch o--> EmbeddingStrategy
    SemanticSearch o--> EmbeddingCache
```

## Design Patterns Used

| Pattern | Usage | Rationale |
|---------|-------|-----------|
| **Visitor** | ASTVisitor | Traverse AST nodes to extract symbols without polluting node classes |
| **Strategy** | SearchStrategy | Swap search algorithms — regex, semantic, AST, or hybrid |
| **Strategy (x2)** | EmbeddingStrategy | Swap embedding models — CodeBERT, UniXCoder, OpenAI |
| **Template Method** | IndexingPipeline | Fixed index pipeline skeleton with overridable steps |
| **Flyweight** | Shared symbols | Reuse symbol definitions referenced across many files |
| **Composite** | Repo/Folder/File tree | Uniform tree structure for navigating repository contents |
| **Command** | IndexingJob | Encapsulate indexing operations as parameterizable commands |
| **Proxy** | LazyFileContent | Defer loading file content from git until needed |
| **Singleton** | IndexManager, EmbeddingCache | Centralized job scheduling and embedding storage |

## Implementation

### C++17

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <map>
#include <unordered_map>
#include <optional>
#include <functional>
#include <variant>
#include <sstream>
#include <algorithm>
#include <regex>
#include <random>
#include <cmath>
#include <mutex>
#include <queue>
#include <set>
#include <list>

// ─── Core Types ───────────────────────────────────────────────────────────

enum class SymbolKind { Function, Class, Variable, Interface, Type, Enum, Method, Module };

struct SymbolReference {
    std::string filePath;
    int line;
    int column;
    std::string context;
};

struct Symbol {
    std::string name;
    SymbolKind kind;
    std::string filePath;
    int line = 0;
    int column = 0;
    std::vector<SymbolReference> references;
    std::string signature;

    std::string kindToString() const {
        switch (kind) {
            case SymbolKind::Function: return "function";
            case SymbolKind::Class: return "class";
            case SymbolKind::Variable: return "variable";
            case SymbolKind::Interface: return "interface";
            case SymbolKind::Type: return "type";
            case SymbolKind::Enum: return "enum";
            case SymbolKind::Method: return "method";
            case SymbolKind::Module: return "module";
        }
        return "unknown";
    }
};

struct SearchResult {
    std::string filePath;
    std::string repository;
    int line = 0;
    int column = 0;
    std::string contextLine;
    std::string matchedText;
    double score = 0.0;
    std::string searchType; // "regex", "semantic", "ast"
    std::vector<Symbol> symbols;
};

struct SearchQuery {
    std::string query;
    std::string type; // "regex", "semantic", "ast", "hybrid"
    std::vector<std::string> languages;
    std::vector<std::string> repos;
    int maxResults = 20;
    std::optional<std::string> symbolKind; // filter by kind
};

struct IndexingJob {
    std::string id;
    std::string repoUrl;
    std::string filePath;
    std::string content;
    std::string language;
    int priority = 0;
    std::chrono::system_clock::time_point createdAt;
};

enum class JobStatus { PENDING, RUNNING, COMPLETED, FAILED };

// ─── AST Node Types ──────────────────────────────────────────────────────

struct ASTNode {
    std::string type;
    std::string value;
    int line = 0;
    int column = 0;
    std::vector<std::unique_ptr<ASTNode>> children;
};

// ─── Flyweight: SymbolFlyweightFactory ────────────────────────────────────

class SymbolFlyweightFactory {
private:
    std::unordered_map<std::string, std::shared_ptr<Symbol>> pool_;
    std::mutex mtx_;

public:
    std::shared_ptr<Symbol> getSymbol(const std::string& name, SymbolKind kind) {
        std::string key = name + ":" + std::to_string(static_cast<int>(kind));
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = pool_.find(key);
        if (it != pool_.end()) {
            return it->second;
        }
        auto sym = std::make_shared<Symbol>();
        sym->name = name;
        sym->kind = kind;
        pool_[key] = sym;
        return sym;
    }

    size_t poolSize() const {
        std::lock_guard<std::mutex> lock(mtx_);
        return pool_.size();
    }
};

// ─── Proxy: LazyFileContent ──────────────────────────────────────────────

class FileContentProxy {
private:
    std::string repoUrl_;
    std::string filePath_;
    mutable std::optional<std::string> cachedContent_;
    mutable std::once_flag loadFlag_;

    std::string loadFromGit() const {
        std::cout << "[PROXY] Loading " << filePath_ << " from git (" << repoUrl_ << ")" << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(5));
        // Simulated content
        std::string content = "// Loaded from " + repoUrl_ + ":" + filePath_ + "\n";
        content += "function example() { return 42; }\n";
        content += "class UserService { authenticate() {} }\n";
        return content;
    }

public:
    FileContentProxy(const std::string& repoUrl, const std::string& filePath)
        : repoUrl_(repoUrl), filePath_(filePath) {}

    std::string getContent() const {
        std::call_once(loadFlag_, [this]() {
            cachedContent_ = loadFromGit();
        });
        return *cachedContent_;
    }

    bool isLoaded() const {
        return cachedContent_.has_value();
    }
};

// ─── Composite: Repo Tree ────────────────────────────────────────────────

class TreeNode {
public:
    virtual ~TreeNode() = default;
    virtual std::string getName() const = 0;
    virtual std::vector<TreeNode*> getChildren() const { return {}; }
    virtual bool isLeaf() const { return true; }
};

class FileNode : public TreeNode {
private:
    std::string path_;
    std::string language_;
    std::shared_ptr<FileContentProxy> proxy_;
public:
    FileNode(const std::string& path, const std::string& lang,
             std::shared_ptr<FileContentProxy> proxy)
        : path_(path), language_(lang), proxy_(std::move(proxy)) {}

    std::string getName() const override { return path_.substr(path_.find_last_of('/') + 1); }
    std::string getFullPath() const { return path_; }
    std::string getLanguage() const { return language_; }
    std::shared_ptr<FileContentProxy> getProxy() const { return proxy_; }
};

class FolderNode : public TreeNode {
private:
    std::string path_;
    std::vector<std::unique_ptr<TreeNode>> children_;
public:
    FolderNode(const std::string& path) : path_(path) {}

    void addChild(std::unique_ptr<TreeNode> child) {
        children_.push_back(std::move(child));
    }

    std::string getName() const override {
        auto pos = path_.find_last_of('/');
        return (pos == std::string::npos) ? path_ : path_.substr(pos + 1);
    }

    std::vector<TreeNode*> getChildren() const override {
        std::vector<TreeNode*> result;
        for (const auto& child : children_) {
            result.push_back(child.get());
        }
        return result;
    }

    bool isLeaf() const override { return false; }

    template <typename Func>
    void walk(Func func) {
        for (auto& child : children_) {
            func(child.get());
            if (auto* folder = dynamic_cast<FolderNode*>(child.get())) {
                folder->walk(func);
            }
        }
    }
};

class RepoNode : public TreeNode {
private:
    std::string name_;
    std::string url_;
    std::vector<std::unique_ptr<TreeNode>> children_;
public:
    RepoNode(const std::string& name, const std::string& url)
        : name_(name), url_(url) {}

    void addChild(std::unique_ptr<TreeNode> child) {
        children_.push_back(std::move(child));
    }

    std::string getName() const override { return name_; }
    std::string getUrl() const { return url_; }

    std::vector<TreeNode*> getChildren() const override {
        std::vector<TreeNode*> result;
        for (const auto& child : children_) {
            result.push_back(child.get());
        }
        return result;
    }

    bool isLeaf() const override { return false; }
};

// ─── Visitor: ASTVisitor ─────────────────────────────────────────────────

class ASTVisitor {
private:
    std::vector<Symbol> symbols_;
    SymbolFlyweightFactory* flyweight_;
    std::string currentFile_;

    SymbolKind nodeTypeToKind(const std::string& nodeType) {
        if (nodeType == "FunctionDef" || nodeType == "FunctionDeclaration")
            return SymbolKind::Function;
        if (nodeType == "ClassDef" || nodeType == "ClassDeclaration")
            return SymbolKind::Class;
        if (nodeType == "VariableDecl" || nodeType == "VariableDeclaration")
            return SymbolKind::Variable;
        if (nodeType == "InterfaceDeclaration")
            return SymbolKind::Interface;
        if (nodeType == "EnumDeclaration")
            return SymbolKind::Enum;
        if (nodeType == "MethodDef")
            return SymbolKind::Method;
        return SymbolKind::Variable;
    }

public:
    explicit ASTVisitor(SymbolFlyweightFactory* flyweight)
        : flyweight_(flyweight) {}

    void setCurrentFile(const std::string& file) { currentFile_ = file; }

    void visit(const ASTNode* node) {
        SymbolKind kind = nodeTypeToKind(node->type);
        if (!node->value.empty()) {
            auto sym = flyweight_->getSymbol(node->value, kind);

            Symbol localSym;
            localSym.name = node->value;
            localSym.kind = kind;
            localSym.filePath = currentFile_;
            localSym.line = node->line;
            localSym.column = node->column;
            localSym.signature = node->value + "(" + std::to_string(node->children.size()) + " params)";
            symbols_.push_back(localSym);
        }

        for (const auto& child : node->children) {
            visit(child.get());
        }
    }

    const std::vector<Symbol>& getSymbols() const { return symbols_; }

    // Visit overloads for specific node types (demonstrates Visitor pattern)
    void visitFunctionDef(const ASTNode* node) {
        if (!node->value.empty()) {
            Symbol sym;
            sym.name = node->value;
            sym.kind = SymbolKind::Function;
            sym.filePath = currentFile_;
            sym.line = node->line;
            sym.column = node->column;

            // Extract parameter count and names
            std::string sig = node->value + "(";
            for (size_t i = 0; i < node->children.size(); ++i) {
                if (node->children[i]->type == "Parameter" && i > 0) sig += ", ";
                if (node->children[i]->type == "Parameter")
                    sig += node->children[i]->value;
            }
            sig += ")";
            sym.signature = sig;
            symbols_.push_back(sym);
        }
    }

    void visitClassDef(const ASTNode* node) {
        if (!node->value.empty()) {
            Symbol sym;
            sym.name = node->value;
            sym.kind = SymbolKind::Class;
            sym.filePath = currentFile_;
            sym.line = node->line;
            sym.column = node->column;

            // Extract base classes
            std::string sig = "class " + node->value;
            for (const auto& child : node->children) {
                if (child->type == "BaseClass") {
                    sig += " extends " + child->value;
                }
            }
            sym.signature = sig;
            symbols_.push_back(sym);

            // Visit children (methods, properties)
            for (const auto& child : node->children) {
                if (child->type == "MethodDef") {
                    visitFunctionDef(child.get());
                }
            }
        }
    }
};

// ─── Strategy: EmbeddingStrategy ─────────────────────────────────────────

class EmbeddingStrategy {
public:
    virtual ~EmbeddingStrategy() = default;
    virtual std::vector<float> embed(const std::string& code) = 0;
    virtual std::string getName() const = 0;
};

class CodeBERTEmbedding : public EmbeddingStrategy {
public:
    std::vector<float> embed(const std::string& code) override {
        std::cout << "[EMBED] CodeBERT embedding " << code.size() << " chars" << std::endl;
        // Simulate 768-dim embedding
        std::mt19937 gen(code.size());
        std::uniform_real_distribution<float> dist(-1.0f, 1.0f);
        std::vector<float> vec(768);
        for (auto& v : vec) v = dist(gen);
        return vec;
    }
    std::string getName() const override { return "CodeBERT"; }
};

class UniXCoderEmbedding : public EmbeddingStrategy {
public:
    std::vector<float> embed(const std::string& code) override {
        std::cout << "[EMBED] UniXCoder embedding " << code.size() << " chars" << std::endl;
        std::mt19937 gen(code.size() + 1);
        std::uniform_real_distribution<float> dist(-1.0f, 1.0f);
        std::vector<float> vec(1024);
        for (auto& v : vec) v = dist(gen);
        return vec;
    }
    std::string getName() const override { return "UniXCoder"; }
};

class OpenAIEmbedding : public EmbeddingStrategy {
public:
    std::vector<float> embed(const std::string& code) override {
        std::cout << "[EMBED] OpenAI text-embedding-3-small " << code.size() << " chars" << std::endl;
        std::mt19937 gen(code.size() + 2);
        std::uniform_real_distribution<float> dist(-1.0f, 1.0f);
        std::vector<float> vec(1536);
        for (auto& v : vec) v = dist(gen);
        return vec;
    }
    std::string getName() const override { return "OpenAIEmbed"; }
};

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
private:
    size_t maxSize_;
    std::list<std::string> lruList_;
    std::unordered_map<std::string, std::pair<std::vector<float>,
        std::list<std::string>::iterator>> cache_;
    std::mutex mtx_;
    static EmbeddingCache* instance_;
    static std::mutex staticMutex_;

    EmbeddingCache(size_t maxSize = 10000) : maxSize_(maxSize) {}

public:
    static EmbeddingCache* getInstance(size_t maxSize = 10000) {
        std::lock_guard<std::mutex> lock(staticMutex_);
        if (!instance_) {
            instance_ = new EmbeddingCache(maxSize);
        }
        return instance_;
    }

    std::optional<std::vector<float>> get(const std::string& key) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = cache_.find(key);
        if (it == cache_.end()) return std::nullopt;

        // Move to front (most recent)
        lruList_.splice(lruList_.begin(), lruList_, it->second.second);
        return it->second.first;
    }

    void set(const std::string& key, const std::vector<float>& vec) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = cache_.find(key);
        if (it != cache_.end()) {
            it->second.first = vec;
            lruList_.splice(lruList_.begin(), lruList_, it->second.second);
            return;
        }

        if (cache_.size() >= maxSize_) {
            auto last = lruList_.back();
            lruList_.pop_back();
            cache_.erase(last);
        }

        lruList_.push_front(key);
        cache_[key] = {vec, lruList_.begin()};
    }

    size_t size() const {
        std::lock_guard<std::mutex> lock(mtx_);
        return cache_.size();
    }
};

EmbeddingCache* EmbeddingCache::instance_ = nullptr;
std::mutex EmbeddingCache::staticMutex_;

// ─── Singleton: IndexManager ─────────────────────────────────────────────

class IndexManager {
private:
    std::queue<std::shared_ptr<IndexingJob>> queue_;
    std::map<std::string, JobStatus> jobStatus_;
    std::mutex mtx_;
    static IndexManager* instance_;
    static std::mutex staticMutex_;

    IndexManager() = default;

public:
    static IndexManager* getInstance() {
        std::lock_guard<std::mutex> lock(staticMutex_);
        if (!instance_) {
            instance_ = new IndexManager();
        }
        return instance_;
    }

    void scheduleJob(const IndexingJob& job) {
        std::lock_guard<std::mutex> lock(mtx_);
        queue_.push(std::make_shared<IndexingJob>(job));
        jobStatus_[job.id] = JobStatus::PENDING;
        std::cout << "[INDEX] Scheduled job: " << job.id << " for " << job.filePath << std::endl;
    }

    std::optional<std::shared_ptr<IndexingJob>> dequeueJob() {
        std::lock_guard<std::mutex> lock(mtx_);
        if (queue_.empty()) return std::nullopt;
        auto job = queue_.front();
        queue_.pop();
        jobStatus_[job->id] = JobStatus::RUNNING;
        return job;
    }

    void completeJob(const std::string& jobId, bool success) {
        std::lock_guard<std::mutex> lock(mtx_);
        jobStatus_[jobId] = success ? JobStatus::COMPLETED : JobStatus::FAILED;
    }

    JobStatus getJobStatus(const std::string& jobId) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = jobStatus_.find(jobId);
        if (it != jobStatus_.end()) return it->second;
        return JobStatus::FAILED;
    }

    size_t queueSize() {
        std::lock_guard<std::mutex> lock(mtx_);
        return queue_.size();
    }
};

IndexManager* IndexManager::instance_ = nullptr;
std::mutex IndexManager::staticMutex_;

// ─── Template Method: IndexingPipeline ───────────────────────────────────

class IndexingPipeline {
public:
    virtual ~IndexingPipeline() = default;

    void run(std::shared_ptr<IndexingJob> job) {
        std::cout << "[PIPELINE] Starting indexing for " << job->filePath << std::endl;

        auto ast = parse(job);
        if (!ast) {
            std::cout << "[PIPELINE] Parse failed for " << job->filePath << std::endl;
            IndexManager::getInstance()->completeJob(job->id, false);
            return;
        }

        auto symbols = extractSymbols(ast.get(), job->filePath);
        embed(symbols, job->filePath, job->language);
        store(symbols, job);

        IndexManager::getInstance()->completeJob(job->id, true);
        std::cout << "[PIPELINE] Completed indexing " << job->filePath
                  << " (" << symbols.size() << " symbols)" << std::endl;
    }

protected:
    virtual std::unique_ptr<ASTNode> parse(std::shared_ptr<IndexingJob>& job) {
        auto root = std::make_unique<ASTNode>();
        root->type = "Module";
        root->value = job->filePath;
        root->line = 1;

        // Language-specific parsing (simulated)
        auto lang = job->language;
        if (lang == "cpp" || lang == "c++") {
            // Simulate C++ AST
            auto func = std::make_unique<ASTNode>();
            func->type = "FunctionDef";
            func->value = "main";
            func->line = 3;
            func->children.push_back(std::make_unique<ASTNode>("Parameter", "argc", 3, 14));
            func->children.push_back(std::make_unique<ASTNode>("Parameter", "argv", 3, 20));
            root->children.push_back(std::move(func));
        } else if (lang == "javascript" || lang == "typescript") {
            auto func = std::make_unique<ASTNode>();
            func->type = "FunctionDef";
            func->value = "authenticateUser";
            func->line = 5;
            func->children.push_back(std::make_unique<ASTNode>("Parameter", "username", 5, 22));
            func->children.push_back(std::make_unique<ASTNode>("Parameter", "password", 5, 32));
            root->children.push_back(std::move(func));

            auto cls = std::make_unique<ASTNode>();
            cls->type = "ClassDef";
            cls->value = "UserService";
            cls->line = 10;
            root->children.push_back(std::move(cls));
        }

        return root;
    }

    virtual std::vector<Symbol> extractSymbols(ASTNode* ast, const std::string& filePath) {
        auto flyweight = std::make_shared<SymbolFlyweightFactory>();
        ASTVisitor visitor(flyweight.get());
        visitor.setCurrentFile(filePath);
        visitor.visit(ast);
        return visitor.getSymbols();
    }

    virtual void embed(const std::vector<Symbol>& symbols, const std::string& filePath,
                       const std::string& language) {
        auto cache = EmbeddingCache::getInstance();
        for (const auto& sym : symbols) {
            std::string key = filePath + ":" + sym.name;
            if (!cache->get(key)) {
                // Generate code snippet for embedding
                std::string codeSnippet = sym.signature + " in " + language;
                auto strategy = std::make_shared<CodeBERTEmbedding>();
                auto vec = strategy->embed(codeSnippet);
                cache->set(key, vec);
            }
        }
    }

    virtual void store(const std::vector<Symbol>& symbols, std::shared_ptr<IndexingJob>& job) {
        std::cout << "[PIPELINE] Stored " << symbols.size() << " symbols from " << job->filePath << std::endl;
    }
};

// ─── Strategy: SearchStrategy ────────────────────────────────────────────

class SearchStrategy {
public:
    virtual ~SearchStrategy() = default;
    virtual std::vector<SearchResult> search(const SearchQuery& query) = 0;
    virtual std::string getName() const = 0;
};

// ─── Regex Search ────────────────────────────────────────────────────────

class RegexSearch : public SearchStrategy {
private:
    struct FileIndex {
        std::string path;
        std::string content;
        std::string repo;
        std::vector<std::string> lines;
    };
    std::vector<FileIndex> index_;
    std::mutex mtx_;

public:
    void addToIndex(const std::string& path, const std::string& content,
                    const std::string& repo) {
        std::lock_guard<std::mutex> lock(mtx_);
        index_.push_back({path, content, repo, {}});

        // Split into lines
        std::stringstream ss(content);
        std::string line;
        while (std::getline(ss, line)) {
            index_.back().lines.push_back(line);
        }
    }

    std::vector<SearchResult> search(const SearchQuery& query) override {
        std::vector<SearchResult> results;
        std::lock_guard<std::mutex> lock(mtx_);

        try {
            std::regex pattern(query.query, std::regex::ECMAScript | std::regex::icase);

            for (const auto& file : index_) {
                if (!query.repos.empty() &&
                    std::find(query.repos.begin(), query.repos.end(), file.repo) == query.repos.end()) {
                    continue;
                }

                std::smatch match;
                std::string::const_iterator searchStart(file.content.cbegin());
                int globalLine = 1;

                while (std::regex_search(searchStart, file.content.cend(), match, pattern)) {
                    size_t matchPos = match.position();
                    // Approximate line number
                    int lineNum = globalLine + std::count(file.content.cbegin(),
                        file.content.cbegin() + (searchStart - file.content.cbegin()) + matchPos, '\n');

                    SearchResult result;
                    result.filePath = file.path;
                    result.repository = file.repo;
                    result.line = lineNum;
                    result.matchedText = match.str();
                    result.score = 1.0 / (1.0 + results.size());
                    result.searchType = "regex";

                    // Get context line
                    if (lineNum > 0 && lineNum <= (int)file.lines.size()) {
                        result.contextLine = file.lines[lineNum - 1];
                    }

                    results.push_back(result);
                    searchStart = match.suffix().first;

                    if ((int)results.size() >= query.maxResults) break;
                }

                if ((int)results.size() >= query.maxResults) break;
            }
        } catch (const std::regex_error& e) {
            std::cout << "[REGEX] Invalid pattern: " << e.what() << std::endl;
        }

        return results;
    }

    std::string getName() const override { return "regex"; }
};

// ─── Semantic Search ─────────────────────────────────────────────────────

class SemanticSearch : public SearchStrategy {
private:
    std::shared_ptr<EmbeddingStrategy> embedStrategy_;
    struct IndexEntry {
        std::string filePath;
        std::string repo;
        std::string snippet;
        std::vector<float> embedding;
    };
    std::vector<IndexEntry> entries_;

    float cosineSimilarity(const std::vector<float>& a, const std::vector<float>& b) {
        float dot = 0.0f, normA = 0.0f, normB = 0.0f;
        size_t dim = std::min(a.size(), b.size());
        for (size_t i = 0; i < dim; ++i) {
            dot += a[i] * b[i];
            normA += a[i] * a[i];
            normB += b[i] * b[i];
        }
        return dot / (std::sqrt(normA) * std::sqrt(normB) + 1e-10f);
    }

public:
    explicit SemanticSearch(std::shared_ptr<EmbeddingStrategy> strategy)
        : embedStrategy_(std::move(strategy)) {}

    void addToIndex(const std::string& filePath, const std::string& repo,
                    const std::string& snippet, const std::vector<float>& embedding) {
        entries_.push_back({filePath, repo, snippet, embedding});
    }

    std::vector<SearchResult> search(const SearchQuery& query) override {
        auto queryEmbedding = embedStrategy_->embed(query.query);
        std::vector<SearchResult> results;

        for (const auto& entry : entries_) {
            if (!query.repos.empty() &&
                std::find(query.repos.begin(), query.repos.end(), entry.repo) == query.repos.end()) {
                continue;
            }

            float sim = cosineSimilarity(queryEmbedding, entry.embedding);
            if (sim > 0.5f) {
                SearchResult result;
                result.filePath = entry.filePath;
                result.repository = entry.repo;
                result.contextLine = entry.snippet;
                result.matchedText = entry.snippet;
                result.score = sim;
                result.searchType = "semantic";
                results.push_back(result);
            }
        }

        std::sort(results.begin(), results.end(),
            [](const SearchResult& a, const SearchResult& b) {
                return a.score > b.score;
            });

        if ((int)results.size() > query.maxResults)
            results.resize(query.maxResults);

        return results;
    }

    std::string getName() const override { return "semantic"; }
};

// ─── AST Search ──────────────────────────────────────────────────────────

class ASTSearch : public SearchStrategy {
private:
    struct ASTIndex {
        std::string filePath;
        std::string repo;
        std::vector<Symbol> symbols;
    };
    std::vector<ASTIndex> index_;

public:
    void addToIndex(const std::string& filePath, const std::string& repo,
                    const std::vector<Symbol>& symbols) {
        index_.push_back({filePath, repo, symbols});
    }

    std::vector<SearchResult> search(const SearchQuery& query) override {
        std::vector<SearchResult> results;

        for (const auto& entry : index_) {
            if (!query.repos.empty() &&
                std::find(query.repos.begin(), query.repos.end(), entry.repo) == query.repos.end()) {
                continue;
            }

            for (const auto& sym : entry.symbols) {
                // Match by name (substring or exact)
                bool nameMatch = sym.name.find(query.query) != std::string::npos ||
                                 query.query.find(sym.name) != std::string::npos;

                // Match by kind if specified
                bool kindMatch = true;
                if (query.symbolKind) {
                    kindMatch = sym.kindToString() == *query.symbolKind;
                }

                if (nameMatch && kindMatch) {
                    SearchResult result;
                    result.filePath = sym.filePath;
                    result.repository = entry.repo;
                    result.line = sym.line;
                    result.column = sym.column;
                    result.contextLine = sym.signature;
                    result.matchedText = sym.name;
                    result.score = nameMatch ? 0.9 : 0.5;
                    result.searchType = "ast";
                    result.symbols.push_back(sym);

                    // Add references
                    for (const auto& ref : sym.references) {
                        result.symbols.push_back(Symbol{ref.context, SymbolKind::Variable,
                                                        ref.filePath, ref.line, ref.column, {}});
                    }

                    results.push_back(result);
                }
            }
        }

        std::sort(results.begin(), results.end(),
            [](const SearchResult& a, const SearchResult& b) {
                return a.score > b.score;
            });

        if ((int)results.size() > query.maxResults)
            results.resize(query.maxResults);

        return results;
    }

    std::string getName() const override { return "ast"; }
};

// ─── Hybrid Search ───────────────────────────────────────────────────────

class HybridSearch : public SearchStrategy {
private:
    std::vector<std::shared_ptr<SearchStrategy>> strategies_;

public:
    void addStrategy(std::shared_ptr<SearchStrategy> strategy) {
        strategies_.push_back(std::move(strategy));
    }

    std::vector<SearchResult> search(const SearchQuery& query) override {
        std::map<std::string, SearchResult> merged;

        for (auto& strategy : strategies_) {
            auto results = strategy->search(query);
            for (auto& result : results) {
                std::string key = result.filePath + ":" + std::to_string(result.line);
                auto it = merged.find(key);
                if (it == merged.end()) {
                    merged[key] = result;
                } else {
                    // Boost score for results matching multiple strategies
                    it->second.score = std::max(it->second.score, result.score) * 1.1;
                    it->second.searchType = it->second.searchType + "+" + result.searchType;
                }
            }
        }

        std::vector<SearchResult> finalResults;
        for (auto& [key, result] : merged) {
            finalResults.push_back(result);
        }

        std::sort(finalResults.begin(), finalResults.end(),
            [](const SearchResult& a, const SearchResult& b) {
                return a.score > b.score;
            });

        if ((int)finalResults.size() > query.maxResults)
            finalResults.resize(query.maxResults);

        return finalResults;
    }

    std::string getName() const override { return "hybrid"; }
};

// ─── SearchEngine (Facade-like orchestrator) ─────────────────────────────

class CodeSearchEngine {
private:
    std::shared_ptr<SearchStrategy> defaultStrategy_;
    std::shared_ptr<RegexSearch> regexSearch_;
    std::shared_ptr<SemanticSearch> semanticSearch_;
    std::shared_ptr<ASTSearch> astSearch_;
    std::shared_ptr<HybridSearch> hybridSearch_;
    std::vector<std::unique_ptr<RepoNode>> repos_;

public:
    CodeSearchEngine(std::shared_ptr<EmbeddingStrategy> embeddingStrategy) {
        regexSearch_ = std::make_shared<RegexSearch>();
        semanticSearch_ = std::make_shared<SemanticSearch>(std::move(embeddingStrategy));
        astSearch_ = std::make_shared<ASTSearch>();

        hybridSearch_ = std::make_shared<HybridSearch>();
        hybridSearch_->addStrategy(regexSearch_);
        hybridSearch_->addStrategy(semanticSearch_);
        hybridSearch_->addStrategy(astSearch_);

        defaultStrategy_ = hybridSearch_;
    }

    std::vector<SearchResult> search(const SearchQuery& query) {
        std::cout << "[ENGINE] Searching with type=" << query.type
                  << " query=\"" << query.query << "\"" << std::endl;

        std::shared_ptr<SearchStrategy> strategy;
        if (query.type == "regex") strategy = regexSearch_;
        else if (query.type == "semantic") strategy = semanticSearch_;
        else if (query.type == "ast") strategy = astSearch_;
        else strategy = hybridSearch_;

        return strategy->search(query);
    }

    void indexFile(const std::string& filePath, const std::string& content,
                   const std::string& language, const std::string& repoName) {
        // Index for regex
        regexSearch_->addToIndex(filePath, content, repoName);

        // Index for AST
        auto pipeline = std::make_shared<IndexingPipeline>();

        IndexingJob job;
        job.id = repoName + ":" + filePath;
        job.repoUrl = repoName;
        job.filePath = filePath;
        job.content = content;
        job.language = language;
        job.createdAt = std::chrono::system_clock::now();

        auto ast = pipeline->parse(std::make_shared<IndexingJob>(job));
        if (ast) {
            auto flyweight = std::make_shared<SymbolFlyweightFactory>();
            ASTVisitor visitor(flyweight.get());
            visitor.setCurrentFile(filePath);
            visitor.visit(ast.get());
            auto symbols = visitor.getSymbols();
            astSearch_->addToIndex(filePath, repoName, symbols);

            // Index for semantic search
            auto cache = EmbeddingCache::getInstance();
            for (const auto& sym : symbols) {
                std::string key = filePath + ":" + sym.name;
                auto cachedVec = cache->get(key);
                if (!cachedVec) {
                    auto strategy = std::make_shared<CodeBERTEmbedding>();
                    auto vec = strategy->embed(sym.signature);
                    cache->set(key, vec);
                    cachedVec = vec;
                }
                // Build snippet from symbol
                std::string snippet = sym.signature;
                semanticSearch_->addToIndex(filePath, repoName, snippet, *cachedVec);
            }
        }

        std::cout << "[ENGINE] Indexed " << filePath << " (" << language << ")" << std::endl;
    }

    void addRepo(const std::string& name, const std::string& url) {
        auto repo = std::make_unique<RepoNode>(name, url);
        repos_.push_back(std::move(repo));
        std::cout << "[ENGINE] Added repository: " << name << std::endl;
    }
};

// ─── Demo ─────────────────────────────────────────────────────────────────

int main() {
    CodeSearchEngine engine(std::make_shared<CodeBERTEmbedding>());

    // Add repositories
    engine.addRepo("backend-api", "https://github.com/company/backend-api");
    engine.addRepo("frontend-app", "https://github.com/company/frontend-app");

    // Index some files
    engine.indexFile("src/auth/login.ts",
        "function authenticateUser(username: string, password: string): boolean {\n"
        "  const user = database.findUser(username);\n"
        "  if (!user) return false;\n"
        "  return bcrypt.compare(password, user.passwordHash);\n"
        "}\n"
        "\n"
        "class UserService {\n"
        "  private db: Database;\n"
        "  constructor(db: Database) { this.db = db; }\n"
        "  async login(username: string, password: string): Promise<User> {\n"
        "    const token = this.generateToken(username);\n"
        "    return { user: await this.db.findUser(username), token };\n"
        "  }\n"
        "}",
        "typescript", "backend-api");

    engine.indexFile("src/main.cpp",
        "#include <iostream>\n"
        "int main(int argc, char* argv[]) {\n"
        "  std::cout << \"Hello, World!\" << std::endl;\n"
        "  return 0;\n"
        "}",
        "cpp", "backend-api");

    engine.indexFile("src/components/LoginForm.tsx",
        "import React from 'react';\n"
        "interface LoginFormProps { onLogin: (user: string) => void; }\n"
        "const LoginForm: React.FC<LoginFormProps> = ({ onLogin }) => {\n"
        "  const [username, setUsername] = React.useState('');\n"
        "  const handleSubmit = () => { onLogin(username); };\n"
        "  return <form onSubmit={handleSubmit}><input value={username} /></form>;\n"
        "};",
        "typescript", "frontend-app");

    // Perform searches
    std::cout << "\n=== Regex Search ===\n";
    auto results = engine.search({"authenticateUser", "regex", {}, {}, 10});
    for (const auto& r : results) {
        std::cout << "  [" << r.searchType << "] " << r.repository << ":"
                  << r.filePath << ":" << r.line
                  << " score=" << r.score
                  << " text=\"" << r.matchedText << "\"" << std::endl;
    }

    std::cout << "\n=== AST Search ===\n";
    auto astResults = engine.search({"UserService", "ast", {}, {}, 10, SymbolKind::Class});
    for (const auto& r : astResults) {
        std::cout << "  [" << r.searchType << "] " << r.repository << ":"
                  << r.filePath << ":" << r.line
                  << " symbol=" << r.matchedText
                  << " sig=\"" << r.contextLine << "\"" << std::endl;
        for (const auto& sym : r.symbols) {
            std::cout << "    -> " << sym.name << " (" << sym.kindToString() << ")" << std::endl;
        }
    }

    std::cout << "\n=== Semantic Search ===\n";
    auto semResults = engine.search({"user authentication login", "semantic", {}, {}, 5});
    for (const auto& r : semResults) {
        std::cout << "  [" << r.searchType << "] " << r.repository << ":"
                  << r.filePath << " score=" << r.score
                  << " snippet=\"" << r.contextLine.substr(0, 60) << "...\"" << std::endl;
    }

    std::cout << "\n=== Hybrid Search ===\n";
    auto hybridResults = engine.search({"function that handles user login", "hybrid", {"typescript"}, {}, 10});
    for (const auto& r : hybridResults) {
        std::cout << "  [" << r.searchType << "] " << r.repository << ":"
                  << r.filePath << ":" << r.line
                  << " score=" << r.score << std::endl;
    }

    std::cout << "\n=== Index Stats ===\n";
    std::cout << "Embedding cache size: " << EmbeddingCache::getInstance()->size() << std::endl;

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ─── Core Types (JSDoc) ─────────────────────────────────────────────────

/**
 * @typedef {'function'|'class'|'variable'|'interface'|'type'|'enum'|'method'|'module'} SymbolKind
 */

/**
 * @typedef {Object} Symbol
 * @property {string} name
 * @property {SymbolKind} kind
 * @property {string} filePath
 * @property {number} line
 * @property {number} column
 * @property {Array<{filePath: string, line: number, column: number, context: string}>} references
 * @property {string} signature
 */

/**
 * @typedef {Object} SearchResult
 * @property {string} filePath
 * @property {string} repository
 * @property {number} line
 * @property {number} column
 * @property {string} contextLine
 * @property {string} matchedText
 * @property {number} score
 * @property {string} searchType
 * @property {Symbol[]} symbols
 */

/**
 * @typedef {Object} SearchQuery
 * @property {string} query
 * @property {'regex'|'semantic'|'ast'|'hybrid'} type
 * @property {string[]} languages
 * @property {string[]} repos
 * @property {number} maxResults
 * @property {SymbolKind} [symbolKind]
 */

// ─── Flyweight: SymbolFlyweightFactory ───────────────────────────────────

class SymbolFlyweightFactory {
  constructor() {
    this.pool = new Map();
  }

  getSymbol(name, kind) {
    const key = `${name}:${kind}`;
    if (!this.pool.has(key)) {
      this.pool.set(key, { name, kind, filePath: '', line: 0, column: 0, references: [], signature: '' });
    }
    return this.pool.get(key);
  }

  size() {
    return this.pool.size;
  }
}

// ─── Proxy: LazyFileContent ──────────────────────────────────────────────

class FileContentProxy {
  constructor(repoUrl, filePath) {
    this.repoUrl = repoUrl;
    this.filePath = filePath;
    this._content = null;
  }

  static loadFromGit(repoUrl, filePath) {
    console.log(`[PROXY] Loading ${filePath} from git (${repoUrl})`);
    return `// Loaded from ${repoUrl}:${filePath}\nfunction example() { return 42; }\nclass UserService { authenticate() {} }`;
  }

  getContent() {
    if (this._content === null) {
      this._content = FileContentProxy.loadFromGit(this.repoUrl, this.filePath);
    }
    return this._content;
  }

  isLoaded() {
    return this._content !== null;
  }
}

// ─── Composite: Repo Tree ────────────────────────────────────────────────

class TreeNode {
  getName() { throw new Error('Must implement'); }
  getChildren() { return []; }
  isLeaf() { return true; }
}

class FileNode extends TreeNode {
  constructor(path, language, proxy) {
    super();
    this.path = path;
    this.language = language;
    this.proxy = proxy;
  }

  getName() {
    return this.path.split('/').pop();
  }

  getFullPath() { return this.path; }
  getLanguage() { return this.language; }
  getProxy() { return this.proxy; }
}

class FolderNode extends TreeNode {
  constructor(path) {
    super();
    this.path = path;
    this.children = [];
  }

  addChild(child) {
    this.children.push(child);
  }

  getName() {
    const parts = this.path.split('/');
    return parts[parts.length - 1] || this.path;
  }

  getChildren() { return this.children; }
  isLeaf() { return false; }

  walk(func) {
    for (const child of this.children) {
      func(child);
      if (child instanceof FolderNode) {
        child.walk(func);
      }
    }
  }
}

class RepoNode extends TreeNode {
  constructor(name, url) {
    super();
    this.name = name;
    this.url = url;
    this.children = [];
  }

  addChild(child) {
    this.children.push(child);
  }

  getName() { return this.name; }
  getUrl() { return this.url; }
  getChildren() { return this.children; }
  isLeaf() { return false; }
}

// ─── Visitor: ASTVisitor ─────────────────────────────────────────────────

class ASTVisitor {
  constructor(flyweight) {
    this.flyweight = flyweight;
    this.symbols = [];
    this.currentFile = '';
  }

  setCurrentFile(file) {
    this.currentFile = file;
  }

  _nodeTypeToKind(nodeType) {
    const map = {
      'FunctionDef': 'function',
      'FunctionDeclaration': 'function',
      'ClassDef': 'class',
      'ClassDeclaration': 'class',
      'VariableDecl': 'variable',
      'VariableDeclaration': 'variable',
      'InterfaceDeclaration': 'interface',
      'EnumDeclaration': 'enum',
      'MethodDef': 'method'
    };
    return map[nodeType] || 'variable';
  }

  visit(node) {
    if (!node) return;

    const kind = this._nodeTypeToKind(node.type);
    if (node.value) {
      const sym = this.flyweight.getSymbol(node.value, kind);
      this.symbols.push({
        name: node.value,
        kind,
        filePath: this.currentFile,
        line: node.line,
        column: node.column,
        references: [],
        signature: `${node.value}(${node.children.length} params)`
      });
    }

    for (const child of (node.children || [])) {
      this.visit(child);
    }
  }

  visitFunctionDef(node) {
    if (!node.value) return;
    const sigParts = [node.value + '('];
    const params = (node.children || []).filter(c => c.type === 'Parameter');
    sigParts.push(params.map(p => p.value).join(', '));
    sigParts.push(')');

    this.symbols.push({
      name: node.value,
      kind: 'function',
      filePath: this.currentFile,
      line: node.line,
      column: node.column,
      references: [],
      signature: sigParts.join('')
    });
  }

  visitClassDef(node) {
    if (!node.value) return;
    let sig = `class ${node.value}`;
    for (const child of (node.children || [])) {
      if (child.type === 'BaseClass') {
        sig += ` extends ${child.value}`;
      }
    }
    this.symbols.push({
      name: node.value,
      kind: 'class',
      filePath: this.currentFile,
      line: node.line,
      column: node.column,
      references: [],
      signature: sig
    });

    for (const child of (node.children || [])) {
      if (child.type === 'MethodDef') {
        this.visitFunctionDef(child);
      }
    }
  }

  getSymbols() {
    return this.symbols;
  }
}

// ─── Strategy: EmbeddingStrategy ─────────────────────────────────────────

class EmbeddingStrategy {
  embed(code) { throw new Error('Must implement'); }
  getName() { throw new Error('Must implement'); }
}

class CodeBERTEmbedding extends EmbeddingStrategy {
  embed(code) {
    console.log(`[EMBED] CodeBERT embedding ${code.length} chars`);
    const seed = code.length;
    const vec = new Array(768);
    for (let i = 0; i < 768; i++) {
      vec[i] = (Math.sin(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1;
    }
    return vec;
  }
  getName() { return 'CodeBERT'; }
}

class UniXCoderEmbedding extends EmbeddingStrategy {
  embed(code) {
    console.log(`[EMBED] UniXCoder embedding ${code.length} chars`);
    const seed = code.length + 1;
    const vec = new Array(1024);
    for (let i = 0; i < 1024; i++) {
      vec[i] = (Math.cos(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1;
    }
    return vec;
  }
  getName() { return 'UniXCoder'; }
}

class OpenAIEmbedding extends EmbeddingStrategy {
  embed(code) {
    console.log(`[EMBED] OpenAI text-embedding-3-small ${code.length} chars`);
    const seed = code.length + 2;
    const vec = new Array(1536);
    for (let i = 0; i < 1536; i++) {
      vec[i] = (Math.sin(seed * (i + 1) * 0.05) * 0.5 + 0.5) * 2 - 1;
    }
    return vec;
  }
  getName() { return 'OpenAIEmbed'; }
}

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
  constructor(maxSize = 10000) {
    this.cache = new Map();
    this.maxSize = maxSize;
  }

  static getInstance(maxSize = 10000) {
    if (!EmbeddingCache._instance) {
      EmbeddingCache._instance = new EmbeddingCache(maxSize);
    }
    return EmbeddingCache._instance;
  }

  get(key) {
    if (!this.cache.has(key)) return null;
    const entry = this.cache.get(key);
    // Move to end (most recently used)
    this.cache.delete(key);
    this.cache.set(key, entry);
    return entry;
  }

  set(key, value) {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.maxSize) {
      // Evict least recently used (first key)
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }

  size() {
    return this.cache.size;
  }
}

EmbeddingCache._instance = null;

// ─── Singleton: IndexManager ─────────────────────────────────────────────

class IndexManager {
  constructor() {
    this.queue = [];
    this.jobStatus = new Map();
  }

  static getInstance() {
    if (!IndexManager._instance) {
      IndexManager._instance = new IndexManager();
    }
    return IndexManager._instance;
  }

  scheduleJob(job) {
    this.queue.push({ ...job, status: 'PENDING' });
    this.jobStatus.set(job.id, 'PENDING');
    console.log(`[INDEX] Scheduled job: ${job.id} for ${job.filePath}`);
  }

  dequeueJob() {
    if (this.queue.length === 0) return null;
    const job = this.queue.shift();
    this.jobStatus.set(job.id, 'RUNNING');
    return job;
  }

  completeJob(jobId, success) {
    this.jobStatus.set(jobId, success ? 'COMPLETED' : 'FAILED');
  }

  getJobStatus(jobId) {
    return this.jobStatus.get(jobId) || 'FAILED';
  }

  queueSize() {
    return this.queue.length;
  }
}

IndexManager._instance = null;

// ─── Template Method: IndexingPipeline ───────────────────────────────────

class IndexingPipeline {
  run(job) {
    console.log(`[PIPELINE] Starting indexing for ${job.filePath}`);

    const ast = this.parse(job);
    if (!ast) {
      console.log(`[PIPELINE] Parse failed for ${job.filePath}`);
      IndexManager.getInstance().completeJob(job.id, false);
      return;
    }

    const symbols = this.extractSymbols(ast, job.filePath);
    this.embed(symbols, job.filePath, job.language);
    this.store(symbols, job);

    IndexManager.getInstance().completeJob(job.id, true);
    console.log(`[PIPELINE] Completed indexing ${job.filePath} (${symbols.length} symbols)`);
  }

  parse(job) {
    const root = {
      type: 'Module',
      value: job.filePath,
      line: 1,
      children: []
    };

    if (job.language === 'javascript' || job.language === 'typescript') {
      root.children.push({
        type: 'FunctionDef',
        value: 'authenticateUser',
        line: 5,
        children: [
          { type: 'Parameter', value: 'username', line: 5, children: [] },
          { type: 'Parameter', value: 'password', line: 5, children: [] }
        ]
      });
      root.children.push({
        type: 'ClassDef',
        value: 'UserService',
        line: 10,
        children: [
          { type: 'BaseClass', value: 'BaseService', line: 10, children: [] }
        ]
      });
    } else if (job.language === 'cpp' || job.language === 'c++') {
      root.children.push({
        type: 'FunctionDef',
        value: 'main',
        line: 3,
        children: [
          { type: 'Parameter', value: 'argc', line: 3, children: [] },
          { type: 'Parameter', value: 'argv', line: 3, children: [] }
        ]
      });
    }

    return root;
  }

  extractSymbols(ast, filePath) {
    const flyweight = new SymbolFlyweightFactory();
    const visitor = new ASTVisitor(flyweight);
    visitor.setCurrentFile(filePath);
    visitor.visit(ast);
    return visitor.getSymbols();
  }

  embed(symbols, filePath, language) {
    const cache = EmbeddingCache.getInstance();
    for (const sym of symbols) {
      const key = `${filePath}:${sym.name}`;
      if (!cache.get(key)) {
        const codeSnippet = `${sym.signature} in ${language}`;
        const strategy = new CodeBERTEmbedding();
        const vec = strategy.embed(codeSnippet);
        cache.set(key, vec);
      }
    }
  }

  store(symbols, job) {
    console.log(`[PIPELINE] Stored ${symbols.length} symbols from ${job.filePath}`);
  }
}

// ─── Strategy: SearchStrategy ────────────────────────────────────────────

class SearchStrategy {
  search(query) { throw new Error('Must implement'); }
  getName() { throw new Error('Must implement'); }
}

// ─── Regex Search ────────────────────────────────────────────────────────

class RegexSearch extends SearchStrategy {
  constructor() {
    super();
    this.index = [];
  }

  addToIndex(filePath, content, repo) {
    this.index.push({
      path: filePath,
      content,
      repo,
      lines: content.split('\n')
    });
  }

  search(query) {
    const results = [];
    let pattern;
    try {
      pattern = new RegExp(query.query, 'gi');
    } catch (e) {
      console.log(`[REGEX] Invalid pattern: ${e.message}`);
      return results;
    }

    for (const file of this.index) {
      if (query.repos.length > 0 && !query.repos.includes(file.repo)) continue;

      let match;
      while ((match = pattern.exec(file.content)) !== null) {
        const contentBefore = file.content.slice(0, match.index);
        const lineNum = contentBefore.split('\n').length;

        results.push({
          filePath: file.path,
          repository: file.repo,
          line: lineNum,
          matchedText: match[0],
          contextLine: file.lines[lineNum - 1] || '',
          score: 1.0 / (1.0 + results.length),
          searchType: 'regex',
          symbols: []
        });

        if (results.length >= query.maxResults) break;
      }
      if (results.length >= query.maxResults) break;
    }

    return results;
  }

  getName() { return 'regex'; }
}

// ─── Semantic Search ─────────────────────────────────────────────────────

class SemanticSearch extends SearchStrategy {
  constructor(strategy) {
    super();
    this.strategy = strategy;
    this.entries = [];
  }

  _cosineSimilarity(a, b) {
    const dim = Math.min(a.length, b.length);
    let dot = 0, normA = 0, normB = 0;
    for (let i = 0; i < dim; i++) {
      dot += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }
    return dot / (Math.sqrt(normA) * Math.sqrt(normB) + 1e-10);
  }

  addToIndex(filePath, repo, snippet, embedding) {
    this.entries.push({ filePath, repo, snippet, embedding });
  }

  search(query) {
    const queryEmbedding = this.strategy.embed(query.query);
    const results = [];

    for (const entry of this.entries) {
      if (query.repos.length > 0 && !query.repos.includes(entry.repo)) continue;

      const sim = this._cosineSimilarity(queryEmbedding, entry.embedding);
      if (sim > 0.5) {
        results.push({
          filePath: entry.filePath,
          repository: entry.repo,
          contextLine: entry.snippet,
          matchedText: entry.snippet,
          score: sim,
          searchType: 'semantic',
          symbols: [],
          line: 0
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.maxResults);
  }

  getName() { return 'semantic'; }
}

// ─── AST Search ──────────────────────────────────────────────────────────

class ASTSearch extends SearchStrategy {
  constructor() {
    super();
    this.index = [];
  }

  addToIndex(filePath, repo, symbols) {
    this.index.push({ filePath, repo, symbols });
  }

  search(query) {
    const results = [];

    for (const entry of this.index) {
      if (query.repos.length > 0 && !query.repos.includes(entry.repo)) continue;

      for (const sym of entry.symbols) {
        const nameMatch = sym.name.includes(query.query) ||
                         query.query.includes(sym.name);
        const kindMatch = !query.symbolKind || sym.kind === query.symbolKind;

        if (nameMatch && kindMatch) {
          results.push({
            filePath: sym.filePath,
            repository: entry.repo,
            line: sym.line,
            column: sym.column,
            contextLine: sym.signature,
            matchedText: sym.name,
            score: nameMatch ? 0.9 : 0.5,
            searchType: 'ast',
            symbols: [sym]
          });
        }
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.maxResults);
  }

  getName() { return 'ast'; }
}

// ─── Hybrid Search ───────────────────────────────────────────────────────

class HybridSearch extends SearchStrategy {
  constructor() {
    super();
    this.strategies = [];
  }

  addStrategy(strategy) {
    this.strategies.push(strategy);
  }

  search(query) {
    const merged = new Map();

    for (const strategy of this.strategies) {
      const results = strategy.search(query);
      for (const result of results) {
        const key = `${result.filePath}:${result.line}`;
        if (!merged.has(key)) {
          merged.set(key, result);
        } else {
          const existing = merged.get(key);
          existing.score = Math.max(existing.score, result.score) * 1.1;
          existing.searchType = `${existing.searchType}+${result.searchType}`;
        }
      }
    }

    const finalResults = [...merged.values()];
    finalResults.sort((a, b) => b.score - a.score);
    return finalResults.slice(0, query.maxResults);
  }

  getName() { return 'hybrid'; }
}

// ─── CodeSearchEngine (Orchestrator) ──────────────────────────────────────

class CodeSearchEngine {
  constructor(embeddingStrategy) {
    this.regexSearch = new RegexSearch();
    this.semanticSearch = new SemanticSearch(embeddingStrategy);
    this.astSearch = new ASTSearch();

    this.hybridSearch = new HybridSearch();
    this.hybridSearch.addStrategy(this.regexSearch);
    this.hybridSearch.addStrategy(this.semanticSearch);
    this.hybridSearch.addStrategy(this.astSearch);

    this.repos = [];
  }

  search(query) {
    console.log(`[ENGINE] Searching with type=${query.type} query="${query.query}"`);

    let strategy;
    switch (query.type) {
      case 'regex': strategy = this.regexSearch; break;
      case 'semantic': strategy = this.semanticSearch; break;
      case 'ast': strategy = this.astSearch; break;
      default: strategy = this.hybridSearch;
    }

    return strategy.search(query);
  }

  indexFile(filePath, content, language, repoName) {
    this.regexSearch.addToIndex(filePath, content, repoName);

    const pipeline = new IndexingPipeline();
    const job = {
      id: `${repoName}:${filePath}`,
      repoUrl: repoName,
      filePath,
      content,
      language,
      createdAt: new Date()
    };

    const ast = pipeline.parse(job);
    if (ast) {
      const flyweight = new SymbolFlyweightFactory();
      const visitor = new ASTVisitor(flyweight);
      visitor.setCurrentFile(filePath);
      visitor.visit(ast);
      const symbols = visitor.getSymbols();

      this.astSearch.addToIndex(filePath, repoName, symbols);

      const cache = EmbeddingCache.getInstance();
      for (const sym of symbols) {
        const key = `${filePath}:${sym.name}`;
        let vec = cache.get(key);
        if (!vec) {
          const strategy = new CodeBERTEmbedding();
          vec = strategy.embed(sym.signature);
          cache.set(key, vec);
        }
        this.semanticSearch.addToIndex(filePath, repoName, sym.signature, vec);
      }
    }

    console.log(`[ENGINE] Indexed ${filePath} (${language})`);
  }

  addRepo(name, url) {
    this.repos.push(new RepoNode(name, url));
    console.log(`[ENGINE] Added repository: ${name}`);
  }
}

// ─── Demo ───────────────────────────────────────────────────────────────

function main() {
  const engine = new CodeSearchEngine(new CodeBERTEmbedding());

  engine.addRepo('backend-api', 'https://github.com/company/backend-api');
  engine.addRepo('frontend-app', 'https://github.com/company/frontend-app');

  engine.indexFile(
    'src/auth/login.ts',
    `function authenticateUser(username, password) {
  const user = database.findUser(username);
  if (!user) return false;
  return bcrypt.compare(password, user.passwordHash);
}

class UserService {
  constructor(db) { this.db = db; }
  async login(username, password) {
    const token = this.generateToken(username);
    return { user: await this.db.findUser(username), token };
  }
}`,
    'typescript',
    'backend-api'
  );

  engine.indexFile(
    'src/main.cpp',
    `#include <iostream>
int main(int argc, char* argv[]) {
  std::cout << "Hello, World!" << std::endl;
  return 0;
}`,
    'cpp',
    'backend-api'
  );

  engine.indexFile(
    'src/components/LoginForm.tsx',
    `import React from 'react';
const LoginForm = ({ onLogin }) => {
  const [username, setUsername] = React.useState('');
  const handleSubmit = () => { onLogin(username); };
  return <form onSubmit={handleSubmit}><input value={username} /></form>;
};`,
    'typescript',
    'frontend-app'
  );

  console.log('\n=== Regex Search ===');
  let results = engine.search({ query: 'authenticateUser', type: 'regex', languages: [], repos: [], maxResults: 10 });
  results.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} score=${r.score.toFixed(3)} text="${r.matchedText}"`));

  console.log('\n=== AST Search ===');
  let astResults = engine.search({ query: 'UserService', type: 'ast', languages: [], repos: [], maxResults: 10, symbolKind: 'class' });
  astResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} symbol=${r.matchedText} sig="${r.contextLine}"`));

  console.log('\n=== Semantic Search ===');
  let semResults = engine.search({ query: 'user authentication login', type: 'semantic', languages: [], repos: [], maxResults: 5 });
  semResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath} score=${r.score.toFixed(3)} snippet="${r.contextLine.slice(0, 60)}..."`));

  console.log('\n=== Hybrid Search ===');
  let hybridResults = engine.search({ query: 'function that handles user login', type: 'hybrid', languages: ['typescript'], repos: [], maxResults: 10 });
  hybridResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} score=${r.score.toFixed(3)}`));

  console.log('\n=== Index Stats ===');
  console.log(`Embedding cache size: ${EmbeddingCache.getInstance().size()}`);
}

main();
```

### TypeScript

```typescript
// ─── Core Types ──────────────────────────────────────────────────────────

type SymbolKind = 'function' | 'class' | 'variable' | 'interface' | 'type' | 'enum' | 'method' | 'module';

interface Symbol {
  name: string;
  kind: SymbolKind;
  filePath: string;
  line: number;
  column: number;
  references: SymbolReference[];
  signature: string;
}

interface SymbolReference {
  filePath: string;
  line: number;
  column: number;
  context: string;
}

interface SearchResult {
  filePath: string;
  repository: string;
  line: number;
  column: number;
  contextLine: string;
  matchedText: string;
  score: number;
  searchType: string;
  symbols: Symbol[];
}

interface SearchQuery {
  query: string;
  type: 'regex' | 'semantic' | 'ast' | 'hybrid';
  languages: string[];
  repos: string[];
  maxResults: number;
  symbolKind?: SymbolKind;
}

interface IndexingJob {
  id: string;
  repoUrl: string;
  filePath: string;
  content: string;
  language: string;
  createdAt: Date;
}

// ─── AST Node Type ──────────────────────────────────────────────────────

interface ASTNode {
  type: string;
  value: string;
  line: number;
  column: number;
  children: ASTNode[];
}

// ─── Flyweight: SymbolFlyweightFactory ───────────────────────────────────

class SymbolFlyweightFactory {
  private pool: Map<string, Symbol> = new Map();

  getSymbol(name: string, kind: SymbolKind): Symbol {
    const key = `${name}:${kind}`;
    if (!this.pool.has(key)) {
      this.pool.set(key, { name, kind, filePath: '', line: 0, column: 0, references: [], signature: '' });
    }
    return this.pool.get(key)!;
  }

  size(): number {
    return this.pool.size;
  }
}

// ─── Proxy: LazyFileContent ──────────────────────────────────────────────

class FileContentProxy {
  private content: string | null = null;

  constructor(
    private repoUrl: string,
    private filePath: string
  ) {}

  private static loadFromGit(repoUrl: string, filePath: string): string {
    console.log(`[PROXY] Loading ${filePath} from git (${repoUrl})`);
    return `// Loaded from ${repoUrl}:${filePath}\nfunction example() { return 42; }\nclass UserService { authenticate() {} }`;
  }

  getContent(): string {
    if (this.content === null) {
      this.content = FileContentProxy.loadFromGit(this.repoUrl, this.filePath);
    }
    return this.content;
  }

  isLoaded(): boolean {
    return this.content !== null;
  }
}

// ─── Composite: Repo Tree ────────────────────────────────────────────────

interface TreeNode {
  getName(): string;
  getChildren(): TreeNode[];
  isLeaf(): boolean;
}

class FileNode implements TreeNode {
  constructor(
    public path: string,
    public language: string,
    private proxy: FileContentProxy
  ) {}

  getName(): string {
    return this.path.split('/').pop() ?? this.path;
  }

  getFullPath(): string { return this.path; }
  getLanguage(): string { return this.language; }
  getProxy(): FileContentProxy { return this.proxy; }
  getChildren(): TreeNode[] { return []; }
  isLeaf(): boolean { return true; }
}

class FolderNode implements TreeNode {
  children: TreeNode[] = [];

  constructor(private path: string) {}

  addChild(child: TreeNode): void {
    this.children.push(child);
  }

  getName(): string {
    const parts = this.path.split('/');
    return parts[parts.length - 1] || this.path;
  }

  getChildren(): TreeNode[] { return this.children; }
  isLeaf(): boolean { return false; }

  walk(func: (node: TreeNode) => void): void {
    for (const child of this.children) {
      func(child);
      if (child instanceof FolderNode) {
        child.walk(func);
      }
    }
  }
}

class RepoNode implements TreeNode {
  children: TreeNode[] = [];

  constructor(
    public name: string,
    public url: string
  ) {}

  addChild(child: TreeNode): void {
    this.children.push(child);
  }

  getName(): string { return this.name; }
  getUrl(): string { return this.url; }
  getChildren(): TreeNode[] { return this.children; }
  isLeaf(): boolean { return false; }
}

// ─── Visitor: ASTVisitor ─────────────────────────────────────────────────

class ASTVisitor {
  private symbols: Symbol[] = [];
  private currentFile: string = '';

  constructor(private flyweight: SymbolFlyweightFactory) {}

  setCurrentFile(file: string): void {
    this.currentFile = file;
  }

  private nodeTypeToKind(nodeType: string): SymbolKind {
    const map: Record<string, SymbolKind> = {
      'FunctionDef': 'function',
      'FunctionDeclaration': 'function',
      'ClassDef': 'class',
      'ClassDeclaration': 'class',
      'VariableDecl': 'variable',
      'VariableDeclaration': 'variable',
      'InterfaceDeclaration': 'interface',
      'EnumDeclaration': 'enum',
      'MethodDef': 'method'
    };
    return map[nodeType] ?? 'variable';
  }

  visit(node: ASTNode): void {
    const kind = this.nodeTypeToKind(node.type);
    if (node.value) {
      this.flyweight.getSymbol(node.value, kind);
      this.symbols.push({
        name: node.value,
        kind,
        filePath: this.currentFile,
        line: node.line,
        column: node.column,
        references: [],
        signature: `${node.value}(${node.children.length} params)`
      });
    }

    for (const child of node.children) {
      this.visit(child);
    }
  }

  visitFunctionDef(node: ASTNode): void {
    if (!node.value) return;
    const params = node.children.filter(c => c.type === 'Parameter');
    const sig = `${node.value}(${params.map(p => p.value).join(', ')})`;

    this.symbols.push({
      name: node.value,
      kind: 'function',
      filePath: this.currentFile,
      line: node.line,
      column: node.column,
      references: [],
      signature: sig
    });
  }

  visitClassDef(node: ASTNode): void {
    if (!node.value) return;
    let sig = `class ${node.value}`;
    for (const child of node.children) {
      if (child.type === 'BaseClass') {
        sig += ` extends ${child.value}`;
      }
    }

    this.symbols.push({
      name: node.value,
      kind: 'class',
      filePath: this.currentFile,
      line: node.line,
      column: node.column,
      references: [],
      signature: sig
    });

    for (const child of node.children) {
      if (child.type === 'MethodDef') {
        this.visitFunctionDef(child);
      }
    }
  }

  getSymbols(): Symbol[] {
    return this.symbols;
  }
}

// ─── Strategy: EmbeddingStrategy ─────────────────────────────────────────

interface EmbeddingStrategy {
  embed(code: string): number[];
  getName(): string;
}

class CodeBERTEmbedding implements EmbeddingStrategy {
  embed(code: string): number[] {
    console.log(`[EMBED] CodeBERT embedding ${code.length} chars`);
    const seed = code.length;
    return Array.from({ length: 768 }, (_, i) =>
      (Math.sin(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1
    );
  }
  getName(): string { return 'CodeBERT'; }
}

class UniXCoderEmbedding implements EmbeddingStrategy {
  embed(code: string): number[] {
    console.log(`[EMBED] UniXCoder embedding ${code.length} chars`);
    const seed = code.length + 1;
    return Array.from({ length: 1024 }, (_, i) =>
      (Math.cos(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1
    );
  }
  getName(): string { return 'UniXCoder'; }
}

class OpenAIEmbedding implements EmbeddingStrategy {
  embed(code: string): number[] {
    console.log(`[EMBED] OpenAI text-embedding-3-small ${code.length} chars`);
    const seed = code.length + 2;
    return Array.from({ length: 1536 }, (_, i) =>
      (Math.sin(seed * (i + 1) * 0.05) * 0.5 + 0.5) * 2 - 1
    );
  }
  getName(): string { return 'OpenAIEmbed'; }
}

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
  private cache: Map<string, number[]> = new Map();
  private static instance: EmbeddingCache | null = null;

  private constructor(private maxSize: number = 10000) {}

  static getInstance(maxSize: number = 10000): EmbeddingCache {
    if (!EmbeddingCache.instance) {
      EmbeddingCache.instance = new EmbeddingCache(maxSize);
    }
    return EmbeddingCache.instance;
  }

  get(key: string): number[] | null {
    if (!this.cache.has(key)) return null;
    const entry = this.cache.get(key)!;
    // Move to end (most recently used)
    this.cache.delete(key);
    this.cache.set(key, entry);
    return entry;
  }

  set(key: string, value: number[]): void {
    if (this.cache.has(key)) {
      this.cache.delete(key);
    } else if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      if (firstKey !== undefined) this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }

  size(): number {
    return this.cache.size;
  }
}

// ─── Singleton: IndexManager ─────────────────────────────────────────────

type JobStatusType = 'PENDING' | 'RUNNING' | 'COMPLETED' | 'FAILED';

class IndexManager {
  private queue: IndexingJob[] = [];
  private jobStatus: Map<string, JobStatusType> = new Map();
  private static instance: IndexManager | null = null;

  private constructor() {}

  static getInstance(): IndexManager {
    if (!IndexManager.instance) {
      IndexManager.instance = new IndexManager();
    }
    return IndexManager.instance;
  }

  scheduleJob(job: IndexingJob): void {
    this.queue.push(job);
    this.jobStatus.set(job.id, 'PENDING');
    console.log(`[INDEX] Scheduled job: ${job.id} for ${job.filePath}`);
  }

  dequeueJob(): IndexingJob | null {
    const job = this.queue.shift();
    if (job) {
      this.jobStatus.set(job.id, 'RUNNING');
    }
    return job ?? null;
  }

  completeJob(jobId: string, success: boolean): void {
    this.jobStatus.set(jobId, success ? 'COMPLETED' : 'FAILED');
  }

  getJobStatus(jobId: string): JobStatusType {
    return this.jobStatus.get(jobId) ?? 'FAILED';
  }

  queueSize(): number {
    return this.queue.length;
  }
}

// ─── Template Method: IndexingPipeline ───────────────────────────────────

abstract class IndexingPipeline {
  run(job: IndexingJob): void {
    console.log(`[PIPELINE] Starting indexing for ${job.filePath}`);

    const ast = this.parse(job);
    if (!ast) {
      console.log(`[PIPELINE] Parse failed for ${job.filePath}`);
      IndexManager.getInstance().completeJob(job.id, false);
      return;
    }

    const symbols = this.extractSymbols(ast, job.filePath);
    this.embed(symbols, job.filePath, job.language);
    this.store(symbols, job);

    IndexManager.getInstance().completeJob(job.id, true);
    console.log(`[PIPELINE] Completed indexing ${job.filePath} (${symbols.length} symbols)`);
  }

  protected abstract parse(job: IndexingJob): ASTNode | null;
  protected abstract extractSymbols(ast: ASTNode, filePath: string): Symbol[];
  protected abstract embed(symbols: Symbol[], filePath: string, language: string): void;
  protected abstract store(symbols: Symbol[], job: IndexingJob): void;
}

class ConcreteIndexingPipeline extends IndexingPipeline {
  protected parse(job: IndexingJob): ASTNode | null {
    const root: ASTNode = { type: 'Module', value: job.filePath, line: 1, children: [] };

    if (job.language === 'javascript' || job.language === 'typescript') {
      root.children.push({
        type: 'FunctionDef', value: 'authenticateUser', line: 5, children: [
          { type: 'Parameter', value: 'username', line: 5, children: [] },
          { type: 'Parameter', value: 'password', line: 5, children: [] }
        ]
      });
      root.children.push({
        type: 'ClassDef', value: 'UserService', line: 10, children: [
          { type: 'BaseClass', value: 'BaseService', line: 10, children: [] }
        ]
      });
    } else if (job.language === 'cpp' || job.language === 'c++') {
      root.children.push({
        type: 'FunctionDef', value: 'main', line: 3, children: [
          { type: 'Parameter', value: 'argc', line: 3, children: [] },
          { type: 'Parameter', value: 'argv', line: 3, children: [] }
        ]
      });
    }

    return root;
  }

  protected extractSymbols(ast: ASTNode, filePath: string): Symbol[] {
    const flyweight = new SymbolFlyweightFactory();
    const visitor = new ASTVisitor(flyweight);
    visitor.setCurrentFile(filePath);
    visitor.visit(ast);
    return visitor.getSymbols();
  }

  protected embed(symbols: Symbol[], filePath: string, language: string): void {
    const cache = EmbeddingCache.getInstance();
    for (const sym of symbols) {
      const key = `${filePath}:${sym.name}`;
      if (!cache.get(key)) {
        const codeSnippet = `${sym.signature} in ${language}`;
        const strategy = new CodeBERTEmbedding();
        const vec = strategy.embed(codeSnippet);
        cache.set(key, vec);
      }
    }
  }

  protected store(symbols: Symbol[], job: IndexingJob): void {
    console.log(`[PIPELINE] Stored ${symbols.length} symbols from ${job.filePath}`);
  }
}

// ─── Strategy: SearchStrategy ────────────────────────────────────────────

interface SearchStrategy {
  search(query: SearchQuery): SearchResult[];
  getName(): string;
}

// ─── Regex Search ────────────────────────────────────────────────────────

class RegexSearch implements SearchStrategy {
  private index: Array<{ path: string; content: string; repo: string; lines: string[] }> = [];

  addToIndex(filePath: string, content: string, repo: string): void {
    this.index.push({ path: filePath, content, repo, lines: content.split('\n') });
  }

  search(query: SearchQuery): SearchResult[] {
    const results: SearchResult[] = [];
    let pattern: RegExp;
    try {
      pattern = new RegExp(query.query, 'gi');
    } catch (e) {
      console.log(`[REGEX] Invalid pattern: ${(e as Error).message}`);
      return results;
    }

    for (const file of this.index) {
      if (query.repos.length > 0 && !query.repos.includes(file.repo)) continue;

      let match: RegExpExecArray | null;
      while ((match = pattern.exec(file.content)) !== null) {
        const contentBefore = file.content.slice(0, match.index);
        const lineNum = contentBefore.split('\n').length;

        results.push({
          filePath: file.path,
          repository: file.repo,
          line: lineNum,
          column: match.index - contentBefore.length + contentBefore.split('\n').pop()!.length,
          contextLine: file.lines[lineNum - 1] ?? '',
          matchedText: match[0],
          score: 1.0 / (1.0 + results.length),
          searchType: 'regex',
          symbols: []
        });

        if (results.length >= query.maxResults) break;
      }
      if (results.length >= query.maxResults) break;
    }

    return results;
  }

  getName(): string { return 'regex'; }
}

// ─── Semantic Search ─────────────────────────────────────────────────────

class SemanticSearch implements SearchStrategy {
  private entries: Array<{ filePath: string; repo: string; snippet: string; embedding: number[] }> = [];

  constructor(private strategy: EmbeddingStrategy) {}

  private cosineSimilarity(a: number[], b: number[]): number {
    const dim = Math.min(a.length, b.length);
    let dot = 0, normA = 0, normB = 0;
    for (let i = 0; i < dim; i++) {
      dot += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }
    return dot / (Math.sqrt(normA) * Math.sqrt(normB) + 1e-10);
  }

  addToIndex(filePath: string, repo: string, snippet: string, embedding: number[]): void {
    this.entries.push({ filePath, repo, snippet, embedding });
  }

  search(query: SearchQuery): SearchResult[] {
    const queryEmbedding = this.strategy.embed(query.query);
    const results: SearchResult[] = [];

    for (const entry of this.entries) {
      if (query.repos.length > 0 && !query.repos.includes(entry.repo)) continue;

      const sim = this.cosineSimilarity(queryEmbedding, entry.embedding);
      if (sim > 0.5) {
        results.push({
          filePath: entry.filePath,
          repository: entry.repo,
          line: 0,
          column: 0,
          contextLine: entry.snippet,
          matchedText: entry.snippet,
          score: sim,
          searchType: 'semantic',
          symbols: []
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.maxResults);
  }

  getName(): string { return 'semantic'; }
}

// ─── AST Search ──────────────────────────────────────────────────────────

class ASTSearch implements SearchStrategy {
  private index: Array<{ filePath: string; repo: string; symbols: Symbol[] }> = [];

  addToIndex(filePath: string, repo: string, symbols: Symbol[]): void {
    this.index.push({ filePath, repo, symbols });
  }

  search(query: SearchQuery): SearchResult[] {
    const results: SearchResult[] = [];

    for (const entry of this.index) {
      if (query.repos.length > 0 && !query.repos.includes(entry.repo)) continue;

      for (const sym of entry.symbols) {
        const nameMatch = sym.name.includes(query.query) || query.query.includes(sym.name);
        const kindMatch = !query.symbolKind || sym.kind === query.symbolKind;

        if (nameMatch && kindMatch) {
          results.push({
            filePath: sym.filePath,
            repository: entry.repo,
            line: sym.line,
            column: sym.column,
            contextLine: sym.signature,
            matchedText: sym.name,
            score: nameMatch ? 0.9 : 0.5,
            searchType: 'ast',
            symbols: [sym]
          });
        }
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.maxResults);
  }

  getName(): string { return 'ast'; }
}

// ─── Hybrid Search ───────────────────────────────────────────────────────

class HybridSearch implements SearchStrategy {
  private strategies: SearchStrategy[] = [];

  addStrategy(strategy: SearchStrategy): void {
    this.strategies.push(strategy);
  }

  search(query: SearchQuery): SearchResult[] {
    const merged = new Map<string, SearchResult>();

    for (const strategy of this.strategies) {
      const results = strategy.search(query);
      for (const result of results) {
        const key = `${result.filePath}:${result.line}`;
        const existing = merged.get(key);
        if (!existing) {
          merged.set(key, { ...result });
        } else {
          existing.score = Math.max(existing.score, result.score) * 1.1;
          existing.searchType = `${existing.searchType}+${result.searchType}`;
        }
      }
    }

    const finalResults = Array.from(merged.values());
    finalResults.sort((a, b) => b.score - a.score);
    return finalResults.slice(0, query.maxResults);
  }

  getName(): string { return 'hybrid'; }
}

// ─── CodeSearchEngine ────────────────────────────────────────────────────

class CodeSearchEngine {
  private regexSearch: RegexSearch;
  private semanticSearch: SemanticSearch;
  private astSearch: ASTSearch;
  private hybridSearch: HybridSearch;
  private repos: RepoNode[] = [];

  constructor(embeddingStrategy: EmbeddingStrategy) {
    this.regexSearch = new RegexSearch();
    this.semanticSearch = new SemanticSearch(embeddingStrategy);
    this.astSearch = new ASTSearch();

    this.hybridSearch = new HybridSearch();
    this.hybridSearch.addStrategy(this.regexSearch);
    this.hybridSearch.addStrategy(this.semanticSearch);
    this.hybridSearch.addStrategy(this.astSearch);
  }

  search(query: SearchQuery): SearchResult[] {
    console.log(`[ENGINE] Searching with type=${query.type} query="${query.query}"`);

    let strategy: SearchStrategy;
    switch (query.type) {
      case 'regex': strategy = this.regexSearch; break;
      case 'semantic': strategy = this.semanticSearch; break;
      case 'ast': strategy = this.astSearch; break;
      default: strategy = this.hybridSearch;
    }

    return strategy.search(query);
  }

  indexFile(filePath: string, content: string, language: string, repoName: string): void {
    this.regexSearch.addToIndex(filePath, content, repoName);

    const pipeline = new ConcreteIndexingPipeline();
    const job: IndexingJob = {
      id: `${repoName}:${filePath}`,
      repoUrl: repoName,
      filePath,
      content,
      language,
      createdAt: new Date()
    };

    const ast = pipeline.parse(job);
    if (ast) {
      const flyweight = new SymbolFlyweightFactory();
      const visitor = new ASTVisitor(flyweight);
      visitor.setCurrentFile(filePath);
      visitor.visit(ast);
      const symbols = visitor.getSymbols();

      this.astSearch.addToIndex(filePath, repoName, symbols);

      const cache = EmbeddingCache.getInstance();
      for (const sym of symbols) {
        const key = `${filePath}:${sym.name}`;
        let vec = cache.get(key);
        if (!vec) {
          const strategy = new CodeBERTEmbedding();
          vec = strategy.embed(sym.signature);
          cache.set(key, vec);
        }
        this.semanticSearch.addToIndex(filePath, repoName, sym.signature, vec);
      }
    }

    console.log(`[ENGINE] Indexed ${filePath} (${language})`);
  }

  addRepo(name: string, url: string): void {
    this.repos.push(new RepoNode(name, url));
    console.log(`[ENGINE] Added repository: ${name}`);
  }
}

// ─── Demo ───────────────────────────────────────────────────────────────

function main(): void {
  const engine = new CodeSearchEngine(new CodeBERTEmbedding());

  engine.addRepo('backend-api', 'https://github.com/company/backend-api');
  engine.addRepo('frontend-app', 'https://github.com/company/frontend-app');

  engine.indexFile(
    'src/auth/login.ts',
    `function authenticateUser(username: string, password: string): boolean {
  const user = database.findUser(username);
  if (!user) return false;
  return bcrypt.compare(password, user.passwordHash);
}

class UserService {
  private db: Database;
  constructor(db: Database) { this.db = db; }
  async login(username: string, password: string): Promise<User> {
    const token = this.generateToken(username);
    return { user: await this.db.findUser(username), token };
  }
}`,
    'typescript',
    'backend-api'
  );

  engine.indexFile(
    'src/main.cpp',
    `#include <iostream>
int main(int argc, char* argv[]) {
  std::cout << "Hello, World!" << std::endl;
  return 0;
}`,
    'cpp',
    'backend-api'
  );

  engine.indexFile(
    'src/components/LoginForm.tsx',
    `import React from 'react';
interface LoginFormProps { onLogin: (user: string) => void; }
const LoginForm: React.FC<LoginFormProps> = ({ onLogin }) => {
  const [username, setUsername] = React.useState('');
  const handleSubmit = () => { onLogin(username); };
  return <form onSubmit={handleSubmit}><input value={username} /></form>;
};`,
    'typescript',
    'frontend-app'
  );

  console.log('\n=== Regex Search ===');
  let results = engine.search({ query: 'authenticateUser', type: 'regex', languages: [], repos: [], maxResults: 10 });
  results.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} score=${r.score.toFixed(3)} text="${r.matchedText}"`));

  console.log('\n=== AST Search ===');
  let astResults = engine.search({ query: 'UserService', type: 'ast', languages: [], repos: [], maxResults: 10, symbolKind: 'class' });
  astResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} symbol=${r.matchedText} sig="${r.contextLine}"`));

  console.log('\n=== Semantic Search ===');
  let semResults = engine.search({ query: 'user authentication login', type: 'semantic', languages: [], repos: [], maxResults: 5 });
  semResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath} score=${r.score.toFixed(3)} snippet="${r.contextLine.slice(0, 60)}..."`));

  console.log('\n=== Hybrid Search ===');
  let hybridResults = engine.search({ query: 'function that handles user login', type: 'hybrid', languages: ['typescript'], repos: [], maxResults: 10 });
  hybridResults.forEach(r => console.log(`  [${r.searchType}] ${r.repository}:${r.filePath}:${r.line} score=${r.score.toFixed(3)}`));

  console.log('\n=== Index Stats ===');
  console.log(`Embedding cache size: ${EmbeddingCache.getInstance().size()}`);
}

main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Engine as CodeSearchEngine
    participant Strategy as SearchStrategy
    participant Regex as RegexSearch
    participant Semantic as SemanticSearch
    participant AST as ASTSearch
    participant Pipeline as IndexingPipeline
    participant Visitor as ASTVisitor
    participant Cache as EmbeddingCache

    User->>Engine: search(query)
    Engine->>Strategy: search(query)
    alt type == "regex"
        Strategy->>Regex: search(query)
        Regex->>Regex: compile pattern
        Regex->>Regex: scan indexed content
        Regex-->>Strategy: regex matches
    else type == "semantic"
        Strategy->>Semantic: search(query)
        Semantic->>Semantic: embed(query)
        Semantic->>Semantic: cosine similarity
        Semantic-->>Strategy: similarity results
    else type == "ast"
        Strategy->>AST: search(query)
        AST->>AST: match symbols by name/kind
        AST-->>Strategy: symbol matches
    else type == "hybrid"
        Strategy->>Regex: search(query)
        Strategy->>Semantic: search(query)
        Strategy->>AST: search(query)
        Strategy->>Strategy: merge & rank
        Strategy-->>Engine: ranked results
    end
    Engine-->>User: SearchResult[]

    User->>Engine: indexRepository(repo)
    Engine->>Pipeline: run(job)
    Pipeline->>Pipeline: parse(file) → AST
    Pipeline->>Visitor: visit(ast)
    Visitor->>Visitor: visitFunctionDef()
    Visitor->>Visitor: visitClassDef()
    Visitor-->>Pipeline: extracted symbols
    Pipeline->>Cache: store embeddings
    Pipeline-->>Engine: indexing complete
```

## Extensibility

- **New language support**: Extend `IndexingPipeline.parse()` with language-specific grammar
- **New search strategy**: Implement `SearchStrategy` interface with custom ranking
- **New embedding model**: Implement `EmbeddingStrategy` interface, swap at construction
- **New visitor logic**: Add `visitEnumDecl()`, `visitInterfaceDecl()` to `ASTVisitor` for deeper extraction
- **Repository sources**: Add GitHub, GitLab, Bitbucket connectors implementing a `RepoSource` interface
- **Ranking improvements**: Add `RankingStrategy` (BM25, TF-IDF, learning-to-rank) as pluggable post-processor
- **Dependency graph**: Extend `SymbolReference` tracking to build cross-file dependency graphs
- **Incremental indexing**: Track file modification hashes to skip unchanged files
