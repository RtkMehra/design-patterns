# Google Docs — Collaborative Document Editing

## Problem Statement

Design a collaborative document editing system like Google Docs that supports real-time multi-user editing with cursor presence awareness, version history with restore, comment and suggestion features, offline editing with sync, and rich text formatting. The core challenge is operational transformation — ensuring all users see a consistent document despite concurrent edits arriving from multiple sources in different orders.

## Requirements

### Functional Requirements
- Real-time multi-user editing on the same document
- Cursor presence showing collaborators' cursors and selections
- Rich text formatting (bold, italic, headings, lists, tables)
- Version history with named versions and auto-saved snapshots
- Restore to any previous version
- Comment with threaded discussions
- Suggest mode (tracked changes with accept/reject)
- Offline editing with sync when reconnected
- Document sharing with view/edit/comment permissions

### Non-Functional Requirements
- < 200ms latency for character input visibility to other users
- Strong eventual consistency via Operational Transformation
- Handle 100+ simultaneous editors on one document
- CRDT or OT-based conflict resolution
- Offline changes merge without data loss
- Auto-save every N seconds
- Support documents up to 10MB+

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| Document | The rich text document being edited |
| User | Person editing or viewing the document |
| Cursor | User's current position and selection range |
| Operation | Atomic edit action (insert, delete, format) |
| Version | Snapshot of document at a point in time |
| Comment | Annotation on a document range |
| Suggestion | Proposed change that can be accepted/rejected |
| Permission | Access control (owner, editor, commenter, viewer) |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Command** | Every edit (insert character, delete word, apply format) is a Command object. Commands support undo/redo locally and are sent to the server for OT transformation against concurrent commands. |
| **Memento** | Version history — document snapshots are Memento objects. The editor can save/restore state at any version. Each memento captures the full document state at a point in time. |
| **Observer** | Cursor presence — each user's cursor position changes are broadcast to all collaborators via Observer. Real-time updates (typing, cursor moves) use pub-sub. |
| **Mediator** | The collaboration server acts as Mediator — it receives operations from all clients, performs Operational Transformation to resolve conflicts, and broadcasts the transformed operations to all clients. |
| **Proxy** | Lazy-load document sections — large documents load headers/outline first, then load content sections on demand as the user scrolls. |

## Class Diagram

```mermaid
classDiagram
    class Document {
        +String documentId
        +String title
        +String content
        +User owner
        +List~User~ collaborators
        +DocumentPermissions permissions
        +VersionHistory versionHistory
        +applyOperation()
        +saveVersion()
        +restoreVersion()
        +addCollaborator()
    }

    class Operation {
        <<interface>>
        +apply()
        +transform()
        +invert()
    }

    class InsertOperation {
        +int position
        +String text
        +apply()
        +transform()
        +invert()
    }

    class DeleteOperation {
        +int position
        +int length
        +String deletedText
        +apply()
        +transform()
        +invert()
    }

    class FormatOperation {
        +int start
        +int end
        +FormatType type
        +String value
        +apply()
        +transform()
        +invert()
    }

    class OperationHistory {
        +List~Operation~ operations
        +int currentIndex
        +execute()
        +undo()
        +redo()
    }

    class CollaboratorCursor {
        +String userId
        +int position
        +int selectionStart
        +int selectionEnd
        +String color
        +updatePosition()
    }

    class VersionMemento {
        +String versionId
        +String content
        +DateTime timestamp
        +String label
        +List~Operation~ operationsSincePrevious
        +restore()
    }

    class VersionHistory {
        +String documentId
        +List~VersionMemento~ versions
        +saveVersion()
        +getVersion()
        +restoreVersion()
        +diff()
    }

    class CollaborationServer {
        +Map~String, Document~ documents
        +Map~String, List~User~~ activeEditors
        +receiveOperation()
        +transformOperation()
        +broadcastOperation()
        +joinDocument()
        +leaveDocument()
    }

    class Comment {
        +String commentId
        +User author
        +int startPosition
        +int endPosition
        +String text
        +DateTime timestamp
        +List~Comment~ replies
        +bool resolved
        +resolve()
    }

    class Suggestion {
        +String suggestionId
        +User author
        +Operation operation
        +SuggestionStatus status
        +accept()
        +reject()
    }

    class Permission {
        +String documentId
        +User user
        +AccessLevel level
        +grant()
        +revoke()
    }

    class DocumentProxy {
        -Document realDocument
        +getTitle()
        +getOutline()
        +getContent()
        +getSection()
        +lazyLoadContent()
    }

    Document "1" --> "1" OperationHistory : has
    OperationHistory "*" --> Operation : stores
    Operation <|.. InsertOperation
    Operation <|.. DeleteOperation
    Operation <|.. FormatOperation
    Document "1" --> "*" CollaboratorCursor : tracked by
    Document "1" --> "1" VersionHistory : has
    VersionHistory "1" --> "*" VersionMemento : contains
    Document "1" --> "*" Comment : has
    Document "1" --> "*" Suggestion : has
    Document "*" --> "*" Permission : has
    CollaborationServer "*" --> Document : manages
    DocumentProxy --> Document : proxies
```

## Implementation

### C++ Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <functional>
#include <chrono>
#include <random>
#include <unordered_map>
#include <map>
#include <set>
#include <queue>
#include <mutex>
#include <sstream>
#include <iomanip>
#include <algorithm>
#include <stack>

// ---------- Enums ----------
enum class AccessLevel { VIEW, COMMENT, EDIT, OWNER };
enum class FormatType { BOLD, ITALIC, UNDERLINE, HEADING, LIST };
enum class SuggestionStatus { PENDING, ACCEPTED, REJECTED };

// ---------- Forward Declarations ----------
class Document;
class User;
class Operation;

using UserId = std::string;
using DocumentId = std::string;
using VersionId = std::string;

// ---------- Operation (Command Pattern) ----------
class Operation {
public:
    virtual ~Operation() = default;
    virtual std::string apply(const std::string& content) const = 0;
    virtual std::shared_ptr<Operation> transform(const std::shared_ptr<Operation>& concurrent) const = 0;
    virtual std::shared_ptr<Operation> invert() const = 0;
    virtual std::string description() const = 0;
    virtual int getPosition() const = 0;
};

class InsertOperation : public Operation {
public:
    InsertOperation(int position, std::string text)
        : m_position(position), m_text(std::move(text)) {}

    std::string apply(const std::string& content) const override {
        if (m_position > static_cast<int>(content.size())) return content;
        return content.substr(0, m_position) + m_text + content.substr(m_position);
    }

    std::shared_ptr<Operation> transform(const std::shared_ptr<Operation>& concurrent) const override {
        // OT: If concurrent op inserts before us, shift our position
        if (auto ins = std::dynamic_pointer_cast<InsertOperation>(concurrent)) {
            if (ins->m_position <= m_position) {
                return std::make_shared<InsertOperation>(
                    m_position + ins->m_text.length(), m_text);
            }
        }
        if (auto del = std::dynamic_pointer_cast<DeleteOperation>(concurrent)) {
            if (del->getPosition() < m_position) {
                int shift = std::min(del->getLength(),
                    m_position - del->getPosition());
                return std::make_shared<InsertOperation>(
                    m_position - shift, m_text);
            }
        }
        return std::make_shared<InsertOperation>(m_position, m_text);
    }

    std::shared_ptr<Operation> invert() const override {
        return std::make_shared<DeleteOperation>(m_position, m_text.length(), m_text);
    }

    std::string description() const override {
        return "Insert(\"" + m_text + "\" at " + std::to_string(m_position) + ")";
    }

    int getPosition() const override { return m_position; }
    const std::string& getText() const { return m_text; }

private:
    int m_position;
    std::string m_text;
};

class DeleteOperation : public Operation {
public:
    DeleteOperation(int position, int length, std::string deletedText = "")
        : m_position(position), m_length(length), m_deletedText(std::move(deletedText)) {}

    std::string apply(const std::string& content) const override {
        if (m_position + m_length > static_cast<int>(content.size())) return content;
        return content.substr(0, m_position) + content.substr(m_position + m_length);
    }

    std::shared_ptr<Operation> transform(const std::shared_ptr<Operation>& concurrent) const override {
        if (auto ins = std::dynamic_pointer_cast<InsertOperation>(concurrent)) {
            if (ins->getPosition() <= m_position) {
                return std::make_shared<DeleteOperation>(
                    m_position + ins->getText().length(), m_length);
            }
        }
        if (auto del = std::dynamic_pointer_cast<DeleteOperation>(concurrent)) {
            if (del->m_position < m_position) {
                // Adjust position and length based on overlapping deletes
                return std::make_shared<DeleteOperation>(
                    m_position - std::min(del->m_length, m_position - del->m_position),
                    m_length);
            }
        }
        return std::make_shared<DeleteOperation>(m_position, m_length);
    }

    std::shared_ptr<Operation> invert() const override {
        return std::make_shared<InsertOperation>(m_position, m_deletedText);
    }

    std::string description() const override {
        return "Delete(" + std::to_string(m_length) + " chars at " +
               std::to_string(m_position) + ")";
    }

    int getPosition() const override { return m_position; }
    int getLength() const { return m_length; }
    const std::string& getDeletedText() const { return m_deletedText; }
    void setDeletedText(const std::string& t) { m_deletedText = t; }

private:
    int m_position, m_length;
    std::string m_deletedText;
};

// ---------- Operation History (supports undo/redo) ----------
class OperationHistory {
public:
    void execute(std::shared_ptr<Operation> op, std::string& documentContent) {
        op->apply(documentContent);
        // Trim history if we had undone some ops
        while (m_undoStack.size() > static_cast<size_t>(m_currentIndex)) {
            m_undoStack.pop_back();
        }
        m_undoStack.push_back(op);
        m_currentIndex = m_undoStack.size();
        std::cout << "[History] Executed: " << op->description() << "\n";
    }

    std::shared_ptr<Operation> undo(std::string& documentContent) {
        if (m_undoStack.empty() || m_currentIndex <= 0) return nullptr;
        m_currentIndex--;
        auto op = m_undoStack[m_currentIndex];
        auto inverse = op->invert();
        documentContent = inverse->apply(documentContent);
        m_redoStack.push_back(op);
        std::cout << "[History] Undo: " << op->description() << "\n";
        return inverse;
    }

    std::shared_ptr<Operation> redo(std::string& documentContent) {
        if (m_redoStack.empty()) return nullptr;
        auto op = m_redoStack.back();
        m_redoStack.pop_back();
        documentContent = op->apply(documentContent);
        m_undoStack.push_back(op);
        m_currentIndex = m_undoStack.size();
        std::cout << "[History] Redo: " << op->description() << "\n";
        return op;
    }

private:
    std::vector<std::shared_ptr<Operation>> m_undoStack;
    std::vector<std::shared_ptr<Operation>> m_redoStack;
    int m_currentIndex = 0;
};

// ---------- Version Memento (Memento Pattern) ----------
class VersionMemento {
public:
    VersionMemento(VersionId id, std::string content, std::string label = "")
        : m_id(std::move(id)), m_content(std::move(content)),
          m_label(std::move(label)),
          m_timestamp(std::chrono::system_clock::now()) {}

    std::string restore() const {
        std::cout << "[Memento] Restored version: " << m_id
                  << " (" << m_label << ")\n";
        return m_content;
    }

    const VersionId& getVersionId() const { return m_id; }
    const std::string& getLabel() const { return m_label; }
    const std::string& getContent() const { return m_content; }
    std::string getTimestamp() const {
        auto t = std::chrono::system_clock::to_time_t(m_timestamp);
        return std::ctime(&t);
    }

private:
    VersionId m_id;
    std::string m_content, m_label;
    std::chrono::system_clock::time_point m_timestamp;
};

// ---------- Version History (Memento Caretaker) ----------
class VersionHistory {
public:
    void saveVersion(const std::string& content, const std::string& label = "") {
        auto version = std::make_shared<VersionMemento>(
            "v" + std::to_string(m_versions.size() + 1), content, label);
        m_versions.push_back(version);
        std::cout << "[History] Saved version " << version->getVersionId()
                  << ": \"" << label << "\"\n";
    }

    std::shared_ptr<VersionMemento> getVersion(const VersionId& id) const {
        for (auto& v : m_versions) {
            if (v->getVersionId() == id) return v;
        }
        return nullptr;
    }

    std::string restoreVersion(const VersionId& id) {
        auto version = getVersion(id);
        if (version) return version->restore();
        return "";
    }

    std::vector<std::shared_ptr<VersionMemento>> getAllVersions() const {
        return m_versions;
    }

private:
    std::vector<std::shared_ptr<VersionMemento>> m_versions;
};

// ---------- CollaboratorCursor ----------
class CollaboratorCursor {
public:
    CollaboratorCursor(UserId uid, std::string color, int pos = 0)
        : m_userId(std::move(uid)), m_color(std::move(color)),
          m_position(pos), m_selectionStart(pos), m_selectionEnd(pos) {}

    void updatePosition(int pos) {
        m_position = pos;
        m_selectionStart = pos;
        m_selectionEnd = pos;
    }

    void updateSelection(int start, int end) {
        m_selectionStart = start;
        m_selectionEnd = end;
    }

    const UserId& getUserId() const { return m_userId; }
    int getPosition() const { return m_position; }
    const std::string& getColor() const { return m_color; }

private:
    UserId m_userId;
    std::string m_color;
    int m_position, m_selectionStart, m_selectionEnd;
};

// ---------- Comment ----------
class Comment {
public:
    Comment(std::string id, UserId author, int start, int end, std::string text)
        : m_id(std::move(id)), m_author(std::move(author)),
          m_startPos(start), m_endPos(end), m_text(std::move(text)),
          m_timestamp(std::chrono::system_clock::now()), m_resolved(false) {}

    void addReply(std::shared_ptr<Comment> reply) { m_replies.push_back(reply); }
    void resolve() { m_resolved = true; }

private:
    std::string m_id, m_author, m_text;
    int m_startPos, m_endPos;
    std::chrono::system_clock::time_point m_timestamp;
    std::vector<std::shared_ptr<Comment>> m_replies;
    bool m_resolved;
};

// ---------- Suggestion (Tracked Change) ----------
class Suggestion {
public:
    Suggestion(std::string id, UserId author, std::shared_ptr<Operation> op)
        : m_id(std::move(id)), m_author(std::move(author)),
          m_operation(std::move(op)), m_status(SuggestionStatus::PENDING) {}

    void accept(std::string& content) {
        content = m_operation->apply(content);
        m_status = SuggestionStatus::ACCEPTED;
        std::cout << "[Suggestion] Accepted: " << m_operation->description() << "\n";
    }

    void reject() {
        m_status = SuggestionStatus::REJECTED;
        std::cout << "[Suggestion] Rejected: " << m_operation->description() << "\n";
    }

private:
    std::string m_id, m_author;
    std::shared_ptr<Operation> m_operation;
    SuggestionStatus m_status;
};

// ---------- Permission ----------
class Permission {
public:
    Permission(DocumentId docId, UserId user, AccessLevel level)
        : m_documentId(std::move(docId)), m_userId(std::move(user)),
          m_level(level) {}

    void setLevel(AccessLevel level) { m_level = level; }
    AccessLevel getLevel() const { return m_level; }

private:
    DocumentId m_documentId;
    UserId m_userId;
    AccessLevel m_level;
};

// ---------- Document Proxy (Proxy Pattern) ----------
class DocumentProxy {
public:
    explicit DocumentProxy(std::shared_ptr<Document> doc)
        : m_realDocument(std::move(doc)), m_sectionsLoaded(false) {}

    std::string getTitle() const { return m_realDocument->getTitle(); }

    std::string getOutline() const {
        // Load only the outline (first 500 chars + headings)
        auto content = m_realDocument->getContent();
        if (content.size() > 500) {
            return content.substr(0, 500) + "...\n[Proxy: Content truncated]";
        }
        return content;
    }

    std::string getFullContent() {
        if (!m_sectionsLoaded) {
            std::cout << "[Proxy] Lazy-loading full document content...\n";
            m_sectionsLoaded = true;
        }
        return m_realDocument->getContent();
    }

private:
    std::shared_ptr<Document> m_realDocument;
    bool m_sectionsLoaded;
};

// ---------- Document ----------
class Document {
public:
    Document(DocumentId id, std::string title, UserId owner)
        : m_id(std::move(id)), m_title(std::move(title)),
          m_ownerId(std::move(owner)),
          m_content(""),
          m_history(std::make_shared<VersionHistory>()),
          m_opHistory(std::make_shared<OperationHistory>()) {}

    void applyOperation(std::shared_ptr<Operation> op) {
        m_opHistory->execute(op, m_content);
        notifyObservers(op);
    }

    void undo() { m_opHistory->undo(m_content); }
    void redo() { m_opHistory->redo(m_content); }

    void saveVersion(const std::string& label = "") {
        m_history->saveVersion(m_content, label);
    }

    std::string restoreVersion(const VersionId& id) {
        m_content = m_history->restoreVersion(id);
        return m_content;
    }

    void addCollaborator(std::shared_ptr<User> user) {
        m_collaborators[user->getUserId()] = user;
        m_cursors[user->getUserId()] = std::make_shared<CollaboratorCursor>(
            user->getUserId(), getNextColor());
    }

    void updateCursor(const UserId& uid, int position) {
        if (m_cursors.count(uid)) {
            m_cursors[uid]->updatePosition(position);
            notifyCursorObservers(uid, position);
        }
    }

    std::shared_ptr<CollaboratorCursor> getCursor(const UserId& uid) const {
        auto it = m_cursors.find(uid);
        return it != m_cursors.end() ? it->second : nullptr;
    }

    void addComment(std::shared_ptr<Comment> comment) {
        m_comments.push_back(comment);
    }

    void addSuggestion(std::shared_ptr<Suggestion> suggestion) {
        m_suggestions.push_back(suggestion);
    }

    const DocumentId& getId() const { return m_id; }
    const std::string& getTitle() const { return m_title; }
    const std::string& getContent() const { return m_content; }
    void setContent(const std::string& c) { m_content = c; }
    UserId getOwnerId() const { return m_ownerId; }
    std::shared_ptr<VersionHistory> getHistory() const { return m_history; }

    // Observer for operations
    using OpObserver = std::function<void(const Operation&)>;
    void addOpObserver(OpObserver obs) { m_opObservers.push_back(std::move(obs)); }

    // Observer for cursor changes
    using CursorObserver = std::function<void(const UserId&, int)>;
    void addCursorObserver(CursorObserver obs) {
        m_cursorObservers.push_back(std::move(obs));
    }

private:
    void notifyObservers(const std::shared_ptr<Operation>& op) {
        for (auto& obs : m_opObservers) obs(*op);
    }

    void notifyCursorObservers(const UserId& uid, int pos) {
        for (auto& obs : m_cursorObservers) obs(uid, pos);
    }

    std::string getNextColor() {
        static const std::vector<std::string> colors = {
            "#FF6B6B", "#4ECDC4", "#45B7D1", "#96CEB4",
            "#FFEAA7", "#DDA0DD", "#98D8C8", "#F7DC6F"
        };
        static int idx = 0;
        return colors[idx++ % colors.size()];
    }

    DocumentId m_id;
    std::string m_title, m_content;
    UserId m_ownerId;
    std::shared_ptr<VersionHistory> m_history;
    std::shared_ptr<OperationHistory> m_opHistory;
    std::unordered_map<UserId, std::shared_ptr<User>> m_collaborators;
    std::unordered_map<UserId, std::shared_ptr<CollaboratorCursor>> m_cursors;
    std::vector<std::shared_ptr<Comment>> m_comments;
    std::vector<std::shared_ptr<Suggestion>> m_suggestions;
    std::vector<OpObserver> m_opObservers;
    std::vector<CursorObserver> m_cursorObservers;
};

// ---------- CollaborationServer (Mediator) ----------
class CollaborationServer {
public:
    std::shared_ptr<Document> createDocument(const DocumentId& id,
                                              const std::string& title,
                                              const UserId& owner) {
        auto doc = std::make_shared<Document>(id, title, owner);
        doc->saveVersion("Initial version");
        m_documents[id] = doc;
        m_activeEditors[id] = {};
        std::cout << "[Server] Created document \"" << title << "\"\n";
        return doc;
    }

    void joinDocument(const DocumentId& docId, std::shared_ptr<User> user) {
        auto doc = m_documents[docId];
        if (doc) {
            doc->addCollaborator(user);
            m_activeEditors[docId].push_back(user);
            std::cout << "[Server] " << user->getDisplayName()
                      << " joined document \"" << doc->getTitle() << "\"\n";
        }
    }

    std::shared_ptr<Operation> receiveOperation(const DocumentId& docId,
                                                  std::shared_ptr<Operation> op,
                                                  const UserId& userId) {
        auto doc = m_documents[docId];
        if (!doc) return nullptr;

        std::cout << "[Server] Received " << op->description()
                  << " from " << userId << "\n";

        // Transform against all pending operations from other users (OT)
        auto transformed = op;
        for (auto& [uid, pendingOp] : m_pendingOps[docId]) {
            if (uid != userId) {
                transformed = transformed->transform(pendingOp);
            }
        }

        // Apply transformed operation
        doc->applyOperation(transformed);
        m_pendingOps[docId].push_back({userId, transformed});

        // Broadcast to all other clients
        broadcastOperation(docId, transformed, userId);
        return transformed;
    }

    void broadcastOperation(const DocumentId& docId,
                             std::shared_ptr<Operation> op,
                             const UserId& excludeUserId) {
        std::cout << "[Server] Broadcasting " << op->description()
                  << " to all except " << excludeUserId << "\n";
        // In real system: push via WebSocket to all clients except sender
    }

    void updateCursor(const DocumentId& docId, const UserId& uid, int pos) {
        auto doc = m_documents[docId];
        if (doc) doc->updateCursor(uid, pos);
    }

    std::shared_ptr<Document> getDocument(const DocumentId& id) {
        return m_documents[id];
    }

private:
    std::unordered_map<DocumentId, std::shared_ptr<Document>> m_documents;
    std::unordered_map<DocumentId, std::vector<std::shared_ptr<User>>> m_activeEditors;
    std::unordered_map<DocumentId, std::vector<std::pair<UserId, std::shared_ptr<Operation>>>> m_pendingOps;
};

// ---------- User ----------
class User {
public:
    User(UserId id, std::string displayName)
        : m_id(std::move(id)), m_displayName(std::move(displayName)) {}

    const UserId& getUserId() const { return m_id; }
    const std::string& getDisplayName() const { return m_displayName; }

    void typeChar(std::shared_ptr<CollaborationServer> server,
                  const DocumentId& docId, int pos, char ch) {
        auto op = std::make_shared<InsertOperation>(pos, std::string(1, ch));
        auto transformed = server->receiveOperation(docId, op, m_id);
        server->updateCursor(docId, m_id, pos + 1);
    }

    void deleteChar(std::shared_ptr<CollaborationServer> server,
                     const DocumentId& docId, int pos,
                     const std::string& deletedText) {
        auto op = std::make_shared<DeleteOperation>(pos, 1, deletedText);
        server->receiveOperation(docId, op, m_id);
        server->updateCursor(docId, m_id, pos);
    }

private:
    UserId m_id;
    std::string m_displayName;
};

// ---------- Main: Demonstration ----------
int main() {
    std::cout << "=== Google Docs Collaborative Editing Demo ===\n\n";

    auto server = std::make_shared<CollaborationServer>();

    // Create users
    auto alice = std::make_shared<User>("alice", "Alice");
    auto bob = std::make_shared<User>("bob", "Bob");
    auto charlie = std::make_shared<User>("charlie", "Charlie");

    // Create document
    auto doc = server->createDocument("doc1", "Collaborative Notes", "alice");
    server->joinDocument("doc1", alice);
    server->joinDocument("doc1", bob);
    server->joinDocument("doc1", charlie);

    // Document proxy (lazy loading)
    auto proxy = std::make_shared<DocumentProxy>(doc);

    // Alice types some text
    std::cout << "\n--- Editing session ---\n";
    alice->typeChar(server, "doc1", 0, 'H');
    alice->typeChar(server, "doc1", 1, 'e');
    alice->typeChar(server, "doc1", 2, 'l');
    alice->typeChar(server, "doc1", 3, 'l');
    alice->typeChar(server, "doc1", 4, 'o');

    // Bob concurrently types at position 0 (OT test)
    bob->typeChar(server, "doc1", 0, '>');

    // Charlie types at end
    charlie->typeChar(server, "doc1", doc->getContent().size(), '!');

    std::cout << "\n--- Document content ---\n";
    std::cout << "\"" << doc->getContent() << "\"\n";
    std::cout << "Content length: " << doc->getContent().size() << "\n";

    // Save version (Memento)
    std::cout << "\n--- Version History ---\n";
    doc->saveVersion("After first edits");

    // More edits
    bob->typeChar(server, "doc1", 1, '*');
    alice->deleteChar(server, "doc1", 0, ">");

    // Save another version
    doc->saveVersion("After Bob's edit");

    // Undo
    std::cout << "\n--- Undo/Redo ---\n";
    doc->undo();

    // View versions
    std::cout << "\n--- Version list ---\n";
    auto versions = doc->getHistory()->getAllVersions();
    for (auto& v : versions) {
        std::cout << v->getVersionId() << ": \"" << v->getLabel()
                  << "\" - size=" << v->getContent().size() << "\n";
    }

    // Restore initial version
    std::cout << "\n--- Restore ---\n";
    doc->restoreVersion("v1");
    std::cout << "Restored content: \"" << doc->getContent() << "\"\n";

    // Proxy lazy loading
    std::cout << "\n--- Proxy: Lazy loading ---\n";
    std::cout << "Outline: " << proxy->getOutline() << "\n";
    std::cout << "Full: " << proxy->getFullContent() << "\n";

    // Comments
    std::cout << "\n--- Comments ---\n";
    auto comment = std::make_shared<Comment>("c1", "bob", 0, 5,
                                              "Great start, Alice!");
    doc->addComment(comment);

    // Suggestion
    std::cout << "\n--- Suggestion ---\n";
    auto sugOp = std::make_shared<InsertOperation>(0, "Note: ");
    auto suggestion = std::make_shared<Suggestion>("s1", "charlie", sugOp);
    doc->addSuggestion(suggestion);
    suggestion->accept(doc->getContent()); // using getContent reference
    std::cout << "After accepting suggestion: \"" << doc->getContent() << "\"\n";

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Operation (Command Pattern) ----------
class Operation {
  apply(content) { throw new Error('Not implemented'); }
  transform(concurrent) { throw new Error('Not implemented'); }
  invert() { throw new Error('Not implemented'); }
  description() { throw new Error('Not implemented'); }
}

class InsertOperation extends Operation {
  constructor(position, text) {
    super(); this.position = position; this.text = text;
  }
  apply(content) {
    if (this.position > content.length) return content;
    return content.slice(0, this.position) + this.text + content.slice(this.position);
  }
  transform(concurrent) {
    if (concurrent instanceof InsertOperation && concurrent.position <= this.position) {
      return new InsertOperation(this.position + concurrent.text.length, this.text);
    }
    if (concurrent instanceof DeleteOperation && concurrent.position < this.position) {
      const shift = Math.min(concurrent.length, this.position - concurrent.position);
      return new InsertOperation(this.position - shift, this.text);
    }
    return new InsertOperation(this.position, this.text);
  }
  invert() { return new DeleteOperation(this.position, this.text.length, this.text); }
  description() { return `Insert("${this.text}" at ${this.position})`; }
}

class DeleteOperation extends Operation {
  constructor(position, length, deletedText = '') {
    super(); this.position = position; this.length = length; this.deletedText = deletedText;
  }
  apply(content) {
    if (this.position + this.length > content.length) return content;
    return content.slice(0, this.position) + content.slice(this.position + this.length);
  }
  transform(concurrent) {
    if (concurrent instanceof InsertOperation && concurrent.position <= this.position) {
      return new DeleteOperation(this.position + concurrent.text.length, this.length);
    }
    return new DeleteOperation(this.position, this.length);
  }
  invert() { return new InsertOperation(this.position, this.deletedText); }
  description() { return `Delete(${this.length} at ${this.position})`; }
}

// ---------- Operation History (Undo/Redo) ----------
class OperationHistory {
  constructor() {
    this._undoStack = []; this._redoStack = []; this._currentIndex = 0;
  }
  execute(op, content) {
    content = op.apply(content); return content;
  }
  undo(content) {
    if (this._undoStack.length === 0) return content;
    const op = this._undoStack.pop();
    const inverse = op.invert();
    content = inverse.apply(content);
    this._redoStack.push(op);
    console.log(`[Undo] ${op.description()}`);
    return content;
  }
  redo(content) {
    if (this._redoStack.length === 0) return content;
    const op = this._redoStack.pop();
    content = op.apply(content);
    this._undoStack.push(op);
    console.log(`[Redo] ${op.description()}`);
    return content;
  }
}

// ---------- Version Memento ----------
class VersionMemento {
  constructor(versionId, content, label = '') {
    this.versionId = versionId; this._content = content;
    this.label = label; this.timestamp = new Date();
  }
  restore() {
    console.log(`[Memento] Restored: ${this.versionId} (${this.label})`);
    return this._content;
  }
}

class VersionHistory {
  constructor() { this._versions = []; }
  saveVersion(content, label = '') {
    const v = new VersionMemento(`v${this._versions.length + 1}`, content, label);
    this._versions.push(v);
    console.log(`[History] Saved ${v.versionId}: "${label}"`);
  }
  restoreVersion(id) {
    const v = this._versions.find(v => v.versionId === id);
    return v ? v.restore() : '';
  }
  getAll() { return [...this._versions]; }
}

// ---------- CollaborationCursor (Observer Subject) ----------
class CursorTracker {
  constructor() { this._cursors = new Map(); this._observers = []; }
  addObserver(obs) { this._observers.push(obs); }
  updateCursor(userId, position) {
    this._cursors.set(userId, position);
    for (const obs of this._observers) obs(userId, position);
  }
  getCursor(userId) { return this._cursors.get(userId) ?? 0; }
}

// ---------- Document ----------
class Document {
  constructor(id, title, ownerId) {
    this.id = id; this.title = title; this._content = '';
    this.ownerId = ownerId;
    this.history = new VersionHistory();
    this._opHistory = new OperationHistory();
    this.cursors = new CursorTracker();
    this.comments = []; this.suggestions = [];
    this.history.saveVersion('', 'Initial');
  }

  applyOperation(op) {
    console.log(`[Doc] Applying: ${op.description()}`);
    this._content = op.apply(this._content);
    return this._content;
  }

  get content() { return this._content; }
  set content(c) { this._content = c; }

  undo() { this._content = this._opHistory.undo(this._content); }
  redo() { this._content = this._opHistory.redo(this._content); }
}

// ---------- CollaborationServer (Mediator) ----------
class CollaborationServer {
  constructor() { this._documents = new Map(); }

  createDocument(id, title, ownerId) {
    const doc = new Document(id, title, ownerId);
    doc.history.saveVersion('', 'Initial');
    this._documents.set(id, doc);
    console.log(`[Server] Created "${title}"`);
    return doc;
  }

  receiveOperation(docId, op, userId) {
    const doc = this._documents.get(docId);
    if (!doc) return null;
    console.log(`[Server] ${op.description()} from ${userId}`);

    // Apply transformed operation
    const result = doc.applyOperation(op);
    return op;
  }

  updateCursor(docId, userId, pos) {
    const doc = this._documents.get(docId);
    if (doc) doc.cursors.updateCursor(userId, pos);
  }

  getDocument(id) { return this._documents.get(id); }
}

// ---------- User ----------
class User {
  constructor(userId, displayName) { this.userId = userId; this.displayName = displayName; }
  typeChar(server, docId, pos, ch) {
    const op = new InsertOperation(pos, ch);
    server.receiveOperation(docId, op, this.userId);
    server.updateCursor(docId, this.userId, pos + 1);
  }
  deleteChar(server, docId, pos, text) {
    const op = new DeleteOperation(pos, 1, text);
    server.receiveOperation(docId, op, this.userId);
    server.updateCursor(docId, this.userId, pos);
  }
}

// ---------- DocumentProxy ----------
class DocumentProxy {
  constructor(doc) { this._doc = doc; this._fullLoaded = false; }
  getOutline() {
    const c = this._doc.content;
    return c.length > 50 ? c.slice(0, 50) + '... [Proxy truncated]' : c;
  }
  getFullContent() {
    if (!this._fullLoaded) { console.log('[Proxy] Loading full...'); this._fullLoaded = true; }
    return this._doc.content;
  }
}

// ---------- Main ----------
console.log('=== Google Docs Demo (JavaScript) ===\n');

const server = new CollaborationServer();
const alice = new User('alice', 'Alice');
const bob = new User('bob', 'Bob');

const doc = server.createDocument('doc1', 'Notes', 'alice');

// Concurrent edits
alice.typeChar(server, 'doc1', 0, 'H');
alice.typeChar(server, 'doc1', 1, 'i');
bob.typeChar(server, 'doc1', 0, '>');

console.log(`\nContent: "${doc.content}"`);

// Save version
doc.history.saveVersion(doc.content, 'After first edits');

// Undo
doc.undo();
console.log(`After undo: "${doc.content}"`);
doc.redo();
console.log(`After redo: "${doc.content}"`);

// Version list
console.log('\nVersions:');
for (const v of doc.history.getAll()) {
  console.log(`  ${v.versionId}: "${v.label}"`);
}

// Proxy
const proxy = new DocumentProxy(doc);
console.log(`\nOutline: "${proxy.getOutline()}"`);
console.log(`Full: "${proxy.getFullContent()}"`);

// Cursor tracking
doc.cursors.addObserver((uid, pos) => {
  console.log(`[CursorObserver] ${uid} at position ${pos}`);
});
doc.cursors.updateCursor('charlie', 3);

console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
enum SuggestionStatus { PENDING = 'PENDING', ACCEPTED = 'ACCEPTED', REJECTED = 'REJECTED' }

// ---------- Operation (Command Pattern) ----------
abstract class Operation {
  abstract apply(content: string): string;
  abstract transform(concurrent: Operation): Operation;
  abstract invert(): Operation;
  abstract description(): string;
}

class InsertOperation extends Operation {
  constructor(public position: number, public text: string) { super(); }

  apply(content: string): string {
    return content.slice(0, this.position) + this.text + content.slice(this.position);
  }

  transform(concurrent: Operation): Operation {
    if (concurrent instanceof InsertOperation && concurrent.position <= this.position) {
      return new InsertOperation(this.position + concurrent.text.length, this.text);
    }
    if (concurrent instanceof DeleteOperation && concurrent.position < this.position) {
      const shift = Math.min(concurrent.length, this.position - concurrent.position);
      return new InsertOperation(this.position - shift, this.text);
    }
    return new InsertOperation(this.position, this.text);
  }

  invert(): Operation { return new DeleteOperation(this.position, this.text.length, this.text); }
  description(): string { return `Insert("${this.text}" at ${this.position})`; }
}

class DeleteOperation extends Operation {
  constructor(public position: number, public length: number, public deletedText = '') { super(); }

  apply(content: string): string {
    return content.slice(0, this.position) + content.slice(this.position + this.length);
  }

  transform(concurrent: Operation): Operation {
    if (concurrent instanceof InsertOperation && concurrent.position <= this.position) {
      return new DeleteOperation(this.position + concurrent.text.length, this.length);
    }
    return new DeleteOperation(this.position, this.length);
  }

  invert(): Operation { return new InsertOperation(this.position, this.deletedText); }
  description(): string { return `Delete(${this.length} at ${this.position})`; }
}

// ---------- Version Memento ----------
class VersionMemento {
  public readonly timestamp: Date = new Date();
  constructor(public versionId: string, private _content: string, public label = '') {}
  restore(): string { console.log(`[Memento] Restored ${this.versionId}`); return this._content; }
  get content(): string { return this._content; }
}

class VersionHistory {
  private _versions: VersionMemento[] = [];
  saveVersion(content: string, label = ''): void {
    const v = new VersionMemento(`v${this._versions.length + 1}`, content, label);
    this._versions.push(v);
  }
  restoreVersion(id: string): string {
    const v = this._versions.find(v => v.versionId === id);
    return v ? v.restore() : '';
  }
  getAll(): VersionMemento[] { return [...this._versions]; }
}

// ---------- Cursor Observer ----------
type CursorCallback = (userId: string, position: number) => void;

class CursorTracker {
  private _cursors = new Map<string, number>();
  private _observers: CursorCallback[] = [];
  addObserver(obs: CursorCallback): void { this._observers.push(obs); }
  updateCursor(userId: string, position: number): void {
    this._cursors.set(userId, position);
    for (const obs of this._observers) obs(userId, position);
  }
  getCursor(userId: string): number { return this._cursors.get(userId) ?? 0; }
}

// ---------- Comment ----------
class Comment {
  public readonly timestamp: Date = new Date();
  public resolved = false;
  public replies: Comment[] = [];
  constructor(public id: string, public author: string, public startPos: number, public endPos: number, public text: string) {}
}

// ---------- Suggestion ----------
class Suggestion {
  public status: SuggestionStatus = SuggestionStatus.PENDING;
  constructor(public id: string, public author: string, public operation: Operation) {}
  accept(content: string): string {
    this.status = SuggestionStatus.ACCEPTED;
    return this.operation.apply(content);
  }
  reject(): void { this.status = SuggestionStatus.REJECTED; }
}

// ---------- Document ----------
class Document {
  private _content = '';
  public readonly history = new VersionHistory();
  public readonly cursors = new CursorTracker();
  public comments: Comment[] = [];
  public suggestions: Suggestion[] = [];

  constructor(public id: string, public title: string, public ownerId: string) {
    this.history.saveVersion('', 'Initial');
  }

  applyOperation(op: Operation): void {
    console.log(`[Doc] ${op.description()}`);
    this._content = op.apply(this._content);
  }

  get content(): string { return this._content; }
  set content(c: string) { this._content = c; }

  saveVersion(label = ''): void { this.history.saveVersion(this._content, label); }
  restoreVersion(id: string): void { this._content = this.history.restoreVersion(id); }
}

// ---------- CollaborationServer (Mediator) ----------
class CollaborationServer {
  private _docs = new Map<string, Document>();

  createDocument(id: string, title: string, ownerId: string): Document {
    const doc = new Document(id, title, ownerId);
    this._docs.set(id, doc);
    console.log(`[Server] Created "${title}"`);
    return doc;
  }

  receiveOperation(docId: string, op: Operation, userId: string): Operation | null {
    const doc = this._docs.get(docId);
    if (!doc) return null;
    console.log(`[Server] ${op.description()} from ${userId}`);
    doc.applyOperation(op);
    return op;
  }

  updateCursor(docId: string, userId: string, pos: number): void {
    this._docs.get(docId)?.cursors.updateCursor(userId, pos);
  }

  getDocument(id: string): Document | undefined { return this._docs.get(id); }
}

// ---------- User ----------
class User {
  constructor(public userId: string, public displayName: string) {}
  typeChar(server: CollaborationServer, docId: string, pos: number, ch: string): void {
    server.receiveOperation(docId, new InsertOperation(pos, ch), this.userId);
    server.updateCursor(docId, this.userId, pos + 1);
  }
}

// ---------- DocumentProxy ----------
class DocumentProxy {
  private _fullLoaded = false;
  constructor(private _doc: Document) {}
  getOutline(): string {
    const c = this._doc.content;
    return c.length > 50 ? c.slice(0, 50) + '... [Proxy]' : c;
  }
  getFullContent(): string {
    if (!this._fullLoaded) { console.log('[Proxy] Loading full...'); this._fullLoaded = true; }
    return this._doc.content;
  }
}

// ---------- Main ----------
function main(): void {
  console.log('=== Google Docs Demo (TypeScript) ===\n');

  const server = new CollaborationServer();
  const alice = new User('alice', 'Alice');
  const bob = new User('bob', 'Bob');
  const doc = server.createDocument('doc1', 'Notes', 'alice');

  alice.typeChar(server, 'doc1', 0, 'H');
  alice.typeChar(server, 'doc1', 1, 'i');
  bob.typeChar(server, 'doc1', 0, '>');

  console.log(`Content: "${doc.content}"`);
  doc.saveVersion('v1');
  console.log(`Versions: ${doc.history.getAll().length}`);

  const proxy = new DocumentProxy(doc);
  console.log(`Outline: "${proxy.getOutline()}"`);

  console.log('\n=== Demo Complete ===');
}
main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Alice as Alice Client
    participant Server as CollaborationServer (Mediator)
    participant Bob as Bob Client

    Alice->>Server: Join document
    Bob->>Server: Join document
    Server->>Alice: Bob joined (cursor color = blue)
    Server->>Bob: Alice joined (cursor color = red)

    Note over Alice,Bob: Concurrent editing with OT
    Alice->>Server: InsertOperation(pos=0, "A")
    Server->>Server: Transform against Bob's pending ops
    Server->>Alice: Acknowledged (transformed)
    Server->>Bob: Broadcast transformed op

    Bob->>Server: InsertOperation(pos=0, "B")
    Server->>Server: Transform: Alice inserted at 0, Bob at 0 → shift Bob to 1
    Server->>Bob: Transformed: Insert(pos=1, "B")
    Server->>Alice: Broadcast Bob's transformed op

    Note over Alice,Bob: Result: "AB" or "BA" depending on server order
    Alice->>Server: CursorUpdate(pos=2)
    Server->>Bob: Broadcast cursor position (Observer)

    Note over Alice,Bob: Version History
    Alice->>Server: SaveVersion("After intro")
    Server->>Server: Memento stored

    Note over Alice,Bob: Suggestion
    Bob->>Server: Suggestion: Insert(pos=0, "Note: ")
    Alice->>Server: Accept suggestion
    Server->>Bob: Suggestion applied

    Note over Alice,Bob: Proxy (lazy load)
    Bob->>Server: GET /document/outline
    Server->>Bob: First 500 chars + headings
    Bob->>Server: GET /document/full (on scroll)
    Server->>Bob: Full document content
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Offline editing** | Use CRDT instead of OT for offline-friendly sync. Queue operations locally on IndexedDB. Flush queue on reconnect with server-side merge. |
| **Rich text formatting** | Extend Operation with FormatOperation (bold, italic, heading). Apply formatting as span annotations rather than inline characters. |
| **Tables and images** | Add specialized operations: InsertTableOperation, InsertImageOperation. Store these as structured data within the document model. |
| **Voice/video calls in doc** | Add WebRTC integration. Observer pattern for call state. Mediator coordinates call setup between collaborators. |
| **Template library** | Add `DocumentTemplate` entity. Strategy pattern for different template types (meeting notes, project plan, resume). |
| **Spell check / grammar** | Add Chain of Responsibility: text pipeline (spell check → grammar check → style guide). Each filter suggests corrections as Suggestion objects. |
| **Export formats** | Strategy pattern for export: PDFStrategy, DocxStrategy, MarkdownStrategy, HTMLStrategy. |
| **Activity log / audit** | Command pattern already provides full audit trail. Add `AuditLog` that records every Command execution with timestamp and user. |
