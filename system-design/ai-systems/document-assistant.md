# Document Assistant

## Problem Statement

Individuals and organizations accumulate vast collections of personal and business documents — PDFs, Word files, markdown notes, web pages, and scanned images. Finding relevant information across these documents is cumbersome with traditional file search. A Document Assistant provides a conversational interface for Q&A over personal documents using Retrieval-Augmented Generation (RAG). It ingests documents in multiple formats, chunks and indexes them semantically, retrieves the most relevant passages for a user query, synthesizes answers with citations, and learns from user feedback to improve relevance over time.

## Requirements

### Functional
- Multi-format ingestion: PDF, DOCX, Markdown, HTML, images (via OCR)
- Document chunking with configurable strategies (fixed-size, semantic, recursive token)
- RAG over personal documents: embed chunks, retrieve relevant passages
- Summarization of single documents or collections
- Q&A with cited sources showing exact passages used
- Cross-document search — find information spanning multiple documents
- Document comparison — highlight differences between versions
- Feedback loop: thumbs up/down on answers to tune relevance

### Non-functional
- Ingest 1000+ pages per minute
- Query latency <3 seconds end-to-end
- Support documents up to 500 pages each
- Chunk-level deduplication across document versions
- PII redaction before embedding sensitive documents
- Privacy — all embeddings stored locally, no data leaves the deployment

## Core Entities / Domain Model

```
Document         — Ingested file with metadata (path, format, size, created date)
DocumentChunk    — Chunk of text extracted from a document with position
IngestionFormat  — The format of the source file (PDF, DOCX, MD, HTML, Image)
ChunkStrategy    — Algorithm for splitting documents into chunks
EmbeddingVector  — Dense vector representation of a chunk
IndexEntry       — Mapping from chunk ID to embedding and metadata
RetrievalResult  — Retrieved chunk with relevance score and source info
Query            — User's natural language question
Answer           — Generated response with list of citations
Feedback         — User rating of answer quality (thumbs up/down)
DocumentDiff     — Comparison result between two document versions
ValidationRule   — Rule in the document validation chain
```

## Class Diagram

```mermaid
classDiagram
    class DocumentAssistant {
        +query(question) Answer
        +ingestDocument(file) void
        +searchDocuments(query) RetrievalResult[]
        +compareDocs(doc1, doc2) DocumentDiff
        +submitFeedback(queryId, rating) void
    }

    class IngestionStrategy {
        <<interface>>
        +canHandle(file) bool
        +extract(file) string
    }

    class PDFIngestion {
        +canHandle(file) bool
        +extract(file) string
    }

    class MarkdownIngestion {
        +canHandle(file) bool
        +extract(file) string
    }

    class ImageOCRIngestion {
        +canHandle(file) bool
        +extract(file) string
        -ocrEngine OCREngine
    }

    class ChunkingStrategy {
        <<interface>>
        +chunk(text) vector~DocumentChunk~
    }

    class FixedSizeChunking {
        +chunk(text) vector~DocumentChunk~
        -chunkSize int
        -overlap int
    }

    class SemanticChunking {
        +chunk(text) vector~DocumentChunk~
        -segmenter SemanticSegmenter
    }

    class RecursiveTokenChunking {
        +chunk(text) vector~DocumentChunk~
        -chunkSize int
        -separators vector~string~
    }

    class IngestionPipeline {
        <<abstract>>
        +run(file) Document
        +validate(file) bool*
        +extractText(file) string*
        +chunkText(text) vector~DocumentChunk~*
        +embed(chunks) void*
        +index(chunks) void*
    }

    class RetrievalStrategy {
        <<interface>>
        +retrieve(query, k) RetrievalResult[]
    }

    class SimpleRetrieval {
        +retrieve(query, k) RetrievalResult[]
    }

    class ContextualRetrieval {
        +retrieve(query, k) RetrievalResult[]
        -contextWindow int
    }

    class HierarchicalRetrieval {
        +retrieve(query, k) RetrievalResult[]
        -summaryIndex Store
    }

    class DocumentValidationChain {
        +addRule(rule) void
        +validate(file) ValidationResult
        -rules vector~ValidationRule~
    }

    class FormatCheckRule {
        +check(file) ValidationResult
    }

    class VirusScanRule {
        +check(file) ValidationResult
    }

    class SizeCheckRule {
        +check(file) ValidationResult
    }

    class ContentFilterRule {
        +check(file) ValidationResult
    }

    class DocumentDecorator {
        <<interface>>
        +process(text) string
    }

    class OCRDecorator {
        +process(text) string
    }

    class TranslationDecorator {
        +process(text) string
    }

    class PIIRedactionDecorator {
        +process(text) string
    }

    class IndexProgressNotifier {
        +onChunkIndexed(chunk) void
        +onDocumentComplete(doc) void
    }

    class DocumentIndex {
        +getInstance() DocumentIndex
        +addEntry(entry) void
        +search(query, k) vector~IndexEntry~
    }

    class EmbeddingCache {
        +getInstance() EmbeddingCache
        +get(key) optional~vector~float~~
    }

    IngestionStrategy <|-- PDFIngestion
    IngestionStrategy <|-- MarkdownIngestion
    IngestionStrategy <|-- ImageOCRIngestion
    ChunkingStrategy <|-- FixedSizeChunking
    ChunkingStrategy <|-- SemanticChunking
    ChunkingStrategy <|-- RecursiveTokenChunking
    IngestionPipeline <|-- ConcreteIngestionPipeline
    RetrievalStrategy <|-- SimpleRetrieval
    RetrievalStrategy <|-- ContextualRetrieval
    RetrievalStrategy <|-- HierarchicalRetrieval
    DocumentValidationChain o--> ValidationRule
    DocumentValidationChain --> FormatCheckRule
    DocumentValidationChain --> VirusScanRule
    DocumentValidationChain --> SizeCheckRule
    DocumentValidationChain --> ContentFilterRule
    DocumentAssistant o--> IngestionPipeline
    DocumentAssistant o--> RetrievalStrategy
    DocumentAssistant o--> DocumentValidationChain
    DocumentAssistant o--> DocumentIndex
    DocumentAssistant o--> EmbeddingCache
    DocumentAssistant --> IndexProgressNotifier
    DocumentDecorator <|-- OCRDecorator
    DocumentDecorator <|-- TranslationDecorator
    DocumentDecorator <|-- PIIRedactionDecorator
    IngestionPipeline o--> IngestionStrategy
    IngestionPipeline o--> ChunkingStrategy
    IngestionPipeline o--> DocumentDecorator
```

## Design Patterns Used

| Pattern | Usage | Rationale |
|---------|-------|-----------|
| **Strategy** | IngestionStrategy | Swap parsing logic per file format — PDF, DOCX, Markdown, image OCR |
| **Strategy (x2)** | ChunkingStrategy | Switch chunking algorithm based on document type and use case |
| **Template Method** | IngestionPipeline | Fixed pipeline skeleton (validate → extract → chunk → embed → index) |
| **Strategy (x3)** | RetrievalStrategy | Simple, contextual, or hierarchical retrieval for different accuracy/recall trade-offs |
| **Facade** | DocumentAssistant | Single `query()` method hiding ingestion, retrieval, synthesis, citation |
| **Observer** | IndexProgressNotifier | Notify UI/websocket of indexing progress |
| **Decorator** | Document processing chain | Stack OCR, translation, PII redaction on document text |
| **Chain of Responsibility** | DocumentValidationChain | Sequential validation — format check → virus scan → size check → content filter |
| **Singleton** | DocumentIndex, EmbeddingCache | Single global index and cache |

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
#include <sstream>
#include <algorithm>
#include <cmath>
#include <random>
#include <mutex>
#include <queue>
#include <set>
#include <chrono>
#include <iomanip>

// ─── Core Types ───────────────────────────────────────────────────────────

struct Document {
    std::string id;
    std::string filename;
    std::string filePath;
    std::string format;
    std::string content;
    size_t size = 0;
    std::chrono::system_clock::time_point createdAt;
    std::vector<std::string> tags;
};

struct DocumentChunk {
    std::string id;
    std::string documentId;
    std::string text;
    int chunkIndex = 0;
    int startPos = 0;
    int endPos = 0;
    std::vector<float> embedding;
};

struct IndexEntry {
    std::string chunkId;
    std::string documentId;
    std::string documentName;
    std::string text;
    std::vector<float> embedding;
    int chunkIndex = 0;
};

struct RetrievalResult {
    IndexEntry entry;
    double score = 0.0;
    std::string excerpt;
};

struct Query {
    std::string text;
    std::vector<std::string> documentFilter;
    int topK = 5;
    double minScore = 0.5;
};

struct Citation {
    std::string documentName;
    std::string excerpt;
    int chunkIndex = 0;
    double relevanceScore = 0.0;
};

struct Answer {
    std::string text;
    std::vector<Citation> citations;
    std::string queryId;
    std::vector<RetrievalResult> supportingChunks;
};

struct UserFeedback {
    std::string queryId;
    bool thumbsUp;
    std::optional<std::string> correctedAnswer;
};

struct DocumentDiff {
    std::string documentA;
    std::string documentB;
    std::vector<std::string> addedSections;
    std::vector<std::string> removedSections;
    std::vector<std::string> modifiedSections;
};

struct ValidationResult {
    bool valid = true;
    std::vector<std::string> errors;
    std::vector<std::string> warnings;
};

// ─── Validation Rules (Chain of Responsibility) ───────────────────────────

class ValidationRule {
public:
    virtual ~ValidationRule() = default;
    virtual ValidationResult check(const std::string& filePath, const std::string& content) = 0;
    virtual std::string getName() const = 0;
};

class FormatCheckRule : public ValidationRule {
public:
    ValidationResult check(const std::string& filePath, const std::string& content) override {
        ValidationResult result;
        auto ext = filePath.substr(filePath.find_last_of('.') + 1);
        std::set<std::string> supported = {"pdf", "docx", "md", "markdown", "html", "htm", "png", "jpg", "jpeg", "tiff"};
        if (supported.find(ext) == supported.end()) {
            result.valid = false;
            result.errors.push_back("Unsupported format: " + ext);
        }
        return result;
    }
    std::string getName() const override { return "FormatCheck"; }
};

class VirusScanRule : public ValidationRule {
public:
    ValidationResult check(const std::string& filePath, const std::string& content) override {
        ValidationResult result;
        // Simulated virus scan
        if (content.find("MALICIOUS_CODE") != std::string::npos) {
            result.valid = false;
            result.errors.push_back("Malicious content detected");
        }
        return result;
    }
    std::string getName() const override { return "VirusScan"; }
};

class SizeCheckRule : public ValidationRule {
private:
    size_t maxSize_;
public:
    explicit SizeCheckRule(size_t maxSizeBytes = 100'000'000)
        : maxSize_(maxSizeBytes) {}

    ValidationResult check(const std::string& filePath, const std::string& content) override {
        ValidationResult result;
        if (content.size() > maxSize_) {
            result.valid = false;
            result.errors.push_back("File exceeds maximum size (" +
                std::to_string(content.size()) + " > " + std::to_string(maxSize_) + " bytes)");
        }
        return result;
    }
    std::string getName() const override { return "SizeCheck"; }
};

class ContentFilterRule : public ValidationRule {
public:
    ValidationResult check(const std::string& filePath, const std::string& content) override {
        ValidationResult result;
        // Check for PII patterns (simplified)
        std::regex ssnPattern("\\d{3}-\\d{2}-\\d{4}");
        std::smatch match;
        std::string::const_iterator searchStart(content.cbegin());
        while (std::regex_search(searchStart, content.cend(), match, ssnPattern)) {
            result.warnings.push_back("Potential PII detected (SSN pattern) at position " +
                std::to_string(match.position()));
            searchStart = match.suffix().first;
        }
        return result;
    }
    std::string getName() const override { return "ContentFilter"; }
};

// ─── Chain of Responsibility: DocumentValidationChain ─────────────────────

class DocumentValidationChain {
private:
    std::vector<std::shared_ptr<ValidationRule>> rules_;
public:
    void addRule(std::shared_ptr<ValidationRule> rule) {
        rules_.push_back(std::move(rule));
    }

    ValidationResult validate(const std::string& filePath, const std::string& content) {
        ValidationResult combined;
        combined.valid = true;

        for (auto& rule : rules_) {
            auto result = rule->check(filePath, content);
            if (!result.valid) {
                combined.valid = false;
                combined.errors.insert(combined.errors.end(),
                    result.errors.begin(), result.errors.end());
            }
            combined.warnings.insert(combined.warnings.end(),
                result.warnings.begin(), result.warnings.end());
        }

        return combined;
    }
};

// ─── Strategy: IngestionStrategy ─────────────────────────────────────────

class IngestionStrategy {
public:
    virtual ~IngestionStrategy() = default;
    virtual bool canHandle(const std::string& extension) = 0;
    virtual std::string extract(const std::string& filePath, const std::string& content) = 0;
};

class PDFIngestion : public IngestionStrategy {
public:
    bool canHandle(const std::string& extension) override {
        return extension == "pdf";
    }

    std::string extract(const std::string& filePath, const std::string& content) override {
        std::cout << "[PDF] Extracting text from " << filePath << std::endl;
        // Simulated PDF parsing — strip binary content, keep text
        std::string text;
        bool inText = false;
        for (char c : content) {
            if (c == '(') inText = true;
            else if (c == ')') inText = false;
            else if (inText && std::isprint(static_cast<unsigned char>(c))) text += c;
        }
        if (text.empty()) text = content; // fallback
        return text;
    }
};

class MarkdownIngestion : public IngestionStrategy {
public:
    bool canHandle(const std::string& extension) override {
        return extension == "md" || extension == "markdown";
    }

    std::string extract(const std::string& filePath, const std::string& content) override {
        std::cout << "[MD] Extracting text from " << filePath << std::endl;
        // Strip markdown formatting, keep plain text
        std::string text;
        bool inCodeBlock = false;
        std::istringstream stream(content);
        std::string line;
        while (std::getline(stream, line)) {
            if (line.substr(0, 3) == "```") {
                inCodeBlock = !inCodeBlock;
                continue;
            }
            // Remove heading markers
            if (!inCodeBlock && line.size() > 1 && line[0] == '#') {
                auto pos = line.find_first_not_of("# ");
                if (pos != std::string::npos) line = line.substr(pos);
            }
            // Remove bold/italic markers
            if (!inCodeBlock) {
                line.erase(std::remove(line.begin(), line.end(), '*'), line.end());
                line.erase(std::remove(line.begin(), line.end(), '_'), line.end());
                line.erase(std::remove(line.begin(), line.end(), '`'), line.end());
            }
            text += line + "\n";
        }
        return text;
    }
};

class ImageOCRIngestion : public IngestionStrategy {
public:
    bool canHandle(const std::string& extension) override {
        return extension == "png" || extension == "jpg" ||
               extension == "jpeg" || extension == "tiff";
    }

    std::string extract(const std::string& filePath, const std::string& content) override {
        std::cout << "[OCR] Running OCR on " << filePath << std::endl;
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
        // Simulated OCR output
        return "OCR extracted text from image " + filePath + "\n" +
               "Detected paragraphs: This is simulated OCR content.\n" +
               "Contains various text found in the image.\n";
    }
};

// ─── Strategy: ChunkingStrategy ──────────────────────────────────────────

class ChunkingStrategy {
public:
    virtual ~ChunkingStrategy() = default;
    virtual std::vector<DocumentChunk> chunk(const std::string& text,
                                              const std::string& documentId) = 0;
};

class FixedSizeChunking : public ChunkingStrategy {
private:
    size_t chunkSize_;
    size_t overlap_;
public:
    FixedSizeChunking(size_t chunkSize = 512, size_t overlap = 50)
        : chunkSize_(chunkSize), overlap_(overlap) {}

    std::vector<DocumentChunk> chunk(const std::string& text,
                                      const std::string& documentId) override {
        std::vector<DocumentChunk> chunks;
        size_t pos = 0;
        int index = 0;

        while (pos < text.size()) {
            size_t end = std::min(pos + chunkSize_, text.size());

            // Try to break at a sentence boundary
            if (end < text.size()) {
                auto sentenceEnd = text.rfind('.', end);
                if (sentenceEnd != std::string::npos && sentenceEnd > pos) {
                    end = sentenceEnd + 1;
                }
            }

            DocumentChunk chunk;
            chunk.id = documentId + "-chunk-" + std::to_string(index);
            chunk.documentId = documentId;
            chunk.text = text.substr(pos, end - pos);
            chunk.chunkIndex = index;
            chunk.startPos = pos;
            chunk.endPos = end;
            chunks.push_back(chunk);

            pos = end - overlap_;
            if (pos + chunkSize_ >= text.size()) break;
            index++;
        }

        return chunks;
    }
};

class SemanticChunking : public ChunkingStrategy {
public:
    std::vector<DocumentChunk> chunk(const std::string& text,
                                      const std::string& documentId) override {
        std::vector<DocumentChunk> chunks;

        // Split by paragraphs first, then merge small paragraphs
        std::vector<std::string> paragraphs;
        std::istringstream stream(text);
        std::string para;
        while (std::getline(stream, para)) {
            if (!para.empty()) {
                paragraphs.push_back(para);
            }
        }

        std::string currentChunk;
        int index = 0;
        for (const auto& para : paragraphs) {
            if (currentChunk.size() + para.size() > 800 && !currentChunk.empty()) {
                DocumentChunk chunk;
                chunk.id = documentId + "-sem-chunk-" + std::to_string(index);
                chunk.documentId = documentId;
                chunk.text = currentChunk;
                chunk.chunkIndex = index;
                chunks.push_back(chunk);
                currentChunk = para;
                index++;
            } else {
                if (!currentChunk.empty()) currentChunk += "\n";
                currentChunk += para;
            }
        }

        if (!currentChunk.empty()) {
            DocumentChunk chunk;
            chunk.id = documentId + "-sem-chunk-" + std::to_string(index);
            chunk.documentId = documentId;
            chunk.text = currentChunk;
            chunk.chunkIndex = index;
            chunks.push_back(chunk);
        }

        return chunks;
    }
};

class RecursiveTokenChunking : public ChunkingStrategy {
private:
    size_t chunkSize_;
    std::vector<std::string> separators_;

public:
    RecursiveTokenChunking(size_t chunkSize = 400)
        : chunkSize_(chunkSize)
        , separators_{"\n\n", "\n", ". ", " ", ""} {}

    std::vector<DocumentChunk> chunk(const std::string& text,
                                      const std::string& documentId) override {
        std::vector<DocumentChunk> chunks;

        std::function<void(const std::string&, size_t)> splitRecursive;
        splitRecursive = [&](const std::string& segment, size_t depth) {
            if (segment.size() <= chunkSize_) {
                if (!segment.empty()) {
                    DocumentChunk chunk;
                    chunk.id = documentId + "-rec-chunk-" + std::to_string(chunks.size());
                    chunk.documentId = documentId;
                    chunk.text = segment;
                    chunk.chunkIndex = chunks.size();
                    chunks.push_back(chunk);
                }
                return;
            }

            if (depth >= separators_.size()) {
                // Fallback: hard split
                for (size_t i = 0; i < segment.size(); i += chunkSize_) {
                    auto sub = segment.substr(i, chunkSize_);
                    DocumentChunk chunk;
                    chunk.id = documentId + "-rec-chunk-" + std::to_string(chunks.size());
                    chunk.documentId = documentId;
                    chunk.text = sub;
                    chunk.chunkIndex = chunks.size();
                    chunks.push_back(chunk);
                }
                return;
            }

            auto sep = separators_[depth];
            size_t splitPos = segment.rfind(sep, chunkSize_);
            if (splitPos == std::string::npos || splitPos == 0) {
                splitRecursive(segment, depth + 1);
            } else {
                splitRecursive(segment.substr(0, splitPos), depth + 1);
                splitRecursive(segment.substr(splitPos + sep.size()), depth + 1);
            }
        };

        splitRecursive(text, 0);
        return chunks;
    }
};

// ─── Decorator: Document Processing ───────────────────────────────────────

class DocumentDecorator {
public:
    virtual ~DocumentDecorator() = default;
    virtual std::string process(const std::string& text) = 0;
};

class OCRDecorator : public DocumentDecorator {
private:
    std::shared_ptr<DocumentDecorator> wrapped_;
public:
    explicit OCRDecorator(std::shared_ptr<DocumentDecorator> wrapped = nullptr)
        : wrapped_(std::move(wrapped)) {}

    std::string process(const std::string& text) override {
        std::string result = text;
        if (wrapped_) result = wrapped_->process(text);
        // Enhance text with OCR corrections
        if (result.find("[OCR]") == std::string::npos) {
            result = "[OCR Processed] " + result;
        }
        return result;
    }
};

class TranslationDecorator : public DocumentDecorator {
private:
    std::shared_ptr<DocumentDecorator> wrapped_;
    std::string targetLang_;
public:
    TranslationDecorator(std::shared_ptr<DocumentDecorator> wrapped,
                         const std::string& targetLang = "en")
        : wrapped_(std::move(wrapped)), targetLang_(targetLang) {}

    std::string process(const std::string& text) override {
        std::string result = text;
        if (wrapped_) result = wrapped_->process(text);
        // Simulated translation
        if (!result.empty()) {
            result = "[Translated to " + targetLang_ + "] " + result;
        }
        return result;
    }
};

class PIIRedactionDecorator : public DocumentDecorator {
private:
    std::shared_ptr<DocumentDecorator> wrapped_;
public:
    explicit PIIRedactionDecorator(std::shared_ptr<DocumentDecorator> wrapped = nullptr)
        : wrapped_(std::move(wrapped)) {}

    std::string process(const std::string& text) override {
        std::string result = text;
        if (wrapped_) result = wrapped_->process(text);

        // Redact SSNs
        std::regex ssn("\\d{3}-\\d{2}-\\d{4}");
        result = std::regex_replace(result, ssn, "[REDACTED SSN]");

        // Redact emails
        std::regex email("[\\w.-]+@[\\w.-]+\\.\\w+");
        result = std::regex_replace(result, email, "[REDACTED EMAIL]");

        // Redact phone numbers
        std::regex phone("\\d{3}[-.]\\d{3}[-.]\\d{4}");
        result = std::regex_replace(result, phone, "[REDACTED PHONE]");

        return result;
    }
};

// ─── Observer: IndexProgressNotifier ─────────────────────────────────────

class IndexProgressObserver {
public:
    virtual ~IndexProgressObserver() = default;
    virtual void onChunkIndexed(const DocumentChunk& chunk) = 0;
    virtual void onDocumentComplete(const Document& doc) = 0;
    virtual void onError(const std::string& error) = 0;
};

class IndexProgressNotifier {
private:
    std::vector<std::shared_ptr<IndexProgressObserver>> observers_;
    int totalChunks_ = 0;
    int indexedChunks_ = 0;
public:
    void subscribe(std::shared_ptr<IndexProgressObserver> obs) {
        observers_.push_back(std::move(obs));
    }

    void notifyChunkIndexed(const DocumentChunk& chunk) {
        indexedChunks_++;
        for (auto& obs : observers_) {
            obs->onChunkIndexed(chunk);
        }
    }

    void notifyDocumentComplete(const Document& doc) {
        for (auto& obs : observers_) {
            obs->onDocumentComplete(doc);
        }
    }

    void notifyError(const std::string& error) {
        for (auto& obs : observers_) {
            obs->onError(error);
        }
    }

    double getProgress() const {
        if (totalChunks_ == 0) return 1.0;
        return static_cast<double>(indexedChunks_) / totalChunks_;
    }

    void setTotalChunks(int n) { totalChunks_ = n; }
};

// ─── Singleton: DocumentIndex ─────────────────────────────────────────────

class DocumentIndex {
private:
    std::map<std::string, IndexEntry> entries_;
    std::map<std::string, std::vector<std::string>> docChunks_; // docId -> chunkIds
    static DocumentIndex* instance_;
    static std::mutex mutex_;
    DocumentIndex() = default;

public:
    static DocumentIndex* getInstance() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!instance_) instance_ = new DocumentIndex();
        return instance_;
    }

    void addEntry(const IndexEntry& entry) {
        entries_[entry.chunkId] = entry;
        docChunks_[entry.documentId].push_back(entry.chunkId);
    }

    std::optional<IndexEntry> getEntry(const std::string& chunkId) {
        auto it = entries_.find(chunkId);
        if (it != entries_.end()) return it->second;
        return std::nullopt;
    }

    std::vector<IndexEntry> getDocumentChunks(const std::string& docId) {
        std::vector<IndexEntry> result;
        auto it = docChunks_.find(docId);
        if (it != docChunks_.end()) {
            for (const auto& chunkId : it->second) {
                auto entry = getEntry(chunkId);
                if (entry) result.push_back(*entry);
            }
        }
        return result;
    }

    size_t size() const { return entries_.size(); }

    std::vector<IndexEntry> getAllEntries() {
        std::vector<IndexEntry> result;
        for (const auto& [id, entry] : entries_) {
            result.push_back(entry);
        }
        return result;
    }
};

DocumentIndex* DocumentIndex::instance_ = nullptr;
std::mutex DocumentIndex::mutex_;

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
private:
    std::map<std::string, std::vector<float>> cache_;
    static EmbeddingCache* instance_;
    static std::mutex mutex_;
    EmbeddingCache() = default;
public:
    static EmbeddingCache* getInstance() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (!instance_) instance_ = new EmbeddingCache();
        return instance_;
    }

    std::optional<std::vector<float>> get(const std::string& key) {
        auto it = cache_.find(key);
        if (it != cache_.end()) return it->second;
        return std::nullopt;
    }

    void set(const std::string& key, const std::vector<float>& vec) {
        cache_[key] = vec;
    }

    size_t size() const { return cache_.size(); }
};

EmbeddingCache* EmbeddingCache::instance_ = nullptr;
std::mutex EmbeddingCache::mutex_;

// ─── Embedding Generator ─────────────────────────────────────────────────

std::vector<float> generateEmbedding(const std::string& text) {
    auto cached = EmbeddingCache::getInstance()->get(text);
    if (cached) return *cached;

    std::mt19937 gen(std::hash<std::string>{}(text));
    std::uniform_real_distribution<float> dist(-1.0f, 1.0f);
    std::vector<float> vec(384);
    for (auto& v : vec) v = dist(gen);

    EmbeddingCache::getInstance()->set(text, vec);
    return vec;
}

// ─── Template Method: IngestionPipeline ──────────────────────────────────

class IngestionPipeline {
private:
    std::shared_ptr<IngestionStrategy> ingestionStrategy_;
    std::shared_ptr<ChunkingStrategy> chunkingStrategy_;
    std::shared_ptr<DocumentValidationChain> validationChain_;
    std::vector<std::shared_ptr<DocumentDecorator>> decorators_;
    std::shared_ptr<IndexProgressNotifier> notifier_;

public:
    IngestionPipeline(std::shared_ptr<IngestionStrategy> ingestionStrategy,
                      std::shared_ptr<ChunkingStrategy> chunkingStrategy,
                      std::shared_ptr<DocumentValidationChain> validationChain,
                      std::shared_ptr<IndexProgressNotifier> notifier)
        : ingestionStrategy_(std::move(ingestionStrategy))
        , chunkingStrategy_(std::move(chunkingStrategy))
        , validationChain_(std::move(validationChain))
        , notifier_(std::move(notifier)) {}

    void addDecorator(std::shared_ptr<DocumentDecorator> decorator) {
        decorators_.push_back(std::move(decorator));
    }

    Document run(const std::string& filePath, const std::string& rawContent) {
        std::cout << "[PIPELINE] Starting ingestion for " << filePath << std::endl;

        // Step 1: Validate
        auto validationResult = validate(filePath, rawContent);
        if (!validationResult.valid) {
            for (const auto& err : validationResult.errors) {
                notifier_->notifyError(err);
            }
            throw std::runtime_error("Validation failed: " + validationResult.errors[0]);
        }

        // Step 2: Extract text
        std::string extractedText = extractText(filePath, rawContent);

        // Step 3: Apply decorators
        std::string processedText = applyDecorators(extractedText);

        // Step 4: Chunk
        auto doc = createDocument(filePath, rawContent);
        auto chunks = chunkText(processedText, doc.id);

        // Step 5: Embed and index
        notifier_->setTotalChunks(chunks.size());
        for (auto& chunk : chunks) {
            chunk.embedding = generateEmbedding(chunk.text);
            IndexEntry entry;
            entry.chunkId = chunk.id;
            entry.documentId = doc.id;
            entry.documentName = doc.filename;
            entry.text = chunk.text;
            entry.embedding = chunk.embedding;
            entry.chunkIndex = chunk.chunkIndex;
            DocumentIndex::getInstance()->addEntry(entry);
            notifier_->notifyChunkIndexed(chunk);
        }

        notifier_->notifyDocumentComplete(doc);
        std::cout << "[PIPELINE] Completed ingestion: " << filePath
                  << " (" << chunks.size() << " chunks)" << std::endl;
        return doc;
    }

protected:
    virtual ValidationResult validate(const std::string& filePath, const std::string& content) {
        return validationChain_->validate(filePath, content);
    }

    virtual std::string extractText(const std::string& filePath, const std::string& rawContent) {
        auto ext = filePath.substr(filePath.find_last_of('.') + 1);
        std::transform(ext.begin(), ext.end(), ext.begin(), ::tolower);
        if (ingestionStrategy_->canHandle(ext)) {
            return ingestionStrategy_->extract(filePath, rawContent);
        }
        throw std::runtime_error("No ingestion strategy for: " + ext);
    }

    virtual std::string applyDecorators(const std::string& text) {
        std::string result = text;
        for (auto& decorator : decorators_) {
            result = decorator->process(result);
        }
        return result;
    }

    virtual Document createDocument(const std::string& filePath, const std::string& rawContent) {
        Document doc;
        doc.id = "doc-" + std::to_string(std::hash<std::string>{}(filePath));
        doc.filename = filePath.substr(filePath.find_last_of("/\\") + 1);
        doc.filePath = filePath;
        doc.format = filePath.substr(filePath.find_last_of('.') + 1);
        doc.size = rawContent.size();
        doc.createdAt = std::chrono::system_clock::now();
        return doc;
    }

    virtual std::vector<DocumentChunk> chunkText(const std::string& text, const std::string& docId) {
        return chunkingStrategy_->chunk(text, docId);
    }
};

// ─── Strategy: RetrievalStrategy ─────────────────────────────────────────

float cosineSimilarity(const std::vector<float>& a, const std::vector<float>& b) {
    float dot = 0, normA = 0, normB = 0;
    size_t dim = std::min(a.size(), b.size());
    for (size_t i = 0; i < dim; ++i) {
        dot += a[i] * b[i];
        normA += a[i] * a[i];
        normB += b[i] * b[i];
    }
    return dot / (std::sqrt(normA) * std::sqrt(normB) + 1e-10f);
}

class RetrievalStrategy {
public:
    virtual ~RetrievalStrategy() = default;
    virtual std::vector<RetrievalResult> retrieve(const Query& query) = 0;
};

class SimpleRetrieval : public RetrievalStrategy {
public:
    std::vector<RetrievalResult> retrieve(const Query& query) override {
        auto queryEmbedding = generateEmbedding(query.text);
        auto allEntries = DocumentIndex::getInstance()->getAllEntries();
        std::vector<RetrievalResult> results;

        for (const auto& entry : allEntries) {
            if (!query.documentFilter.empty() &&
                std::find(query.documentFilter.begin(), query.documentFilter.end(),
                          entry.documentId) == query.documentFilter.end()) {
                continue;
            }

            double score = cosineSimilarity(queryEmbedding, entry.embedding);
            if (score >= query.minScore) {
                RetrievalResult result;
                result.entry = entry;
                result.score = score;
                result.excerpt = entry.text.substr(0, 200) + (entry.text.size() > 200 ? "..." : "");
                results.push_back(result);
            }
        }

        std::sort(results.begin(), results.end(),
            [](const RetrievalResult& a, const RetrievalResult& b) {
                return a.score > b.score;
            });

        if ((int)results.size() > query.topK) results.resize(query.topK);
        return results;
    }
};

class ContextualRetrieval : public RetrievalStrategy {
private:
    int contextWindow_;
public:
    explicit ContextualRetrieval(int contextWindow = 2)
        : contextWindow_(contextWindow) {}

    std::vector<RetrievalResult> retrieve(const Query& query) override {
        auto queryEmbedding = generateEmbedding(query.text);
        auto allEntries = DocumentIndex::getInstance()->getAllEntries();
        std::vector<RetrievalResult> results;

        for (const auto& entry : allEntries) {
            if (!query.documentFilter.empty() &&
                std::find(query.documentFilter.begin(), query.documentFilter.end(),
                          entry.documentId) == query.documentFilter.end()) {
                continue;
            }

            double score = cosineSimilarity(queryEmbedding, entry.embedding);
            if (score >= query.minScore) {
                RetrievalResult result;
                result.entry = entry;
                result.score = score;

                // Expand context with surrounding chunks
                auto docChunks = DocumentIndex::getInstance()->getDocumentChunks(entry.documentId);
                int idx = entry.chunkIndex;
                std::string contextText = entry.text;
                for (const auto& c : docChunks) {
                    if (c.chunkIndex >= idx - contextWindow_ &&
                        c.chunkIndex <= idx + contextWindow_ &&
                        c.chunkId != entry.chunkId) {
                        contextText = c.text + "\n...\n" + contextText;
                    }
                }
                result.excerpt = contextText.substr(0, 500) + (contextText.size() > 500 ? "..." : "");
                results.push_back(result);
            }
        }

        std::sort(results.begin(), results.end(),
            [](const RetrievalResult& a, const RetrievalResult& b) {
                return a.score > b.score;
            });

        if ((int)results.size() > query.topK) results.resize(query.topK);
        return results;
    }
};

class HierarchicalRetrieval : public RetrievalStrategy {
public:
    std::vector<RetrievalResult> retrieve(const Query& query) override {
        // First pass: retrieve document summaries
        auto queryEmbedding = generateEmbedding(query.text);
        auto allEntries = DocumentIndex::getInstance()->getAllEntries();
        std::map<std::string, double> docScores;

        // Aggregate scores per document
        for (const auto& entry : allEntries) {
            double score = cosineSimilarity(queryEmbedding, entry.embedding);
            if (score >= query.minScore * 0.7) {
                docScores[entry.documentId] = std::max(docScores[entry.documentId], score);
            }
        }

        // Second pass: retrieve top chunks from top documents
        std::vector<RetrievalResult> results;
        int docsToConsider = std::min(3, (int)docScores.size());

        std::vector<std::pair<std::string, double>> sortedDocs(docScores.begin(), docScores.end());
        std::sort(sortedDocs.begin(), sortedDocs.end(),
            [](const auto& a, const auto& b) { return a.second > b.second; });

        for (int i = 0; i < docsToConsider && i < (int)sortedDocs.size(); ++i) {
            auto chunks = DocumentIndex::getInstance()->getDocumentChunks(sortedDocs[i].first);
            for (const auto& chunk : chunks) {
                double score = cosineSimilarity(queryEmbedding, chunk.embedding);
                if (score >= query.minScore) {
                    RetrievalResult result;
                    result.entry = chunk;
                    result.score = score;
                    result.excerpt = chunk.text.substr(0, 200) + "...";
                    results.push_back(result);
                }
            }
        }

        std::sort(results.begin(), results.end(),
            [](const RetrievalResult& a, const RetrievalResult& b) {
                return a.score > b.score;
            });

        if ((int)results.size() > query.topK) results.resize(query.topK);
        return results;
    }
};

// ─── Facade: DocumentAssistant ───────────────────────────────────────────

class DocumentAssistant {
private:
    std::shared_ptr<IngestionPipeline> pipeline_;
    std::shared_ptr<RetrievalStrategy> retrieval_;
    std::shared_ptr<IndexProgressNotifier> notifier_;
    int queryCounter_ = 0;

    std::string generateAnswer(const std::string& question,
                                const std::vector<RetrievalResult>& context) {
        // Simulated LLM response synthesis
        if (context.empty()) {
            return "I couldn't find any relevant information in your documents to answer this question.";
        }

        std::string answer = "Based on your documents, here's what I found:\n\n";
        for (size_t i = 0; i < std::min(size_t(3), context.size()); ++i) {
            answer += "• From \"" + context[i].entry.documentName + "\": ";
            answer += context[i].excerpt.substr(0, 150) + "\n\n";
        }
        answer += "The most relevant passage was from \"" +
                  context[0].entry.documentName + "\" with a relevance score of " +
                  std::to_string(context[0].score).substr(0, 4) + ".";
        return answer;
    }

public:
    DocumentAssistant(std::shared_ptr<IngestionPipeline> pipeline,
                      std::shared_ptr<RetrievalStrategy> retrieval,
                      std::shared_ptr<IndexProgressNotifier> notifier)
        : pipeline_(std::move(pipeline))
        , retrieval_(std::move(retrieval))
        , notifier_(std::move(notifier)) {}

    Answer query(const std::string& question) {
        std::cout << "[ASSISTANT] Processing query: \"" << question << "\"" << std::endl;

        Query q;
        q.text = question;
        q.topK = 5;
        q.minScore = 0.5;

        auto results = retrieval_->retrieve(q);

        Answer answer;
        answer.queryId = "query-" + std::to_string(queryCounter_++);
        answer.text = generateAnswer(question, results);
        answer.supportingChunks = results;

        for (const auto& r : results) {
            Citation citation;
            citation.documentName = r.entry.documentName;
            citation.excerpt = r.excerpt;
            citation.chunkIndex = r.entry.chunkIndex;
            citation.relevanceScore = r.score;
            answer.citations.push_back(citation);
        }

        return answer;
    }

    Document ingestDocument(const std::string& filePath, const std::string& content) {
        return pipeline_->run(filePath, content);
    }

    void ingestDocumentAsync(const std::string& filePath, const std::string& content) {
        std::thread([this, filePath, content]() {
            try {
                ingestDocument(filePath, content);
            } catch (const std::exception& e) {
                notifier_->notifyError(e.what());
            }
        }).detach();
    }

    std::vector<RetrievalResult> searchDocuments(const std::string& query) {
        Query q;
        q.text = query;
        q.topK = 10;
        q.minScore = 0.3;
        return retrieval_->retrieve(q);
    }

    DocumentDiff compareDocs(const std::string& docIdA, const std::string& docIdB) {
        DocumentDiff diff;
        diff.documentA = docIdA;
        diff.documentB = docIdB;

        auto chunksA = DocumentIndex::getInstance()->getDocumentChunks(docIdA);
        auto chunksB = DocumentIndex::getInstance()->getDocumentChunks(docIdB);

        // Simple comparison based on chunk count difference
        if (chunksA.size() != chunksB.size()) {
            diff.addedSections.push_back("Document B has " +
                std::to_string(chunksB.size()) + " chunks vs " +
                std::to_string(chunksA.size()) + " in Document A");
        }

        // Find unique sections
        std::set<std::string> textsA;
        for (const auto& c : chunksA) textsA.insert(c.text);
        for (const auto& c : chunksB) {
            if (textsA.find(c.text) == textsA.end()) {
                diff.addedSections.push_back("New section in B: " + c.text.substr(0, 100));
            }
        }

        return diff;
    }

    void submitFeedback(const std::string& queryId, bool thumbsUp,
                        const std::optional<std::string>& correctedAnswer = std::nullopt) {
        std::cout << "[FEEDBACK] Query " << queryId << ": "
                  << (thumbsUp ? "THUMBS UP" : "THUMBS DOWN") << std::endl;
        if (correctedAnswer) {
            std::cout << "[FEEDBACK] Correction: " << *correctedAnswer << std::endl;
        }
    }
};

// ─── Demo ─────────────────────────────────────────────────────────────────

int main() {
    // Build validation chain
    auto validationChain = std::make_shared<DocumentValidationChain>();
    validationChain->addRule(std::make_shared<FormatCheckRule>());
    validationChain->addRule(std::make_shared<VirusScanRule>());
    validationChain->addRule(std::make_shared<SizeCheckRule>(10'000'000));
    validationChain->addRule(std::make_shared<ContentFilterRule>());

    // Build strategies
    auto ingestionStrategy = std::make_shared<MarkdownIngestion>();
    auto chunkingStrategy = std::make_shared<SemanticChunking>();
    auto notifier = std::make_shared<IndexProgressNotifier>();

    // Build pipeline with decorators
    auto pipeline = std::make_shared<IngestionPipeline>(
        ingestionStrategy, chunkingStrategy, validationChain, notifier);
    pipeline->addDecorator(std::make_shared<PIIRedactionDecorator>());

    // Build retrieval
    auto retrieval = std::make_shared<ContextualRetrieval>(2);

    // Build assistant
    DocumentAssistant assistant(pipeline, retrieval, notifier);

    // Ingest documents
    std::cout << "\n=== Ingestion Phase ===\n";

    auto doc1 = assistant.ingestDocument("notes/project-plan.md",
        "# Project Plan 2026\n\n"
        "## Overview\n"
        "This project aims to build a next-generation AI assistant for document management.\n"
        "The system will support multiple file formats and provide semantic search.\n\n"
        "## Timeline\n"
        "- Q1 2026: Design and prototyping\n"
        "- Q2 2026: Core implementation\n"
        "- Q3 2026: Beta testing\n"
        "- Q4 2026: Production launch\n\n"
        "## Team\n"
        "- Alice (PM), Bob (Engineer), Charlie (Designer)\n"
        "Contact: bob@company.com, Phone: 555-123-4567");

    auto doc2 = assistant.ingestDocument("notes/architecture.md",
        "# System Architecture\n\n"
        "## Components\n"
        "1. **Ingestion Service**: Parses documents in multiple formats\n"
        "2. **Chunking Engine**: Splits documents into semantic chunks\n"
        "3. **Embedding Service**: Generates vector embeddings for each chunk\n"
        "4. **Vector Database**: Stores and indexes embeddings for similarity search\n"
        "5. **RAG Pipeline**: Retrieves relevant chunks and synthesizes answers\n\n"
        "## Data Flow\n"
        "Document → Ingest → Chunk → Embed → Index → Retrieve → Generate\n\n"
        "## Tech Stack\n"
        "- C++17 for core engine\n"
        - React for frontend\n"
        "- ONNX Runtime for embedding inference");

    auto doc3 = assistant.ingestDocument("notes/security.md",
        "# Security Considerations\n\n"
        "## Access Control\n"
        "- All documents are encrypted at rest\n"
        "- User SSN: 123-45-6789 must be redacted from logs\n"
        "- Email: admin@company.com has admin access\n"
        "- API keys are rotated every 90 days\n\n"
        "## Compliance\n"
        "- GDPR compliance: user data deletion within 30 days\n"
        "- SOC 2 Type II certification in progress\n"
        "- Regular security audits scheduled quarterly\n\n"
        "## Incident Response\n"
        "1. Detect anomaly\n"
        "2. Contain breach\n"
        "3. Eradicate threat\n"
        "4. Recover services\n"
        "5. Post-mortem analysis");

    // Query the assistant
    std::cout << "\n=== Query Phase ===\n";

    auto answer1 = assistant.query("What is the timeline for the project?");
    std::cout << "Q: What is the timeline for the project?" << std::endl;
    std::cout << "A: " << answer1.text << std::endl;
    std::cout << "Citations: " << answer1.citations.size() << std::endl;
    for (const auto& c : answer1.citations) {
        std::cout << "  - " << c.documentName << " (score: " << c.relevanceScore << ")" << std::endl;
    }

    std::cout << "\n---\n" << std::endl;

    auto answer2 = assistant.query("How does the RAG pipeline work?");
    std::cout << "Q: How does the RAG pipeline work?" << std::endl;
    std::cout << "A: " << answer2.text << std::endl;

    std::cout << "\n---\n" << std::endl;

    auto answer3 = assistant.query("What security measures are in place?");
    std::cout << "Q: What security measures are in place?" << std::endl;
    std::cout << "A: " << answer3.text << std::endl;

    // Cross-document search
    std::cout << "\n=== Cross-Document Search ===\n";
    auto searchResults = assistant.searchDocuments("encryption and compliance");
    for (const auto& r : searchResults) {
        std::cout << "  [" << r.score << "] " << r.entry.documentName
                  << ": " << r.excerpt.substr(0, 80) << "..." << std::endl;
    }

    // Document comparison
    std::cout << "\n=== Document Comparison ===\n";
    auto diff = assistant.compareDocs(doc1.id, doc2.id);
    std::cout << "Comparing: " << diff.documentA << " vs " << diff.documentB << std::endl;
    for (const auto& s : diff.addedSections) {
        std::cout << "  + " << s << std::endl;
    }

    // Feedback
    std::cout << "\n=== Feedback ===\n";
    assistant.submitFeedback(answer1.queryId, true);
    assistant.submitFeedback(answer2.queryId, false, "The RAG pipeline retrieves chunks from the vector database and synthesizes them using an LLM.");

    // Stats
    std::cout << "\n=== Index Stats ===\n";
    std::cout << "Index entries: " << DocumentIndex::getInstance()->size() << std::endl;

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ─── Core Types (JSDoc) ─────────────────────────────────────────────────

/**
 * @typedef {Object} Document
 * @property {string} id
 * @property {string} filename
 * @property {string} filePath
 * @property {string} format
 * @property {string} content
 * @property {number} size
 * @property {Date} createdAt
 */

/**
 * @typedef {Object} DocumentChunk
 * @property {string} id
 * @property {string} documentId
 * @property {string} text
 * @property {number} chunkIndex
 * @property {number} startPos
 * @property {number} endPos
 * @property {number[]} embedding
 */

/**
 * @typedef {Object} Citation
 * @property {string} documentName
 * @property {string} excerpt
 * @property {number} chunkIndex
 * @property {number} relevanceScore
 */

/**
 * @typedef {Object} Answer
 * @property {string} text
 * @property {Citation[]} citations
 * @property {string} queryId
 */

/**
 * @typedef {Object} ValidationResult
 * @property {boolean} valid
 * @property {string[]} errors
 * @property {string[]} warnings
 */

// ─── Validation Rules (Chain of Responsibility) ───────────────────────────

class ValidationRule {
  check(filePath, content) { throw new Error('Must implement'); }
  getName() { throw new Error('Must implement'); }
}

class FormatCheckRule extends ValidationRule {
  check(filePath, content) {
    const ext = filePath.split('.').pop().toLowerCase();
    const supported = new Set(['pdf', 'docx', 'md', 'markdown', 'html', 'htm', 'png', 'jpg', 'jpeg', 'tiff']);
    if (!supported.has(ext)) {
      return { valid: false, errors: [`Unsupported format: ${ext}`], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName() { return 'FormatCheck'; }
}

class VirusScanRule extends ValidationRule {
  check(filePath, content) {
    if (content.includes('MALICIOUS_CODE')) {
      return { valid: false, errors: ['Malicious content detected'], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName() { return 'VirusScan'; }
}

class SizeCheckRule extends ValidationRule {
  constructor(maxSize = 10_000_000) {
    super();
    this.maxSize = maxSize;
  }
  check(filePath, content) {
    if (content.length > this.maxSize) {
      return { valid: false, errors: [`File exceeds maximum size (${content.length} > ${this.maxSize} bytes)`], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName() { return 'SizeCheck'; }
}

class ContentFilterRule extends ValidationRule {
  check(filePath, content) {
    const warnings = [];
    const ssnPattern = /\d{3}-\d{2}-\d{4}/g;
    let match;
    while ((match = ssnPattern.exec(content)) !== null) {
      warnings.push(`Potential PII detected (SSN pattern) at position ${match.index}`);
    }
    return { valid: true, errors: [], warnings };
  }
  getName() { return 'ContentFilter'; }
}

// ─── Chain of Responsibility: DocumentValidationChain ─────────────────────

class DocumentValidationChain {
  constructor() {
    this.rules = [];
  }

  addRule(rule) {
    this.rules.push(rule);
  }

  validate(filePath, content) {
    const combined = { valid: true, errors: [], warnings: [] };
    for (const rule of this.rules) {
      const result = rule.check(filePath, content);
      if (!result.valid) combined.valid = false;
      combined.errors.push(...result.errors);
      combined.warnings.push(...result.warnings);
    }
    return combined;
  }
}

// ─── Strategy: IngestionStrategy ─────────────────────────────────────────

class IngestionStrategy {
  canHandle(extension) { throw new Error('Must implement'); }
  extract(filePath, content) { throw new Error('Must implement'); }
}

class PDFIngestion extends IngestionStrategy {
  canHandle(ext) { return ext === 'pdf'; }
  extract(filePath, content) {
    console.log(`[PDF] Extracting text from ${filePath}`);
    // Simulated PDF extraction
    return content.replace(/[^\x20-\x7E\n]/g, ' ').replace(/\s+/g, ' ').trim();
  }
}

class MarkdownIngestion extends IngestionStrategy {
  canHandle(ext) { return ['md', 'markdown'].includes(ext); }
  extract(filePath, content) {
    console.log(`[MD] Extracting text from ${filePath}`);
    return content
      .replace(/```[\s\S]*?```/g, '') // Remove code blocks
      .replace(/^#{1,6}\s+/gm, '')    // Remove headings
      .replace(/[*_`]/g, '')           // Remove formatting
      .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1'); // Keep link text
  }
}

class ImageOCRIngestion extends IngestionStrategy {
  canHandle(ext) { return ['png', 'jpg', 'jpeg', 'tiff'].includes(ext); }
  extract(filePath, content) {
    console.log(`[OCR] Running OCR on ${filePath}`);
    return `OCR extracted text from image ${filePath}\nSimulated OCR content.`;
  }
}

// ─── Strategy: ChunkingStrategy ──────────────────────────────────────────

class ChunkingStrategy {
  chunk(text, documentId) { throw new Error('Must implement'); }
}

class FixedSizeChunking extends ChunkingStrategy {
  constructor(chunkSize = 512, overlap = 50) {
    super();
    this.chunkSize = chunkSize;
    this.overlap = overlap;
  }

  chunk(text, documentId) {
    const chunks = [];
    let pos = 0;
    let index = 0;

    while (pos < text.length) {
      let end = Math.min(pos + this.chunkSize, text.length);

      // Try sentence boundary
      if (end < text.length) {
        const sentenceEnd = text.lastIndexOf('.', end);
        if (sentenceEnd > pos) end = sentenceEnd + 1;
      }

      chunks.push({
        id: `${documentId}-chunk-${index}`,
        documentId,
        text: text.slice(pos, end),
        chunkIndex: index,
        startPos: pos,
        endPos: end
      });

      pos = end - this.overlap;
      if (pos + this.chunkSize >= text.length) break;
      index++;
    }

    return chunks;
  }
}

class SemanticChunking extends ChunkingStrategy {
  chunk(text, documentId) {
    const paragraphs = text.split('\n').filter(p => p.trim());
    const chunks = [];
    let current = '';
    let index = 0;

    for (const para of paragraphs) {
      if (current.length + para.length > 800 && current.length > 0) {
        chunks.push({
          id: `${documentId}-sem-chunk-${index}`,
          documentId,
          text: current,
          chunkIndex: index++
        });
        current = para;
      } else {
        current += (current ? '\n' : '') + para;
      }
    }

    if (current) {
      chunks.push({
        id: `${documentId}-sem-chunk-${index}`,
        documentId,
        text: current,
        chunkIndex: index
      });
    }

    return chunks;
  }
}

class RecursiveTokenChunking extends ChunkingStrategy {
  constructor(chunkSize = 400) {
    super();
    this.chunkSize = chunkSize;
    this.separators = ['\n\n', '\n', '. ', ' ', ''];
  }

  chunk(text, documentId) {
    const chunks = [];

    const split = (segment, depth) => {
      if (segment.length <= this.chunkSize) {
        if (segment) {
          chunks.push({
            id: `${documentId}-rec-chunk-${chunks.length}`,
            documentId,
            text: segment,
            chunkIndex: chunks.length
          });
        }
        return;
      }

      if (depth >= this.separators.length) {
        for (let i = 0; i < segment.length; i += this.chunkSize) {
          chunks.push({
            id: `${documentId}-rec-chunk-${chunks.length}`,
            documentId,
            text: segment.slice(i, i + this.chunkSize),
            chunkIndex: chunks.length
          });
        }
        return;
      }

      const sep = this.separators[depth];
      const splitPos = segment.lastIndexOf(sep, this.chunkSize);
      if (splitPos <= 0) {
        split(segment, depth + 1);
      } else {
        split(segment.slice(0, splitPos), depth + 1);
        split(segment.slice(splitPos + sep.length), depth + 1);
      }
    };

    split(text, 0);
    return chunks;
  }
}

// ─── Decorator: Document Processing ───────────────────────────────────────

class DocumentDecorator {
  process(text) { return text; }
}

class OCRDecorator extends DocumentDecorator {
  constructor(wrapped = null) { super(); this.wrapped = wrapped; }
  process(text) {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(text);
    return result.includes('[OCR]') ? result : `[OCR Processed] ${result}`;
  }
}

class TranslationDecorator extends DocumentDecorator {
  constructor(wrapped = null, targetLang = 'en') { super(); this.wrapped = wrapped; this.targetLang = targetLang; }
  process(text) {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(text);
    return `[Translated to ${this.targetLang}] ${result}`;
  }
}

class PIIRedactionDecorator extends DocumentDecorator {
  constructor(wrapped = null) { super(); this.wrapped = wrapped; }
  process(text) {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(text);
    return result
      .replace(/\d{3}-\d{2}-\d{4}/g, '[REDACTED SSN]')
      .replace(/[\w.-]+@[\w.-]+\.\w+/g, '[REDACTED EMAIL]')
      .replace(/\d{3}[-.]\d{3}[-.]\d{4}/g, '[REDACTED PHONE]');
  }
}

// ─── Observer: IndexProgressNotifier ─────────────────────────────────────

class IndexProgressObserver {
  onChunkIndexed(chunk) {}
  onDocumentComplete(doc) {}
  onError(error) {}
}

class IndexProgressNotifier {
  constructor() {
    this.observers = [];
    this.totalChunks = 0;
    this.indexedChunks = 0;
  }

  subscribe(observer) {
    this.observers.push(observer);
  }

  notifyChunkIndexed(chunk) {
    this.indexedChunks++;
    for (const obs of this.observers) obs.onChunkIndexed(chunk);
  }

  notifyDocumentComplete(doc) {
    for (const obs of this.observers) obs.onDocumentComplete(doc);
  }

  notifyError(error) {
    for (const obs of this.observers) obs.onError(error);
  }

  getProgress() {
    return this.totalChunks === 0 ? 1 : this.indexedChunks / this.totalChunks;
  }

  setTotalChunks(n) { this.totalChunks = n; }
}

// ─── Singleton: DocumentIndex ─────────────────────────────────────────────

class DocumentIndex {
  constructor() {
    this.entries = new Map();
    this.docChunks = new Map();
  }

  static getInstance() {
    if (!DocumentIndex._instance) DocumentIndex._instance = new DocumentIndex();
    return DocumentIndex._instance;
  }

  addEntry(entry) {
    this.entries.set(entry.chunkId, entry);
    if (!this.docChunks.has(entry.documentId)) {
      this.docChunks.set(entry.documentId, []);
    }
    this.docChunks.get(entry.documentId).push(entry.chunkId);
  }

  getEntry(chunkId) {
    return this.entries.get(chunkId) || null;
  }

  getDocumentChunks(docId) {
    const chunkIds = this.docChunks.get(docId) || [];
    return chunkIds.map(id => this.entries.get(id)).filter(Boolean);
  }

  getAllEntries() {
    return [...this.entries.values()];
  }

  size() {
    return this.entries.size;
  }
}

DocumentIndex._instance = null;

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
  constructor() { this.cache = new Map(); }

  static getInstance() {
    if (!EmbeddingCache._instance) EmbeddingCache._instance = new EmbeddingCache();
    return EmbeddingCache._instance;
  }

  get(key) { return this.cache.get(key) || null; }
  set(key, vec) { this.cache.set(key, vec); }
  size() { return this.cache.size; }
}

EmbeddingCache._instance = null;

// ─── Embedding Generator ─────────────────────────────────────────────────

function generateEmbedding(text) {
  const cached = EmbeddingCache.getInstance().get(text);
  if (cached) return cached;

  let seed = 0;
  for (let i = 0; i < text.length; i++) seed = ((seed << 5) - seed) + text.charCodeAt(i);

  const vec = new Array(384);
  for (let i = 0; i < 384; i++) {
    vec[i] = (Math.sin(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1;
  }

  EmbeddingCache.getInstance().set(text, vec);
  return vec;
}

function cosineSimilarity(a, b) {
  const dim = Math.min(a.length, b.length);
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < dim; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB) + 1e-10);
}

// ─── Template Method: IngestionPipeline ──────────────────────────────────

class IngestionPipeline {
  constructor(ingestionStrategy, chunkingStrategy, validationChain, notifier) {
    this.ingestionStrategy = ingestionStrategy;
    this.chunkingStrategy = chunkingStrategy;
    this.validationChain = validationChain;
    this.decorators = [];
    this.notifier = notifier;
  }

  addDecorator(decorator) {
    this.decorators.push(decorator);
  }

  run(filePath, rawContent) {
    console.log(`[PIPELINE] Starting ingestion for ${filePath}`);

    const validationResult = this.validate(filePath, rawContent);
    if (!validationResult.valid) {
      for (const err of validationResult.errors) this.notifier.notifyError(err);
      throw new Error(`Validation failed: ${validationResult.errors[0]}`);
    }

    const extractedText = this.extractText(filePath, rawContent);
    const processedText = this.applyDecorators(extractedText);
    const doc = this.createDocument(filePath, rawContent);
    const chunks = this.chunkText(processedText, doc.id);

    this.notifier.setTotalChunks(chunks.length);
    for (const chunk of chunks) {
      chunk.embedding = generateEmbedding(chunk.text);
      DocumentIndex.getInstance().addEntry({
        chunkId: chunk.id,
        documentId: doc.id,
        documentName: doc.filename,
        text: chunk.text,
        embedding: chunk.embedding,
        chunkIndex: chunk.chunkIndex
      });
      this.notifier.notifyChunkIndexed(chunk);
    }

    this.notifier.notifyDocumentComplete(doc);
    console.log(`[PIPELINE] Completed: ${filePath} (${chunks.length} chunks)`);
    return doc;
  }

  validate(filePath, content) {
    return this.validationChain.validate(filePath, content);
  }

  extractText(filePath, rawContent) {
    const ext = filePath.split('.').pop().toLowerCase();
    if (this.ingestionStrategy.canHandle(ext)) {
      return this.ingestionStrategy.extract(filePath, rawContent);
    }
    throw new Error(`No ingestion strategy for: ${ext}`);
  }

  applyDecorators(text) {
    let result = text;
    for (const decorator of this.decorators) {
      result = decorator.process(result);
    }
    return result;
  }

  createDocument(filePath, rawContent) {
    return {
      id: `doc-${filePath.split('/').pop()}-${Date.now()}`,
      filename: filePath.split('/').pop(),
      filePath,
      format: filePath.split('.').pop(),
      size: rawContent.length,
      createdAt: new Date()
    };
  }

  chunkText(text, docId) {
    return this.chunkingStrategy.chunk(text, docId);
  }
}

// ─── Strategy: RetrievalStrategy ─────────────────────────────────────────

class RetrievalStrategy {
  retrieve(query) { throw new Error('Must implement'); }
}

class SimpleRetrieval extends RetrievalStrategy {
  retrieve(query) {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const results = [];

    for (const entry of allEntries) {
      if (query.documentFilter && query.documentFilter.length > 0 &&
          !query.documentFilter.includes(entry.documentId)) continue;

      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= (query.minScore || 0.5)) {
        results.push({
          entry,
          score,
          excerpt: entry.text.slice(0, 200) + (entry.text.length > 200 ? '...' : '')
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK || 5);
  }
}

class ContextualRetrieval extends RetrievalStrategy {
  constructor(contextWindow = 2) {
    super();
    this.contextWindow = contextWindow;
  }

  retrieve(query) {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const results = [];

    for (const entry of allEntries) {
      if (query.documentFilter && query.documentFilter.length > 0 &&
          !query.documentFilter.includes(entry.documentId)) continue;

      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= (query.minScore || 0.5)) {
        const docChunks = DocumentIndex.getInstance().getDocumentChunks(entry.documentId);
        let contextText = entry.text;
        for (const c of docChunks) {
          if (Math.abs(c.chunkIndex - entry.chunkIndex) <= this.contextWindow &&
              c.chunkId !== entry.chunkId) {
            contextText = c.text + '\n...\n' + contextText;
          }
        }
        results.push({
          entry,
          score,
          excerpt: contextText.slice(0, 500) + (contextText.length > 500 ? '...' : '')
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK || 5);
  }
}

class HierarchicalRetrieval extends RetrievalStrategy {
  retrieve(query) {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const docScores = new Map();

    // First pass: score documents
    for (const entry of allEntries) {
      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= (query.minScore || 0.5) * 0.7) {
        docScores.set(entry.documentId, Math.max(docScores.get(entry.documentId) || 0, score));
      }
    }

    // Second pass: top chunks from top docs
    const sortedDocs = [...docScores.entries()].sort((a, b) => b[1] - a[1]);
    const topDocs = sortedDocs.slice(0, 3);
    const results = [];

    for (const [docId] of topDocs) {
      const chunks = DocumentIndex.getInstance().getDocumentChunks(docId);
      for (const chunk of chunks) {
        const score = cosineSimilarity(queryEmbedding, chunk.embedding);
        if (score >= (query.minScore || 0.5)) {
          results.push({
            entry: chunk,
            score,
            excerpt: chunk.text.slice(0, 200) + '...'
          });
        }
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK || 5);
  }
}

// ─── Facade: DocumentAssistant ───────────────────────────────────────────

class DocumentAssistant {
  constructor(pipeline, retrieval, notifier) {
    this.pipeline = pipeline;
    this.retrieval = retrieval;
    this.notifier = notifier;
    this.queryCounter = 0;
  }

  _generateAnswer(question, context) {
    if (context.length === 0) {
      return "I couldn't find any relevant information in your documents to answer this question.";
    }

    let answer = 'Based on your documents, here\'s what I found:\n\n';
    for (let i = 0; i < Math.min(3, context.length); i++) {
      answer += `• From "${context[i].entry.documentName}": `;
      answer += context[i].excerpt.slice(0, 150) + '\n\n';
    }
    answer += `The most relevant passage was from "${context[0].entry.documentName}" with a relevance score of ${context[0].score.toFixed(3)}.`;
    return answer;
  }

  query(question) {
    console.log(`[ASSISTANT] Processing query: "${question}"`);

    const q = {
      text: question,
      topK: 5,
      minScore: 0.5
    };

    const results = this.retrieval.retrieve(q);

    const answer = {
      queryId: `query-${this.queryCounter++}`,
      text: this._generateAnswer(question, results),
      citations: results.map(r => ({
        documentName: r.entry.documentName,
        excerpt: r.excerpt,
        chunkIndex: r.entry.chunkIndex,
        relevanceScore: r.score
      })),
      supportingChunks: results
    };

    return answer;
  }

  ingestDocument(filePath, content) {
    return this.pipeline.run(filePath, content);
  }

  ingestDocumentAsync(filePath, content) {
    setTimeout(() => {
      try { this.ingestDocument(filePath, content); }
      catch (e) { this.notifier.notifyError(e.message); }
    }, 0);
  }

  searchDocuments(query) {
    return this.retrieval.retrieve({ text: query, topK: 10, minScore: 0.3 });
  }

  compareDocs(docIdA, docIdB) {
    const diff = { documentA: docIdA, documentB: docIdB, addedSections: [], removedSections: [], modifiedSections: [] };

    const chunksA = DocumentIndex.getInstance().getDocumentChunks(docIdA);
    const chunksB = DocumentIndex.getInstance().getDocumentChunks(docIdB);

    if (chunksA.length !== chunksB.length) {
      diff.addedSections.push(`Document B has ${chunksB.length} chunks vs ${chunksA.length} in Document A`);
    }

    const textsA = new Set(chunksA.map(c => c.text));
    for (const chunk of chunksB) {
      if (!textsA.has(chunk.text)) {
        diff.addedSections.push(`New section in B: ${chunk.text.slice(0, 100)}`);
      }
    }

    return diff;
  }

  submitFeedback(queryId, thumbsUp, correctedAnswer) {
    console.log(`[FEEDBACK] Query ${queryId}: ${thumbsUp ? 'THUMBS UP' : 'THUMBS DOWN'}`);
    if (correctedAnswer) console.log(`[FEEDBACK] Correction: ${correctedAnswer}`);
  }
}

// ─── Demo ───────────────────────────────────────────────────────────────

function main() {
  const validationChain = new DocumentValidationChain();
  validationChain.addRule(new FormatCheckRule());
  validationChain.addRule(new VirusScanRule());
  validationChain.addRule(new SizeCheckRule(10_000_000));
  validationChain.addRule(new ContentFilterRule());

  const ingestionStrategy = new MarkdownIngestion();
  const chunkingStrategy = new SemanticChunking();
  const notifier = new IndexProgressNotifier();

  const pipeline = new IngestionPipeline(ingestionStrategy, chunkingStrategy, validationChain, notifier);
  pipeline.addDecorator(new PIIRedactionDecorator());

  const retrieval = new ContextualRetrieval(2);
  const assistant = new DocumentAssistant(pipeline, retrieval, notifier);

  console.log('\n=== Ingestion Phase ===\n');

  const doc1 = assistant.ingestDocument('notes/project-plan.md',
    `# Project Plan 2026

## Overview
This project aims to build a next-generation AI assistant for document management.
The system will support multiple file formats and provide semantic search.

## Timeline
- Q1 2026: Design and prototyping
- Q2 2026: Core implementation
- Q3 2026: Beta testing
- Q4 2026: Production launch

## Team
- Alice (PM), Bob (Engineer), Charlie (Designer)
Contact: bob@company.com, Phone: 555-123-4567`);

  const doc2 = assistant.ingestDocument('notes/architecture.md',
    `# System Architecture

## Components
1. **Ingestion Service**: Parses documents in multiple formats
2. **Chunking Engine**: Splits documents into semantic chunks
3. **Embedding Service**: Generates vector embeddings for each chunk
4. **Vector Database**: Stores and indexes embeddings for similarity search
5. **RAG Pipeline**: Retrieves relevant chunks and synthesizes answers

## Data Flow
Document → Ingest → Chunk → Embed → Index → Retrieve → Generate

## Tech Stack
- C++17 for core engine
- React for frontend
- ONNX Runtime for embedding inference`);

  const doc3 = assistant.ingestDocument('notes/security.md',
    `# Security Considerations

## Access Control
- All documents are encrypted at rest
- User SSN: 123-45-6789 must be redacted from logs
- Email: admin@company.com has admin access
- API keys are rotated every 90 days

## Compliance
- GDPR compliance: user data deletion within 30 days
- SOC 2 Type II certification in progress
- Regular security audits scheduled quarterly

## Incident Response
1. Detect anomaly
2. Contain breach
3. Eradicate threat
4. Recover services
5. Post-mortem analysis`);

  console.log('\n=== Query Phase ===\n');

  let answer1 = assistant.query('What is the timeline for the project?');
  console.log('Q: What is the timeline for the project?');
  console.log('A:', answer1.text);
  console.log('Citations:', answer1.citations.length);
  answer1.citations.forEach(c => console.log(`  - ${c.documentName} (score: ${c.relevanceScore.toFixed(3)})`));

  console.log('\n---\n');

  let answer2 = assistant.query('How does the RAG pipeline work?');
  console.log('Q: How does the RAG pipeline work?');
  console.log('A:', answer2.text);

  console.log('\n---\n');

  let answer3 = assistant.query('What security measures are in place?');
  console.log('Q: What security measures are in place?');
  console.log('A:', answer3.text);

  console.log('\n=== Cross-Document Search ===');
  const searchResults = assistant.searchDocuments('encryption and compliance');
  searchResults.forEach(r => console.log(`  [${r.score.toFixed(3)}] ${r.entry.documentName}: ${r.excerpt.slice(0, 80)}...`));

  console.log('\n=== Document Comparison ===');
  const diff = assistant.compareDocs(doc1.id, doc2.id);
  console.log(`Comparing: ${diff.documentA} vs ${diff.documentB}`);
  diff.addedSections.forEach(s => console.log(`  + ${s}`));

  console.log('\n=== Feedback ===');
  assistant.submitFeedback(answer1.queryId, true);
  assistant.submitFeedback(answer2.queryId, false, 'The RAG pipeline retrieves chunks and synthesizes them using an LLM.');

  console.log('\n=== Index Stats ===');
  console.log(`Index entries: ${DocumentIndex.getInstance().size()}`);
}

main();
```

### TypeScript

```typescript
// ─── Core Types ──────────────────────────────────────────────────────────

interface Document {
  id: string;
  filename: string;
  filePath: string;
  format: string;
  content: string;
  size: number;
  createdAt: Date;
}

interface DocumentChunk {
  id: string;
  documentId: string;
  text: string;
  chunkIndex: number;
  startPos: number;
  endPos: number;
  embedding?: number[];
}

interface IndexEntry {
  chunkId: string;
  documentId: string;
  documentName: string;
  text: string;
  embedding: number[];
  chunkIndex: number;
}

interface RetrievalResult {
  entry: IndexEntry;
  score: number;
  excerpt: string;
}

interface QueryConfig {
  text: string;
  documentFilter?: string[];
  topK: number;
  minScore: number;
}

interface Citation {
  documentName: string;
  excerpt: string;
  chunkIndex: number;
  relevanceScore: number;
}

interface Answer {
  text: string;
  citations: Citation[];
  queryId: string;
  supportingChunks: RetrievalResult[];
}

interface ValidationResult {
  valid: boolean;
  errors: string[];
  warnings: string[];
}

interface DocumentDiff {
  documentA: string;
  documentB: string;
  addedSections: string[];
  removedSections: string[];
  modifiedSections: string[];
}

// ─── Validation Rules (Chain of Responsibility) ───────────────────────────

abstract class ValidationRule {
  abstract check(filePath: string, content: string): ValidationResult;
  abstract getName(): string;
}

class FormatCheckRule extends ValidationRule {
  check(filePath: string, _content: string): ValidationResult {
    const ext = filePath.split('.').pop()?.toLowerCase() ?? '';
    const supported = new Set(['pdf', 'docx', 'md', 'markdown', 'html', 'htm', 'png', 'jpg', 'jpeg', 'tiff']);
    if (!supported.has(ext)) {
      return { valid: false, errors: [`Unsupported format: ${ext}`], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName(): string { return 'FormatCheck'; }
}

class VirusScanRule extends ValidationRule {
  check(_filePath: string, content: string): ValidationResult {
    if (content.includes('MALICIOUS_CODE')) {
      return { valid: false, errors: ['Malicious content detected'], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName(): string { return 'VirusScan'; }
}

class SizeCheckRule extends ValidationRule {
  constructor(private maxSize: number = 10_000_000) { super(); }
  check(_filePath: string, content: string): ValidationResult {
    if (content.length > this.maxSize) {
      return { valid: false, errors: [`File exceeds maximum size (${content.length} > ${this.maxSize} bytes)`], warnings: [] };
    }
    return { valid: true, errors: [], warnings: [] };
  }
  getName(): string { return 'SizeCheck'; }
}

class ContentFilterRule extends ValidationRule {
  check(_filePath: string, content: string): ValidationResult {
    const warnings: string[] = [];
    const ssnPattern = /\d{3}-\d{2}-\d{4}/g;
    let match: RegExpExecArray | null;
    while ((match = ssnPattern.exec(content)) !== null) {
      warnings.push(`Potential PII detected (SSN pattern) at position ${match.index}`);
    }
    return { valid: true, errors: [], warnings };
  }
  getName(): string { return 'ContentFilter'; }
}

// ─── Chain of Responsibility: DocumentValidationChain ─────────────────────

class DocumentValidationChain {
  private rules: ValidationRule[] = [];

  addRule(rule: ValidationRule): void {
    this.rules.push(rule);
  }

  validate(filePath: string, content: string): ValidationResult {
    const combined: ValidationResult = { valid: true, errors: [], warnings: [] };
    for (const rule of this.rules) {
      const result = rule.check(filePath, content);
      if (!result.valid) combined.valid = false;
      combined.errors.push(...result.errors);
      combined.warnings.push(...result.warnings);
    }
    return combined;
  }
}

// ─── Strategy: IngestionStrategy ─────────────────────────────────────────

interface IngestionStrategy {
  canHandle(extension: string): boolean;
  extract(filePath: string, content: string): string;
}

class PDFIngestion implements IngestionStrategy {
  canHandle(ext: string): boolean { return ext === 'pdf'; }
  extract(filePath: string, content: string): string {
    console.log(`[PDF] Extracting text from ${filePath}`);
    return content.replace(/[^\x20-\x7E\n]/g, ' ').replace(/\s+/g, ' ').trim();
  }
}

class MarkdownIngestion implements IngestionStrategy {
  canHandle(ext: string): boolean { return ['md', 'markdown'].includes(ext); }
  extract(filePath: string, content: string): string {
    console.log(`[MD] Extracting text from ${filePath}`);
    return content
      .replace(/```[\s\S]*?```/g, '')
      .replace(/^#{1,6}\s+/gm, '')
      .replace(/[*_`]/g, '')
      .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1');
  }
}

class ImageOCRIngestion implements IngestionStrategy {
  canHandle(ext: string): boolean { return ['png', 'jpg', 'jpeg', 'tiff'].includes(ext); }
  extract(filePath: string, _content: string): string {
    console.log(`[OCR] Running OCR on ${filePath}`);
    return `OCR extracted text from image ${filePath}\nSimulated OCR content.`;
  }
}

// ─── Strategy: ChunkingStrategy ──────────────────────────────────────────

interface ChunkingStrategy {
  chunk(text: string, documentId: string): DocumentChunk[];
}

class FixedSizeChunking implements ChunkingStrategy {
  constructor(private chunkSize: number = 512, private overlap: number = 50) {}

  chunk(text: string, documentId: string): DocumentChunk[] {
    const chunks: DocumentChunk[] = [];
    let pos = 0;
    let index = 0;

    while (pos < text.length) {
      let end = Math.min(pos + this.chunkSize, text.length);
      if (end < text.length) {
        const sentenceEnd = text.lastIndexOf('.', end);
        if (sentenceEnd > pos) end = sentenceEnd + 1;
      }

      chunks.push({
        id: `${documentId}-chunk-${index}`,
        documentId,
        text: text.slice(pos, end),
        chunkIndex: index,
        startPos: pos,
        endPos: end
      });

      pos = end - this.overlap;
      if (pos + this.chunkSize >= text.length) break;
      index++;
    }

    return chunks;
  }
}

class SemanticChunking implements ChunkingStrategy {
  chunk(text: string, documentId: string): DocumentChunk[] {
    const paragraphs = text.split('\n').filter(p => p.trim());
    const chunks: DocumentChunk[] = [];
    let current = '';
    let index = 0;

    for (const para of paragraphs) {
      if (current.length + para.length > 800 && current.length > 0) {
        chunks.push({ id: `${documentId}-sem-chunk-${index}`, documentId, text: current, chunkIndex: index++, startPos: 0, endPos: 0 });
        current = para;
      } else {
        current += (current ? '\n' : '') + para;
      }
    }

    if (current) {
      chunks.push({ id: `${documentId}-sem-chunk-${index}`, documentId, text: current, chunkIndex: index, startPos: 0, endPos: 0 });
    }

    return chunks;
  }
}

class RecursiveTokenChunking implements ChunkingStrategy {
  private separators = ['\n\n', '\n', '. ', ' ', ''];

  constructor(private chunkSize: number = 400) {}

  chunk(text: string, documentId: string): DocumentChunk[] {
    const chunks: DocumentChunk[] = [];

    const split = (segment: string, depth: number): void => {
      if (segment.length <= this.chunkSize) {
        if (segment) {
          chunks.push({ id: `${documentId}-rec-chunk-${chunks.length}`, documentId, text: segment, chunkIndex: chunks.length, startPos: 0, endPos: 0 });
        }
        return;
      }

      if (depth >= this.separators.length) {
        for (let i = 0; i < segment.length; i += this.chunkSize) {
          chunks.push({ id: `${documentId}-rec-chunk-${chunks.length}`, documentId, text: segment.slice(i, i + this.chunkSize), chunkIndex: chunks.length, startPos: 0, endPos: 0 });
        }
        return;
      }

      const sep = this.separators[depth];
      const splitPos = segment.lastIndexOf(sep, this.chunkSize);
      if (splitPos <= 0) {
        split(segment, depth + 1);
      } else {
        split(segment.slice(0, splitPos), depth + 1);
        split(segment.slice(splitPos + sep.length), depth + 1);
      }
    };

    split(text, 0);
    return chunks;
  }
}

// ─── Decorator: Document Processing ───────────────────────────────────────

interface DocumentDecorator {
  process(text: string): string;
}

class OCRDecorator implements DocumentDecorator {
  constructor(private wrapped?: DocumentDecorator) {}
  process(text: string): string {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(result);
    return result.includes('[OCR]') ? result : `[OCR Processed] ${result}`;
  }
}

class TranslationDecorator implements DocumentDecorator {
  constructor(private wrapped?: DocumentDecorator, private targetLang: string = 'en') {}
  process(text: string): string {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(result);
    return `[Translated to ${this.targetLang}] ${result}`;
  }
}

class PIIRedactionDecorator implements DocumentDecorator {
  constructor(private wrapped?: DocumentDecorator) {}
  process(text: string): string {
    let result = text;
    if (this.wrapped) result = this.wrapped.process(result);
    return result
      .replace(/\d{3}-\d{2}-\d{4}/g, '[REDACTED SSN]')
      .replace(/[\w.-]+@[\w.-]+\.\w+/g, '[REDACTED EMAIL]')
      .replace(/\d{3}[-.]\d{3}[-.]\d{4}/g, '[REDACTED PHONE]');
  }
}

// ─── Observer: IndexProgressNotifier ─────────────────────────────────────

interface IndexProgressObserver {
  onChunkIndexed(chunk: DocumentChunk): void;
  onDocumentComplete(doc: Document): void;
  onError(error: string): void;
}

class IndexProgressNotifier {
  private observers: IndexProgressObserver[] = [];
  private totalChunks: number = 0;
  private indexedChunks: number = 0;

  subscribe(observer: IndexProgressObserver): void {
    this.observers.push(observer);
  }

  notifyChunkIndexed(chunk: DocumentChunk): void {
    this.indexedChunks++;
    for (const obs of this.observers) obs.onChunkIndexed(chunk);
  }

  notifyDocumentComplete(doc: Document): void {
    for (const obs of this.observers) obs.onDocumentComplete(doc);
  }

  notifyError(error: string): void {
    for (const obs of this.observers) obs.onError(error);
  }

  getProgress(): number {
    return this.totalChunks === 0 ? 1 : this.indexedChunks / this.totalChunks;
  }

  setTotalChunks(n: number): void { this.totalChunks = n; }
}

// ─── Singleton: DocumentIndex ─────────────────────────────────────────────

class DocumentIndex {
  private entries: Map<string, IndexEntry> = new Map();
  private docChunks: Map<string, string[]> = new Map();
  private static instance: DocumentIndex | null = null;

  private constructor() {}

  static getInstance(): DocumentIndex {
    if (!DocumentIndex.instance) {
      DocumentIndex.instance = new DocumentIndex();
    }
    return DocumentIndex.instance;
  }

  addEntry(entry: IndexEntry): void {
    this.entries.set(entry.chunkId, entry);
    const existing = this.docChunks.get(entry.documentId) ?? [];
    existing.push(entry.chunkId);
    this.docChunks.set(entry.documentId, existing);
  }

  getEntry(chunkId: string): IndexEntry | null {
    return this.entries.get(chunkId) ?? null;
  }

  getDocumentChunks(docId: string): IndexEntry[] {
    return (this.docChunks.get(docId) ?? [])
      .map(id => this.entries.get(id))
      .filter((e): e is IndexEntry => e !== undefined);
  }

  getAllEntries(): IndexEntry[] {
    return Array.from(this.entries.values());
  }

  size(): number {
    return this.entries.size;
  }
}

// ─── Singleton: EmbeddingCache ───────────────────────────────────────────

class EmbeddingCache {
  private cache: Map<string, number[]> = new Map();
  private static instance: EmbeddingCache | null = null;

  private constructor() {}

  static getInstance(): EmbeddingCache {
    if (!EmbeddingCache.instance) {
      EmbeddingCache.instance = new EmbeddingCache();
    }
    return EmbeddingCache.instance;
  }

  get(key: string): number[] | null {
    return this.cache.get(key) ?? null;
  }

  set(key: string, vec: number[]): void {
    this.cache.set(key, vec);
  }

  size(): number {
    return this.cache.size;
  }
}

// ─── Embedding Generator ─────────────────────────────────────────────────

function generateEmbedding(text: string): number[] {
  const cached = EmbeddingCache.getInstance().get(text);
  if (cached) return cached;

  let seed = 0;
  for (let i = 0; i < text.length; i++) seed = ((seed << 5) - seed) + text.charCodeAt(i);

  const vec = new Array(384);
  for (let i = 0; i < 384; i++) {
    vec[i] = (Math.sin(seed * (i + 1) * 0.1) * 0.5 + 0.5) * 2 - 1;
  }

  EmbeddingCache.getInstance().set(text, vec);
  return vec;
}

function cosineSimilarity(a: number[], b: number[]): number {
  const dim = Math.min(a.length, b.length);
  let dot = 0, normA = 0, normB = 0;
  for (let i = 0; i < dim; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  return dot / (Math.sqrt(normA) * Math.sqrt(normB) + 1e-10);
}

// ─── Template Method: IngestionPipeline ──────────────────────────────────

abstract class IngestionPipeline {
  protected decorators: DocumentDecorator[] = [];

  constructor(
    protected ingestionStrategy: IngestionStrategy,
    protected chunkingStrategy: ChunkingStrategy,
    protected validationChain: DocumentValidationChain,
    protected notifier: IndexProgressNotifier
  ) {}

  addDecorator(decorator: DocumentDecorator): void {
    this.decorators.push(decorator);
  }

  run(filePath: string, rawContent: string): Document {
    console.log(`[PIPELINE] Starting ingestion for ${filePath}`);

    const validationResult = this.validate(filePath, rawContent);
    if (!validationResult.valid) {
      for (const err of validationResult.errors) this.notifier.notifyError(err);
      throw new Error(`Validation failed: ${validationResult.errors[0]}`);
    }

    const extractedText = this.extractText(filePath, rawContent);
    const processedText = this.applyDecorators(extractedText);
    const doc = this.createDocument(filePath, rawContent);
    const chunks = this.chunkText(processedText, doc.id);

    this.notifier.setTotalChunks(chunks.length);
    for (const chunk of chunks) {
      chunk.embedding = generateEmbedding(chunk.text);
      DocumentIndex.getInstance().addEntry({
        chunkId: chunk.id,
        documentId: doc.id,
        documentName: doc.filename,
        text: chunk.text,
        embedding: chunk.embedding,
        chunkIndex: chunk.chunkIndex
      });
      this.notifier.notifyChunkIndexed(chunk);
    }

    this.notifier.notifyDocumentComplete(doc);
    console.log(`[PIPELINE] Completed: ${filePath} (${chunks.length} chunks)`);
    return doc;
  }

  protected validate(filePath: string, content: string): ValidationResult {
    return this.validationChain.validate(filePath, content);
  }

  protected extractText(filePath: string, rawContent: string): string {
    const ext = filePath.split('.').pop()?.toLowerCase() ?? '';
    if (this.ingestionStrategy.canHandle(ext)) {
      return this.ingestionStrategy.extract(filePath, rawContent);
    }
    throw new Error(`No ingestion strategy for: ${ext}`);
  }

  protected applyDecorators(text: string): string {
    let result = text;
    for (const decorator of this.decorators) {
      result = decorator.process(result);
    }
    return result;
  }

  protected createDocument(filePath: string, rawContent: string): Document {
    return {
      id: `doc-${filePath.split('/').pop()}-${Date.now()}`,
      filename: filePath.split('/').pop() ?? filePath,
      filePath,
      format: filePath.split('.').pop() ?? '',
      content: rawContent,
      size: rawContent.length,
      createdAt: new Date()
    };
  }

  protected abstract chunkText(text: string, docId: string): DocumentChunk[];
}

class ConcreteIngestionPipeline extends IngestionPipeline {
  protected chunkText(text: string, docId: string): DocumentChunk[] {
    return this.chunkingStrategy.chunk(text, docId);
  }
}

// ─── Strategy: RetrievalStrategy ─────────────────────────────────────────

interface RetrievalStrategy {
  retrieve(query: QueryConfig): RetrievalResult[];
}

class SimpleRetrieval implements RetrievalStrategy {
  retrieve(query: QueryConfig): RetrievalResult[] {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const results: RetrievalResult[] = [];

    for (const entry of allEntries) {
      if (query.documentFilter && query.documentFilter.length > 0 &&
          !query.documentFilter.includes(entry.documentId)) continue;

      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= query.minScore) {
        results.push({
          entry,
          score,
          excerpt: entry.text.slice(0, 200) + (entry.text.length > 200 ? '...' : '')
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK);
  }
}

class ContextualRetrieval implements RetrievalStrategy {
  constructor(private contextWindow: number = 2) {}

  retrieve(query: QueryConfig): RetrievalResult[] {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const results: RetrievalResult[] = [];

    for (const entry of allEntries) {
      if (query.documentFilter && query.documentFilter.length > 0 &&
          !query.documentFilter.includes(entry.documentId)) continue;

      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= query.minScore) {
        const docChunks = DocumentIndex.getInstance().getDocumentChunks(entry.documentId);
        let contextText = entry.text;
        for (const c of docChunks) {
          if (Math.abs(c.chunkIndex - entry.chunkIndex) <= this.contextWindow &&
              c.chunkId !== entry.chunkId) {
            contextText = c.text + '\n...\n' + contextText;
          }
        }
        results.push({
          entry,
          score,
          excerpt: contextText.slice(0, 500) + (contextText.length > 500 ? '...' : '')
        });
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK);
  }
}

class HierarchicalRetrieval implements RetrievalStrategy {
  retrieve(query: QueryConfig): RetrievalResult[] {
    const queryEmbedding = generateEmbedding(query.text);
    const allEntries = DocumentIndex.getInstance().getAllEntries();
    const docScores = new Map<string, number>();

    for (const entry of allEntries) {
      const score = cosineSimilarity(queryEmbedding, entry.embedding);
      if (score >= query.minScore * 0.7) {
        docScores.set(entry.documentId, Math.max(docScores.get(entry.documentId) ?? 0, score));
      }
    }

    const sortedDocs = Array.from(docScores.entries()).sort((a, b) => b[1] - a[1]);
    const topDocs = sortedDocs.slice(0, 3);
    const results: RetrievalResult[] = [];

    for (const [docId] of topDocs) {
      const chunks = DocumentIndex.getInstance().getDocumentChunks(docId);
      for (const chunk of chunks) {
        const score = cosineSimilarity(queryEmbedding, chunk.embedding);
        if (score >= query.minScore) {
          results.push({
            entry: chunk,
            score,
            excerpt: chunk.text.slice(0, 200) + '...'
          });
        }
      }
    }

    results.sort((a, b) => b.score - a.score);
    return results.slice(0, query.topK);
  }
}

// ─── Facade: DocumentAssistant ───────────────────────────────────────────

class DocumentAssistant {
  private queryCounter = 0;

  constructor(
    private pipeline: IngestionPipeline,
    private retrieval: RetrievalStrategy,
    private notifier: IndexProgressNotifier
  ) {}

  private generateAnswer(question: string, context: RetrievalResult[]): string {
    if (context.length === 0) {
      return "I couldn't find any relevant information in your documents to answer this question.";
    }

    let answer = "Based on your documents, here's what I found:\n\n";
    for (let i = 0; i < Math.min(3, context.length); i++) {
      answer += `• From "${context[i].entry.documentName}": `;
      answer += context[i].excerpt.slice(0, 150) + '\n\n';
    }
    answer += `The most relevant passage was from "${context[0].entry.documentName}" with a relevance score of ${context[0].score.toFixed(3)}.`;
    return answer;
  }

  query(question: string): Answer {
    console.log(`[ASSISTANT] Processing query: "${question}"`);

    const q: QueryConfig = { text: question, topK: 5, minScore: 0.5 };
    const results = this.retrieval.retrieve(q);

    const answer: Answer = {
      queryId: `query-${this.queryCounter++}`,
      text: this.generateAnswer(question, results),
      citations: results.map(r => ({
        documentName: r.entry.documentName,
        excerpt: r.excerpt,
        chunkIndex: r.entry.chunkIndex,
        relevanceScore: r.score
      })),
      supportingChunks: results
    };

    return answer;
  }

  ingestDocument(filePath: string, content: string): Document {
    return this.pipeline.run(filePath, content);
  }

  ingestDocumentAsync(filePath: string, content: string): void {
    setTimeout(() => {
      try { this.ingestDocument(filePath, content); }
      catch (e) { this.notifier.notifyError((e as Error).message); }
    }, 0);
  }

  searchDocuments(query: string): RetrievalResult[] {
    return this.retrieval.retrieve({ text: query, topK: 10, minScore: 0.3 });
  }

  compareDocs(docIdA: string, docIdB: string): DocumentDiff {
    const diff: DocumentDiff = { documentA: docIdA, documentB: docIdB, addedSections: [], removedSections: [], modifiedSections: [] };
    const chunksA = DocumentIndex.getInstance().getDocumentChunks(docIdA);
    const chunksB = DocumentIndex.getInstance().getDocumentChunks(docIdB);

    if (chunksA.length !== chunksB.length) {
      diff.addedSections.push(`Document B has ${chunksB.length} chunks vs ${chunksA.length} in Document A`);
    }

    const textsA = new Set(chunksA.map(c => c.text));
    for (const chunk of chunksB) {
      if (!textsA.has(chunk.text)) {
        diff.addedSections.push(`New section in B: ${chunk.text.slice(0, 100)}`);
      }
    }

    return diff;
  }

  submitFeedback(queryId: string, thumbsUp: boolean, correctedAnswer?: string): void {
    console.log(`[FEEDBACK] Query ${queryId}: ${thumbsUp ? 'THUMBS UP' : 'THUMBS DOWN'}`);
    if (correctedAnswer) console.log(`[FEEDBACK] Correction: ${correctedAnswer}`);
  }
}

// ─── Demo ───────────────────────────────────────────────────────────────

function main(): void {
  const validationChain = new DocumentValidationChain();
  validationChain.addRule(new FormatCheckRule());
  validationChain.addRule(new VirusScanRule());
  validationChain.addRule(new SizeCheckRule(10_000_000));
  validationChain.addRule(new ContentFilterRule());

  const ingestionStrategy: IngestionStrategy = new MarkdownIngestion();
  const chunkingStrategy: ChunkingStrategy = new SemanticChunking();
  const notifier = new IndexProgressNotifier();

  const pipeline = new ConcreteIngestionPipeline(ingestionStrategy, chunkingStrategy, validationChain, notifier);
  pipeline.addDecorator(new PIIRedactionDecorator());

  const retrieval: RetrievalStrategy = new ContextualRetrieval(2);
  const assistant = new DocumentAssistant(pipeline, retrieval, notifier);

  console.log('\n=== Ingestion Phase ===\n');

  const doc1 = assistant.ingestDocument('notes/project-plan.md',
    `# Project Plan 2026\n\n## Overview\nThis project aims to build a next-generation AI assistant for document management.\nThe system will support multiple file formats and provide semantic search.\n\n## Timeline\n- Q1 2026: Design and prototyping\n- Q2 2026: Core implementation\n- Q3 2026: Beta testing\n- Q4 2026: Production launch\n\n## Team\n- Alice (PM), Bob (Engineer), Charlie (Designer)\nContact: bob@company.com, Phone: 555-123-4567`);

  const doc2 = assistant.ingestDocument('notes/architecture.md',
    `# System Architecture\n\n## Components\n1. **Ingestion Service**: Parses documents in multiple formats\n2. **Chunking Engine**: Splits documents into semantic chunks\n3. **Embedding Service**: Generates vector embeddings for each chunk\n4. **Vector Database**: Stores and indexes embeddings for similarity search\n5. **RAG Pipeline**: Retrieves relevant chunks and synthesizes answers\n\n## Data Flow\nDocument → Ingest → Chunk → Embed → Index → Retrieve → Generate\n\n## Tech Stack\n- C++17 for core engine\n- React for frontend\n- ONNX Runtime for embedding inference`);

  const doc3 = assistant.ingestDocument('notes/security.md',
    `# Security Considerations\n\n## Access Control\n- All documents are encrypted at rest\n- User SSN: 123-45-6789 must be redacted from logs\n- Email: admin@company.com has admin access\n- API keys are rotated every 90 days\n\n## Compliance\n- GDPR compliance: user data deletion within 30 days\n- SOC 2 Type II certification in progress\n- Regular security audits scheduled quarterly\n\n## Incident Response\n1. Detect anomaly\n2. Contain breach\n3. Eradicate threat\n4. Recover services\n5. Post-mortem analysis`);

  console.log('\n=== Query Phase ===\n');

  const answer1 = assistant.query('What is the timeline for the project?');
  console.log('Q: What is the timeline for the project?');
  console.log('A:', answer1.text);
  console.log('Citations:', answer1.citations.length);
  answer1.citations.forEach(c => console.log(`  - ${c.documentName} (score: ${c.relevanceScore.toFixed(3)})`));

  console.log('\n---\n');

  const answer2 = assistant.query('How does the RAG pipeline work?');
  console.log('Q: How does the RAG pipeline work?');
  console.log('A:', answer2.text);

  console.log('\n---\n');

  const answer3 = assistant.query('What security measures are in place?');
  console.log('Q: What security measures are in place?');
  console.log('A:', answer3.text);

  console.log('\n=== Cross-Document Search ===');
  const searchResults = assistant.searchDocuments('encryption and compliance');
  searchResults.forEach(r => console.log(`  [${r.score.toFixed(3)}] ${r.entry.documentName}: ${r.excerpt.slice(0, 80)}...`));

  console.log('\n=== Document Comparison ===');
  const diff = assistant.compareDocs(doc1.id, doc2.id);
  console.log(`Comparing: ${diff.documentA} vs ${diff.documentB}`);
  diff.addedSections.forEach(s => console.log(`  + ${s}`));

  console.log('\n=== Feedback ===');
  assistant.submitFeedback(answer1.queryId, true);
  assistant.submitFeedback(answer2.queryId, false, 'The RAG pipeline retrieves chunks and synthesizes them using an LLM.');

  console.log('\n=== Index Stats ===');
  console.log(`Index entries: ${DocumentIndex.getInstance().size()}`);
}

main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Assistant as DocumentAssistant (Facade)
    participant Chain as DocumentValidationChain (CoR)
    participant Ingest as IngestionStrategy
    participant Chunk as ChunkingStrategy
    participant Decorator as PIIRedactionDecorator
    participant Pipeline as IngestionPipeline (Template)
    participant Index as DocumentIndex (Singleton)
    participant Notifier as IndexProgressNotifier (Observer)
    participant Retriever as RetrievalStrategy

    User->>Assistant: ingestDocument(file)
    Assistant->>Pipeline: run(file)
    Pipeline->>Chain: validate(file)
    Chain->>FormatCheckRule: check(ext)
    Chain->>VirusScanRule: check(content)
    Chain->>SizeCheckRule: check(size)
    Chain->>ContentFilterRule: check(PII)
    Chain-->>Pipeline: ValidationResult
    alt invalid
        Pipeline-->>User: Validation error
    end

    Pipeline->>Ingest: extract(file)
    Ingest-->>Pipeline: plain text
    Pipeline->>Decorator: process(text)
    Decorator->>Decorator: redact SSN/email/phone
    Decorator-->>Pipeline: sanitized text

    Pipeline->>Chunk: chunk(text, docId)
    Chunk-->>Pipeline: list of DocumentChunk

    loop for each chunk
        Pipeline->>Pipeline: generateEmbedding(chunk)
        Pipeline->>Index: addEntry(entry)
        Pipeline->>Notifier: notifyChunkIndexed(chunk)
    end

    Notifier-->>User: progress updates
    Pipeline-->>Assistant: Document
    Assistant-->>User: doc metadata

    User->>Assistant: query("What is the timeline?")
    Assistant->>Retriever: retrieve(query)
    Retriever->>Retriever: embed(query)
    Retriever->>Index: getAllEntries()
    Retriever->>Retriever: cosine similarity
    Retriever-->>Assistant: top-K RetrievalResults
    Assistant->>Assistant: synthesize answer with citations
    Assistant-->>User: Answer with citations

    User->>Assistant: submitFeedback(queryId, thumbsUp)
    Assistant-->>User: feedback recorded
```

## Extensibility

- **New file format**: Implement `IngestionStrategy` with `canHandle()` and `extract()` — add to pipeline
- **New chunking algorithm**: Implement `ChunkingStrategy` interface — swap in pipeline constructor
- **New decorator**: Implement `DocumentDecorator` — add to pipeline decorator chain
- **New validation rule**: Extend `ValidationRule` — add to `DocumentValidationChain`
- **New retrieval strategy**: Implement `RetrievalStrategy` — swap in assistant constructor
- **LLM integration**: Replace the template-based `generateAnswer()` with an actual LLM call
- **Persistence**: Add SQLite/Postgres backend for `DocumentIndex` and `EmbeddingCache`
- **Streaming ingestion**: Add async pipeline with progress events via `IndexProgressNotifier`
- **Feedback loop**: Use user feedback to tune embedding weights or re-rank results via RL
- **Document versioning**: Track document versions and diff against historical snapshots
