# Proxy

## Analogy

A video player application loads high-definition videos from a remote server. Instantiating and loading every video at application startup would waste bandwidth and memory. A virtual proxy acts as a stand-in for the real video object. When the user clicks "Play," the proxy loads the actual video and delegates to it. Until then, the proxy holds only metadata (title, thumbnail URL). The client treats the proxy and the real video identically through the same interface.

## Intent

Provides a substitute or placeholder for another object to control access to it.

## Structure

- **Subject** — Declares the common interface for RealSubject and Proxy.
- **RealSubject** — The real object that does the actual work.
- **Proxy** — Has a reference to the RealSubject. Controls access to it and may handle lazy loading, caching, access control, logging, etc.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

class Video {
public:
    virtual ~Video() = default;
    virtual void display() = 0;
};

class RealVideo : public Video {
    std::string filename;
public:
    RealVideo(std::string file) : filename(file) {
        loadFromDisk();
    }
    void loadFromDisk() {
        std::cout << "Loading video from disk: " << filename << "\n";
    }
    void display() override {
        std::cout << "Playing video: " << filename << "\n";
    }
};

class ProxyVideo : public Video {
    std::string filename;
    std::unique_ptr<RealVideo> realVideo;
    static std::unordered_map<std::string, std::unique_ptr<RealVideo>> cache;

public:
    ProxyVideo(std::string file) : filename(file) {}

    void display() override {
        // Lazy loading — only load when actually needed
        if (!realVideo) {
            realVideo = std::make_unique<RealVideo>(filename);
        } else {
            std::cout << "Using cached video: " << filename << "\n";
        }
        realVideo->display();
    }
};

int main() {
    auto video = ProxyVideo("movie.mp4");
    std::cout << "--- First play (loads from disk) ---\n";
    video.display();

    std::cout << "--- Second play (uses cache) ---\n";
    video.display();
    return 0;
}
```

## JavaScript

```javascript
class RealVideo {
    constructor(filename) {
        this.filename = filename;
        this.loadFromDisk();
    }
    loadFromDisk() {
        console.log(`Loading video from disk: ${this.filename}`);
    }
    display() {
        console.log(`Playing video: ${this.filename}`);
    }
}

class ProxyVideo {
    constructor(filename) {
        this.filename = filename;
        this.realVideo = null;
    }
    display() {
        if (!this.realVideo) {
            this.realVideo = new RealVideo(this.filename);
        } else {
            console.log(`Using cached video: ${this.filename}`);
        }
        this.realVideo.display();
    }
}

const video = new ProxyVideo('movie.mp4');
console.log('--- First play (loads from disk) ---');
video.display();

console.log('--- Second play (uses cache) ---');
video.display();
```

## TypeScript

```typescript
interface Video {
    display(): void;
}

class RealVideo implements Video {
    constructor(private filename: string) {
        this.loadFromDisk();
    }
    private loadFromDisk(): void {
        console.log(`Loading video from disk: ${this.filename}`);
    }
    display(): void {
        console.log(`Playing video: ${this.filename}`);
    }
}

class ProxyVideo implements Video {
    private realVideo: RealVideo | null = null;

    constructor(private filename: string) {}

    display(): void {
        if (!this.realVideo) {
            this.realVideo = new RealVideo(this.filename);
        } else {
            console.log(`Using cached video: ${this.filename}`);
        }
        this.realVideo.display();
    }
}

const video = new ProxyVideo('movie.mp4');
console.log('--- First play (loads from disk) ---');
video.display();

console.log('--- Second play (uses cache) ---');
video.display();
```
