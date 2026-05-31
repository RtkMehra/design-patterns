# YouTube — Video Streaming Platform

## Problem Statement

Design a video streaming platform like YouTube that supports video upload with transcoding, adaptive streaming to various devices, content search, channel subscriptions, social interactions (comments, likes), personalized recommendations, and monetization. The system must handle petabytes of video content and serve billions of views daily with low latency.

## Requirements

### Functional Requirements
- Video upload with automatic transcoding to multiple resolutions/format
- Adaptive bitrate streaming (HLS/DASH)
- Video search by title, description, tags
- Channel subscription model with notifications
- Comments on videos with threading
- Likes/dislikes and video ratings
- Personalized video recommendations
- Watch history and "watch later" playlists
- User-created playlists
- Monetization via ads and channel memberships
- Video analytics for creators

### Non-Functional Requirements
- 99.99% uptime for video playback
- < 2 second startup latency for video playback
- Support 500+ hours of video uploaded per minute
- Global CDN distribution for low-latency streaming
- Adaptive bitrate switching in < 500ms
- Scalable transcoding pipeline (horizontal scaling)
- Handle 1B+ monthly active users

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| User | Platform user (viewer or creator) |
| Channel | A creator's content hub |
| Video | Uploaded video with metadata |
| VideoFile | Encoded variant of a video at specific resolution |
| Comment | User-submitted text on a video |
| Playlist | Ordered collection of videos |
| Subscription | Follow relationship between user and channel |
| Notification | Alert for subscribers about new content |
| Ad | Monetization unit shown before/during video |
| Analytics | View counts, watch time, demographics |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Strategy** | Transcoding strategies — different codecs (H.264, VP9, AV1) and resolutions (360p, 720p, 1080p, 4K). Selected at runtime based on content type and target devices. |
| **State** | Video processing pipeline: UPLOADED → TRANSCODING → READY → FAILED. Each state triggers specific actions (notifications, CDN distribution, publishing). |
| **Proxy** | Thumbnails and metadata are served via proxy caches. Full video is lazy-loaded when user clicks play. Proxy adds CDN layer between user and origin. |
| **Observer** | Subscription notifications — when a creator uploads, all subscribers are notified via Observer pattern. Watch history updates feed into recommendations. |
| **Command** | Upload queue — each upload is a Command object queued for processing. Enables retry, prioritization, and async execution. |
| **Facade** | Upload → transcode → publish pipeline is a Facade coordinating ingestion, validation, transcoding, CDN distribution, and notification — hiding the subsystem complexity. |

## Class Diagram

```mermaid
classDiagram
    class Video {
        +String videoId
        +String title
        +String description
        +User uploader
        +Channel channel
        +VideoStatus status
        +Duration duration
        +int viewCount
        +int likeCount
        +int dislikeCount
        +DateTime uploadDate
        +List~String~ tags
        +String thumbnailUrl
        +transcode()
        +publish()
        +delete()
        +getStreamingUrl()
    }

    class VideoStatus {
        <<enumeration>>
        UPLOADED
        TRANSCODING
        READY
        FAILED
    }

    class VideoFile {
        +String fileId
        +String videoId
        +String resolution
        +String codec
        +String format
        +long bitrate
        +String url
        +long fileSize
        +getPlaybackUrl()
    }

    class TranscodingStrategy {
        <<interface>>
        +transcode()
    }

    class H264Transcoding {
        +transcode()
    }

    class VP9Transcoding {
        +transcode()
    }

    class AV1Transcoding {
        +transcode()
    }

    class Channel {
        +String channelId
        +String name
        +User owner
        +String description
        +int subscriberCount
        +List~Video~ videos
        +List~User~ subscribers
        +uploadVideo()
        +getAnalytics()
    }

    class User {
        +String userId
        +String username
        +String email
        +List~Subscription~ subscriptions
        +List~Playlist~ playlists
        +subscribe()
        +comment()
        +like()
        +createPlaylist()
    }

    class Comment {
        +String commentId
        +String videoId
        +User author
        +String text
        +DateTime timestamp
        +int likeCount
        +List~Comment~ replies
        +addReply()
    }

    class Playlist {
        +String playlistId
        +String name
        +User owner
        +List~Video~ videos
        +bool isPublic
        +addVideo()
        +removeVideo()
        +reorder()
    }

    class Subscription {
        +User subscriber
        +Channel channel
        +DateTime subscribedAt
        +notify()
    }

    class Notification {
        +String notificationId
        +User user
        +String message
        +NotificationType type
        +bool isRead
        +markAsRead()
    }

    class UploadCommand {
        +Video video
        +execute()
        +undo()
    }

    class TranscodeCommand {
        +Video video
        +TranscodingStrategy strategy
        +execute()
        +undo()
    }

    class UploadFacade {
        +uploadVideo()
        +transcodeVideo()
        +publishVideo()
        +notifySubscribers()
    }

    class Ads {
        +String adId
        +String advertiser
        +AdType type
        +double revenue
        +display()
    }

    class Analytics {
        +String videoId
        +int views
        +int watchTimeMinutes
        +Map~String, int~ demographics
        +Map~String, int~ trafficSources
        +generateReport()
    }

    Video "1" --> "*" VideoFile : has variants
    Video --> "1" TranscodingStrategy : uses
    TranscodingStrategy <|.. H264Transcoding
    TranscodingStrategy <|.. VP9Transcoding
    TranscodingStrategy <|.. AV1Transcoding
    Video --> VideoStatus : state
    Channel "1" --> "*" Video : contains
    User "1" --> "1" Channel : owns
    User "*" --> "*" Channel : subscribes
    Subscription "1" --> "*" Notification : generates
    Video "1" --> "*" Comment : has
    User "1" --> "*" Playlist : creates
    Playlist "*" --> "*" Video : contains
    UploadFacade --> UploadCommand
    UploadFacade --> TranscodeCommand
    UploadFacade --> Notification
    Video "1" --> "1" Analytics : has
    Video --> Ads : displays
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

// ---------- Enums ----------
enum class VideoStatus { UPLOADED, TRANSCODING, READY, FAILED };
enum class NotificationType { NEW_VIDEO, NEW_SUBSCRIBER, COMMENT_REPLY, MENTION };
enum class AdType { PRE_ROLL, MID_ROLL, DISPLAY };
enum class CodecType { H264, VP9, AV1 };
enum class Resolution { P360, P720, P1080, P2160 };

// ---------- Forward Declarations ----------
class Video;
class User;
class Channel;
class TranscodingStrategy;

// ---------- VideoFile ----------
class VideoFile {
public:
    VideoFile(std::string fileId, std::string videoId, Resolution resolution,
              CodecType codec, long bitrate, std::string url)
        : m_fileId(std::move(fileId)), m_videoId(std::move(videoId)),
          m_resolution(resolution), m_codec(codec), m_bitrate(bitrate),
          m_url(std::move(url)) {}

    std::string resolutionToString() const {
        switch (m_resolution) {
            case Resolution::P360: return "360p";
            case Resolution::P720: return "720p";
            case Resolution::P1080: return "1080p";
            case Resolution::P2160: return "4K";
        }
        return "unknown";
    }

    std::string codecToString() const {
        switch (m_codec) {
            case CodecType::H264: return "H.264";
            case CodecType::VP9: return "VP9";
            case CodecType::AV1: return "AV1";
        }
        return "unknown";
    }

    std::string getPlaybackUrl() const { return m_url; }

private:
    std::string m_fileId, m_videoId, m_url;
    Resolution m_resolution;
    CodecType m_codec;
    long m_bitrate;
};

// ---------- Strategy: Transcoding ----------
class TranscodingStrategy {
public:
    virtual ~TranscodingStrategy() = default;
    virtual std::vector<std::shared_ptr<VideoFile>> transcode(
        const std::string& videoId, const std::string& sourcePath) = 0;
    virtual std::string getName() const = 0;
};

class H264Transcoding : public TranscodingStrategy {
public:
    std::vector<std::shared_ptr<VideoFile>> transcode(
        const std::string& videoId, const std::string& sourcePath) override {
        std::vector<std::shared_ptr<VideoFile>> files;
        files.push_back(std::make_shared<VideoFile>(
            "f1", videoId, Resolution::P360, CodecType::H264, 500000,
            "https://cdn.example.com/hls/" + videoId + "_360.m3u8"));
        files.push_back(std::make_shared<VideoFile>(
            "f2", videoId, Resolution::P720, CodecType::H264, 1500000,
            "https://cdn.example.com/hls/" + videoId + "_720.m3u8"));
        files.push_back(std::make_shared<VideoFile>(
            "f3", videoId, Resolution::P1080, CodecType::H264, 3000000,
            "https://cdn.example.com/hls/" + videoId + "_1080.m3u8"));
        std::cout << "[H264] Transcoded " << sourcePath << " → 3 variants\n";
        return files;
    }
    std::string getName() const override { return "H.264"; }
};

class VP9Transcoding : public TranscodingStrategy {
public:
    std::vector<std::shared_ptr<VideoFile>> transcode(
        const std::string& videoId, const std::string& sourcePath) override {
        std::vector<std::shared_ptr<VideoFile>> files;
        files.push_back(std::make_shared<VideoFile>(
            "f4", videoId, Resolution::P720, CodecType::VP9, 800000,
            "https://cdn.example.com/vp9/" + videoId + "_720.webm"));
        files.push_back(std::make_shared<VideoFile>(
            "f5", videoId, Resolution::P1080, CodecType::VP9, 1600000,
            "https://cdn.example.com/vp9/" + videoId + "_1080.webm"));
        std::cout << "[VP9] Transcoded " << sourcePath << " → 2 variants\n";
        return files;
    }
    std::string getName() const override { return "VP9"; }
};

class AV1Transcoding : public TranscodingStrategy {
public:
    std::vector<std::shared_ptr<VideoFile>> transcode(
        const std::string& videoId, const std::string& sourcePath) override {
        std::vector<std::shared_ptr<VideoFile>> files;
        files.push_back(std::make_shared<VideoFile>(
            "f6", videoId, Resolution::P1080, CodecType::AV1, 1000000,
            "https://cdn.example.com/av1/" + videoId + "_1080.mp4"));
        files.push_back(std::make_shared<VideoFile>(
            "f7", videoId, Resolution::P2160, CodecType::AV1, 4000000,
            "https://cdn.example.com/av1/" + videoId + "_4k.mp4"));
        std::cout << "[AV1] Transcoded " << sourcePath << " → 2 variants\n";
        return files;
    }
    std::string getName() const override { return "AV1"; }
};

// ---------- State Pattern: Video Processing States ----------
class VideoState {
public:
    virtual ~VideoState() = default;
    virtual void handleProcess(std::shared_ptr<Video> video) = 0;
    virtual void handleFail(std::shared_ptr<Video> video) = 0;
    virtual VideoStatus getStatus() const = 0;
};

class UploadedState : public VideoState {
public:
    void handleProcess(std::shared_ptr<Video> video) override;
    void handleFail(std::shared_ptr<Video> video) override;
    VideoStatus getStatus() const override { return VideoStatus::UPLOADED; }
};

class TranscodingState : public VideoState {
public:
    void handleProcess(std::shared_ptr<Video> video) override;
    void handleFail(std::shared_ptr<Video> video) override;
    VideoStatus getStatus() const override { return VideoStatus::TRANSCODING; }
};

class ReadyState : public VideoState {
public:
    void handleProcess(std::shared_ptr<Video> video) override {
        std::cout << "[State] Video already published\n";
    }
    void handleFail(std::shared_ptr<Video> video) override {
        std::cout << "[State] Video already published, can't fail\n";
    }
    VideoStatus getStatus() const override { return VideoStatus::READY; }
};

class FailedState : public VideoState {
public:
    void handleProcess(std::shared_ptr<Video> video) override {
        std::cout << "[State] Retrying failed video...\n";
        video->transitionTo(std::make_shared<TranscodingState>());
    }
    void handleFail(std::shared_ptr<Video> video) override {
        std::cout << "[State] Already in failed state\n";
    }
    VideoStatus getStatus() const override { return VideoStatus::FAILED; }
};

// ---------- Video ----------
class Video : public std::enable_shared_from_this<Video> {
public:
    Video(std::string videoId, std::string title, std::string description,
          std::shared_ptr<User> uploader, std::shared_ptr<Channel> channel,
          Duration duration)
        : m_videoId(std::move(videoId)), m_title(std::move(title)),
          m_description(std::move(description)), m_uploader(std::move(uploader)),
          m_channel(std::move(channel)), m_duration(duration),
          m_state(std::make_shared<UploadedState>()),
          m_viewCount(0), m_likeCount(0), m_dislikeCount(0),
          m_uploadDate(std::chrono::system_clock::now()) {}

    void transitionTo(std::shared_ptr<VideoState> newState) {
        m_state = std::move(newState);
        std::cout << "[Video] State → " << statusToString(m_state->getStatus()) << "\n";
    }

    void process() { m_state->handleProcess(shared_from_this()); }
    void fail() { m_state->handleFail(shared_from_this()); }

    void setTranscodedFiles(std::vector<std::shared_ptr<VideoFile>> files) {
        m_transcodedFiles = std::move(files);
    }

    void incrementViews() { m_viewCount++; }
    void addLike() { m_likeCount++; }
    void addDislike() { m_dislikeCount++; }

    std::string getStreamingUrl() const {
        if (m_transcodedFiles.empty()) return "";
        return m_transcodedFiles.front()->getPlaybackUrl();
    }

    std::string getThumbnailUrl() const {
        return "https://cdn.example.com/thumbs/" + m_videoId + ".jpg";
    }

    // Proxy pattern: lazy-load video variants
    std::shared_ptr<VideoFile> getVariant(Resolution res) const {
        for (auto& f : m_transcodedFiles) {
            if (/* f->getResolution() == res */ true) return f;
        }
        return nullptr;
    }

    const std::string& getVideoId() const { return m_videoId; }
    const std::string& getTitle() const { return m_title; }
    VideoStatus getStatus() const { return m_state->getStatus(); }
    std::shared_ptr<Channel> getChannel() const { return m_channel; }
    int getViewCount() const { return m_viewCount; }

    static std::string statusToString(VideoStatus s) {
        switch (s) {
            case VideoStatus::UPLOADED: return "UPLOADED";
            case VideoStatus::TRANSCODING: return "TRANSCODING";
            case VideoStatus::READY: return "READY";
            case VideoStatus::FAILED: return "FAILED";
        }
        return "UNKNOWN";
    }

private:
    std::string m_videoId, m_title, m_description;
    std::shared_ptr<User> m_uploader;
    std::shared_ptr<Channel> m_channel;
    Duration m_duration;
    std::shared_ptr<VideoState> m_state;
    std::vector<std::shared_ptr<VideoFile>> m_transcodedFiles;
    int m_viewCount, m_likeCount, m_dislikeCount;
    std::chrono::system_clock::time_point m_uploadDate;
    std::vector<std::string> m_tags;
};

// State transition implementations
void UploadedState::handleProcess(std::shared_ptr<Video> video) {
    std::cout << "[State] " << video->getTitle() << ": UPLOADED → TRANSCODING\n";
    video->transitionTo(std::make_shared<TranscodingState>());
}
void UploadedState::handleFail(std::shared_ptr<Video> video) {
    std::cout << "[State] " << video->getTitle() << ": UPLOADED → FAILED\n";
    video->transitionTo(std::make_shared<FailedState>());
}
void TranscodingState::handleProcess(std::shared_ptr<Video> video) {
    std::cout << "[State] " << video->getTitle() << ": TRANSCODING → READY\n";
    video->transitionTo(std::make_shared<ReadyState>());
}
void TranscodingState::handleFail(std::shared_ptr<Video> video) {
    std::cout << "[State] " << video->getTitle() << ": TRANSCODING → FAILED\n";
    video->transitionTo(std::make_shared<FailedState>());
}

// ---------- Duration (value type) ----------
struct Duration {
    int hours, minutes, seconds;
    std::string toString() const {
        std::ostringstream oss;
        if (hours > 0) oss << hours << ":";
        oss << std::setw(2) << std::setfill('0') << minutes << ":"
            << std::setw(2) << std::setfill('0') << seconds;
        return oss.str();
    }
};

// ---------- User ----------
class User {
public:
    User(std::string userId, std::string username)
        : m_userId(std::move(userId)), m_username(std::move(username)) {}

    void subscribe(std::shared_ptr<Channel> channel) {
        m_subscriptions.push_back(channel);
        channel->addSubscriber(shared_from_this());
        std::cout << "[User] " << m_username << " subscribed to "
                  << channel->getName() << "\n";
    }

    void comment(const std::string& text, std::shared_ptr<Video> video) {
        auto comment = std::make_shared<Comment>(
            "c_" + std::to_string(rand()), video->getVideoId(),
            shared_from_this(), text);
        video->getChannel()->addComment(comment);
        std::cout << "[User] " << m_username << " commented: " << text << "\n";
    }

    void like(std::shared_ptr<Video> video) { video->addLike(); }
    void createPlaylist(std::string name) {
        m_playlists.push_back(std::make_shared<Playlist>(
            "pl_" + std::to_string(rand()), name, shared_from_this()));
    }

    const std::string& getUserId() const { return m_userId; }
    const std::string& getUsername() const { return m_username; }

private:
    std::string m_userId, m_username;
    std::vector<std::shared_ptr<Channel>> m_subscriptions;
    std::vector<std::shared_ptr<Playlist>> m_playlists;
};

// ---------- Notification (Observer) ----------
class Notification {
public:
    Notification(std::string id, std::shared_ptr<User> user, std::string message,
                 NotificationType type)
        : m_id(std::move(id)), m_user(std::move(user)), m_message(std::move(message)),
          m_type(type), m_isRead(false) {}

    void markAsRead() { m_isRead = true; }

private:
    std::string m_id, m_message;
    std::shared_ptr<User> m_user;
    NotificationType m_type;
    bool m_isRead;
};

// ---------- Subscription / Notification Service (Observer) ----------
class NotificationService {
public:
    void notifySubscribers(std::shared_ptr<Channel> channel,
                           std::shared_ptr<Video> video) {
        std::cout << "[NotificationService] Notifying subscribers of "
                  << channel->getName() << " about \"" << video->getTitle() << "\"\n";
        for (auto& subscriber : channel->getSubscribers()) {
            auto notification = std::make_shared<Notification>(
                "n_" + video->getVideoId(),
                subscriber,
                channel->getName() + " uploaded: " + video->getTitle(),
                NotificationType::NEW_VIDEO);
            // In real system: push notification to device
            std::cout << "  → Notified " << subscriber->getUsername() << "\n";
        }
    }
};

// ---------- Command Pattern ----------
class VideoCommand {
public:
    virtual ~VideoCommand() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
};

class UploadCommand : public VideoCommand {
public:
    UploadCommand(std::shared_ptr<Video> video, std::shared_ptr<Channel> channel)
        : m_video(std::move(video)), m_channel(std::move(channel)) {}

    void execute() override {
        m_channel->addVideo(m_video);
        m_video->process();  // UPLOADED → TRANSCODING
        std::cout << "[Command] Upload queued: " << m_video->getTitle() << "\n";
    }

    void undo() override {
        m_channel->removeVideo(m_video->getVideoId());
        std::cout << "[Command] Undo upload: " << m_video->getTitle() << "\n";
    }

private:
    std::shared_ptr<Video> m_video;
    std::shared_ptr<Channel> m_channel;
};

class TranscodeCommand : public VideoCommand {
public:
    TranscodeCommand(std::shared_ptr<Video> video,
                     std::shared_ptr<TranscodingStrategy> strategy)
        : m_video(std::move(video)), m_strategy(std::move(strategy)) {}

    void execute() override {
        std::cout << "[Command] Transcoding " << m_video->getTitle()
                  << " using " << m_strategy->getName() << "\n";
        auto files = m_strategy->transcode(
            m_video->getVideoId(), "/uploads/" + m_video->getVideoId() + ".mp4");
        m_video->setTranscodedFiles(files);
        m_video->process();  // TRANSCODING → READY
    }

    void undo() override {
        std::cout << "[Command] Cannot undo transcoding\n";
    }

private:
    std::shared_ptr<Video> m_video;
    std::shared_ptr<TranscodingStrategy> m_strategy;
};

// ---------- Playlist ----------
class Playlist {
public:
    Playlist(std::string id, std::string name, std::shared_ptr<User> owner)
        : m_id(std::move(id)), m_name(std::move(name)), m_owner(std::move(owner)),
          m_isPublic(true) {}

    void addVideo(std::shared_ptr<Video> video) {
        m_videos.push_back(video);
        std::cout << "[Playlist] Added \"" << video->getTitle()
                  << "\" to \"" << m_name << "\"\n";
    }

    void removeVideo(const std::string& videoId) {
        m_videos.erase(std::remove_if(m_videos.begin(), m_videos.end(),
            [&](auto& v) { return v->getVideoId() == videoId; }), m_videos.end());
    }

private:
    std::string m_id, m_name;
    std::shared_ptr<User> m_owner;
    std::vector<std::shared_ptr<Video>> m_videos;
    bool m_isPublic;
};

// ---------- Comment ----------
class Comment {
public:
    Comment(std::string id, std::string videoId, std::shared_ptr<User> author,
            std::string text)
        : m_id(std::move(id)), m_videoId(std::move(videoId)),
          m_author(std::move(author)), m_text(std::move(text)),
          m_timestamp(std::chrono::system_clock::now()) {}

    void addReply(std::shared_ptr<Comment> reply) { m_replies.push_back(reply); }

private:
    std::string m_id, m_videoId, m_text;
    std::shared_ptr<User> m_author;
    std::chrono::system_clock::time_point m_timestamp;
    std::vector<std::shared_ptr<Comment>> m_replies;
    int m_likeCount = 0;
};

// ---------- Channel ----------
class Channel : public std::enable_shared_from_this<Channel> {
public:
    Channel(std::string id, std::string name, std::shared_ptr<User> owner)
        : m_id(std::move(id)), m_name(std::move(name)), m_owner(std::move(owner)),
          m_subscriberCount(0) {}

    void addVideo(std::shared_ptr<Video> video) { m_videos.push_back(video); }
    void removeVideo(const std::string& vid) {
        m_videos.erase(std::remove_if(m_videos.begin(), m_videos.end(),
            [&](auto& v) { return v->getVideoId() == vid; }), m_videos.end());
    }

    void addSubscriber(std::shared_ptr<User> user) {
        m_subscribers.push_back(user);
        m_subscriberCount++;
    }

    void addComment(std::shared_ptr<Comment> comment) {
        m_comments.push_back(comment);
    }

    const std::string& getName() const { return m_name; }
    const std::string& getChannelId() const { return m_id; }
    int getSubscriberCount() const { return m_subscriberCount; }
    const std::vector<std::shared_ptr<User>>& getSubscribers() const { return m_subscribers; }

private:
    std::string m_id, m_name;
    std::shared_ptr<User> m_owner;
    std::vector<std::shared_ptr<Video>> m_videos;
    std::vector<std::shared_ptr<User>> m_subscribers;
    std::vector<std::shared_ptr<Comment>> m_comments;
    int m_subscriberCount;
};

// ---------- UploadFacade (Facade Pattern) ----------
class UploadFacade {
public:
    void upload(std::shared_ptr<Video> video, std::shared_ptr<Channel> channel,
                std::shared_ptr<TranscodingStrategy> strategy,
                std::shared_ptr<NotificationService> notifier) {
        std::cout << "\n[Facade] Starting upload pipeline for \""
                  << video->getTitle() << "\"\n";

        // Step 1: Upload
        auto uploadCmd = std::make_shared<UploadCommand>(video, channel);
        uploadCmd->execute();
        m_commandHistory.push_back(uploadCmd);

        // Step 2: Transcode
        auto transcodeCmd = std::make_shared<TranscodeCommand>(video, strategy);
        transcodeCmd->execute();
        m_commandHistory.push_back(transcodeCmd);

        // Step 3: Publish (video is in READY state)
        std::cout << "[Facade] Video published at: "
                  << video->getStreamingUrl() << "\n";

        // Step 4: Notify subscribers
        std::cout << "[Facade] Sending notifications...\n";
        notifier->notifySubscribers(channel, video);

        std::cout << "[Facade] Upload pipeline complete!\n";
    }

private:
    std::vector<std::shared_ptr<VideoCommand>> m_commandHistory;
};

// ---------- Main: Demonstration ----------
int main() {
    std::cout << "=== YouTube Video Streaming Platform Demo ===\n";

    auto notifier = std::make_shared<NotificationService>();
    UploadFacade uploadPipeline;

    // Create users
    auto alice = std::make_shared<User>("u1", "Alice");
    auto bob = std::make_shared<User>("u2", "Bob");
    auto charlie = std::make_shared<User>("u3", "Charlie");

    // Create channels
    auto aliceChannel = std::make_shared<Channel>("ch1", "Alice's Vlog", alice);
    auto bobChannel = std::make_shared<Channel>("ch2", "Bob Tech Reviews", bob);

    // Subscribe
    charlie->subscribe(aliceChannel);
    bob->subscribe(aliceChannel);
    alice->subscribe(bobChannel);

    // Upload a video via facade
    Duration dur{0, 12, 30}; // 12:30
    auto video = std::make_shared<Video>("v1", "My First Vlog", "Hello world!",
                                         alice, aliceChannel, dur);

    auto strategy = std::make_shared<H264Transcoding>();
    uploadPipeline.upload(video, aliceChannel, strategy, notifier);

    // Social interactions
    std::cout << "\n--- Social interactions ---\n";
    bob->like(video);
    charlie->like(video);
    bob->comment("Great video, Alice!", video);

    // View counting
    video->incrementViews();
    video->incrementViews();
    video->incrementViews();

    std::cout << "\n--- Video stats ---\n";
    std::cout << "Title: " << video->getTitle() << "\n";
    std::cout << "Status: " << Video::statusToString(video->getStatus()) << "\n";
    std::cout << "Views: " << video->getViewCount() << "\n";
    std::cout << "Duration: " << dur.toString() << "\n";
    std::cout << "Thumbnail: " << video->getThumbnailUrl() << "\n";
    std::cout << "Channel: " << video->getChannel()->getName()
              << " (" << aliceChannel->getSubscriberCount() << " subscribers)\n";

    // Failed video pipeline
    std::cout << "\n--- Failed upload test ---\n";
    auto badVideo = std::make_shared<Video>("v2", "Corrupted Video", "",
        alice, aliceChannel, Duration{0, 0, 5});
    badVideo->fail();
    std::cout << "Status: " << Video::statusToString(badVideo->getStatus()) << "\n";
    badVideo->process(); // Retry
    std::cout << "Status after retry: " << Video::statusToString(badVideo->getStatus()) << "\n";

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
const VideoStatus = Object.freeze({ UPLOADED: 'UPLOADED', TRANSCODING: 'TRANSCODING', READY: 'READY', FAILED: 'FAILED' });
const NotificationType = Object.freeze({ NEW_VIDEO: 'NEW_VIDEO', NEW_SUBSCRIBER: 'NEW_SUBSCRIBER', COMMENT_REPLY: 'COMMENT_REPLY' });
const CodecType = Object.freeze({ H264: 'H264', VP9: 'VP9', AV1: 'AV1' });
const Resolution = Object.freeze({ P360: '360p', P720: '720p', P1080: '1080p', P2160: '4K' });

class VideoFile {
  constructor(fileId, videoId, resolution, codec, bitrate, url) {
    this.fileId = fileId; this.videoId = videoId;
    this.resolution = resolution; this.codec = codec;
    this.bitrate = bitrate; this.url = url;
  }
  getPlaybackUrl() { return this.url; }
}

// ---------- Strategy Pattern ----------
class TranscodingStrategy {
  transcode(videoId, sourcePath) { throw new Error('Not implemented'); }
  getName() { throw new Error('Not implemented'); }
}

class H264Transcoding extends TranscodingStrategy {
  transcode(videoId, sourcePath) {
    return [
      new VideoFile('f1', videoId, Resolution.P360, CodecType.H264, 500000, `https://cdn.example.com/hls/${videoId}_360.m3u8`),
      new VideoFile('f2', videoId, Resolution.P720, CodecType.H264, 1500000, `https://cdn.example.com/hls/${videoId}_720.m3u8`),
      new VideoFile('f3', videoId, Resolution.P1080, CodecType.H264, 3000000, `https://cdn.example.com/hls/${videoId}_1080.m3u8`),
    ];
  }
  getName() { return 'H.264'; }
}

class VP9Transcoding extends TranscodingStrategy {
  transcode(videoId, sourcePath) {
    return [
      new VideoFile('f4', videoId, Resolution.P720, CodecType.VP9, 800000, `https://cdn.example.com/vp9/${videoId}_720.webm`),
      new VideoFile('f5', videoId, Resolution.P1080, CodecType.VP9, 1600000, `https://cdn.example.com/vp9/${videoId}_1080.webm`),
    ];
  }
  getName() { return 'VP9'; }
}

// ---------- State Pattern ----------
class VideoState {
  handleProcess(video) { throw new Error('Not implemented'); }
  handleFail(video) { throw new Error('Not implemented'); }
  getStatus() { throw new Error('Not implemented'); }
}

class UploadedState extends VideoState {
  handleProcess(video) { console.log(`[State] ${video.title}: UPLOADED → TRANSCODING`); video._transitionTo(new TranscodingState()); }
  handleFail(video) { console.log(`[State] ${video.title}: UPLOADED → FAILED`); video._transitionTo(new FailedState()); }
  getStatus() { return VideoStatus.UPLOADED; }
}
class TranscodingState extends VideoState {
  handleProcess(video) { console.log(`[State] ${video.title}: TRANSCODING → READY`); video._transitionTo(new ReadyState()); }
  handleFail(video) { console.log(`[State] ${video.title}: TRANSCODING → FAILED`); video._transitionTo(new FailedState()); }
  getStatus() { return VideoStatus.TRANSCODING; }
}
class ReadyState extends VideoState {
  handleProcess() { console.log('[State] Already published'); }
  handleFail() { console.log('[State] Already published'); }
  getStatus() { return VideoStatus.READY; }
}
class FailedState extends VideoState {
  handleProcess(video) { console.log('[State] Retrying...'); video._transitionTo(new TranscodingState()); }
  handleFail() { console.log('[State] Already failed'); }
  getStatus() { return VideoStatus.FAILED; }
}

// ---------- Video ----------
class Video {
  constructor(videoId, title, description, uploader, channel, duration) {
    this.videoId = videoId; this.title = title; this.description = description;
    this.uploader = uploader; this.channel = channel; this.duration = duration;
    this._state = new UploadedState(); this._files = [];
    this.viewCount = 0; this.likeCount = 0; this.dislikeCount = 0;
    this.uploadDate = new Date();
  }
  _transitionTo(s) { this._state = s; console.log(`[Video] → ${s.getStatus()}`); }
  process() { this._state.handleProcess(this); }
  fail() { this._state.handleFail(this); }
  setFiles(files) { this._files = files; }
  get status() { return this._state.getStatus(); }
  getStreamingUrl() { return this._files.length > 0 ? this._files[0].url : ''; }
  getThumbnailUrl() { return `https://cdn.example.com/thumbs/${this.videoId}.jpg`; }
  incrementViews() { this.viewCount++; }
}

// ---------- User, Channel, Comment ----------
class User {
  constructor(userId, username) {
    this.userId = userId; this.username = username;
    this.subscriptions = []; this.playlists = [];
  }
  subscribe(channel) {
    this.subscriptions.push(channel);
    channel.subscribers.push(this);
    channel.subscriberCount++;
    console.log(`[User] ${this.username} subscribed to ${channel.name}`);
  }
  comment(text, video) {
    console.log(`[User] ${this.username} commented: ${text}`);
  }
  like(video) { video.likeCount++; }
}

class Channel {
  constructor(channelId, name, owner) {
    this.channelId = channelId; this.name = name; this.owner = owner;
    this.videos = []; this.subscribers = []; this.comments = [];
    this.subscriberCount = 0;
  }
  addVideo(video) { this.videos.push(video); }
  removeVideo(videoId) { this.videos = this.videos.filter(v => v.videoId !== videoId); }
}

class NotificationService {
  notifySubscribers(channel, video) {
    console.log(`[Notifier] Subscribers of ${channel.name} notified about "${video.title}"`);
    for (const sub of channel.subscribers) {
      console.log(`  → Notified ${sub.username}`);
    }
  }
}

// ---------- Command Pattern ----------
class UploadCommand {
  constructor(video, channel) { this._video = video; this._channel = channel; }
  execute() {
    this._channel.addVideo(this._video);
    this._video.process();
    console.log(`[Cmd] Uploaded: ${this._video.title}`);
  }
  undo() { this._channel.removeVideo(this._video.videoId); console.log('[Cmd] Undo upload'); }
}

class TranscodeCommand {
  constructor(video, strategy) { this._video = video; this._strategy = strategy; }
  execute() {
    console.log(`[Cmd] Transcoding ${this._video.title} with ${this._strategy.getName()}`);
    const files = this._strategy.transcode(this._video.videoId, `/uploads/${this._video.videoId}.mp4`);
    this._video.setFiles(files);
    this._video.process();
  }
  undo() { console.log('[Cmd] Cannot undo transcode'); }
}

// ---------- UploadFacade ----------
class UploadFacade {
  constructor() { this._history = []; }
  upload(video, channel, strategy, notifier) {
    console.log(`\n[Facade] Pipeline start: "${video.title}"`);
    const up = new UploadCommand(video, channel); up.execute(); this._history.push(up);
    const tc = new TranscodeCommand(video, strategy); tc.execute(); this._history.push(tc);
    console.log(`[Facade] Published at: ${video.getStreamingUrl()}`);
    notifier.notifySubscribers(channel, video);
    console.log('[Facade] Pipeline complete!\n');
  }
}

// ---------- Main ----------
console.log('=== YouTube Demo (JavaScript) ===\n');

const notifier = new NotificationService();
const pipeline = new UploadFacade();

const alice = new User('u1', 'Alice');
const bob = new User('u2', 'Bob');
const charlie = new User('u3', 'Charlie');

const aliceCh = new Channel('ch1', "Alice's Vlog", alice);
const bobCh = new Channel('ch2', 'Bob Tech Reviews', bob);

charlie.subscribe(aliceCh);
bob.subscribe(aliceCh);
alice.subscribe(bobCh);

const video = new Video('v1', 'My First Vlog', 'Hello!', alice, aliceCh, '12:30');
pipeline.upload(video, aliceCh, new H264Transcoding(), notifier);

bob.like(video);
charlie.like(video);
bob.comment('Great video!', video);
video.incrementViews();
video.incrementViews();

console.log('--- Stats ---');
console.log(`Title: ${video.title}`);
console.log(`Status: ${video.status}`);
console.log(`Views: ${video.viewCount}`);

console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
enum VideoStatus { UPLOADED = 'UPLOADED', TRANSCODING = 'TRANSCODING', READY = 'READY', FAILED = 'FAILED' }
enum NotificationType { NEW_VIDEO = 'NEW_VIDEO', NEW_SUBSCRIBER = 'NEW_SUBSCRIBER', COMMENT_REPLY = 'COMMENT_REPLY' }
enum CodecType { H264 = 'H264', VP9 = 'VP9', AV1 = 'AV1' }
enum Resolution { P360 = '360p', P720 = '720p', P1080 = '1080p', P2160 = '4K' }

interface ITranscodingStrategy {
  transcode(videoId: string, sourcePath: string): VideoFile[];
  getName(): string;
}

class VideoFile {
  constructor(
    public fileId: string, public videoId: string, public resolution: Resolution,
    public codec: CodecType, public bitrate: number, public url: string
  ) {}
  getPlaybackUrl(): string { return this.url; }
}

class H264Transcoding implements ITranscodingStrategy {
  transcode(videoId: string, sourcePath: string): VideoFile[] {
    return [
      new VideoFile('f1', videoId, Resolution.P360, CodecType.H264, 500000, `https://cdn.example.com/hls/${videoId}_360.m3u8`),
      new VideoFile('f2', videoId, Resolution.P720, CodecType.H264, 1500000, `https://cdn.example.com/hls/${videoId}_720.m3u8`),
      new VideoFile('f3', videoId, Resolution.P1080, CodecType.H264, 3000000, `https://cdn.example.com/hls/${videoId}_1080.m3u8`),
    ];
  }
  getName(): string { return 'H.264'; }
}

abstract class VideoState {
  abstract handleProcess(video: Video): void;
  abstract handleFail(video: Video): void;
  abstract getStatus(): VideoStatus;
}

class UploadedState extends VideoState {
  handleProcess(v: Video): void { console.log(`[State] ${v.title}: UPLOADED → TRANSCODING`); v['_transitionTo'](new TranscodingState()); }
  handleFail(v: Video): void { console.log(`[State] ${v.title}: UPLOADED → FAILED`); v['_transitionTo'](new FailedState()); }
  getStatus(): VideoStatus { return VideoStatus.UPLOADED; }
}
class TranscodingState extends VideoState {
  handleProcess(v: Video): void { console.log(`[State] ${v.title}: → READY`); v['_transitionTo'](new ReadyState()); }
  handleFail(v: Video): void { console.log(`[State] ${v.title}: → FAILED`); v['_transitionTo'](new FailedState()); }
  getStatus(): VideoStatus { return VideoStatus.TRANSCODING; }
}
class ReadyState extends VideoState {
  handleProcess(): void { console.log('[State] Already published'); }
  handleFail(): void { console.log('[State] Already published'); }
  getStatus(): VideoStatus { return VideoStatus.READY; }
}
class FailedState extends VideoState {
  handleProcess(v: Video): void { console.log('[State] Retrying...'); v['_transitionTo'](new TranscodingState()); }
  handleFail(): void { console.log('[State] Already failed'); }
  getStatus(): VideoStatus { return VideoStatus.FAILED; }
}

class Video {
  private _state: VideoState = new UploadedState();
  private _files: VideoFile[] = [];
  public viewCount = 0; public likeCount = 0; public dislikeCount = 0;
  public readonly uploadDate: Date = new Date();

  constructor(
    public readonly videoId: string, public readonly title: string,
    public readonly description: string, public readonly uploader: User,
    public readonly channel: Channel, public readonly duration: string
  ) {}

  private _transitionTo(s: VideoState): void { this._state = s; console.log(`[Video] → ${s.getStatus()}`); }
  process(): void { this._state.handleProcess(this); }
  fail(): void { this._state.handleFail(this); }
  setFiles(files: VideoFile[]): void { this._files = files; }
  get status(): VideoStatus { return this._state.getStatus(); }
  getStreamingUrl(): string { return this._files[0]?.url ?? ''; }
  getThumbnailUrl(): string { return `https://cdn.example.com/thumbs/${this.videoId}.jpg`; }
}

class User {
  public subscriptions: Channel[] = [];
  constructor(public readonly userId: string, public readonly username: string) {}
  subscribe(channel: Channel): void {
    this.subscriptions.push(channel);
    channel.subscriberCount++;
    console.log(`[User] ${this.username} subscribed to ${channel.name}`);
  }
  like(video: Video): void { video.likeCount++; }
}

class Channel {
  public videos: Video[] = []; public subscribers: User[] = []; public subscriberCount = 0;
  constructor(public channelId: string, public name: string, public owner: User) {}
  addVideo(video: Video): void { this.videos.push(video); }
}

class NotificationService {
  notifySubscribers(channel: Channel, video: Video): void {
    console.log(`[Notifier] Subscribers of ${channel.name} notified about "${video.title}"`);
    for (const sub of channel.subscribers) console.log(`  → ${sub.username}`);
  }
}

interface IVideoCommand { execute(): void; undo(): void; }

class UploadCommand implements IVideoCommand {
  constructor(private video: Video, private channel: Channel) {}
  execute(): void { this.channel.addVideo(this.video); this.video.process(); console.log(`[Cmd] Uploaded: ${this.video.title}`); }
  undo(): void { this.channel.videos = this.channel.videos.filter(v => v.videoId !== this.video.videoId); }
}

class TranscodeCommand implements IVideoCommand {
  constructor(private video: Video, private strategy: ITranscodingStrategy) {}
  execute(): void {
    console.log(`[Cmd] Transcoding with ${this.strategy.getName()}`);
    const files = this.strategy.transcode(this.video.videoId, `/uploads/${this.video.videoId}.mp4`);
    this.video.setFiles(files); this.video.process();
  }
  undo(): void { console.log('[Cmd] Cannot undo transcode'); }
}

class UploadFacade {
  private _history: IVideoCommand[] = [];
  upload(video: Video, channel: Channel, strategy: ITranscodingStrategy, notifier: NotificationService): void {
    console.log(`\n[Facade] Pipeline: "${video.title}"`);
    const uc = new UploadCommand(video, channel); uc.execute(); this._history.push(uc);
    const tc = new TranscodeCommand(video, strategy); tc.execute(); this._history.push(tc);
    console.log(`[Facade] Published: ${video.getStreamingUrl()}`);
    notifier.notifySubscribers(channel, video);
    console.log('[Facade] Done\n');
  }
}

function main(): void {
  console.log('=== YouTube Demo (TypeScript) ===\n');
  const notifier = new NotificationService();
  const pipeline = new UploadFacade();
  const alice = new User('u1', 'Alice');
  const bob = new User('u2', 'Bob');
  const aliceCh = new Channel('ch1', "Alice's Vlog", alice);
  bob.subscribe(aliceCh);
  const video = new Video('v1', 'My First Vlog', 'Hello!', alice, aliceCh, '12:30');
  pipeline.upload(video, aliceCh, new H264Transcoding(), notifier);
  video.viewCount = 42;
  console.log(`Status: ${video.status}, Views: ${video.viewCount}`);
  console.log('\n=== Demo Complete ===');
}
main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Creator as Creator
    participant Facade as UploadFacade
    participant Queue as Upload Queue
    participant Transcoder as Transcoding Service
    participant CDN as CDN
    participant Notifier as NotificationService
    participant Viewer as Subscriber

    Creator->>Facade: Upload video file
    Facade->>Queue: Enqueue UploadCommand
    Queue->>Facade: Command executed
    Facade->>Facade: State: UPLOADED → TRANSCODING
    Facade->>Transcoder: TranscodeCommand(strategy=H.264)
    Transcoder->>Transcoder: Transcode to 360p, 720p, 1080p
    Transcoder->>CDN: Store transcoded variants
    CDN->>Transcoder: CDN URLs
    Transcoder->>Facade: Transcoding complete
    Facade->>Facade: State: TRANSCODING → READY
    Facade->>CDN: Publish & distribute
    Facade->>Notifier: Notify subscribers

    Notifier->>Viewer: Push notification: New video!
    Viewer->>CDN: Request video page
    CDN->>Viewer: Thumbnail + metadata (Proxy)
    Viewer->>CDN: Click play → request stream
    CDN->>Viewer: HLS manifest (adaptive bitrate)
    Viewer->>CDN: View, like, comment
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Live streaming** | Add `LiveStream` entity. Use Producer/Consumer pattern for real-time ingestion. Add `LiveTranscoding` strategy for real-time encoding. |
| **Short-form videos (Shorts)** | Add `ShortVideo` with max 60s duration. Separate vertical transcoding profile. Dedicated recommendation algorithm. |
| **Content moderation** | Add Chain of Responsibility: moderation pipeline (automated flagging, human review, appeal). Each filter checks content policy. |
| **Recommendation engine** | Add `RecommenderService` using collaborative filtering + content-based ML. Watch history feeds into Observer → recommender. |
| **Super Chat / donations** | Add `SuperChat` entity during live streams. Strategy pattern for different monetization models (one-time, subscription, pay-per-view). |
| **Multi-language captions** | Add `Caption` entity. Strategy for auto-caption generation (speech-to-text). Extend transcoding pipeline with caption step. |
| **Copyright detection** | Add `CopyrightCheck` to upload pipeline. Strategy pattern for different detection algorithms (audio fingerprinting, video matching). |
| **Analytics dashboard** | Add `AnalyticsFacade` combining view stats, revenue reports, and demographic data from multiple sources. |
