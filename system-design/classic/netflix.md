# Netflix-like Video Streaming Platform

## 1. Problem Statement

Building a global video streaming platform at Netflix scale means orchestrating a content catalog of thousands of movies, TV shows, and documentaries across millions of concurrent users on diverse devices (smart TVs, phones, tablets, browsers). The system must deliver uninterrupted playback with adaptive bitrate streaming that reacts to fluctuating network conditions, maintain per-profile watch history and recommendations across sessions, enforce parental controls, and support offline downloads — all while minimizing startup latency and buffering events. The core challenge is composing a clean domain model and modular streaming pipeline that separates content management, playback logic, personalization, and download management into independently extensible components.

## 2. Requirements

### Functional

| ID | Requirement |
|----|-------------|
| F1 | Browse content catalog by genre, actor, year, and title |
| F2 | Search across movies, TV shows, and documentaries |
| F3 | Stream content with adaptive bitrate (switches quality mid-playback based on bandwidth) |
| F4 | Create and manage multiple profiles under one account with parental controls |
| F5 | Track watch history for each profile (resume from where you left off) |
| F6 | Maintain a "My List" (watchlist) per profile |
| F7 | Generate personalized recommendations per profile |
| F8 | Download content for offline playback |
| F9 | Content ratings with profile-level parental PIN enforcement |
| F10 | Multi-device support — resume across devices |

### Non-Functional

| ID | Requirement |
|----|-------------|
| NF1 | Start playback within 2 seconds of selection (p95) |
| NF2 | Support at least 4 concurrent streams per account |
| NF3 | Adaptive bitrate must switch within 500ms of bandwidth change |
| NF4 | Recommendations must load within 200ms |
| NF5 | System supports offline playback for up to 100 titles per device |

## 3. Core Entities

| Entity | Role |
|--------|------|
| **Account** | Top-level billing entity, owns multiple profiles |
| **Profile** | Individual user within an account — tracks watch history, MyList, preferences, parental rating limit |
| **Content** (abstract) | Base class for all media — title, year, genres, rating, metadata |
| **Movie** | Concrete content with duration, single playback unit |
| **TVShow** | Container of seasons; browse entry point |
| **Episode** | Concrete playback unit within a season of a TVShow |
| **Genre** | Tag for content classification (Action, Comedy, Documentary, etc.) |
| **Rating** | Age/content rating (G, PG, PG-13, R, TV-MA) |
| **WatchHistory** | Tracks per-profile play events: content, progress %, device, timestamp |
| **MyList** | Per-profile watchlist of content items |
| **StreamSession** | Active playback session — holds current content, bitrate, progress, device info, state |
| **StreamingStrategy** (interface) | Pluggable streaming algorithm (adaptive bitrate, download) |
| **RecommendationEngine** | Generates personalized content suggestions per profile |
| **PlayerState** (enum) | State machine for playback: LOADING, PLAYING, PAUSED, BUFFERING, COMPLETED |

## 4. Class Diagram

```mermaid
classDiagram
    class Account {
        +String id
        +String email
        +List~Profile~ profiles
        +int maxConcurrentStreams
        +addProfile(name, ratingLimit)
    }

    class Profile {
        +String id
        +String name
        +Rating maxRating
        +List~WatchHistoryEntry~ watchHistory
        +List~Content~ myList
        +View getRecommendations()
        +View search(String query)
    }

    class Content {
        <<abstract>>
        +String id
        +String title
        +int year
        +List~Genre~ genres
        +Rating rating
        +String posterUrl
        +String description
        +play(Profile)
    }

    class Movie {
        +int durationMinutes
        +play(Profile)
    }

    class TVShow {
        +List~Season~ seasons
        +Season getSeason(int)
        +addSeason(Season)
    }

    class Season {
        +int seasonNumber
        +List~Episode~ episodes
    }

    class Episode {
        +int episodeNumber
        +int seasonNumber
        +int durationMinutes
        +play(Profile)
    }

    class Genre {
        <<enumeration>>
        ACTION
        COMEDY
        DRAMA
        HORROR
        SCI_FI
        DOCUMENTARY
        THRILLER
    }

    class Rating {
        <<enumeration>>
        G
        PG
        PG13
        R
        TV_MA
    }

    class WatchHistoryEntry {
        +Content content
        +int progressSeconds
        +int durationSeconds
        +Timestamp watchedAt
        +String deviceId
        +boolean completed
    }

    class MyList {
        +List~Content~ items
        +add(Content)
        +remove(Content)
        +contains(Content) bool
    }

    class StreamSession {
        +Profile profile
        +Content content
        +PlayerState state
        +int currentBitrate
        +int progressSeconds
        +String deviceId
        +Timestamp startTime
        +pause()
        +resume()
        +stop()
        +updateProgress(int seconds)
    }

    class PlayerState {
        <<enumeration>>
        LOADING
        PLAYING
        PAUSED
        BUFFERING
        COMPLETED
    }

    class StreamingStrategy {
        <<interface>>
        +stream(Content, Profile, DeviceInfo) StreamSession
    }

    class AdaptiveBitrateStreaming {
        +int~ minBitrate
        +int~ maxBitrate
        +stream(Content, Profile, DeviceInfo) StreamSession
        +adaptBitrate(StreamSession, float bandwidth)
    }

    class DownloadStreaming {
        +stream(Content, Profile, DeviceInfo) StreamSession
        +downloadForOffline(Content)
    }

    class RecommendationEngine {
        -Map~String, List~String~~ contentGenres
        -Map~String, List~String~~ profileHistory
        +recommend(Profile) List~Content~
        +contentBased(Profile) List~Content~
        +collaborativeFiltering(Profile) List~Content~
        +train(Profile, Content)
    }

    class NetflixService {
        +search(String query) List~Content~
        +browseByGenre(Genre) List~Content~
        +browseByYear(int) List~Content~
        +playContent(Profile, Content) StreamSession
        +addToMyList(Profile, Content)
        +getRecommendations(Profile) List~Content~
        +getWatchHistory(Profile) List~WatchHistoryEntry~
    }

    class CatalogService {
        <<singleton>>
        -Map~String, Content~ contentById
        -Map~Genre, List~Content~~ contentByGenre
        +getContent(String id) Content
        +search(String query) List~Content~
        +getByGenre(Genre) List~Content~
    }

    Account --> Profile : contains
    Profile --> WatchHistoryEntry : has many
    Profile --> MyList : has
    Profile --> Content : views
    Movie --|> Content
    TVShow --|> Content
    Episode --|> Content
    TVShow --> Season : contains
    Season --> Episode : contains
    WatchHistoryEntry --> Content : references
    MyList --> Content : references
    StreamSession --> Profile : belongs to
    StreamSession --> Content : plays
    StreamSession --> PlayerState : has state
    StreamingStrategy <|.. AdaptiveBitrateStreaming
    StreamingStrategy <|.. DownloadStreaming
    NetflixService --> CatalogService : delegates to
    NetflixService --> StreamingStrategy : uses
    NetflixService --> RecommendationEngine : uses
    NetflixService --> StreamSession : creates
```

## 5. Design Patterns Used

| Pattern | Role | Participants |
|---------|------|-------------|
| **Strategy** | Interchangeable streaming algorithms | `StreamingStrategy` (interface), `AdaptiveBitrateStreaming`, `DownloadStreaming` |
| **Observer** | Notify profiles when new content/episodes added | `ContentPublisher` (subject), `Profile` (observer via notification preference) |
| **Proxy** | Lazy-load content metadata (poster, description) | `ContentProxy` wraps `Content` to defer database load until metadata is accessed |
| **State** | Playback state machine | `PlayerState` enum (`LOADING`, `PLAYING`, `PAUSED`, `BUFFERING`, `COMPLETED`), `StreamSession` as context |
| **Facade** | Unified entry point for the complex subsystem | `NetflixService` — one class for search → browse → play → recommend → MyList |
| **Command** | Encapsulate user actions for queuing/undo | `AddToMyListCommand`, `DownloadCommand`, `PlayCommand` |
| **Singleton** | Central catalog and recommendation engine | `CatalogService`, `RecommendationEngine` |

## 6. Implementation

### C++

```cpp
#include <algorithm>
#include <chrono>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <optional>
#include <queue>
#include <random>
#include <set>
#include <sstream>
#include <stdexcept>
#include <string>
#include <vector>
#include <unordered_map>
#include <unordered_set>

// ============================================================
// Enums
// ============================================================
enum class Genre {
    ACTION, COMEDY, DRAMA, HORROR, SCI_FI, DOCUMENTARY, THRILLER
};

std::string genreToString(Genre g) {
    switch (g) {
        case Genre::ACTION: return "Action";
        case Genre::COMEDY: return "Comedy";
        case Genre::DRAMA: return "Drama";
        case Genre::HORROR: return "Horror";
        case Genre::SCI_FI: return "Sci-Fi";
        case Genre::DOCUMENTARY: return "Documentary";
        case Genre::THRILLER: return "Thriller";
    }
    return "Unknown";
}

enum class Rating { G, PG, PG13, R, TV_MA };

std::string ratingToString(Rating r) {
    switch (r) {
        case Rating::G: return "G";
        case Rating::PG: return "PG";
        case Rating::PG13: return "PG-13";
        case Rating::R: return "R";
        case Rating::TV_MA: return "TV-MA";
    }
    return "Unknown";
}

enum class PlayerState { LOADING, PLAYING, PAUSED, BUFFERING, COMPLETED };

// ============================================================
// Genre tags container
// ============================================================
using GenreList = std::vector<Genre>;

// ============================================================
// Content (abstract base)
// ============================================================
class Content {
public:
    std::string id;
    std::string title;
    int year;
    GenreList genres;
    Rating rating;
    std::string posterUrl;
    std::string description;

    Content(std::string id, std::string title, int year, GenreList genres, Rating rating,
            std::string posterUrl = "", std::string description = "")
        : id(std::move(id)), title(std::move(title)), year(year), genres(std::move(genres)),
          rating(rating), posterUrl(std::move(posterUrl)), description(std::move(description)) {}

    virtual ~Content() = default;
    virtual std::string getType() const = 0;
    virtual int getDurationSeconds() const = 0;

    friend std::ostream& operator<<(std::ostream& os, const Content& c) {
        os << "[" << c.getType() << "] " << c.title << " (" << c.year << ") | "
           << ratingToString(c.rating);
        for (auto g : c.genres) os << " | " << genreToString(g);
        return os;
    }
};

// ============================================================
// Movie
// ============================================================
class Movie : public Content {
public:
    int durationMinutes;

    Movie(std::string id, std::string title, int year, GenreList genres, Rating rating,
          int durationMinutes, std::string posterUrl = "", std::string description = "")
        : Content(std::move(id), std::move(title), year, std::move(genres), rating,
                  std::move(posterUrl), std::move(description)),
          durationMinutes(durationMinutes) {}

    std::string getType() const override { return "Movie"; }
    int getDurationSeconds() const override { return durationMinutes * 60; }
};

// ============================================================
// Episode
// ============================================================
class Episode : public Content {
public:
    int episodeNumber;
    int seasonNumber;
    int durationMinutes;
    std::string showId;

    Episode(std::string id, std::string title, int year, GenreList genres, Rating rating,
            int episodeNumber, int seasonNumber, int durationMinutes,
            std::string showId, std::string posterUrl = "", std::string description = "")
        : Content(std::move(id), std::move(title), year, std::move(genres), rating,
                  std::move(posterUrl), std::move(description)),
          episodeNumber(episodeNumber), seasonNumber(seasonNumber),
          durationMinutes(durationMinutes), showId(std::move(showId)) {}

    std::string getType() const override { return "Episode"; }
    int getDurationSeconds() const override { return durationMinutes * 60; }
};

// ============================================================
// Season
// ============================================================
class Season {
public:
    int seasonNumber;
    std::vector<std::shared_ptr<Episode>> episodes;

    Season(int num) : seasonNumber(num) {}

    void addEpisode(std::shared_ptr<Episode> ep) {
        episodes.push_back(std::move(ep));
    }
};

// ============================================================
// TVShow
// ============================================================
class TVShow : public Content {
public:
    std::vector<Season> seasons;

    TVShow(std::string id, std::string title, int year, GenreList genres, Rating rating,
           std::string posterUrl = "", std::string description = "")
        : Content(std::move(id), std::move(title), year, std::move(genres), rating,
                  std::move(posterUrl), std::move(description)) {}

    std::string getType() const override { return "TV Show"; }
    int getDurationSeconds() const override {
        int total = 0;
        for (auto& s : seasons)
            for (auto& e : s.episodes)
                total += e->getDurationSeconds();
        return total;
    }

    Season& addSeason(int num) {
        seasons.emplace_back(num);
        return seasons.back();
    }

    std::optional<std::shared_ptr<Episode>> getEpisode(int seasonNum, int epNum) const {
        for (auto& s : seasons) {
            if (s.seasonNumber == seasonNum) {
                for (auto& e : s.episodes) {
                    if (e->episodeNumber == epNum) return e;
                }
            }
        }
        return std::nullopt;
    }
};

// ============================================================
// WatchHistoryEntry
// ============================================================
struct WatchHistoryEntry {
    std::shared_ptr<Content> content;
    int progressSeconds;
    int durationSeconds;
    std::string deviceId;
    bool completed;
    std::chrono::system_clock::time_point watchedAt;

    WatchHistoryEntry(std::shared_ptr<Content> content, int progressSeconds,
                      int durationSeconds, std::string deviceId, bool completed = false)
        : content(std::move(content)), progressSeconds(progressSeconds),
          durationSeconds(durationSeconds), deviceId(std::move(deviceId)),
          completed(completed), watchedAt(std::chrono::system_clock::now()) {}
};

// ============================================================
// MyList
// ============================================================
class MyList {
public:
    void add(std::shared_ptr<Content> content) {
        if (contentSet.find(content->id) == contentSet.end()) {
            items.push_back(content);
            contentSet.insert(content->id);
        }
    }

    void remove(const std::string& contentId) {
        auto it = std::remove_if(items.begin(), items.end(),
            [&](auto& c) { return c->id == contentId; });
        if (it != items.end()) {
            items.erase(it, items.end());
            contentSet.erase(contentId);
        }
    }

    bool contains(const std::string& contentId) const {
        return contentSet.find(contentId) != contentSet.end();
    }

    const std::vector<std::shared_ptr<Content>>& getAll() const { return items; }

private:
    std::vector<std::shared_ptr<Content>> items;
    std::unordered_set<std::string> contentSet;
};

// ============================================================
// Profile
// ============================================================
class Profile {
public:
    std::string id;
    std::string name;
    Rating maxRating;
    std::vector<WatchHistoryEntry> watchHistory;
    MyList myList;

    Profile(std::string id, std::string name, Rating maxRating = Rating::PG13)
        : id(std::move(id)), name(std::move(name)), maxRating(maxRating) {}

    bool canWatch(const Content& content) const {
        return static_cast<int>(content.rating) <= static_cast<int>(maxRating);
    }

    void addToHistory(std::shared_ptr<Content> content, int progress, int duration,
                      const std::string& deviceId, bool completed = false) {
        watchHistory.emplace_back(content, progress, duration, deviceId, completed);
    }

    std::optional<int> getResumePosition(const std::string& contentId) const {
        for (auto it = watchHistory.rbegin(); it != watchHistory.rend(); ++it) {
            if (it->content->id == contentId && !it->completed) {
                return it->progressSeconds;
            }
        }
        return std::nullopt;
    }
};

// ============================================================
// Account
// ============================================================
class Account {
public:
    std::string id;
    std::string email;
    std::vector<std::shared_ptr<Profile>> profiles;

    Account(std::string id, std::string email)
        : id(std::move(id)), email(std::move(email)) {}

    std::shared_ptr<Profile> addProfile(const std::string& name, Rating maxRating) {
        auto profile = std::make_shared<Profile>(
            id + "_" + name, name, maxRating);
        profiles.push_back(profile);
        return profile;
    }

    std::shared_ptr<Profile> getProfile(const std::string& profileId) const {
        for (auto& p : profiles) {
            if (p->id == profileId) return p;
        }
        return nullptr;
    }
};

// ============================================================
// StreamSession
// ============================================================
class StreamSession {
public:
    std::shared_ptr<Profile> profile;
    std::shared_ptr<Content> content;
    PlayerState state;
    int currentBitrate;
    int progressSeconds;
    std::string deviceId;
    std::chrono::system_clock::time_point startTime;

    StreamSession(std::shared_ptr<Profile> profile, std::shared_ptr<Content> content,
                  const std::string& deviceId, int initialBitrate = 5000)
        : profile(std::move(profile)), content(std::move(content)),
          state(PlayerState::LOADING), currentBitrate(initialBitrate),
          progressSeconds(0), deviceId(deviceId),
          startTime(std::chrono::system_clock::now()) {}

    void pause() {
        if (state == PlayerState::PLAYING) state = PlayerState::PAUSED;
    }

    void resume() {
        if (state == PlayerState::PAUSED) state = PlayerState::PLAYING;
    }

    void stop() {
        state = PlayerState::COMPLETED;
    }

    void updateProgress(int seconds) {
        progressSeconds = seconds;
        if (progressSeconds >= content->getDurationSeconds()) {
            state = PlayerState::COMPLETED;
        }
    }

    void setBitrate(int bitrate) {
        currentBitrate = bitrate;
    }

    std::string stateToString() const {
        switch (state) {
            case PlayerState::LOADING: return "LOADING";
            case PlayerState::PLAYING: return "PLAYING";
            case PlayerState::PAUSED: return "PAUSED";
            case PlayerState::BUFFERING: return "BUFFERING";
            case PlayerState::COMPLETED: return "COMPLETED";
        }
        return "UNKNOWN";
    }
};

// ============================================================
// StreamingStrategy (interface)
// ============================================================
class StreamingStrategy {
public:
    virtual ~StreamingStrategy() = default;
    virtual std::shared_ptr<StreamSession> stream(
        std::shared_ptr<Content> content, std::shared_ptr<Profile> profile,
        const std::string& deviceId) = 0;
    virtual std::string getName() const = 0;
};

// ============================================================
// AdaptiveBitrateStreaming
// ============================================================
class AdaptiveBitrateStreaming : public StreamingStrategy {
public:
    int minBitrate;
    int maxBitrate;

    AdaptiveBitrateStreaming(int minBps = 500, int maxBps = 15000)
        : minBitrate(minBps), maxBitrate(maxBps) {}

    std::shared_ptr<StreamSession> stream(
        std::shared_ptr<Content> content, std::shared_ptr<Profile> profile,
        const std::string& deviceId) override
    {
        auto session = std::make_shared<StreamSession>(
            profile, content, deviceId, maxBitrate);

        // Simulate bandwidth detection and initial quality selection
        int detectedBandwidth = 8000; // kbps
        int selectedBitrate = std::clamp(detectedBandwidth, minBitrate, maxBitrate);
        session->setBitrate(selectedBitrate);
        session->state = PlayerState::PLAYING;

        std::cout << "  [AdaptiveBitrate] Starting stream at " << selectedBitrate
                  << " kbps (range: " << minBitrate << "-" << maxBitrate << ")\n";
        return session;
    }

    void adaptBitrate(std::shared_ptr<StreamSession> session, float bandwidthKbps) {
        int newBitrate = std::clamp(static_cast<int>(bandwidthKbps), minBitrate, maxBitrate);
        session->setBitrate(newBitrate);
        std::cout << "  [AdaptiveBitrate] Adapting to " << newBitrate << " kbps\n";
    }

    std::string getName() const override { return "Adaptive Bitrate"; }
};

// ============================================================
// DownloadStreaming
// ============================================================
class DownloadStreaming : public StreamingStrategy {
public:
    std::shared_ptr<StreamSession> stream(
        std::shared_ptr<Content> content, std::shared_ptr<Profile> profile,
        const std::string& deviceId) override
    {
        auto session = std::make_shared<StreamSession>(
            profile, content, deviceId, 10000);
        session->state = PlayerState::PLAYING;
        std::cout << "  [DownloadStreaming] Playing from local storage: "
                  << content->title << "\n";
        return session;
    }

    void downloadForOffline(std::shared_ptr<Content> content) {
        std::cout << "  [DownloadStreaming] Downloading " << content->title
                  << " for offline playback (" << content->getDurationSeconds() / 60
                  << " min)\n";
    }

    std::string getName() const override { return "Download"; }
};

// ============================================================
// Observer (interface) + concrete callback observer
// ============================================================
class Observer {
public:
    virtual ~Observer() = default;
    virtual void update(const std::string& message) = 0;
};

class CallbackObserver : public Observer {
public:
    using Callback = std::function<void(const std::string&)>;
    explicit CallbackObserver(Callback cb) : cb_(std::move(cb)) {}
    void update(const std::string& msg) override { cb_(msg); }
private:
    Callback cb_;
};

// ============================================================
// Subject
// ============================================================
class Subject {
public:
    void addObserver(std::shared_ptr<Observer> obs) {
        observers_.push_back(std::move(obs));
    }

    void notifyObservers(const std::string& message) {
        for (auto& o : observers_) o->update(message);
    }

private:
    std::vector<std::shared_ptr<Observer>> observers_;
};

// ============================================================
// ContentPublisher (Observer subject)
// ============================================================
class ContentPublisher : public Subject {
public:
    void publishNewSeason(const std::string& showTitle, int seasonNum) {
        std::string msg = "New season " + std::to_string(seasonNum)
                        + " of \"" + showTitle + "\" is now available!";
        notifyObservers(msg);
    }
};

// ============================================================
// CatalogService (Singleton)
// ============================================================
class CatalogService {
public:
    static CatalogService& getInstance() {
        static CatalogService instance;
        return instance;
    }

    void addContent(std::shared_ptr<Content> content) {
        contentById[content->id] = content;
        for (auto g : content->genres) {
            contentByGenre[g].push_back(content);
        }
    }

    std::shared_ptr<Content> getContent(const std::string& id) const {
        auto it = contentById.find(id);
        if (it != contentById.end()) return it->second;
        return nullptr;
    }

    std::vector<std::shared_ptr<Content>> search(const std::string& query) const {
        std::vector<std::shared_ptr<Content>> results;
        std::string lower = toLower(query);
        for (auto& [id, content] : contentById) {
            if (toLower(content->title).find(lower) != std::string::npos) {
                results.push_back(content);
            }
        }
        return results;
    }

    std::vector<std::shared_ptr<Content>> getByGenre(Genre genre) const {
        auto it = contentByGenre.find(genre);
        if (it != contentByGenre.end()) return it->second;
        return {};
    }

    std::vector<std::shared_ptr<Content>> getAll() const {
        std::vector<std::shared_ptr<Content>> result;
        for (auto& [id, c] : contentById) result.push_back(c);
        return result;
    }

private:
    CatalogService() = default;
    CatalogService(const CatalogService&) = delete;
    CatalogService& operator=(const CatalogService&) = delete;

    std::unordered_map<std::string, std::shared_ptr<Content>> contentById;
    std::map<Genre, std::vector<std::shared_ptr<Content>>> contentByGenre;

    static std::string toLower(const std::string& s) {
        std::string r = s;
        std::transform(r.begin(), r.end(), r.begin(), ::tolower);
        return r;
    }
};

// ============================================================
// RecommendationEngine (Singleton)
// ============================================================
class RecommendationEngine {
public:
    static RecommendationEngine& getInstance() {
        static RecommendationEngine instance;
        return instance;
    }

    void train(const std::string& profileId, std::shared_ptr<Content> content) {
        profileHistory[profileId].push_back(content);
    }

    std::vector<std::shared_ptr<Content>> recommend(
        const std::shared_ptr<Profile>& profile, int maxResults = 5) const
    {
        auto historyIt = profileHistory.find(profile->id);
        if (historyIt == profileHistory.end() || historyIt->second.empty()) {
            return getTrending(maxResults);
        }

        // Content-based filtering: find content similar to what user watched
        std::unordered_set<std::string> seen;
        for (auto& entry : profile->watchHistory) {
            seen.insert(entry.content->id);
        }

        // Score content by genre overlap with watched content
        std::map<std::string, std::pair<std::shared_ptr<Content>, int>> scored;

        for (auto& watched : historyIt->second) {
            auto& catalog = CatalogService::getInstance();
            for (auto& candidate : catalog.getAll()) {
                if (seen.count(candidate->id)) continue;

                int overlap = 0;
                for (auto g : candidate->genres) {
                    for (auto wg : watched->genres) {
                        if (g == wg) ++overlap;
                    }
                }
                if (overlap > 0) {
                    scored[candidate->id].first = candidate;
                    scored[candidate->id].second += overlap * 10;
                }
            }
        }

        // Collaborative: if other profiles watched similar content (simplified)
        for (auto& [pid, history] : profileHistory) {
            if (pid == profile->id) continue;
            for (auto& watched : history) {
                for (auto& entry : profile->watchHistory) {
                    if (watched->id == entry.content->id) {
                        // Other profile liked the same content, recommend what else they watched
                        for (auto& otherWatched : history) {
                            if (!seen.count(otherWatched->id)) {
                                scored[otherWatched->id].first = otherWatched;
                                scored[otherWatched->id].second += 5;
                            }
                        }
                    }
                }
            }
        }

        std::vector<std::pair<std::shared_ptr<Content>, int>> sorted;
        for (auto& [id, pair] : scored) {
            sorted.push_back(pair);
        }
        std::sort(sorted.begin(), sorted.end(),
            [](auto& a, auto& b) { return a.second > b.second; });

        std::vector<std::shared_ptr<Content>> results;
        for (int i = 0; i < std::min(maxResults, (int)sorted.size()); ++i) {
            results.push_back(sorted[i].first);
        }
        return results;
    }

    std::vector<std::shared_ptr<Content>> getTrending(int count = 5) const {
        auto all = CatalogService::getInstance().getAll();
        if (all.empty()) return {};
        std::shuffle(all.begin(), all.end(), rng_);
        return std::vector<std::shared_ptr<Content>>(
            all.begin(), all.begin() + std::min(count, (int)all.size()));
    }

private:
    RecommendationEngine() : rng_(std::random_device{}()) {}
    RecommendationEngine(const RecommendationEngine&) = delete;
    RecommendationEngine& operator=(const RecommendationEngine&) = delete;

    std::unordered_map<std::string, std::vector<std::shared_ptr<Content>>> profileHistory;
    mutable std::mt19937 rng_;
};

// ============================================================
// Command (interface)
// ============================================================
class Command {
public:
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual std::string description() const = 0;
};

// ============================================================
// AddToMyListCommand
// ============================================================
class AddToMyListCommand : public Command {
public:
    AddToMyListCommand(std::shared_ptr<Profile> profile, std::shared_ptr<Content> content)
        : profile_(std::move(profile)), content_(std::move(content)) {}

    void execute() override {
        profile_->myList.add(content_);
    }

    void undo() override {
        profile_->myList.remove(content_->id);
    }

    std::string description() const override {
        return "Add \"" + content_->title + "\" to My List";
    }

private:
    std::shared_ptr<Profile> profile_;
    std::shared_ptr<Content> content_;
};

// ============================================================
// CommandQueue
// ============================================================
class CommandQueue {
public:
    void addCommand(std::shared_ptr<Command> cmd) {
        queue_.push(cmd);
    }

    void processAll() {
        while (!queue_.empty()) {
            auto cmd = queue_.front();
            queue_.pop();
            std::cout << "  [CommandQueue] Executing: " << cmd->description() << "\n";
            cmd->execute();
            history_.push_back(cmd);
        }
    }

    void undoLast() {
        if (!history_.empty()) {
            auto cmd = history_.back();
            history_.pop_back();
            std::cout << "  [CommandQueue] Undoing: " << cmd->description() << "\n";
            cmd->undo();
        }
    }

private:
    std::queue<std::shared_ptr<Command>> queue_;
    std::vector<std::shared_ptr<Command>> history_;
};

// ============================================================
// ContentProxy (Proxy pattern - lazy load metadata)
// ============================================================
class ContentProxy {
public:
    explicit ContentProxy(std::string contentId)
        : contentId_(std::move(contentId)), realContent_(nullptr) {}

    std::shared_ptr<Content> getContent() {
        if (!realContent_) {
            std::cout << "  [ContentProxy] Lazy-loading metadata for " << contentId_ << "\n";
            realContent_ = CatalogService::getInstance().getContent(contentId_);
        }
        return realContent_;
    }

    std::string getTitle() {
        auto c = getContent();
        return c ? c->title : "Unknown";
    }

private:
    std::string contentId_;
    std::shared_ptr<Content> realContent_;
};

// ============================================================
// NetflixService (Facade)
// ============================================================
class NetflixService {
public:
    NetflixService(std::shared_ptr<StreamingStrategy> strategy)
        : streamingStrategy_(std::move(strategy)),
          catalog_(CatalogService::getInstance()),
          recommender_(RecommendationEngine::getInstance()) {}

    void setStreamingStrategy(std::shared_ptr<StreamingStrategy> strategy) {
        streamingStrategy_ = std::move(strategy);
    }

    std::vector<std::shared_ptr<Content>> search(const std::string& query) const {
        return catalog_.search(query);
    }

    std::vector<std::shared_ptr<Content>> browseByGenre(Genre genre) const {
        return catalog_.getByGenre(genre);
    }

    std::vector<std::shared_ptr<Content>> browseByYear(int year) const {
        std::vector<std::shared_ptr<Content>> result;
        for (auto& c : catalog_.getAll()) {
            if (c->year == year) result.push_back(c);
        }
        return result;
    }

    std::optional<std::shared_ptr<StreamSession>> playContent(
        std::shared_ptr<Profile> profile, const std::string& contentId,
        const std::string& deviceId = "web")
    {
        auto content = catalog_.getContent(contentId);
        if (!content) {
            std::cout << "  [NetflixService] Content not found: " << contentId << "\n";
            return std::nullopt;
        }

        if (!profile->canWatch(*content)) {
            std::cout << "  [NetflixService] " << profile->name
                      << " cannot watch " << content->title
                      << " (parental control: max " << ratingToString(profile->maxRating)
                      << ", content: " << ratingToString(content->rating) << ")\n";
            return std::nullopt;
        }

        auto session = streamingStrategy_->stream(content, profile, deviceId);

        // Resume from last position if available
        auto resumePos = profile->getResumePosition(contentId);
        if (resumePos) {
            session->updateProgress(*resumePos);
            std::cout << "  [NetflixService] Resuming " << content->title
                      << " at " << *resumePos << "s\n";
        }

        recommender_.train(profile->id, content);
        return session;
    }

    void addToMyList(std::shared_ptr<Profile> profile, std::shared_ptr<Content> content) {
        profile->myList.add(content);
        std::cout << "  [NetflixService] Added \"" << content->title
                  << "\" to " << profile->name << "'s My List\n";
    }

    std::vector<std::shared_ptr<Content>> getRecommendations(
        std::shared_ptr<Profile> profile, int count = 3) const
    {
        return recommender_.recommend(profile, count);
    }

    std::vector<WatchHistoryEntry> getWatchHistory(
        std::shared_ptr<Profile> profile) const
    {
        return profile->watchHistory;
    }

    void updateWatchProgress(std::shared_ptr<StreamSession> session) {
        session->profile->addToHistory(
            session->content, session->progressSeconds,
            session->content->getDurationSeconds(), session->deviceId,
            session->state == PlayerState::COMPLETED);
    }

private:
    std::shared_ptr<StreamingStrategy> streamingStrategy_;
    CatalogService& catalog_;
    RecommendationEngine& recommender_;
};

// ============================================================
// Demo
// ============================================================
int main() {
    std::cout << "=== Netflix-like Video Streaming Platform Demo ===\n\n";

    // Seed catalog with content
    auto& catalog = CatalogService::getInstance();

    auto movie1 = std::make_shared<Movie>("m1", "The Dark Horizon", 2024,
        GenreList{Genre::ACTION, Genre::SCI_FI}, Rating::PG13, 142,
        "/posters/dark_horizon.jpg", "A thrilling sci-fi action adventure");

    auto movie2 = std::make_shared<Movie>("m2", "Laugh Factory", 2023,
        GenreList{Genre::COMEDY}, Rating::PG, 98,
        "/posters/laugh_factory.jpg", "Side-splitting comedy");

    auto movie3 = std::make_shared<Movie>("m3", "Deep Ocean", 2024,
        GenreList{Genre::DOCUMENTARY, Genre::DRAMA}, Rating::G, 86,
        "/posters/deep_ocean.jpg", "Explore the mysteries of the ocean");

    auto movie4 = std::make_shared<Movie>("m4", "Night Terror", 2023,
        GenreList{Genre::HORROR, Genre::THRILLER}, Rating::R, 112,
        "/posters/night_terror.jpg", "A chilling horror experience");

    auto movie5 = std::make_shared<Movie>("m5", "Quantum Paradox", 2025,
        GenreList{Genre::SCI_FI, Genre::THRILLER}, Rating::PG13, 135,
        "/posters/quantum.jpg", "A mind-bending sci-fi thriller");

    auto show1 = std::make_shared<TVShow>("s1", "Digital Empires", 2022,
        GenreList{Genre::DRAMA, Genre::THRILLER}, Rating::TV_MA,
        "/posters/digital_empires.jpg", "A gripping drama about tech empires");

    auto& s1s1 = show1->addSeason(1);
    s1s1.addEpisode(std::make_shared<Episode>("s1e1", "The Launch", 2022,
        GenreList{Genre::DRAMA, Genre::THRILLER}, Rating::TV_MA,
        1, 1, 52, "s1", "/posters/de_ep1.jpg"));
    s1s1.addEpisode(std::make_shared<Episode>("s1e2", "The Acquisition", 2022,
        GenreList{Genre::DRAMA, Genre::THRILLER}, Rating::TV_MA,
        2, 1, 48, "s1", "/posters/de_ep2.jpg"));
    s1s1.addEpisode(std::make_shared<Episode>("s1e3", "The Fallout", 2022,
        GenreList{Genre::DRAMA, Genre::THRILLER}, Rating::TV_MA,
        3, 1, 55, "s1", "/posters/de_ep3.jpg"));

    catalog.addContent(movie1);
    catalog.addContent(movie2);
    catalog.addContent(movie3);
    catalog.addContent(movie4);
    catalog.addContent(movie5);

    // Add TV show episodes individually for search
    for (auto& s : show1->seasons)
        for (auto& e : s.episodes)
            catalog.addContent(e);
    catalog.addContent(show1); // Add the show itself too

    // Create account and profiles
    auto account = std::make_shared<Account>("acc1", "alice@example.com");
    auto adultProfile = account->addProfile("Alice", Rating::TV_MA);
    auto kidProfile = account->addProfile("Junior", Rating::PG);

    // Create NetflixService facade with adaptive bitrate
    auto adaptiveStrategy = std::make_shared<AdaptiveBitrateStreaming>(500, 15000);
    NetflixService netflix(adaptiveStrategy);

    std::cout << "--- Browse: Action Movies ---\n";
    auto actionMovies = netflix.browseByGenre(Genre::ACTION);
    for (auto& m : actionMovies) {
        std::cout << "  " << *m << "\n";
    }

    std::cout << "\n--- Search: \"quantum\" ---\n";
    auto searchResults = netflix.search("quantum");
    for (auto& c : searchResults) {
        std::cout << "  " << *c << "\n";
    }

    std::cout << "\n--- Alice watches \"The Dark Horizon\" (resume simulation) ---\n";
    // Simulate existing watch history so resume works
    adultProfile->addToHistory(movie1, 1200, movie1->getDurationSeconds(), "tv", false);
    auto session1 = netflix.playContent(adultProfile, "m1", "tv");
    if (session1) {
        std::cout << "  Session: " << (*session1)->content->title
                  << " | State: " << (*session1)->stateToString()
                  << " | Bitrate: " << (*session1)->currentBitrate << " kbps\n";

        // Simulate adaptive bitrate change
        adaptiveStrategy->adaptBitrate(*session1, 3000.0f);

        // Update progress
        (*session1)->updateProgress(1800);
        std::cout << "  Watched to " << (*session1)->progressSeconds << "s\n";

        // Pause
        (*session1)->pause();
        std::cout << "  Paused. State: " << (*session1)->stateToString() << "\n";

        netflix.updateWatchProgress(*session1);
    }

    std::cout << "\n--- Alice watches Episode 1 of \"Digital Empires\" ---\n";
    auto ep1 = catalog.getContent("s1e1");
    if (ep1) {
        auto adultProfilePtr = adultProfile; // get shared_ptr
        auto session2 = netflix.playContent(adultProfile, "s1e1", "phone");
        if (session2) {
            (*session2)->updateProgress(3120);
            (*session2)->stop();
            netflix.updateWatchProgress(*session2);
            std::cout << "  Completed: " << ((*session2)->state == PlayerState::COMPLETED ? "yes" : "no") << "\n";
        }
    }

    std::cout << "\n--- Recommendations for Alice ---\n";
    auto recs = netflix.getRecommendations(adultProfile, 3);
    for (auto& r : recs) {
        std::cout << "  -> " << *r << "\n";
    }

    std::cout << "\n--- Junior tries to watch \"Night Terror\" (R-rated) ---\n";
    auto failedSession = netflix.playContent(kidProfile, "m4", "tablet");
    if (!failedSession) {
        std::cout << "  (Blocked by parental controls)\n";
    }

    std::cout << "\n--- Add to My List (Command pattern) ---\n";
    CommandQueue cmdQueue;
    cmdQueue.addCommand(std::make_shared<AddToMyListCommand>(adultProfile, movie2));
    cmdQueue.addCommand(std::make_shared<AddToMyListCommand>(adultProfile, movie5));
    cmdQueue.processAll();

    std::cout << "\n  " << adultProfile->name << "'s My List:\n";
    for (auto& item : adultProfile->myList.getAll()) {
        std::cout << "    - " << item->title << "\n";
    }

    cmdQueue.undoLast();

    std::cout << "\n  After undo, " << adultProfile->name << "'s My List:\n";
    for (auto& item : adultProfile->myList.getAll()) {
        std::cout << "    - " << item->title << "\n";
    }

    std::cout << "\n--- ContentProxy lazy-load example ---\n";
    ContentProxy proxy("m3");
    std::cout << "  Title via proxy: " << proxy.getTitle() << "\n";

    std::cout << "\n--- Observer: New season notification ---\n";
    ContentPublisher publisher;
    publisher.addObserver(std::make_shared<CallbackObserver>(
        [](const std::string& msg) {
            std::cout << "  [Notified] " << msg << "\n";
        }
    ));
    publisher.publishNewSeason("Digital Empires", 2);

    std::cout << "\n--- Switch to Download Streaming ---\n";
    auto downloadStrategy = std::make_shared<DownloadStreaming>();
    netflix.setStreamingStrategy(downloadStrategy);

    auto downloadSession = netflix.playContent(adultProfile, "m2", "phone");
    if (downloadSession) {
        downloadStrategy->downloadForOffline(movie2);
    }

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript

```js
// ============================================================
// Enums
// ============================================================
const Genre = Object.freeze({
    ACTION: 'Action',
    COMEDY: 'Comedy',
    DRAMA: 'Drama',
    HORROR: 'Horror',
    SCI_FI: 'Sci-Fi',
    DOCUMENTARY: 'Documentary',
    THRILLER: 'Thriller',
});

const Rating = Object.freeze({
    G: 0, PG: 1, PG13: 2, R: 3, TV_MA: 4,
});

const RatingName = { 0: 'G', 1: 'PG', 2: 'PG-13', 3: 'R', 4: 'TV-MA' };

const PlayerState = Object.freeze({
    LOADING: 'LOADING',
    PLAYING: 'PLAYING',
    PAUSED: 'PAUSED',
    BUFFERING: 'BUFFERING',
    COMPLETED: 'COMPLETED',
});

// ============================================================
// Content (abstract base)
// ============================================================
class Content {
    constructor(id, title, year, genres, rating, posterUrl = '', description = '') {
        this.id = id;
        this.title = title;
        this.year = year;
        this.genres = genres;
        this.rating = rating;
        this.posterUrl = posterUrl;
        this.description = description;
    }

    toString() {
        return `[${this.getType()}] ${this.title} (${this.year}) | ${RatingName[this.rating]} | ${this.genres.join(', ')}`;
    }
}

// ============================================================
// Movie
// ============================================================
class Movie extends Content {
    constructor(id, title, year, genres, rating, durationMinutes, posterUrl = '', description = '') {
        super(id, title, year, genres, rating, posterUrl, description);
        this.durationMinutes = durationMinutes;
    }

    getType() { return 'Movie'; }
    getDurationSeconds() { return this.durationMinutes * 60; }
}

// ============================================================
// Episode
// ============================================================
class Episode extends Content {
    constructor(id, title, year, genres, rating, episodeNumber, seasonNumber, durationMinutes, showId, posterUrl = '', description = '') {
        super(id, title, year, genres, rating, posterUrl, description);
        this.episodeNumber = episodeNumber;
        this.seasonNumber = seasonNumber;
        this.durationMinutes = durationMinutes;
        this.showId = showId;
    }

    getType() { return 'Episode'; }
    getDurationSeconds() { return this.durationMinutes * 60; }
}

// ============================================================
// Season
// ============================================================
class Season {
    constructor(seasonNumber) {
        this.seasonNumber = seasonNumber;
        this.episodes = [];
    }

    addEpisode(ep) { this.episodes.push(ep); }
}

// ============================================================
// TVShow
// ============================================================
class TVShow extends Content {
    constructor(id, title, year, genres, rating, posterUrl = '', description = '') {
        super(id, title, year, genres, rating, posterUrl, description);
        this.seasons = [];
    }

    getType() { return 'TV Show'; }
    getDurationSeconds() {
        return this.seasons.reduce((sum, s) =>
            sum + s.episodes.reduce((s2, e) => s2 + e.getDurationSeconds(), 0), 0);
    }

    addSeason(num) {
        const s = new Season(num);
        this.seasons.push(s);
        return s;
    }

    getEpisode(seasonNum, epNum) {
        for (const s of this.seasons) {
            if (s.seasonNumber === seasonNum) {
                return s.episodes.find(e => e.episodeNumber === epNum) || null;
            }
        }
        return null;
    }
}

// ============================================================
// MyList
// ============================================================
class MyList {
    constructor() {
        this.items = [];
        this.contentSet = new Set();
    }

    add(content) {
        if (!this.contentSet.has(content.id)) {
            this.items.push(content);
            this.contentSet.add(content.id);
        }
    }

    remove(contentId) {
        const idx = this.items.findIndex(c => c.id === contentId);
        if (idx !== -1) {
            this.items.splice(idx, 1);
            this.contentSet.delete(contentId);
        }
    }

    contains(contentId) { return this.contentSet.has(contentId); }
    getAll() { return this.items; }
}

// ============================================================
// Profile
// ============================================================
class Profile {
    constructor(id, name, maxRating = Rating.PG13) {
        this.id = id;
        this.name = name;
        this.maxRating = maxRating;
        this.watchHistory = [];
        this.myList = new MyList();
    }

    canWatch(content) { return content.rating <= this.maxRating; }

    addToHistory(content, progress, duration, deviceId, completed = false) {
        this.watchHistory.push({
            content, progressSeconds: progress, durationSeconds: duration,
            deviceId, completed, watchedAt: new Date(),
        });
    }

    getResumePosition(contentId) {
        for (let i = this.watchHistory.length - 1; i >= 0; i--) {
            const entry = this.watchHistory[i];
            if (entry.content.id === contentId && !entry.completed) {
                return entry.progressSeconds;
            }
        }
        return null;
    }
}

// ============================================================
// Account
// ============================================================
class Account {
    constructor(id, email) {
        this.id = id;
        this.email = email;
        this.profiles = [];
    }

    addProfile(name, maxRating) {
        const profile = new Profile(`${this.id}_${name}`, name, maxRating);
        this.profiles.push(profile);
        return profile;
    }

    getProfile(profileId) {
        return this.profiles.find(p => p.id === profileId) || null;
    }
}

// ============================================================
// StreamSession
// ============================================================
class StreamSession {
    constructor(profile, content, deviceId, initialBitrate = 5000) {
        this.profile = profile;
        this.content = content;
        this.state = PlayerState.LOADING;
        this.currentBitrate = initialBitrate;
        this.progressSeconds = 0;
        this.deviceId = deviceId;
        this.startTime = new Date();
    }

    pause() { if (this.state === PlayerState.PLAYING) this.state = PlayerState.PAUSED; }
    resume() { if (this.state === PlayerState.PAUSED) this.state = PlayerState.PLAYING; }
    stop() { this.state = PlayerState.COMPLETED; }

    updateProgress(seconds) {
        this.progressSeconds = seconds;
        if (this.progressSeconds >= this.content.getDurationSeconds()) {
            this.state = PlayerState.COMPLETED;
        }
    }

    setBitrate(bitrate) { this.currentBitrate = bitrate; }
}

// ============================================================
// StreamingStrategy (interface)
// ============================================================
class StreamingStrategy {
    stream(content, profile, deviceId) {
        throw new Error('Subclass must implement stream()');
    }
    getName() { return 'Base'; }
}

// ============================================================
// AdaptiveBitrateStreaming
// ============================================================
class AdaptiveBitrateStreaming extends StreamingStrategy {
    constructor(minBitrate = 500, maxBitrate = 15000) {
        super();
        this.minBitrate = minBitrate;
        this.maxBitrate = maxBitrate;
    }

    stream(content, profile, deviceId) {
        const session = new StreamSession(profile, content, deviceId, this.maxBitrate);
        const detectedBandwidth = 8000;
        const selectedBitrate = Math.max(this.minBitrate, Math.min(detectedBandwidth, this.maxBitrate));
        session.setBitrate(selectedBitrate);
        session.state = PlayerState.PLAYING;
        console.log(`  [AdaptiveBitrate] Starting stream at ${selectedBitrate} kbps (range: ${this.minBitrate}-${this.maxBitrate})`);
        return session;
    }

    adaptBitrate(session, bandwidthKbps) {
        const newBitrate = Math.max(this.minBitrate, Math.min(bandwidthKbps, this.maxBitrate));
        session.setBitrate(newBitrate);
        console.log(`  [AdaptiveBitrate] Adapting to ${newBitrate} kbps`);
    }

    getName() { return 'Adaptive Bitrate'; }
}

// ============================================================
// DownloadStreaming
// ============================================================
class DownloadStreaming extends StreamingStrategy {
    stream(content, profile, deviceId) {
        const session = new StreamSession(profile, content, deviceId, 10000);
        session.state = PlayerState.PLAYING;
        console.log(`  [DownloadStreaming] Playing from local storage: ${content.title}`);
        return session;
    }

    downloadForOffline(content) {
        console.log(`  [DownloadStreaming] Downloading ${content.title} for offline playback (${Math.floor(content.getDurationSeconds() / 60)} min)`);
    }

    getName() { return 'Download'; }
}

// ============================================================
// CatalogService (Singleton)
// ============================================================
class CatalogService {
    constructor() {
        if (CatalogService._instance) return CatalogService._instance;
        this.contentById = new Map();
        this.contentByGenre = new Map();
        CatalogService._instance = this;
    }

    static getInstance() {
        if (!CatalogService._instance) new CatalogService();
        return CatalogService._instance;
    }

    addContent(content) {
        this.contentById.set(content.id, content);
        for (const g of content.genres) {
            if (!this.contentByGenre.has(g)) this.contentByGenre.set(g, []);
            this.contentByGenre.get(g).push(content);
        }
    }

    getContent(id) { return this.contentById.get(id) || null; }

    search(query) {
        const lower = query.toLowerCase();
        return [...this.contentById.values()].filter(c =>
            c.title.toLowerCase().includes(lower));
    }

    getByGenre(genre) { return this.contentByGenre.get(genre) || []; }

    getAll() { return [...this.contentById.values()]; }
}

// ============================================================
// RecommendationEngine (Singleton)
// ============================================================
class RecommendationEngine {
    constructor() {
        if (RecommendationEngine._instance) return RecommendationEngine._instance;
        this.profileHistory = new Map();
        RecommendationEngine._instance = this;
    }

    static getInstance() {
        if (!RecommendationEngine._instance) new RecommendationEngine();
        return RecommendationEngine._instance;
    }

    train(profileId, content) {
        if (!this.profileHistory.has(profileId)) this.profileHistory.set(profileId, []);
        this.profileHistory.get(profileId).push(content);
    }

    recommend(profile, maxResults = 5) {
        const history = this.profileHistory.get(profile.id);
        if (!history || history.length === 0) return this.getTrending(maxResults);

        const seen = new Set(profile.watchHistory.map(e => e.content.id));
        const scored = new Map();
        const catalog = CatalogService.getInstance();

        for (const watched of history) {
            for (const candidate of catalog.getAll()) {
                if (seen.has(candidate.id)) continue;
                const overlap = candidate.genres.filter(g => watched.genres.includes(g)).length;
                if (overlap > 0) {
                    scored.set(candidate.id, {
                        content: candidate,
                        score: (scored.get(candidate.id)?.score || 0) + overlap * 10,
                    });
                }
            }
        }

        // Collaborative signal
        for (const [pid, hist] of this.profileHistory) {
            if (pid === profile.id) continue;
            for (const watched of hist) {
                if (profile.watchHistory.some(e => e.content.id === watched.id)) {
                    for (const other of hist) {
                        if (!seen.has(other.id)) {
                            scored.set(other.id, {
                                content: other,
                                score: (scored.get(other.id)?.score || 0) + 5,
                            });
                        }
                    }
                }
            }
        }

        const sorted = [...scored.values()].sort((a, b) => b.score - a.score);
        return sorted.slice(0, maxResults).map(s => s.content);
    }

    getTrending(count = 5) {
        const all = CatalogService.getInstance().getAll();
        for (let i = all.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [all[i], all[j]] = [all[j], all[i]];
        }
        return all.slice(0, count);
    }
}

// ============================================================
// Command (interface)
// ============================================================
class Command {
    execute() { throw new Error('Subclass must implement execute()'); }
    undo() { throw new Error('Subclass must implement undo()'); }
    description() { return ''; }
}

// ============================================================
// AddToMyListCommand
// ============================================================
class AddToMyListCommand extends Command {
    constructor(profile, content) {
        super();
        this.profile = profile;
        this.content = content;
    }

    execute() { this.profile.myList.add(this.content); }
    undo() { this.profile.myList.remove(this.content.id); }
    description() { return `Add "${this.content.title}" to My List`; }
}

// ============================================================
// CommandQueue
// ============================================================
class CommandQueue {
    constructor() {
        this.queue = [];
        this.history = [];
    }

    addCommand(cmd) { this.queue.push(cmd); }

    processAll() {
        while (this.queue.length > 0) {
            const cmd = this.queue.shift();
            console.log(`  [CommandQueue] Executing: ${cmd.description()}`);
            cmd.execute();
            this.history.push(cmd);
        }
    }

    undoLast() {
        const cmd = this.history.pop();
        if (cmd) {
            console.log(`  [CommandQueue] Undoing: ${cmd.description()}`);
            cmd.undo();
        }
    }
}

// ============================================================
// ContentProxy (Proxy pattern)
// ============================================================
class ContentProxy {
    constructor(contentId) {
        this.contentId = contentId;
        this.realContent = null;
    }

    getContent() {
        if (!this.realContent) {
            console.log(`  [ContentProxy] Lazy-loading metadata for ${this.contentId}`);
            this.realContent = CatalogService.getInstance().getContent(this.contentId);
        }
        return this.realContent;
    }

    getTitle() {
        const c = this.getContent();
        return c ? c.title : 'Unknown';
    }
}

// ============================================================
// NetflixService (Facade)
// ============================================================
class NetflixService {
    constructor(strategy) {
        this.streamingStrategy = strategy;
        this.catalog = CatalogService.getInstance();
        this.recommender = RecommendationEngine.getInstance();
    }

    setStreamingStrategy(strategy) { this.streamingStrategy = strategy; }

    search(query) { return this.catalog.search(query); }
    browseByGenre(genre) { return this.catalog.getByGenre(genre); }

    browseByYear(year) {
        return this.catalog.getAll().filter(c => c.year === year);
    }

    playContent(profile, contentId, deviceId = 'web') {
        const content = this.catalog.getContent(contentId);
        if (!content) {
            console.log(`  [NetflixService] Content not found: ${contentId}`);
            return null;
        }

        if (!profile.canWatch(content)) {
            console.log(`  [NetflixService] ${profile.name} cannot watch ${content.title} (parental control: max ${RatingName[profile.maxRating]}, content: ${RatingName[content.rating]})`);
            return null;
        }

        const session = this.streamingStrategy.stream(content, profile, deviceId);
        const resumePos = profile.getResumePosition(contentId);
        if (resumePos) {
            session.updateProgress(resumePos);
            console.log(`  [NetflixService] Resuming ${content.title} at ${resumePos}s`);
        }

        this.recommender.train(profile.id, content);
        return session;
    }

    addToMyList(profile, content) {
        profile.myList.add(content);
        console.log(`  [NetflixService] Added "${content.title}" to ${profile.name}'s My List`);
    }

    getRecommendations(profile, count = 3) {
        return this.recommender.recommend(profile, count);
    }

    getWatchHistory(profile) { return profile.watchHistory; }

    updateWatchProgress(session) {
        session.profile.addToHistory(
            session.content, session.progressSeconds,
            session.content.getDurationSeconds(), session.deviceId,
            session.state === PlayerState.COMPLETED);
    }
}

// ============================================================
// Demo
// ============================================================
function main() {
    console.log('=== Netflix-like Video Streaming Platform Demo (JS) ===\n');

    const catalog = CatalogService.getInstance();

    const movie1 = new Movie('m1', 'The Dark Horizon', 2024,
        [Genre.ACTION, Genre.SCI_FI], Rating.PG13, 142,
        '/posters/dark_horizon.jpg', 'A thrilling sci-fi action adventure');
    const movie2 = new Movie('m2', 'Laugh Factory', 2023,
        [Genre.COMEDY], Rating.PG, 98,
        '/posters/laugh_factory.jpg', 'Side-splitting comedy');
    const movie3 = new Movie('m3', 'Deep Ocean', 2024,
        [Genre.DOCUMENTARY, Genre.DRAMA], Rating.G, 86,
        '/posters/deep_ocean.jpg', 'Explore the mysteries of the ocean');
    const movie4 = new Movie('m4', 'Night Terror', 2023,
        [Genre.HORROR, Genre.THRILLER], Rating.R, 112,
        '/posters/night_terror.jpg', 'A chilling horror experience');
    const movie5 = new Movie('m5', 'Quantum Paradox', 2025,
        [Genre.SCI_FI, Genre.THRILLER], Rating.PG13, 135,
        '/posters/quantum.jpg', 'A mind-bending sci-fi thriller');

    const show1 = new TVShow('s1', 'Digital Empires', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA,
        '/posters/digital_empires.jpg', 'A gripping drama about tech empires');

    const s1s1 = show1.addSeason(1);
    s1s1.addEpisode(new Episode('s1e1', 'The Launch', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 1, 1, 52, 's1'));
    s1s1.addEpisode(new Episode('s1e2', 'The Acquisition', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 2, 1, 48, 's1'));
    s1s1.addEpisode(new Episode('s1e3', 'The Fallout', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 3, 1, 55, 's1'));

    catalog.addContent(movie1);
    catalog.addContent(movie2);
    catalog.addContent(movie3);
    catalog.addContent(movie4);
    catalog.addContent(movie5);
    for (const s of show1.seasons)
        for (const e of s.episodes)
            catalog.addContent(e);
    catalog.addContent(show1);

    const account = new Account('acc1', 'alice@example.com');
    const adultProfile = account.addProfile('Alice', Rating.TV_MA);
    const kidProfile = account.addProfile('Junior', Rating.PG);

    const adaptiveStrategy = new AdaptiveBitrateStreaming(500, 15000);
    const netflix = new NetflixService(adaptiveStrategy);

    console.log('--- Browse: Action Movies ---');
    for (const m of netflix.browseByGenre(Genre.ACTION))
        console.log(`  ${m}`);

    console.log('\n--- Search: "quantum" ---');
    for (const c of netflix.search('quantum'))
        console.log(`  ${c}`);

    console.log('\n--- Alice watches "The Dark Horizon" ---');
    adultProfile.addToHistory(movie1, 1200, movie1.getDurationSeconds(), 'tv', false);
    const session1 = netflix.playContent(adultProfile, 'm1', 'tv');
    if (session1) {
        console.log(`  Session: ${session1.content.title} | State: ${session1.state} | Bitrate: ${session1.currentBitrate} kbps`);
        adaptiveStrategy.adaptBitrate(session1, 3000);
        session1.updateProgress(1800);
        console.log(`  Watched to ${session1.progressSeconds}s`);
        session1.pause();
        console.log(`  Paused. State: ${session1.state}`);
        netflix.updateWatchProgress(session1);
    }

    console.log('\n--- Recommendations for Alice ---');
    for (const r of netflix.getRecommendations(adultProfile, 3))
        console.log(`  -> ${r}`);

    console.log('\n--- Junior tries "Night Terror" (R-rated) ---');
    const failed = netflix.playContent(kidProfile, 'm4', 'tablet');
    if (!failed) console.log('  (Blocked by parental controls)');

    console.log('\n--- My List (Command pattern) ---');
    const cmdQueue = new CommandQueue();
    cmdQueue.addCommand(new AddToMyListCommand(adultProfile, movie2));
    cmdQueue.addCommand(new AddToMyListCommand(adultProfile, movie5));
    cmdQueue.processAll();

    console.log(`\n  ${adultProfile.name}'s My List:`);
    for (const item of adultProfile.myList.getAll())
        console.log(`    - ${item.title}`);

    cmdQueue.undoLast();
    console.log(`\n  After undo, ${adultProfile.name}'s My List:`);
    for (const item of adultProfile.myList.getAll())
        console.log(`    - ${item.title}`);

    console.log('\n--- ContentProxy lazy-load ---');
    const proxy = new ContentProxy('m3');
    console.log(`  Title via proxy: ${proxy.getTitle()}`);

    console.log('\n--- Switch to Download Streaming ---');
    const downloadStrategy = new DownloadStreaming();
    netflix.setStreamingStrategy(downloadStrategy);
    const dlSession = netflix.playContent(adultProfile, 'm2', 'phone');
    if (dlSession) downloadStrategy.downloadForOffline(movie2);

    console.log('\n=== Demo Complete ===');
}

main();
```

### TypeScript

```ts
// ============================================================
// Enums
// ============================================================
enum Genre {
    ACTION = 'Action',
    COMEDY = 'Comedy',
    DRAMA = 'Drama',
    HORROR = 'Horror',
    SCI_FI = 'Sci-Fi',
    DOCUMENTARY = 'Documentary',
    THRILLER = 'Thriller',
}

enum Rating {
    G = 0, PG = 1, PG13 = 2, R = 3, TV_MA = 4,
}

const RatingName: Record<Rating, string> = {
    [Rating.G]: 'G', [Rating.PG]: 'PG', [Rating.PG13]: 'PG-13',
    [Rating.R]: 'R', [Rating.TV_MA]: 'TV-MA',
};

enum PlayerState {
    LOADING = 'LOADING',
    PLAYING = 'PLAYING',
    PAUSED = 'PAUSED',
    BUFFERING = 'BUFFERING',
    COMPLETED = 'COMPLETED',
}

// ============================================================
// Interfaces
// ============================================================
interface WatchHistoryEntry {
    content: Content;
    progressSeconds: number;
    durationSeconds: number;
    watchedAt: Date;
    deviceId: string;
    completed: boolean;
}

interface StreamSessionState {
    state: PlayerState;
    currentBitrate: number;
    progressSeconds: number;
}

// ============================================================
// Content (abstract base)
// ============================================================
abstract class Content {
    constructor(
        readonly id: string,
        readonly title: string,
        readonly year: number,
        readonly genres: Genre[],
        readonly rating: Rating,
        readonly posterUrl: string = '',
        readonly description: string = '',
    ) {}

    abstract getType(): string;
    abstract getDurationSeconds(): number;

    toString(): string {
        return `[${this.getType()}] ${this.title} (${this.year}) | ${RatingName[this.rating]} | ${this.genres.join(', ')}`;
    }
}

// ============================================================
// Movie
// ============================================================
class Movie extends Content {
    constructor(
        id: string, title: string, year: number, genres: Genre[], rating: Rating,
        readonly durationMinutes: number,
        posterUrl: string = '', description: string = '',
    ) {
        super(id, title, year, genres, rating, posterUrl, description);
    }

    getType(): string { return 'Movie'; }
    getDurationSeconds(): number { return this.durationMinutes * 60; }
}

// ============================================================
// Episode
// ============================================================
class Episode extends Content {
    constructor(
        id: string, title: string, year: number, genres: Genre[], rating: Rating,
        readonly episodeNumber: number,
        readonly seasonNumber: number,
        readonly durationMinutes: number,
        readonly showId: string,
        posterUrl: string = '', description: string = '',
    ) {
        super(id, title, year, genres, rating, posterUrl, description);
    }

    getType(): string { return 'Episode'; }
    getDurationSeconds(): number { return this.durationMinutes * 60; }
}

// ============================================================
// Season
// ============================================================
class Season {
    readonly episodes: Episode[] = [];

    constructor(readonly seasonNumber: number) {}

    addEpisode(ep: Episode): void { this.episodes.push(ep); }
}

// ============================================================
// TVShow
// ============================================================
class TVShow extends Content {
    readonly seasons: Season[] = [];

    constructor(
        id: string, title: string, year: number, genres: Genre[], rating: Rating,
        posterUrl: string = '', description: string = '',
    ) {
        super(id, title, year, genres, rating, posterUrl, description);
    }

    getType(): string { return 'TV Show'; }
    getDurationSeconds(): number {
        return this.seasons.reduce((sum, s) =>
            sum + s.episodes.reduce((s2, e) => s2 + e.getDurationSeconds(), 0), 0);
    }

    addSeason(num: number): Season {
        const s = new Season(num);
        this.seasons.push(s);
        return s;
    }

    getEpisode(seasonNum: number, epNum: number): Episode | null {
        for (const s of this.seasons) {
            if (s.seasonNumber === seasonNum) {
                return s.episodes.find(e => e.episodeNumber === epNum) ?? null;
            }
        }
        return null;
    }
}

// ============================================================
// MyList
// ============================================================
class MyList {
    private items: Content[] = [];
    private contentSet = new Set<string>();

    add(content: Content): void {
        if (!this.contentSet.has(content.id)) {
            this.items.push(content);
            this.contentSet.add(content.id);
        }
    }

    remove(contentId: string): void {
        const idx = this.items.findIndex(c => c.id === contentId);
        if (idx !== -1) {
            this.items.splice(idx, 1);
            this.contentSet.delete(contentId);
        }
    }

    contains(contentId: string): boolean { return this.contentSet.has(contentId); }
    getAll(): Content[] { return [...this.items]; }
}

// ============================================================
// Profile
// ============================================================
class Profile {
    readonly watchHistory: WatchHistoryEntry[] = [];
    readonly myList = new MyList();

    constructor(
        readonly id: string,
        readonly name: string,
        readonly maxRating: Rating = Rating.PG13,
    ) {}

    canWatch(content: Content): boolean {
        return content.rating <= this.maxRating;
    }

    addToHistory(
        content: Content, progress: number, duration: number,
        deviceId: string, completed: boolean = false,
    ): void {
        this.watchHistory.push({
            content, progressSeconds: progress, durationSeconds: duration,
            deviceId, completed, watchedAt: new Date(),
        });
    }

    getResumePosition(contentId: string): number | null {
        for (let i = this.watchHistory.length - 1; i >= 0; i--) {
            const entry = this.watchHistory[i];
            if (entry.content.id === contentId && !entry.completed) {
                return entry.progressSeconds;
            }
        }
        return null;
    }
}

// ============================================================
// Account
// ============================================================
class Account {
    readonly profiles: Profile[] = [];

    constructor(
        readonly id: string,
        readonly email: string,
    ) {}

    addProfile(name: string, maxRating: Rating): Profile {
        const profile = new Profile(`${this.id}_${name}`, name, maxRating);
        this.profiles.push(profile);
        return profile;
    }

    getProfile(profileId: string): Profile | null {
        return this.profiles.find(p => p.id === profileId) ?? null;
    }
}

// ============================================================
// StreamSession
// ============================================================
class StreamSession {
    state: PlayerState = PlayerState.LOADING;
    currentBitrate: number;
    progressSeconds: number = 0;
    readonly startTime: Date = new Date();

    constructor(
        readonly profile: Profile,
        readonly content: Content,
        readonly deviceId: string,
        initialBitrate: number = 5000,
    ) {
        this.currentBitrate = initialBitrate;
    }

    pause(): void {
        if (this.state === PlayerState.PLAYING) this.state = PlayerState.PAUSED;
    }

    resume(): void {
        if (this.state === PlayerState.PAUSED) this.state = PlayerState.PLAYING;
    }

    stop(): void { this.state = PlayerState.COMPLETED; }

    updateProgress(seconds: number): void {
        this.progressSeconds = seconds;
        if (this.progressSeconds >= this.content.getDurationSeconds()) {
            this.state = PlayerState.COMPLETED;
        }
    }

    setBitrate(bitrate: number): void { this.currentBitrate = bitrate; }
}

// ============================================================
// StreamingStrategy (interface)
// ============================================================
interface StreamingStrategy {
    stream(content: Content, profile: Profile, deviceId: string): StreamSession;
    getName(): string;
}

// ============================================================
// AdaptiveBitrateStreaming
// ============================================================
class AdaptiveBitrateStreaming implements StreamingStrategy {
    constructor(
        readonly minBitrate: number = 500,
        readonly maxBitrate: number = 15000,
    ) {}

    stream(content: Content, profile: Profile, deviceId: string): StreamSession {
        const session = new StreamSession(profile, content, deviceId, this.maxBitrate);
        const detectedBandwidth = 8000;
        const selectedBitrate = Math.max(this.minBitrate,
            Math.min(detectedBandwidth, this.maxBitrate));
        session.setBitrate(selectedBitrate);
        session.state = PlayerState.PLAYING;
        console.log(`  [AdaptiveBitrate] Starting stream at ${selectedBitrate} kbps (range: ${this.minBitrate}-${this.maxBitrate})`);
        return session;
    }

    adaptBitrate(session: StreamSession, bandwidthKbps: number): void {
        const newBitrate = Math.max(this.minBitrate,
            Math.min(bandwidthKbps, this.maxBitrate));
        session.setBitrate(newBitrate);
        console.log(`  [AdaptiveBitrate] Adapting to ${newBitrate} kbps`);
    }

    getName(): string { return 'Adaptive Bitrate'; }
}

// ============================================================
// DownloadStreaming
// ============================================================
class DownloadStreaming implements StreamingStrategy {
    stream(content: Content, profile: Profile, deviceId: string): StreamSession {
        const session = new StreamSession(profile, content, deviceId, 10000);
        session.state = PlayerState.PLAYING;
        console.log(`  [DownloadStreaming] Playing from local storage: ${content.title}`);
        return session;
    }

    downloadForOffline(content: Content): void {
        console.log(`  [DownloadStreaming] Downloading ${content.title} for offline playback (${Math.floor(content.getDurationSeconds() / 60)} min)`);
    }

    getName(): string { return 'Download'; }
}

// ============================================================
// CatalogService (Singleton)
// ============================================================
class CatalogService {
    private static _instance: CatalogService;
    private contentById = new Map<string, Content>();
    private contentByGenre = new Map<Genre, Content[]>();

    private constructor() {}

    static getInstance(): CatalogService {
        if (!CatalogService._instance) CatalogService._instance = new CatalogService();
        return CatalogService._instance;
    }

    addContent(content: Content): void {
        this.contentById.set(content.id, content);
        for (const g of content.genres) {
            if (!this.contentByGenre.has(g)) this.contentByGenre.set(g, []);
            this.contentByGenre.get(g)!.push(content);
        }
    }

    getContent(id: string): Content | null {
        return this.contentById.get(id) ?? null;
    }

    search(query: string): Content[] {
        const lower = query.toLowerCase();
        return [...this.contentById.values()].filter(c =>
            c.title.toLowerCase().includes(lower));
    }

    getByGenre(genre: Genre): Content[] {
        return this.contentByGenre.get(genre) ?? [];
    }

    getAll(): Content[] { return [...this.contentById.values()]; }
}

// ============================================================
// RecommendationEngine (Singleton)
// ============================================================
class RecommendationEngine {
    private static _instance: RecommendationEngine;
    private profileHistory = new Map<string, Content[]>();

    private constructor() {}

    static getInstance(): RecommendationEngine {
        if (!RecommendationEngine._instance) new RecommendationEngine();
        return RecommendationEngine._instance;
    }

    train(profileId: string, content: Content): void {
        if (!this.profileHistory.has(profileId)) {
            this.profileHistory.set(profileId, []);
        }
        this.profileHistory.get(profileId)!.push(content);
    }

    recommend(profile: Profile, maxResults: number = 5): Content[] {
        const history = this.profileHistory.get(profile.id);
        if (!history || history.length === 0) return this.getTrending(maxResults);

        const seen = new Set(profile.watchHistory.map(e => e.content.id));
        const scored = new Map<string, { content: Content; score: number }>();
        const catalog = CatalogService.getInstance();

        for (const watched of history) {
            for (const candidate of catalog.getAll()) {
                if (seen.has(candidate.id)) continue;
                const overlap = candidate.genres.filter(g =>
                    watched.genres.includes(g)).length;
                if (overlap > 0) {
                    const existing = scored.get(candidate.id);
                    scored.set(candidate.id, {
                        content: candidate,
                        score: (existing?.score ?? 0) + overlap * 10,
                    });
                }
            }
        }

        for (const [pid, hist] of this.profileHistory) {
            if (pid === profile.id) continue;
            for (const watched of hist) {
                if (profile.watchHistory.some(e => e.content.id === watched.id)) {
                    for (const other of hist) {
                        if (!seen.has(other.id)) {
                            const existing = scored.get(other.id);
                            scored.set(other.id, {
                                content: other,
                                score: (existing?.score ?? 0) + 5,
                            });
                        }
                    }
                }
            }
        }

        return [...scored.values()]
            .sort((a, b) => b.score - a.score)
            .slice(0, maxResults)
            .map(s => s.content);
    }

    getTrending(count: number = 5): Content[] {
        const all = CatalogService.getInstance().getAll();
        for (let i = all.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [all[i], all[j]] = [all[j], all[i]];
        }
        return all.slice(0, count);
    }
}

// ============================================================
// Command (interface)
// ============================================================
interface Command {
    execute(): void;
    undo(): void;
    description(): string;
}

// ============================================================
// AddToMyListCommand
// ============================================================
class AddToMyListCommand implements Command {
    constructor(
        private profile: Profile,
        private content: Content,
    ) {}

    execute(): void { this.profile.myList.add(this.content); }
    undo(): void { this.profile.myList.remove(this.content.id); }
    description(): string { return `Add "${this.content.title}" to My List`; }
}

// ============================================================
// CommandQueue
// ============================================================
class CommandQueue {
    private queue: Command[] = [];
    private history: Command[] = [];

    addCommand(cmd: Command): void { this.queue.push(cmd); }

    processAll(): void {
        while (this.queue.length > 0) {
            const cmd = this.queue.shift()!;
            console.log(`  [CommandQueue] Executing: ${cmd.description()}`);
            cmd.execute();
            this.history.push(cmd);
        }
    }

    undoLast(): void {
        const cmd = this.history.pop();
        if (cmd) {
            console.log(`  [CommandQueue] Undoing: ${cmd.description()}`);
            cmd.undo();
        }
    }
}

// ============================================================
// ContentProxy (Proxy pattern)
// ============================================================
class ContentProxy {
    private realContent: Content | null = null;

    constructor(private contentId: string) {}

    getContent(): Content | null {
        if (!this.realContent) {
            console.log(`  [ContentProxy] Lazy-loading metadata for ${this.contentId}`);
            this.realContent = CatalogService.getInstance().getContent(this.contentId);
        }
        return this.realContent;
    }

    getTitle(): string {
        const c = this.getContent();
        return c ? c.title : 'Unknown';
    }
}

// ============================================================
// Observer (interface)
// ============================================================
interface Observer {
    update(message: string): void;
}

// ============================================================
// Subject (publisher)
// ============================================================
class Subject {
    private observers: Observer[] = [];

    addObserver(obs: Observer): void { this.observers.push(obs); }
    notifyObservers(message: string): void {
        for (const o of this.observers) o.update(message);
    }
}

// ============================================================
// ContentPublisher
// ============================================================
class ContentPublisher extends Subject {
    publishNewSeason(showTitle: string, seasonNum: number): void {
        this.notifyObservers(`New season ${seasonNum} of "${showTitle}" is now available!`);
    }
}

// ============================================================
// NetflixService (Facade)
// ============================================================
class NetflixService {
    private catalog = CatalogService.getInstance();
    private recommender = RecommendationEngine.getInstance();

    constructor(private streamingStrategy: StreamingStrategy) {}

    setStreamingStrategy(strategy: StreamingStrategy): void {
        this.streamingStrategy = strategy;
    }

    search(query: string): Content[] { return this.catalog.search(query); }
    browseByGenre(genre: Genre): Content[] { return this.catalog.getByGenre(genre); }

    browseByYear(year: number): Content[] {
        return this.catalog.getAll().filter(c => c.year === year);
    }

    playContent(profile: Profile, contentId: string, deviceId: string = 'web'): StreamSession | null {
        const content = this.catalog.getContent(contentId);
        if (!content) {
            console.log(`  [NetflixService] Content not found: ${contentId}`);
            return null;
        }

        if (!profile.canWatch(content)) {
            console.log(`  [NetflixService] ${profile.name} cannot watch ${content.title} (parental control: max ${RatingName[profile.maxRating]}, content: ${RatingName[content.rating]})`);
            return null;
        }

        const session = this.streamingStrategy.stream(content, profile, deviceId);
        const resumePos = profile.getResumePosition(contentId);
        if (resumePos) {
            session.updateProgress(resumePos);
            console.log(`  [NetflixService] Resuming ${content.title} at ${resumePos}s`);
        }

        this.recommender.train(profile.id, content);
        return session;
    }

    addToMyList(profile: Profile, content: Content): void {
        profile.myList.add(content);
        console.log(`  [NetflixService] Added "${content.title}" to ${profile.name}'s My List`);
    }

    getRecommendations(profile: Profile, count: number = 3): Content[] {
        return this.recommender.recommend(profile, count);
    }

    getWatchHistory(profile: Profile): WatchHistoryEntry[] {
        return profile.watchHistory;
    }

    updateWatchProgress(session: StreamSession): void {
        session.profile.addToHistory(
            session.content, session.progressSeconds,
            session.content.getDurationSeconds(), session.deviceId,
            session.state === PlayerState.COMPLETED);
    }
}

// ============================================================
// Demo
// ============================================================
function main(): void {
    console.log('=== Netflix-like Video Streaming Platform Demo (TS) ===\n');

    const catalog = CatalogService.getInstance();

    const movie1 = new Movie('m1', 'The Dark Horizon', 2024,
        [Genre.ACTION, Genre.SCI_FI], Rating.PG13, 142);
    const movie2 = new Movie('m2', 'Laugh Factory', 2023,
        [Genre.COMEDY], Rating.PG, 98);
    const movie3 = new Movie('m3', 'Deep Ocean', 2024,
        [Genre.DOCUMENTARY, Genre.DRAMA], Rating.G, 86);
    const movie4 = new Movie('m4', 'Night Terror', 2023,
        [Genre.HORROR, Genre.THRILLER], Rating.R, 112);
    const movie5 = new Movie('m5', 'Quantum Paradox', 2025,
        [Genre.SCI_FI, Genre.THRILLER], Rating.PG13, 135);

    const show1 = new TVShow('s1', 'Digital Empires', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA);

    const s1 = show1.addSeason(1);
    s1.addEpisode(new Episode('s1e1', 'The Launch', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 1, 1, 52, 's1'));
    s1.addEpisode(new Episode('s1e2', 'The Acquisition', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 2, 1, 48, 's1'));
    s1.addEpisode(new Episode('s1e3', 'The Fallout', 2022,
        [Genre.DRAMA, Genre.THRILLER], Rating.TV_MA, 3, 1, 55, 's1'));

    for (const c of [movie1, movie2, movie3, movie4, movie5]) catalog.addContent(c);
    for (const s of show1.seasons)
        for (const e of s.episodes) catalog.addContent(e);
    catalog.addContent(show1);

    const account = new Account('acc1', 'alice@example.com');
    const adult = account.addProfile('Alice', Rating.TV_MA);
    const kid = account.addProfile('Junior', Rating.PG);

    const adaptive = new AdaptiveBitrateStreaming(500, 15000);
    const netflix = new NetflixService(adaptive);

    console.log('--- Browse: Action Movies ---');
    for (const m of netflix.browseByGenre(Genre.ACTION)) console.log(`  ${m}`);

    console.log('\n--- Search: "quantum" ---');
    for (const c of netflix.search('quantum')) console.log(`  ${c}`);

    console.log('\n--- Alice watches "The Dark Horizon" ---');
    adult.addToHistory(movie1, 1200, movie1.getDurationSeconds(), 'tv', false);
    const s1s = netflix.playContent(adult, 'm1', 'tv');
    if (s1s) {
        console.log(`  Session: ${s1s.content.title} | State: ${s1s.state} | ${s1s.currentBitrate} kbps`);
        adaptive.adaptBitrate(s1s, 3000);
        s1s.updateProgress(1800);
        s1s.pause();
        netflix.updateWatchProgress(s1s);
    }

    console.log('\n--- Recommendations for Alice ---');
    for (const r of netflix.getRecommendations(adult, 3)) console.log(`  -> ${r}`);

    console.log('\n--- Junior blocked from "Night Terror" ---');
    if (!netflix.playContent(kid, 'm4', 'tablet')) console.log('  (Blocked)');

    console.log('\n--- My List via Command pattern ---');
    const q = new CommandQueue();
    q.addCommand(new AddToMyListCommand(adult, movie2));
    q.addCommand(new AddToMyListCommand(adult, movie5));
    q.processAll();
    q.undoLast();
    console.log(`\n  My List (after undo):`);
    for (const item of adult.myList.getAll()) console.log(`    - ${item.title}`);

    console.log('\n--- Proxy: lazy-load ---');
    console.log(`  Title: ${new ContentProxy('m3').getTitle()}`);

    console.log('\n--- Observer: new season ---');
    const pub = new ContentPublisher();
    pub.addObserver({ update: (msg) => console.log(`  [Notified] ${msg}`) });
    pub.publishNewSeason('Digital Empires', 2);

    console.log('\n--- Switch to Download ---');
    netflix.setStreamingStrategy(new DownloadStreaming());
    const dl = netflix.playContent(adult, 'm2', 'phone');
    console.log('\n=== Demo Complete ===');
}

main();
```

## 7. Sequence Diagram

```mermaid
sequenceDiagram
    participant User as Profile
    participant UI as Netflix UI
    participant Service as NetflixService
    participant Catalog as CatalogService
    participant Strategy as StreamingStrategy
    participant Session as StreamSession
    participant History as WatchHistory
    participant Recs as RecommendationEngine

    Note over User, Recs: Browse and Search
    User->>UI: Browse by Genre
    UI->>Service: browseByGenre(Action)
    Service->>Catalog: getByGenre(Action)
    Catalog-->>Service: [Movie list]
    Service-->>UI: Display content grid
    UI-->>User: Action movies

    User->>UI: Search "quantum"
    UI->>Service: search("quantum")
    Service->>Catalog: search("quantum")
    Catalog-->>Service: [Matching content]
    Service-->>UI: Results
    UI-->>User: Search results

    Note over User, Recs: Playback Flow
    User->>UI: Select content & play
    UI->>Service: playContent(profile, "m1", "tv")
    Service->>Service: check parental controls
    Service->>Catalog: getContent("m1")
    Catalog-->>Service: Movie metadata

    Service->>Strategy: stream(movie, profile, device)
    Strategy->>Strategy: detect bandwidth
    Strategy->>Strategy: select initial bitrate
    Strategy-->>Service: StreamSession (PLAYING)

    Service->>Service: check resume position
    Service->>Session: updateProgress(resumePos)
    Service->>Recs: train(profile.id, movie)
    Service-->>UI: StreamSession

    loop Playback
        User->>UI: Watch content
        UI->>Session: updateProgress(seconds)
        alt Bandwidth changes
            Strategy->>Strategy: adaptBitrate(session, newBandwidth)
            Strategy->>Session: setBitrate(newBitrate)
        end
    end

    User->>UI: Pause
    UI->>Session: pause()
    Session-->>UI: PAUSED

    User->>UI: Stop / Complete
    UI->>Service: updateWatchProgress(session)
    Service->>History: addToHistory(content, progress, duration, device, completed)

    Note over User, Recs: Recommendations
    User->>UI: Get Recommendations
    UI->>Service: getRecommendations(profile)
    Service->>Recs: recommend(profile)
    Recs->>Recs: content-based filtering (genre overlap)
    Recs->>Recs: collaborative filtering (similar profiles)
    Recs-->>Service: [Recommended content]
    Service-->>UI: Recommendations
    UI-->>User: "Because you watched..."

    Note over User, Recs: My List
    User->>UI: Add to My List
    UI->>Service: addToMyList(profile, content)
    Service->>Service: myList.add(content)
    Service-->>UI: Confirmation
    UI-->>User: "Added to My List"
```

## 8. Extensibility

### Adding a New Content Type (Live Events)

Create a new subclass of `Content` and plug it into the catalog. The `NetflixService` facade and `StreamingStrategy` handle it polymorphically:

```cpp
class LiveEvent : public Content {
public:
    std::chrono::system_clock::time_point startTime;
    int estimatedDurationMinutes;

    LiveEvent(/* ... */) : Content(/* ... */) {}

    std::string getType() const override { return "Live Event"; }
    int getDurationSeconds() const override {
        return estimatedDurationMinutes * 60;
    }
};

// Register with catalog
catalog.addContent(std::make_shared<LiveEvent>(...));
```

### Adding a New Streaming Strategy (4K HDR)

Implement the `StreamingStrategy` interface with new capabilities:

```cpp
class HDRStreaming : public StreamingStrategy {
public:
    std::shared_ptr<StreamSession> stream(
        std::shared_ptr<Content> content, std::shared_ptr<Profile> profile,
        const std::string& deviceId) override
    {
        auto session = std::make_shared<StreamSession>(
            profile, content, deviceId, 25000); // 25 Mbps for 4K HDR
        session->state = PlayerState::PLAYING;

        // Negotiate HDR10/Dolby Vision with device
        std::cout << "  [HDRStreaming] 4K HDR stream at 25 Mbps with Dolby Atmos\n";
        return session;
    }

    std::string getName() const override { return "4K HDR"; }
};

// Runtime switch
netflix.setStreamingStrategy(std::make_shared<HDRStreaming>());
```

### Adding a New Recommendation Algorithm

The `RecommendationEngine` singleton can be extended with new methods, and the caller chooses:

```cpp
class RecommendationEngine {
public:
    // Existing methods...

    std::vector<std::shared_ptr<Content>> matrixFactorization(
        const std::shared_ptr<Profile>& profile) const
    {
        // SVD / ALS-based collaborative filtering
        // Requires pre-computed embeddings
        return {};
    }

    std::vector<std::shared_ptr<Content>> trendingInRegion(
        const std::string& regionCode) const
    {
        // Regionally trending content
        return {};
    }

    std::vector<std::shared_ptr<Content>> personalizedFeed(
        const std::shared_ptr<Profile>& profile) const
    {
        // Hybrid: combine content-based + collaborative + trending
        auto cb = contentBased(profile);
        auto cf = matrixFactorization(profile);
        auto tr = trendingInRegion("US");

        // Merge with weights
        std::map<std::string, std::pair<std::shared_ptr<Content>, int>> merged;
        for (auto& c : cb) merged[c->id] = {c, 50};
        for (auto& c : cf) merged[c->id].second += 50;
        for (auto& c : tr) merged[c->id].second += 10;

        std::vector<std::shared_ptr<Content>> result;
        // Sort and return top N
        return result;
    }
};
```

### Adding Interactive Content

Support "choose-your-own-adventure" by extending `StreamSession` with branching logic:

```cpp
class InteractiveContent : public Content {
public:
    std::vector<std::pair<int, std::string>> branches; // timestamp -> choice prompt

    std::string getType() const override { return "Interactive"; }
    int getDurationSeconds() const override { return 0; } // variable
};

class InteractiveStreamSession : public StreamSession {
public:
    std::vector<int> choices;
    std::map<int, int> branchTimestamps; // branchId -> timestamp offset

    void makeChoice(int branchId) {
        choices.push_back(branchId);
        auto it = branchTimestamps.find(branchId);
        if (it != branchTimestamps.end()) {
            updateProgress(it->second);
        }
    }
};
```
