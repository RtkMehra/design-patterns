# Bulkhead

## Intent

Isolate system resources into separate pools so that a failure or spike in one partition does not consume shared resources and cascade into others.

## Analogy

A ship is divided into watertight compartments called bulkheads. If one compartment floods, the others remain dry and the ship stays afloat. In software, each service or client gets its own thread pool, connection pool, or queue, so a surge in one workload cannot starve another.

## Structure

| Component | Role |
|-----------|------|
| **Bulkhead** | A resource partition with its own isolated pool |
| **BulkheadConfig** | Configuration for a partition (max concurrent calls, queue size) |
| **BulkheadRegistry** | Central registry that manages multiple named bulkheads |
| **WorkerPool** | Bounded set of execution slots for a partition |

```mermaid
classDiagram
    class BulkheadRegistry {
        +get(name) Bulkhead
        +register(name, config) Bulkhead
    }

    class Bulkhead {
        -string name
        -BulkheadConfig config
        -int available
        -Queue pending
        +acquire() bool
        +release() void
        +call(operation) Result
    }

    class BulkheadConfig {
        +int maxConcurrentCalls
        +int maxQueueSize
    }

    class WorkerPool {
        -int activeCount
        -int maxSize
        +execute(task) void
        +active() int
    }

    BulkheadRegistry --> Bulkhead : manages
    Bulkhead --> BulkheadConfig : configured by
    Bulkhead --> WorkerPool : backed by
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <queue>
#include <functional>
#include <mutex>
#include <condition_variable>
#include <thread>
#include <chrono>
#include <stdexcept>

struct BulkheadConfig {
    int maxConcurrentCalls{5};
    int maxQueueSize{10};
};

class Bulkhead {
public:
    Bulkhead(const std::string& name, BulkheadConfig config)
        : name_(name), config_(config), available_(config.maxConcurrentCalls) {}

    template <typename F>
    auto call(F&& operation) -> decltype(operation()) {
        if (!acquire()) {
            throw std::runtime_error(name_ + " bulkhead full — rejecting");
        }
        try {
            auto result = operation();
            release();
            return result;
        } catch (...) {
            release();
            throw;
        }
    }

    bool acquire() {
        std::lock_guard<std::mutex> lock(mutex_);
        if (available_ > 0) {
            available_--;
            return true;
        }
        return false;
    }

    void release() {
        std::lock_guard<std::mutex> lock(mutex_);
        available_++;
    }

    int available() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return available_;
    }

    std::string name() const { return name_; }

private:
    std::string name_;
    BulkheadConfig config_;
    int available_;
    mutable std::mutex mutex_;
};

class BulkheadRegistry {
public:
    std::shared_ptr<Bulkhead> get(const std::string& name) {
        auto it = bulkheads_.find(name);
        if (it != bulkheads_.end()) return it->second;
        throw std::runtime_error("Unknown bulkhead: " + name);
    }

    std::shared_ptr<Bulkhead> registerBulkhead(const std::string& name,
                                                 BulkheadConfig config) {
        auto bulkhead = std::make_shared<Bulkhead>(name, config);
        bulkheads_[name] = bulkhead;
        return bulkhead;
    }

private:
    std::unordered_map<std::string, std::shared_ptr<Bulkhead>> bulkheads_;
};

// Simulated services
void paymentService(int id) {
    std::cout << "  [Payment-" << id << "] processing payment...\n";
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
}

void notificationService(int id) {
    std::cout << "  [Notification-" << id << "] sending email...\n";
    std::this_thread::sleep_for(std::chrono::milliseconds(50));
}

int main() {
    BulkheadRegistry registry;
    auto paymentBulkhead = registry.registerBulkhead("payment", {3, 5});
    auto notificationBulkhead = registry.registerBulkhead("notification", {2, 5});

    // Payment calls
    for (int i = 0; i < 4; ++i) {
        std::thread([&, i] {
            try {
                paymentBulkhead->call([i] { paymentService(i); });
            } catch (const std::exception& e) {
                std::cout << "  [Payment] " << e.what() << "\n";
            }
        }).detach();
    }

    // Notification calls (isolated pool — unaffected by payment load)
    for (int i = 0; i < 4; ++i) {
        std::thread([&, i] {
            try {
                notificationBulkhead->call([i] { notificationService(i); });
            } catch (const std::exception& e) {
                std::cout << "  [Notification] " << e.what() << "\n";
            }
        }).detach();
    }

    std::this_thread::sleep_for(std::chrono::milliseconds(200));

    std::cout << "\nPayment bulkhead available slots: "
              << paymentBulkhead->available() << "\n";
    std::cout << "Notification bulkhead available slots: "
              << notificationBulkhead->available() << "\n";

    return 0;
}
```

---

## JavaScript

```javascript
class BulkheadConfig {
    constructor(maxConcurrentCalls, maxQueueSize) {
        this.maxConcurrentCalls = maxConcurrentCalls;
        this.maxQueueSize = maxQueueSize;
    }
}

class Bulkhead {
    constructor(name, config) {
        this.name = name;
        this.config = config;
        this.available = config.maxConcurrentCalls;
        this.queue = [];
        this.pending = new Map();
    }

    async call(operation) {
        if (this.available <= 0) {
            if (this.queue.length >= this.config.maxQueueSize) {
                throw new Error(`${this.name} bulkhead full — rejecting`);
            }
            await new Promise(resolve => this.queue.push(resolve));
        }

        this.available--;
        try {
            const result = await operation();
            return result;
        } finally {
            this.available++;
            if (this.queue.length > 0) {
                const next = this.queue.shift();
                next();
            }
        }
    }
}

class BulkheadRegistry {
    constructor() {
        this.bulkheads = new Map();
    }
    register(name, config) {
        const bh = new Bulkhead(name, config);
        this.bulkheads.set(name, bh);
        return bh;
    }
    get(name) {
        return this.bulkheads.get(name);
    }
}

// Usage
const registry = new BulkheadRegistry();
const paymentBh = registry.register('payment', new BulkheadConfig(3, 5));
const notificationBh = registry.register('notification', new BulkheadConfig(2, 5));

function delay(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function run() {
    const tasks = [];

    for (let i = 0; i < 4; i++) {
        tasks.push(
            paymentBh.call(async () => {
                console.log(`[Payment-${i}] processing...`);
                await delay(50);
            }).catch(e => console.log(`[Payment] ${e.message}`))
        );
    }

    for (let i = 0; i < 4; i++) {
        tasks.push(
            notificationBh.call(async () => {
                console.log(`[Notification-${i}] sending email...`);
                await delay(50);
            }).catch(e => console.log(`[Notification] ${e.message}`))
        );
    }

    await Promise.all(tasks);
}

run();
```

---

## TypeScript

```typescript
interface BulkheadConfig {
    maxConcurrentCalls: number;
    maxQueueSize: number;
}

class Bulkhead {
    private available: number;
    private queue: Array<() => void> = [];

    constructor(
        private name: string,
        private config: BulkheadConfig,
    ) {
        this.available = config.maxConcurrentCalls;
    }

    async call<T>(operation: () => Promise<T>): Promise<T> {
        if (this.available <= 0) {
            if (this.queue.length >= this.config.maxQueueSize) {
                throw new Error(`${this.name} bulkhead full — rejecting`);
            }
            await new Promise<void>(resolve => this.queue.push(resolve));
        }

        this.available--;
        try {
            return await operation();
        } finally {
            this.available++;
            const next = this.queue.shift();
            if (next) next();
        }
    }
}

class BulkheadRegistry {
    private bulkheads = new Map<string, Bulkhead>();

    register(name: string, config: BulkheadConfig): Bulkhead {
        const bh = new Bulkhead(name, config);
        this.bulkheads.set(name, bh);
        return bh;
    }

    get(name: string): Bulkhead | undefined {
        return this.bulkheads.get(name);
    }
}

// Usage
const registry = new BulkheadRegistry();
const paymentBh = registry.register('payment', { maxConcurrentCalls: 3, maxQueueSize: 5 });
const notificationBh = registry.register('notification', { maxConcurrentCalls: 2, maxQueueSize: 5 });

function delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function main(): Promise<void> {
    const tasks: Promise<void>[] = [];

    for (let i = 0; i < 4; i++) {
        tasks.push(
            paymentBh.call(async () => {
                console.log(`[Payment-${i}] processing...`);
                await delay(50);
            }).catch(e => console.log(`[Payment] ${(e as Error).message}`))
        );
    }

    for (let i = 0; i < 4; i++) {
        tasks.push(
            notificationBh.call(async () => {
                console.log(`[Notification-${i}] sending email...`);
                await delay(50);
            }).catch(e => console.log(`[Notification] ${(e as Error).message}`))
        );
    }

    await Promise.all(tasks);
}

main();
```
