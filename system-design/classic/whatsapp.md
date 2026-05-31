# WhatsApp/Messenger — Real-Time Messaging System

## Problem Statement

Design a real-time messaging system that supports one-on-one and group conversations with reliable message delivery, media sharing, online presence tracking, and cross-device synchronization. The system must handle millions of concurrent users with low-latency message delivery while maintaining message ordering and delivery guarantees.

## Requirements

### Functional Requirements
- 1-on-1 direct messaging between users
- Group chats with multiple participants
- Message delivery status tracking (sending → sent → delivered → read)
- Media/file attachment sharing (images, videos, documents)
- Online presence indicators (online, last seen, typing indicator)
- Push notifications for offline users
- End-to-end encryption for message content
- Message history sync across multiple devices
- Message deletion (for everyone / for self)
- Forward messages between conversations

### Non-Functional Requirements
- Low-latency message delivery (< 100ms for text)
- High availability (99.99% uptime)
- At-least-once delivery guarantee
- Messages delivered in order within a conversation
- Support for 100M+ concurrent users
- End-to-end encryption with zero-knowledge architecture
- Support for large file uploads (up to 2GB)
- Offline message queuing with sync on reconnection

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| User | Person using the messaging platform |
| Message | Atomic unit of communication (text, media, system) |
| Conversation | Container for messages between two or more users |
| MediaAttachment | File attached to a message (image, video, document) |
| DeliveryReceipt | Tracks message delivery status per recipient |
| UserPresence | Online/offline status and activity info |
| Device | A device registered by a user for message sync |
| EncryptionKeySet | Public/private key pair for E2E encryption |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Mediator** | Server acts as mediator between clients — all messages route through the server, which handles delivery, ordering, fan-out, and persistence. Decouples senders from receivers. |
| **Observer** | Presence updates, typing indicators, and new message notifications use pub-sub. Users subscribe to presence changes of their contacts. |
| **State** | Messages move through a lifecycle: SENDING → SENT → DELIVERED → READ. Each state triggers distinct behavior (UI update, notification, receipt). |
| **Command** | User actions like SendMessage, DeleteMessage, ForwardMessage, and MarkAsRead are encapsulated as command objects for queuing, logging, and potential undo. |
| **Proxy** | Media attachments use lazy-loading — thumbnails and metadata load immediately, full-resolution files load on demand. A proxy controls access to the full media. |
| **Chain of Responsibility** | Incoming messages pass through a filter pipeline: spam detection, malware scanning, content policy enforcement, rate limiting. Each handler can stop or modify the message. |

## Class Diagram

```mermaid
classDiagram
    class User {
        +String userId
        +String displayName
        +String phoneNumber
        +String profilePhotoUrl
        +sendMessage()
        +deleteMessage()
        +forwardMessage()
        +addContact()
        +createGroup()
    }

    class Message {
        +String messageId
        +String conversationId
        +User sender
        +String content
        +MessageType type
        +DateTime timestamp
        +MessageStatus status
        +String encryptedContent
        +getStatus()
        +encrypt()
        +decrypt()
    }

    class Conversation {
        +String conversationId
        +ConversationType type
        +List~User~ participants
        +DateTime lastActivity
        +addParticipant()
        +removeParticipant()
        +getMessageHistory()
    }

    class MediaAttachment {
        +String fileId
        +String fileName
        +long fileSize
        +String mimeType
        +String thumbnailUrl
        +String fullResUrl
        +bool isEncrypted
        +getThumbnail()
        +getFullResolution()
    }

    class DeliveryReceipt {
        +String receiptId
        +String messageId
        +String userId
        +DeliveryStatus status
        +DateTime timestamp
        +updateStatus()
    }

    class UserPresence {
        +String userId
        +PresenceStatus status
        +DateTime lastSeen
        +String deviceType
        +List~String~ activeDeviceIds
        +subscribe()
        +unsubscribe()
        +notifyPresenceChange()
    }

    class Device {
        +String deviceId
        +String userId
        +String deviceName
        +String publicKey
        +DateTime lastSyncTimestamp
        +syncMessages()
        +register()
        +unregister()
    }

    class EncryptionKeySet {
        +String userId
        +String publicKey
        +String privateKey_encrypted
        +String signedPreKey
        +Map~String, String~ sessionKeys
        +generateKeyPair()
        +encryptMessage()
        +decryptMessage()
    }

    class MessageFilterChain {
        +addFilter()
        +removeFilter()
        +execute()
    }

    class SpamFilter {
        +handle()
    }

    class MalwareScanner {
        +handle()
    }

    class RateLimiter {
        +handle()
    }

    class MediaProxy {
        -MediaAttachment realAttachment
        +getThumbnail()
        +getFullResolution()
        +lazyLoadMedia()
    }

    User "1" --> "*" Message : sends
    User "1" --> "*" Conversation : participates in
    User "1" --> "1" EncryptionKeySet : has
    User "1" --> "*" Device : owns
    User "1" --> "1" UserPresence : has
    Message "*" --> "0..1" MediaAttachment : has
    Message "1" --> "*" DeliveryReceipt : tracked by
    Conversation "1" --> "*" Message : contains
    MessageFilterChain --> SpamFilter
    MessageFilterChain --> MalwareScanner
    MessageFilterChain --> RateLimiter
    MediaProxy --> MediaAttachment
```

## Implementation

### C++ Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <memory>
#include <functional>
#include <chrono>
#include <algorithm>
#include <mutex>
#include <queue>
#include <unordered_map>
#include <set>
#include <variant>

// ---------- Enums ----------
enum class MessageStatus { SENDING, SENT, DELIVERED, READ };
enum class MessageType { TEXT, IMAGE, VIDEO, DOCUMENT, SYSTEM };
enum class PresenceStatus { ONLINE, OFFLINE, AWAY };
enum class ConversationType { ONE_ON_ONE, GROUP };
enum class DeliveryStatus { PENDING, SENT_TO_SERVER, DELIVERED, READ };

// ---------- Value Objects ----------
using UserId = std::string;
using MessageId = std::string;
using ConversationId = std::string;
using Timestamp = std::chrono::system_clock::time_point;

// ---------- Forward Declarations ----------
class User;
class Message;
class Conversation;
class UserPresence;
class MessageFilterChain;

// ---------- DeliveryReceipt ----------
class DeliveryReceipt {
public:
    DeliveryReceipt(MessageId msgId, UserId uid)
        : m_messageId(std::move(msgId)), m_userId(std::move(uid)),
          m_status(DeliveryStatus::PENDING), m_timestamp(std::chrono::system_clock::now()) {}

    void updateStatus(DeliveryStatus newStatus) {
        m_status = newStatus;
        m_timestamp = std::chrono::system_clock::now();
    }

    DeliveryStatus getStatus() const { return m_status; }
    const MessageId& getMessageId() const { return m_messageId; }
    const UserId& getUserId() const { return m_userId; }
    Timestamp getTimestamp() const { return m_timestamp; }

private:
    MessageId m_messageId;
    UserId m_userId;
    DeliveryStatus m_status;
    Timestamp m_timestamp;
};

// ---------- MediaAttachment (Real Subject) ----------
class MediaAttachment {
public:
    MediaAttachment(std::string fileId, std::string fileName, long fileSize,
                    std::string mimeType)
        : m_fileId(std::move(fileId)), m_fileName(std::move(fileName)),
          m_fileSize(fileSize), m_mimeType(std::move(mimeType)),
          m_fullResLoaded(false) {}

    std::string getThumbnail() const {
        return "https://cdn.example.com/thumbnails/" + m_fileId + ".jpg";
    }

    std::string getFullResolution() {
        m_fullResLoaded = true;
        return "https://cdn.example.com/files/" + m_fileId + "/full";
    }

    const std::string& getFileId() const { return m_fileId; }
    const std::string& getFileName() const { return m_fileName; }
    long getFileSize() const { return m_fileSize; }
    const std::string& getMimeType() const { return m_mimeType; }

private:
    std::string m_fileId;
    std::string m_fileName;
    long m_fileSize;
    std::string m_mimeType;
    bool m_fullResLoaded;
};

// ---------- MediaProxy (Proxy Pattern) ----------
class MediaProxy {
public:
    explicit MediaProxy(std::shared_ptr<MediaAttachment> real)
        : m_realAttachment(std::move(real)) {}

    std::string getThumbnail() const {
        return m_realAttachment->getThumbnail();
    }

    std::string getFullResolution() {
        std::cout << "[Proxy] Lazy-loading full-resolution media: "
                  << m_realAttachment->getFileName() << "\n";
        return m_realAttachment->getFullResolution();
    }

    std::string getFileInfo() const {
        return m_realAttachment->getFileName() + " (" +
               std::to_string(m_realAttachment->getFileSize()) + " bytes, " +
               m_realAttachment->getMimeType() + ")";
    }

private:
    std::shared_ptr<MediaAttachment> m_realAttachment;
};

// ---------- Message (State Pattern) ----------
class Message : public std::enable_shared_from_this<Message> {
public:
    Message(MessageId id, ConversationId convId, UserId sender,
            std::string content, MessageType type)
        : m_id(std::move(id)), m_conversationId(std::move(convId)),
          m_senderId(std::move(sender)), m_content(std::move(content)),
          m_type(type), m_status(MessageStatus::SENDING),
          m_timestamp(std::chrono::system_clock::now()) {}

    void setDelivered() {
        if (m_status == MessageStatus::SENT) {
            m_status = MessageStatus::DELIVERED;
            notifyObservers("delivered");
        }
    }

    void setRead() {
        if (m_status == MessageStatus::DELIVERED) {
            m_status = MessageStatus::READ;
            notifyObservers("read");
        }
    }

    void setSent() {
        if (m_status == MessageStatus::SENDING) {
            m_status = MessageStatus::SENT;
            notifyObservers("sent");
        }
    }

    MessageStatus getStatus() const { return m_status; }

    void attachMedia(std::shared_ptr<MediaProxy> media) {
        m_media = std::move(media);
    }

    std::shared_ptr<MediaProxy> getMedia() const { return m_media; }

    const MessageId& getId() const { return m_id; }
    const ConversationId& getConversationId() const { return m_conversationId; }
    const UserId& getSenderId() const { return m_senderId; }
    const std::string& getContent() const { return m_content; }
    MessageType getType() const { return m_type; }
    Timestamp getTimestamp() const { return m_timestamp; }

    using StatusObserver = std::function<void(const Message&, const std::string&)>;
    void addObserver(StatusObserver obs) {
        m_observers.push_back(std::move(obs));
    }

private:
    void notifyObservers(const std::string& event) {
        for (auto& obs : m_observers) {
            obs(*this, event);
        }
    }

    MessageId m_id;
    ConversationId m_conversationId;
    UserId m_senderId;
    std::string m_content;
    MessageType m_type;
    MessageStatus m_status;
    Timestamp m_timestamp;
    std::shared_ptr<MediaProxy> m_media;
    std::vector<DeliveryReceipt> m_receipts;
    std::vector<StatusObserver> m_observers;
};

// ---------- UserPresence (Observer Pattern Subject) ----------
class UserPresence {
public:
    explicit UserPresence(UserId uid)
        : m_userId(std::move(uid)), m_status(PresenceStatus::OFFLINE) {}

    void setStatus(PresenceStatus newStatus) {
        if (m_status != newStatus) {
            m_status = newStatus;
            if (newStatus == PresenceStatus::OFFLINE) {
                m_lastSeen = std::chrono::system_clock::now();
            }
            notifyAll();
        }
    }

    PresenceStatus getStatus() const { return m_status; }
    Timestamp getLastSeen() const { return m_lastSeen; }
    const UserId& getUserId() const { return m_userId; }

    using PresenceObserver = std::function<void(const UserPresence&)>;
    void subscribe(PresenceObserver obs) {
        m_observers.push_back(std::move(obs));
    }

private:
    void notifyAll() {
        for (auto& obs : m_observers) {
            obs(*this);
        }
    }

    UserId m_userId;
    PresenceStatus m_status;
    Timestamp m_lastSeen;
    std::vector<PresenceObserver> m_observers;
};

// ---------- Command Pattern: Message Commands ----------
class MessageCommand {
public:
    virtual ~MessageCommand() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual std::string description() const = 0;
};

class SendMessageCommand : public MessageCommand {
public:
    SendMessageCommand(std::shared_ptr<Message> msg,
                       std::shared_ptr<Conversation> conv)
        : m_message(std::move(msg)), m_conversation(std::move(conv)) {}

    void execute() override {
        m_conversation->addMessage(m_message);
        m_message->setSent();
        std::cout << "[Command] Sent message " << m_message->getId() << "\n";
    }

    void undo() override {
        m_conversation->removeMessage(m_message->getId());
        std::cout << "[Command] Undo send: deleted message "
                  << m_message->getId() << "\n";
    }

    std::string description() const override {
        return "SendMessage: " + m_message->getContent();
    }

private:
    std::shared_ptr<Message> m_message;
    std::shared_ptr<Conversation> m_conversation;
};

class DeleteMessageCommand : public MessageCommand {
public:
    DeleteMessageCommand(std::shared_ptr<Message> msg,
                         std::shared_ptr<Conversation> conv)
        : m_message(std::move(msg)), m_conversation(std::move(conv)) {}

    void execute() override {
        m_savedContent = m_message->getContent();
        m_conversation->removeMessage(m_message->getId());
        std::cout << "[Command] Deleted message " << m_message->getId() << "\n";
    }

    void undo() override {
        m_conversation->addMessage(m_message);
        std::cout << "[Command] Undo delete: restored message "
                  << m_message->getId() << "\n";
    }

    std::string description() const override {
        return "DeleteMessage: " + m_message->getId();
    }

private:
    std::shared_ptr<Message> m_message;
    std::shared_ptr<Conversation> m_conversation;
    std::string m_savedContent;
};

class ForwardMessageCommand : public MessageCommand {
public:
    ForwardMessageCommand(std::shared_ptr<Message> original,
                         std::shared_ptr<Conversation> targetConv,
                         UserId forwardedBy)
        : m_original(std::move(original)),
          m_targetConversation(std::move(targetConv)),
          m_forwardedBy(std::move(forwardedBy)) {}

    void execute() override {
        auto fwdMsg = std::make_shared<Message>(
            "fwd_" + m_original->getId(),
            m_targetConversation->getId(),
            m_forwardedBy,
            "[Forwarded] " + m_original->getContent(),
            m_original->getType()
        );
        m_forwardedMessage = fwdMsg;
        m_targetConversation->addMessage(fwdMsg);
        fwdMsg->setSent();
        std::cout << "[Command] Forwarded message " << m_original->getId()
                  << " to conversation " << m_targetConversation->getId() << "\n";
    }

    void undo() override {
        if (m_forwardedMessage) {
            m_targetConversation->removeMessage(m_forwardedMessage->getId());
        }
    }

    std::string description() const override {
        return "ForwardMessage: " + m_original->getId();
    }

private:
    std::shared_ptr<Message> m_original;
    std::shared_ptr<Conversation> m_targetConversation;
    UserId m_forwardedBy;
    std::shared_ptr<Message> m_forwardedMessage;
};

// ---------- Chain of Responsibility: Message Filters ----------
class MessageFilter {
public:
    virtual ~MessageFilter() = default;
    void setNext(std::shared_ptr<MessageFilter> next) {
        m_next = std::move(next);
    }
    virtual bool handle(std::shared_ptr<Message> msg) {
        if (m_next) return m_next->handle(std::move(msg));
        return true;
    }

protected:
    std::shared_ptr<MessageFilter> m_next;
};

class SpamFilter : public MessageFilter {
public:
    bool handle(std::shared_ptr<Message> msg) override {
        const std::vector<std::string> spamKeywords = {
            "buy now", "click here", "free money", "congratulations"
        };
        auto content = msg->getContent();
        std::transform(content.begin(), content.end(), content.begin(), ::tolower);

        for (auto& keyword : spamKeywords) {
            if (content.find(keyword) != std::string::npos) {
                std::cout << "[Filter:Spam] Blocked message " << msg->getId()
                          << " (contains spam keyword)\n";
                return false;
            }
        }
        std::cout << "[Filter:Spam] Message " << msg->getId() << " passed\n";
        return MessageFilter::handle(std::move(msg));
    }
};

class RateLimiterFilter : public MessageFilter {
public:
    explicit RateLimiterFilter(int maxPerSecond)
        : m_maxPerSecond(maxPerSecond) {
        m_windowStart = std::chrono::system_clock::now();
    }

    bool handle(std::shared_ptr<Message> msg) override {
        auto now = std::chrono::system_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
            now - m_windowStart).count();

        if (elapsed > 1000) {
            m_count = 0;
            m_windowStart = now;
        }

        m_count++;
        if (m_count > m_maxPerSecond) {
            std::cout << "[Filter:RateLimiter] Blocked message "
                      << msg->getId() << " (rate limit exceeded)\n";
            return false;
        }
        std::cout << "[Filter:RateLimiter] Message " << msg->getId()
                  << " passed (" << m_count << "/" << m_maxPerSecond << ")\n";
        return MessageFilter::handle(std::move(msg));
    }

private:
    int m_maxPerSecond;
    int m_count = 0;
    Timestamp m_windowStart;
};

// ---------- Conversation ----------
class Conversation {
public:
    Conversation(ConversationId id, ConversationType type)
        : m_id(std::move(id)), m_type(type) {}

    void addParticipant(UserId userId) {
        m_participants.insert(std::move(userId));
    }

    void removeParticipant(const UserId& userId) {
        m_participants.erase(userId);
    }

    void addMessage(std::shared_ptr<Message> msg) {
        m_messages[msg->getId()] = msg;
        m_messageOrder.push_back(msg->getId());
    }

    void removeMessage(const MessageId& msgId) {
        m_messages.erase(msgId);
        auto it = std::find(m_messageOrder.begin(), m_messageOrder.end(), msgId);
        if (it != m_messageOrder.end()) {
            m_messageOrder.erase(it);
        }
    }

    std::shared_ptr<Message> getMessage(const MessageId& msgId) const {
        auto it = m_messages.find(msgId);
        return it != m_messages.end() ? it->second : nullptr;
    }

    std::vector<std::shared_ptr<Message>> getMessageHistory(int limit = 50) const {
        std::vector<std::shared_ptr<Message>> history;
        int start = std::max(0, static_cast<int>(m_messageOrder.size()) - limit);
        for (size_t i = start; i < m_messageOrder.size(); ++i) {
            auto it = m_messages.find(m_messageOrder[i]);
            if (it != m_messages.end()) {
                history.push_back(it->second);
            }
        }
        return history;
    }

    bool isParticipant(const UserId& userId) const {
        return m_participants.count(userId) > 0;
    }

    const ConversationId& getId() const { return m_id; }
    ConversationType getType() const { return m_type; }
    const std::set<UserId>& getParticipants() const { return m_participants; }

private:
    ConversationId m_id;
    ConversationType m_type;
    std::set<UserId> m_participants;
    std::unordered_map<MessageId, std::shared_ptr<Message>> m_messages;
    std::vector<MessageId> m_messageOrder;
};

// ---------- Mediator: ChatServer ----------
class ChatServer {
public:
    void registerUser(std::shared_ptr<User> user) {
        m_users[user->getUserId()] = user;
        m_presence[user->getUserId()] =
            std::make_shared<UserPresence>(user->getUserId());
    }

    void createConversation(std::shared_ptr<Conversation> conv) {
        m_conversations[conv->getId()] = conv;
    }

    bool sendMessage(std::shared_ptr<Message> msg,
                     std::shared_ptr<Conversation> conv) {
        if (!m_filterChain || m_filterChain->handle(msg)) {
            auto cmd = std::make_shared<SendMessageCommand>(msg, conv);
            cmd->execute();
            m_commandHistory.push_back(cmd);

            // Fan-out delivery receipts to all participants
            for (auto& participantId : conv->getParticipants()) {
                if (participantId != msg->getSenderId()) {
                    auto receipt = std::make_shared<DeliveryReceipt>(
                        msg->getId(), participantId);
                    m_receipts[msg->getId()].push_back(receipt);

                    // Notify via push notification
                    auto& presence = m_presence[participantId];
                    if (presence->getStatus() != PresenceStatus::ONLINE) {
                        sendPushNotification(participantId,
                            "New message from " + msg->getSenderId());
                    }
                }
            }
            return true;
        }
        return false;
    }

    void markAsDelivered(const MessageId& msgId, const UserId& userId) {
        for (auto& receipt : m_receipts[msgId]) {
            if (receipt->getUserId() == userId) {
                receipt->updateStatus(DeliveryStatus::DELIVERED);
                std::cout << "[Server] Message " << msgId << " delivered to "
                          << userId << "\n";
                break;
            }
        }
    }

    void markAsRead(const MessageId& msgId, const UserId& userId) {
        for (auto& receipt : m_receipts[msgId]) {
            if (receipt->getUserId() == userId) {
                receipt->updateStatus(DeliveryStatus::READ);
                std::cout << "[Server] Message " << msgId << " read by "
                          << userId << "\n";
                break;
            }
        }
    }

    void setFilterChain(std::shared_ptr<MessageFilterChain> chain) {
        m_filterChain = std::move(chain);
    }

    std::shared_ptr<UserPresence> getPresence(const UserId& uid) {
        return m_presence[uid];
    }

    void undoLastCommand() {
        if (!m_commandHistory.empty()) {
            auto cmd = m_commandHistory.back();
            cmd->undo();
            m_commandHistory.pop_back();
        }
    }

private:
    void sendPushNotification(const UserId& userId, const std::string& message) {
        std::cout << "[PushNotification] To " << userId << ": " << message << "\n";
    }

    std::unordered_map<UserId, std::shared_ptr<User>> m_users;
    std::unordered_map<UserId, std::shared_ptr<UserPresence>> m_presence;
    std::unordered_map<ConversationId, std::shared_ptr<Conversation>> m_conversations;
    std::unordered_map<MessageId, std::vector<std::shared_ptr<DeliveryReceipt>>> m_receipts;
    std::vector<std::shared_ptr<MessageCommand>> m_commandHistory;
    std::shared_ptr<MessageFilterChain> m_filterChain;
};

// ---------- MessageFilterChain (Chain of Responsibility) ----------
class MessageFilterChain {
public:
    void addFilter(std::shared_ptr<MessageFilter> filter) {
        if (!m_head) {
            m_head = filter;
        } else {
            m_tail->setNext(filter);
        }
        m_tail = filter;
    }

    bool handle(std::shared_ptr<Message> msg) {
        if (m_head) return m_head->handle(std::move(msg));
        return true;
    }

private:
    std::shared_ptr<MessageFilter> m_head;
    std::shared_ptr<MessageFilter> m_tail;
};

// ---------- User ----------
class User {
public:
    User(UserId uid, std::string displayName)
        : m_userId(std::move(uid)), m_displayName(std::move(displayName)) {}

    const UserId& getUserId() const { return m_userId; }
    const std::string& getDisplayName() const { return m_displayName; }

    void setPresence(std::shared_ptr<UserPresence> presence) {
        m_presence = presence;
    }

    std::shared_ptr<UserPresence> getPresence() const { return m_presence; }

    void addDevice(const std::string& deviceId) {
        m_devices.push_back(deviceId);
    }

private:
    UserId m_userId;
    std::string m_displayName;
    std::shared_ptr<UserPresence> m_presence;
    std::vector<std::string> m_devices;
};

// ---------- Main: Demonstration ----------
int main() {
    std::cout << "=== WhatsApp/Messenger System Demo ===\n\n";

    // Create server (Mediator)
    ChatServer server;

    // Create users
    auto alice = std::make_shared<User>("alice", "Alice Johnson");
    auto bob = std::make_shared<User>("bob", "Bob Smith");
    auto charlie = std::make_shared<User>("charlie", "Charlie Brown");

    server.registerUser(alice);
    server.registerUser(bob);
    server.registerUser(charlie);

    // Setup presence
    auto alicePresence = server.getPresence("alice");
    auto bobPresence = server.getPresence("bob");

    alicePresence->setStatus(PresenceStatus::ONLINE);
    bobPresence->setStatus(PresenceStatus::ONLINE);

    // Bob subscribes to Alice's presence
    bobPresence->subscribe([](const UserPresence& p) {
        std::cout << "[PresenceObserver] " << p.getUserId()
                  << " is now "
                  << (p.getStatus() == PresenceStatus::ONLINE ? "ONLINE" : "OFFLINE")
                  << "\n";
    });

    // Create conversations
    auto dm = std::make_shared<Conversation>("dm_alice_bob", ConversationType::ONE_ON_ONE);
    dm->addParticipant("alice");
    dm->addParticipant("bob");
    server.createConversation(dm);

    auto group = std::make_shared<Conversation>("group_friends", ConversationType::GROUP);
    group->addParticipant("alice");
    group->addParticipant("bob");
    group->addParticipant("charlie");
    server.createConversation(group);

    // Setup filter chain
    auto filterChain = std::make_shared<MessageFilterChain>();
    filterChain->addFilter(std::make_shared<SpamFilter>());
    filterChain->addFilter(std::make_shared<RateLimiterFilter>(5));
    server.setFilterChain(filterChain);

    // Send messages
    auto msg1 = std::make_shared<Message>("msg1", "dm_alice_bob", "alice",
                                          "Hey Bob, how are you?", MessageType::TEXT);
    server.sendMessage(msg1, dm);

    auto msg2 = std::make_shared<Message>("msg2", "dm_alice_bob", "bob",
                                          "I'm great, thanks!", MessageType::TEXT);
    server.sendMessage(msg2, dm);

    // Send spam (should be blocked)
    auto spam = std::make_shared<Message>("spam1", "dm_alice_bob", "alice",
                                          "Buy now! Free money!!!", MessageType::TEXT);
    server.sendMessage(spam, dm);

    // Media sharing via proxy
    auto photo = std::make_shared<MediaAttachment>(
        "file_001", "vacation.jpg", 5242880, "image/jpeg");
    auto photoProxy = std::make_shared<MediaProxy>(photo);

    auto mediaMsg = std::make_shared<Message>("msg3", "dm_alice_bob", "alice",
                                              "Check out this photo!", MessageType::IMAGE);
    mediaMsg->attachMedia(photoProxy);
    server.sendMessage(mediaMsg, dm);

    // Lazy-load media
    std::cout << "\n[Client] Loading thumbnail...\n";
    std::cout << "Thumbnail URL: " << photoProxy->getThumbnail() << "\n";

    std::cout << "[Client] User clicks to view full resolution...\n";
    std::cout << "Full URL: " << photoProxy->getFullResolution() << "\n";

    // Delivery receipts
    server.markAsDelivered("msg1", "bob");
    server.markAsRead("msg1", "bob");

    // Alice goes offline — triggers observer notification to Bob
    alicePresence->setStatus(PresenceStatus::OFFLINE);

    // Message history
    std::cout << "\n--- Message History (DM) ---\n";
    for (auto& msg : dm->getMessageHistory(10)) {
        std::cout << "[" << msg->getSenderId() << "]: " << msg->getContent()
                  << " (status: " << static_cast<int>(msg->getStatus()) << ")\n";
    }

    // Undo last command
    std::cout << "\n[Server] Undoing last command...\n";
    server.undoLastCommand();

    // Group chat
    auto groupMsg = std::make_shared<Message>("gmsg1", "group_friends", "alice",
                                              "Hello everyone!", MessageType::TEXT);
    server.sendMessage(groupMsg, group);

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Enums ----------
const MessageStatus = Object.freeze({
  SENDING: 'SENDING',
  SENT: 'SENT',
  DELIVERED: 'DELIVERED',
  READ: 'READ',
});

const MessageType = Object.freeze({
  TEXT: 'TEXT',
  IMAGE: 'IMAGE',
  VIDEO: 'VIDEO',
  DOCUMENT: 'DOCUMENT',
  SYSTEM: 'SYSTEM',
});

const PresenceStatus = Object.freeze({
  ONLINE: 'ONLINE',
  OFFLINE: 'OFFLINE',
  AWAY: 'AWAY',
});

const ConversationType = Object.freeze({
  ONE_ON_ONE: 'ONE_ON_ONE',
  GROUP: 'GROUP',
});

const DeliveryStatus = Object.freeze({
  PENDING: 'PENDING',
  SENT_TO_SERVER: 'SENT_TO_SERVER',
  DELIVERED: 'DELIVERED',
  READ: 'READ',
});

// ---------- DeliveryReceipt ----------
class DeliveryReceipt {
  constructor(messageId, userId) {
    this.messageId = messageId;
    this.userId = userId;
    this._status = DeliveryStatus.PENDING;
    this.timestamp = new Date();
  }

  updateStatus(newStatus) {
    this._status = newStatus;
    this.timestamp = new Date();
  }

  get status() { return this._status; }
}

// ---------- MediaAttachment (Real Subject) ----------
class MediaAttachment {
  constructor(fileId, fileName, fileSize, mimeType) {
    this.fileId = fileId;
    this.fileName = fileName;
    this.fileSize = fileSize;
    this.mimeType = mimeType;
    this._fullResLoaded = false;
  }

  getThumbnail() {
    return `https://cdn.example.com/thumbnails/${this.fileId}.jpg`;
  }

  getFullResolution() {
    this._fullResLoaded = true;
    return `https://cdn.example.com/files/${this.fileId}/full`;
  }

  getInfo() {
    return `${this.fileName} (${this.fileSize} bytes, ${this.mimeType})`;
  }
}

// ---------- MediaProxy (Proxy Pattern) ----------
class MediaProxy {
  constructor(realAttachment) {
    this._realAttachment = realAttachment;
  }

  getThumbnail() {
    return this._realAttachment.getThumbnail();
  }

  getFullResolution() {
    console.log(`[Proxy] Lazy-loading full-resolution media: ${this._realAttachment.fileName}`);
    return this._realAttachment.getFullResolution();
  }

  getFileInfo() {
    return this._realAttachment.getInfo();
  }
}

// ---------- UserPresence (Observer Pattern Subject) ----------
class UserPresence {
  constructor(userId) {
    this.userId = userId;
    this._status = PresenceStatus.OFFLINE;
    this.lastSeen = new Date();
    this._observers = [];
  }

  subscribe(observer) {
    this._observers.push(observer);
  }

  unsubscribe(observer) {
    this._observers = this._observers.filter(o => o !== observer);
  }

  setStatus(newStatus) {
    if (this._status !== newStatus) {
      const oldStatus = this._status;
      this._status = newStatus;
      if (newStatus === PresenceStatus.OFFLINE) {
        this.lastSeen = new Date();
      }
      this._notifyAll(oldStatus);
    }
  }

  get status() { return this._status; }

  _notifyAll(oldStatus) {
    for (const observer of this._observers) {
      observer(this, oldStatus);
    }
  }
}

// ---------- Message (State Pattern) ----------
class Message {
  constructor(id, conversationId, senderId, content, type = MessageType.TEXT) {
    this.id = id;
    this.conversationId = conversationId;
    this.senderId = senderId;
    this._content = content;
    this._type = type;
    this._status = MessageStatus.SENDING;
    this.timestamp = new Date();
    this._media = null;
    this._observers = [];
    this._receipts = [];
  }

  addObserver(observer) {
    this._observers.push(observer);
  }

  _notifyObservers(event) {
    for (const obs of this._observers) {
      obs(this, event);
    }
  }

  setSent() {
    if (this._status === MessageStatus.SENDING) {
      this._status = MessageStatus.SENT;
      this._notifyObservers('sent');
    }
  }

  setDelivered() {
    if (this._status === MessageStatus.SENT) {
      this._status = MessageStatus.DELIVERED;
      this._notifyObservers('delivered');
    }
  }

  setRead() {
    if (this._status === MessageStatus.DELIVERED) {
      this._status = MessageStatus.READ;
      this._notifyObservers('read');
    }
  }

  get status() { return this._status; }
  get content() { return this._content; }
  get type() { return this._type; }

  attachMedia(mediaProxy) {
    this._media = mediaProxy;
  }

  get media() { return this._media; }
}

// ---------- Conversation ----------
class Conversation {
  constructor(id, type) {
    this.id = id;
    this.type = type;
    this._participants = new Set();
    this._messages = new Map();
    this._messageOrder = [];
    this.lastActivity = new Date();
  }

  addParticipant(userId) {
    this._participants.add(userId);
  }

  removeParticipant(userId) {
    this._participants.delete(userId);
  }

  addMessage(message) {
    this._messages.set(message.id, message);
    this._messageOrder.push(message.id);
    this.lastActivity = new Date();
  }

  removeMessage(messageId) {
    this._messages.delete(messageId);
    this._messageOrder = this._messageOrder.filter(id => id !== messageId);
  }

  getMessage(messageId) {
    return this._messages.get(messageId) || null;
  }

  getMessageHistory(limit = 50) {
    const start = Math.max(0, this._messageOrder.length - limit);
    return this._messageOrder.slice(start).map(id => this._messages.get(id));
  }

  isParticipant(userId) {
    return this._participants.has(userId);
  }

  get participants() { return [...this._participants]; }
}

// ---------- Command Pattern: Message Commands ----------
class MessageCommand {
  execute() { throw new Error('Not implemented'); }
  undo() { throw new Error('Not implemented'); }
  description() { throw new Error('Not implemented'); }
}

class SendMessageCommand extends MessageCommand {
  constructor(message, conversation) {
    super();
    this._message = message;
    this._conversation = conversation;
  }

  execute() {
    this._conversation.addMessage(this._message);
    this._message.setSent();
    console.log(`[Command] Sent message ${this._message.id}`);
  }

  undo() {
    this._conversation.removeMessage(this._message.id);
    console.log(`[Command] Undo send: deleted message ${this._message.id}`);
  }

  description() { return `SendMessage: ${this._message.content}`; }
}

class DeleteMessageCommand extends MessageCommand {
  constructor(message, conversation) {
    super();
    this._message = message;
    this._conversation = conversation;
    this._savedContent = null;
  }

  execute() {
    this._savedContent = this._message.content;
    this._conversation.removeMessage(this._message.id);
    console.log(`[Command] Deleted message ${this._message.id}`);
  }

  undo() {
    this._conversation.addMessage(this._message);
    console.log(`[Command] Undo delete: restored message ${this._message.id}`);
  }

  description() { return `DeleteMessage: ${this._message.id}`; }
}

// ---------- Chain of Responsibility: Message Filters ----------
class MessageFilter {
  setNext(filter) {
    this._next = filter;
    return filter;
  }

  handle(message) {
    if (this._next) {
      return this._next.handle(message);
    }
    return true;
  }
}

class SpamFilter extends MessageFilter {
  handle(message) {
    const spamKeywords = ['buy now', 'click here', 'free money', 'congratulations'];
    const content = message.content.toLowerCase();

    for (const keyword of spamKeywords) {
      if (content.includes(keyword)) {
        console.log(`[Filter:Spam] Blocked message ${message.id} (spam)`);
        return false;
      }
    }
    console.log(`[Filter:Spam] Message ${message.id} passed`);
    return super.handle(message);
  }
}

class RateLimiterFilter extends MessageFilter {
  constructor(maxPerSecond) {
    super();
    this._maxPerSecond = maxPerSecond;
    this._count = 0;
    this._windowStart = Date.now();
  }

  handle(message) {
    const now = Date.now();
    if (now - this._windowStart > 1000) {
      this._count = 0;
      this._windowStart = now;
    }

    this._count++;
    if (this._count > this._maxPerSecond) {
      console.log(`[Filter:RateLimiter] Blocked message ${message.id} (rate limit)`);
      return false;
    }
    console.log(`[Filter:RateLimiter] Message ${message.id} passed (${this._count}/${this._maxPerSecond})`);
    return super.handle(message);
  }
}

class MessageFilterChain {
  constructor() {
    this._head = null;
    this._tail = null;
  }

  addFilter(filter) {
    if (!this._head) {
      this._head = filter;
    } else {
      this._tail.setNext(filter);
    }
    this._tail = filter;
  }

  handle(message) {
    if (this._head) {
      return this._head.handle(message);
    }
    return true;
  }
}

// ---------- ChatServer (Mediator) ----------
class ChatServer {
  constructor() {
    this._users = new Map();
    this._presence = new Map();
    this._conversations = new Map();
    this._receipts = new Map();
    this._commandHistory = [];
    this._filterChain = null;
  }

  registerUser(user) {
    this._users.set(user.userId, user);
    this._presence.set(user.userId, new UserPresence(user.userId));
  }

  createConversation(conversation) {
    this._conversations.set(conversation.id, conversation);
  }

  setFilterChain(chain) {
    this._filterChain = chain;
  }

  getPresence(userId) {
    return this._presence.get(userId) || null;
  }

  sendMessage(message, conversation) {
    if (this._filterChain && !this._filterChain.handle(message)) {
      return false;
    }

    const cmd = new SendMessageCommand(message, conversation);
    cmd.execute();
    this._commandHistory.push(cmd);

    for (const participantId of conversation.participants) {
      if (participantId !== message.senderId) {
        const receipt = new DeliveryReceipt(message.id, participantId);
        if (!this._receipts.has(message.id)) {
          this._receipts.set(message.id, []);
        }
        this._receipts.get(message.id).push(receipt);

        const presence = this._presence.get(participantId);
        if (presence && presence.status !== PresenceStatus.ONLINE) {
          this._sendPushNotification(participantId,
            `New message from ${message.senderId}`);
        }
      }
    }
    return true;
  }

  markAsDelivered(messageId, userId) {
    const receipts = this._receipts.get(messageId) || [];
    for (const receipt of receipts) {
      if (receipt.userId === userId) {
        receipt.updateStatus(DeliveryStatus.DELIVERED);
        console.log(`[Server] Message ${messageId} delivered to ${userId}`);
        break;
      }
    }
  }

  markAsRead(messageId, userId) {
    const receipts = this._receipts.get(messageId) || [];
    for (const receipt of receipts) {
      if (receipt.userId === userId) {
        receipt.updateStatus(DeliveryStatus.READ);
        console.log(`[Server] Message ${messageId} read by ${userId}`);
        break;
      }
    }
  }

  undoLastCommand() {
    if (this._commandHistory.length > 0) {
      const cmd = this._commandHistory.pop();
      cmd.undo();
    }
  }

  _sendPushNotification(userId, message) {
    console.log(`[PushNotification] To ${userId}: ${message}`);
  }
}

// ---------- User ----------
class User {
  constructor(userId, displayName) {
    this.userId = userId;
    this.displayName = displayName;
    this._devices = [];
  }
}

// ---------- Main: Demonstration ----------
console.log('=== WhatsApp/Messenger System Demo (JavaScript) ===\n');

const server = new ChatServer();

const alice = new User('alice', 'Alice Johnson');
const bob = new User('bob', 'Bob Smith');
const charlie = new User('charlie', 'Charlie Brown');

server.registerUser(alice);
server.registerUser(bob);
server.registerUser(charlie);

const alicePresence = server.getPresence('alice');
const bobPresence = server.getPresence('bob');

alicePresence.setStatus(PresenceStatus.ONLINE);
bobPresence.setStatus(PresenceStatus.ONLINE);

bobPresence.subscribe((presence, oldStatus) => {
  console.log(`[PresenceObserver] ${presence.userId} is now ${presence.status}`);
});

const dm = new Conversation('dm_alice_bob', ConversationType.ONE_ON_ONE);
dm.addParticipant('alice');
dm.addParticipant('bob');
server.createConversation(dm);

const group = new Conversation('group_friends', ConversationType.GROUP);
group.addParticipant('alice');
group.addParticipant('bob');
group.addParticipant('charlie');
server.createConversation(group);

const filterChain = new MessageFilterChain();
filterChain.addFilter(new SpamFilter());
filterChain.addFilter(new RateLimiterFilter(5));
server.setFilterChain(filterChain);

const msg1 = new Message('msg1', 'dm_alice_bob', 'alice', 'Hey Bob, how are you?');
server.sendMessage(msg1, dm);

const msg2 = new Message('msg2', 'dm_alice_bob', 'bob', "I'm great, thanks!");
server.sendMessage(msg2, dm);

const spam = new Message('spam1', 'dm_alice_bob', 'alice', 'Buy now! Free money!!!');
server.sendMessage(spam, dm);

const photo = new MediaAttachment('file_001', 'vacation.jpg', 5242880, 'image/jpeg');
const photoProxy = new MediaProxy(photo);

const mediaMsg = new Message('msg3', 'dm_alice_bob', 'alice', 'Check out this photo!', MessageType.IMAGE);
mediaMsg.attachMedia(photoProxy);
server.sendMessage(mediaMsg, dm);

console.log('\n[Client] Loading thumbnail...');
console.log('Thumbnail URL:', photoProxy.getThumbnail());
console.log('[Client] User clicks to view full resolution...');
console.log('Full URL:', photoProxy.getFullResolution());

server.markAsDelivered('msg1', 'bob');
server.markAsRead('msg1', 'bob');

alicePresence.setStatus(PresenceStatus.OFFLINE);

console.log('\n--- Message History (DM) ---');
for (const msg of dm.getMessageHistory(10)) {
  console.log(`[${msg.senderId}]: ${msg.content} (status: ${msg.status})`);
}

console.log('\n[Server] Undoing last command...');
server.undoLastCommand();

const groupMsg = new Message('gmsg1', 'group_friends', 'alice', 'Hello everyone!');
server.sendMessage(groupMsg, group);

console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
// ---------- Enums ----------
enum MessageStatus { SENDING = 'SENDING', SENT = 'SENT', DELIVERED = 'DELIVERED', READ = 'READ' }
enum MessageType { TEXT = 'TEXT', IMAGE = 'IMAGE', VIDEO = 'VIDEO', DOCUMENT = 'DOCUMENT', SYSTEM = 'SYSTEM' }
enum PresenceStatus { ONLINE = 'ONLINE', OFFLINE = 'OFFLINE', AWAY = 'AWAY' }
enum ConversationType { ONE_ON_ONE = 'ONE_ON_ONE', GROUP = 'GROUP' }
enum DeliveryStatus { PENDING = 'PENDING', SENT_TO_SERVER = 'SENT_TO_SERVER', DELIVERED = 'DELIVERED', READ = 'READ' }

// ---------- Interfaces ----------
interface IMessageObserver {
  (message: Message, event: string): void;
}

interface IPresenceObserver {
  (presence: UserPresence, oldStatus: PresenceStatus): void;
}

interface IMedia {
  getThumbnail(): string;
  getFullResolution(): string;
}

// ---------- DeliveryReceipt ----------
class DeliveryReceipt {
  private _status: DeliveryStatus = DeliveryStatus.PENDING;
  public readonly timestamp: Date = new Date();

  constructor(
    public readonly messageId: string,
    public readonly userId: string
  ) {}

  updateStatus(newStatus: DeliveryStatus): void {
    this._status = newStatus;
    this.timestamp = new Date();
  }

  get status(): DeliveryStatus { return this._status; }
}

// ---------- MediaAttachment (Real Subject) ----------
class MediaAttachment implements IMedia {
  private _fullResLoaded: boolean = false;

  constructor(
    public readonly fileId: string,
    public readonly fileName: string,
    public readonly fileSize: number,
    public readonly mimeType: string
  ) {}

  getThumbnail(): string {
    return `https://cdn.example.com/thumbnails/${this.fileId}.jpg`;
  }

  getFullResolution(): string {
    this._fullResLoaded = true;
    return `https://cdn.example.com/files/${this.fileId}/full`;
  }

  getInfo(): string {
    return `${this.fileName} (${this.fileSize} bytes, ${this.mimeType})`;
  }
}

// ---------- MediaProxy (Proxy Pattern) ----------
class MediaProxy implements IMedia {
  constructor(private readonly _realAttachment: MediaAttachment) {}

  getThumbnail(): string {
    return this._realAttachment.getThumbnail();
  }

  getFullResolution(): string {
    console.log(`[Proxy] Lazy-loading full-resolution media: ${this._realAttachment.fileName}`);
    return this._realAttachment.getFullResolution();
  }

  getFileInfo(): string {
    return this._realAttachment.getInfo();
  }
}

// ---------- UserPresence (Observer Subject) ----------
class UserPresence {
  private _status: PresenceStatus = PresenceStatus.OFFLINE;
  public lastSeen: Date = new Date();
  private _observers: IPresenceObserver[] = [];

  constructor(public readonly userId: string) {}

  subscribe(observer: IPresenceObserver): void {
    this._observers.push(observer);
  }

  unsubscribe(observer: IPresenceObserver): void {
    this._observers = this._observers.filter(o => o !== observer);
  }

  setStatus(newStatus: PresenceStatus): void {
    if (this._status !== newStatus) {
      const oldStatus = this._status;
      this._status = newStatus;
      if (newStatus === PresenceStatus.OFFLINE) {
        this.lastSeen = new Date();
      }
      this._notifyAll(oldStatus);
    }
  }

  get status(): PresenceStatus { return this._status; }

  private _notifyAll(oldStatus: PresenceStatus): void {
    for (const observer of this._observers) {
      observer(this, oldStatus);
    }
  }
}

// ---------- Message (State Pattern) ----------
class Message {
  private _status: MessageStatus = MessageStatus.SENDING;
  public readonly timestamp: Date = new Date();
  private _media: MediaProxy | null = null;
  private _observers: IMessageObserver[] = [];
  private _receipts: DeliveryReceipt[] = [];

  constructor(
    public readonly id: string,
    public readonly conversationId: string,
    public readonly senderId: string,
    private _content: string,
    private _type: MessageType = MessageType.TEXT
  ) {}

  addObserver(observer: IMessageObserver): void {
    this._observers.push(observer);
  }

  private _notifyObservers(event: string): void {
    for (const obs of this._observers) {
      obs(this, event);
    }
  }

  setSent(): void {
    if (this._status === MessageStatus.SENDING) {
      this._status = MessageStatus.SENT;
      this._notifyObservers('sent');
    }
  }

  setDelivered(): void {
    if (this._status === MessageStatus.SENT) {
      this._status = MessageStatus.DELIVERED;
      this._notifyObservers('delivered');
    }
  }

  setRead(): void {
    if (this._status === MessageStatus.DELIVERED) {
      this._status = MessageStatus.READ;
      this._notifyObservers('read');
    }
  }

  get status(): MessageStatus { return this._status; }
  get content(): string { return this._content; }
  get type(): MessageType { return this._type; }

  attachMedia(media: MediaProxy): void {
    this._media = media;
  }

  get media(): MediaProxy | null { return this._media; }
}

// ---------- Conversation ----------
class Conversation {
  private _participants: Set<string> = new Set();
  private _messages: Map<string, Message> = new Map();
  private _messageOrder: string[] = [];
  public lastActivity: Date = new Date();

  constructor(
    public readonly id: string,
    public readonly type: ConversationType
  ) {}

  addParticipant(userId: string): void {
    this._participants.add(userId);
  }

  removeParticipant(userId: string): void {
    this._participants.delete(userId);
  }

  addMessage(message: Message): void {
    this._messages.set(message.id, message);
    this._messageOrder.push(message.id);
    this.lastActivity = new Date();
  }

  removeMessage(messageId: string): void {
    this._messages.delete(messageId);
    this._messageOrder = this._messageOrder.filter(id => id !== messageId);
  }

  getMessage(messageId: string): Message | null {
    return this._messages.get(messageId) ?? null;
  }

  getMessageHistory(limit: number = 50): Message[] {
    const start = Math.max(0, this._messageOrder.length - limit);
    return this._messageOrder.slice(start).map(id => this._messages.get(id)!);
  }

  isParticipant(userId: string): boolean {
    return this._participants.has(userId);
  }

  get participants(): string[] { return [...this._participants]; }
}

// ---------- Command Pattern ----------
interface IMessageCommand {
  execute(): void;
  undo(): void;
  description(): string;
}

class SendMessageCommand implements IMessageCommand {
  constructor(
    private _message: Message,
    private _conversation: Conversation
  ) {}

  execute(): void {
    this._conversation.addMessage(this._message);
    this._message.setSent();
    console.log(`[Command] Sent message ${this._message.id}`);
  }

  undo(): void {
    this._conversation.removeMessage(this._message.id);
    console.log(`[Command] Undo send: deleted message ${this._message.id}`);
  }

  description(): string { return `SendMessage: ${this._message.content}`; }
}

class DeleteMessageCommand implements IMessageCommand {
  private _savedContent: string | null = null;

  constructor(
    private _message: Message,
    private _conversation: Conversation
  ) {}

  execute(): void {
    this._savedContent = this._message.content;
    this._conversation.removeMessage(this._message.id);
    console.log(`[Command] Deleted message ${this._message.id}`);
  }

  undo(): void {
    this._conversation.addMessage(this._message);
    console.log(`[Command] Undo delete: restored message ${this._message.id}`);
  }

  description(): string { return `DeleteMessage: ${this._message.id}`; }
}

// ---------- Chain of Responsibility ----------
abstract class MessageFilter {
  protected _next: MessageFilter | null = null;

  setNext(filter: MessageFilter): MessageFilter {
    this._next = filter;
    return filter;
  }

  handle(message: Message): boolean {
    if (this._next) return this._next.handle(message);
    return true;
  }
}

class SpamFilter extends MessageFilter {
  handle(message: Message): boolean {
    const spamKeywords = ['buy now', 'click here', 'free money', 'congratulations'];
    const content = message.content.toLowerCase();

    for (const keyword of spamKeywords) {
      if (content.includes(keyword)) {
        console.log(`[Filter:Spam] Blocked message ${message.id} (spam)`);
        return false;
      }
    }
    console.log(`[Filter:Spam] Message ${message.id} passed`);
    return super.handle(message);
  }
}

class RateLimiterFilter extends MessageFilter {
  private _count: number = 0;
  private _windowStart: number = Date.now();

  constructor(private _maxPerSecond: number) {
    super();
  }

  handle(message: Message): boolean {
    const now = Date.now();
    if (now - this._windowStart > 1000) {
      this._count = 0;
      this._windowStart = now;
    }

    this._count++;
    if (this._count > this._maxPerSecond) {
      console.log(`[Filter:RateLimiter] Blocked message ${message.id} (rate limit)`);
      return false;
    }
    console.log(`[Filter:RateLimiter] Message ${message.id} passed (${this._count}/${this._maxPerSecond})`);
    return super.handle(message);
  }
}

class MessageFilterChain {
  private _head: MessageFilter | null = null;
  private _tail: MessageFilter | null = null;

  addFilter(filter: MessageFilter): void {
    if (!this._head) {
      this._head = filter;
    } else if (this._tail) {
      this._tail.setNext(filter);
    }
    this._tail = filter;
  }

  handle(message: Message): boolean {
    return this._head ? this._head.handle(message) : true;
  }
}

// ---------- ChatServer (Mediator) ----------
class ChatServer {
  private _users: Map<string, User> = new Map();
  private _presence: Map<string, UserPresence> = new Map();
  private _conversations: Map<string, Conversation> = new Map();
  private _receipts: Map<string, DeliveryReceipt[]> = new Map();
  private _commandHistory: IMessageCommand[] = [];
  private _filterChain: MessageFilterChain | null = null;

  registerUser(user: User): void {
    this._users.set(user.userId, user);
    this._presence.set(user.userId, new UserPresence(user.userId));
  }

  createConversation(conversation: Conversation): void {
    this._conversations.set(conversation.id, conversation);
  }

  setFilterChain(chain: MessageFilterChain): void {
    this._filterChain = chain;
  }

  getPresence(userId: string): UserPresence | null {
    return this._presence.get(userId) ?? null;
  }

  sendMessage(message: Message, conversation: Conversation): boolean {
    if (this._filterChain && !this._filterChain.handle(message)) {
      return false;
    }

    const cmd = new SendMessageCommand(message, conversation);
    cmd.execute();
    this._commandHistory.push(cmd);

    for (const participantId of conversation.participants) {
      if (participantId !== message.senderId) {
        const receipt = new DeliveryReceipt(message.id, participantId);
        if (!this._receipts.has(message.id)) {
          this._receipts.set(message.id, []);
        }
        this._receipts.get(message.id)!.push(receipt);

        const presence = this._presence.get(participantId);
        if (presence && presence.status !== PresenceStatus.ONLINE) {
          this._sendPushNotification(participantId, `New message from ${message.senderId}`);
        }
      }
    }
    return true;
  }

  markAsDelivered(messageId: string, userId: string): void {
    const receipts = this._receipts.get(messageId) ?? [];
    for (const receipt of receipts) {
      if (receipt.userId === userId) {
        receipt.updateStatus(DeliveryStatus.DELIVERED);
        console.log(`[Server] Message ${messageId} delivered to ${userId}`);
        break;
      }
    }
  }

  markAsRead(messageId: string, userId: string): void {
    const receipts = this._receipts.get(messageId) ?? [];
    for (const receipt of receipts) {
      if (receipt.userId === userId) {
        receipt.updateStatus(DeliveryStatus.READ);
        console.log(`[Server] Message ${messageId} read by ${userId}`);
        break;
      }
    }
  }

  undoLastCommand(): void {
    const cmd = this._commandHistory.pop();
    cmd?.undo();
  }

  private _sendPushNotification(userId: string, message: string): void {
    console.log(`[PushNotification] To ${userId}: ${message}`);
  }
}

// ---------- User ----------
class User {
  private _devices: string[] = [];

  constructor(
    public readonly userId: string,
    public readonly displayName: string
  ) {}

  addDevice(deviceId: string): void {
    this._devices.push(deviceId);
  }
}

// ---------- Main: Demonstration ----------
function main(): void {
  console.log('=== WhatsApp/Messenger System Demo (TypeScript) ===\n');

  const server = new ChatServer();

  const alice = new User('alice', 'Alice Johnson');
  const bob = new User('bob', 'Bob Smith');
  const charlie = new User('charlie', 'Charlie Brown');

  server.registerUser(alice);
  server.registerUser(bob);
  server.registerUser(charlie);

  const alicePresence = server.getPresence('alice')!;
  const bobPresence = server.getPresence('bob')!;

  alicePresence.setStatus(PresenceStatus.ONLINE);
  bobPresence.setStatus(PresenceStatus.ONLINE);

  bobPresence.subscribe((presence: UserPresence, oldStatus: PresenceStatus) => {
    console.log(`[PresenceObserver] ${presence.userId} is now ${presence.status}`);
  });

  const dm = new Conversation('dm_alice_bob', ConversationType.ONE_ON_ONE);
  dm.addParticipant('alice');
  dm.addParticipant('bob');
  server.createConversation(dm);

  const group = new Conversation('group_friends', ConversationType.GROUP);
  group.addParticipant('alice');
  group.addParticipant('bob');
  group.addParticipant('charlie');
  server.createConversation(group);

  const filterChain = new MessageFilterChain();
  filterChain.addFilter(new SpamFilter());
  filterChain.addFilter(new RateLimiterFilter(5));
  server.setFilterChain(filterChain);

  const msg1 = new Message('msg1', 'dm_alice_bob', 'alice', 'Hey Bob, how are you?');
  server.sendMessage(msg1, dm);

  const msg2 = new Message('msg2', 'dm_alice_bob', 'bob', "I'm great, thanks!");
  server.sendMessage(msg2, dm);

  const spam = new Message('spam1', 'dm_alice_bob', 'alice', 'Buy now! Free money!!!');
  server.sendMessage(spam, dm);

  const photo = new MediaAttachment('file_001', 'vacation.jpg', 5242880, 'image/jpeg');
  const photoProxy = new MediaProxy(photo);

  const mediaMsg = new Message('msg3', 'dm_alice_bob', 'alice', 'Check out this photo!', MessageType.IMAGE);
  mediaMsg.attachMedia(photoProxy);
  server.sendMessage(mediaMsg, dm);

  console.log('\n[Client] Loading thumbnail...');
  console.log('Thumbnail URL:', photoProxy.getThumbnail());
  console.log('[Client] User clicks to view full resolution...');
  console.log('Full URL:', photoProxy.getFullResolution());

  server.markAsDelivered('msg1', 'bob');
  server.markAsRead('msg1', 'bob');

  alicePresence.setStatus(PresenceStatus.OFFLINE);

  console.log('\n--- Message History (DM) ---');
  for (const msg of dm.getMessageHistory(10)) {
    console.log(`[${msg.senderId}]: ${msg.content} (status: ${msg.status})`);
  }

  console.log('\n[Server] Undoing last command...');
  server.undoLastCommand();

  const groupMsg = new Message('gmsg1', 'group_friends', 'alice', 'Hello everyone!');
  server.sendMessage(groupMsg, group);

  console.log('\n=== Demo Complete ===');
}

main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Alice as Alice Client
    participant Server as ChatServer (Mediator)
    participant Filter as Filter Chain (CoR)
    participant Bob as Bob Client
    participant CDN as CDN (Media Proxy)

    Alice->>Server: Connect & authenticate
    Server->>Alice: Connection established

    Note over Alice,Server: Message Sending Flow
    Alice->>Server: SendMessage(msg1, "Hey Bob")
    Server->>Filter: Execute filter chain
    Filter->>Server: Message passed (not spam)
    Server->>Server: Create SendMessageCommand & execute
    Server->>Server: Persist message & fan-out
    Server->>Bob: Deliver message (push if offline)
    Bob->>Server: Message received (ACK)
    Server->>Alice: Delivery receipt - DELIVERED
    Bob->>Server: MarkAsRead(msg1)
    Server->>Alice: Delivery receipt - READ

    Note over Alice,CDN: Media Sharing Flow
    Alice->>Server: SendMessage with media attachment
    Server->>CDN: Store media file
    CDN->>Server: Return thumbnail + full-res URL
    Server->>Bob: Message with thumbnail URL (proxy)
    Bob->>CDN: Load thumbnail (lazy via proxy)
    Bob->>CDN: Load full-resolution (on demand)

    Note over Alice,Server: Presence Updates
    Alice->>Server: Set status ONLINE
    Server->>Bob: Notify presence change (Observer)
    Alice->>Server: Set status OFFLINE
    Server->>Bob: Notify presence change

    Note over Alice,Server: Command Undo
    Alice->>Server: DeleteMessage(msg1)
    Server->>Server: Create DeleteMessageCommand & execute
    Server->>Bob: Delete msg1
    Server->>Server: UndoLastCommand (restore msg1)
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Voice/video calls** | Add `Call` entity with WebRTC signaling handled by the Mediator. Use State pattern for call states (RINGING, CONNECTED, ENDED). |
| **Message reactions** | Add `Reaction` entity (emoji + userId). Messages store a list of reactions. Use Observer to notify participants. |
| **Stories / Status updates** | Add `Story` entity with 24-hour TTL. Use Observer for story view notifications. Extend MediaProxy for story media. |
| **End-to-end encryption** | Integrate Signal Protocol. Each message carries an encrypted payload. The Mediator stores encrypted content without read access. |
| **Bot API / Webhooks** | Add `Bot` entity. Extend Command pattern with bot-triggered commands. Use Observer for webhook callbacks. |
| **Message search** | Add indexing service. Use Chain of Responsibility to route search queries through tokenization, stemming, and ranking. |
| **Multi-device sync** | Each `Device` tracks its last sync cursor. The Mediator sends a diff of messages since last sync for each connecting device. |
| **Message threading** | Add `Thread` and `ThreadReply` entities. Extend `Conversation` to support threads with separate message trees. |
| **Scheduled messages** | Extend Command pattern with `ScheduleMessageCommand`. Use a scheduler in the Mediator to queue command execution at a future time. |
