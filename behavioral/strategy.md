# Strategy

## Analogy

An e-commerce checkout system must support multiple payment methods: credit card, PayPal, and cryptocurrency. The checkout flow (collect items → calculate total → process payment → confirm) is identical except for the payment step. The Strategy pattern encapsulates each payment algorithm in its own class implementing a common `PaymentStrategy` interface. The `ShoppingCart` is configured with a strategy at runtime, making payment methods interchangeable without modifying the checkout logic.

## Intent

Lets you define a family of algorithms, put each into a separate class, and make their objects interchangeable.

## Structure

- **Strategy**: Declares an interface common to all supported algorithms.
- **ConcreteStrategy**: Implements the algorithm using the Strategy interface.
- **Context**: Maintains a reference to a Strategy object. It may define an interface that lets the strategy access its data.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

class PaymentStrategy {
public:
    virtual ~PaymentStrategy() = default;
    virtual void pay(double amount) const = 0;
};

class CreditCardPayment : public PaymentStrategy {
public:
    CreditCardPayment(const std::string& number) : number_(number) {}
    void pay(double amount) const override {
        std::cout << "Paid $" << amount << " with credit card " << number_ << "\n";
    }
private:
    std::string number_;
};

class PayPalPayment : public PaymentStrategy {
public:
    PayPalPayment(const std::string& email) : email_(email) {}
    void pay(double amount) const override {
        std::cout << "Paid $" << amount << " via PayPal (" << email_ << ")\n";
    }
private:
    std::string email_;
};

class CashPayment : public PaymentStrategy {
public:
    void pay(double amount) const override {
        std::cout << "Paid $" << amount << " in cash.\n";
    }
};

class ShoppingCart {
public:
    void setPaymentStrategy(std::shared_ptr<PaymentStrategy> strategy) {
        strategy_ = std::move(strategy);
    }

    void addItem(double price) { total_ += price; }

    void checkout() const {
        if (strategy_) {
            strategy_->pay(total_);
        } else {
            std::cout << "No payment method selected.\n";
        }
    }

private:
    double total_ = 0.0;
    std::shared_ptr<PaymentStrategy> strategy_;
};

int main() {
    ShoppingCart cart;
    cart.addItem(19.99);
    cart.addItem(5.49);

    cart.setPaymentStrategy(std::make_shared<CreditCardPayment>("1234-5678-9012-3456"));
    cart.checkout();

    cart.setPaymentStrategy(std::make_shared<PayPalPayment>("alice@example.com"));
    cart.checkout();

    cart.setPaymentStrategy(std::make_shared<CashPayment>());
    cart.checkout();
}
```

## JavaScript

```js
class CreditCardPayment {
    constructor(number) {
        this.number = number;
    }

    pay(amount) {
        console.log(`Paid $${amount} with credit card ${this.number}`);
    }
}

class PayPalPayment {
    constructor(email) {
        this.email = email;
    }

    pay(amount) {
        console.log(`Paid $${amount} via PayPal (${this.email})`);
    }
}

class CashPayment {
    pay(amount) {
        console.log(`Paid $${amount} in cash.`);
    }
}

class ShoppingCart {
    constructor() {
        this.total = 0;
        this.strategy = null;
    }

    setPaymentStrategy(strategy) {
        this.strategy = strategy;
    }

    addItem(price) {
        this.total += price;
    }

    checkout() {
        if (this.strategy) {
            this.strategy.pay(this.total);
        } else {
            console.log('No payment method selected.');
        }
    }
}

const cart = new ShoppingCart();
cart.addItem(19.99);
cart.addItem(5.49);

cart.setPaymentStrategy(new CreditCardPayment('1234-5678-9012-3456'));
cart.checkout();

cart.setPaymentStrategy(new PayPalPayment('alice@example.com'));
cart.checkout();

cart.setPaymentStrategy(new CashPayment());
cart.checkout();
```

## TypeScript

```ts
interface PaymentStrategy {
    pay(amount: number): void;
}

class CreditCardPayment implements PaymentStrategy {
    constructor(private number: string) {}

    pay(amount: number): void {
        console.log(`Paid $${amount} with credit card ${this.number}`);
    }
}

class PayPalPayment implements PaymentStrategy {
    constructor(private email: string) {}

    pay(amount: number): void {
        console.log(`Paid $${amount} via PayPal (${this.email})`);
    }
}

class CashPayment implements PaymentStrategy {
    pay(amount: number): void {
        console.log(`Paid $${amount} in cash.`);
    }
}

class ShoppingCart {
    private total = 0;
    private strategy: PaymentStrategy | null = null;

    setPaymentStrategy(strategy: PaymentStrategy): void {
        this.strategy = strategy;
    }

    addItem(price: number): void {
        this.total += price;
    }

    checkout(): void {
        if (this.strategy) {
            this.strategy.pay(this.total);
        } else {
            console.log('No payment method selected.');
        }
    }
}

const cart = new ShoppingCart();
cart.addItem(19.99);
cart.addItem(5.49);

cart.setPaymentStrategy(new CreditCardPayment('1234-5678-9012-3456'));
cart.checkout();

cart.setPaymentStrategy(new PayPalPayment('alice@example.com'));
cart.checkout();

cart.setPaymentStrategy(new CashPayment());
cart.checkout();
```
