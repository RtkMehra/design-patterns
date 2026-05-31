# Message Queue — Kafka/RabbitMQ-like

## Problem Statement

Modern distributed systems require asynchronous communication between services. Producers emit events, consumers process them independently. A message queue decouples producers from consumers, buffers against traffic spikes, guarantees delivery, and enables horizontal scalability through consumer groups. The system must support different delivery semantics and handle failures without message loss.

## Requirements

### Functional
- Producer/consumer model with topic and queue semantics
- Publish to topics; consumers subscribe to topics via consumer groups
- Delivery guarantees: at-most-once, at-least-once, exactly-once
- Message persistence to disk for durability and replay
- Consumer groups with partition assignment and rebalancing
- Offset tracking — consumers commit offsets for resumption after restart
- Dead letter queue for messages that exceed retry limits
- Message filtering and transformation pipeline

### Non-functional
- **Performance:** 1M+ msgs/sec per broker; sub-ms latency for in-memory
- **Durability:** fsync to disk before acknowledgment; configurable durability vs. throughput trade-off
- **Availability:** No data loss on single broker failure with replication
- **Scalability:** Linear scale-out by adding brokers/partitions
- **Ordering:** Partial ordering guaranteed within a partition; no global ordering

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `Message` | A record with key, value, headers, timestamp, and offset |
| `Topic` | Logical channel for messages of a type; split into partitions |
| `Partition` | Ordered, immutable sequence of messages |
| `Producer` | Publishes messages to a topic/partition |
| `Consumer` | Reads messages from a partition within a consumer group |
| `ConsumerGroup` | Coordinates consumers for parallel processing of a topic |
| `Broker` | Server that stores messages and serves producers/consumers |
| `OffsetManager` | Tracks committed offsets per consumer group/partition |
| `DeliveryGuarantee` | Strategy for different delivery semantics |
| `DeadLetterQueue` | Stores messages that failed processing after retries |

## Class Diagram

```mermaid
classDiagram
    class Message {
        +string key
        +string value
        +Map~string, string~ headers
        +long timestamp
        +long offset
        +int partition
    }

    class Topic {
        +string name
        +int partitionCount
        +int replicationFactor
        +List~Partition~ partitions
        +retentionMs long
    }

    class Partition {
        +int id
        +long baseOffset
        +List~Message~ messages
        +append(msg) long
        +read(offset, maxBytes) List~Message~
    }

    class Broker {
        -Map~string, Topic~ topics
        -OffsetManager offsetManager
        +createTopic(name, partitions, replication) Topic
        +publish(topic, message) Offset
        +poll(topic, partition, offset) List~Message~
        +commitOffset(group, topic, partition, offset) void
    }

    class Producer {
        +string clientId
        +publish(topic, message) Offset
        +publishBatch(topic, messages) List~Offset~
    }

    class Consumer {
        +string clientId
        +string groupId
        +List~PartitionAssignment~ assignments
        +poll() List~Message~
        +commit() void
        +subscribe(topic) void
    }

    class ConsumerGroup {
        +string groupId
        +Map~string, Consumer~ members
        +Map~Partition, Consumer~ assignments
        +rebalance() void
        +onMemberJoin(consumer) void
        +onMemberLeave(consumer) void
    }

    class OffsetManager {
        -Map~string, Map~int, long~~ offsets
        +getOffset(group, topic, partition) long
        +commitOffset(group, topic, partition, offset) void
        +resetOffset(group, topic, partition, offset) void
    }

    class DeliveryGuarantee {
        <<interface>>
        +publish(broker, topic, message) Offset
        +consume(message, handler) bool
    }

    class AtMostOnce {
        +publish(broker, topic, message) Offset
        +consume(message, handler) bool
    }

    class AtLeastOnce {
        +publish(broker, topic, message) Offset
        +consume(message, handler) bool
    }

    class ExactlyOnce {
        +publish(broker, topic, message) Offset
        +consume(message, handler) bool
    }

    class MessagePipeline {
        -List~Filter~ filters
        -List~Transformer~ transformers
        +process(message) Message
    }

    class DeadLetterQueue {
        -List~Message~ deadLetters
        +send(topic, message, reason) void
        +replay(targetTopic) void
        +getCount() int
    }

    Broker --> "many" Topic : hosts
    Topic --> "many" Partition : contains
    Producer --> Broker : publishes to
    Consumer --> Broker : polls from
    Consumer --> ConsumerGroup : belongs to
    ConsumerGroup --> Broker : rebalances on
    Broker --> OffsetManager : tracks
    Broker --> DeliveryGuarantee : uses
    DeliveryGuarantee <|.. AtMostOnce
    DeliveryGuarantee <|.. AtLeastOnce
    DeliveryGuarantee <|.. ExactlyOnce
    Broker --> MessagePipeline : filters through
    Broker --> DeadLetterQueue : dead letters
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Observer** | Pub-sub — producers publish to topics, consumers observe; `ConsumerGroup` notifies members on rebalance |
| **Strategy** | Pluggable delivery guarantees — `AtMostOnce`, `AtLeastOnce`, `ExactlyOnce` |
| **Template Method** | `MessagePipeline` defines the processing skeleton; subclasses override filter/transform steps |
| **Command** | `Message` is a command — encapsulates data and metadata for delivery |
| **Chain of Responsibility** | `MessagePipeline` chains filters and transformers; each link processes or passes through |
| **Iterator** | `Consumer.poll()` returns an iterator over a batch of messages; `Partition.read()` provides sequential access |
| **Memento** | `OffsetManager` saves/restores offset checkpoints — consumers can roll back to a previous state |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <atomic>
#include <chrono>
#include <condition_variable>
#include <cstring>
#include <functional>
#include <list>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <queue>
#include <random>
#include <set>
#include <shared_mutex>
#include <sstream>
#include <string>
#include <thread>
#include <unordered_map>
#include <vector>

// ============================================================
// Message
// ============================================================

struct Message {
    std::string key;
    std::string value;
    std::unordered_map<std::string, std::string> headers;
    long timestamp;
    long offset;
    int partition;
    int retryCount = 0;

    Message() : timestamp(0), offset(-1), partition(0) {}
    Message(std::string k, std::string v)
        : key(std::move(k)), value(std::move(v))
        , timestamp(std::chrono::duration_cast<std::chrono::milliseconds>(
            std::chrono::system_clock::now().time_since_epoch()).count())
        , offset(-1), partition(0) {}
};

// ============================================================
// Partition
// ============================================================

class Partition {
    int id_;
    std::vector<Message> messages_;
    mutable std::shared_mutex mtx_;
    std::atomic<long> nextOffset_{0};

public:
    explicit Partition(int id) : id_(id) {}

    long append(const Message& msg) {
        std::unique_lock lock(mtx_);
        Message m = msg;
        m.offset = nextOffset_++;
        m.partition = id_;
        messages_.push_back(std::move(m));
        return m.offset;
    }

    std::vector<Message> read(long offset, size_t maxBytes) {
        std::shared_lock lock(mtx_);
        std::vector<Message> result;
        size_t bytes = 0;
        for (size_t i = static_cast<size_t>(offset); i < messages_.size() && bytes < maxBytes; ++i) {
            const auto& msg = messages_[i];
            bytes += msg.key.size() + msg.value.size();
            result.push_back(msg);
        }
        return result;
    }

    long getNextOffset() const { return nextOffset_.load(); }
    int getId() const { return id_; }
};

// ============================================================
// Topic
// ============================================================

class Topic {
    std::string name_;
    std::vector<std::unique_ptr<Partition>> partitions_;
    int replicationFactor_;
    long retentionMs_;
    mutable std::mutex mtx_;

public:
    Topic(std::string name, int partitionCount, int replicationFactor = 1, long retentionMs = 604800000)
        : name_(std::move(name))
        , replicationFactor_(replicationFactor)
        , retentionMs_(retentionMs) {
        for (int i = 0; i < partitionCount; ++i) {
            partitions_.push_back(std::make_unique<Partition>(i));
        }
    }

    Partition* getPartition(int id) {
        if (id >= 0 && id < static_cast<int>(partitions_.size())) {
            return partitions_[id].get();
        }
        return nullptr;
    }

    int getPartitionCount() const { return partitions_.size(); }
    const std::string& getName() const { return name_; }

    int selectPartition(const std::string& key) {
        std::hash<std::string> hasher;
        return static_cast<int>(hasher(key) % partitions_.size());
    }
};

// ============================================================
// Delivery Guarantee (Strategy)
// ============================================================

class DeliveryGuarantee {
public:
    virtual ~DeliveryGuarantee() = default;
    virtual long publish(class Broker* broker, Topic* topic, const Message& msg) = 0;
    virtual bool consume(const Message& msg, std::function<bool(const Message&)> handler) = 0;
};

class AtMostOnce : public DeliveryGuarantee {
public:
    long publish(class Broker* broker, Topic* topic, const Message& msg) override;
    bool consume(const Message& msg, std::function<bool(const Message&)> handler) override {
        handler(msg); // Fire and forget; no retry
        return true;
    }
};

class AtLeastOnce : public DeliveryGuarantee {
public:
    long publish(class Broker* broker, Topic* topic, const Message& msg) override;
    bool consume(const Message& msg, std::function<bool(const Message&)> handler) override {
        // Retry on failure
        int maxRetries = 3;
        for (int i = 0; i < maxRetries; ++i) {
            if (handler(msg)) return true;
            std::this_thread::sleep_for(std::chrono::milliseconds(100 * (i + 1)));
        }
        return false;
    }
};

class ExactlyOnce : public DeliveryGuarantee {
    std::set<std::string> processedIds_;
    std::mutex mtx_;
public:
    long publish(class Broker* broker, Topic* topic, const Message& msg) override;
    bool consume(const Message& msg, std::function<bool(const Message&)> handler) override {
        // Deduplication based on message key + offset
        std::string dedupKey = msg.key + ":" + std::to_string(msg.offset);
        {
            std::lock_guard<std::mutex> lock(mtx_);
            if (processedIds_.find(dedupKey) != processedIds_.end()) {
                return true; // Already processed
            }
        }
        int maxRetries = 3;
        for (int i = 0; i < maxRetries; ++i) {
            if (handler(msg)) {
                std::lock_guard<std::mutex> lock(mtx_);
                processedIds_.insert(dedupKey);
                return true;
            }
            std::this_thread::sleep_for(std::chrono::milliseconds(100 * (i + 1)));
        }
        return false;
    }
};

// ============================================================
// Offset Manager (Memento)
// ============================================================

class OffsetManager {
    // group -> (topic -> (partition -> offset))
    std::unordered_map<std::string,
        std::unordered_map<std::string,
            std::unordered_map<int, long>>> offsets_;
    mutable std::mutex mtx_;

public:
    long getOffset(const std::string& group, const std::string& topic, int partition) {
        std::lock_guard<std::mutex> lock(mtx_);
        return offsets_[group][topic][partition];
    }

    void commitOffset(const std::string& group, const std::string& topic, int partition, long offset) {
        std::lock_guard<std::mutex> lock(mtx_);
        offsets_[group][topic][partition] = offset;
    }

    void resetOffset(const std::string& group, const std::string& topic, int partition, long offset) {
        std::lock_guard<std::mutex> lock(mtx_);
        offsets_[group][topic][partition] = offset;
    }

    // Save snapshot (Memento)
    std::unordered_map<std::string,
        std::unordered_map<std::string,
            std::unordered_map<int, long>>> snapshot() {
        std::lock_guard<std::mutex> lock(mtx_);
        return offsets_;
    }

    // Restore from snapshot
    void restore(const std::unordered_map<std::string,
        std::unordered_map<std::string,
            std::unordered_map<int, long>>>& snap) {
        std::lock_guard<std::mutex> lock(mtx_);
        offsets_ = snap;
    }
};

// ============================================================
// Message Pipeline (Chain of Responsibility / Template Method)
// ============================================================

class MessageFilter {
public:
    virtual ~MessageFilter() = default;
    virtual bool shouldProcess(const Message& msg) = 0;
};

class MessageTransformer {
public:
    virtual ~MessageTransformer() = default;
    virtual Message transform(const Message& msg) = 0;
};

class MessagePipeline {
    std::vector<std::unique_ptr<MessageFilter>> filters_;
    std::vector<std::unique_ptr<MessageTransformer>> transformers_;
public:
    void addFilter(std::unique_ptr<MessageFilter> filter) {
        filters_.push_back(std::move(filter));
    }

    void addTransformer(std::unique_ptr<MessageTransformer> transformer) {
        transformers_.push_back(std::move(transformer));
    }

    std::optional<Message> process(const Message& msg) {
        Message current = msg;
        for (const auto& filter : filters_) {
            if (!filter->shouldProcess(current)) {
                return std::nullopt;
            }
        }
        for (const auto& transformer : transformers_) {
            current = transformer->transform(current);
        }
        return current;
    }
};

// ============================================================
// Dead Letter Queue
// ============================================================

class DeadLetterQueue {
    std::vector<Message> deadLetters_;
    std::mutex mtx_;
    int maxRetries_;
public:
    explicit DeadLetterQueue(int maxRetries = 3) : maxRetries_(maxRetries) {}

    void send(const std::string& topic, const Message& msg, const std::string& reason) {
        std::lock_guard<std::mutex> lock(mtx_);
        Message dlq = msg;
        dlq.headers["dlq.original.topic"] = topic;
        dlq.headers["dlq.reason"] = reason;
        dlq.headers["dlq.timestamp"] = std::to_string(
            std::chrono::duration_cast<std::chrono::milliseconds>(
                std::chrono::system_clock::now().time_since_epoch()).count());
        deadLetters_.push_back(std::move(dlq));
    }

    std::vector<Message> replay(const std::string& targetTopic) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<Message> result;
        for (auto it = deadLetters_.begin(); it != deadLetters_.end();) {
            if (it->headers.count("dlq.original.topic") &&
                it->headers.at("dlq.original.topic") == targetTopic) {
                result.push_back(*it);
                it = deadLetters_.erase(it);
            } else {
                ++it;
            }
        }
        return result;
    }

    size_t getCount() const {
        std::lock_guard<std::mutex> lock(mtx_);
        return deadLetters_.size();
    }
};

// ============================================================
// Consumer Group (Observer)
// ============================================================

class Consumer;

class ConsumerGroup {
    std::string groupId_;
    std::unordered_map<std::string, Consumer*> members_;
    std::map<int, Consumer*> assignments_; // partition -> consumer
    Topic* topic_;
    mutable std::mutex mtx_;
    std::condition_variable rebalanceCv_;

    void assignPartitions() {
        if (members_.empty()) {
            assignments_.clear();
            return;
        }
        int partitionCount = topic_->getPartitionCount();
        int memberCount = members_.size();
        int partitionsPerMember = partitionCount / memberCount;
        int remainder = partitionCount % memberCount;

        assignments_.clear();
        int partIdx = 0;
        for (auto& [id, consumer] : members_) {
            int count = partitionsPerMember + (remainder > 0 ? 1 : 0);
            if (remainder > 0) --remainder;
            for (int i = 0; i < count && partIdx < partitionCount; ++i) {
                assignments_[partIdx++] = consumer;
            }
        }
        rebalanceCv_.notify_all();
    }

public:
    ConsumerGroup(std::string groupId, Topic* topic)
        : groupId_(std::move(groupId)), topic_(topic) {}

    void onMemberJoin(Consumer* consumer) {
        std::lock_guard<std::mutex> lock(mtx_);
        members_[consumer->clientId] = consumer;
        assignPartitions();
    }

    void onMemberLeave(Consumer* consumer) {
        std::lock_guard<std::mutex> lock(mtx_);
        members_.erase(consumer->clientId);
        assignPartitions();
    }

    void rebalance() {
        std::lock_guard<std::mutex> lock(mtx_);
        assignPartitions();
    }

    std::vector<int> getAssignedPartitions(const std::string& clientId) {
        std::lock_guard<std::mutex> lock(mtx_);
        std::vector<int> result;
        for (const auto& [partition, consumer] : assignments_) {
            if (consumer->clientId == clientId) {
                result.push_back(partition);
            }
        }
        return result;
    }
};

// ============================================================
// Consumer
// ============================================================

class Consumer {
    friend class ConsumerGroup;
    std::string clientId;
    std::string groupId_;
    Broker* broker_;
    std::string topicName_;
    std::shared_ptr<ConsumerGroup> group_;
    std::unique_ptr<DeliveryGuarantee> guarantee_;
    std::vector<int> assignedPartitions_;
    std::mutex pollMtx_;

public:
    Consumer(std::string id, std::string groupId, Broker* broker,
             std::string topic, std::unique_ptr<DeliveryGuarantee> guarantee)
        : clientId(std::move(id))
        , groupId_(std::move(groupId))
        , broker_(broker)
        , topicName_(std::move(topic))
        , guarantee_(std::move(guarantee)) {}

    void subscribe(std::shared_ptr<ConsumerGroup> group) {
        group_ = std::move(group);
        group_->onMemberJoin(this);
    }

    std::vector<Message> poll(size_t maxBytes = 65536) {
        std::lock_guard<std::mutex> lock(pollMtx_);
        std::vector<Message> allMessages;
        assignedPartitions_ = group_->getAssignedPartitions(clientId);
        for (int partitionId : assignedPartitions_) {
            long offset = broker_->getOffset(groupId_, topicName_, partitionId);
            auto msgs = broker_->poll(topicName_, partitionId, offset, maxBytes);
            allMessages.insert(allMessages.end(), msgs.begin(), msgs.end());
        }
        return allMessages;
    }

    void commit() {
        assignedPartitions_ = group_->getAssignedPartitions(clientId);
        for (int partitionId : assignedPartitions_) {
            long offset = broker_->getCurrentOffset(topicName_, partitionId);
            broker_->commitOffset(groupId_, topicName_, partitionId, offset);
        }
    }

    bool consume(const Message& msg, std::function<bool(const Message&)> handler) {
        return guarantee_->consume(msg, std::move(handler));
    }
};

// ============================================================
// Broker
// ============================================================

class Broker {
    std::unordered_map<std::string, std::unique_ptr<Topic>> topics_;
    OffsetManager offsetManager_;
    std::unique_ptr<DeliveryGuarantee> defaultGuarantee_;
    std::unique_ptr<MessagePipeline> pipeline_;
    DeadLetterQueue dlq_;
    mutable std::mutex mtx_;

public:
    Broker() : defaultGuarantee_(std::make_unique<AtLeastOnce>()),
               pipeline_(std::make_unique<MessagePipeline>()) {}

    Topic* createTopic(const std::string& name, int partitions, int replicationFactor = 1) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto topic = std::make_unique<Topic>(name, partitions, replicationFactor);
        Topic* ptr = topic.get();
        topics_[name] = std::move(topic);
        return ptr;
    }

    Topic* getTopic(const std::string& name) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = topics_.find(name);
        return it != topics_.end() ? it->second.get() : nullptr;
    }

    long publish(const std::string& topicName, const Message& msg) {
        return publish(topicName, msg, defaultGuarantee_.get());
    }

    long publish(const std::string& topicName, const Message& msg, DeliveryGuarantee* guarantee) {
        Topic* topic = getTopic(topicName);
        if (!topic) return -1;

        auto processed = pipeline_->process(msg);
        if (!processed.has_value()) return -1;

        int partitionId = topic->selectPartition(msg.key);
        Partition* partition = topic->getPartition(partitionId);

        return guarantee ? guarantee->publish(this, topic, msg)
                         : defaultGuarantee_->publish(this, topic, msg);
    }

    std::vector<Message> poll(const std::string& topicName, int partitionId,
                               long offset, size_t maxBytes) {
        Topic* topic = getTopic(topicName);
        if (!topic) return {};
        Partition* partition = topic->getPartition(partitionId);
        if (!partition) return {};
        return partition->read(offset, maxBytes);
    }

    long getOffset(const std::string& group, const std::string& topic, int partition) {
        return offsetManager_.getOffset(group, topic, partition);
    }

    void commitOffset(const std::string& group, const std::string& topic,
                       int partition, long offset) {
        offsetManager_.commitOffset(group, topic, partition, offset);
    }

    long getCurrentOffset(const std::string& topicName, int partitionId) {
        Topic* topic = getTopic(topicName);
        if (!topic) return 0;
        Partition* partition = topic->getPartition(partitionId);
        return partition ? partition->getNextOffset() : 0;
    }

    DeadLetterQueue& getDLQ() { return dlq_; }
    MessagePipeline* getPipeline() { return pipeline_.get(); }
};

// DeliveryGuarantee implementations that need Broker:
long AtMostOnce::publish(Broker* broker, Topic* topic, const Message& msg) {
    int partitionId = topic->selectPartition(msg.key);
    Partition* partition = topic->getPartition(partitionId);
    if (!partition) return -1;
    return partition->append(msg); // No ack, no retry
}

long AtLeastOnce::publish(Broker* broker, Topic* topic, const Message& msg) {
    int partitionId = topic->selectPartition(msg.key);
    Partition* partition = topic->getPartition(partitionId);
    if (!partition) return -1;
    long offset = partition->append(msg);
    // In production: wait for fsync + replicas ack
    return offset;
}

long ExactlyOnce::publish(Broker* broker, Topic* topic, const Message& msg) {
    int partitionId = topic->selectPartition(msg.key);
    Partition* partition = topic->getPartition(partitionId);
    if (!partition) return -1;
    // In production: use idempotent producer with sequence numbers
    return partition->append(msg);
}
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Message
// ============================================================

class Message {
    constructor(key, value) {
        this.key = key;
        this.value = value;
        this.headers = {};
        this.timestamp = Date.now();
        this.offset = -1;
        this.partition = 0;
        this.retryCount = 0;
    }
}

// ============================================================
// Partition
// ============================================================

class Partition {
    constructor(id) {
        this.id = id;
        this.messages = [];
        this.nextOffset = 0;
    }

    append(msg) {
        const m = Object.assign({}, msg);
        m.offset = this.nextOffset++;
        m.partition = this.id;
        this.messages.push(m);
        return m.offset;
    }

    read(offset, maxBytes) {
        const result = [];
        let bytes = 0;
        for (let i = offset; i < this.messages.length && bytes < maxBytes; i++) {
            const msg = this.messages[i];
            bytes += msg.key.length + msg.value.length;
            result.push(msg);
        }
        return result;
    }
}

// ============================================================
// Topic
// ============================================================

class Topic {
    constructor(name, partitionCount, replicationFactor = 1, retentionMs = 604800000) {
        this.name = name;
        this.partitions = Array.from({ length: partitionCount }, (_, i) => new Partition(i));
        this.replicationFactor = replicationFactor;
        this.retentionMs = retentionMs;
    }

    getPartition(id) {
        return this.partitions[id] || null;
    }

    selectPartition(key) {
        let hash = 0;
        for (let i = 0; i < key.length; i++) {
            hash = ((hash << 5) - hash) + key.charCodeAt(i);
            hash = hash & hash;
        }
        return Math.abs(hash) % this.partitions.length;
    }
}

// ============================================================
// Delivery Guarantee (Strategy)
// ============================================================

class DeliveryGuarantee {
    publish(broker, topic, msg) { throw new Error('Not implemented'); }
    consume(msg, handler) { throw new Error('Not implemented'); }
}

class AtMostOnce extends DeliveryGuarantee {
    publish(broker, topic, msg) {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        return partition ? partition.append(msg) : -1;
    }

    consume(msg, handler) {
        handler(msg);
        return true;
    }
}

class AtLeastOnce extends DeliveryGuarantee {
    publish(broker, topic, msg) {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        if (!partition) return -1;
        return partition.append(msg);
    }

    consume(msg, handler) {
        const maxRetries = 3;
        for (let i = 0; i < maxRetries; i++) {
            try {
                if (handler(msg)) return true;
            } catch (e) {
                console.error(`Retry ${i + 1}/${maxRetries}:`, e);
            }
        }
        return false;
    }
}

class ExactlyOnce extends DeliveryGuarantee {
    constructor() {
        super();
        this.processedIds = new Set();
    }

    publish(broker, topic, msg) {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        if (!partition) return -1;
        return partition.append(msg);
    }

    consume(msg, handler) {
        const dedupKey = `${msg.key}:${msg.offset}`;
        if (this.processedIds.has(dedupKey)) return true;

        const maxRetries = 3;
        for (let i = 0; i < maxRetries; i++) {
            try {
                if (handler(msg)) {
                    this.processedIds.add(dedupKey);
                    return true;
                }
            } catch (e) {
                console.error(`Retry ${i + 1}/${maxRetries}:`, e);
            }
        }
        return false;
    }
}

// ============================================================
// Offset Manager (Memento)
// ============================================================

class OffsetManager {
    constructor() {
        this.offsets = {}; // group -> topic -> partition -> offset
    }

    getOffset(group, topic, partition) {
        return this.offsets[group]?.[topic]?.[partition] || 0;
    }

    commitOffset(group, topic, partition, offset) {
        if (!this.offsets[group]) this.offsets[group] = {};
        if (!this.offsets[group][topic]) this.offsets[group][topic] = {};
        this.offsets[group][topic][partition] = offset;
    }

    resetOffset(group, topic, partition, offset) {
        this.commitOffset(group, topic, partition, offset);
    }

    snapshot() {
        return JSON.parse(JSON.stringify(this.offsets));
    }

    restore(snapshot) {
        this.offsets = JSON.parse(JSON.stringify(snapshot));
    }
}

// ============================================================
// Message Pipeline (Chain of Responsibility)
// ============================================================

class MessagePipeline {
    constructor() {
        this.filters = [];
        this.transformers = [];
    }

    addFilter(filter) {
        this.filters.push(filter);
    }

    addTransformer(transformer) {
        this.transformers.push(transformer);
    }

    process(msg) {
        let current = Object.assign({}, msg);
        for (const filter of this.filters) {
            if (!filter.shouldProcess(current)) return null;
        }
        for (const transformer of this.transformers) {
            current = transformer.transform(current);
        }
        return current;
    }
}

// ============================================================
// Dead Letter Queue
// ============================================================

class DeadLetterQueue {
    constructor(maxRetries = 3) {
        this.letters = [];
        this.maxRetries = maxRetries;
    }

    send(topic, msg, reason) {
        const dlq = Object.assign({}, msg);
        dlq.headers['dlq.original.topic'] = topic;
        dlq.headers['dlq.reason'] = reason;
        dlq.headers['dlq.timestamp'] = String(Date.now());
        this.letters.push(dlq);
    }

    replay(targetTopic) {
        const result = [];
        this.letters = this.letters.filter(msg => {
            if (msg.headers['dlq.original.topic'] === targetTopic) {
                result.push(msg);
                return false;
            }
            return true;
        });
        return result;
    }

    getCount() {
        return this.letters.length;
    }
}

// ============================================================
// Consumer Group (Observer)
// ============================================================

class ConsumerGroup {
    constructor(groupId, topic) {
        this.groupId = groupId;
        this.topic = topic;
        this.members = {};
        this.assignments = {}; // partition -> consumer
    }

    onMemberJoin(consumer) {
        this.members[consumer.clientId] = consumer;
        this.rebalance();
    }

    onMemberLeave(consumer) {
        delete this.members[consumer.clientId];
        this.rebalance();
    }

    rebalance() {
        const memberIds = Object.keys(this.members);
        const partitionCount = this.topic.partitions.length;

        if (memberIds.length === 0) {
            this.assignments = {};
            return;
        }

        this.assignments = {};
        const perMember = Math.floor(partitionCount / memberIds.length);
        let remainder = partitionCount % memberIds.length;
        let partIdx = 0;

        for (const id of memberIds) {
            const count = perMember + (remainder > 0 ? 1 : 0);
            if (remainder > 0) remainder--;
            for (let i = 0; i < count && partIdx < partitionCount; i++) {
                this.assignments[partIdx++] = this.members[id];
            }
        }
    }

    getAssignedPartitions(clientId) {
        return Object.entries(this.assignments)
            .filter(([, consumer]) => consumer.clientId === clientId)
            .map(([partition]) => parseInt(partition));
    }
}

// ============================================================
// Consumer
// ============================================================

class Consumer {
    constructor(clientId, groupId, broker, topic, guarantee) {
        this.clientId = clientId;
        this.groupId = groupId;
        this.broker = broker;
        this.topicName = topic;
        this.guarantee = guarantee;
        this.group = null;
    }

    subscribe(group) {
        this.group = group;
        group.onMemberJoin(this);
    }

    poll(maxBytes = 65536) {
        const partitions = this.group.getAssignedPartitions(this.clientId);
        const allMessages = [];
        for (const partitionId of partitions) {
            const offset = this.broker.getOffset(this.groupId, this.topicName, partitionId);
            const msgs = this.broker.poll(this.topicName, partitionId, offset, maxBytes);
            allMessages.push(...msgs);
        }
        return allMessages;
    }

    commit() {
        const partitions = this.group.getAssignedPartitions(this.clientId);
        for (const partitionId of partitions) {
            const offset = this.broker.getCurrentOffset(this.topicName, partitionId);
            this.broker.commitOffset(this.groupId, this.topicName, partitionId, offset);
        }
    }

    consume(msg, handler) {
        return this.guarantee.consume(msg, handler);
    }
}

// ============================================================
// Broker
// ============================================================

class Broker {
    constructor() {
        this.topics = {};
        this.offsetManager = new OffsetManager();
        this.defaultGuarantee = new AtLeastOnce();
        this.pipeline = new MessagePipeline();
        this.dlq = new DeadLetterQueue();
    }

    createTopic(name, partitions, replicationFactor = 1) {
        const topic = new Topic(name, partitions, replicationFactor);
        this.topics[name] = topic;
        return topic;
    }

    getTopic(name) {
        return this.topics[name] || null;
    }

    publish(topicName, msg, guarantee = null) {
        const topic = this.getTopic(topicName);
        if (!topic) return -1;

        const processed = this.pipeline.process(msg);
        if (!processed) return -1;

        const impl = guarantee || this.defaultGuarantee;
        return impl.publish(this, topic, processed);
    }

    poll(topicName, partitionId, offset, maxBytes) {
        const topic = this.getTopic(topicName);
        if (!topic) return [];
        const partition = topic.getPartition(partitionId);
        return partition ? partition.read(offset, maxBytes) : [];
    }

    getOffset(group, topic, partition) {
        return this.offsetManager.getOffset(group, topic, partition);
    }

    commitOffset(group, topic, partition, offset) {
        this.offsetManager.commitOffset(group, topic, partition, offset);
    }

    getCurrentOffset(topicName, partitionId) {
        const topic = this.getTopic(topicName);
        if (!topic) return 0;
        const partition = topic.getPartition(partitionId);
        return partition ? partition.nextOffset : 0;
    }
}
```

### TypeScript

```typescript
// ============================================================
// Message
// ============================================================

interface Message {
    key: string;
    value: string;
    headers: Record<string, string>;
    timestamp: number;
    offset: number;
    partition: number;
    retryCount: number;
}

function createMessage(key: string, value: string): Message {
    return {
        key,
        value,
        headers: {},
        timestamp: Date.now(),
        offset: -1,
        partition: 0,
        retryCount: 0,
    };
}

// ============================================================
// Partition
// ============================================================

class Partition {
    private messages: Message[] = [];
    private nextOffsetVal: number = 0;

    constructor(public id: number) {}

    append(msg: Message): number {
        const m: Message = { ...msg, offset: this.nextOffsetVal++, partition: this.id };
        this.messages.push(m);
        return m.offset;
    }

    read(offset: number, maxBytes: number): Message[] {
        const result: Message[] = [];
        let bytes = 0;
        for (let i = offset; i < this.messages.length && bytes < maxBytes; i++) {
            const msg = this.messages[i]!;
            bytes += msg.key.length + msg.value.length;
            result.push(msg);
        }
        return result;
    }

    get nextOffset(): number { return this.nextOffsetVal; }
}

// ============================================================
// Topic
// ============================================================

class Topic {
    partitions: Partition[];

    constructor(
        public name: string,
        partitionCount: number,
        public replicationFactor: number = 1,
        public retentionMs: number = 604800000
    ) {
        this.partitions = Array.from({ length: partitionCount }, (_, i) => new Partition(i));
    }

    getPartition(id: number): Partition | null {
        return this.partitions[id] ?? null;
    }

    selectPartition(key: string): number {
        let hash = 0;
        for (let i = 0; i < key.length; i++) {
            hash = ((hash << 5) - hash) + key.charCodeAt(i);
            hash = hash & hash;
        }
        return Math.abs(hash) % this.partitions.length;
    }
}

// ============================================================
// Delivery Guarantee (Strategy)
// ============================================================

interface DeliveryGuarantee {
    publish(broker: Broker, topic: Topic, msg: Message): number;
    consume(msg: Message, handler: (msg: Message) => boolean): boolean;
}

class AtMostOnce implements DeliveryGuarantee {
    publish(broker: Broker, topic: Topic, msg: Message): number {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        return partition ? partition.append(msg) : -1;
    }

    consume(msg: Message, handler: (msg: Message) => boolean): boolean {
        handler(msg);
        return true;
    }
}

class AtLeastOnce implements DeliveryGuarantee {
    publish(broker: Broker, topic: Topic, msg: Message): number {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        if (!partition) return -1;
        return partition.append(msg);
    }

    consume(msg: Message, handler: (msg: Message) => boolean): boolean {
        const maxRetries = 3;
        for (let i = 0; i < maxRetries; i++) {
            try {
                if (handler(msg)) return true;
            } catch {
                // retry
            }
        }
        return false;
    }
}

class ExactlyOnce implements DeliveryGuarantee {
    private processedIds: Set<string> = new Set();

    publish(broker: Broker, topic: Topic, msg: Message): number {
        const partitionId = topic.selectPartition(msg.key);
        const partition = topic.getPartition(partitionId);
        if (!partition) return -1;
        return partition.append(msg);
    }

    consume(msg: Message, handler: (msg: Message) => boolean): boolean {
        const dedupKey = `${msg.key}:${msg.offset}`;
        if (this.processedIds.has(dedupKey)) return true;

        const maxRetries = 3;
        for (let i = 0; i < maxRetries; i++) {
            try {
                if (handler(msg)) {
                    this.processedIds.add(dedupKey);
                    return true;
                }
            } catch {
                // retry
            }
        }
        return false;
    }
}

// ============================================================
// Offset Manager (Memento)
// ============================================================

type OffsetSnapshot = Record<string, Record<string, Record<number, number>>>;

class OffsetManager {
    private offsets: OffsetSnapshot = {};

    getOffset(group: string, topic: string, partition: number): number {
        return this.offsets[group]?.[topic]?.[partition] ?? 0;
    }

    commitOffset(group: string, topic: string, partition: number, offset: number): void {
        if (!this.offsets[group]) this.offsets[group] = {};
        if (!this.offsets[group][topic]) this.offsets[group][topic] = {};
        this.offsets[group][topic][partition] = offset;
    }

    resetOffset(group: string, topic: string, partition: number, offset: number): void {
        this.commitOffset(group, topic, partition, offset);
    }

    snapshot(): OffsetSnapshot {
        return JSON.parse(JSON.stringify(this.offsets));
    }

    restore(snap: OffsetSnapshot): void {
        this.offsets = JSON.parse(JSON.stringify(snap));
    }
}

// ============================================================
// Message Pipeline (Chain of Responsibility)
// ============================================================

interface MessageFilter {
    shouldProcess(msg: Message): boolean;
}

interface MessageTransformer {
    transform(msg: Message): Message;
}

class MessagePipeline {
    private filters: MessageFilter[] = [];
    private transformers: MessageTransformer[] = [];

    addFilter(filter: MessageFilter): void {
        this.filters.push(filter);
    }

    addTransformer(transformer: MessageTransformer): void {
        this.transformers.push(transformer);
    }

    process(msg: Message): Message | null {
        let current = { ...msg };
        for (const filter of this.filters) {
            if (!filter.shouldProcess(current)) return null;
        }
        for (const transformer of this.transformers) {
            current = transformer.transform(current);
        }
        return current;
    }
}

// ============================================================
// Dead Letter Queue
// ============================================================

class DeadLetterQueue {
    private letters: Message[] = [];

    constructor(private maxRetries: number = 3) {}

    send(topic: string, msg: Message, reason: string): void {
        const dlq: Message = {
            ...msg,
            headers: {
                ...msg.headers,
                'dlq.original.topic': topic,
                'dlq.reason': reason,
                'dlq.timestamp': String(Date.now()),
            },
        };
        this.letters.push(dlq);
    }

    replay(targetTopic: string): Message[] {
        const result: Message[] = [];
        this.letters = this.letters.filter(msg => {
            if (msg.headers['dlq.original.topic'] === targetTopic) {
                result.push(msg);
                return false;
            }
            return true;
        });
        return result;
    }

    getCount(): number {
        return this.letters.length;
    }
}

// ============================================================
// Consumer Group (Observer)
// ============================================================

class ConsumerGroup {
    private members: Record<string, Consumer> = {};
    private assignments: Record<number, Consumer> = {};

    constructor(
        public groupId: string,
        public topic: Topic
    ) {}

    onMemberJoin(consumer: Consumer): void {
        this.members[consumer.clientId] = consumer;
        this.rebalance();
    }

    onMemberLeave(consumer: Consumer): void {
        delete this.members[consumer.clientId];
        this.rebalance();
    }

    rebalance(): void {
        const memberIds = Object.keys(this.members);
        const partitionCount = this.topic.partitions.length;

        if (memberIds.length === 0) {
            this.assignments = {};
            return;
        }

        this.assignments = {};
        const perMember = Math.floor(partitionCount / memberIds.length);
        let remainder = partitionCount % memberIds.length;
        let partIdx = 0;

        for (const id of memberIds) {
            const count = perMember + (remainder > 0 ? 1 : 0);
            if (remainder > 0) remainder--;
            for (let i = 0; i < count && partIdx < partitionCount; i++) {
                this.assignments[partIdx++] = this.members[id]!;
            }
        }
    }

    getAssignedPartitions(clientId: string): number[] {
        return Object.entries(this.assignments)
            .filter(([, consumer]) => consumer.clientId === clientId)
            .map(([partition]) => parseInt(partition));
    }
}

// ============================================================
// Consumer
// ============================================================

class Consumer {
    public clientId: string;
    private group: ConsumerGroup | null = null;

    constructor(
        clientId: string,
        private groupId: string,
        private broker: Broker,
        private topicName: string,
        private guarantee: DeliveryGuarantee
    ) {
        this.clientId = clientId;
    }

    subscribe(group: ConsumerGroup): void {
        this.group = group;
        group.onMemberJoin(this);
    }

    poll(maxBytes: number = 65536): Message[] {
        if (!this.group) return [];
        const partitions = this.group.getAssignedPartitions(this.clientId);
        const allMessages: Message[] = [];
        for (const partitionId of partitions) {
            const offset = this.broker.getOffset(this.groupId, this.topicName, partitionId);
            const msgs = this.broker.poll(this.topicName, partitionId, offset, maxBytes);
            allMessages.push(...msgs);
        }
        return allMessages;
    }

    commit(): void {
        if (!this.group) return;
        const partitions = this.group.getAssignedPartitions(this.clientId);
        for (const partitionId of partitions) {
            const offset = this.broker.getCurrentOffset(this.topicName, partitionId);
            this.broker.commitOffset(this.groupId, this.topicName, partitionId, offset);
        }
    }

    consume(msg: Message, handler: (msg: Message) => boolean): boolean {
        return this.guarantee.consume(msg, handler);
    }
}

// ============================================================
// Broker
// ============================================================

class Broker {
    private topics: Record<string, Topic> = {};
    private offsetManager: OffsetManager = new OffsetManager();
    private defaultGuarantee: DeliveryGuarantee = new AtLeastOnce();
    private pipeline: MessagePipeline = new MessagePipeline();
    private dlq: DeadLetterQueue = new DeadLetterQueue();

    createTopic(name: string, partitions: number, replicationFactor: number = 1): Topic {
        const topic = new Topic(name, partitions, replicationFactor);
        this.topics[name] = topic;
        return topic;
    }

    getTopic(name: string): Topic | null {
        return this.topics[name] ?? null;
    }

    publish(topicName: string, msg: Message, guarantee?: DeliveryGuarantee): number {
        const topic = this.getTopic(topicName);
        if (!topic) return -1;

        const processed = this.pipeline.process(msg);
        if (!processed) return -1;

        const impl = guarantee ?? this.defaultGuarantee;
        return impl.publish(this, topic, processed);
    }

    poll(topicName: string, partitionId: number, offset: number, maxBytes: number): Message[] {
        const topic = this.getTopic(topicName);
        if (!topic) return [];
        const partition = topic.getPartition(partitionId);
        return partition ? partition.read(offset, maxBytes) : [];
    }

    getOffset(group: string, topic: string, partition: number): number {
        return this.offsetManager.getOffset(group, topic, partition);
    }

    commitOffset(group: string, topic: string, partition: number, offset: number): void {
        this.offsetManager.commitOffset(group, topic, partition, offset);
    }

    getCurrentOffset(topicName: string, partitionId: number): number {
        const topic = this.getTopic(topicName);
        if (!topic) return 0;
        const partition = topic.getPartition(partitionId);
        return partition ? partition.nextOffset : 0;
    }

    getDLQ(): DeadLetterQueue { return this.dlq; }
    getPipeline(): MessagePipeline { return this.pipeline; }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Producer
    participant Broker
    participant Pipeline as MessagePipeline
    participant Topic
    participant Partition
    participant Consumer
    participant CG as ConsumerGroup
    participant DLQ as DeadLetterQueue

    Note over Producer,DLQ: --- Publish ---
    Producer->>Broker: publish("orders", msg)
    Broker->>Pipeline: process(msg)
    Pipeline-->>Broker: transformed msg
    Broker->>Topic: selectPartition("order-42")
    Topic-->>Broker: partition 3
    Broker->>Partition: append(msg)
    Partition-->>Broker: offset 1024
    Broker-->>Producer: Ack(offset=1024)

    Note over Producer,DLQ: --- Subscribe & Rebalance ---
    Consumer->>CG: subscribe(group, topic)
    CG->>CG: onMemberJoin(consumer)
    CG->>CG: rebalance()
    CG->>Consumer: assignedPartitions = [0, 1, 3]
    loop Poll loop
        Consumer->>CG: getAssignedPartitions("consumer-1")
        CG-->>Consumer: [0, 1, 3]
        Consumer->>Broker: poll("orders", 3, 1024, 65536)
        Broker->>Partition: read(1024, 65536)
        Partition-->>Broker: [msg1024, msg1025]
        Broker-->>Consumer: [msg1024, msg1025]
        Consumer->>Consumer: consume(msg, handler)
        alt Success
            Consumer->>Broker: commitOffset("group-1", "orders", 3, 1026)
        else Failure after retries
            Consumer->>Broker: sendDLQ(msg, "processing error")
            Broker->>DLQ: send("orders", msg, "max retries exceeded")
        end
    end

    Note over Producer,DLQ: --- Exactly-Once Dedup ---
    Producer->>Broker: publish("orders", msg(id=123))
    Consumer->>Consumer: consume(msg)
    Consumer->>Consumer: dedupKey = "order-123:1024"
    Consumer->>Consumer: not in processedIds → process
    Consumer->>Consumer: handler(msg) → success
    Consumer->>Consumer: add "order-123:1024" to processedIds
    Broker->>Consumer: same msg replayed
    Consumer->>Consumer: dedupKey found → skip
```

## Extensibility

1. **New delivery guarantees** — Implement `DeliveryGuarantee` for `Transactional` (two-phase commit) or `EffectivelyOnce` (idempotent consumer + dedup).

2. **Pluggable storage** — Swap in-memory `Partition` for disk-backed segments (Kafka-style `.log` + `.index` files) via a `PartitionStore` interface.

3. **Message schemas** — Add `SchemaRegistry` integration: validate messages against Avro/Protobuf/JSON Schema on publish and consume.

4. **Custom partitioners** — Implement a `Partitioner` strategy interface (round-robin, sticky, key-hash, geolocation-aware) used by `Topic.selectPartition()`.

5. **Compaction** — Add a log cleaner thread that retains only the latest message per key (topic-level compaction).

6. **Metrics & observability** — Add `MetricReporter` to `Broker`: producer/consumer lag, throughput, partition size, rebalance frequency.

7. **Multi-tenant quality of service** — Add per-topic or per-group quotas with back-pressure when consumers fall behind.

8. **Exactly-once semantics on production** — Implement idempotent producers with sequence numbers and producer IDs tracked by the broker.

9. **Tiered storage** — Move old segments to S3/GCS while keeping recent data on local disk, with transparent fetch from remote on read.
