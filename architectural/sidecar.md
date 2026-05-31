# Sidecar

## Intent

Extend and enhance a primary application without modifying its code by attaching a co-located helper process that handles cross-cutting concerns such as logging, configuration, service discovery, or monitoring.

## Analogy

A motorcycle sidecar — the motorcycle (main application) drives while the sidecar (helper) carries additional cargo or a passenger without altering the motorcycle's structure. The two share the same chassis but operate independently.

## Structure

| Component | Role |
|-----------|------|
| **MainApplication** | The primary service — unaware of the sidecar's existence |
| **Sidecar** | A co-located helper process that provides supporting services |
| **SidecarProxy** | A local proxy that intercepts calls to add sidecar capabilities |
| **ConfigWatcher** | Monitors configuration changes and notifies the main app |
| **LogCollector** | Gathers and forwards logs from the main application |

```mermaid
classDiagram
    class MainApplication {
        -int port
        +handleRequest(req) Response
        +start() void
    }

    class Sidecar {
        -ConfigWatcher configWatcher
        -LogCollector logCollector
        -HealthProbe healthProbe
        +start() void
        +reloadConfig() void
        +collectLogs() void
    }

    class SidecarProxy {
        -MainApplication app
        -Sidecar sidecar
        +handleRequest(req) Response
    }

    class ConfigWatcher {
        -string configPath
        +watch(callback) void
        +getConfig() Config
    }

    class LogCollector {
        +collect(source) LogEntry
        +forward(destination) void
    }

    Sidecar --> ConfigWatcher : manages
    Sidecar --> LogCollector : manages
    SidecarProxy --> MainApplication : proxies
    SidecarProxy --> Sidecar : delegates to
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <functional>
#include <thread>
#include <chrono>
#include <fstream>
#include <sstream>

// Main application — does not know about the sidecar
class MainApplication {
public:
    explicit MainApplication(int port) : port_(port) {}

    void handleRequest(const std::string& request) {
        std::cout << "[App:" << port_ << "] Handling: " << request << "\n";
    }

    void start() {
        std::cout << "[App:" << port_ << "] Started.\n";
    }

    int port() const { return port_; }

private:
    int port_;
};

// Sidecar components
class ConfigWatcher {
public:
    using Callback = std::function<void(const std::string&)>;

    void watch(Callback callback) {
        std::cout << "[Sidecar:Config] Watching config changes...\n";
        callback_ = callback;
    }

    void simulateChange(const std::string& newConfig) {
        if (callback_) callback_(newConfig);
    }

private:
    Callback callback_;
};

class LogCollector {
public:
    void collect(const std::string& source, const std::string& message) {
        logs_.push_back("[" + source + "] " + message);
    }

    void flush() {
        for (auto& log : logs_) {
            std::cout << "[Sidecar:Log] " << log << "\n";
        }
        logs_.clear();
    }

private:
    std::vector<std::string> logs_;
};

class HealthProbe {
public:
    bool isHealthy() {
        return true;
    }
};

// Sidecar — operates alongside the main application
class Sidecar {
public:
    Sidecar(std::shared_ptr<MainApplication> app,
            std::shared_ptr<ConfigWatcher> configWatcher,
            std::shared_ptr<LogCollector> logCollector,
            std::shared_ptr<HealthProbe> healthProbe)
        : app_(app)
        , configWatcher_(configWatcher)
        , logCollector_(logCollector)
        , healthProbe_(healthProbe) {}

    void start() {
        configWatcher_->watch([this](const std::string& cfg) {
            std::cout << "[Sidecar] Config updated: " << cfg << "\n";
        });

        std::cout << "[Sidecar] Started alongside app on port "
                  << app_->port() << ".\n";
    }

    void logFromApp(const std::string& message) {
        logCollector_->collect("App:" + std::to_string(app_->port()), message);
        logCollector_->flush();
    }

    bool healthCheck() {
        return healthProbe_->isHealthy();
    }

private:
    std::shared_ptr<MainApplication> app_;
    std::shared_ptr<ConfigWatcher> configWatcher_;
    std::shared_ptr<LogCollector> logCollector_;
    std::shared_ptr<HealthProbe> healthProbe_;
};

int main() {
    auto app = std::make_shared<MainApplication>(8080);
    auto config = std::make_shared<ConfigWatcher>();
    auto logger = std::make_shared<LogCollector>();
    auto health = std::make_shared<HealthProbe>();

    auto sidecar = std::make_shared<Sidecar>(app, config, logger, health);

    app->start();
    sidecar->start();

    app->handleRequest("GET /users");
    sidecar->logFromApp("Request completed in 42ms");

    config->simulateChange("log_level=debug");

    return 0;
}
```

---

## JavaScript

```javascript
// Main application
class MainApplication {
    constructor(port) {
        this.port = port;
    }
    handleRequest(request) {
        console.log(`[App:${this.port}] Handling: ${request}`);
    }
    start() {
        console.log(`[App:${this.port}] Started.`);
    }
}

// Sidecar components
class ConfigWatcher {
    watch(callback) {
        console.log('[Sidecar:Config] Watching config changes...');
        this.callback = callback;
    }
    simulateChange(newConfig) {
        if (this.callback) this.callback(newConfig);
    }
}

class LogCollector {
    constructor() {
        this.logs = [];
    }
    collect(source, message) {
        this.logs.push(`[${source}] ${message}`);
    }
    flush() {
        for (const log of this.logs) {
            console.log(`[Sidecar:Log] ${log}`);
        }
        this.logs = [];
    }
}

class HealthProbe {
    isHealthy() {
        return true;
    }
}

// Sidecar
class Sidecar {
    constructor(app, configWatcher, logCollector, healthProbe) {
        this.app = app;
        this.configWatcher = configWatcher;
        this.logCollector = logCollector;
        this.healthProbe = healthProbe;
    }
    start() {
        this.configWatcher.watch(cfg => {
            console.log(`[Sidecar] Config updated: ${cfg}`);
        });
        console.log(`[Sidecar] Started alongside app on port ${this.app.port}.`);
    }
    logFromApp(message) {
        this.logCollector.collect(`App:${this.app.port}`, message);
        this.logCollector.flush();
    }
    healthCheck() {
        return this.healthProbe.isHealthy();
    }
}

// Usage
const app = new MainApplication(8080);
const config = new ConfigWatcher();
const logger = new LogCollector();
const health = new HealthProbe();

const sidecar = new Sidecar(app, config, logger, health);

app.start();
sidecar.start();

app.handleRequest('GET /users');
sidecar.logFromApp('Request completed in 42ms');

config.simulateChange('log_level=debug');
```

---

## TypeScript

```typescript
// Main application
class MainApplication {
    constructor(private port: number) {}
    handleRequest(request: string): void {
        console.log(`[App:${this.port}] Handling: ${request}`);
    }
    start(): void {
        console.log(`[App:${this.port}] Started.`);
    }
    getPort(): number { return this.port; }
}

// Sidecar components
type ConfigCallback = (config: string) => void;

class ConfigWatcher {
    private callback: ConfigCallback | null = null;
    watch(callback: ConfigCallback): void {
        console.log('[Sidecar:Config] Watching config changes...');
        this.callback = callback;
    }
    simulateChange(newConfig: string): void {
        if (this.callback) this.callback(newConfig);
    }
}

class LogCollector {
    private logs: string[] = [];
    collect(source: string, message: string): void {
        this.logs.push(`[${source}] ${message}`);
    }
    flush(): void {
        for (const log of this.logs) {
            console.log(`[Sidecar:Log] ${log}`);
        }
        this.logs = [];
    }
}

class HealthProbe {
    isHealthy(): boolean {
        return true;
    }
}

// Sidecar
class Sidecar {
    constructor(
        private app: MainApplication,
        private configWatcher: ConfigWatcher,
        private logCollector: LogCollector,
        private healthProbe: HealthProbe,
    ) {}

    start(): void {
        this.configWatcher.watch(cfg => {
            console.log(`[Sidecar] Config updated: ${cfg}`);
        });
        console.log(`[Sidecar] Started alongside app on port ${this.app.getPort()}.`);
    }

    logFromApp(message: string): void {
        this.logCollector.collect(`App:${this.app.getPort()}`, message);
        this.logCollector.flush();
    }

    healthCheck(): boolean {
        return this.healthProbe.isHealthy();
    }
}

// Usage
const app = new MainApplication(8080);
const config = new ConfigWatcher();
const logger = new LogCollector();
const health = new HealthProbe();

const sidecar = new Sidecar(app, config, logger, health);

app.start();
sidecar.start();

app.handleRequest('GET /users');
sidecar.logFromApp('Request completed in 42ms');

config.simulateChange('log_level=debug');
```
