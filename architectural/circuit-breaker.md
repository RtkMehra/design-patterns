# Circuit Breaker

## Intent

Detect when a remote service is unhealthy and stop making calls to it until it recovers, preventing cascading failures and allowing the service time to heal.

## Analogy

An electrical circuit breaker monitors current flow. When it detects a fault (overload, short circuit), it trips to the open state, stopping all current. After a cooldown period, it transitions to half-open, allowing a limited test. If the test succeeds, the breaker resets to closed; if it fails, it trips again.

## Structure

| Component | Role |
|-----------|------|
| **CircuitBreaker** | State machine that intercepts calls to a remote service |
| **Closed** | Normal operation — calls pass through; failures are counted |
| **Open** | Failing — calls fail immediately without reaching the service |
| **HalfOpen** | Probing — a limited number of test calls are allowed to check recovery |
| **FailureThreshold** | Number of consecutive failures before opening the circuit |
| **SuccessThreshold** | Number of consecutive successes in half-open to transition back to closed |
| **Timeout** | Duration the circuit stays open before transitioning to half-open |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : failure count > threshold
    Open --> HalfOpen : timeout expires
    HalfOpen --> Closed : success count > threshold
    HalfOpen --> Open : test call fails
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <chrono>
#include <thread>
#include <stdexcept>

enum class CircuitState { CLOSED, OPEN, HALF_OPEN };

std::string stateName(CircuitState s) {
    switch (s) {
        case CircuitState::CLOSED: return "CLOSED";
        case CircuitState::OPEN: return "OPEN";
        case CircuitState::HALF_OPEN: return "HALF_OPEN";
    }
    return "UNKNOWN";
}

class CircuitBreaker {
public:
    CircuitBreaker(int failureThreshold, int successThreshold,
                   std::chrono::milliseconds timeout)
        : failureThreshold_(failureThreshold)
        , successThreshold_(successThreshold)
        , timeout_(timeout)
        , state_(CircuitState::CLOSED)
        , failureCount_(0)
        , successCount_(0) {}

    CircuitState state() const { return state_; }

    template <typename F>
    auto call(F&& operation) -> decltype(operation()) {
        if (state_ == CircuitState::OPEN) {
            auto now = std::chrono::steady_clock::now();
            if (now - lastFailureTime_ >= timeout_) {
                std::cout << "[CB] timeout elapsed -> HALF_OPEN\n";
                state_ = CircuitState::HALF_OPEN;
                successCount_ = 0;
            } else {
                throw std::runtime_error("Circuit is OPEN — fast fail");
            }
        }

        try {
            auto result = operation();
            onSuccess();
            return result;
        } catch (...) {
            onFailure();
            throw;
        }
    }

private:
    void onSuccess() {
        if (state_ == CircuitState::HALF_OPEN) {
            successCount_++;
            if (successCount_ >= successThreshold_) {
                std::cout << "[CB] recovery confirmed -> CLOSED\n";
                state_ = CircuitState::CLOSED;
                failureCount_ = 0;
            }
        }
        if (state_ == CircuitState::CLOSED) {
            failureCount_ = 0; // reset on success
        }
    }

    void onFailure() {
        lastFailureTime_ = std::chrono::steady_clock::now();
        if (state_ == CircuitState::HALF_OPEN) {
            std::cout << "[CB] probe failed -> OPEN\n";
            state_ = CircuitState::OPEN;
            return;
        }
        failureCount_++;
        std::cout << "[CB] failure " << failureCount_
                  << "/" << failureThreshold_ << "\n";
        if (failureCount_ >= failureThreshold_) {
            std::cout << "[CB] threshold reached -> OPEN\n";
            state_ = CircuitState::OPEN;
        }
    }

    int failureThreshold_;
    int successThreshold_;
    std::chrono::milliseconds timeout_;
    CircuitState state_;
    int failureCount_;
    int successCount_;
    std::chrono::steady_clock::time_point lastFailureTime_;
};

// Simulated remote service
class RemoteService {
public:
    bool call(int n) {
        if (n % 3 == 0) throw std::runtime_error("Service error");
        std::cout << "  [Service] success\n";
        return true;
    }
};

int main() {
    CircuitBreaker cb(3, 2, std::chrono::milliseconds(100));
    RemoteService service;

    for (int i = 0; i < 12; ++i) {
        std::cout << "Call " << i << " (state=" << stateName(cb.state()) << "): ";
        try {
            cb.call([&] { return service.call(i); });
        } catch (const std::exception& e) {
            std::cout << "  Caught: " << e.what() << "\n";
        }
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
    }

    return 0;
}
```

---

## JavaScript

```javascript
const CircuitState = { CLOSED: 'CLOSED', OPEN: 'OPEN', HALF_OPEN: 'HALF_OPEN' };

class CircuitBreaker {
    constructor(failureThreshold, successThreshold, timeoutMs) {
        this.failureThreshold = failureThreshold;
        this.successThreshold = successThreshold;
        this.timeoutMs = timeoutMs;
        this.state = CircuitState.CLOSED;
        this.failureCount = 0;
        this.successCount = 0;
        this.lastFailureTime = 0;
    }

    async call(operation) {
        if (this.state === CircuitState.OPEN) {
            const now = Date.now();
            if (now - this.lastFailureTime >= this.timeoutMs) {
                console.log('[CB] timeout elapsed -> HALF_OPEN');
                this.state = CircuitState.HALF_OPEN;
                this.successCount = 0;
            } else {
                throw new Error('Circuit is OPEN — fast fail');
            }
        }

        try {
            const result = await operation();
            this._onSuccess();
            return result;
        } catch (err) {
            this._onFailure();
            throw err;
        }
    }

    _onSuccess() {
        if (this.state === CircuitState.HALF_OPEN) {
            this.successCount++;
            if (this.successCount >= this.successThreshold) {
                console.log('[CB] recovery confirmed -> CLOSED');
                this.state = CircuitState.CLOSED;
                this.failureCount = 0;
            }
        }
        if (this.state === CircuitState.CLOSED) {
            this.failureCount = 0;
        }
    }

    _onFailure() {
        this.lastFailureTime = Date.now();
        if (this.state === CircuitState.HALF_OPEN) {
            console.log('[CB] probe failed -> OPEN');
            this.state = CircuitState.OPEN;
            return;
        }
        this.failureCount++;
        console.log(`[CB] failure ${this.failureCount}/${this.failureThreshold}`);
        if (this.failureCount >= this.failureThreshold) {
            console.log('[CB] threshold reached -> OPEN');
            this.state = CircuitState.OPEN;
        }
    }
}

// Usage
const cb = new CircuitBreaker(3, 2, 100);
let callCount = 0;

async function run() {
    for (let i = 0; i < 12; i++) {
        console.log(`Call ${i} (state=${cb.state}): `);
        try {
            await cb.call(async () => {
                if (i % 3 === 0) throw new Error('Service error');
                console.log('  [Service] success');
            });
        } catch (e) {
            console.log(`  Caught: ${e.message}`);
        }
        await new Promise(r => setTimeout(r, 50));
    }
}
run();
```

---

## TypeScript

```typescript
enum CircuitState { CLOSED = 'CLOSED', OPEN = 'OPEN', HALF_OPEN = 'HALF_OPEN' }

class CircuitBreaker {
    private state: CircuitState = CircuitState.CLOSED;
    private failureCount = 0;
    private successCount = 0;
    private lastFailureTime = 0;

    constructor(
        private failureThreshold: number,
        private successThreshold: number,
        private timeoutMs: number,
    ) {}

    getState(): CircuitState { return this.state; }

    async call<T>(operation: () => Promise<T>): Promise<T> {
        if (this.state === CircuitState.OPEN) {
            const now = Date.now();
            if (now - this.lastFailureTime >= this.timeoutMs) {
                console.log('[CB] timeout elapsed -> HALF_OPEN');
                this.state = CircuitState.HALF_OPEN;
                this.successCount = 0;
            } else {
                throw new Error('Circuit is OPEN — fast fail');
            }
        }

        try {
            const result = await operation();
            this.onSuccess();
            return result;
        } catch (err) {
            this.onFailure();
            throw err;
        }
    }

    private onSuccess(): void {
        if (this.state === CircuitState.HALF_OPEN) {
            this.successCount++;
            if (this.successCount >= this.successThreshold) {
                console.log('[CB] recovery confirmed -> CLOSED');
                this.state = CircuitState.CLOSED;
                this.failureCount = 0;
            }
        }
        if (this.state === CircuitState.CLOSED) {
            this.failureCount = 0;
        }
    }

    private onFailure(): void {
        this.lastFailureTime = Date.now();
        if (this.state === CircuitState.HALF_OPEN) {
            console.log('[CB] probe failed -> OPEN');
            this.state = CircuitState.OPEN;
            return;
        }
        this.failureCount++;
        console.log(`[CB] failure ${this.failureCount}/${this.failureThreshold}`);
        if (this.failureCount >= this.failureThreshold) {
            console.log('[CB] threshold reached -> OPEN');
            this.state = CircuitState.OPEN;
        }
    }
}

// Usage
const cb = new CircuitBreaker(3, 2, 100);

async function run(): Promise<void> {
    for (let i = 0; i < 12; i++) {
        console.log(`Call ${i} (state=${cb.getState()}):`);
        try {
            await cb.call(async () => {
                if (i % 3 === 0) throw new Error('Service error');
                console.log('  [Service] success');
            });
        } catch (e) {
            console.log(`  Caught: ${(e as Error).message}`);
        }
        await new Promise(r => setTimeout(r, 50));
    }
}
run();
```
