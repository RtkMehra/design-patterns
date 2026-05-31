# CQRS

## Intent

Separate commands (writes) from queries (reads) so each model can be optimized independently — the write side handles validation, business logic, and persistence; the read side handles projection, denormalization, and fast retrieval.

## Analogy

A library where one desk handles check-out and returns (commands — state-changing operations) and a separate catalog terminal handles search (queries — read-only lookups). Each desk is optimized for its specific workload without competing for the same resources or schema.

## Structure

| Component | Role |
|-----------|------|
| **Command** | An intent to change state (e.g., `PlaceOrder`, `UpdateProfile`) |
| **CommandHandler** | Receives a command, validates, applies business logic, writes to the write store |
| **CommandModel** | The write-side entity — normalized, transactional, optimized for consistency |
| **WriteRepository** | Persists the authoritative state |
| **EventPublisher** | Propagates changes so the read side can stay eventually consistent |
| **Query** | A request for data (e.g., `GetOrderHistory`, `FindProduct`) |
| **QueryHandler** | Receives a query, reads from the read store, returns a DTO |
| **QueryModel** / **ReadModel** | The read-side projection — denormalized, indexed, optimized for retrieval |
| **ReadRepository** | Provides fast, read-optimized access to projected data |

```mermaid
classDiagram
    class Command {
        +string id
        +execute()
    }
    class CommandHandler {
        +handle(command) void
    }
    class WriteRepository {
        +save(entity) void
        +load(id) Entity
    }
    class EventPublisher {
        +publish(event) void
    }

    class Query {
        +string queryId
        +execute()
    }
    class QueryHandler {
        +handle(query) Result
    }
    class ReadRepository {
        +find(criteria) Result[]
    }
    class ReadModel {
        +string id
        +denormalizedData
    }

    CommandHandler --> Command : processes
    CommandHandler --> WriteRepository : writes to
    CommandHandler --> EventPublisher : publishes events
    QueryHandler --> Query : processes
    QueryHandler --> ReadRepository : reads from
    ReadRepository --> ReadModel : returns

    EventPublisher ..> ReadRepository : updates via projection
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <functional>

// Write side ====================================

struct OrderCommand {
    std::string orderId;
    std::string productId;
    int quantity;
};

struct OrderEvent {
    std::string type;
    std::string orderId;
};

// Command model — authoritative, normalized
class OrderCommandModel {
public:
    std::string orderId;
    std::string productId;
    int quantity;
    std::string status;
};

class WriteRepository {
public:
    void save(std::shared_ptr<OrderCommandModel> entity) {
        orders_[entity->orderId] = entity;
    }
    std::shared_ptr<OrderCommandModel> load(const std::string& id) {
        return orders_.at(id);
    }
private:
    std::unordered_map<std::string, std::shared_ptr<OrderCommandModel>> orders_;
};

class EventPublisher {
public:
    using Listener = std::function<void(const OrderEvent&)>;
    void subscribe(Listener listener) {
        listeners_.push_back(listener);
    }
    void publish(const OrderEvent& event) {
        for (auto& listener : listeners_) listener(event);
    }
private:
    std::vector<Listener> listeners_;
};

class PlaceOrderHandler {
public:
    PlaceOrderHandler(std::shared_ptr<WriteRepository> repo,
                      std::shared_ptr<EventPublisher> pub)
        : repo_(repo), pub_(pub) {}

    void handle(const OrderCommand& cmd) {
        auto model = std::make_shared<OrderCommandModel>();
        model->orderId = cmd.orderId;
        model->productId = cmd.productId;
        model->quantity = cmd.quantity;
        model->status = "placed";
        repo_->save(model);
        pub_->publish({"OrderPlaced", cmd.orderId});
        std::cout << "[Write] Order " << cmd.orderId << " placed.\n";
    }
private:
    std::shared_ptr<WriteRepository> repo_;
    std::shared_ptr<EventPublisher> pub_;
};

// Read side ====================================

struct OrderReadModel {
    std::string orderId;
    std::string productId;
    int quantity;
    std::string status;
};

class ReadRepository {
public:
    void upsert(const OrderReadModel& model) {
        models_[model.orderId] = model;
    }
    OrderReadModel find(const std::string& id) const {
        return models_.at(id);
    }
    std::vector<OrderReadModel> findAll() const {
        std::vector<OrderReadModel> result;
        for (auto& [_, m] : models_) result.push_back(m);
        return result;
    }
private:
    mutable std::unordered_map<std::string, OrderReadModel> models_;
};

class GetOrderHandler {
public:
    explicit GetOrderHandler(std::shared_ptr<ReadRepository> repo)
        : repo_(repo) {}

    OrderReadModel handle(const std::string& orderId) {
        auto model = repo_->find(orderId);
        std::cout << "[Read] Order " << orderId << " retrieved.\n";
        return model;
    }
private:
    std::shared_ptr<ReadRepository> repo_;
};

// Projection — keeps read side in sync
class OrderProjection {
public:
    explicit OrderProjection(std::shared_ptr<ReadRepository> repo)
        : repo_(repo) {}

    void onEvent(const OrderEvent& event) {
        if (event.type == "OrderPlaced") {
            repo_->upsert({event.orderId, "unknown", 0, "placed"});
        }
    }
private:
    std::shared_ptr<ReadRepository> repo_;
};

int main() {
    auto writeRepo = std::make_shared<WriteRepository>();
    auto readRepo = std::make_shared<ReadRepository>();
    auto publisher = std::make_shared<EventPublisher>();

    auto projection = std::make_shared<OrderProjection>(readRepo);
    publisher->subscribe([&](const OrderEvent& e) { projection->onEvent(e); });

    PlaceOrderHandler cmdHandler(writeRepo, publisher);
    cmdHandler.handle({"order-1", "prod-42", 3});

    GetOrderHandler queryHandler(readRepo);
    auto result = queryHandler.handle("order-1");
    std::cout << "  Status: " << result.status << "\n";

    return 0;
}
```

---

## JavaScript

```javascript
// Write side
class EventPublisher {
    constructor() {
        this.listeners = [];
    }
    subscribe(listener) {
        this.listeners.push(listener);
    }
    publish(event) {
        for (const listener of this.listeners) listener(event);
    }
}

class WriteRepository {
    constructor() {
        this._store = new Map();
    }
    save(entity) {
        this._store.set(entity.orderId, entity);
    }
    load(id) {
        return this._store.get(id);
    }
}

class PlaceOrderHandler {
    constructor(repo, publisher) {
        this.repo = repo;
        this.publisher = publisher;
    }
    handle(command) {
        const model = {
            orderId: command.orderId,
            productId: command.productId,
            quantity: command.quantity,
            status: 'placed',
        };
        this.repo.save(model);
        this.publisher.publish({ type: 'OrderPlaced', orderId: command.orderId });
        console.log(`[Write] Order ${command.orderId} placed.`);
    }
}

// Read side
class ReadRepository {
    constructor() {
        this._store = new Map();
    }
    upsert(model) {
        this._store.set(model.orderId, model);
    }
    find(id) {
        return this._store.get(id);
    }
    findAll() {
        return Array.from(this._store.values());
    }
}

class GetOrderHandler {
    constructor(repo) {
        this.repo = repo;
    }
    handle(orderId) {
        const model = this.repo.find(orderId);
        console.log(`[Read] Order ${orderId} retrieved.`);
        return model;
    }
}

class OrderProjection {
    constructor(repo) {
        this.repo = repo;
    }
    onEvent(event) {
        if (event.type === 'OrderPlaced') {
            this.repo.upsert({ orderId: event.orderId, status: 'placed' });
        }
    }
}

// Usage
const writeRepo = new WriteRepository();
const readRepo = new ReadRepository();
const publisher = new EventPublisher();

const projection = new OrderProjection(readRepo);
publisher.subscribe(e => projection.onEvent(e));

const cmdHandler = new PlaceOrderHandler(writeRepo, publisher);
cmdHandler.handle({ orderId: 'order-1', productId: 'prod-42', quantity: 3 });

const queryHandler = new GetOrderHandler(readRepo);
const result = queryHandler.handle('order-1');
console.log(`  Status: ${result.status}`);
```

---

## TypeScript

```typescript
// Write side
interface OrderCommand {
    orderId: string;
    productId: string;
    quantity: number;
}

interface OrderEvent {
    type: string;
    orderId: string;
}

interface OrderCommandModel {
    orderId: string;
    productId: string;
    quantity: number;
    status: string;
}

class EventPublisher {
    private listeners: Array<(event: OrderEvent) => void> = [];
    subscribe(listener: (event: OrderEvent) => void): void {
        this.listeners.push(listener);
    }
    publish(event: OrderEvent): void {
        for (const listener of this.listeners) listener(event);
    }
}

class WriteRepository {
    private store = new Map<string, OrderCommandModel>();
    save(entity: OrderCommandModel): void {
        this.store.set(entity.orderId, entity);
    }
    load(id: string): OrderCommandModel | undefined {
        return this.store.get(id);
    }
}

class PlaceOrderHandler {
    constructor(
        private repo: WriteRepository,
        private publisher: EventPublisher,
    ) {}
    handle(command: OrderCommand): void {
        const model: OrderCommandModel = {
            orderId: command.orderId,
            productId: command.productId,
            quantity: command.quantity,
            status: 'placed',
        };
        this.repo.save(model);
        this.publisher.publish({ type: 'OrderPlaced', orderId: command.orderId });
        console.log(`[Write] Order ${command.orderId} placed.`);
    }
}

// Read side
interface OrderReadModel {
    orderId: string;
    productId: string;
    quantity: number;
    status: string;
}

class ReadRepository {
    private store = new Map<string, OrderReadModel>();
    upsert(model: OrderReadModel): void {
        this.store.set(model.orderId, model);
    }
    find(id: string): OrderReadModel | undefined {
        return this.store.get(id);
    }
    findAll(): OrderReadModel[] {
        return Array.from(this.store.values());
    }
}

class GetOrderHandler {
    constructor(private repo: ReadRepository) {}
    handle(orderId: string): OrderReadModel | undefined {
        const model = this.repo.find(orderId);
        console.log(`[Read] Order ${orderId} retrieved.`);
        return model;
    }
}

class OrderProjection {
    constructor(private repo: ReadRepository) {}
    onEvent(event: OrderEvent): void {
        if (event.type === 'OrderPlaced') {
            this.repo.upsert({
                orderId: event.orderId,
                productId: 'unknown',
                quantity: 0,
                status: 'placed',
            });
        }
    }
}

// Usage
const writeRepo = new WriteRepository();
const readRepo = new ReadRepository();
const publisher = new EventPublisher();

const projection = new OrderProjection(readRepo);
publisher.subscribe(e => projection.onEvent(e));

const cmdHandler = new PlaceOrderHandler(writeRepo, publisher);
cmdHandler.handle({ orderId: 'order-1', productId: 'prod-42', quantity: 3 });

const queryHandler = new GetOrderHandler(readRepo);
const result = queryHandler.handle('order-1');
console.log(`  Status: ${result?.status}`);
```
