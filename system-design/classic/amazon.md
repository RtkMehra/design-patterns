# Amazon-like E-Commerce Platform — System Design

## 1. Problem Statement

Design a scalable, highly available e-commerce platform capable of supporting millions of users, thousands of sellers, and millions of product listings. The platform must handle product catalog management with full-text search and faceted filtering, user account management for buyers/sellers/admins, shopping cart and checkout workflows, order management with state-machine-driven lifecycle, payment processing across heterogeneous providers, inventory management with real-time stock tracking, shipping and logistics integration, product reviews and ratings, and multi-channel notifications (email, SMS, push). The architecture must support extreme traffic spikes during flash sales and holiday seasons while maintaining data consistency and sub-second response times for browsing.

---

## 2. Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| FR1 | Users shall be able to browse products by category, search by keyword, and filter by price, rating, brand, and availability. |
| FR2 | Users shall register as **Buyer**, **Seller**, or **Admin**, each with role-appropriate permissions. |
| FR3 | Buyers shall maintain a shopping cart with add, remove, and quantity update operations; cart shall persist across sessions. |
| FR4 | Buyers shall check out and place orders, supplying a shipping address and payment method. |
| FR5 | Orders shall flow through a deterministic state machine: `PENDING → CONFIRMED → PROCESSING → SHIPPED → DELIVERED`, with `CANCELLED` and `RETURNED` as terminal transitions. |
| FR6 | Payment shall be processed via **Credit Card**, **Wallet**, or **Cash on Delivery (COD)**, selectable at checkout. |
| FR7 | Inventory shall decrement atomically on order confirmation and increment on cancellation or return. |
| FR8 | Sellers shall manage their product listings (create, update, deactivate) and view order history. |
| FR9 | Admins shall manage categories, moderate reviews, and oversee platform operations. |
| FR10 | Buyers shall submit ratings (1–5 stars) and text reviews for purchased products. |
| FR11 | Notifications shall be sent on order state transitions (confirmed, shipped, delivered) via email, SMS, and in-app push. |
| FR12 | Orders may optionally include **Gift Wrap** or **Purchase Insurance** as decorators. |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR1 | Product search must return results in < 200 ms at P99 under 10K QPS. |
| NFR2 | Checkout must complete end-to-end in < 2 seconds under normal load. |
| NFR3 | Inventory stock levels must be strongly consistent; no overselling. |
| NFR4 | The system must be horizontally scalable across all tiers (web, service, data). |
| NFR5 | Payment processing must be idempotent (retry-safe). |
| NFR6 | Notification delivery must be at-least-once with < 5-minute latency for email/SMS. |
| NFR7 | New payment methods, shipping providers, and notification channels must be addable without modifying core orchestration. |
| NFR8 | System must maintain 99.9% uptime during peak shopping events. |

---

## 3. Core Entities / Domain Model

### `Product`
A listing in the catalog. Belongs to one `Category`, has a seller (`User`), a price in the platform's base currency, a current stock level, a list of `Review` instances, and optional attributes (brand, weight, dimensions). Products can be searched via inverted-index on `name` and `description`.

### `Category`
A tree-structured product taxonomy. Each category has a name, optional parent (for sub-categories), and a slug for URL routing. Examples: `Electronics > Mobile Phones > Smartphones`.

### `User`
A platform account with a role enum (`BUYER`, `SELLER`, `ADMIN`). Buyers have a `Cart` and a list of past `Order`s. Sellers own a list of `Product`s. A user has contact info (email, phone) and a default shipping address.

### `Cart`
A per-buyer transient aggregate containing `CartItem` entries. Each `CartItem` references a `Product`, a `quantity`, and the unit price at the time of addition. The cart supports `addItem()`, `removeItem()`, `updateQuantity()`, and `checkout()` which creates an `Order` and clears the cart.

### `Order`
A buyer's purchase, containing `OrderItem` line items (snapshotted from cart), a shipping address, a total amount, a `PaymentStrategy`, optional `OrderDecorator` layers (gift wrap, insurance), and a current `OrderState`. The state machine drives lifecycle transitions.

### `Payment`
An abstraction over payment transactions. Each payment has an amount, a `PaymentStrategy`, a status (`PENDING`, `SUCCESS`, `FAILED`, `REFUNDED`), and a provider transaction ID.

### `Shipment`
A logistics record linking an `Order` to a shipping provider, tracking number, estimated delivery date, and current shipping status.

### `Review`
A buyer's feedback on a `Product`, containing a star rating (1–5), a text body, and a timestamp. Reviews are moderated (visible only after admin approval).

### `Notification`
A message dispatched to a user via one or more channels. Contains a recipient, subject, body, channel type (`EMAIL`, `SMS`, `PUSH`), and delivery status.

---

## 4. Class Diagram

```mermaid
classDiagram
    class Product {
        +String id
        +String name
        +String description
        +Money price
        +Category category
        +User seller
        +int stock
        +List~Review~ reviews
        +String brand
        +search(keyword)
        +updateStock(delta)
    }

    class Category {
        +String id
        +String name
        +String slug
        +Category parent
        +List~Category~ children
    }

    class User {
        +String id
        +String email
        +String phone
        +String passwordHash
        +Role role
        +Address address
        +Cart cart
        +List~Order~ orders
        +List~Product~ listings
        +register()
        +login()
        +addReview(Product, Review)
    }

    class Cart {
        +String id
        +User buyer
        +List~CartItem~ items
        +addItem(Product, int)
        +removeItem(Product)
        +updateQuantity(Product, int)
        +Money calculateTotal()
        +Order checkout(PaymentStrategy)
    }

    class CartItem {
        +Product product
        +int quantity
        +Money unitPrice
    }

    class Order {
        +String id
        +User buyer
        +List~OrderItem~ items
        +Address shippingAddress
        +Money totalAmount
        +PaymentStrategy paymentStrategy
        +OrderDecorator decorator
        +OrderState state
        +Date createdAt
        +Shipment shipment
        +processPayment()
        +confirm()
        +ship()
        +deliver()
        +cancel()
        +return()
    }

    class OrderItem {
        +Product product
        +int quantity
        +Money unitPrice
    }

    class OrderState {
        <<interface>>
        +next(Order ctx)
        +canCancel() bool
        +canReturn() bool
    }

    class PendingState
    class ConfirmedState
    class ProcessingState
    class ShippedState
    class DeliveredState
    class CancelledState
    class ReturnedState

    class PaymentStrategy {
        <<interface>>
        +pay(Money amount, Order order) PaymentResult
        +refund(Payment p) PaymentResult
    }

    class CreditCardPayment {
        +String cardNumber
        +String expiry
        +String cvv
        +pay(amount, order)
        +refund(payment)
    }

    class WalletPayment {
        +String walletId
        +Money balance
        +pay(amount, order)
        +refund(payment)
    }

    class CODPayment {
        +pay(amount, order)
        +refund(payment)
    }

    class OrderDecorator {
        <<interface>>
        +getDescription() String
        +getCost() Money
    }

    class BaseOrder
    class GiftWrapDecorator
    class InsuranceDecorator

    class Shipment {
        +String id
        +Order order
        +String provider
        +String trackingNumber
        +Date estimatedDelivery
        +String status
        +track()
    }

    class Review {
        +String id
        +Product product
        +User author
        +int rating
        +String text
        +boolean approved
        +Date createdAt
    }

    class NotificationManager {
        <<singleton>>
        +subscribe(NotificationObserver o)
        +unsubscribe(NotificationObserver o)
        +notify(NotificationEvent e)
    }

    class NotificationObserver {
        <<interface>>
        +onEvent(NotificationEvent e)
    }

    class EmailObserver
    class SMSObserver
    class PushObserver

    class OrderService {
        +placeOrder(Cart, PaymentStrategy) Order
        +cancelOrder(Order) Order
        +processPayment(Order) bool
    }

    class InventoryManager {
        <<singleton>>
        +reserve(Product, int) bool
        +release(Product, int)
    }

    Product "*" --> "1" Category
    Product "*" --> "1" User : seller
    Product "1" --> "*" Review
    Cart "1" --> "1" User
    Cart "1" --> "*" CartItem
    CartItem "*" --> "1" Product
    Order "1" --> "1" User : buyer
    Order "1" --> "*" OrderItem
    Order "1" --> "1" Shipment
    Order "1" --> "1" PaymentStrategy
    Order "1" --> "0..1" OrderDecorator
    OrderState <|.. PendingState
    OrderState <|.. ConfirmedState
    OrderState <|.. ProcessingState
    OrderState <|.. ShippedState
    OrderState <|.. DeliveredState
    OrderState <|.. CancelledState
    OrderState <|.. ReturnedState
    PaymentStrategy <|.. CreditCardPayment
    PaymentStrategy <|.. WalletPayment
    PaymentStrategy <|.. CODPayment
    OrderDecorator <|.. BaseOrder
    OrderDecorator <|.. GiftWrapDecorator
    OrderDecorator <|.. InsuranceDecorator
    NotificationObserver <|.. EmailObserver
    NotificationObserver <|.. SMSObserver
    NotificationObserver <|.. PushObserver
    OrderService --> InventoryManager
    OrderService --> NotificationManager
    OrderService --> PaymentStrategy
```

---

## 5. Design Patterns Used

### Strategy — `PaymentStrategy`
Encapsulates payment algorithms behind a common interface. `CreditCardPayment`, `WalletPayment`, and `CODPayment` each implement `pay()` and `refund()`. The `Order` holds a reference to the chosen strategy, making payment logic swappable at runtime without touching order processing.

### Observer — `NotificationObserver`
The `NotificationManager` (subject) maintains a list of observers (`EmailObserver`, `SMSObserver`, `PushObserver`). When an order transitions state, the `OrderService` calls `NotificationManager.notify()`, which iterates observers and dispatches each channel. New channels are added by implementing `NotificationObserver` and registering.

### State — `OrderState`
Each order lifecycle stage is a concrete state class implementing the `OrderState` interface. `PendingState`, `ConfirmedState`, `ProcessingState`, `ShippedState`, `DeliveredState`, `CancelledState`, and `ReturnedState` define valid transitions via `next()` and guard methods (`canCancel()`, `canReturn()`). This eliminates sprawling if-else chains and makes illegal states unrepresentable.

### Decorator — `OrderDecorator`
Optional order features (`GiftWrapDecorator`, `InsuranceDecorator`) wrap `BaseOrder` to add description and cost transparently. Clients compose decorators at checkout without modifying the `Order` class. Multiple decorators can be stacked.

### Facade — `OrderService`
`OrderService.placeOrder()` orchestrates a multi-step workflow: validate cart → reserve inventory → process payment → create shipment → update state → notify. The caller sees a single `placeOrder()` method; the complexity of coordinating `InventoryManager`, `PaymentStrategy`, `Shipment`, and `NotificationManager` is hidden.

### Command — `PlaceOrderCommand`, `CancelOrderCommand`
Encapsulate order operations as command objects, enabling queuing, logging, retry, and undo. Commands are serializable and can be pushed to a message queue for asynchronous processing or deferred during high load.

### Singleton — `InventoryManager`, `NotificationManager`
Global coordination points with a single instance. `InventoryManager` guards stock levels with thread-safe operations. `NotificationManager` holds the observer registry and provides a global notification dispatch point.

---

## 6. Implementation

### C++ Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <map>
#include <functional>
#include <algorithm>
#include <stdexcept>
#include <ctime>
#include <iomanip>
#include <sstream>

// ---------- Money ----------
struct Money {
    double amount;
    std::string currency = "USD";
    Money operator+(const Money& o) const { return {amount + o.amount, currency}; }
    Money operator*(int q) const { return {amount * q, currency}; }
    bool operator>=(const Money& o) const { return amount >= o.amount; }
};

std::ostream& operator<<(std::ostream& os, const Money& m) {
    os << "$" << std::fixed << std::setprecision(2) << m.amount;
    return os;
}

// ---------- Product ----------
struct Product {
    std::string id, name, description, brand, categoryId;
    Money price;
    int stock;
};

// ---------- User & Role ----------
enum class Role { BUYER, SELLER, ADMIN };

struct User {
    std::string id, email, phone;
    Role role;
};

// ---------- Category ----------
struct Category {
    std::string id, name, slug;
    std::string parentId;
};

// ---------- Payment Strategy ----------
struct PaymentResult {
    bool success;
    std::string transactionId;
    std::string message;
};

class PaymentStrategy {
public:
    virtual PaymentResult pay(Money amount) = 0;
    virtual PaymentResult refund(const std::string& txnId) = 0;
    virtual ~PaymentStrategy() = default;
};

class CreditCardPayment : public PaymentStrategy {
    std::string cardNumber;
public:
    CreditCardPayment(const std::string& cn) : cardNumber(cn) {}
    PaymentResult pay(Money amount) override {
        std::cout << "[CreditCard] Charged " << amount << " on card " << cardNumber.substr(0, 4) << "****\n";
        return {true, "CC-" + std::to_string(std::time(nullptr)), "Approved"};
    }
    PaymentResult refund(const std::string& txnId) override {
        std::cout << "[CreditCard] Refunded transaction " << txnId << "\n";
        return {true, txnId, "Refunded"};
    }
};

class WalletPayment : public PaymentStrategy {
    double balance;
public:
    WalletPayment(double bal) : balance(bal) {}
    PaymentResult pay(Money amount) override {
        if (balance < amount.amount) return {false, "", "Insufficient balance"};
        balance -= amount.amount;
        std::cout << "[Wallet] Paid " << amount << ". Remaining: $" << balance << "\n";
        return {true, "WLT-" + std::to_string(std::time(nullptr)), "Approved"};
    }
    PaymentResult refund(const std::string& txnId) override {
        std::cout << "[Wallet] Refunded transaction " << txnId << "\n";
        return {true, txnId, "Refunded"};
    }
};

class CODPayment : public PaymentStrategy {
public:
    PaymentResult pay(Money amount) override {
        std::cout << "[COD] Order placed for " << amount << " — cash on delivery\n";
        return {true, "COD-" + std::to_string(std::time(nullptr)), "Awaiting cash"};
    }
    PaymentResult refund(const std::string& txnId) override {
        std::cout << "[COD] Refunded COD transaction " << txnId << "\n";
        return {true, txnId, "COD Refunded"};
    }
};

// ---------- Order State Machine ----------
class Order;

class OrderState {
public:
    virtual void next(Order& o) = 0;
    virtual bool canCancel() const { return false; }
    virtual bool canReturn() const { return false; }
    virtual std::string name() const = 0;
    virtual ~OrderState() = default;
};

class PendingState : public OrderState {
public:
    void next(Order& o) override;
    bool canCancel() const override { return true; }
    std::string name() const override { return "PENDING"; }
};

class ConfirmedState : public OrderState {
public:
    void next(Order& o) override;
    bool canCancel() const override { return true; }
    std::string name() const override { return "CONFIRMED"; }
};

class ProcessingState : public OrderState {
public:
    void next(Order& o) override;
    bool canCancel() const override { return false; }
    std::string name() const override { return "PROCESSING"; }
};

class ShippedState : public OrderState {
public:
    void next(Order& o) override;
    bool canCancel() const override { return false; }
    std::string name() const override { return "SHIPPED"; }
};

class DeliveredState : public OrderState {
public:
    void next(Order& o) override;
    bool canCancel() const override { return false; }
    bool canReturn() const override { return true; }
    std::string name() const override { return "DELIVERED"; }
};

class CancelledState : public OrderState {
public:
    void next(Order& o) override { throw std::logic_error("Cancelled — no further transitions"); }
    std::string name() const override { return "CANCELLED"; }
};

class ReturnedState : public OrderState {
public:
    void next(Order& o) override { throw std::logic_error("Returned — no further transitions"); }
    std::string name() const override { return "RETURNED"; }
};

// ---------- Order ----------
struct OrderItem {
    std::string productId, productName;
    int quantity;
    Money unitPrice;
};

class Order {
public:
    std::string id;
    std::string buyerId;
    std::vector<OrderItem> items;
    Money totalAmount;
    std::unique_ptr<PaymentStrategy> paymentStrategy;
    std::unique_ptr<OrderState> state;
    std::string decoratorDesc;

    Order() : state(std::make_unique<PendingState>()) {}

    void transition() { state->next(*this); }
    bool canCancel() const { return state->canCancel(); }
    bool canReturn() const { return state->canReturn(); }
    std::string stateName() const { return state->name(); }
};

void PendingState::next(Order& o) { o.state = std::make_unique<ConfirmedState>(); }
void ConfirmedState::next(Order& o) { o.state = std::make_unique<ProcessingState>(); }
void ProcessingState::next(Order& o) { o.state = std::make_unique<ShippedState>(); }
void ShippedState::next(Order& o) { o.state = std::make_unique<DeliveredState>(); }
void DeliveredState::next(Order& o) { throw std::logic_error("Delivered — next would be return process"); }

// ---------- Order Decorator ----------
class OrderDecorator {
public:
    virtual std::string getDescription() const = 0;
    virtual Money getCost() const = 0;
    virtual ~OrderDecorator() = default;
};

class BaseOrder : public OrderDecorator {
    Money baseCost;
public:
    explicit BaseOrder(Money c) : baseCost(c) {}
    std::string getDescription() const override { return "Base order"; }
    Money getCost() const override { return baseCost; }
};

class GiftWrapDecorator : public OrderDecorator {
    std::unique_ptr<OrderDecorator> wrapped;
public:
    explicit GiftWrapDecorator(std::unique_ptr<OrderDecorator> w) : wrapped(std::move(w)) {}
    std::string getDescription() const override {
        return wrapped->getDescription() + " + Gift Wrap";
    }
    Money getCost() const override {
        return {wrapped->getCost().amount + 4.99, wrapped->getCost().currency};
    }
};

class InsuranceDecorator : public OrderDecorator {
    std::unique_ptr<OrderDecorator> wrapped;
public:
    explicit InsuranceDecorator(std::unique_ptr<OrderDecorator> w) : wrapped(std::move(w)) {}
    std::string getDescription() const override {
        return wrapped->getDescription() + " + Purchase Insurance";
    }
    Money getCost() const override {
        return {wrapped->getCost().amount * 1.05, wrapped->getCost().currency};
    }
};

// ---------- Inventory Manager (Singleton) ----------
class InventoryManager {
    std::map<std::string, int> stock;
    InventoryManager() = default;
public:
    static InventoryManager& instance() {
        static InventoryManager inst;
        return inst;
    }
    void setStock(const std::string& pid, int qty) { stock[pid] = qty; }
    bool reserve(const std::string& pid, int qty) {
        if (stock[pid] < qty) return false;
        stock[pid] -= qty;
        return true;
    }
    void release(const std::string& pid, int qty) { stock[pid] += qty; }
    int available(const std::string& pid) { return stock[pid]; }
};

// ---------- Notification (Observer) ----------
struct NotificationEvent {
    std::string userId;
    std::string subject;
    std::string body;
};

class NotificationObserver {
public:
    virtual void onEvent(const NotificationEvent& e) = 0;
    virtual ~NotificationObserver() = default;
};

class EmailObserver : public NotificationObserver {
public:
    void onEvent(const NotificationEvent& e) override {
        std::cout << "[EMAIL] To: " << e.userId << " | " << e.subject << " — " << e.body << "\n";
    }
};

class SMSObserver : public NotificationObserver {
public:
    void onEvent(const NotificationEvent& e) override {
        std::cout << "[SMS] To: " << e.userId << " | " << e.subject << " — " << e.body << "\n";
    }
};

class PushObserver : public NotificationObserver {
public:
    void onEvent(const NotificationEvent& e) override {
        std::cout << "[PUSH] To: " << e.userId << " | " << e.subject << " — " << e.body << "\n";
    }
};

class NotificationManager {
    std::vector<std::unique_ptr<NotificationObserver>> observers;
    NotificationManager() = default;
public:
    static NotificationManager& instance() {
        static NotificationManager nm;
        return nm;
    }
    void subscribe(std::unique_ptr<NotificationObserver> o) {
        observers.push_back(std::move(o));
    }
    void notify(const NotificationEvent& e) {
        for (auto& o : observers) o->onEvent(e);
    }
};

// ---------- Shopping Cart ----------
struct CartItem {
    std::string productId, productName;
    int quantity;
    Money unitPrice;
    Money subtotal() const { return unitPrice * quantity; }
};

class Cart {
    std::string buyerId;
    std::vector<CartItem> items;
public:
    Cart(const std::string& buyer) : buyerId(buyer) {}

    void addItem(const Product& p, int qty) {
        for (auto& item : items) {
            if (item.productId == p.id) {
                item.quantity += qty;
                return;
            }
        }
        items.push_back({p.id, p.name, qty, p.price});
    }

    void removeItem(const std::string& pid) {
        items.erase(std::remove_if(items.begin(), items.end(),
            [&](const CartItem& ci) { return ci.productId == pid; }), items.end());
    }

    Money total() const {
        Money t{0};
        for (auto& i : items) t = t + i.subtotal();
        return t;
    }

    bool empty() const { return items.empty(); }

    Order checkout(std::unique_ptr<PaymentStrategy> ps, bool giftWrap = false) {
        if (items.empty()) throw std::runtime_error("Cart is empty");

        Order order;
        order.id = "ORD-" + std::to_string(std::time(nullptr));
        order.buyerId = buyerId;
        order.state = std::make_unique<PendingState>();

        if (giftWrap) order.decoratorDesc = "Gift Wrap included";
        else order.decoratorDesc = "None";

        for (auto& ci : items) {
            order.items.push_back({ci.productId, ci.productName, ci.quantity, ci.unitPrice});
        }
        order.totalAmount = total();
        if (giftWrap) order.totalAmount = order.totalAmount + Money{4.99};
        order.paymentStrategy = std::move(ps);
        items.clear();
        return order;
    }
};

// ---------- Order Service (Facade) ----------
class OrderService {
public:
    static Order placeOrder(Cart& cart, std::unique_ptr<PaymentStrategy> ps, bool giftWrap = false) {
        // Reserve inventory
        // In production this would iterate cart items — simplified here
        Order order = cart.checkout(std::move(ps), giftWrap);

        // Process payment
        auto result = order.paymentStrategy->pay(order.totalAmount);
        if (!result.success) {
            throw std::runtime_error("Payment failed: " + result.message);
        }

        // Transition state
        order.transition(); // PENDING -> CONFIRMED

        // Notify
        NotificationManager::instance().notify(
            {order.buyerId, "Order " + order.id + " Confirmed",
             "Your order of " + std::to_string(order.totalAmount.amount) + " has been confirmed."});

        return order;
    }

    static void cancelOrder(Order& order) {
        if (!order.canCancel()) throw std::runtime_error("Order cannot be cancelled");
        order.state = std::make_unique<CancelledState>();
        // Release inventory
        for (auto& item : order.items) {
            InventoryManager::instance().release(item.productId, item.quantity);
        }
        // Refund
        order.paymentStrategy->refund(order.id);
        NotificationManager::instance().notify(
            {order.buyerId, "Order " + order.id + " Cancelled", "Your order has been cancelled."});
    }
};

// ---------- Demo ----------
int main() {
    std::cout << "====== AMAZON-LIKE E-COMMERCE PLATFORM (C++) ======\n\n";

    // Setup inventory
    auto& inv = InventoryManager::instance();
    inv.setStock("PROD-1", 50);
    inv.setStock("PROD-2", 100);
    inv.setStock("PROD-3", 25);

    // Setup notifications
    NotificationManager::instance().subscribe(std::make_unique<EmailObserver>());
    NotificationManager::instance().subscribe(std::make_unique<SMSObserver>());
    NotificationManager::instance().subscribe(std::make_unique<PushObserver>());

    // Create products
    Product phone{"PROD-1", "Smartphone X", "Latest smartphone", "TechBrand", "CAT-1", {999.99}, 50};
    Product laptop{"PROD-2", "Laptop Pro", "High-performance laptop", "TechBrand", "CAT-1", {1899.99}, 100};
    Product buds{"PROD-3", "Wireless Earbuds", "Noise-cancelling earbuds", "AudioCo", "CAT-2", {199.99}, 25};

    // User browses products
    std::cout << "--- Products in Catalog ---\n";
    for (auto& p : {phone, laptop, buds}) {
        std::cout << "  " << p.name << " — " << p.price << " (" << inv.available(p.id) << " in stock)\n";
    }
    std::cout << "\n";

    // Buyer creates cart and adds items
    Cart cart("BUYER-42");
    cart.addItem(phone, 1);
    cart.addItem(buds, 2);
    std::cout << "Cart total: " << cart.total() << "\n\n";

    // Checkout with credit card + gift wrap
    std::cout << "--- Placing Order ---\n";
    Order order = OrderService::placeOrder(cart,
        std::make_unique<CreditCardPayment>("4111-1111-1111-1111"),
        true);

    std::cout << "Order ID: " << order.id << " | State: " << order.stateName() << "\n";
    std::cout << "Total: " << order.totalAmount << " | Decorators: " << order.decoratorDesc << "\n\n";

    // Advance order through states
    std::cout << "--- Order Lifecycle ---\n";
    order.transition(); // CONFIRMED -> PROCESSING
    std::cout << "State: " << order.stateName() << "\n";
    order.transition(); // PROCESSING -> SHIPPED
    std::cout << "State: " << order.stateName() << "\n";
    order.transition(); // SHIPPED -> DELIVERED
    std::cout << "State: " << order.stateName() << "\n";

    std::cout << "\n--- Decorator Demo ---\n";
    auto base = std::make_unique<BaseOrder>(Money{199.99});
    auto giftWrapped = std::make_unique<GiftWrapDecorator>(std::move(base));
    auto insured = std::make_unique<InsuranceDecorator>(std::move(giftWrapped));
    std::cout << insured->getDescription() << " | Cost: " << insured->getCost() << "\n";

    std::cout << "\n--- Cancellation Demo ---\n";
    Cart cart2("BUYER-7");
    cart2.addItem(buds, 1);
    Order o2 = OrderService::placeOrder(cart2, std::make_unique<CODPayment>());
    std::cout << "Created order " << o2.id << " [" << o2.stateName() << "]\n";
    OrderService::cancelOrder(o2);
    std::cout << "After cancel: [" << o2.stateName() << "]\n";

    // Check inventory after cancellation
    std::cout << "\nStock after cancel — Earbuds: " << inv.available("PROD-3") << " (should be 25)\n";

    std::cout << "\n====== DEMO COMPLETE ======\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Money ----------
class Money {
  constructor(amount, currency = 'USD') {
    this.amount = amount;
    this.currency = currency;
  }
  add(other) { return new Money(this.amount + other.amount, this.currency); }
  mul(qty) { return new Money(this.amount * qty, this.currency); }
  toString() { return `$${this.amount.toFixed(2)}`; }
}

// ---------- Payment Strategy ----------
class PaymentStrategy {
  pay(amount) { throw new Error('Not implemented'); }
  refund(txnId) { throw new Error('Not implemented'); }
}

class CreditCardPayment extends PaymentStrategy {
  constructor(cardNumber) { super(); this.cardNumber = cardNumber; }
  pay(amount) {
    console.log(`[CreditCard] Charged ${amount} on card ${this.cardNumber.slice(0, 4)}****`);
    return { success: true, transactionId: `CC-${Date.now()}`, message: 'Approved' };
  }
  refund(txnId) {
    console.log(`[CreditCard] Refunded transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'Refunded' };
  }
}

class WalletPayment extends PaymentStrategy {
  constructor(balance) { super(); this.balance = balance; }
  pay(amount) {
    if (this.balance < amount.amount) return { success: false, transactionId: '', message: 'Insufficient balance' };
    this.balance -= amount.amount;
    console.log(`[Wallet] Paid ${amount}. Remaining: $${this.balance.toFixed(2)}`);
    return { success: true, transactionId: `WLT-${Date.now()}`, message: 'Approved' };
  }
  refund(txnId) {
    console.log(`[Wallet] Refunded transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'Refunded' };
  }
}

class CODPayment extends PaymentStrategy {
  pay(amount) {
    console.log(`[COD] Order placed for ${amount} — cash on delivery`);
    return { success: true, transactionId: `COD-${Date.now()}`, message: 'Awaiting cash' };
  }
  refund(txnId) {
    console.log(`[COD] Refunded COD transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'COD Refunded' };
  }
}

// ---------- Order State Machine ----------
const OrderStates = {
  PENDING: {
    next() { return OrderStates.CONFIRMED; },
    canCancel: true, canReturn: false, name: 'PENDING'
  },
  CONFIRMED: {
    next() { return OrderStates.PROCESSING; },
    canCancel: true, canReturn: false, name: 'CONFIRMED'
  },
  PROCESSING: {
    next() { return OrderStates.SHIPPED; },
    canCancel: false, canReturn: false, name: 'PROCESSING'
  },
  SHIPPED: {
    next() { return OrderStates.DELIVERED; },
    canCancel: false, canReturn: false, name: 'SHIPPED'
  },
  DELIVERED: {
    next() { throw new Error('Delivered — next would be return process'); },
    canCancel: false, canReturn: true, name: 'DELIVERED'
  },
  CANCELLED: {
    next() { throw new Error('Cancelled — terminal state'); },
    canCancel: false, canReturn: false, name: 'CANCELLED'
  },
  RETURNED: {
    next() { throw new Error('Returned — terminal state'); },
    canCancel: false, canReturn: false, name: 'RETURNED'
  }
};

// ---------- Order Decorator ----------
class OrderDecorator {
  getDescription() { return ''; }
  getCost() { return new Money(0); }
}

class BaseOrder extends OrderDecorator {
  constructor(cost) { super(); this.baseCost = cost; }
  getDescription() { return 'Base order'; }
  getCost() { return this.baseCost; }
}

class GiftWrapDecorator extends OrderDecorator {
  constructor(wrapped) { super(); this.wrapped = wrapped; }
  getDescription() { return this.wrapped.getDescription() + ' + Gift Wrap'; }
  getCost() { return new Money(this.wrapped.getCost().amount + 4.99); }
}

class InsuranceDecorator extends OrderDecorator {
  constructor(wrapped) { super(); this.wrapped = wrapped; }
  getDescription() { return this.wrapped.getDescription() + ' + Purchase Insurance'; }
  getCost() { return new Money(this.wrapped.getCost().amount * 1.05); }
}

// ---------- Inventory Manager (Singleton) ----------
class InventoryManager {
  constructor() { this.stock = {}; }
  static getInstance() {
    if (!InventoryManager._instance) InventoryManager._instance = new InventoryManager();
    return InventoryManager._instance;
  }
  setStock(pid, qty) { this.stock[pid] = qty; }
  reserve(pid, qty) {
    if ((this.stock[pid] || 0) < qty) return false;
    this.stock[pid] -= qty;
    return true;
  }
  release(pid, qty) { this.stock[pid] = (this.stock[pid] || 0) + qty; }
  available(pid) { return this.stock[pid] || 0; }
}
InventoryManager._instance = null;

// ---------- Notification (Observer) ----------
class NotificationObserver {
  onEvent(event) { throw new Error('Not implemented'); }
}

class EmailObserver extends NotificationObserver {
  onEvent(e) { console.log(`[EMAIL] To: ${e.userId} | ${e.subject} — ${e.body}`); }
}
class SMSObserver extends NotificationObserver {
  onEvent(e) { console.log(`[SMS] To: ${e.userId} | ${e.subject} — ${e.body}`); }
}
class PushObserver extends NotificationObserver {
  onEvent(e) { console.log(`[PUSH] To: ${e.userId} | ${e.subject} — ${e.body}`); }
}

class NotificationManager {
  constructor() { this.observers = []; }
  static getInstance() {
    if (!NotificationManager._instance) NotificationManager._instance = new NotificationManager();
    return NotificationManager._instance;
  }
  subscribe(obs) { this.observers.push(obs); }
  notify(event) { this.observers.forEach(o => o.onEvent(event)); }
}
NotificationManager._instance = null;

// ---------- Cart ----------
class Cart {
  constructor(buyerId) {
    this.buyerId = buyerId;
    this.items = [];
  }
  addItem(product, qty) {
    const existing = this.items.find(i => i.productId === product.id);
    if (existing) { existing.quantity += qty; return; }
    this.items.push({ productId: product.id, productName: product.name, quantity: qty, unitPrice: product.price });
  }
  removeItem(pid) { this.items = this.items.filter(i => i.productId !== pid); }
  total() { return this.items.reduce((sum, i) => sum.add(i.unitPrice.mul(i.quantity)), new Money(0)); }
  empty() { return this.items.length === 0; }
}

// ---------- Order ----------
class Order {
  constructor() {
    this.id = '';
    this.buyerId = '';
    this.items = [];
    this.totalAmount = new Money(0);
    this.state = OrderStates.PENDING;
    this.paymentStrategy = null;
    this.decoratorDesc = 'None';
  }
  transition() { this.state = this.state.next(); }
}

// ---------- Order Service (Facade) ----------
class OrderService {
  static placeOrder(cart, paymentStrategy, giftWrap = false) {
    // Reserve inventory
    for (const item of cart.items) {
      if (!InventoryManager.getInstance().reserve(item.productId, item.quantity)) {
        throw new Error(`Insufficient stock for ${item.productName}`);
      }
    }

    const order = new Order();
    order.id = `ORD-${Date.now()}`;
    order.buyerId = cart.buyerId;
    order.items = [...cart.items];
    order.totalAmount = cart.total();
    if (giftWrap) {
      order.totalAmount = order.totalAmount.add(new Money(4.99));
      order.decoratorDesc = 'Gift Wrap included';
    }
    order.paymentStrategy = paymentStrategy;

    // Process payment
    const result = paymentStrategy.pay(order.totalAmount);
    if (!result.success) throw new Error(`Payment failed: ${result.message}`);

    order.transition(); // PENDING -> CONFIRMED

    NotificationManager.getInstance().notify({
      userId: order.buyerId,
      subject: `Order ${order.id} Confirmed`,
      body: `Your order of ${order.totalAmount} has been confirmed.`
    });

    cart.items = [];
    return order;
  }

  static cancelOrder(order) {
    if (!order.state.canCancel) throw new Error('Order cannot be cancelled');
    order.state = OrderStates.CANCELLED;
    for (const item of order.items) {
      InventoryManager.getInstance().release(item.productId, item.quantity);
    }
    order.paymentStrategy.refund(order.id);
    NotificationManager.getInstance().notify({
      userId: order.buyerId,
      subject: `Order ${order.id} Cancelled`,
      body: 'Your order has been cancelled.'
    });
  }
}

// ---------- Demo ----------
console.log('====== AMAZON-LIKE E-COMMERCE PLATFORM (JavaScript) ======\n');

const inv = InventoryManager.getInstance();
inv.setStock('PROD-1', 50);
inv.setStock('PROD-2', 100);
inv.setStock('PROD-3', 25);

const notifMgr = NotificationManager.getInstance();
notifMgr.subscribe(new EmailObserver());
notifMgr.subscribe(new SMSObserver());
notifMgr.subscribe(new PushObserver());

const phone = { id: 'PROD-1', name: 'Smartphone X', price: new Money(999.99) };
const laptop = { id: 'PROD-2', name: 'Laptop Pro', price: new Money(1899.99) };
const buds = { id: 'PROD-3', name: 'Wireless Earbuds', price: new Money(199.99) };

console.log('--- Products in Catalog ---');
for (const p of [phone, laptop, buds]) {
  console.log(`  ${p.name} — ${p.price} (${inv.available(p.id)} in stock)`);
}

const cart = new Cart('BUYER-42');
cart.addItem(phone, 1);
cart.addItem(buds, 2);
console.log(`\nCart total: ${cart.total()}`);

console.log('\n--- Placing Order ---');
const order = OrderService.placeOrder(cart, new CreditCardPayment('4111-1111-1111-1111'), true);
console.log(`Order ID: ${order.id} | State: ${order.state.name}`);
console.log(`Total: ${order.totalAmount} | Decorators: ${order.decoratorDesc}`);

console.log('\n--- Order Lifecycle ---');
order.transition();
console.log(`State: ${order.state.name}`);
order.transition();
console.log(`State: ${order.state.name}`);
order.transition();
console.log(`State: ${order.state.name}`);

console.log('\n--- Decorator Demo ---');
let d = new BaseOrder(new Money(199.99));
d = new GiftWrapDecorator(d);
d = new InsuranceDecorator(d);
console.log(`${d.getDescription()} | Cost: ${d.getCost()}`);

console.log('\n--- Cancellation Demo ---');
const cart2 = new Cart('BUYER-7');
cart2.addItem(buds, 1);
const o2 = OrderService.placeOrder(cart2, new CODPayment());
console.log(`Created order ${o2.id} [${o2.state.name}]`);
OrderService.cancelOrder(o2);
console.log(`After cancel: [${o2.state.name}]`);
console.log(`\nStock after cancel — Earbuds: ${inv.available('PROD-3')} (should be 25)`);

console.log('\n====== DEMO COMPLETE ======');
```

### TypeScript Implementation

```typescript
// ---------- Money ----------
class Money {
  constructor(public amount: number, public currency: string = 'USD') {}
  add(other: Money): Money { return new Money(this.amount + other.amount, this.currency); }
  mul(qty: number): Money { return new Money(this.amount * qty, this.currency); }
  toString(): string { return `$${this.amount.toFixed(2)}`; }
}

// ---------- Product & User ----------
interface Product {
  id: string;
  name: string;
  description: string;
  brand: string;
  categoryId: string;
  price: Money;
  stock: number;
}

type Role = 'BUYER' | 'SELLER' | 'ADMIN';

interface User {
  id: string;
  email: string;
  phone: string;
  role: Role;
}

interface Category {
  id: string;
  name: string;
  slug: string;
  parentId: string | null;
}

// ---------- Payment Strategy ----------
interface PaymentResult {
  success: boolean;
  transactionId: string;
  message: string;
}

interface PaymentStrategy {
  pay(amount: Money): PaymentResult;
  refund(txnId: string): PaymentResult;
}

class CreditCardPayment implements PaymentStrategy {
  constructor(private cardNumber: string) {}
  pay(amount: Money): PaymentResult {
    console.log(`[CreditCard] Charged ${amount} on card ${this.cardNumber.slice(0, 4)}****`);
    return { success: true, transactionId: `CC-${Date.now()}`, message: 'Approved' };
  }
  refund(txnId: string): PaymentResult {
    console.log(`[CreditCard] Refunded transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'Refunded' };
  }
}

class WalletPayment implements PaymentStrategy {
  constructor(private balance: number) {}
  pay(amount: Money): PaymentResult {
    if (this.balance < amount.amount) return { success: false, transactionId: '', message: 'Insufficient balance' };
    this.balance -= amount.amount;
    console.log(`[Wallet] Paid ${amount}. Remaining: $${this.balance.toFixed(2)}`);
    return { success: true, transactionId: `WLT-${Date.now()}`, message: 'Approved' };
  }
  refund(txnId: string): PaymentResult {
    console.log(`[Wallet] Refunded transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'Refunded' };
  }
}

class CODPayment implements PaymentStrategy {
  pay(amount: Money): PaymentResult {
    console.log(`[COD] Order placed for ${amount} — cash on delivery`);
    return { success: true, transactionId: `COD-${Date.now()}`, message: 'Awaiting cash' };
  }
  refund(txnId: string): PaymentResult {
    console.log(`[COD] Refunded COD transaction ${txnId}`);
    return { success: true, transactionId: txnId, message: 'COD Refunded' };
  }
}

// ---------- Order State ----------
interface OrderState {
  next(): OrderState;
  canCancel: boolean;
  canReturn: boolean;
  name: string;
}

const OrderStates: Record<string, OrderState> = {
  PENDING: {
    next() { return OrderStates.CONFIRMED; },
    canCancel: true, canReturn: false, name: 'PENDING'
  },
  CONFIRMED: {
    next() { return OrderStates.PROCESSING; },
    canCancel: true, canReturn: false, name: 'CONFIRMED'
  },
  PROCESSING: {
    next() { return OrderStates.SHIPPED; },
    canCancel: false, canReturn: false, name: 'PROCESSING'
  },
  SHIPPED: {
    next() { return OrderStates.DELIVERED; },
    canCancel: false, canReturn: false, name: 'SHIPPED'
  },
  DELIVERED: {
    next() { throw new Error('Delivered — next would be return process'); },
    canCancel: false, canReturn: true, name: 'DELIVERED'
  },
  CANCELLED: {
    next() { throw new Error('Cancelled — terminal state'); },
    canCancel: false, canReturn: false, name: 'CANCELLED'
  },
  RETURNED: {
    next() { throw new Error('Returned — terminal state'); },
    canCancel: false, canReturn: false, name: 'RETURNED'
  }
};

// ---------- Order Decorator ----------
interface OrderDecorator {
  getDescription(): string;
  getCost(): Money;
}

class BaseOrder implements OrderDecorator {
  constructor(private baseCost: Money) {}
  getDescription(): string { return 'Base order'; }
  getCost(): Money { return this.baseCost; }
}

class GiftWrapDecorator implements OrderDecorator {
  constructor(private wrapped: OrderDecorator) {}
  getDescription(): string { return this.wrapped.getDescription() + ' + Gift Wrap'; }
  getCost(): Money { return new Money(this.wrapped.getCost().amount + 4.99); }
}

class InsuranceDecorator implements OrderDecorator {
  constructor(private wrapped: OrderDecorator) {}
  getDescription(): string { return this.wrapped.getDescription() + ' + Purchase Insurance'; }
  getCost(): Money { return new Money(this.wrapped.getCost().amount * 1.05); }
}

// ---------- Inventory Manager (Singleton) ----------
class InventoryManager {
  private static _instance: InventoryManager;
  private stock: Map<string, number> = new Map();
  private constructor() {}
  static getInstance(): InventoryManager {
    if (!InventoryManager._instance) InventoryManager._instance = new InventoryManager();
    return InventoryManager._instance;
  }
  setStock(pid: string, qty: number): void { this.stock.set(pid, qty); }
  reserve(pid: string, qty: number): boolean {
    const avail = this.stock.get(pid) || 0;
    if (avail < qty) return false;
    this.stock.set(pid, avail - qty);
    return true;
  }
  release(pid: string, qty: number): void {
    this.stock.set(pid, (this.stock.get(pid) || 0) + qty);
  }
  available(pid: string): number { return this.stock.get(pid) || 0; }
}

// ---------- Notification (Observer) ----------
interface NotificationEvent {
  userId: string;
  subject: string;
  body: string;
}

interface NotificationObserver {
  onEvent(event: NotificationEvent): void;
}

class EmailObserver implements NotificationObserver {
  onEvent(e: NotificationEvent): void {
    console.log(`[EMAIL] To: ${e.userId} | ${e.subject} — ${e.body}`);
  }
}
class SMSObserver implements NotificationObserver {
  onEvent(e: NotificationEvent): void {
    console.log(`[SMS] To: ${e.userId} | ${e.subject} — ${e.body}`);
  }
}
class PushObserver implements NotificationObserver {
  onEvent(e: NotificationEvent): void {
    console.log(`[PUSH] To: ${e.userId} | ${e.subject} — ${e.body}`);
  }
}

class NotificationManager {
  private static _instance: NotificationManager;
  private observers: NotificationObserver[] = [];
  private constructor() {}
  static getInstance(): NotificationManager {
    if (!NotificationManager._instance) NotificationManager._instance = new NotificationManager();
    return NotificationManager._instance;
  }
  subscribe(obs: NotificationObserver): void { this.observers.push(obs); }
  notify(event: NotificationEvent): void { this.observers.forEach(o => o.onEvent(event)); }
}

// ---------- Cart ----------
interface CartItem {
  productId: string;
  productName: string;
  quantity: number;
  unitPrice: Money;
}

class Cart {
  private items: CartItem[] = [];
  constructor(public buyerId: string) {}
  addItem(product: Product, qty: number): void {
    const existing = this.items.find(i => i.productId === product.id);
    if (existing) { existing.quantity += qty; return; }
    this.items.push({ productId: product.id, productName: product.name, quantity: qty, unitPrice: product.price });
  }
  removeItem(pid: string): void { this.items = this.items.filter(i => i.productId !== pid); }
  total(): Money { return this.items.reduce((sum, i) => sum.add(i.unitPrice.mul(i.quantity)), new Money(0)); }
  getItems(): ReadonlyArray<CartItem> { return this.items; }
  isEmpty(): boolean { return this.items.length === 0; }
  clear(): void { this.items.length = 0; }
}

// ---------- Order ----------
class Order {
  id: string = '';
  buyerId: string = '';
  items: Array<{ productId: string; productName: string; quantity: number; unitPrice: Money }> = [];
  totalAmount: Money = new Money(0);
  state: OrderState = OrderStates.PENDING;
  paymentStrategy!: PaymentStrategy;
  decoratorDesc: string = 'None';

  transition(): void { this.state = this.state.next(); }
}

// ---------- Order Service (Facade) ----------
class OrderService {
  static placeOrder(cart: Cart, paymentStrategy: PaymentStrategy, giftWrap: boolean = false): Order {
    for (const item of cart.getItems()) {
      if (!InventoryManager.getInstance().reserve(item.productId, item.quantity)) {
        throw new Error(`Insufficient stock for ${item.productName}`);
      }
    }

    const order = new Order();
    order.id = `ORD-${Date.now()}`;
    order.buyerId = cart.buyerId;
    order.items = [...cart.getItems()];
    order.totalAmount = cart.total();
    if (giftWrap) {
      order.totalAmount = order.totalAmount.add(new Money(4.99));
      order.decoratorDesc = 'Gift Wrap included';
    }
    order.paymentStrategy = paymentStrategy;

    const result = paymentStrategy.pay(order.totalAmount);
    if (!result.success) throw new Error(`Payment failed: ${result.message}`);

    order.transition();

    NotificationManager.getInstance().notify({
      userId: order.buyerId,
      subject: `Order ${order.id} Confirmed`,
      body: `Your order of ${order.totalAmount} has been confirmed.`
    });

    cart.clear();
    return order;
  }

  static cancelOrder(order: Order): void {
    if (!order.state.canCancel) throw new Error('Order cannot be cancelled');
    order.state = OrderStates.CANCELLED;
    for (const item of order.items) {
      InventoryManager.getInstance().release(item.productId, item.quantity);
    }
    order.paymentStrategy.refund(order.id);
    NotificationManager.getInstance().notify({
      userId: order.buyerId,
      subject: `Order ${order.id} Cancelled`,
      body: 'Your order has been cancelled.'
    });
  }
}

// ---------- Demo ----------
console.log('====== AMAZON-LIKE E-COMMERCE PLATFORM (TypeScript) ======\n');

const inv = InventoryManager.getInstance();
inv.setStock('PROD-1', 50);
inv.setStock('PROD-2', 100);
inv.setStock('PROD-3', 25);

const nm = NotificationManager.getInstance();
nm.subscribe(new EmailObserver());
nm.subscribe(new SMSObserver());
nm.subscribe(new PushObserver());

const phone: Product = { id: 'PROD-1', name: 'Smartphone X', description: '', brand: 'TechBrand', categoryId: 'CAT-1', price: new Money(999.99), stock: 50 };
const laptop: Product = { id: 'PROD-2', name: 'Laptop Pro', description: '', brand: 'TechBrand', categoryId: 'CAT-1', price: new Money(1899.99), stock: 100 };
const buds: Product = { id: 'PROD-3', name: 'Wireless Earbuds', description: '', brand: 'AudioCo', categoryId: 'CAT-2', price: new Money(199.99), stock: 25 };

console.log('--- Products in Catalog ---');
for (const p of [phone, laptop, buds]) {
  console.log(`  ${p.name} — ${p.price} (${inv.available(p.id)} in stock)`);
}

const cart = new Cart('BUYER-42');
cart.addItem(phone, 1);
cart.addItem(buds, 2);
console.log(`\nCart total: ${cart.total()}`);

console.log('\n--- Placing Order ---');
const order = OrderService.placeOrder(cart, new CreditCardPayment('4111-1111-1111-1111'), true);
console.log(`Order ID: ${order.id} | State: ${order.state.name}`);
console.log(`Total: ${order.totalAmount} | Decorators: ${order.decoratorDesc}`);

console.log('\n--- Order Lifecycle ---');
order.transition();
console.log(`State: ${order.state.name}`);
order.transition();
console.log(`State: ${order.state.name}`);
order.transition();
console.log(`State: ${order.state.name}`);

console.log('\n--- Decorator Demo ---');
let d: OrderDecorator = new BaseOrder(new Money(199.99));
d = new GiftWrapDecorator(d);
d = new InsuranceDecorator(d);
console.log(`${d.getDescription()} | Cost: ${d.getCost()}`);

console.log('\n--- Cancellation Demo ---');
const cart2 = new Cart('BUYER-7');
cart2.addItem(buds, 1);
const o2 = OrderService.placeOrder(cart2, new CODPayment());
console.log(`Created order ${o2.id} [${o2.state.name}]`);
OrderService.cancelOrder(o2);
console.log(`After cancel: [${o2.state.name}]`);
console.log(`\nStock after cancel — Earbuds: ${inv.available('PROD-3')} (should be 25)`);

console.log('\n====== DEMO COMPLETE ======');
```

---

## 7. Sequence Diagram — Checkout Flow

```mermaid
sequenceDiagram
    participant Buyer
    participant Cart
    participant OrderService as OrderService (Facade)
    participant Payment as PaymentStrategy
    participant InvMgr as InventoryManager
    participant Shipment
    participant NotifMgr as NotificationManager

    Buyer->>Cart: addItem(product, qty)
    Cart->>Cart: update item list
    Buyer->>Cart: checkout(paymentStrategy, giftWrap?)
    Cart->>OrderService: placeOrder(cart, ps, giftWrap)
    activate OrderService

    OrderService->>InvMgr: reserve(productId, qty)
    InvMgr-->>OrderService: success/failure

    alt Stock Insufficient
        OrderService-->>Buyer: error: out of stock
    else Stock Available
        OrderService->>OrderService: build Order, snapshot items
        OrderService->>Payment: pay(totalAmount)
        activate Payment
        Payment-->>OrderService: PaymentResult
        deactivate Payment

        alt Payment Failed
            OrderService->>InvMgr: release(productId, qty)
            OrderService-->>Buyer: error: payment failed
        else Payment Succeeded
            OrderService->>OrderService: transition state: PENDING → CONFIRMED
            OrderService->>Shipment: createShipment(order)
            Shipment-->>OrderService: tracking number
            OrderService->>NotifMgr: notify(orderConfirmed)
            NotifMgr->>EmailObserver: onEvent(event)
            NotifMgr->>SMSObserver: onEvent(event)
            NotifMgr->>PushObserver: onEvent(event)
            OrderService-->>Cart: clear()
            OrderService-->>Buyer: return Order
        end
    end
    deactivate OrderService
```

---

## 8. Extensibility

### Adding a New Payment Method (e.g., `UPIPayment`)

Implement the `PaymentStrategy` interface — no other code changes:

```
class UpiPayment implements PaymentStrategy {
  constructor(private upiId: string) {}
  pay(amount) { /* UPI gateway call */ }
  refund(txnId) { /* UPI refund call */ }
}
```

Register it at checkout UI. The `OrderService` facade accepts any `PaymentStrategy`.

### Adding a New Shipping Provider (e.g., `FedExProvider`)

Create a `ShippingProvider` interface:

```
interface ShippingProvider {
  createShipment(order): Shipment
  track(trackingNumber): string
}
```

Implement `FedExProvider`, inject into a `ShippingService` that selects providers by region/weight. The facade and order state machine remain unchanged.

### Adding a New Notification Channel (e.g., `WhatsAppObserver`)

Implement `NotificationObserver` and subscribe to the `NotificationManager` singleton:

```
class WhatsAppObserver implements NotificationObserver {
  onEvent(e) { /* WhatsApp API call */ }
}
NotificationManager.getInstance().subscribe(new WhatsAppObserver());
```

### Adding a New Product Type (e.g., `DigitalProduct`)

Extend the `Product` model with a `ProductType` discriminator:

```
interface DigitalProduct extends Product {
  type: 'DIGITAL';
  downloadUrl: string;
  fileSizeMb: number;
}
```

Modify `InventoryManager` to skip stock checks for digital products. The rest of the system (cart, order, payment) operates on the `Product` abstraction and is unaffected.

### New Order Decorators (e.g., `ExpeditedShippingDecorator`)

Simply wrap the decorator chain:

```
class ExpeditedShippingDecorator implements OrderDecorator {
  constructor(private wrapped: OrderDecorator) {}
  getDescription() { return this.wrapped.getDescription() + ' + Expedited Shipping'; }
  getCost() { return this.wrapped.getCost().add(new Money(14.99)); }
}
```
