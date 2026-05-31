# Chain of Responsibility

## Analogy

A customer support system routes incoming tickets through a chain of handlers: Level 1 Support attempts resolution; if the issue is beyond their scope, they escalate to Level 2; and so forth up to Engineering. Each handler decides whether to process the request or pass it along. The pattern decouples the sender from the specific handler — the request traverses the chain until a capable handler accepts it.

## Intent

Passes a request along a chain of handlers. Each handler decides either to process the request or pass it to the next handler.

## Structure

- **Handler**: Declares an interface for handling requests and optionally implements a `setNext()` method to link to the next handler.
- **BaseHandler**: An optional abstract class that stores a reference to the next handler and implements default forwarding behavior.
- **ConcreteHandler**: Handles requests it is responsible for; otherwise forwards them down the chain.
- **Client**: Composes the chain by linking handlers together and sends the initial request to the first handler.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

enum class Severity { BASIC, ADVANCED, CRITICAL };

class SupportHandler {
public:
    virtual ~SupportHandler() = default;
    void setNext(std::shared_ptr<SupportHandler> next) { next_ = std::move(next); }
    virtual void handle(const std::string& issue, Severity severity) {
        if (next_) next_->handle(issue, severity);
    }
protected:
    std::shared_ptr<SupportHandler> next_;
};

class BasicSupport : public SupportHandler {
public:
    void handle(const std::string& issue, Severity severity) override {
        if (severity == Severity::BASIC) {
            std::cout << "[BasicSupport] Handling: " << issue << "\n";
        } else {
            std::cout << "[BasicSupport] Escalating: " << issue << "\n";
            SupportHandler::handle(issue, severity);
        }
    }
};

class AdvancedSupport : public SupportHandler {
public:
    void handle(const std::string& issue, Severity severity) override {
        if (severity == Severity::ADVANCED) {
            std::cout << "[AdvancedSupport] Handling: " << issue << "\n";
        } else {
            std::cout << "[AdvancedSupport] Escalating: " << issue << "\n";
            SupportHandler::handle(issue, severity);
        }
    }
};

class ManagerSupport : public SupportHandler {
public:
    void handle(const std::string& issue, Severity severity) override {
        if (severity == Severity::CRITICAL) {
            std::cout << "[ManagerSupport] Handling critical: " << issue << "\n";
        }
    }
};

int main() {
    auto basic = std::make_shared<BasicSupport>();
    auto advanced = std::make_shared<AdvancedSupport>();
    auto manager = std::make_shared<ManagerSupport>();

    basic->setNext(advanced);
    advanced->setNext(manager);

    basic->handle("Password reset", Severity::BASIC);
    basic->handle("Software crash", Severity::ADVANCED);
    basic->handle("Security breach", Severity::CRITICAL);
}
```

## JavaScript

```js
class SupportHandler {
    setNext(handler) {
        this.next = handler;
        return handler;
    }

    handle(issue, severity) {
        if (this.next) {
            this.next.handle(issue, severity);
        }
    }
}

class BasicSupport extends SupportHandler {
    handle(issue, severity) {
        if (severity === 'basic') {
            console.log(`[BasicSupport] Handling: ${issue}`);
        } else {
            console.log(`[BasicSupport] Escalating: ${issue}`);
            super.handle(issue, severity);
        }
    }
}

class AdvancedSupport extends SupportHandler {
    handle(issue, severity) {
        if (severity === 'advanced') {
            console.log(`[AdvancedSupport] Handling: ${issue}`);
        } else {
            console.log(`[AdvancedSupport] Escalating: ${issue}`);
            super.handle(issue, severity);
        }
    }
}

class ManagerSupport extends SupportHandler {
    handle(issue, severity) {
        if (severity === 'critical') {
            console.log(`[ManagerSupport] Handling critical: ${issue}`);
        }
    }
}

const basic = new BasicSupport();
const advanced = new AdvancedSupport();
const manager = new ManagerSupport();

basic.setNext(advanced).setNext(manager);

basic.handle('Password reset', 'basic');
basic.handle('Software crash', 'advanced');
basic.handle('Security breach', 'critical');
```

## TypeScript

```ts
enum Severity {
    BASIC = 'basic',
    ADVANCED = 'advanced',
    CRITICAL = 'critical',
}

interface Handler {
    setNext(handler: Handler): Handler;
    handle(issue: string, severity: Severity): void;
}

abstract class BaseHandler implements Handler {
    private next: Handler | null = null;

    setNext(handler: Handler): Handler {
        this.next = handler;
        return handler;
    }

    handle(issue: string, severity: Severity): void {
        if (this.next) {
            this.next.handle(issue, severity);
        }
    }
}

class BasicSupport extends BaseHandler {
    handle(issue: string, severity: Severity): void {
        if (severity === Severity.BASIC) {
            console.log(`[BasicSupport] Handling: ${issue}`);
        } else {
            console.log(`[BasicSupport] Escalating: ${issue}`);
            super.handle(issue, severity);
        }
    }
}

class AdvancedSupport extends BaseHandler {
    handle(issue: string, severity: Severity): void {
        if (severity === Severity.ADVANCED) {
            console.log(`[AdvancedSupport] Handling: ${issue}`);
        } else {
            console.log(`[AdvancedSupport] Escalating: ${issue}`);
            super.handle(issue, severity);
        }
    }
}

class ManagerSupport extends BaseHandler {
    handle(issue: string, severity: Severity): void {
        if (severity === Severity.CRITICAL) {
            console.log(`[ManagerSupport] Handling critical: ${issue}`);
        }
    }
}

const basic = new BasicSupport();
const advanced = new AdvancedSupport();
const manager = new ManagerSupport();

basic.setNext(advanced).setNext(manager);

basic.handle('Password reset', Severity.BASIC);
basic.handle('Software crash', Severity.ADVANCED);
basic.handle('Security breach', Severity.CRITICAL);
```
