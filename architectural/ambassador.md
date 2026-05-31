# Ambassador

## Intent

Offload cross-cutting client-side concerns (retries, circuit breaking, authentication, logging, metrics, request tracing) to a co-located proxy ambassador so the client code remains clean and focused on business logic.

## Analogy

A diplomatic ambassador represents their home country's interests abroad — handling negotiation, protocol, communication, and crisis management so the home government does not need to deal with foreign bureaucracy directly. In software, the ambassador sits between the client and the remote service, handling all communication complexity.

## Structure

| Component | Role |
|-----------|------|
| **Client** | Business logic that needs to call a remote service |
| **Ambassador** | Proxy that wraps the remote service client, adding cross-cutting concerns |
| **RemoteService** | The actual service being called (out of process, possibly unreliable) |
| **RetryPolicy** | Configuration for retry attempts, backoff, and timeout |
| **MetricsCollector** | Records call latencies, success rates, and error counts |

```mermaid
classDiagram
    class Client {
        +doWork() void
    }

    class Ambassador {
        -RetryPolicy retryPolicy
        -CircuitBreaker circuitBreaker
        -MetricsCollector metrics
        -AuthProvider auth
        +callEndpoint(request) Response
    }

    class RemoteService {
        +handle(request) Response
    }

    class RetryPolicy {
        +int maxRetries
        +int backoffMs
        +shouldRetry(error) bool
    }

    class MetricsCollector {
        +recordLatency(ms) void
        +recordError() void
        +recordSuccess() void
    }

    class CircuitBreaker {
        +call(operation) Result
    }

    Client --> Ambassador : uses
    Ambassador --> RemoteService : delegates to
    Ambassador --> RetryPolicy : checks
    Ambassador --> MetricsCollector : records
    Ambassador --> CircuitBreaker : wraps
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <chrono>
#include <thread>
#include <random>
#include <stdexcept>

// Remote service (unreliable, out-of-process)
class RemoteService {
public:
    std::string handle(const std::string& request) {
        static std::mt19937 rng(std::random_device{}());
        std::uniform_int_distribution<int> dist(0, 3);
        if (dist(rng) == 0) {
            throw std::runtime_error("Service unavailable");
        }
        return "Response to: " + request;
    }
};

// Cross-cutting concerns
class RetryPolicy {
public:
    RetryPolicy(int maxRetries, int backoffMs)
        : maxRetries_(maxRetries), backoffMs_(backoffMs) {}

    int maxRetries() const { return maxRetries_; }
    int backoffMs() const { return backoffMs_; }

    bool shouldRetry(int attempt, const std::exception&) const {
        return attempt < maxRetries_;
    }

    void wait(int attempt) const {
        std::this_thread::sleep_for(std::chrono::milliseconds(backoffMs_ * (attempt + 1)));
    }

private:
    int maxRetries_;
    int backoffMs_;
};

class MetricsCollector {
public:
    void recordLatency(long long ms) {
        totalLatency_ += ms;
        callCount_++;
    }

    void recordError() {
        errorCount_++;
    }

    void recordSuccess() {
        successCount_++;
    }

    void report() const {
        std::cout << "[Metrics] calls=" << callCount_
                  << " success=" << successCount_
                  << " errors=" << errorCount_
                  << " avgLatency=" << (callCount_ ? totalLatency_ / callCount_ : 0) << "ms\n";
    }

private:
    long long totalLatency_{0};
    int callCount_{0};
    int errorCount_{0};
    int successCount_{0};
};

// Ambassador — handles cross-cutting concerns for the client
class Ambassador {
public:
    Ambassador(std::shared_ptr<RemoteService> service,
               std::shared_ptr<RetryPolicy> retryPolicy,
               std::shared_ptr<MetricsCollector> metrics)
        : service_(service)
        , retryPolicy_(retryPolicy)
        , metrics_(metrics) {}

    std::string callEndpoint(const std::string& request) {
        auto start = std::chrono::steady_clock::now();
        int attempt = 0;

        while (true) {
            try {
                auto result = service_->handle(request);
                auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
                    std::chrono::steady_clock::now() - start).count();
                metrics_->recordLatency(elapsed);
                metrics_->recordSuccess();
                std::cout << "[Ambassador] Success on attempt " << (attempt + 1) << "\n";
                return result;
            } catch (const std::exception& e) {
                if (retryPolicy_->shouldRetry(attempt, e)) {
                    attempt++;
                    std::cout << "[Ambassador] Attempt " << attempt
                              << " failed: " << e.what() << " (retrying...)\n";
                    retryPolicy_->wait(attempt);
                } else {
                    metrics_->recordError();
                    throw std::runtime_error("All retries exhausted");
                }
            }
        }
    }

private:
    std::shared_ptr<RemoteService> service_;
    std::shared_ptr<RetryPolicy> retryPolicy_;
    std::shared_ptr<MetricsCollector> metrics_;
};

// Client — clean business logic, unaware of cross-cutting concerns
class Client {
public:
    explicit Client(std::shared_ptr<Ambassador> ambassador)
        : ambassador_(ambassador) {}

    void doWork() {
        std::cout << "[Client] Sending request...\n";
        auto response = ambassador_->callEndpoint("GET /data");
        std::cout << "[Client] Received: " << response << "\n";
    }

private:
    std::shared_ptr<Ambassador> ambassador_;
};

int main() {
    auto service = std::make_shared<RemoteService>();
    auto retry = std::make_shared<RetryPolicy>(3, 50);
    auto metrics = std::make_shared<MetricsCollector>();

    auto ambassador = std::make_shared<Ambassador>(service, retry, metrics);
    auto client = std::make_shared<Client>(ambassador);

    client->doWork();
    metrics->report();

    return 0;
}
```

---

## JavaScript

```javascript
// Remote service (unreliable)
class RemoteService {
    handle(request) {
        if (Math.random() < 0.25) {
            throw new Error('Service unavailable');
        }
        return `Response to: ${request}`;
    }
}

// Cross-cutting concerns
class RetryPolicy {
    constructor(maxRetries, backoffMs) {
        this.maxRetries = maxRetries;
        this.backoffMs = backoffMs;
    }
    shouldRetry(attempt) {
        return attempt < this.maxRetries;
    }
    wait(attempt) {
        return new Promise(resolve =>
            setTimeout(resolve, this.backoffMs * (attempt + 1))
        );
    }
}

class MetricsCollector {
    constructor() {
        this.totalLatency = 0;
        this.callCount = 0;
        this.errorCount = 0;
        this.successCount = 0;
    }
    recordLatency(ms) {
        this.totalLatency += ms;
        this.callCount++;
    }
    recordError() { this.errorCount++; }
    recordSuccess() { this.successCount++; }
    report() {
        console.log(
            `[Metrics] calls=${this.callCount} success=${this.successCount} ` +
            `errors=${this.errorCount} avgLatency=${this.callCount ? Math.round(this.totalLatency / this.callCount) : 0}ms`
        );
    }
}

// Ambassador
class Ambassador {
    constructor(service, retryPolicy, metrics) {
        this.service = service;
        this.retryPolicy = retryPolicy;
        this.metrics = metrics;
    }
    async callEndpoint(request) {
        const start = Date.now();
        let attempt = 0;

        while (true) {
            try {
                const result = this.service.handle(request);
                const elapsed = Date.now() - start;
                this.metrics.recordLatency(elapsed);
                this.metrics.recordSuccess();
                console.log(`[Ambassador] Success on attempt ${attempt + 1}`);
                return result;
            } catch (err) {
                if (this.retryPolicy.shouldRetry(attempt)) {
                    attempt++;
                    console.log(`[Ambassador] Attempt ${attempt} failed (retrying...)`);
                    await this.retryPolicy.wait(attempt);
                } else {
                    this.metrics.recordError();
                    throw new Error('All retries exhausted');
                }
            }
        }
    }
}

// Client — clean business logic
class Client {
    constructor(ambassador) {
        this.ambassador = ambassador;
    }
    async doWork() {
        console.log('[Client] Sending request...');
        try {
            const response = await this.ambassador.callEndpoint('GET /data');
            console.log(`[Client] Received: ${response}`);
        } catch (e) {
            console.log(`[Client] Failed: ${e.message}`);
        }
    }
}

// Usage
const service = new RemoteService();
const retry = new RetryPolicy(3, 50);
const metrics = new MetricsCollector();

const ambassador = new Ambassador(service, retry, metrics);
const client = new Client(ambassador);

client.doWork().then(() => metrics.report());
```

---

## TypeScript

```typescript
// Remote service (unreliable)
class RemoteService {
    handle(request: string): string {
        if (Math.random() < 0.25) {
            throw new Error('Service unavailable');
        }
        return `Response to: ${request}`;
    }
}

// Cross-cutting concerns
class RetryPolicy {
    constructor(
        private maxRetries: number,
        private backoffMs: number,
    ) {}
    shouldRetry(attempt: number): boolean {
        return attempt < this.maxRetries;
    }
    wait(attempt: number): Promise<void> {
        return new Promise(resolve =>
            setTimeout(resolve, this.backoffMs * (attempt + 1))
        );
    }
}

class MetricsCollector {
    private totalLatency = 0;
    private callCount = 0;
    private errorCount = 0;
    private successCount = 0;

    recordLatency(ms: number): void {
        this.totalLatency += ms;
        this.callCount++;
    }
    recordError(): void { this.errorCount++; }
    recordSuccess(): void { this.successCount++; }
    report(): void {
        console.log(
            `[Metrics] calls=${this.callCount} success=${this.successCount} ` +
            `errors=${this.errorCount} avgLatency=${this.callCount ? Math.round(this.totalLatency / this.callCount) : 0}ms`
        );
    }
}

// Ambassador
class Ambassador {
    constructor(
        private service: RemoteService,
        private retryPolicy: RetryPolicy,
        private metrics: MetricsCollector,
    ) {}

    async callEndpoint(request: string): Promise<string> {
        const start = Date.now();
        let attempt = 0;

        while (true) {
            try {
                const result = this.service.handle(request);
                const elapsed = Date.now() - start;
                this.metrics.recordLatency(elapsed);
                this.metrics.recordSuccess();
                console.log(`[Ambassador] Success on attempt ${attempt + 1}`);
                return result;
            } catch (err) {
                if (this.retryPolicy.shouldRetry(attempt)) {
                    attempt++;
                    console.log(`[Ambassador] Attempt ${attempt} failed (retrying...)`);
                    await this.retryPolicy.wait(attempt);
                } else {
                    this.metrics.recordError();
                    throw new Error('All retries exhausted');
                }
            }
        }
    }
}

// Client — clean business logic
class Client {
    constructor(private ambassador: Ambassador) {}
    async doWork(): Promise<void> {
        console.log('[Client] Sending request...');
        try {
            const response = await this.ambassador.callEndpoint('GET /data');
            console.log(`[Client] Received: ${response}`);
        } catch (e) {
            console.log(`[Client] Failed: ${(e as Error).message}`);
        }
    }
}

// Usage
const service = new RemoteService();
const retry = new RetryPolicy(3, 50);
const metrics = new MetricsCollector();

const ambassador = new Ambassador(service, retry, metrics);
const client = new Client(ambassador);

client.doWork().then(() => metrics.report());
```
