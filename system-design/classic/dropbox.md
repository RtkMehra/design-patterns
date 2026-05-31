# Dropbox — File Sync and Sharing

## Problem Statement

Design a file synchronization and sharing platform like Dropbox that enables users to store files in the cloud, sync them across multiple devices, share files and folders with granular permissions, handle conflict resolution when files are modified on multiple devices simultaneously, and efficiently sync only changed portions of large files via delta sync.

## Requirements

### Functional Requirements
- File upload and download via web and desktop clients
- Folder hierarchy with nested organization
- Cross-device file synchronization (realtime)
- Conflict resolution when file modified on two devices
- File versioning with history and restore
- Shared folders with view/edit permissions
- Delta sync (only sync changed file chunks)
- Chunked upload for large files
- File and folder sharing via links
- Thumbnail previews for images/documents

### Non-Functional Requirements
- Handle 500M+ users storing exabytes of data
- Sync latency < 30 seconds for file changes
- Efficient delta sync (< 10% of file size transferred)
- 99.999% durability for stored files
- Conflict resolution without data loss
- Support files up to 100GB (chunked upload)
- Bandwidth throttling and resumable uploads

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| User | Account owner with storage quota |
| File | A file with content, metadata, and version info |
| Folder | Container for files and sub-folders |
| FileVersion | Snapshot of file content at a point in time |
| SyncOperation | Pending create/update/delete action to sync |
| Device | A registered client device for sync |
| ShareLink | Public link to a file or folder |
| Chunk | Fixed-size piece of a file for incremental sync |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Command** | Every sync action (CreateFile, UpdateFile, DeleteFile, MoveFile) is a Command object queued for execution, enabling undo, retry, and audit logging. |
| **Strategy** | Sync strategies — FullSync (entire file) vs DeltaSync (changed chunks only). Selected based on file size, network conditions, and available metadata. |
| **State** | File sync states: SYNCED (in-sync), MODIFIED (local change pending), SYNCING (upload in progress), CONFLICT (divergent edits), DELETED. |
| **Observer** | File system watcher — monitors local folder for changes (create, modify, delete) and triggers sync. Each change event notifies the SyncEngine. |
| **Memento** | File version history — each file save creates a Memento. Users can browse and restore any previous version. |
| **Singleton** | SyncEngine — a single, global engine coordinates all sync activity, manages the command queue, and maintains the sync state machine. |

## Class Diagram

```mermaid
classDiagram
    class SyncEngine {
        -static SyncEngine instance
        +getInstance()
        +syncFile()
        +resolveConflict()
        +processQueue()
        +watchDirectory()
    }

    class File {
        +String fileId
        +String name
        +String path
        +User owner
        +Folder parent
        +long size
        +FileState state
        +String contentHash
        +DateTime lastModified
        +List~FileVersion~ versions
        +updateContent()
        +rename()
        +move()
        +delete()
    }

    class FileState {
        <<enumeration>>
        SYNCED
        MODIFIED
        SYNCING
        CONFLICT
        DELETED
    }

    class Folder {
        +String folderId
        +String name
        +String path
        +User owner
        +Folder parent
        +List~File~ files
        +List~Folder~ subfolders
        +List~SharePermission~ permissions
        +createFile()
        +createFolder()
        +share()
    }

    class FileVersion {
        +String versionId
        +String fileId
        +long size
        +String contentHash
        +DateTime timestamp
        +String label
        +ChunkInfo~ chunks
        +restore()
    }

    class SyncCommand {
        <<interface>>
        +execute()
        +undo()
        +getType()
    }

    class CreateFileCommand {
        +execute()
        +undo()
    }

    class UpdateFileCommand {
        +execute()
        +undo()
    }

    class DeleteFileCommand {
        +execute()
        +undo()
    }

    class SyncStrategy {
        <<interface>>
        +sync()
    }

    class FullSync {
        +sync()
    }

    class DeltaSync {
        +sync()
    }

    class Chunk {
        +int index
        +String hash
        +byte[] data
        +int size
    }

    class FileSystemWatcher {
        +watch()
        +onCreate()
        +onModify()
        +onDelete()
        +addObserver()
    }

    class ConflictResolver {
        +resolve()
        +keepBoth()
        +keepLocal()
        +keepRemote()
    }

    class ShareLink {
        +String linkId
        +String fileId
        +User creator
        +AccessLevel level
        +DateTime expiresAt
        +String password
        +generate()
        +revoke()
    }

    class Device {
        +String deviceId
        +String userId
        +String deviceName
        +String platform
        +DateTime lastSync
        +syncCursor
        +register()
        +unregister()
    }

    SyncEngine "1" --> "*" SyncCommand : manages queue
    SyncCommand <|.. CreateFileCommand
    SyncCommand <|.. UpdateFileCommand
    SyncCommand <|.. DeleteFileCommand
    SyncEngine --> SyncStrategy : delegates sync
    SyncStrategy <|.. FullSync
    SyncStrategy <|.. DeltaSync
    File --> FileState : state
    File "1" --> "*" FileVersion : has
    File --> SyncEngine : managed by
    FileSystemWatcher --> SyncEngine : notifies (Observer)
    File --> ConflictResolver : uses
    SyncEngine --> ConflictResolver : delegates
    Folder "1" --> "*" File : contains
    Folder "1" --> "*" Folder : contains
    ShareLink "1" --> "1" File : links to
    Chunk --> DeltaSync : used by
    Device "1" --> "1" SyncEngine : syncs with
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
#include <optional>
#include <ctime>

// ---------- Enums ----------
enum class FileState { SYNCED, MODIFIED, SYNCING, CONFLICT, DELETED };
enum class SyncCommandType { CREATE, UPDATE, DELETE, MOVE };
enum class AccessLevel { VIEW, EDIT, OWNER };
enum class SyncStrategyType { FULL, DELTA };

// ---------- Forward Declarations ----------
class File;
class Folder;
class SyncEngine;

using FileId = std::string;
using UserId = std::string;
using VersionId = std::string;

// ---------- Chunk ----------
struct Chunk {
    int index;
    std::string hash;
    std::vector<char> data;
    int size;

    Chunk(int idx, const std::string& h, int sz)
        : index(idx), hash(h), size(sz) {}
};

// ---------- File Version (Memento Pattern) ----------
class FileVersion {
public:
    FileVersion(VersionId id, FileId fileId, long size, std::string contentHash,
                std::string label = "")
        : m_id(std::move(id)), m_fileId(std::move(fileId)), m_size(size),
          m_contentHash(std::move(contentHash)), m_label(std::move(label)),
          m_timestamp(std::chrono::system_clock::now()) {}

    std::string restore() const {
        std::cout << "[Memento] Restored file version: " << m_id
                  << " (" << m_label << ")\n";
        return m_contentHash;
    }

    const VersionId& getVersionId() const { return m_id; }
    const std::string& getLabel() const { return m_label; }
    long getSize() const { return m_size; }
    std::string getTimestamp() const {
        auto t = std::chrono::system_clock::to_time_t(m_timestamp);
        return std::ctime(&t);
    }

private:
    VersionId m_id;
    FileId m_fileId;
    long m_size;
    std::string m_contentHash, m_label;
    std::chrono::system_clock::time_point m_timestamp;
    std::vector<Chunk> m_chunks;
};

// ---------- File ----------
class File {
public:
    File(FileId id, std::string name, std::string path, UserId owner, long size = 0)
        : m_id(std::move(id)), m_name(std::move(name)), m_path(std::move(path)),
          m_ownerId(std::move(owner)), m_size(size), m_contentHash(""),
          m_state(FileState::SYNCED),
          m_lastModified(std::chrono::system_clock::now()) {}

    void updateContent(const std::string& newHash, long newSize) {
        // Save current state as version before modifying (Memento)
        if (!m_contentHash.empty()) {
            auto version = std::make_shared<FileVersion>(
                "v" + std::to_string(m_versions.size() + 1),
                m_id, m_size, m_contentHash,
                "Auto-saved before update");
            m_versions.push_back(version);
        }

        m_contentHash = newHash;
        m_size = newSize;
        m_lastModified = std::chrono::system_clock::now();
        m_state = FileState::MODIFIED;
        std::cout << "[File] Updated: " << m_name << " (hash="
                  << newHash.substr(0, 8) << "...)\n";
    }

    std::shared_ptr<FileVersion> getVersion(const VersionId& id) const {
        for (auto& v : m_versions) {
            if (v->getVersionId() == id) return v;
        }
        return nullptr;
    }

    std::string restoreVersion(const VersionId& id) {
        auto version = getVersion(id);
        if (version) {
            m_contentHash = version->restore();
            m_state = FileState::MODIFIED;
        }
        return m_contentHash;
    }

    void markSynced() { m_state = FileState::SYNCED; }
    void markConflict() { m_state = FileState::CONFLICT; }

    const FileId& getFileId() const { return m_id; }
    const std::string& getName() const { return m_name; }
    const std::string& getPath() const { return m_path; }
    long getSize() const { return m_size; }
    FileState getState() const { return m_state; }
    const std::string& getContentHash() const { return m_contentHash; }
    const std::vector<std::shared_ptr<FileVersion>>& getVersions() const {
        return m_versions;
    }
    int getVersionCount() const { return m_versions.size(); }

    void setName(const std::string& n) { m_name = n; }
    void setPath(const std::string& p) { m_path = p; }

private:
    FileId m_id;
    std::string m_name, m_path;
    UserId m_ownerId;
    long m_size;
    std::string m_contentHash;
    FileState m_state;
    std::chrono::system_clock::time_point m_lastModified;
    std::vector<std::shared_ptr<FileVersion>> m_versions;
};

// ---------- Folder ----------
class Folder {
public:
    Folder(std::string id, std::string name, std::string path, UserId owner)
        : m_id(std::move(id)), m_name(std::move(name)),
          m_path(std::move(path)), m_ownerId(std::move(owner)) {}

    std::shared_ptr<File> createFile(const std::string& name, long size = 0) {
        auto path = m_path + "/" + name;
        auto file = std::make_shared<File>(
            "f_" + std::to_string(rand()), name, path, m_ownerId, size);
        m_files.push_back(file);
        std::cout << "[Folder] Created file: " << path << "\n";
        return file;
    }

    std::shared_ptr<Folder> createSubfolder(const std::string& name) {
        auto path = m_path + "/" + name;
        auto folder = std::make_shared<Folder>(
            "dir_" + std::to_string(rand()), name, path, m_ownerId);
        folder->m_parent = shared_from_this();
        m_subfolders.push_back(folder);
        std::cout << "[Folder] Created folder: " << path << "\n";
        return folder;
    }

    void removeFile(const FileId& fileId) {
        m_files.erase(std::remove_if(m_files.begin(), m_files.end(),
            [&](auto& f) { return f->getFileId() == fileId; }), m_files.end());
    }

    std::shared_ptr<File> findFile(const FileId& id) const {
        for (auto& f : m_files) if (f->getFileId() == id) return f;
        for (auto& d : m_subfolders) { auto f = d->findFile(id); if (f) return f; }
        return nullptr;
    }

    const std::string& getName() const { return m_name; }
    const std::string& getPath() const { return m_path; }
    const std::vector<std::shared_ptr<File>>& getFiles() const { return m_files; }
    const std::vector<std::shared_ptr<Folder>>& getSubfolders() const {
        return m_subfolders;
    }

private:
    std::string m_id, m_name, m_path;
    UserId m_ownerId;
    std::shared_ptr<Folder> m_parent;
    std::vector<std::shared_ptr<File>> m_files;
    std::vector<std::shared_ptr<Folder>> m_subfolders;
};

// ---------- Strategy Pattern: Sync ----------
class SyncStrategy {
public:
    virtual ~SyncStrategy() = default;
    virtual bool sync(std::shared_ptr<File> local, std::shared_ptr<File> remote) = 0;
    virtual SyncStrategyType getType() const = 0;
    virtual std::string getName() const = 0;
};

class FullSync : public SyncStrategy {
public:
    bool sync(std::shared_ptr<File> local, std::shared_ptr<File> remote) override {
        std::cout << "[Sync:Full] Syncing entire file: " << local->getName()
                  << " (" << local->getSize() << " bytes)\n";
        // In real system: stream entire file content
        local->markSynced();
        return true;
    }
    SyncStrategyType getType() const override { return SyncStrategyType::FULL; }
    std::string getName() const override { return "FullSync"; }
};

class DeltaSync : public SyncStrategy {
public:
    bool sync(std::shared_ptr<File> local, std::shared_ptr<File> remote) override {
        std::cout << "[Sync:Delta] Computing delta for: " << local->getName() << "\n";
        // Compute which chunks differ by comparing chunk hashes
        int totalChunks = (local->getSize() / CHUNK_SIZE) + 1;
        int changedChunks = simulateChangedChunks(totalChunks);

        int transferSize = changedChunks * CHUNK_SIZE;
        int fullSize = local->getSize();
        double savings = 100.0 * (1.0 - static_cast<double>(transferSize) / fullSize);

        std::cout << "[Sync:Delta] Transferring " << changedChunks << "/"
                  << totalChunks << " chunks (" << transferSize << " bytes, "
                  << std::fixed << std::setprecision(1) << savings << "% savings)\n";
        local->markSynced();
        return true;
    }

    SyncStrategyType getType() const override { return SyncStrategyType::DELTA; }
    std::string getName() const override { return "DeltaSync"; }

private:
    static const int CHUNK_SIZE = 4096; // 4KB

    int simulateChangedChunks(int total) {
        if (total <= 1) return total;
        return std::max(1, total / 10); // simulate ~10% change
    }
};

// ---------- Command Pattern: Sync Commands ----------
class SyncCommand {
public:
    virtual ~SyncCommand() = default;
    virtual void execute(SyncEngine& engine) = 0;
    virtual void undo(SyncEngine& engine) = 0;
    virtual SyncCommandType getType() const = 0;
    virtual std::string description() const = 0;
};

class CreateFileCommand : public SyncCommand {
public:
    CreateFileCommand(std::shared_ptr<File> file, std::shared_ptr<Folder> parent)
        : m_file(std::move(file)), m_parent(std::move(parent)) {}

    void execute(SyncEngine& engine) override;
    void undo(SyncEngine& engine) override;

    SyncCommandType getType() const override { return SyncCommandType::CREATE; }
    std::string description() const override {
        return "CreateFile: " + m_file->getName();
    }

    std::shared_ptr<File> getFile() const { return m_file; }

private:
    std::shared_ptr<File> m_file;
    std::shared_ptr<Folder> m_parent;
};

class UpdateFileCommand : public SyncCommand {
public:
    UpdateFileCommand(std::shared_ptr<File> file, std::string oldHash, long oldSize)
        : m_file(std::move(file)), m_oldHash(std::move(oldHash)), m_oldSize(oldSize) {}

    void execute(SyncEngine& engine) override;
    void undo(SyncEngine& engine) override;

    SyncCommandType getType() const override { return SyncCommandType::UPDATE; }
    std::string description() const override {
        return "UpdateFile: " + m_file->getName();
    }

private:
    std::shared_ptr<File> m_file;
    std::string m_oldHash;
    long m_oldSize;
};

class DeleteFileCommand : public SyncCommand {
public:
    explicit DeleteFileCommand(std::shared_ptr<File> file)
        : m_file(std::move(file)) {}

    void execute(SyncEngine& engine) override;
    void undo(SyncEngine& engine) override;

    SyncCommandType getType() const override { return SyncCommandType::DELETE; }
    std::string description() const override {
        return "DeleteFile: " + m_file->getName();
    }

private:
    std::shared_ptr<File> m_file;
    std::string m_savedContentHash;
    long m_savedSize;
};

// ---------- FileSystemWatcher (Observer Pattern) ----------
class FileSystemWatcher {
public:
    using FileObserver = std::function<void(const std::string& path, SyncCommandType type)>;

    void addObserver(FileObserver obs) {
        m_observers.push_back(std::move(obs));
    }

    void watch(const std::string& path) {
        m_watchedPaths.push_back(path);
    }

    // Simulate file system events
    void simulateCreate(const std::string& path) {
        std::cout << "[Watcher] File created: " << path << "\n";
        notify(path, SyncCommandType::CREATE);
    }

    void simulateModify(const std::string& path) {
        std::cout << "[Watcher] File modified: " << path << "\n";
        notify(path, SyncCommandType::UPDATE);
    }

    void simulateDelete(const std::string& path) {
        std::cout << "[Watcher] File deleted: " << path << "\n";
        notify(path, SyncCommandType::DELETE);
    }

private:
    void notify(const std::string& path, SyncCommandType type) {
        for (auto& obs : m_observers) obs(path, type);
    }

    std::vector<FileObserver> m_observers;
    std::vector<std::string> m_watchedPaths;
};

// ---------- Conflict Resolver ----------
class ConflictResolver {
public:
    struct ConflictResult {
        std::shared_ptr<File> resolvedFile;
        std::string resolution;
    };

    ConflictResult keepBoth(std::shared_ptr<File> local, std::shared_ptr<File> remote) {
        std::cout << "[Conflict] Keeping both versions\n";
        auto localCopy = std::make_shared<File>(
            local->getFileId() + "_conflict",
            "conflicted_copy_" + local->getName(),
            local->getPath() + ".conflicted", local->getFileId().substr(0, 8));
        return {localCopy, "kept_both"};
    }

    ConflictResult keepLocal(std::shared_ptr<File> local, std::shared_ptr<File> remote) {
        std::cout << "[Conflict] Keeping local version\n";
        return {local, "kept_local"};
    }

    ConflictResult keepRemote(std::shared_ptr<File> local, std::shared_ptr<File> remote) {
        std::cout << "[Conflict] Keeping remote version\n";
        return {remote, "kept_remote"};
    }
};

// ---------- Singleton: SyncEngine ----------
class SyncEngine {
public:
    static SyncEngine& getInstance() {
        static SyncEngine instance;
        return instance;
    }

    void setStrategy(std::shared_ptr<SyncStrategy> strategy) {
        m_strategy = std::move(strategy);
    }

    void enqueueCommand(std::shared_ptr<SyncCommand> cmd) {
        m_commandQueue.push(cmd);
        std::cout << "[Engine] Enqueued: " << cmd->description() << "\n";
    }

    void processQueue() {
        std::cout << "\n[Engine] Processing " << m_commandQueue.size() << " commands:\n";
        while (!m_commandQueue.empty()) {
            auto cmd = m_commandQueue.front();
            m_commandQueue.pop();
            cmd->execute(*this);
            m_commandHistory.push_back(cmd);
        }
    }

    void syncFile(std::shared_ptr<File> local, std::shared_ptr<File> remote) {
        if (!m_strategy) {
            m_strategy = std::make_shared<FullSync>();
        }

        // Decide strategy based on file size
        if (local->getSize() > 1024 * 1024) { // > 1MB: use delta sync
            setStrategy(std::make_shared<DeltaSync>());
        } else {
            setStrategy(std::make_shared<FullSync>());
        }

        m_strategy->sync(local, remote);
    }

    void resolveConflict(std::shared_ptr<File> local, std::shared_ptr<File> remote) {
        ConflictResolver resolver;
        auto result = resolver.keepBoth(local, remote);
        std::cout << "[Engine] Conflict resolved: " << result.resolution << "\n";
    }

    void undoLastCommand() {
        if (!m_commandHistory.empty()) {
            auto cmd = m_commandHistory.back();
            m_commandHistory.pop_back();
            cmd->undo(*this);
        }
    }

    FileSystemWatcher& getWatcher() { return m_watcher; }

    void registerFile(std::shared_ptr<File> file) {
        m_registeredFiles[file->getFileId()] = file;
    }

    std::shared_ptr<File> getFile(const FileId& id) {
        auto it = m_registeredFiles.find(id);
        return it != m_registeredFiles.end() ? it->second : nullptr;
    }

private:
    SyncEngine() = default;
    SyncEngine(const SyncEngine&) = delete;
    SyncEngine& operator=(const SyncEngine&) = delete;

    std::queue<std::shared_ptr<SyncCommand>> m_commandQueue;
    std::vector<std::shared_ptr<SyncCommand>> m_commandHistory;
    std::shared_ptr<SyncStrategy> m_strategy;
    FileSystemWatcher m_watcher;
    std::unordered_map<FileId, std::shared_ptr<File>> m_registeredFiles;
};

// ---------- Command implementations (need SyncEngine) ----------
void CreateFileCommand::execute(SyncEngine& engine) {
    std::cout << "[Cmd] Creating file: " << m_file->getName() << "\n";
    engine.registerFile(m_file);
    engine.syncFile(m_file, nullptr);
}

void CreateFileCommand::undo(SyncEngine& engine) {
    std::cout << "[Cmd] Undo create: " << m_file->getName() << "\n";
    // Remove file
}

void UpdateFileCommand::execute(SyncEngine& engine) {
    std::cout << "[Cmd] Updating file: " << m_file->getName() << "\n";
    engine.syncFile(m_file, nullptr);
}

void UpdateFileCommand::undo(SyncEngine& engine) {
    std::cout << "[Cmd] Undo update: " << m_file->getName() << "\n";
    // Restore old content
}

void DeleteFileCommand::execute(SyncEngine& engine) {
    m_savedContentHash = m_file->getContentHash();
    m_savedSize = m_file->getSize();
    std::cout << "[Cmd] Deleting file: " << m_file->getName() << "\n";
}

void DeleteFileCommand::undo(SyncEngine& engine) {
    std::cout << "[Cmd] Undo delete: " << m_file->getName() << "\n";
    // Restore file
}

// ---------- ShareLink ----------
class ShareLink {
public:
    ShareLink(std::string linkId, FileId fileId, UserId creator, AccessLevel level)
        : m_linkId(std::move(linkId)), m_fileId(std::move(fileId)),
          m_creatorId(std::move(creator)), m_level(level),
          m_expiresAt(std::chrono::system_clock::now() +
                      std::chrono::hours(24 * 7)) {}

    std::string getUrl() const {
        return "https://dropbox.example.com/s/" + m_linkId;
    }

    void revoke() {
        m_expiresAt = std::chrono::system_clock::now();
        std::cout << "[ShareLink] Revoked: " << m_linkId << "\n";
    }

private:
    std::string m_linkId, m_fileId, m_creatorId;
    AccessLevel m_level;
    std::chrono::system_clock::time_point m_expiresAt;
};

// ---------- Device ----------
class Device {
public:
    Device(std::string deviceId, std::string userId, std::string deviceName)
        : m_deviceId(std::move(deviceId)), m_userId(std::move(userId)),
          m_deviceName(std::move(deviceName)),
          m_lastSync(std::chrono::system_clock::now()) {}

    void sync(SyncEngine& engine) {
        std::cout << "[Device] " << m_deviceName << " syncing...\n";
        engine.processQueue();
        m_lastSync = std::chrono::system_clock::now();
    }

private:
    std::string m_deviceId, m_userId, m_deviceName;
    std::chrono::system_clock::time_point m_lastSync;
    std::string m_syncCursor;
};

// ---------- Main: Demonstration ----------
int main() {
    std::cout << "=== Dropbox File Sync & Sharing Demo ===\n\n";

    auto& engine = SyncEngine::getInstance();

    // Create folder structure
    UserId aliceId = "alice";
    auto root = std::make_shared<Folder>("root", "Dropbox", "/Dropbox", aliceId);
    auto docs = root->createSubfolder("Documents");
    auto photos = root->createSubfolder("Photos");

    // Create files
    auto report = docs->createFile("report.docx", 2048000);  // 2MB
    auto photo = photos->createFile("vacation.jpg", 5242880); // 5MB
    auto notes = docs->createFile("notes.txt", 1024);         // 1KB

    // Setup file system watcher (Observer)
    auto& watcher = engine.getWatcher();
    watcher.addObserver([&](const std::string& path, SyncCommandType type) {
        std::cout << "[WatcherObserver] " << path << " → "
                  << (type == SyncCommandType::CREATE ? "CREATE" :
                      type == SyncCommandType::UPDATE ? "UPDATE" : "DELETE") << "\n";
    });

    // Watch folder
    watcher.watch("/Dropbox/Documents");

    // Simulate file modification
    std::cout << "\n--- File modification detected ---\n";
    report->updateContent("abc123newhash", 2049000);
    watcher.simulateModify(report->getPath());

    // Enqueue sync command
    auto updateCmd = std::make_shared<UpdateFileCommand>(
        report, "oldhash", 2048000);
    engine.enqueueCommand(updateCmd);

    // Simulate new file creation
    std::cout << "\n--- New file creation ---\n";
    auto todo = docs->createFile("todo.txt", 500);
    todo->updateContent("todohash123", 500);
    watcher.simulateCreate(todo->getPath());

    auto createCmd = std::make_shared<CreateFileCommand>(todo, docs);
    engine.enqueueCommand(createCmd);

    // Process command queue
    engine.processQueue();

    // File versions (Memento pattern)
    std::cout << "\n--- Version History ---\n";
    report->updateContent("v2hash", 2050000);
    report->updateContent("v3hash", 2050500);
    std::cout << report->getName() << " has " << report->getVersionCount()
              << " versions\n";

    // Restore a previous version
    if (report->getVersionCount() > 0) {
        report->restoreVersion("v2");
        std::cout << "Restored to hash: " << report->getContentHash().substr(0, 8) << "...\n";
    }

    // Delta sync for large file
    std::cout << "\n--- Delta Sync (large file) ---\n";
    engine.setStrategy(std::make_shared<DeltaSync>());
    engine.syncFile(photo, nullptr);

    // Conflict resolution
    std::cout << "\n--- Conflict Resolution ---\n";
    auto remoteReport = docs->createFile("report.docx", 2100000);
    remoteReport->updateContent("remotehash", 2100000);
    report->markConflict();
    engine.resolveConflict(report, remoteReport);

    // Undo last command
    std::cout << "\n--- Undo ---\n";
    engine.undoLastCommand();

    // Share link
    std::cout << "\n--- Sharing ---\n";
    auto link = std::make_shared<ShareLink>(
        "link_001", report->getFileId(), aliceId, AccessLevel::VIEW);
    std::cout << "Share URL: " << link->getUrl() << "\n";

    // Device sync
    std::cout << "\n--- Device Sync ---\n";
    auto laptop = std::make_shared<Device>("dev_001", aliceId, "MacBook Pro");
    auto phone = std::make_shared<Device>("dev_002", aliceId, "iPhone 15");
    laptop->sync(engine);
    phone->sync(engine);

    // List all files
    std::cout << "\n--- File inventory ---\n";
    for (auto& f : docs->getFiles()) {
        std::cout << "  " << f->getName() << " (" << f->getSize() << " bytes, "
                  << (f->getState() == FileState::SYNCED ? "SYNCED" :
                      f->getState() == FileState::CONFLICT ? "CONFLICT" :
                      f->getState() == FileState::MODIFIED ? "MODIFIED" : "OTHER")
                  << ")\n";
    }

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Enums ----------
const FileState = Object.freeze({ SYNCED: 'SYNCED', MODIFIED: 'MODIFIED', SYNCING: 'SYNCING', CONFLICT: 'CONFLICT', DELETED: 'DELETED' });
const SyncCommandType = Object.freeze({ CREATE: 'CREATE', UPDATE: 'UPDATE', DELETE: 'DELETE', MOVE: 'MOVE' });
const AccessLevel = Object.freeze({ VIEW: 'VIEW', EDIT: 'EDIT', OWNER: 'OWNER' });

// ---------- File Version (Memento) ----------
class FileVersion {
  constructor(versionId, fileId, size, contentHash, label = '') {
    this.versionId = versionId; this.fileId = fileId;
    this.size = size; this._contentHash = contentHash;
    this.label = label; this.timestamp = new Date();
  }
  restore() {
    console.log(`[Memento] Restored ${this.versionId} (${this.label})`);
    return this._contentHash;
  }
}

// ---------- File ----------
class File {
  constructor(fileId, name, path, owner, size = 0) {
    this.fileId = fileId; this.name = name; this.path = path;
    this.owner = owner; this._size = size;
    this._contentHash = ''; this._state = FileState.SYNCED;
    this.lastModified = new Date(); this._versions = [];
  }

  updateContent(newHash, newSize) {
    if (this._contentHash) {
      this._versions.push(new FileVersion(
        `v${this._versions.length + 1}`, this.fileId,
        this._size, this._contentHash, 'Auto-saved'));
    }
    this._contentHash = newHash;
    this._size = newSize;
    this.lastModified = new Date();
    this._state = FileState.MODIFIED;
    console.log(`[File] Updated: ${this.name}`);
  }

  get size() { return this._size; }
  get contentHash() { return this._contentHash; }
  get state() { return this._state; }
  set state(s) { this._state = s; }
  get versions() { return [...this._versions]; }
  get versionCount() { return this._versions.length; }

  restoreVersion(versionId) {
    const v = this._versions.find(v => v.versionId === versionId);
    if (v) { this._contentHash = v.restore(); this._state = FileState.MODIFIED; }
  }
}

// ---------- Folder ----------
class Folder {
  constructor(id, name, path, owner) {
    this.id = id; this.name = name; this.path = path;
    this.owner = owner; this.files = []; this.subfolders = [];
  }

  createFile(name, size = 0) {
    const path = `${this.path}/${name}`;
    const file = new File(`f_${Date.now()}`, name, path, this.owner, size);
    this.files.push(file);
    console.log(`[Folder] Created: ${path}`);
    return file;
  }

  createSubfolder(name) {
    const path = `${this.path}/${name}`;
    const folder = new Folder(`dir_${Date.now()}`, name, path, this.owner);
    this.subfolders.push(folder);
    console.log(`[Folder] Created: ${path}`);
    return folder;
  }

  findFile(fileId) {
    for (const f of this.files) if (f.fileId === fileId) return f;
    for (const d of this.subfolders) { const f = d.findFile(fileId); if (f) return f; }
    return null;
  }
}

// ---------- Strategy Pattern ----------
class SyncStrategy {
  sync(local, remote) { throw new Error('Not implemented'); }
  getName() { throw new Error('Not implemented'); }
}

class FullSync extends SyncStrategy {
  sync(local, remote) {
    console.log(`[Sync:Full] ${local.name} (${local.size} bytes)`);
    local.state = FileState.SYNCED;
    return true;
  }
  getName() { return 'FullSync'; }
}

class DeltaSync extends SyncStrategy {
  sync(local, remote) {
    const CHUNK_SIZE = 4096;
    const totalChunks = Math.floor(local.size / CHUNK_SIZE) + 1;
    const changedChunks = Math.max(1, Math.floor(totalChunks / 10));
    const transferSize = changedChunks * CHUNK_SIZE;
    const savings = 100 * (1 - transferSize / local.size);
    console.log(`[Sync:Delta] ${changedChunks}/${totalChunks} chunks (${transferSize}B, ${savings.toFixed(1)}% savings)`);
    local.state = FileState.SYNCED;
    return true;
  }
  getName() { return 'DeltaSync'; }
}

// ---------- Command Pattern ----------
class SyncCommand {
  execute(engine) { throw new Error('Not implemented'); }
  undo(engine) { throw new Error('Not implemented'); }
  description() { throw new Error('Not implemented'); }
}

class CreateFileCommand extends SyncCommand {
  constructor(file, parent) { super(); this._file = file; this._parent = parent; }
  execute(engine) {
    console.log(`[Cmd] Creating: ${this._file.name}`);
    engine.registerFile(this._file);
  }
  undo() { console.log('[Cmd] Undo create'); }
  description() { return `CreateFile: ${this._file.name}`; }
}

class UpdateFileCommand extends SyncCommand {
  constructor(file, oldHash, oldSize) {
    super(); this._file = file; this._oldHash = oldHash; this._oldSize = oldSize;
  }
  execute(engine) {
    console.log(`[Cmd] Updating: ${this._file.name}`);
    engine.syncFile(this._file, null);
  }
  undo() { console.log('[Cmd] Undo update'); }
  description() { return `UpdateFile: ${this._file.name}`; }
}

class DeleteFileCommand extends SyncCommand {
  constructor(file) { super(); this._file = file; this._savedHash = ''; this._savedSize = 0; }
  execute() {
    this._savedHash = this._file.contentHash;
    this._savedSize = this._file.size;
    console.log(`[Cmd] Deleting: ${this._file.name}`);
  }
  undo() { console.log('[Cmd] Undo delete'); }
  description() { return `DeleteFile: ${this._file.name}`; }
}

// ---------- FileSystemWatcher (Observer) ----------
class FileSystemWatcher {
  constructor() { this._observers = []; }
  addObserver(obs) { this._observers.push(obs); }
  _notify(path, type) { for (const obs of this._observers) obs(path, type); }
  simulateCreate(path) { console.log(`[Watcher] Created: ${path}`); this._notify(path, SyncCommandType.CREATE); }
  simulateModify(path) { console.log(`[Watcher] Modified: ${path}`); this._notify(path, SyncCommandType.UPDATE); }
  simulateDelete(path) { console.log(`[Watcher] Deleted: ${path}`); this._notify(path, SyncCommandType.DELETE); }
}

// ---------- ConflictResolver ----------
class ConflictResolver {
  keepBoth(local, remote) {
    console.log('[Conflict] Keeping both');
    return { file: local, resolution: 'kept_both' };
  }
  keepLocal(local, remote) {
    console.log('[Conflict] Keeping local');
    return { file: local, resolution: 'kept_local' };
  }
}

// ---------- Singleton: SyncEngine ----------
class SyncEngine {
  static getInstance() {
    if (!SyncEngine._instance) SyncEngine._instance = new SyncEngine();
    return SyncEngine._instance;
  }

  constructor() {
    this._queue = []; this._history = []; this._strategy = null;
    this._watcher = new FileSystemWatcher();
    this._files = new Map();
  }

  setStrategy(strategy) { this._strategy = strategy; }

  enqueueCommand(cmd) {
    this._queue.push(cmd);
    console.log(`[Engine] Queued: ${cmd.description()}`);
  }

  processQueue() {
    console.log(`\n[Engine] Processing ${this._queue.length} commands:`);
    while (this._queue.length > 0) {
      const cmd = this._queue.shift();
      cmd.execute(this);
      this._history.push(cmd);
    }
  }

  syncFile(local, remote) {
    if (!this._strategy) this._strategy = new FullSync();
    if (local.size > 1024 * 1024) this._strategy = new DeltaSync();
    else this._strategy = new FullSync();
    this._strategy.sync(local, remote);
  }

  resolveConflict(local, remote) {
    const resolver = new ConflictResolver();
    resolver.keepBoth(local, remote);
  }

  undoLastCommand() {
    const cmd = this._history.pop();
    if (cmd) cmd.undo(this);
  }

  registerFile(file) { this._files.set(file.fileId, file); }
  getFile(id) { return this._files.get(id) || null; }
  get watcher() { return this._watcher; }
}

// ---------- ShareLink ----------
class ShareLink {
  constructor(linkId, fileId, creator, level) {
    this.linkId = linkId; this.fileId = fileId;
    this.creator = creator; this.level = level;
    this._expiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
  }
  getUrl() { return `https://dropbox.example.com/s/${this.linkId}`; }
  revoke() { this._expiresAt = new Date(); console.log('[Share] Revoked'); }
}

// ---------- Main ----------
console.log('=== Dropbox Demo (JavaScript) ===\n');

const engine = SyncEngine.getInstance();

const root = new Folder('root', 'Dropbox', '/Dropbox', 'alice');
const docs = root.createSubfolder('Documents');
const photos = root.createSubfolder('Photos');

const report = docs.createFile('report.docx', 2048000);
const photo = photos.createFile('vacation.jpg', 5242880);

const watcher = engine.watcher;
watcher.addObserver((path, type) => {
  console.log(`[Observer] ${path}: ${type}`);
});

console.log('\n--- File changes detected ---');
report.updateContent('newhash123', 2049000);
watcher.simulateModify(report.path);

const updateCmd = new UpdateFileCommand(report, 'oldhash', 2048000);
engine.enqueueCommand(updateCmd);

const todo = docs.createFile('todo.txt', 500);
todo.updateContent('todohash', 500);
watcher.simulateCreate(todo.path);
engine.enqueueCommand(new CreateFileCommand(todo, docs));

engine.processQueue();

console.log('\n--- Versions ---');
report.updateContent('v2hash', 2050000);
report.updateContent('v3hash', 2050500);
console.log(`${report.name}: ${report.versionCount} versions`);

console.log('\n--- Delta sync ---');
engine.setStrategy(new DeltaSync());
engine.syncFile(photo, null);

console.log('\n--- Share link ---');
const link = new ShareLink('link_001', report.fileId, 'alice', AccessLevel.VIEW);
console.log(`URL: ${link.getUrl()}`);

console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
enum FileState { SYNCED = 'SYNCED', MODIFIED = 'MODIFIED', SYNCING = 'SYNCING', CONFLICT = 'CONFLICT', DELETED = 'DELETED' }
enum SyncCommandType { CREATE = 'CREATE', UPDATE = 'UPDATE', DELETE = 'DELETE', MOVE = 'MOVE' }
enum AccessLevel { VIEW = 'VIEW', EDIT = 'EDIT', OWNER = 'OWNER' }

// ---------- FileVersion (Memento) ----------
class FileVersion {
  public readonly timestamp: Date = new Date();
  constructor(
    public versionId: string, public fileId: string, public size: number,
    private _contentHash: string, public label = ''
  ) {}
  restore(): string { console.log(`[Memento] Restored ${this.versionId}`); return this._contentHash; }
}

// ---------- File ----------
class File {
  private _contentHash = '';
  private _state: FileState = FileState.SYNCED;
  private _versions: FileVersion[] = [];
  public lastModified: Date = new Date();

  constructor(
    public fileId: string, public name: string, public path: string,
    public owner: string, private _size: number = 0
  ) {}

  updateContent(newHash: string, newSize: number): void {
    if (this._contentHash) {
      this._versions.push(new FileVersion(`v${this._versions.length + 1}`, this.fileId, this._size, this._contentHash, 'Auto'));
    }
    this._contentHash = newHash; this._size = newSize;
    this.lastModified = new Date(); this._state = FileState.MODIFIED;
  }

  get size(): number { return this._size; }
  get contentHash(): string { return this._contentHash; }
  get state(): FileState { return this._state; }
  set state(s: FileState) { this._state = s; }
  get versions(): FileVersion[] { return [...this._versions]; }
  get versionCount(): number { return this._versions.length; }

  restoreVersion(versionId: string): void {
    const v = this._versions.find(v => v.versionId === versionId);
    if (v) { this._contentHash = v.restore(); this._state = FileState.MODIFIED; }
  }
}

// ---------- Folder ----------
class Folder {
  public files: File[] = [];
  public subfolders: Folder[] = [];
  constructor(public id: string, public name: string, public path: string, public owner: string) {}

  createFile(name: string, size = 0): File {
    const f = new File(`f_${Date.now()}`, name, `${this.path}/${name}`, this.owner, size);
    this.files.push(f); return f;
  }

  createSubfolder(name: string): Folder {
    const f = new Folder(`dir_${Date.now()}`, name, `${this.path}/${name}`, this.owner);
    this.subfolders.push(f); return f;
  }

  findFile(fileId: string): File | null {
    for (const f of this.files) if (f.fileId === fileId) return f;
    for (const d of this.subfolders) { const f = d.findFile(fileId); if (f) return f; }
    return null;
  }
}

// ---------- Strategy Pattern ----------
interface ISyncStrategy {
  sync(local: File, remote: File | null): boolean;
  getName(): string;
}

class FullSync implements ISyncStrategy {
  sync(local: File, remote: File | null): boolean {
    console.log(`[Sync:Full] ${local.name} (${local.size} bytes)`);
    local.state = FileState.SYNCED; return true;
  }
  getName(): string { return 'FullSync'; }
}

class DeltaSync implements ISyncStrategy {
  sync(local: File, remote: File | null): boolean {
    const total = Math.floor(local.size / 4096) + 1;
    const changed = Math.max(1, Math.floor(total / 10));
    const savings = 100 * (1 - (changed * 4096) / local.size);
    console.log(`[Sync:Delta] ${changed}/${total} chunks, ${savings.toFixed(1)}% savings`);
    local.state = FileState.SYNCED; return true;
  }
  getName(): string { return 'DeltaSync'; }
}

// ---------- Command Pattern ----------
interface ISyncCommand {
  execute(engine: SyncEngine): void;
  undo(engine: SyncEngine): void;
  description(): string;
}

class UpdateFileCommand implements ISyncCommand {
  constructor(private file: File, private oldHash: string, private oldSize: number) {}
  execute(engine: SyncEngine): void { engine.syncFile(this.file, null); }
  undo(): void { console.log('[Cmd] Undo update'); }
  description(): string { return `UpdateFile: ${this.file.name}`; }
}

class CreateFileCommand implements ISyncCommand {
  constructor(private file: File, private parent: Folder) {}
  execute(engine: SyncEngine): void { engine.registerFile(this.file); console.log(`[Cmd] Created: ${this.file.name}`); }
  undo(): void { console.log('[Cmd] Undo create'); }
  description(): string { return `CreateFile: ${this.file.name}`; }
}

class DeleteFileCommand implements ISyncCommand {
  private savedHash = ''; private savedSize = 0;
  constructor(private file: File) {}
  execute(): void { this.savedHash = this.file.contentHash; this.savedSize = this.file.size; console.log(`[Cmd] Deleted: ${this.file.name}`); }
  undo(): void { console.log('[Cmd] Undo delete'); }
  description(): string { return `DeleteFile: ${this.file.name}`; }
}

// ---------- FileSystemWatcher (Observer) ----------
type WatchCallback = (path: string, type: SyncCommandType) => void;

class FileSystemWatcher {
  private _observers: WatchCallback[] = [];
  addObserver(obs: WatchCallback): void { this._observers.push(obs); }
  private _notify(path: string, type: SyncCommandType): void { for (const obs of this._observers) obs(path, type); }
  simulateCreate(path: string): void { this._notify(path, SyncCommandType.CREATE); }
  simulateModify(path: string): void { this._notify(path, SyncCommandType.UPDATE); }
  simulateDelete(path: string): void { this._notify(path, SyncCommandType.DELETE); }
}

// ---------- ConflictResolver ----------
class ConflictResolver {
  keepBoth(local: File, remote: File): { file: File; resolution: string } {
    console.log('[Conflict] Keeping both'); return { file: local, resolution: 'both' };
  }
}

// ---------- Singleton: SyncEngine ----------
class SyncEngine {
  private static _instance: SyncEngine;
  static getInstance(): SyncEngine {
    if (!SyncEngine._instance) SyncEngine._instance = new SyncEngine();
    return SyncEngine._instance;
  }

  private _queue: ISyncCommand[] = [];
  private _history: ISyncCommand[] = [];
  private _strategy: ISyncStrategy = new FullSync();
  private _watcher = new FileSystemWatcher();
  private _files = new Map<string, File>();

  private constructor() {}

  setStrategy(s: ISyncStrategy): void { this._strategy = s; }
  enqueueCommand(cmd: ISyncCommand): void { this._queue.push(cmd); }

  processQueue(): void {
    console.log(`\n[Engine] Processing ${this._queue.length} commands`);
    while (this._queue.length > 0) {
      const cmd = this._queue.shift()!;
      cmd.execute(this);
      this._history.push(cmd);
    }
  }

  syncFile(local: File, remote: File | null): void {
    if (local.size > 1024 * 1024) this._strategy = new DeltaSync();
    else this._strategy = new FullSync();
    this._strategy.sync(local, remote);
  }

  resolveConflict(local: File, remote: File): void {
    new ConflictResolver().keepBoth(local, remote);
  }

  undoLastCommand(): void { this._history.pop()?.undo(this); }
  registerFile(file: File): void { this._files.set(file.fileId, file); }
  get watcher(): FileSystemWatcher { return this._watcher; }
}

// ---------- ShareLink ----------
class ShareLink {
  private _expiresAt: Date = new Date(Date.now() + 7 * 86400000);
  constructor(public linkId: string, public fileId: string, public creator: string, public level: AccessLevel) {}
  getUrl(): string { return `https://dropbox.example.com/s/${this.linkId}`; }
  revoke(): void { this._expiresAt = new Date(); }
}

// ---------- Main ----------
function main(): void {
  console.log('=== Dropbox Demo (TypeScript) ===\n');
  const engine = SyncEngine.getInstance();

  const docs = new Folder('docs', 'Documents', '/Dropbox/Documents', 'alice');
  const report = docs.createFile('report.docx', 2048000);

  report.updateContent('hash1', 2049000);
  engine.enqueueCommand(new UpdateFileCommand(report, 'old', 2048000));
  engine.processQueue();

  report.updateContent('v2', 2050000);
  console.log(`Versions: ${report.versionCount}`);

  engine.setStrategy(new DeltaSync());
  engine.syncFile(report, null);

  const link = new ShareLink('l1', report.fileId, 'alice', AccessLevel.VIEW);
  console.log(`Share: ${link.getUrl()}`);

  console.log('\n=== Demo Complete ===');
}
main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Laptop as Laptop Client
    participant Watcher as FileSystemWatcher (Observer)
    participant Engine as SyncEngine (Singleton)
    participant Queue as Command Queue
    participant Strategy as SyncStrategy
    participant Cloud as Cloud Storage
    participant Phone as Phone Client

    Laptop->>Watcher: File modified: report.docx
    Watcher->>Engine: Notify change (Observer)
    Engine->>Queue: Enqueue UpdateFileCommand
    Engine->>Queue: Enqueue CreateFileCommand (todo.txt)

    Note over Engine,Strategy: Process queue
    Engine->>Queue: Process next command
    Queue->>Engine: UpdateFileCommand
    Engine->>Strategy: Select strategy (DeltaSync for >1MB)
    Engine->>Strategy: sync(report.docx)
    Strategy->>Cloud: Upload changed chunks only
    Cloud->>Strategy: Ack
    Strategy->>Engine: File SYNCED
    Engine->>Laptop: Sync complete

    Note over Engine,Cloud: Conflict scenario
    Phone->>Cloud: Upload report.docx (modified)
    Laptop->>Cloud: Upload report.docx (modified)
    Cloud->>Engine: Conflict detected
    Engine->>Engine: ConflictResolver.keepBoth()
    Engine->>Laptop: Conflicted copy created
    Engine->>Phone: Conflicted copy created

    Note over Laptop,Phone: Version history
    Laptop->>Engine: restoreVersion("v2")
    Engine->>Engine: Memento restore
    Engine->>Laptop: File restored to version 2

    Note over Laptop,Cloud: Share file
    Laptop->>Engine: Generate share link
    Engine->>Laptop: https://dropbox.example.com/s/link_001
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Selective sync** | Add selective sync folder configuration. Each folder has a sync flag. SyncEngine checks this flag before processing commands. |
| **Online-only files** | Add `FileAvailability` (LOCAL, ONLINE_ONLY). Proxy pattern: files marked online-only store only metadata locally; full content downloads on access. |
| **File preview** | Add `PreviewService`. Strategy pattern for different preview types (image thumbnail, PDF preview, video storyboard). |
| **Team/admin features** | Add `Team` entity with admin roles. Permission system extends to team-level access control with inherited folder permissions. |
| **Smart Sync / placeholder files** | Extend Proxy pattern with placeholder files on disk that resolve to cloud content. FileSystemWatcher triggers download on access. |
| **End-to-end encryption** | Add encryption layer. Every chunk is encrypted before upload using user's key. Chunk hashes computed on encrypted content. |
| **Block-level deduplication** | Extend DeltaSync with content-addressable storage. Files sharing identical chunks reference the same stored chunk. Compute chunk hashes server-side. |
| **Recycle bin / trash** | Add `Trash` folder. DeleteFileCommand moves to trash instead of removing. TTL-based automatic cleanup after 30 days. |
