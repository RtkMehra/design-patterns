# Saga

## Intent

Maintain data consistency across microservices without distributed transactions — model the business process as a sequence of local transactions, each with a compensating action that undoes it if a later step fails.

## Analogy

Booking a trip: reserve the flight, then the hotel, then the car rental. If the car rental is unavailable, cancel the hotel and the flight. Each booking is an independent local transaction; the saga coordinates the chain and triggers compensations when something goes wrong.

## Structure

| Component | Role |
|-----------|------|
| **Saga** | Long-lived coordinator that defines the step sequence |
| **SagaStep** | A single logical operation with `execute()` and `compensate()` |
| **SagaOrchestrator** | Central coordinator that tells each participant what to do and when |
| **ChoreographySaga** | Distributed coordination via events — each participant emits events that trigger the next step |
| **Compensation** | An action that semantically undoes a previous step |

```mermaid
sequenceDiagram
    participant Orchestrator
    participant OrderService
    participant PaymentService
    participant InventoryService
    participant ShippingService

    Orchestrator->>OrderService: createOrder()
    activate OrderService
    OrderService-->>Orchestrator: orderCreated
    deactivate OrderService

    Orchestrator->>PaymentService: processPayment()
    activate PaymentService
    PaymentService-->>Orchestrator: paymentProcessed
    deactivate PaymentService

    Orchestrator->>InventoryService: reserveInventory()
    activate InventoryService
    InventoryService-->>Orchestrator: reserved
    deactivate InventoryService

    Orchestrator->>ShippingService: shipOrder()
    activate ShippingService
    ShippingService-->>Orchestrator: shipped
    deactivate ShippingService

    Note over Orchestrator,ShippingService: Saga complete

    alt ShippingService fails
        Orchestrator->>InventoryService: compensateReserve()
        Orchestrator->>PaymentService: compensatePayment()
        Orchestrator->>OrderService: compensateOrder()
    end
```

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>
#include <functional>
#include <stdexcept>

// Saga Step — a transactional unit with compensation
struct SagaContext {
    std::string orderId;
    std::string paymentId;
    int amount{0};
    std::string productId;
    int quantity{0};
};

class SagaStep {
public:
    virtual ~SagaStep() = default;
    virtual void execute(SagaContext& ctx) = 0;
    virtual void compensate(SagaContext& ctx) = 0;
    virtual std::string name() const = 0;
};

class CreateOrderStep : public SagaStep {
public:
    void execute(SagaContext& ctx) override {
        std::cout << "[Order] Order " << ctx.orderId << " created.\n";
    }
    void compensate(SagaContext& ctx) override {
        std::cout << "[Order] Order " << ctx.orderId << " cancelled.\n";
    }
    std::string name() const override { return "CreateOrder"; }
};

class ProcessPaymentStep : public SagaStep {
public:
    void execute(SagaContext& ctx) override {
        std::cout << "[Payment] Charged $" << ctx.amount << " (payment " << ctx.paymentId << ").\n";
    }
    void compensate(SagaContext& ctx) override {
        std::cout << "[Payment] Refunded $" << ctx.amount << " (payment " << ctx.paymentId << ").\n";
    }
    std::string name() const override { return "ProcessPayment"; }
};

class ReserveInventoryStep : public SagaStep {
public:
    void execute(SagaContext& ctx) override {
        std::cout << "[Inventory] Reserved " << ctx.quantity << "x " << ctx.productId << ".\n";
    }
    void compensate(SagaContext& ctx) override {
        std::cout << "[Inventory] Released " << ctx.quantity << "x " << ctx.productId << ".\n";
    }
    std::string name() const override { return "ReserveInventory"; }
};

class ShipOrderStep : public SagaStep {
public:
    void execute(SagaContext& ctx) override {
        std::cout << "[Shipping] Order " << ctx.orderId << " shipped.\n";
    }
    void compensate(SagaContext& ctx) override {
        std::cout << "[Shipping] Shipment for " << ctx.orderId << " reversed.\n";
    }
    std::string name() const override { return "ShipOrder"; }
};

// Orchestration Saga
class SagaOrchestrator {
public:
    void addStep(std::shared_ptr<SagaStep> step) {
        steps_.push_back(step);
    }

    void execute(SagaContext& ctx) {
        std::vector<std::shared_ptr<SagaStep>> executed;
        try {
            for (auto& step : steps_) {
                step->execute(ctx);
                executed.push_back(step);
            }
            std::cout << "Saga completed successfully.\n";
        } catch (const std::exception& e) {
            std::cout << "Saga failed at step '" << executed.back()->name()
                      << "': " << e.what() << "\n";
            std::cout << "Starting compensations (reverse order)...\n";
            for (auto it = executed.rbegin(); it != executed.rend(); ++it) {
                (*it)->compensate(ctx);
            }
        }
    }

private:
    std::vector<std::shared_ptr<SagaStep>> steps_;
};

int main() {
    SagaOrchestrator orchestrator;
    orchestrator.addStep(std::make_shared<CreateOrderStep>());
    orchestrator.addStep(std::make_shared<ProcessPaymentStep>());
    orchestrator.addStep(std::make_shared<ReserveInventoryStep>());
    orchestrator.addStep(std::make_shared<ShipOrderStep>());

    SagaContext ctx{"order-42", "pay-99", 150, "prod-7", 2};
    orchestrator.execute(ctx);

    return 0;
}
```

---

## JavaScript

```javascript
class SagaStep {
    execute(ctx) {
        throw new Error('Subclass must implement execute()');
    }
    compensate(ctx) {
        throw new Error('Subclass must implement compensate()');
    }
}

class CreateOrderStep extends SagaStep {
    execute(ctx) { console.log(`[Order] Order ${ctx.orderId} created.`); }
    compensate(ctx) { console.log(`[Order] Order ${ctx.orderId} cancelled.`); }
}

class ProcessPaymentStep extends SagaStep {
    execute(ctx) { console.log(`[Payment] Charged $${ctx.amount} (payment ${ctx.paymentId}).`); }
    compensate(ctx) { console.log(`[Payment] Refunded $${ctx.amount} (payment ${ctx.paymentId}).`); }
}

class ReserveInventoryStep extends SagaStep {
    execute(ctx) { console.log(`[Inventory] Reserved ${ctx.quantity}x ${ctx.productId}.`); }
    compensate(ctx) { console.log(`[Inventory] Released ${ctx.quantity}x ${ctx.productId}.`); }
}

class ShipOrderStep extends SagaStep {
    execute(ctx) { console.log(`[Shipping] Order ${ctx.orderId} shipped.`); }
    compensate(ctx) { console.log(`[Shipping] Shipment for ${ctx.orderId} reversed.`); }
}

class SagaOrchestrator {
    constructor() {
        this.steps = [];
    }
    addStep(step) {
        this.steps.push(step);
    }
    execute(ctx) {
        const executed = [];
        try {
            for (const step of this.steps) {
                step.execute(ctx);
                executed.push(step);
            }
            console.log('Saga completed successfully.');
        } catch (err) {
            console.log(`Saga failed at step '${executed.at(-1)?.name}': ${err.message}`);
            console.log('Starting compensations (reverse order)...');
            for (const step of executed.reverse()) {
                step.compensate(ctx);
            }
        }
    }
}

// Usage
const orchestrator = new SagaOrchestrator();
orchestrator.addStep(new CreateOrderStep());
orchestrator.addStep(new ProcessPaymentStep());
orchestrator.addStep(new ReserveInventoryStep());
orchestrator.addStep(new ShipOrderStep());

orchestrator.execute({ orderId: 'order-42', paymentId: 'pay-99', amount: 150, productId: 'prod-7', quantity: 2 });
```

---

## TypeScript

```typescript
interface SagaContext {
    orderId: string;
    paymentId: string;
    amount: number;
    productId: string;
    quantity: number;
}

abstract class SagaStep {
    abstract execute(ctx: SagaContext): void;
    abstract compensate(ctx: SagaContext): void;
    abstract name: string;
}

class CreateOrderStep extends SagaStep {
    name = 'CreateOrder';
    execute(ctx: SagaContext): void {
        console.log(`[Order] Order ${ctx.orderId} created.`);
    }
    compensate(ctx: SagaContext): void {
        console.log(`[Order] Order ${ctx.orderId} cancelled.`);
    }
}

class ProcessPaymentStep extends SagaStep {
    name = 'ProcessPayment';
    execute(ctx: SagaContext): void {
        console.log(`[Payment] Charged $${ctx.amount} (payment ${ctx.paymentId}).`);
    }
    compensate(ctx: SagaContext): void {
        console.log(`[Payment] Refunded $${ctx.amount} (payment ${ctx.paymentId}).`);
    }
}

class ReserveInventoryStep extends SagaStep {
    name = 'ReserveInventory';
    execute(ctx: SagaContext): void {
        console.log(`[Inventory] Reserved ${ctx.quantity}x ${ctx.productId}.`);
    }
    compensate(ctx: SagaContext): void {
        console.log(`[Inventory] Released ${ctx.quantity}x ${ctx.productId}.`);
    }
}

class ShipOrderStep extends SagaStep {
    name = 'ShipOrder';
    execute(ctx: SagaContext): void {
        console.log(`[Shipping] Order ${ctx.orderId} shipped.`);
    }
    compensate(ctx: SagaContext): void {
        console.log(`[Shipping] Shipment for ${ctx.orderId} reversed.`);
    }
}

class SagaOrchestrator {
    private steps: SagaStep[] = [];
    addStep(step: SagaStep): void {
        this.steps.push(step);
    }
    execute(ctx: SagaContext): void {
        const executed: SagaStep[] = [];
        try {
            for (const step of this.steps) {
                step.execute(ctx);
                executed.push(step);
            }
            console.log('Saga completed successfully.');
        } catch (err) {
            const last = executed[executed.length - 1];
            console.log(`Saga failed at step '${last?.name}': ${(err as Error).message}`);
            console.log('Starting compensations (reverse order)...');
            for (const step of executed.reverse()) {
                step.compensate(ctx);
            }
        }
    }
}

// Usage
const orchestrator = new SagaOrchestrator();
orchestrator.addStep(new CreateOrderStep());
orchestrator.addStep(new ProcessPaymentStep());
orchestrator.addStep(new ReserveInventoryStep());
orchestrator.addStep(new ShipOrderStep());

orchestrator.execute({
    orderId: 'order-42',
    paymentId: 'pay-99',
    amount: 150,
    productId: 'prod-7',
    quantity: 2,
});
```
