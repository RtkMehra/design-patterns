# Event Sourcing

## Intent

Persist state as an append-only sequence of domain events rather than a current snapshot — enabling full auditability, time-travel reconstruction of any past state, and decoupled projections for read models.

## Analogy

A bank statement records every deposit and withdrawal rather than just the current balance. Your balance at any point in time is derived by replaying all transactions up to that date. The statement is the source of truth; the balance is a derived value.

## Structure

| Component | Role |
|-----------|------|
| **Event** | An immutable record of something that happened (`AccountCreated`, `MoneyDeposited`) |
| **AggregateRoot** | A domain entity that emits events and rebuilds its state by replaying them |
| **EventStore** | An append-only repository that stores every event in order |
| **Command** | An instruction that triggers business logic and produces new events |
| **Projection** | A read model built by subscribing to and processing the event stream |
| **EventBus** | Publishes events to interested projections or sagas |

```mermaid
classDiagram
    class Command {
        +execute() void
    }

    class AggregateRoot {
        #List~Event~ changes
        +apply(event) void*
        +replay(events) void
        +pullEvents() List~Event~
    }

    class EventStore {
        +append(streamId, events) void
        +loadStream(streamId) List~Event~
    }

    class Event {
        +string type
        +string aggregateId
        +int version
        +timestamp occurredAt
    }

    class Projection {
        +project(event) void
        +getReadModel() ReadModel
    }

    Command --> AggregateRoot : triggers
    AggregateRoot --> Event : emits
    EventStore --> Event : persists
    AggregateRoot ..> EventStore : events stored
    Projection ..> EventStore : reads/replays
    Projection --> Event : subscribes to
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <any>
#include <stdexcept>

// Base event
struct Event {
    std::string type;
    std::string aggregateId;
    int version{0};
};

struct AccountCreated : Event {
    std::string owner;
    AccountCreated() { type = "AccountCreated"; }
};

struct MoneyDeposited : Event {
    double amount{0};
    MoneyDeposited() { type = "MoneyDeposited"; }
};

struct MoneyWithdrawn : Event {
    double amount{0};
    MoneyWithdrawn() { type = "MoneyWithdrawn"; }
};

// Event Store — append-only
class EventStore {
public:
    void append(const std::string& aggregateId, const std::vector<Event>& events) {
        for (auto& event : events) {
            stream_.push_back(event);
        }
    }

    std::vector<Event> loadStream(const std::string& aggregateId) const {
        std::vector<Event> result;
        for (auto& event : stream_) {
            if (event.aggregateId == aggregateId) result.push_back(event);
        }
        return result;
    }
private:
    mutable std::vector<Event> stream_;
};

// Aggregate Root
class BankAccount {
public:
    void createAccount(const std::string& id, const std::string& owner) {
        AccountCreated e;
        e.aggregateId = id;
        e.owner = owner;
        apply(e);
        changes_.push_back(std::move(e));
    }

    void deposit(double amount) {
        if (amount <= 0) throw std::invalid_argument("Amount must be positive");
        MoneyDeposited e;
        e.aggregateId = id_;
        e.amount = amount;
        apply(e);
        changes_.push_back(std::move(e));
    }

    void withdraw(double amount) {
        if (amount <= 0) throw std::invalid_argument("Amount must be positive");
        if (balance_ < amount) throw std::runtime_error("Insufficient funds");
        MoneyWithdrawn e;
        e.aggregateId = id_;
        e.amount = amount;
        apply(e);
        changes_.push_back(std::move(e));
    }

    void replay(const std::vector<Event>& events) {
        for (auto& event : events) {
            if (event.type == "AccountCreated") {
                const auto& e = static_cast<const AccountCreated&>(event);
                id_ = e.aggregateId;
                owner_ = e.owner;
            } else if (event.type == "MoneyDeposited") {
                const auto& e = static_cast<const MoneyDeposited&>(event);
                balance_ += e.amount;
            } else if (event.type == "MoneyWithdrawn") {
                const auto& e = static_cast<const MoneyWithdrawn&>(event);
                balance_ -= e.amount;
            }
        }
    }

    double balance() const { return balance_; }
    std::string owner() const { return owner_; }

    std::vector<Event> pullEvents() {
        auto events = std::move(changes_);
        changes_.clear();
        return events;
    }

private:
    void apply(const Event& event) {
        // called during command processing to update in-memory state
        if (event.type == "AccountCreated") {
            const auto& e = static_cast<const AccountCreated&>(event);
            id_ = e.aggregateId;
            owner_ = e.owner;
        } else if (event.type == "MoneyDeposited") {
            const auto& e = static_cast<const MoneyDeposited&>(event);
            balance_ += e.amount;
        } else if (event.type == "MoneyWithdrawn") {
            const auto& e = static_cast<const MoneyWithdrawn&>(event);
            balance_ -= e.amount;
        }
    }

    std::string id_;
    std::string owner_;
    double balance_{0};
    std::vector<Event> changes_;
};

int main() {
    EventStore store;

    // Create account
    BankAccount account;
    account.createAccount("acc-1", "Alice");
    account.deposit(500);
    account.withdraw(100);

    // Persist events
    store.append("acc-1", account.pullEvents());
    std::cout << "Events persisted.\n";

    // Rebuild from history
    BankAccount rebuilt;
    rebuilt.replay(store.loadStream("acc-1"));
    std::cout << "Rebuilt account for " << rebuilt.owner()
              << " with balance $" << rebuilt.balance() << "\n";

    return 0;
}
```

---

## JavaScript

```javascript
class EventStore {
    constructor() {
        this.stream = [];
    }
    append(aggregateId, events) {
        for (const event of events) {
            event.aggregateId = aggregateId;
            this.stream.push(event);
        }
    }
    loadStream(aggregateId) {
        return this.stream.filter(e => e.aggregateId === aggregateId);
    }
}

class BankAccount {
    constructor() {
        this.id = '';
        this.owner = '';
        this.balance = 0;
        this.changes = [];
    }

    createAccount(id, owner) {
        const event = { type: 'AccountCreated', aggregateId: id, owner };
        this._apply(event);
        this.changes.push(event);
    }

    deposit(amount) {
        if (amount <= 0) throw new Error('Amount must be positive');
        const event = { type: 'MoneyDeposited', aggregateId: this.id, amount };
        this._apply(event);
        this.changes.push(event);
    }

    withdraw(amount) {
        if (amount <= 0) throw new Error('Amount must be positive');
        const event = { type: 'MoneyWithdrawn', aggregateId: this.id, amount };
        this._apply(event);
        this.changes.push(event);
    }

    replay(events) {
        for (const event of events) this._apply(event);
    }

    pullEvents() {
        const events = [...this.changes];
        this.changes = [];
        return events;
    }

    _apply(event) {
        switch (event.type) {
            case 'AccountCreated':
                this.id = event.aggregateId;
                this.owner = event.owner;
                break;
            case 'MoneyDeposited':
                this.balance += event.amount;
                break;
            case 'MoneyWithdrawn':
                this.balance -= event.amount;
                break;
        }
    }
}

// Usage
const store = new EventStore();

const account = new BankAccount();
account.createAccount('acc-1', 'Alice');
account.deposit(500);
account.withdraw(100);

store.append('acc-1', account.pullEvents());
console.log('Events persisted.');

const rebuilt = new BankAccount();
rebuilt.replay(store.loadStream('acc-1'));
console.log(`Rebuilt account for ${rebuilt.owner} with balance $${rebuilt.balance}`);
```

---

## TypeScript

```typescript
interface DomainEvent {
    type: string;
    aggregateId: string;
}

interface AccountCreated extends DomainEvent {
    type: 'AccountCreated';
    owner: string;
}

interface MoneyDeposited extends DomainEvent {
    type: 'MoneyDeposited';
    amount: number;
}

interface MoneyWithdrawn extends DomainEvent {
    type: 'MoneyWithdrawn';
    amount: number;
}

type AccountEvent = AccountCreated | MoneyDeposited | MoneyWithdrawn;

class EventStore {
    private stream: AccountEvent[] = [];
    append(aggregateId: string, events: AccountEvent[]): void {
        for (const event of events) {
            event.aggregateId = aggregateId;
            this.stream.push(event);
        }
    }
    loadStream(aggregateId: string): AccountEvent[] {
        return this.stream.filter(e => e.aggregateId === aggregateId);
    }
}

class BankAccount {
    private id = '';
    private owner = '';
    private balance = 0;
    private changes: AccountEvent[] = [];

    createAccount(id: string, owner: string): void {
        const event: AccountCreated = { type: 'AccountCreated', aggregateId: id, owner };
        this.apply(event);
        this.changes.push(event);
    }

    deposit(amount: number): void {
        if (amount <= 0) throw new Error('Amount must be positive');
        const event: MoneyDeposited = { type: 'MoneyDeposited', aggregateId: this.id, amount };
        this.apply(event);
        this.changes.push(event);
    }

    withdraw(amount: number): void {
        if (amount <= 0) throw new Error('Amount must be positive');
        if (this.balance < amount) throw new Error('Insufficient funds');
        const event: MoneyWithdrawn = { type: 'MoneyWithdrawn', aggregateId: this.id, amount };
        this.apply(event);
        this.changes.push(event);
    }

    replay(events: AccountEvent[]): void {
        for (const event of events) this.apply(event);
    }

    pullEvents(): AccountEvent[] {
        const events = [...this.changes];
        this.changes = [];
        return events;
    }

    getBalance(): number { return this.balance; }
    getOwner(): string { return this.owner; }

    private apply(event: AccountEvent): void {
        switch (event.type) {
            case 'AccountCreated':
                this.id = event.aggregateId;
                this.owner = event.owner;
                break;
            case 'MoneyDeposited':
                this.balance += event.amount;
                break;
            case 'MoneyWithdrawn':
                this.balance -= event.amount;
                break;
        }
    }
}

// Usage
const store = new EventStore();

const account = new BankAccount();
account.createAccount('acc-1', 'Alice');
account.deposit(500);
account.withdraw(100);

store.append('acc-1', account.pullEvents());
console.log('Events persisted.');

const rebuilt = new BankAccount();
rebuilt.replay(store.loadStream('acc-1'));
console.log(`Rebuilt account for ${rebuilt.getOwner()} with balance $${rebuilt.getBalance()}`);
```
