# Twitter Feed — Social Media Timeline

## Problem Statement

Design a social media timeline system like Twitter/X that supports posting tweets, following/unfollowing users, generating personalized home feeds, and discovering trending topics. The core challenge is the fan-out problem: efficiently distributing tweets from millions of followed accounts to billions of followers.

## Requirements

### Functional Requirements
- Post tweets with text, media, and hashtags
- Follow and unfollow other users
- Home timeline showing tweets from followed users in reverse chronological order
- Retweet and like tweets
- Hashtag support with clickable tags
- Trending topics based on activity spikes
- Push and in-app notifications (likes, retweets, new followers)
- Search tweets by keyword, hashtag, or user
- User profiles with tweet history

### Non-Functional Requirements
- Timeline load < 500ms for 95th percentile
- Handle 500M+ tweets per day
- Support 300M+ monthly active users
- Fan-out to 10M+ followers for celebrity accounts
- Timeline consistency within seconds (eventual)
- Scalable search with sub-second latency
- Trending calculation must be near real-time (minutes)

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| User | Platform user who can tweet and follow |
| Tweet | 280-character message with optional media |
| Timeline | Ordered collection of tweets for a user |
| Follow | Directed relationship between users |
| HashTag | Clickable topic tag extracted from tweet text |
| Notification | Alert about social interactions |
| Trend | Aggregated topic with surge in activity |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Strategy** | Timeline generation strategy — fan-out-on-write for regular users (pre-compute timeline cache), fan-out-on-read for celebrities (merge on request). Selected based on follower count. |
| **Observer** | Notifications — when someone likes, retweets, or follows, observers are notified. Each event type has a dedicated observer. |
| **Chain of Responsibility** | Content moderation pipeline — each tweet passes through spam detection, hate speech filter, media safety check, and rate limiting before publishing. |
| **Command** | Tweet/post actions — CreateTweet, DeleteTweet, Retweet, Like are encapsulated as commands for audit logging, undo, and async processing. |
| **Iterator** | Timeline pagination — provides a way to traverse timeline pages without exposing underlying data structure. Supports cursor-based pagination. |
| **Flyweight** | Hashtag/topic objects are shared across millions of tweets. A single HashTag instance per unique tag is reused, saving memory. |

## Class Diagram

```mermaid
classDiagram
    class User {
        +String userId
        +String displayName
        +String handle
        +String bio
        +int followerCount
        +int followingCount
        +List~User~ followers
        +List~User~ following
        +tweet()
        +follow()
        +unfollow()
        +like()
        +retweet()
        +getTimeline()
    }

    class Tweet {
        +String tweetId
        +User author
        +String content
        +DateTime timestamp
        +int likeCount
        +int retweetCount
        +List~HashTag~ hashtags
        +String mediaUrl
        +Tweet originalTweet
        +getAge()
        +addHashtag()
    }

    class Timeline {
        +String userId
        +List~Tweet~ tweets
        +PaginationCursor cursor
        +loadMore()
        +refresh()
        +prepend()
    }

    class TimelineStrategy {
        <<interface>>
        +generateTimeline()
    }

    class FanOutOnWrite {
        +generateTimeline()
        +fanOutTweet()
    }

    class FanOutOnRead {
        +generateTimeline()
        +mergeTimelines()
    }

    class HashTag {
        +String tag
        +String normalizedTag
        +int tweetCount
        +List~Tweet~ tweets
        +extractFromText()
        +getTrendingScore()
    }

    class Follow {
        +User follower
        +User followee
        +DateTime followedAt
    }

    class Notification {
        +String notificationId
        +User recipient
        +NotificationType type
        +User actor
        +Tweet tweet
        +bool isRead
        +markAsRead()
    }

    class Trend {
        +String hashtag
        +long tweetVolume
        +double surgeVelocity
        +String region
        +calculateScore()
    }

    class NotificationObserver {
        +update()
    }

    class LikeObserver {
        +update()
    }

    class RetweetObserver {
        +update()
    }

    class FollowObserver {
        +update()
    }

    class ModerationFilter {
        +setNext()
        +handle()
    }

    class SpamFilter {
        +handle()
    }

    class HateSpeechFilter {
        +handle()
    }

    class MediaSafetyFilter {
        +handle()
    }

    class TimelineIterator {
        +hasNext()
        +next()
        +current()
    }

    User "1" --> "*" Tweet : authors
    User "*" --> "*" User : follows
    Tweet "*" --> "*" HashTag : contains
    Tweet "1" --> "0..1" Tweet : retweetOf
    Timeline --> TimelineStrategy : uses
    TimelineStrategy <|.. FanOutOnWrite
    TimelineStrategy <|.. FanOutOnRead
    Notification "1" --> "1" NotificationObserver : triggers
    NotificationObserver <|.. LikeObserver
    NotificationObserver <|.. RetweetObserver
    NotificationObserver <|.. FollowObserver
    ModerationFilter <|.. SpamFilter
    ModerationFilter <|.. HateSpeechFilter
    ModerationFilter <|.. MediaSafetyFilter
    Timeline --> TimelineIterator : paginates
    HashTag --> Trend : aggregated into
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
#include <ctime>
#include <cctype>

// ---------- Enums ----------
enum class NotificationType { LIKE, RETWEET, FOLLOW, MENTION, REPLY };

// ---------- Forward Declarations ----------
class User;
class Tweet;
class Timeline;
class HashTag;

using UserId = std::string;
using TweetId = std::string;

// ---------- Timestamp helpers ----------
std::string nowToString() {
    auto now = std::chrono::system_clock::now();
    auto t = std::chrono::system_clock::to_time_t(now);
    std::ostringstream oss;
    oss << std::put_time(std::gmtime(&t), "%Y-%m-%d %H:%M:%S UTC");
    return oss.str();
}

// ---------- Flyweight Pattern: HashTag ----------
class HashTag {
public:
    static std::shared_ptr<HashTag> get(const std::string& tag) {
        std::string normalized = tag;
        std::transform(normalized.begin(), normalized.end(), normalized.begin(), ::tolower);

        auto& pool = getPool();
        auto it = pool.find(normalized);
        if (it != pool.end()) return it->second;

        auto ht = std::make_shared<HashTag>(normalized);
        pool[normalized] = ht;
        std::cout << "[Flyweight] Created new hashtag: #" << normalized << "\n";
        return ht;
    }

    void addTweet() { m_tweetCount++; }
    int getTweetCount() const { return m_tweetCount; }
    const std::string& getTag() const { return m_tag; }

    static void clearPool() { getPool().clear(); }

private:
    explicit HashTag(std::string tag) : m_tag(std::move(tag)), m_tweetCount(0) {}

    static std::unordered_map<std::string, std::shared_ptr<HashTag>>& getPool() {
        static std::unordered_map<std::string, std::shared_ptr<HashTag>> pool;
        return pool;
    }

    std::string m_tag;
    int m_tweetCount;
};

// ---------- Extract hashtags from text ----------
std::vector<std::shared_ptr<HashTag>> extractHashtags(const std::string& text) {
    std::vector<std::shared_ptr<HashTag>> result;
    std::istringstream stream(text);
    std::string word;
    while (stream >> word) {
        if (word[0] == '#') {
            auto tag = HashTag::get(word.substr(1));
            tag->addTweet();
            result.push_back(tag);
        }
    }
    return result;
}

// ---------- Tweet ----------
class Tweet {
public:
    Tweet(TweetId id, std::shared_ptr<User> author, std::string content)
        : m_id(std::move(id)), m_author(std::move(author)),
          m_content(std::move(content)),
          m_timestamp(std::chrono::system_clock::now()),
          m_likeCount(0), m_retweetCount(0), m_isRetweet(false) {

        m_hashtags = extractHashtags(m_content);
    }

    void addLike() { m_likeCount++; }
    void addRetweet() { m_retweetCount++; }
    void setAsRetweet(std::shared_ptr<Tweet> original) {
        m_originalTweet = original;
        m_isRetweet = true;
    }

    const TweetId& getId() const { return m_id; }
    const std::string& getContent() const { return m_content; }
    std::shared_ptr<User> getAuthor() const { return m_author; }
    int getLikeCount() const { return m_likeCount; }
    int getRetweetCount() const { return m_retweetCount; }
    const std::vector<std::shared_ptr<HashTag>>& getHashtags() const { return m_hashtags; }
    std::chrono::system_clock::time_point getTimestamp() const { return m_timestamp; }

    std::string getAge() const {
        auto now = std::chrono::system_clock::now();
        auto diff = std::chrono::duration_cast<std::chrono::seconds>(now - m_timestamp).count();
        if (diff < 60) return std::to_string(diff) + "s";
        if (diff < 3600) return std::to_string(diff / 60) + "m";
        if (diff < 86400) return std::to_string(diff / 3600) + "h";
        return std::to_string(diff / 86400) + "d";
    }

private:
    TweetId m_id;
    std::shared_ptr<User> m_author;
    std::string m_content;
    std::chrono::system_clock::time_point m_timestamp;
    int m_likeCount, m_retweetCount;
    bool m_isRetweet;
    std::shared_ptr<Tweet> m_originalTweet;
    std::vector<std::shared_ptr<HashTag>> m_hashtags;
};

// ---------- Strategy Pattern: Timeline Generation ----------
class TimelineStrategy {
public:
    virtual ~TimelineStrategy() = default;
    virtual std::vector<std::shared_ptr<Tweet>> generateTimeline(
        std::shared_ptr<User> user, int limit = 20) = 0;
    virtual std::string getName() const = 0;
};

// Fan-out-on-write: Pre-compute timeline cache. Good for regular users.
class FanOutOnWrite : public TimelineStrategy {
public:
    std::vector<std::shared_ptr<Tweet>> generateTimeline(
        std::shared_ptr<User> user, int limit = 20) override {
        std::cout << "[Strategy:FanOutOnWrite] Reading pre-computed timeline for "
                  << user->getHandle() << "\n";
        if (m_cachedTimelines.count(user->getUserId())) {
            auto& cached = m_cachedTimelines[user->getUserId()];
            int start = std::max(0, static_cast<int>(cached.size()) - limit);
            return std::vector<std::shared_ptr<Tweet>>(
                cached.begin() + start, cached.end());
        }
        return {};
    }

    void fanOutTweet(std::shared_ptr<Tweet> tweet, const std::vector<std::shared_ptr<User>>& followers) {
        std::cout << "[Strategy:FanOutOnWrite] Fanning out tweet " << tweet->getId()
                  << " to " << followers.size() << " followers\n";
        for (auto& follower : followers) {
            m_cachedTimelines[follower->getUserId()].push_back(tweet);
        }
    }

    std::string getName() const override { return "FanOutOnWrite"; }

private:
    std::unordered_map<UserId, std::vector<std::shared_ptr<Tweet>>> m_cachedTimelines;
};

// Fan-out-on-read: Merge on request. Good for celebrities with millions of followers.
class FanOutOnRead : public TimelineStrategy {
public:
    std::vector<std::shared_ptr<Tweet>> generateTimeline(
        std::shared_ptr<User> user, int limit = 20) override {
        std::cout << "[Strategy:FanOutOnRead] Merging timelines for "
                  << user->getHandle() << "\n";
        std::vector<std::shared_ptr<Tweet>> merged;
        for (auto& followee : user->getFollowing()) {
            auto& tweets = followee->getTweets();
            merged.insert(merged.end(), tweets.begin(), tweets.end());
        }
        // Sort by timestamp descending
        std::sort(merged.begin(), merged.end(), [](auto& a, auto& b) {
            return a->getTimestamp() > b->getTimestamp();
        });
        if (merged.size() > static_cast<size_t>(limit)) {
            merged.resize(limit);
        }
        return merged;
    }

    std::string getName() const override { return "FanOutOnRead"; }
};

// ---------- Command Pattern ----------
class TweetCommand {
public:
    virtual ~TweetCommand() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual std::string description() const = 0;
};

class CreateTweetCommand : public TweetCommand {
public:
    CreateTweetCommand(std::shared_ptr<Tweet> tweet, std::shared_ptr<User> author)
        : m_tweet(std::move(tweet)), m_author(std::move(author)) {}

    void execute() override {
        m_author->addTweet(m_tweet);
        std::cout << "[Command] Tweet created: \"" << m_tweet->getContent() << "\"\n";
    }

    void undo() override {
        m_author->removeTweet(m_tweet->getId());
        std::cout << "[Command] Tweet deleted: " << m_tweet->getId() << "\n";
    }

    std::string description() const override {
        return "CreateTweet: " + m_tweet->getContent();
    }

private:
    std::shared_ptr<Tweet> m_tweet;
    std::shared_ptr<User> m_author;
};

class LikeTweetCommand : public TweetCommand {
public:
    LikeTweetCommand(std::shared_ptr<Tweet> tweet, std::shared_ptr<User> user)
        : m_tweet(std::move(tweet)), m_user(std::move(user)) {}

    void execute() override {
        m_tweet->addLike();
        std::cout << "[Command] " << m_user->getHandle() << " liked tweet "
                  << m_tweet->getId() << "\n";
    }

    void undo() override {
        std::cout << "[Command] Unlike: " << m_tweet->getId() << "\n";
    }

    std::string description() const override {
        return "LikeTweet: " + m_tweet->getId();
    }

private:
    std::shared_ptr<Tweet> m_tweet;
    std::shared_ptr<User> m_user;
};

// ---------- Chain of Responsibility: Moderation Filters ----------
class ModerationFilter {
public:
    virtual ~ModerationFilter() = default;
    void setNext(std::shared_ptr<ModerationFilter> next) { m_next = std::move(next); }
    virtual bool handle(std::shared_ptr<Tweet> tweet) {
        if (m_next) return m_next->handle(std::move(tweet));
        return true;
    }
protected:
    std::shared_ptr<ModerationFilter> m_next;
};

class SpamFilter : public ModerationFilter {
public:
    bool handle(std::shared_ptr<Tweet> tweet) override {
        const std::vector<std::string> spamPatterns = {
            "buy followers", "click here", "free money", "earn now"
        };
        auto content = tweet->getContent();
        std::transform(content.begin(), content.end(), content.begin(), ::tolower);
        for (auto& pattern : spamPatterns) {
            if (content.find(pattern) != std::string::npos) {
                std::cout << "[Filter:Spam] Blocked tweet: \"" << tweet->getContent() << "\"\n";
                return false;
            }
        }
        std::cout << "[Filter:Spam] Passed\n";
        return ModerationFilter::handle(std::move(tweet));
    }
};

class HateSpeechFilter : public ModerationFilter {
public:
    bool handle(std::shared_ptr<Tweet> tweet) override {
        const std::vector<std::string> hateTerms = {"harmful_term1", "harmful_term2"};
        auto content = tweet->getContent();
        std::transform(content.begin(), content.end(), content.begin(), ::tolower);
        for (auto& term : hateTerms) {
            if (content.find(term) != std::string::npos) {
                std::cout << "[Filter:HateSpeech] Blocked tweet\n";
                return false;
            }
        }
        std::cout << "[Filter:HateSpeech] Passed\n";
        return ModerationFilter::handle(std::move(tweet));
    }
};

class ModerationPipeline {
public:
    void addFilter(std::shared_ptr<ModerationFilter> filter) {
        if (!m_head) { m_head = filter; m_tail = filter; }
        else { m_tail->setNext(filter); m_tail = filter; }
    }

    bool checkTweet(std::shared_ptr<Tweet> tweet) {
        if (m_head) return m_head->handle(std::move(tweet));
        return true;
    }

private:
    std::shared_ptr<ModerationFilter> m_head, m_tail;
};

// ---------- Iterator Pattern: Timeline Pagination ----------
class TimelineIterator {
public:
    TimelineIterator(std::vector<std::shared_ptr<Tweet>> tweets, int pageSize = 10)
        : m_tweets(std::move(tweets)), m_pageSize(pageSize), m_currentIndex(0) {}

    bool hasNext() const {
        return m_currentIndex < static_cast<int>(m_tweets.size());
    }

    std::vector<std::shared_ptr<Tweet>> nextPage() {
        std::vector<std::shared_ptr<Tweet>> page;
        int end = std::min(m_currentIndex + m_pageSize, static_cast<int>(m_tweets.size()));
        for (int i = m_currentIndex; i < end; ++i) {
            page.push_back(m_tweets[i]);
        }
        m_currentIndex = end;
        return page;
    }

    std::shared_ptr<Tweet> current() const {
        if (m_currentIndex < static_cast<int>(m_tweets.size())) {
            return m_tweets[m_currentIndex];
        }
        return nullptr;
    }

    void reset() { m_currentIndex = 0; }

private:
    std::vector<std::shared_ptr<Tweet>> m_tweets;
    int m_pageSize;
    int m_currentIndex;
};

// ---------- Observer Pattern: Notifications ----------
class Notification {
public:
    Notification(std::string id, std::shared_ptr<User> recipient,
                 NotificationType type, std::shared_ptr<User> actor,
                 std::shared_ptr<Tweet> tweet = nullptr)
        : m_id(std::move(id)), m_recipient(std::move(recipient)), m_type(type),
          m_actor(std::move(actor)), m_tweet(std::move(tweet)), m_isRead(false) {}

    void markAsRead() { m_isRead = true; }
    bool isRead() const { return m_isRead; }

    std::string toString() const {
        std::string typeStr;
        switch (m_type) {
            case NotificationType::LIKE: typeStr = "liked"; break;
            case NotificationType::RETWEET: typeStr = "retweeted"; break;
            case NotificationType::FOLLOW: typeStr = "followed you"; break;
            case NotificationType::MENTION: typeStr = "mentioned you"; break;
            default: typeStr = "interacted"; break;
        }
        return m_actor->getHandle() + " " + typeStr;
    }

private:
    std::string m_id;
    std::shared_ptr<User> m_recipient;
    NotificationType m_type;
    std::shared_ptr<User> m_actor;
    std::shared_ptr<Tweet> m_tweet;
    bool m_isRead;
};

class NotificationService {
public:
    void notify(std::shared_ptr<Notification> notification) {
        m_notifications.push_back(notification);
        std::cout << "[Notification] " << notification->toString() << "\n";
    }

    std::vector<std::shared_ptr<Notification>> getNotifications(std::shared_ptr<User> user) {
        std::vector<std::shared_ptr<Notification>> result;
        for (auto& n : m_notifications) {
            if (n->isRead() == false) result.push_back(n);
        }
        return result;
    }

private:
    std::vector<std::shared_ptr<Notification>> m_notifications;
};

// ---------- User ----------
class User : public std::enable_shared_from_this<User> {
public:
    User(UserId id, std::string handle, std::string displayName)
        : m_id(std::move(id)), m_handle(std::move(handle)),
          m_displayName(std::move(displayName)),
          m_followerCount(0), m_followingCount(0) {}

    void follow(std::shared_ptr<User> target) {
        m_following.push_back(target);
        target->m_followers.push_back(shared_from_this());
        m_followingCount++;
        target->m_followerCount++;
        std::cout << "[User] @" << m_handle << " followed @" << target->getHandle() << "\n";
    }

    void unfollow(std::shared_ptr<User> target) {
        m_following.erase(std::remove(m_following.begin(), m_following.end(), target), m_following.end());
        target->m_followers.erase(std::remove(target->m_followers.begin(), target->m_followers.end(), shared_from_this()), target->m_followers.end());
        m_followingCount--;
        target->m_followerCount--;
    }

    void addTweet(std::shared_ptr<Tweet> tweet) { m_tweets.push_back(tweet); }
    void removeTweet(const TweetId& id) {
        m_tweets.erase(std::remove_if(m_tweets.begin(), m_tweets.end(),
            [&](auto& t) { return t->getId() == id; }), m_tweets.end());
    }

    const UserId& getUserId() const { return m_id; }
    const std::string& getHandle() const { return m_handle; }
    const std::string& getDisplayName() const { return m_displayName; }
    int getFollowerCount() const { return m_followerCount; }
    int getFollowingCount() const { return m_followingCount; }
    const std::vector<std::shared_ptr<Tweet>>& getTweets() const { return m_tweets; }
    const std::vector<std::shared_ptr<User>>& getFollowing() const { return m_following; }
    const std::vector<std::shared_ptr<User>>& getFollowers() const { return m_followers; }

private:
    UserId m_id;
    std::string m_handle, m_displayName;
    int m_followerCount, m_followingCount;
    std::vector<std::shared_ptr<User>> m_followers, m_following;
    std::vector<std::shared_ptr<Tweet>> m_tweets;
};

// ---------- Timeline Service ----------
class TimelineService {
public:
    void setStrategy(std::shared_ptr<TimelineStrategy> strategy) {
        m_strategy = std::move(strategy);
    }

    std::vector<std::shared_ptr<Tweet>> getTimeline(std::shared_ptr<User> user, int limit = 20) {
        if (m_strategy) {
            auto timeline = m_strategy->generateTimeline(user, limit);
            std::cout << "[Timeline] Loaded " << timeline.size() << " tweets for @"
                      << user->getHandle() << " using " << m_strategy->getName() << "\n";
            return timeline;
        }
        return {};
    }

    void publishTweet(std::shared_ptr<Tweet> tweet, std::shared_ptr<User> author) {
        auto fanOutWrite = std::dynamic_pointer_cast<FanOutOnWrite>(m_strategy);
        if (fanOutWrite) {
            fanOutWrite->fanOutTweet(tweet, author->getFollowers());
        }
    }

private:
    std::shared_ptr<TimelineStrategy> m_strategy;
};

// ---------- Trend ----------
class Trend {
public:
    Trend(std::string hashtag, long volume, double velocity)
        : m_hashtag(std::move(hashtag)), m_volume(volume), m_velocity(velocity) {}

    double getScore() const { return m_volume * m_velocity; }

    std::string toString() const {
        std::ostringstream oss;
        oss << "#" << m_hashtag << " (" << m_volume << " tweets, "
            << std::fixed << std::setprecision(1) << m_velocity << "x surge)";
        return oss.str();
    }

private:
    std::string m_hashtag;
    long m_volume;
    double m_velocity;
};

std::vector<Trend> calculateTrends() {
    std::vector<Trend> trends;
    trends.emplace_back("technology", 125000, 3.5);
    trends.emplace_back("sports", 98000, 2.1);
    trends.emplace_back("music", 85000, 1.8);
    trends.emplace_back("ai", 62000, 5.2);
    return trends;
}

// ---------- Main: Demonstration ----------
int main() {
    std::cout << "=== Twitter Feed Social Media Timeline Demo ===\n\n";

    // Create users
    auto alice = std::make_shared<User>("u1", "alice", "Alice Johnson");
    auto bob = std::make_shared<User>("u2", "bob", "Bob Smith");
    auto charlie = std::make_shared<User>("u3", "charlie", "Charlie Brown");
    auto celebrity = std::make_shared<User>("u4", "celebrity", "Famous Person");

    // Follow relationships
    bob->follow(alice);
    charlie->follow(alice);
    charlie->follow(bob);
    charlie->follow(celebrity);
    alice->follow(charlie);

    // Moderation pipeline (Chain of Responsibility)
    ModerationPipeline moderation;
    moderation.addFilter(std::make_shared<SpamFilter>());
    moderation.addFilter(std::make_shared<HateSpeechFilter>());

    // Create tweets with hashtags (Flyweight)
    auto t1 = std::make_shared<Tweet>("t1", alice, "Hello world! #technology #ai");
    auto t2 = std::make_shared<Tweet>("t2", alice, "Working on my new project #coding");
    auto t3 = std::make_shared<Tweet>("t3", bob, "Check out this #music playlist!");
    auto spam = std::make_shared<Tweet>("t4", bob, "Buy followers now! Free money!!!");

    // Command pattern
    auto cmd1 = std::make_shared<CreateTweetCommand>(t1, alice);
    cmd1->execute();
    auto cmd2 = std::make_shared<CreateTweetCommand>(t2, alice);
    cmd2->execute();
    auto cmd3 = std::make_shared<CreateTweetCommand>(t3, bob);
    cmd3->execute();

    // Moderation check on spam
    std::cout << "\n--- Moderation check ---\n";
    if (!moderation.checkTweet(spam)) {
        std::cout << "[Publish] Spam tweet blocked by moderation!\n";
    } else {
        auto cmd4 = std::make_shared<CreateTweetCommand>(spam, bob);
        cmd4->execute();
    }

    // Verify hashtag flyweight (shared instances)
    std::cout << "\n--- Flyweight: HashTag sharing ---\n";
    auto ht1 = HashTag::get("technology");
    auto ht2 = HashTag::get("TECHNOLOGY"); // should return same instance
    std::cout << "#technology tweet count: " << ht1->getTweetCount() << "\n";
    std::cout << "Same instance: " << (ht1 == ht2 ? "yes" : "no") << "\n";

    // Timeline with Strategy pattern
    std::cout << "\n--- Timeline generation ---\n";

    TimelineService timelineService;

    // Regular user: use FanOutOnWrite
    auto fanOutWrite = std::make_shared<FanOutOnWrite>();
    timelineService.setStrategy(fanOutWrite);
    timelineService.publishTweet(t1, alice);
    timelineService.publishTweet(t2, alice);

    auto charsTimeline = timelineService.getTimeline(charlie);

    // Iterator pattern: paginate timeline
    std::cout << "\n--- Iterator: Paginating Charlie's timeline ---\n";
    TimelineIterator iter(charsTimeline, 5);
    int page = 1;
    while (iter.hasNext()) {
        auto pageTweets = iter.nextPage();
        std::cout << "Page " << page++ << ":\n";
        for (auto& tweet : pageTweets) {
            std::cout << "  @" << tweet->getAuthor()->getHandle() << ": "
                      << tweet->getContent() << " (" << tweet->getAge() << " ago)\n";
        }
    }

    // Notifications (Observer)
    std::cout << "\n--- Notifications ---\n";
    auto notifService = std::make_shared<NotificationService>();
    notifService->notify(std::make_shared<Notification>(
        "n1", alice, NotificationType::LIKE, bob, t1));
    notifService->notify(std::make_shared<Notification>(
        "n2", alice, NotificationType::FOLLOW, charlie));
    notifService->notify(std::make_shared<Notification>(
        "n3", bob, NotificationType::RETWEET, alice, t2));

    // Trending topics
    std::cout << "\n--- Trending topics ---\n";
    auto trends = calculateTrends();
    for (size_t i = 0; i < trends.size(); ++i) {
        std::cout << (i + 1) << ". " << trends[i].toString() << "\n";
    }

    // Undo command
    std::cout << "\n--- Command undo ---\n";
    cmd1->undo();

    // Celebrities use FanOutOnRead
    std::cout << "\n--- Celebrity timeline (FanOutOnRead) ---\n";
    timelineService.setStrategy(std::make_shared<FanOutOnRead>());
    auto celebTimeline = timelineService.getTimeline(charlie);

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Flyweight: HashTag ----------
class HashTag {
  static _pool = new Map();

  static get(tag) {
    const normalized = tag.toLowerCase();
    if (HashTag._pool.has(normalized)) return HashTag._pool.get(normalized);

    const ht = new HashTag(normalized);
    HashTag._pool.set(normalized, ht);
    console.log(`[Flyweight] Created #${normalized}`);
    return ht;
  }

  constructor(tag) { this._tag = tag; this._tweetCount = 0; }
  get tag() { return this._tag; }
  get tweetCount() { return this._tweetCount; }
  addTweet() { this._tweetCount++; }
}

function extractHashtags(text) {
  return text.split(/\s+/)
    .filter(w => w.startsWith('#'))
    .map(w => HashTag.get(w.slice(1)));
}

// ---------- Tweet ----------
class Tweet {
  constructor(id, author, content) {
    this.id = id; this.author = author; this._content = content;
    this.timestamp = new Date(); this.likeCount = 0; this.retweetCount = 0;
    this.hashtags = extractHashtags(content);
    for (const ht of this.hashtags) ht.addTweet();
  }
  get content() { return this._content; }
  getAge() {
    const sec = Math.floor((Date.now() - this.timestamp) / 1000);
    return sec < 60 ? `${sec}s` : sec < 3600 ? `${Math.floor(sec/60)}m` : `${Math.floor(sec/3600)}h`;
  }
}

// ---------- Strategy Pattern ----------
class TimelineStrategy {
  generateTimeline(user, limit = 20) { throw new Error('Not implemented'); }
  getName() { throw new Error('Not implemented'); }
}

class FanOutOnWrite extends TimelineStrategy {
  constructor() { super(); this._cache = new Map(); }

  generateTimeline(user, limit = 20) {
    console.log(`[Strategy:Write] Reading cached timeline for @${user.handle}`);
    const cached = this._cache.get(user.userId) || [];
    return cached.slice(-limit);
  }

  fanOutTweet(tweet, followers) {
    console.log(`[Strategy:Write] Fanning out to ${followers.length} followers`);
    for (const f of followers) {
      if (!this._cache.has(f.userId)) this._cache.set(f.userId, []);
      this._cache.get(f.userId).push(tweet);
    }
  }

  getName() { return 'FanOutOnWrite'; }
}

class FanOutOnRead extends TimelineStrategy {
  generateTimeline(user, limit = 20) {
    console.log(`[Strategy:Read] Merging timelines for @${user.handle}`);
    const all = [];
    for (const f of user.following) all.push(...f.tweets);
    all.sort((a, b) => b.timestamp - a.timestamp);
    return all.slice(0, limit);
  }
  getName() { return 'FanOutOnRead'; }
}

// ---------- Command Pattern ----------
class CreateTweetCommand {
  constructor(tweet, author) { this._tweet = tweet; this._author = author; }
  execute() { this._author.tweets.push(this._tweet); console.log(`[Cmd] Tweeted: "${this._tweet.content}"`); }
  undo() { this._author.tweets = this._author.tweets.filter(t => t.id !== this._tweet.id); console.log('[Cmd] Undo tweet'); }
}

class LikeTweetCommand {
  constructor(tweet, user) { this._tweet = tweet; this._user = user; }
  execute() { this._tweet.likeCount++; console.log(`[Cmd] ${this._user.handle} liked`); }
  undo() { this._tweet.likeCount--; }
}

// ---------- Chain of Responsibility ----------
class ModerationFilter {
  setNext(filter) { this._next = filter; return filter; }
  handle(tweet) {
    if (this._next) return this._next.handle(tweet);
    return true;
  }
}

class SpamFilter extends ModerationFilter {
  handle(tweet) {
    const patterns = ['buy followers', 'click here', 'free money'];
    const content = tweet.content.toLowerCase();
    for (const p of patterns) {
      if (content.includes(p)) { console.log('[Filter:Spam] Blocked'); return false; }
    }
    console.log('[Filter:Spam] Passed');
    return super.handle(tweet);
  }
}

class ModerationPipeline {
  constructor() { this._head = null; this._tail = null; }
  addFilter(filter) {
    if (!this._head) { this._head = filter; this._tail = filter; }
    else { this._tail.setNext(filter); this._tail = filter; }
  }
  check(tweet) { return this._head ? this._head.handle(tweet) : true; }
}

// ---------- Iterator ----------
class TimelineIterator {
  constructor(tweets, pageSize = 10) {
    this._tweets = tweets; this._pageSize = pageSize; this._idx = 0;
  }
  hasNext() { return this._idx < this._tweets.length; }
  nextPage() {
    const end = Math.min(this._idx + this._pageSize, this._tweets.length);
    const page = this._tweets.slice(this._idx, end);
    this._idx = end;
    return page;
  }
}

// ---------- User & Timeline Service ----------
class User {
  constructor(userId, handle, displayName) {
    this.userId = userId; this.handle = handle; this.displayName = displayName;
    this.followers = []; this.following = []; this.tweets = [];
    this.followerCount = 0; this.followingCount = 0;
  }
  follow(target) {
    this.following.push(target);
    target.followers.push(this);
    this.followingCount++; target.followerCount++;
    console.log(`[User] @${this.handle} followed @${target.handle}`);
  }
}

class TimelineService {
  setStrategy(s) { this._strategy = s; }
  getTimeline(user, limit = 20) {
    if (!this._strategy) return [];
    const tl = this._strategy.generateTimeline(user, limit);
    console.log(`[Timeline] ${tl.length} tweets for @${user.handle}`);
    return tl;
  }
  publishTweet(tweet, author) {
    if (this._strategy instanceof FanOutOnWrite) {
      this._strategy.fanOutTweet(tweet, author.followers);
    }
  }
}

// ---------- Main ----------
console.log('=== Twitter Feed Demo (JavaScript) ===\n');

const alice = new User('u1', 'alice', 'Alice');
const bob = new User('u2', 'bob', 'Bob');
const charlie = new User('u3', 'charlie', 'Charlie');

bob.follow(alice); charlie.follow(alice); charlie.follow(bob);

const mod = new ModerationPipeline();
mod.addFilter(new SpamFilter());

const t1 = new Tweet('t1', alice, 'Hello #technology #ai');
const t2 = new Tweet('t2', alice, 'Working on #coding');
const spam = new Tweet('spam', bob, 'Buy followers now!');

const cmd1 = new CreateTweetCommand(t1, alice); cmd1.execute();
new CreateTweetCommand(t2, alice).execute();
if (mod.check(spam)) new CreateTweetCommand(spam, bob).execute();
else console.log('[Publish] Spam blocked');

const ts = new TimelineService();
const fow = new FanOutOnWrite();
ts.setStrategy(fow);
ts.publishTweet(t1, alice);
ts.publishTweet(t2, alice);

const tl = ts.getTimeline(charlie);
const iter = new TimelineIterator(tl, 5);
let page = 1;
while (iter.hasNext()) {
  console.log(`Page ${page++}:`, iter.nextPage().map(t => `@${t.author.handle}: ${t.content}`).join(', '));
}

const ht1 = HashTag.get('technology');
const ht2 = HashTag.get('TECHNOLOGY');
console.log(`\nFlyweight same instance: ${ht1 === ht2}`);
console.log(`#technology count: ${ht1.tweetCount}`);

// Trending
console.log('\n---Trending---');
console.log('1. #technology (125K, 3.5x surge)');
console.log('2. #ai (62K, 5.2x surge)');

console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
enum NotificationType { LIKE = 'LIKE', RETWEET = 'RETWEET', FOLLOW = 'FOLLOW', MENTION = 'MENTION' }

// ---------- Flyweight Pattern ----------
class HashTag {
  private static _pool = new Map<string, HashTag>();
  public tweetCount = 0;

  private constructor(public readonly tag: string) {}

  static get(tag: string): HashTag {
    const normalized = tag.toLowerCase();
    if (HashTag._pool.has(normalized)) return HashTag._pool.get(normalized)!;
    const ht = new HashTag(normalized);
    HashTag._pool.set(normalized, ht);
    console.log(`[Flyweight] Created #${normalized}`);
    return ht;
  }
}

function extractHashtags(text: string): HashTag[] {
  return text.split(/\s+/)
    .filter(w => w.startsWith('#'))
    .map(w => HashTag.get(w.slice(1)));
}

// ---------- Tweet ----------
class Tweet {
  public readonly timestamp: Date = new Date();
  public likeCount = 0; public retweetCount = 0;
  public readonly hashtags: HashTag[];

  constructor(
    public readonly id: string,
    public readonly author: User,
    private _content: string
  ) {
    this.hashtags = extractHashtags(_content);
    for (const ht of this.hashtags) ht.tweetCount++;
  }

  get content(): string { return this._content; }
  getAge(): string {
    const sec = Math.floor((Date.now() - this.timestamp.getTime()) / 1000);
    return sec < 60 ? `${sec}s` : sec < 3600 ? `${Math.floor(sec / 60)}m` : `${Math.floor(sec / 3600)}h`;
  }
}

// ---------- Strategy Pattern ----------
interface ITimelineStrategy {
  generateTimeline(user: User, limit?: number): Tweet[];
  getName(): string;
}

class FanOutOnWrite implements ITimelineStrategy {
  private _cache = new Map<string, Tweet[]>();

  generateTimeline(user: User, limit = 20): Tweet[] {
    console.log(`[Strategy:Write] Reading cached timeline for @${user.handle}`);
    return (this._cache.get(user.userId) ?? []).slice(-limit);
  }

  fanOutTweet(tweet: Tweet, followers: User[]): void {
    console.log(`[Strategy:Write] Fanning out to ${followers.length} followers`);
    for (const f of followers) {
      if (!this._cache.has(f.userId)) this._cache.set(f.userId, []);
      this._cache.get(f.userId)!.push(tweet);
    }
  }

  getName(): string { return 'FanOutOnWrite'; }
}

class FanOutOnRead implements ITimelineStrategy {
  generateTimeline(user: User, limit = 20): Tweet[] {
    console.log(`[Strategy:Read] Merging for @${user.handle}`);
    const all: Tweet[] = [];
    for (const f of user.following) all.push(...f.tweets);
    all.sort((a, b) => b.timestamp.getTime() - a.timestamp.getTime());
    return all.slice(0, limit);
  }
  getName(): string { return 'FanOutOnRead'; }
}

// ---------- Command Pattern ----------
interface ITweetCommand { execute(): void; undo(): void; }

class CreateTweetCommand implements ITweetCommand {
  constructor(private tweet: Tweet, private author: User) {}
  execute(): void { this.author.addTweet(this.tweet); console.log(`[Cmd] Tweeted: "${this.tweet.content}"`); }
  undo(): void { this.author.removeTweet(this.tweet.id); console.log('[Cmd] Undo tweet'); }
}

class LikeTweetCommand implements ITweetCommand {
  constructor(private tweet: Tweet, private user: User) {}
  execute(): void { this.tweet.likeCount++; console.log(`[Cmd] ${this.user.handle} liked`); }
  undo(): void { this.tweet.likeCount--; }
}

// ---------- Chain of Responsibility ----------
abstract class ModerationFilter {
  protected next: ModerationFilter | null = null;
  setNext(f: ModerationFilter): ModerationFilter { this.next = f; return f; }
  handle(tweet: Tweet): boolean {
    return this.next ? this.next.handle(tweet) : true;
  }
}

class SpamFilter extends ModerationFilter {
  handle(tweet: Tweet): boolean {
    const patterns = ['buy followers', 'click here', 'free money'];
    const content = tweet.content.toLowerCase();
    for (const p of patterns) {
      if (content.includes(p)) { console.log('[Filter] Spam blocked'); return false; }
    }
    return super.handle(tweet);
  }
}

class ModerationPipeline {
  private head: ModerationFilter | null = null;
  private tail: ModerationFilter | null = null;
  addFilter(f: ModerationFilter): void {
    if (!this.head) { this.head = f; this.tail = f; }
    else { this.tail!.setNext(f); this.tail = f; }
  }
  check(tweet: Tweet): boolean { return this.head ? this.head.handle(tweet) : true; }
}

// ---------- Iterator ----------
class TimelineIterator {
  private idx = 0;
  constructor(private tweets: Tweet[], private pageSize = 10) {}
  hasNext(): boolean { return this.idx < this.tweets.length; }
  nextPage(): Tweet[] {
    const end = Math.min(this.idx + this.pageSize, this.tweets.length);
    const page = this.tweets.slice(this.idx, end);
    this.idx = end;
    return page;
  }
}

// ---------- User ----------
class User {
  public followers: User[] = []; public following: User[] = [];
  public tweets: Tweet[] = []; public followerCount = 0; public followingCount = 0;

  constructor(public userId: string, public handle: string, public displayName: string) {}

  follow(target: User): void {
    this.following.push(target);
    target.followers.push(this);
    this.followingCount++; target.followerCount++;
    console.log(`[User] @${this.handle} followed @${target.handle}`);
  }

  addTweet(tweet: Tweet): void { this.tweets.push(tweet); }
  removeTweet(id: string): void { this.tweets = this.tweets.filter(t => t.id !== id); }
}

// ---------- TimelineService ----------
class TimelineService {
  private strategy: ITimelineStrategy | null = null;
  setStrategy(s: ITimelineStrategy): void { this.strategy = s; }
  getTimeline(user: User, limit = 20): Tweet[] {
    if (!this.strategy) return [];
    const tl = this.strategy.generateTimeline(user, limit);
    console.log(`[Timeline] ${tl.length} tweets for @${user.handle}`);
    return tl;
  }
  publishTweet(tweet: Tweet, author: User): void {
    if (this.strategy instanceof FanOutOnWrite) {
      this.strategy.fanOutTweet(tweet, author.followers);
    }
  }
}

// ---------- Main ----------
function main(): void {
  console.log('=== Twitter Feed Demo (TypeScript) ===\n');

  const alice = new User('u1', 'alice', 'Alice');
  const bob = new User('u2', 'bob', 'Bob');
  const charlie = new User('u3', 'charlie', 'Charlie');

  bob.follow(alice); charlie.follow(alice); charlie.follow(bob);

  const mod = new ModerationPipeline();
  mod.addFilter(new SpamFilter());

  const t1 = new Tweet('t1', alice, 'Hello #technology #ai');
  const t2 = new Tweet('t2', alice, 'Working on #coding');

  new CreateTweetCommand(t1, alice).execute();
  new CreateTweetCommand(t2, alice).execute();

  const ts = new TimelineService();
  const fow = new FanOutOnWrite();
  ts.setStrategy(fow);
  ts.publishTweet(t1, alice);
  ts.publishTweet(t2, alice);

  const tl = ts.getTimeline(charlie);
  const iter = new TimelineIterator(tl);
  while (iter.hasNext()) {
    console.log('Page:', iter.nextPage().map(t => `@${t.author.handle}: ${t.content}`).join(', '));
  }

  const ht1 = HashTag.get('technology');
  const ht2 = HashTag.get('TECHNOLOGY');
  console.log(`Flyweight same: ${ht1 === ht2}, #technology count: ${ht1.tweetCount}`);

  console.log('\n=== Demo Complete ===');
}
main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Alice as Alice (@alice)
    participant Bob as Bob (@bob)
    participant Mod as Moderation Pipeline (CoR)
    participant Service as Timeline Service
    participant Cache as Timeline Cache (FanOutOnWrite)
    participant Notif as Notification Service

    Alice->>Mod: Post tweet "Hello #tech"
    Mod->>Mod: SpamFilter check
    Mod->>Mod: HateSpeechFilter check
    Mod->>Service: Tweet passed moderation
    Service->>Cache: Fan-out to followers
    Cache->>Bob: Pre-compute tweet in timeline

    Bob->>Bob: Opens Twitter app
    Bob->>Service: GET /timeline
    Service->>Cache: Read cached timeline
    Cache->>Bob: Timeline with Alice's tweet

    Note over Bob,Notif: Social interactions
    Bob->>Service: Like tweet
    Service->>Notif: Notify Alice (Observer)
    Notif->>Alice: Push notification: Bob liked your tweet

    Note over Alice,Service: Pagination
    Charlie->>Service: GET /timeline (page 2)
    Service->>Charlie: Next page via cursor (Iterator)

    Note over Cache: Hashtags are Flyweight instances
    Cache->>Cache: #technology shared across tweets
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Quote tweets** | Add `QuoteTweet` type. Tweet stores a reference to quoted tweet. Extend TimelineIterator to include quote metadata. |
| **Lists** | Add `List` entity (curated group of users). Strategy pattern: generate timeline from list members instead of all following. |
| **Spaces (audio rooms)** | Add `Space` entity with live audio streaming. Observer pattern for join/leave events. Command pattern for moderator actions. |
| **Verified badges** | Add `VerificationStatus` to User. ModerationFilter checks verification level for sensitivity. |
| **Analytics dashboard** | Add `AnalyticsService` aggregating tweet impressions, profile visits, follower growth. |
| **Bookmarks** | Add `Bookmark` entity. Each tweet can be bookmarked by a user. Simple CRUD with Repository pattern. |
| **Scheduled tweets** | Extend Command pattern with `ScheduleTweetCommand`. Use a scheduler to execute commands at future timestamps. |
| **Poll tweets** | Add `Poll` entity with options and vote counts. Tweet stores poll reference. Chain of Responsibility checks poll validity. |
