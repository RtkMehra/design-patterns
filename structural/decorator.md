# Decorator

## Analogy

A notification service sends alerts via email. Over time, requirements grow: some messages need SMS delivery, some need Slack integration, others need all three. Instead of creating a subclass for every combination (`EmailSlackNotifier`, `EmailSMSNotifier`, `EmailSlackSMSNotifier`), the Decorator pattern wraps the base notifier with optional decorators. Each decorator adds a single channel — `SMSDecorator`, `SlackDecorator` — and decorators can be nested arbitrarily.

## Intent

Lets you attach new behaviors to objects by placing them inside wrapper objects that contain the behaviors.

## Structure

- **Component** — Defines the common interface for wrappers and wrapped objects.
- **ConcreteComponent** — The base object that can be wrapped.
- **Decorator** — Has a reference to a Component and conforms to the Component interface.
- **ConcreteDecorator** — Extends the Decorator and adds behavior before/after delegating to the wrapped object.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

class Coffee {
public:
    virtual ~Coffee() = default;
    virtual std::string getDescription() = 0;
    virtual double cost() = 0;
};

class SimpleCoffee : public Coffee {
public:
    std::string getDescription() override { return "Simple coffee"; }
    double cost() override { return 5.0; }
};

class CoffeeDecorator : public Coffee {
protected:
    std::unique_ptr<Coffee> wrappee;
public:
    CoffeeDecorator(std::unique_ptr<Coffee> c) : wrappee(std::move(c)) {}
};

class MilkDecorator : public CoffeeDecorator {
public:
    MilkDecorator(std::unique_ptr<Coffee> c) : CoffeeDecorator(std::move(c)) {}
    std::string getDescription() override {
        return wrappee->getDescription() + ", milk";
    }
    double cost() override { return wrappee->cost() + 1.5; }
};

class SugarDecorator : public CoffeeDecorator {
public:
    SugarDecorator(std::unique_ptr<Coffee> c) : CoffeeDecorator(std::move(c)) {}
    std::string getDescription() override {
        return wrappee->getDescription() + ", sugar";
    }
    double cost() override { return wrappee->cost() + 0.5; }
};

int main() {
    auto coffee = std::make_unique<SimpleCoffee>();
    std::cout << coffee->getDescription() << " $" << coffee->cost() << "\n";

    auto milkCoffee = std::make_unique<MilkDecorator>(std::make_unique<SimpleCoffee>());
    std::cout << milkCoffee->getDescription() << " $" << milkCoffee->cost() << "\n";

    auto sugarMilkCoffee = std::make_unique<SugarDecorator>(
        std::make_unique<MilkDecorator>(std::make_unique<SimpleCoffee>())
    );
    std::cout << sugarMilkCoffee->getDescription() << " $" << sugarMilkCoffee->cost() << "\n";
    return 0;
}
```

## JavaScript

```javascript
class Coffee {
    getDescription() { throw new Error('Not implemented'); }
    cost() { throw new Error('Not implemented'); }
}

class SimpleCoffee extends Coffee {
    getDescription() { return 'Simple coffee'; }
    cost() { return 5.0; }
}

class CoffeeDecorator extends Coffee {
    constructor(coffee) {
        super();
        this.wrappee = coffee;
    }
}

class MilkDecorator extends CoffeeDecorator {
    getDescription() {
        return this.wrappee.getDescription() + ', milk';
    }
    cost() { return this.wrappee.cost() + 1.5; }
}

class SugarDecorator extends CoffeeDecorator {
    getDescription() {
        return this.wrappee.getDescription() + ', sugar';
    }
    cost() { return this.wrappee.cost() + 0.5; }
}

let coffee = new SimpleCoffee();
console.log(`${coffee.getDescription()} $${coffee.cost()}`);

coffee = new MilkDecorator(coffee);
console.log(`${coffee.getDescription()} $${coffee.cost()}`);

coffee = new SugarDecorator(coffee);
console.log(`${coffee.getDescription()} $${coffee.cost()}`);
```

## TypeScript

```typescript
interface Coffee {
    getDescription(): string;
    cost(): number;
}

class SimpleCoffee implements Coffee {
    getDescription(): string { return 'Simple coffee'; }
    cost(): number { return 5.0; }
}

abstract class CoffeeDecorator implements Coffee {
    constructor(protected wrappee: Coffee) {}
    abstract getDescription(): string;
    abstract cost(): number;
}

class MilkDecorator extends CoffeeDecorator {
    getDescription(): string {
        return this.wrappee.getDescription() + ', milk';
    }
    cost(): number { return this.wrappee.cost() + 1.5; }
}

class SugarDecorator extends CoffeeDecorator {
    getDescription(): string {
        return this.wrappee.getDescription() + ', sugar';
    }
    cost(): number { return this.wrappee.cost() + 0.5; }
}

let coffee: Coffee = new SimpleCoffee();
console.log(`${coffee.getDescription()} $${coffee.cost()}`);

coffee = new MilkDecorator(coffee);
console.log(`${coffee.getDescription()} $${coffee.cost()}`);

coffee = new SugarDecorator(coffee);
console.log(`${coffee.getDescription()} $${coffee.cost()}`);
```
