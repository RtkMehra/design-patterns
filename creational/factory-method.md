# Factory Method

## Analogy

Consider a logistics application where a `Logistics` class needs to coordinate transportation. The specific vehicles (trucks vs ships) depend on the delivery context. Rather than hard-coding vehicle construction, the base class defines a factory method — subclasses like `RoadLogistics` and `SeaLogistics` override it to instantiate the appropriate `Transport` implementation. The client code calls `planDelivery()` and never needs to know which concrete transport was created.

## Intent

Provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.

## Structure

| Component | Role |
|-----------|------|
| **Product** | Interface for objects the factory method creates |
| **ConcreteProduct** | Implements the Product interface |
| **Creator** (abstract) | Declares the factory method that returns Product objects |
| **ConcreteCreator** | Overrides the factory method to return a ConcreteProduct |

The key insight: the `Creator` class delegates object creation to subclasses via the factory method. The client code works with the `Creator` interface and never knows which concrete product it actually gets.

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

// Product
class Transport {
public:
    virtual ~Transport() = default;
    virtual void deliver() const = 0;
};

// ConcreteProduct A
class Truck : public Transport {
public:
    void deliver() const override {
        std::cout << "Delivering by land in a truck." << std::endl;
    }
};

// ConcreteProduct B
class Ship : public Transport {
public:
    void deliver() const override {
        std::cout << "Delivering by sea in a ship." << std::endl;
    }
};

// Creator (abstract)
class Logistics {
public:
    virtual ~Logistics() = default;

    // Factory method
    virtual std::unique_ptr<Transport> createTransport() const = 0;

    // Business logic that uses the factory method
    void planDelivery() const {
        auto transport = createTransport();
        transport->deliver();
    }
};

// ConcreteCreator A
class RoadLogistics : public Logistics {
public:
    std::unique_ptr<Transport> createTransport() const override {
        return std::make_unique<Truck>();
    }
};

// ConcreteCreator B
class SeaLogistics : public Logistics {
public:
    std::unique_ptr<Transport> createTransport() const override {
        return std::make_unique<Ship>();
    }
};

int main() {
    std::unique_ptr<Logistics> logistics;

    logistics = std::make_unique<RoadLogistics>();
    logistics->planDelivery(); // "Delivering by land in a truck."

    logistics = std::make_unique<SeaLogistics>();
    logistics->planDelivery(); // "Delivering by sea in a ship."

    return 0;
}
```

---

## JavaScript

```javascript
// Product (not instantiated directly — interface is implicit)
class Transport {
    deliver() {
        throw new Error('Subclass must implement deliver()');
    }
}

// ConcreteProduct A
class Truck extends Transport {
    deliver() {
        console.log('Delivering by land in a truck.');
    }
}

// ConcreteProduct B
class Ship extends Transport {
    deliver() {
        console.log('Delivering by sea in a ship.');
    }
}

// Creator (abstract)
class Logistics {
    createTransport() {
        throw new Error('Subclass must implement createTransport()');
    }

    planDelivery() {
        const transport = this.createTransport();
        transport.deliver();
    }
}

// ConcreteCreator A
class RoadLogistics extends Logistics {
    createTransport() {
        return new Truck();
    }
}

// ConcreteCreator B
class SeaLogistics extends Logistics {
    createTransport() {
        return new Ship();
    }
}

// Usage
function main() {
    let logistics;

    logistics = new RoadLogistics();
    logistics.planDelivery(); // "Delivering by land in a truck."

    logistics = new SeaLogistics();
    logistics.planDelivery(); // "Delivering by sea in a ship."
}

main();
```

---

## TypeScript

```typescript
// Product
interface Transport {
    deliver(): void;
}

// ConcreteProduct A
class Truck implements Transport {
    deliver(): void {
        console.log('Delivering by land in a truck.');
    }
}

// ConcreteProduct B
class Ship implements Transport {
    deliver(): void {
        console.log('Delivering by sea in a ship.');
    }
}

// Creator (abstract)
abstract class Logistics {
    // Factory method
    protected abstract createTransport(): Transport;

    // Business logic that uses the factory method
    planDelivery(): void {
        const transport = this.createTransport();
        transport.deliver();
    }
}

// ConcreteCreator A
class RoadLogistics extends Logistics {
    protected createTransport(): Transport {
        return new Truck();
    }
}

// ConcreteCreator B
class SeaLogistics extends Logistics {
    protected createTransport(): Transport {
        return new Ship();
    }
}

// Usage
function main(): void {
    let logistics: Logistics;

    logistics = new RoadLogistics();
    logistics.planDelivery(); // "Delivering by land in a truck."

    logistics = new SeaLogistics();
    logistics.planDelivery(); // "Delivering by sea in a ship."
}

main();
```
