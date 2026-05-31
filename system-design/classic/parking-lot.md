# Parking Lot System Design

## 1. Problem Statement

Design a multi-level parking lot system that manages vehicle entry and exit, assigns parking spots based on vehicle type and availability, tracks spot utilization in real time, calculates fees using configurable pricing strategies, and integrates with payment processing. The system must support multiple floors, heterogeneous spot types, and real-time display boards that reflect current availability.

---

## 2. Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| FR1 | The system shall support a parking lot with multiple floors, each containing multiple parking spots. |
| FR2 | The system shall support five spot types: **Compact**, **Large**, **Handicapped**, **Motorcycle**, and **EV Charging**. |
| FR3 | A vehicle shall be assigned an appropriate spot upon entry based on its type and availability. |
| FR4 | The system shall issue a ticket at entry and calculate the fee upon exit. |
| FR5 | The system shall support multiple rate structures: hourly, daily, and fixed rates. |
| FR6 | The system shall track real-time spot availability per floor and per type. |
| FR7 | Display boards shall show available spot counts per floor and update automatically when spots are occupied or freed. |
| FR8 | The system shall accept payments via credit card and cash. |
| FR9 | The system shall allow early reservation of handicapped and EV spots. |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR1 | The system must handle concurrent entry/exit operations without race conditions on spot counts. |
| NFR2 | The system must minimize entry gate response time (< 500 ms for spot assignment). |
| NFR3 | The system should be extensible to support new spot types, pricing strategies, and payment methods without modifying existing core logic. |
| NFR4 | The system must maintain a complete audit log of all tickets and payments. |

---

## 3. Core Entities / Domain Model

### `ParkingLot`
The central singleton facade that coordinates floors, gates, display boards, and pricing. Clients interact with the lot through its entry and exit methods.

### `Floor`
Represents one level in the parking structure. Contains a collection of spots and is responsible for delegating availability queries and spot assignments to its spots.

### `ParkingSpot`
An abstract base representing a single parking location. Concrete subclasses define the spot type (`CompactSpot`, `LargeSpot`, `HandicappedSpot`, `MotorcycleSpot`, `EVSpot`). Each spot has a state machine: `AVAILABLE → OCCUPIED → AVAILABLE`, with `RESERVED` and `MAINTENANCE` as transitional states.

### `Vehicle`
An abstract base for vehicles. Concrete types (`Car`, `Truck`, `Motorcycle`, `Van`) advertise which spot types they can occupy.

### `Ticket`
Issued at entry, consumed at exit. Holds the spot identifier, entry timestamp, vehicle info, and a reference to the final payment.

### `Payment`
Records the transaction amount, method (Cash, CreditCard), timestamp, and status (PENDING, COMPLETED, FAILED, REFUNDED).

### `DisplayBoard`
An observer that subscribes to floor availability changes and updates its displayed counts.

---

## 4. Class Diagram

```mermaid
classDiagram
    class ParkingLot {
        -static ParkingLot instance
        -String name
        -List~Floor~ floors
        -PricingStrategy pricingStrategy
        -List~DisplayBoard~ boards
        +static getInstance(name) ParkingLot
        +addFloor(floor) void
        +getAvailableSpots(floor, spotType) int
        +findAndAssignSpot(vehicle) ParkingSpot
        +releaseSpot(spot, vehicle) Ticket
        +notifyBoards() void
    }

    class Floor {
        -int floorNumber
        -List~ParkingSpot~ spots
        +addSpot(spot) void
        +getAvailableSpots(spotType) int
        +findAvailableSpot(vehicleType) ParkingSpot
        +occupySpot(spot) void
        +freeSpot(spot) void
    }

    class ParkingSpot {
        <<abstract>>
        #String id
        #int floorNumber
        #SpotState state
        #SpotType spotType
        +assign(vehicle) bool
        +release() void
        +isAvailable() bool
    }

    class CompactSpot {
        +CompactSpot(id, floor)
    }

    class LargeSpot {
        +LargeSpot(id, floor)
    }

    class HandicappedSpot {
        +HandicappedSpot(id, floor)
    }

    class MotorcycleSpot {
        +MotorcycleSpot(id, floor)
    }

    class EVSpot {
        +EVSpot(id, floor)
    }

    class Vehicle {
        <<abstract>>
        #String licensePlate
        #VehicleType type
        +canFit(spotType) bool*
    }

    class Car {
        +canFit(spotType) bool
    }

    class Truck {
        +canFit(spotType) bool
    }

    class Motorcycle {
        +canFit(spotType) bool
    }

    class Ticket {
        -String ticketId
        -DateTime entryTime
        -DateTime exitTime
        -ParkingSpot spot
        -Vehicle vehicle
        -Payment payment
        +calculateFee(strategy) double
        +assignSpot(spot) void
        +close(payment) void
    }

    class Payment {
        -String paymentId
        -double amount
        -PaymentMethod method
        -PaymentStatus status
        -DateTime timestamp
        +process() bool
    }

    class DisplayBoard {
        -int floorNumber
        -Map~SpotType, int~ availableCounts
        +update(spotType, count) void
        +display() String
    }

    class PricingStrategy {
        <<interface>>
        +calculate(hours) double
    }

    class HourlyStrategy {
        -double ratePerHour
        +calculate(hours) double
    }

    class DailyStrategy {
        -double maxDailyRate
        +calculate(hours) double
    }

    class WeekendStrategy {
        -double weekendRate
        +calculate(hours) double
    }

    class SpotFactory {
        <<interface>>
        +createSpot(id, floorNumber) ParkingSpot*
    }

    class CompactSpotFactory {
        +createSpot(id, floorNumber) ParkingSpot*
    }

    class LargeSpotFactory {
        +createSpot(id, floorNumber) ParkingSpot*
    }

    ParkingLot --> "1..*" Floor
    Floor --> "1..*" ParkingSpot
    ParkingLot --> PricingStrategy
    ParkingLot --> "0..*" DisplayBoard
    ParkingSpot <|-- CompactSpot
    ParkingSpot <|-- LargeSpot
    ParkingSpot <|-- HandicappedSpot
    ParkingSpot <|-- MotorcycleSpot
    ParkingSpot <|-- EVSpot
    Vehicle <|-- Car
    Vehicle <|-- Truck
    Vehicle <|-- Motorcycle
    Ticket --> ParkingSpot
    Ticket --> Vehicle
    Ticket --> Payment
    PricingStrategy <|.. HourlyStrategy
    PricingStrategy <|.. DailyStrategy
    PricingStrategy <|.. WeekendStrategy
    SpotFactory <|.. CompactSpotFactory
    SpotFactory <|.. LargeSpotFactory
    DisplayBoard ..> Floor : observes
```

---

## 5. Design Patterns Used

### Singleton — `ParkingLot`
A parking lot is a singular physical entity. `ParkingLot::getInstance()` ensures there is at most one instance controlling the entire structure. All gates, boards, and external clients reference this single instance.

### Factory Method — `SpotFactory` hierarchy
Creating spots of different types is encapsulated behind the `SpotFactory` interface. `CompactSpotFactory`, `LargeSpotFactory`, etc. each produce the correct concrete `ParkingSpot`. This decouples floor setup from spot construction and makes adding new spot types a matter of writing a new factory.

### Strategy — `PricingStrategy` hierarchy
Fee calculation is algorithm that varies independently from the rest of the system. `HourlyStrategy`, `DailyStrategy`, and `WeekendStrategy` are interchangeable. The `ParkingLot` or `Ticket` is configured with a strategy at runtime, enabling different rate structures without touching the core domain.

### Observer — `DisplayBoard`
Display boards need real-time awareness of spot availability changes. `DisplayBoard` implements an observer that the `ParkingLot` notifies whenever a spot is occupied or freed. This decouples the board UI from the parking logic.

### State — `ParkingSpot` states
A `ParkingSpot` transitions through `AVAILABLE → RESERVED → OCCUPIED` or `AVAILABLE → OCCUPIED → AVAILABLE`, with `MAINTENANCE` reachable from any state. The state pattern (implemented here with a simple enum) prevents illegal transitions and centralizes availability logic.

---

## 6. Implementation

### 6.1 C++

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <memory>
#include <map>
#include <chrono>
#include <random>
#include <iomanip>
#include <sstream>

// ------------------------------------------------------------
// Enums
// ------------------------------------------------------------
enum class SpotType { COMPACT, LARGE, HANDICAPPED, MOTORCYCLE, EV };
enum class VehicleType { CAR, TRUCK, MOTORCYCLE, VAN };
enum class SpotState { AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE };
enum class PaymentMethod { CASH, CREDIT_CARD };
enum class PaymentStatus { PENDING, COMPLETED, FAILED, REFUNDED };

static const std::map<SpotType, std::string> spotTypeNames = {
    {SpotType::COMPACT, "Compact"},
    {SpotType::LARGE, "Large"},
    {SpotType::HANDICAPPED, "Handicapped"},
    {SpotType::MOTORCYCLE, "Motorcycle"},
    {SpotType::EV, "EV Charging"}
};

// ------------------------------------------------------------
// Vehicle
// ------------------------------------------------------------
class Vehicle {
public:
    Vehicle(std::string license, VehicleType type) : licensePlate_(license), type_(type) {}
    virtual ~Vehicle() = default;
    std::string getLicense() const { return licensePlate_; }
    VehicleType getType() const { return type_; }
    virtual bool canFit(SpotType spot) const = 0;

protected:
    std::string licensePlate_;
    VehicleType type_;
};

class Car : public Vehicle {
public:
    Car(std::string license) : Vehicle(license, VehicleType::CAR) {}
    bool canFit(SpotType spot) const override {
        return spot == SpotType::COMPACT || spot == SpotType::LARGE || spot == SpotType::EV;
    }
};

class Truck : public Vehicle {
public:
    Truck(std::string license) : Vehicle(license, VehicleType::TRUCK) {}
    bool canFit(SpotType spot) const override {
        return spot == SpotType::LARGE;
    }
};

class MotorcycleVehicle : public Vehicle {
public:
    MotorcycleVehicle(std::string license) : Vehicle(license, VehicleType::MOTORCYCLE) {}
    bool canFit(SpotType spot) const override {
        return spot == SpotType::MOTORCYCLE || spot == SpotType::COMPACT || spot == SpotType::LARGE;
    }
};

class Van : public Vehicle {
public:
    Van(std::string license) : Vehicle(license, VehicleType::VAN) {}
    bool canFit(SpotType spot) const override {
        return spot == SpotType::LARGE;
    }
};

// ------------------------------------------------------------
// ParkingSpot
// ------------------------------------------------------------
class ParkingSpot {
public:
    ParkingSpot(std::string id, int floor, SpotType type)
        : id_(id), floorNumber_(floor), spotType_(type), state_(SpotState::AVAILABLE) {}
    virtual ~ParkingSpot() = default;

    std::string getId() const { return id_; }
    int getFloor() const { return floorNumber_; }
    SpotType getSpotType() const { return spotType_; }
    SpotState getState() const { return state_; }
    bool isAvailable() const { return state_ == SpotState::AVAILABLE; }

    bool assign() {
        if (state_ != SpotState::AVAILABLE && state_ != SpotState::RESERVED) return false;
        state_ = SpotState::OCCUPIED;
        return true;
    }

    void release() { state_ = SpotState::AVAILABLE; }
    void reserve() {
        if (state_ == SpotState::AVAILABLE) state_ = SpotState::RESERVED;
    }
    void setMaintenance() { state_ = SpotState::MAINTENANCE; }

private:
    std::string id_;
    int floorNumber_;
    SpotType spotType_;
    SpotState state_;
};

// ------------------------------------------------------------
// PricingStrategy (Strategy Pattern)
// ------------------------------------------------------------
class PricingStrategy {
public:
    virtual ~PricingStrategy() = default;
    virtual double calculate(double hours) const = 0;
};

class HourlyStrategy : public PricingStrategy {
public:
    explicit HourlyStrategy(double rate) : ratePerHour_(rate) {}
    double calculate(double hours) const override {
        return std::max(1.0, std::ceil(hours)) * ratePerHour_;
    }
private:
    double ratePerHour_;
};

class DailyStrategy : public PricingStrategy {
public:
    explicit DailyStrategy(double dailyRate) : dailyRate_(dailyRate) {}
    double calculate(double hours) const override {
        double days = std::ceil(hours / 24.0);
        return days * dailyRate_;
    }
private:
    double dailyRate_;
};

class WeekendStrategy : public PricingStrategy {
public:
    explicit WeekendStrategy(double rate) : weekendRate_(rate) {}
    double calculate(double hours) const override {
        return std::max(1.0, std::ceil(hours)) * weekendRate_;
    }
private:
    double weekendRate_;
};

// ------------------------------------------------------------
// Payment
// ------------------------------------------------------------
class Payment {
public:
    Payment(double amount, PaymentMethod method)
        : paymentId_(generateId()), amount_(amount), method_(method),
          status_(PaymentStatus::PENDING), timestamp_(now()) {}

    bool process() {
        status_ = PaymentStatus::COMPLETED;
        return true;
    }

    std::string toString() const {
        return "Payment[" + paymentId_ + "] $" + std::to_string(amount_)
             + " via " + (method_ == PaymentMethod::CASH ? "Cash" : "CreditCard")
             + " [" + (status_ == PaymentStatus::COMPLETED ? "COMPLETED" : "PENDING") + "]";
    }

private:
    std::string paymentId_;
    double amount_;
    PaymentMethod method_;
    PaymentStatus status_;
    std::string timestamp_;

    static std::string generateId() {
        static int counter = 0;
        return "PAY-" + std::to_string(++counter);
    }
    static std::string now() { return "2025-01-01 12:00:00"; }
};

// ------------------------------------------------------------
// Ticket
// ------------------------------------------------------------
class Ticket {
public:
    Ticket(std::string id, std::shared_ptr<Vehicle> vehicle)
        : ticketId_(id), entryTime_(now()), vehicle_(vehicle), spot_(nullptr), payment_(nullptr) {}

    void assignSpot(std::shared_ptr<ParkingSpot> spot) { spot_ = spot; }
    std::string getId() const { return ticketId_; }
    std::shared_ptr<ParkingSpot> getSpot() const { return spot_; }
    std::string getEntryTime() const { return entryTime_; }

    double calculateFee(const PricingStrategy& strategy) const {
        double hours = 2.5; // simulated elapsed hours
        return strategy.calculate(hours);
    }

    void close(std::shared_ptr<Payment> payment) {
        exitTime_ = now();
        payment_ = payment;
    }

    std::string toString() const {
        return "Ticket[" + ticketId_ + "] Spot:" + (spot_ ? spot_->getId() : "none")
             + " Entry:" + entryTime_;
    }

private:
    std::string ticketId_;
    std::string entryTime_;
    std::string exitTime_;
    std::shared_ptr<Vehicle> vehicle_;
    std::shared_ptr<ParkingSpot> spot_;
    std::shared_ptr<Payment> payment_;

    static std::string now() { return "2025-01-01 12:00:00"; }
};

// ------------------------------------------------------------
// SpotFactory (Factory Method Pattern)
// ------------------------------------------------------------
class SpotFactory {
public:
    virtual ~SpotFactory() = default;
    virtual std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const = 0;
};

class CompactSpotFactory : public SpotFactory {
public:
    std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const override {
        return std::make_shared<ParkingSpot>(id, floor, SpotType::COMPACT);
    }
};

class LargeSpotFactory : public SpotFactory {
public:
    std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const override {
        return std::make_shared<ParkingSpot>(id, floor, SpotType::LARGE);
    }
};

class HandicappedSpotFactory : public SpotFactory {
public:
    std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const override {
        return std::make_shared<ParkingSpot>(id, floor, SpotType::HANDICAPPED);
    }
};

class MotorcycleSpotFactory : public SpotFactory {
public:
    std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const override {
        return std::make_shared<ParkingSpot>(id, floor, SpotType::MOTORCYCLE);
    }
};

class EVSpotFactory : public SpotFactory {
public:
    std::shared_ptr<ParkingSpot> createSpot(const std::string& id, int floor) const override {
        return std::make_shared<ParkingSpot>(id, floor, SpotType::EV);
    }
};

// ------------------------------------------------------------
// DisplayBoard (Observer Pattern)
// ------------------------------------------------------------
class DisplayBoard {
public:
    explicit DisplayBoard(int floor) : floorNumber_(floor) {
        for (auto& kv : spotTypeNames) {
            counts_[kv.first] = 0;
        }
    }

    void update(SpotType type, int count) { counts_[type] = count; }

    std::string display() const {
        std::ostringstream oss;
        oss << "--- Floor " << floorNumber_ << " ---\n";
        for (auto& kv : spotTypeNames) {
            oss << "  " << kv.second << ": " << counts_.at(kv.first) << " available\n";
        }
        return oss.str();
    }

    int getFloor() const { return floorNumber_; }

private:
    int floorNumber_;
    std::map<SpotType, int> counts_;
};

// ------------------------------------------------------------
// Floor
// ------------------------------------------------------------
class Floor {
public:
    Floor(int number) : floorNumber_(number) {}

    void addSpot(std::shared_ptr<ParkingSpot> spot) { spots_.push_back(spot); }

    int getAvailableSpots(SpotType type) const {
        int count = 0;
        for (auto& s : spots_) {
            if (s->getSpotType() == type && s->isAvailable()) count++;
        }
        return count;
    }

    int getTotalAvailable() const {
        int count = 0;
        for (auto& s : spots_) {
            if (s->isAvailable()) count++;
        }
        return count;
    }

    std::shared_ptr<ParkingSpot> findAvailableSpot(VehicleType vehicleType, SpotType preferredType) const {
        // first try preferred type
        for (auto& s : spots_) {
            if (s->getSpotType() == preferredType && s->isAvailable()) return s;
        }
        // fallback: any compatible spot
        return nullptr;
    }

    void occupySpot(const std::string& spotId) {
        for (auto& s : spots_) {
            if (s->getId() == spotId) { s->assign(); return; }
        }
    }

    void freeSpot(const std::string& spotId) {
        for (auto& s : spots_) {
            if (s->getId() == spotId) { s->release(); return; }
        }
    }

    int getNumber() const { return floorNumber_; }
    const std::vector<std::shared_ptr<ParkingSpot>>& getSpots() const { return spots_; }

private:
    int floorNumber_;
    std::vector<std::shared_ptr<ParkingSpot>> spots_;
};

// ------------------------------------------------------------
// ParkingLot (Singleton)
// ------------------------------------------------------------
class ParkingLot {
public:
    static ParkingLot& getInstance(const std::string& name = "Main Lot") {
        static ParkingLot instance(name);
        return instance;
    }

    ParkingLot(const ParkingLot&) = delete;
    ParkingLot& operator=(const ParkingLot&) = delete;

    void addFloor(std::shared_ptr<Floor> floor) {
        floors_.push_back(floor);
        auto board = std::make_shared<DisplayBoard>(floor->getNumber());
        boards_.push_back(board);
    }

    void setPricingStrategy(std::shared_ptr<PricingStrategy> strategy) {
        pricingStrategy_ = strategy;
    }

    std::shared_ptr<Ticket> enter(std::shared_ptr<Vehicle> vehicle, SpotType preferredType = SpotType::COMPACT) {
        // find spot across floors
        for (auto& floor : floors_) {
            auto spot = floor->findAvailableSpot(vehicle->getType(), preferredType);
            if (spot && vehicle->canFit(spot->getSpotType())) {
                spot->assign();
                static int ticketCounter = 0;
                auto ticket = std::make_shared<Ticket>("TKT-" + std::to_string(++ticketCounter), vehicle);
                ticket->assignSpot(spot);
                activeTickets_[ticket->getId()] = ticket;
                notifyBoards();
                return ticket;
            }
        }
        return nullptr; // no spot available
    }

    std::shared_ptr<Ticket> exit(const std::string& ticketId, PaymentMethod method) {
        auto it = activeTickets_.find(ticketId);
        if (it == activeTickets_.end()) return nullptr;

        auto ticket = it->second;
        double fee = ticket->calculateFee(*pricingStrategy_);
        auto payment = std::make_shared<Payment>(fee, method);
        payment->process();
        ticket->close(payment);

        // free the spot
        auto spot = ticket->getSpot();
        if (spot) {
            for (auto& floor : floors_) {
                if (floor->getNumber() == spot->getFloor()) {
                    floor->freeSpot(spot->getId());
                    break;
                }
            }
        }

        activeTickets_.erase(it);
        notifyBoards();

        std::cout << ticket->toString() << " | Fee: $" << fee << " | " << payment->toString() << "\n";
        return ticket;
    }

    void notifyBoards() {
        for (auto& board : boards_) {
            int fn = board->getFloor();
            for (auto& kv : spotTypeNames) {
                int count = 0;
                for (auto& floor : floors_) {
                    if (floor->getNumber() == fn) {
                        count = floor->getAvailableSpots(kv.first);
                        break;
                    }
                }
                board->update(kv.first, count);
            }
        }
    }

    void showBoards() const {
        for (auto& board : boards_) {
            std::cout << board->display();
        }
    }

    int getTotalAvailable() const {
        int total = 0;
        for (auto& f : floors_) total += f->getTotalAvailable();
        return total;
    }

    const std::vector<std::shared_ptr<Floor>>& getFloors() const { return floors_; }
    const std::vector<std::shared_ptr<DisplayBoard>>& getBoards() const { return boards_; }

private:
    explicit ParkingLot(const std::string& name) : name_(name) {
        pricingStrategy_ = std::make_shared<HourlyStrategy>(5.0);
    }

    std::string name_;
    std::vector<std::shared_ptr<Floor>> floors_;
    std::vector<std::shared_ptr<DisplayBoard>> boards_;
    std::map<std::string, std::shared_ptr<Ticket>> activeTickets_;
    std::shared_ptr<PricingStrategy> pricingStrategy_;
};

// ------------------------------------------------------------
// Demo
// ------------------------------------------------------------
int main() {
    auto& lot = ParkingLot::getInstance("Central Parking");

    // Build floors using factories
    CompactSpotFactory compactFactory;
    LargeSpotFactory largeFactory;
    HandicappedSpotFactory handicappedFactory;
    MotorcycleSpotFactory mcFactory;
    EVSpotFactory evFactory;

    // Floor 1
    auto floor1 = std::make_shared<Floor>(1);
    for (int i = 1; i <= 3; i++) floor1->addSpot(compactFactory.createSpot("C1-" + std::to_string(i), 1));
    for (int i = 1; i <= 2; i++) floor1->addSpot(largeFactory.createSpot("L1-" + std::to_string(i), 1));
    floor1->addSpot(handicappedFactory.createSpot("H1-1", 1));
    floor1->addSpot(mcFactory.createSpot("M1-1", 1));
    floor1->addSpot(evFactory.createSpot("E1-1", 1));
    lot.addFloor(floor1);

    // Floor 2
    auto floor2 = std::make_shared<Floor>(2);
    for (int i = 1; i <= 2; i++) floor2->addSpot(compactFactory.createSpot("C2-" + std::to_string(i), 2));
    floor2->addSpot(largeFactory.createSpot("L2-1", 2));
    floor2->addSpot(evFactory.createSpot("E2-1", 2));
    lot.addFloor(floor2);

    // Set pricing strategy
    lot.setPricingStrategy(std::make_shared<HourlyStrategy>(4.5));

    std::cout << "=== Parking Lot System Demo ===\n\n";

    // Show initial state
    std::cout << "Initial availability: " << lot.getTotalAvailable() << " spots\n";
    lot.showBoards();

    // Car enters
    std::cout << "\n>>> Car ABC-1234 enters...\n";
    auto car = std::make_shared<Car>("ABC-1234");
    auto t1 = lot.enter(car, SpotType::COMPACT);
    if (t1) std::cout << "Issued: " << t1->toString() << "\n";

    lot.showBoards();

    // Motorcycle enters
    std::cout << "\n>>> Motorcycle M-XYZ enters...\n";
    auto mc = std::make_shared<MotorcycleVehicle>("M-XYZ");
    auto t2 = lot.enter(mc, SpotType::MOTORCYCLE);
    if (t2) std::cout << "Issued: " << t2->toString() << "\n";

    lot.showBoards();

    // Truck enters
    std::cout << "\n>>> Truck T-999 enters...\n";
    auto truck = std::make_shared<Truck>("T-999");
    auto t3 = lot.enter(truck, SpotType::LARGE);
    if (t3) std::cout << "Issued: " << t3->toString() << "\n";
    else std::cout << "No large spot available!\n";

    lot.showBoards();

    // Car exits and pays
    std::cout << "\n>>> Car ABC-1234 exits...\n";
    lot.exit("TKT-1", PaymentMethod::CREDIT_CARD);

    lot.showBoards();

    // Switch to daily pricing
    std::cout << "\n=== Switching to Daily Pricing ===\n";
    lot.setPricingStrategy(std::make_shared<DailyStrategy>(25.0));

    std::cout << "\n>>> Van V-555 enters...\n";
    auto van = std::make_shared<Van>("V-555");
    auto t4 = lot.enter(van, SpotType::LARGE);

    std::cout << "\n>>> Van V-555 exits (daily rate)...\n";
    lot.exit("TKT-4", PaymentMethod::CASH);

    lot.showBoards();

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### 6.2 JavaScript

```javascript
// ============================================================
// Enums
// ============================================================
const SpotType = Object.freeze({
  COMPACT: 'COMPACT', LARGE: 'LARGE', HANDICAPPED: 'HANDICAPPED',
  MOTORCYCLE: 'MOTORCYCLE', EV: 'EV'
});

const VehicleType = Object.freeze({
  CAR: 'CAR', TRUCK: 'TRUCK', MOTORCYCLE: 'MOTORCYCLE', VAN: 'VAN'
});

const SpotState = Object.freeze({
  AVAILABLE: 'AVAILABLE', RESERVED: 'RESERVED',
  OCCUPIED: 'OCCUPIED', MAINTENANCE: 'MAINTENANCE'
});

const PaymentMethod = Object.freeze({ CASH: 'CASH', CREDIT_CARD: 'CREDIT_CARD' });
const PaymentStatus = Object.freeze({
  PENDING: 'PENDING', COMPLETED: 'COMPLETED',
  FAILED: 'FAILED', REFUNDED: 'REFUNDED'
});

const SPOT_NAMES = {
  [SpotType.COMPACT]: 'Compact',
  [SpotType.LARGE]: 'Large',
  [SpotType.HANDICAPPED]: 'Handicapped',
  [SpotType.MOTORCYCLE]: 'Motorcycle',
  [SpotType.EV]: 'EV Charging'
};

// ============================================================
// Vehicle
// ============================================================
class Vehicle {
  constructor(license, type) {
    this.licensePlate = license;
    this.type = type;
  }
}

class Car extends Vehicle {
  constructor(license) { super(license, VehicleType.CAR); }
  canFit(spot) {
    return spot === SpotType.COMPACT || spot === SpotType.LARGE || spot === SpotType.EV;
  }
}

class Truck extends Vehicle {
  constructor(license) { super(license, VehicleType.TRUCK); }
  canFit(spot) { return spot === SpotType.LARGE; }
}

class MotorcycleVehicle extends Vehicle {
  constructor(license) { super(license, VehicleType.MOTORCYCLE); }
  canFit(spot) {
    return spot === SpotType.MOTORCYCLE || spot === SpotType.COMPACT || spot === SpotType.LARGE;
  }
}

class Van extends Vehicle {
  constructor(license) { super(license, VehicleType.VAN); }
  canFit(spot) { return spot === SpotType.LARGE; }
}

// ============================================================
// ParkingSpot
// ============================================================
class ParkingSpot {
  constructor(id, floor, spotType) {
    this.id = id;
    this.floorNumber = floor;
    this.spotType = spotType;
    this.state = SpotState.AVAILABLE;
  }

  isAvailable() { return this.state === SpotState.AVAILABLE; }

  assign() {
    if (this.state !== SpotState.AVAILABLE && this.state !== SpotState.RESERVED) return false;
    this.state = SpotState.OCCUPIED;
    return true;
  }

  release() { this.state = SpotState.AVAILABLE; }
  reserve() { if (this.state === SpotState.AVAILABLE) this.state = SpotState.RESERVED; }
  setMaintenance() { this.state = SpotState.MAINTENANCE; }
}

// ============================================================
// PricingStrategy (Strategy Pattern)
// ============================================================
class HourlyStrategy {
  constructor(rate) { this.ratePerHour = rate; }
  calculate(hours) { return Math.max(1, Math.ceil(hours)) * this.ratePerHour; }
}

class DailyStrategy {
  constructor(dailyRate) { this.dailyRate = dailyRate; }
  calculate(hours) { return Math.ceil(hours / 24) * this.dailyRate; }
}

class WeekendStrategy {
  constructor(rate) { this.weekendRate = rate; }
  calculate(hours) { return Math.max(1, Math.ceil(hours)) * this.weekendRate; }
}

// ============================================================
// Payment
// ============================================================
let payCounter = 0;
class Payment {
  constructor(amount, method) {
    this.paymentId = `PAY-${++payCounter}`;
    this.amount = amount;
    this.method = method;
    this.status = PaymentStatus.PENDING;
    this.timestamp = new Date().toISOString();
  }

  process() { this.status = PaymentStatus.COMPLETED; return true; }

  toString() {
    return `Payment[${this.paymentId}] $${this.amount.toFixed(2)} via ${
      this.method === PaymentMethod.CASH ? 'Cash' : 'CreditCard'
    } [${this.status}]`;
  }
}

// ============================================================
// Ticket
// ============================================================
let ticketCounter = 0;
class Ticket {
  constructor(vehicle) {
    this.ticketId = `TKT-${++ticketCounter}`;
    this.entryTime = new Date();
    this.exitTime = null;
    this.vehicle = vehicle;
    this.spot = null;
    this.payment = null;
  }

  assignSpot(spot) { this.spot = spot; }
  calculateFee(strategy) { return strategy.calculate(2.5); }

  close(payment) {
    this.exitTime = new Date();
    this.payment = payment;
  }

  toString() {
    return `Ticket[${this.ticketId}] Spot:${this.spot ? this.spot.id : 'none'} Entry:${this.entryTime.toISOString()}`;
  }
}

// ============================================================
// SpotFactory (Factory Method Pattern)
// ============================================================
class SpotFactory {
  createSpot(id, floor) { throw new Error('Abstract method'); }
}

class CompactSpotFactory extends SpotFactory {
  createSpot(id, floor) { return new ParkingSpot(id, floor, SpotType.COMPACT); }
}

class LargeSpotFactory extends SpotFactory {
  createSpot(id, floor) { return new ParkingSpot(id, floor, SpotType.LARGE); }
}

class HandicappedSpotFactory extends SpotFactory {
  createSpot(id, floor) { return new ParkingSpot(id, floor, SpotType.HANDICAPPED); }
}

class MotorcycleSpotFactory extends SpotFactory {
  createSpot(id, floor) { return new ParkingSpot(id, floor, SpotType.MOTORCYCLE); }
}

class EVSpotFactory extends SpotFactory {
  createSpot(id, floor) { return new ParkingSpot(id, floor, SpotType.EV); }
}

// ============================================================
// DisplayBoard (Observer)
// ============================================================
class DisplayBoard {
  constructor(floor) {
    this.floorNumber = floor;
    this.counts = {};
    for (const type of Object.values(SpotType)) this.counts[type] = 0;
  }

  update(type, count) { this.counts[type] = count; }

  display() {
    let out = `--- Floor ${this.floorNumber} ---\n`;
    for (const [type, name] of Object.entries(SPOT_NAMES)) {
      out += `  ${name}: ${this.counts[type]} available\n`;
    }
    return out;
  }
}

// ============================================================
// Floor
// ============================================================
class Floor {
  constructor(number) {
    this.floorNumber = number;
    this.spots = [];
  }

  addSpot(spot) { this.spots.push(spot); }

  getAvailableSpots(type) {
    return this.spots.filter(s => s.spotType === type && s.isAvailable()).length;
  }

  getTotalAvailable() {
    return this.spots.filter(s => s.isAvailable()).length;
  }

  findAvailableSpot(vehicleType, preferredType) {
    return this.spots.find(s => s.spotType === preferredType && s.isAvailable()) || null;
  }

  occupySpot(spotId) {
    const spot = this.spots.find(s => s.id === spotId);
    if (spot) spot.assign();
  }

  freeSpot(spotId) {
    const spot = this.spots.find(s => s.id === spotId);
    if (spot) spot.release();
  }
}

// ============================================================
// ParkingLot (Singleton)
// ============================================================
class ParkingLot {
  constructor(name) {
    if (ParkingLot.instance) return ParkingLot.instance;
    this.name = name;
    this.floors = [];
    this.boards = [];
    this.activeTickets = {};
    this.pricingStrategy = new HourlyStrategy(5.0);
    ParkingLot.instance = this;
  }

  static getInstance(name = 'Main Lot') {
    if (!ParkingLot.instance) new ParkingLot(name);
    return ParkingLot.instance;
  }

  addFloor(floor) {
    this.floors.push(floor);
    this.boards.push(new DisplayBoard(floor.floorNumber));
  }

  setPricingStrategy(strategy) { this.pricingStrategy = strategy; }

  enter(vehicle, preferredType = SpotType.COMPACT) {
    for (const floor of this.floors) {
      const spot = floor.findAvailableSpot(vehicle.type, preferredType);
      if (spot && vehicle.canFit(spot.spotType)) {
        spot.assign();
        const ticket = new Ticket(vehicle);
        ticket.assignSpot(spot);
        this.activeTickets[ticket.ticketId] = ticket;
        this.notifyBoards();
        return ticket;
      }
    }
    return null;
  }

  exit(ticketId, method) {
    const ticket = this.activeTickets[ticketId];
    if (!ticket) return null;

    const fee = ticket.calculateFee(this.pricingStrategy);
    const payment = new Payment(fee, method);
    payment.process();
    ticket.close(payment);

    const spot = ticket.spot;
    if (spot) {
      for (const floor of this.floors) {
        if (floor.floorNumber === spot.floorNumber) {
          floor.freeSpot(spot.id);
          break;
        }
      }
    }

    delete this.activeTickets[ticketId];
    this.notifyBoards();

    console.log(`${ticket.toString()} | Fee: $${fee.toFixed(2)} | ${payment.toString()}`);
    return ticket;
  }

  notifyBoards() {
    for (const board of this.boards) {
      for (const type of Object.values(SpotType)) {
        const floor = this.floors.find(f => f.floorNumber === board.floorNumber);
        board.update(type, floor ? floor.getAvailableSpots(type) : 0);
      }
    }
  }

  showBoards() {
    for (const board of this.boards) console.log(board.display());
  }

  getTotalAvailable() {
    return this.floors.reduce((sum, f) => sum + f.getTotalAvailable(), 0);
  }
}

// ============================================================
// Demo
// ============================================================
console.log('=== Parking Lot System Demo (JavaScript) ===\n');

const lot = ParkingLot.getInstance('Central Parking');

const compactFactory = new CompactSpotFactory();
const largeFactory = new LargeSpotFactory();
const handicappedFactory = new HandicappedSpotFactory();
const mcFactory = new MotorcycleSpotFactory();
const evFactory = new EVSpotFactory();

const floor1 = new Floor(1);
for (let i = 1; i <= 3; i++) floor1.addSpot(compactFactory.createSpot(`C1-${i}`, 1));
for (let i = 1; i <= 2; i++) floor1.addSpot(largeFactory.createSpot(`L1-${i}`, 1));
floor1.addSpot(handicappedFactory.createSpot('H1-1', 1));
floor1.addSpot(mcFactory.createSpot('M1-1', 1));
floor1.addSpot(evFactory.createSpot('E1-1', 1));
lot.addFloor(floor1);

const floor2 = new Floor(2);
for (let i = 1; i <= 2; i++) floor2.addSpot(compactFactory.createSpot(`C2-${i}`, 2));
floor2.addSpot(largeFactory.createSpot('L2-1', 2));
floor2.addSpot(evFactory.createSpot('E2-1', 2));
lot.addFloor(floor2);

lot.setPricingStrategy(new HourlyStrategy(4.5));

console.log(`Initial availability: ${lot.getTotalAvailable()} spots`);
lot.showBoards();

console.log('>>> Car ABC-1234 enters...');
const car = new Car('ABC-1234');
const t1 = lot.enter(car, SpotType.COMPACT);
if (t1) console.log(`Issued: ${t1.toString()}`);
lot.showBoards();

console.log('>>> Motorcycle M-XYZ enters...');
const mc = new MotorcycleVehicle('M-XYZ');
const t2 = lot.enter(mc, SpotType.MOTORCYCLE);
if (t2) console.log(`Issued: ${t2.toString()}`);
lot.showBoards();

console.log('>>> Truck T-999 enters...');
const truck = new Truck('T-999');
const t3 = lot.enter(truck, SpotType.LARGE);
if (t3) console.log(`Issued: ${t3.toString()}`);
else console.log('No large spot available!');
lot.showBoards();

console.log('>>> Car ABC-1234 exits...');
lot.exit('TKT-1', PaymentMethod.CREDIT_CARD);
lot.showBoards();

lot.setPricingStrategy(new DailyStrategy(25.0));
console.log('\n>>> Van V-555 enters (daily rate)...');
const van = new Van('V-555');
const t4 = lot.enter(van, SpotType.LARGE);

console.log('>>> Van V-555 exits...');
lot.exit('TKT-4', PaymentMethod.CASH);
lot.showBoards();

console.log('\n=== Demo Complete ===');
```

### 6.3 TypeScript

```typescript
// ============================================================
// Enums
// ============================================================
enum SpotType { COMPACT = 'COMPACT', LARGE = 'LARGE', HANDICAPPED = 'HANDICAPPED', MOTORCYCLE = 'MOTORCYCLE', EV = 'EV' }
enum VehicleType { CAR = 'CAR', TRUCK = 'TRUCK', MOTORCYCLE = 'MOTORCYCLE', VAN = 'VAN' }
enum SpotState { AVAILABLE = 'AVAILABLE', RESERVED = 'RESERVED', OCCUPIED = 'OCCUPIED', MAINTENANCE = 'MAINTENANCE' }
enum PaymentMethod { CASH = 'CASH', CREDIT_CARD = 'CREDIT_CARD' }
enum PaymentStatus { PENDING = 'PENDING', COMPLETED = 'COMPLETED', FAILED = 'FAILED', REFUNDED = 'REFUNDED' }

const SPOT_NAMES: Record<SpotType, string> = {
  [SpotType.COMPACT]: 'Compact', [SpotType.LARGE]: 'Large',
  [SpotType.HANDICAPPED]: 'Handicapped', [SpotType.MOTORCYCLE]: 'Motorcycle',
  [SpotType.EV]: 'EV Charging'
};

// ============================================================
// Vehicle
// ============================================================
abstract class Vehicle {
  constructor(public licensePlate: string, public type: VehicleType) {}
  abstract canFit(spot: SpotType): boolean;
}

class Car extends Vehicle {
  constructor(license: string) { super(license, VehicleType.CAR); }
  canFit(spot: SpotType): boolean {
    return spot === SpotType.COMPACT || spot === SpotType.LARGE || spot === SpotType.EV;
  }
}

class Truck extends Vehicle {
  constructor(license: string) { super(license, VehicleType.TRUCK); }
  canFit(spot: SpotType): boolean { return spot === SpotType.LARGE; }
}

class MotorcycleVehicle extends Vehicle {
  constructor(license: string) { super(license, VehicleType.MOTORCYCLE); }
  canFit(spot: SpotType): boolean {
    return spot === SpotType.MOTORCYCLE || spot === SpotType.COMPACT || spot === SpotType.LARGE;
  }
}

class Van extends Vehicle {
  constructor(license: string) { super(license, VehicleType.VAN); }
  canFit(spot: SpotType): boolean { return spot === SpotType.LARGE; }
}

// ============================================================
// ParkingSpot
// ============================================================
class ParkingSpot {
  public state: SpotState = SpotState.AVAILABLE;

  constructor(
    public id: string,
    public floorNumber: number,
    public spotType: SpotType
  ) {}

  isAvailable(): boolean { return this.state === SpotState.AVAILABLE; }

  assign(): boolean {
    if (this.state !== SpotState.AVAILABLE && this.state !== SpotState.RESERVED) return false;
    this.state = SpotState.OCCUPIED;
    return true;
  }

  release(): void { this.state = SpotState.AVAILABLE; }
  reserve(): void { if (this.state === SpotState.AVAILABLE) this.state = SpotState.RESERVED; }
  setMaintenance(): void { this.state = SpotState.MAINTENANCE; }
}

// ============================================================
// PricingStrategy (Strategy Pattern)
// ============================================================
interface PricingStrategy {
  calculate(hours: number): number;
}

class HourlyStrategy implements PricingStrategy {
  constructor(private ratePerHour: number) {}
  calculate(hours: number): number {
    return Math.max(1, Math.ceil(hours)) * this.ratePerHour;
  }
}

class DailyStrategy implements PricingStrategy {
  constructor(private dailyRate: number) {}
  calculate(hours: number): number {
    return Math.ceil(hours / 24) * this.dailyRate;
  }
}

class WeekendStrategy implements PricingStrategy {
  constructor(private weekendRate: number) {}
  calculate(hours: number): number {
    return Math.max(1, Math.ceil(hours)) * this.weekendRate;
  }
}

// ============================================================
// Payment
// ============================================================
let payCounter = 0;
class Payment {
  public paymentId: string;
  public status: PaymentStatus = PaymentStatus.PENDING;
  public timestamp: string;

  constructor(public amount: number, public method: PaymentMethod) {
    this.paymentId = `PAY-${++payCounter}`;
    this.timestamp = new Date().toISOString();
  }

  process(): boolean { this.status = PaymentStatus.COMPLETED; return true; }

  toString(): string {
    return `Payment[${this.paymentId}] $${this.amount.toFixed(2)} via ${
      this.method === PaymentMethod.CASH ? 'Cash' : 'CreditCard'
    } [${this.status}]`;
  }
}

// ============================================================
// Ticket
// ============================================================
let ticketCounter = 0;
class Ticket {
  public ticketId: string;
  public entryTime: Date;
  public exitTime: Date | null = null;
  public spot: ParkingSpot | null = null;
  public payment: Payment | null = null;

  constructor(public vehicle: Vehicle) {
    this.ticketId = `TKT-${++ticketCounter}`;
    this.entryTime = new Date();
  }

  assignSpot(spot: ParkingSpot): void { this.spot = spot; }
  calculateFee(strategy: PricingStrategy): number { return strategy.calculate(2.5); }

  close(payment: Payment): void {
    this.exitTime = new Date();
    this.payment = payment;
  }

  toString(): string {
    return `Ticket[${this.ticketId}] Spot:${this.spot ? this.spot.id : 'none'} Entry:${this.entryTime.toISOString()}`;
  }
}

// ============================================================
// SpotFactory (Factory Method Pattern)
// ============================================================
interface SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot;
}

class CompactSpotFactory implements SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot {
    return new ParkingSpot(id, floor, SpotType.COMPACT);
  }
}

class LargeSpotFactory implements SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot {
    return new ParkingSpot(id, floor, SpotType.LARGE);
  }
}

class HandicappedSpotFactory implements SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot {
    return new ParkingSpot(id, floor, SpotType.HANDICAPPED);
  }
}

class MotorcycleSpotFactory implements SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot {
    return new ParkingSpot(id, floor, SpotType.MOTORCYCLE);
  }
}

class EVSpotFactory implements SpotFactory {
  createSpot(id: string, floor: number): ParkingSpot {
    return new ParkingSpot(id, floor, SpotType.EV);
  }
}

// ============================================================
// DisplayBoard (Observer)
// ============================================================
class DisplayBoard {
  public counts: Record<SpotType, number>;

  constructor(public floorNumber: number) {
    this.counts = {} as Record<SpotType, number>;
    for (const type of Object.values(SpotType)) this.counts[type] = 0;
  }

  update(type: SpotType, count: number): void { this.counts[type] = count; }

  display(): string {
    let out = `--- Floor ${this.floorNumber} ---\n`;
    for (const [type, name] of Object.entries(SPOT_NAMES)) {
      out += `  ${name}: ${this.counts[type as SpotType]} available\n`;
    }
    return out;
  }
}

// ============================================================
// Floor
// ============================================================
class Floor {
  public spots: ParkingSpot[] = [];

  constructor(public floorNumber: number) {}

  addSpot(spot: ParkingSpot): void { this.spots.push(spot); }

  getAvailableSpots(type: SpotType): number {
    return this.spots.filter(s => s.spotType === type && s.isAvailable()).length;
  }

  getTotalAvailable(): number {
    return this.spots.filter(s => s.isAvailable()).length;
  }

  findAvailableSpot(vehicleType: VehicleType, preferredType: SpotType): ParkingSpot | null {
    return this.spots.find(s => s.spotType === preferredType && s.isAvailable()) || null;
  }

  occupySpot(spotId: string): void {
    const spot = this.spots.find(s => s.id === spotId);
    if (spot) spot.assign();
  }

  freeSpot(spotId: string): void {
    const spot = this.spots.find(s => s.id === spotId);
    if (spot) spot.release();
  }
}

// ============================================================
// ParkingLot (Singleton)
// ============================================================
class ParkingLot {
  private static instance: ParkingLot;
  public floors: Floor[] = [];
  public boards: DisplayBoard[] = [];
  public activeTickets: Record<string, Ticket> = {};
  public pricingStrategy: PricingStrategy = new HourlyStrategy(5.0);

  private constructor(public name: string) {}

  static getInstance(name: string = 'Main Lot'): ParkingLot {
    if (!ParkingLot.instance) ParkingLot.instance = new ParkingLot(name);
    return ParkingLot.instance;
  }

  addFloor(floor: Floor): void {
    this.floors.push(floor);
    this.boards.push(new DisplayBoard(floor.floorNumber));
  }

  setPricingStrategy(strategy: PricingStrategy): void { this.pricingStrategy = strategy; }

  enter(vehicle: Vehicle, preferredType: SpotType = SpotType.COMPACT): Ticket | null {
    for (const floor of this.floors) {
      const spot = floor.findAvailableSpot(vehicle.type, preferredType);
      if (spot && vehicle.canFit(spot.spotType)) {
        spot.assign();
        const ticket = new Ticket(vehicle);
        ticket.assignSpot(spot);
        this.activeTickets[ticket.ticketId] = ticket;
        this.notifyBoards();
        return ticket;
      }
    }
    return null;
  }

  exit(ticketId: string, method: PaymentMethod): Ticket | null {
    const ticket = this.activeTickets[ticketId];
    if (!ticket) return null;

    const fee = ticket.calculateFee(this.pricingStrategy);
    const payment = new Payment(fee, method);
    payment.process();
    ticket.close(payment);

    const spot = ticket.spot;
    if (spot) {
      for (const floor of this.floors) {
        if (floor.floorNumber === spot.floorNumber) {
          floor.freeSpot(spot.id);
          break;
        }
      }
    }

    delete this.activeTickets[ticketId];
    this.notifyBoards();

    console.log(`${ticket.toString()} | Fee: $${fee.toFixed(2)} | ${payment.toString()}`);
    return ticket;
  }

  notifyBoards(): void {
    for (const board of this.boards) {
      for (const type of Object.values(SpotType)) {
        const floor = this.floors.find(f => f.floorNumber === board.floorNumber);
        board.update(type, floor ? floor.getAvailableSpots(type) : 0);
      }
    }
  }

  showBoards(): void {
    for (const board of this.boards) console.log(board.display());
  }

  getTotalAvailable(): number {
    return this.floors.reduce((sum, f) => sum + f.getTotalAvailable(), 0);
  }
}

// ============================================================
// Demo
// ============================================================
console.log('=== Parking Lot System Demo (TypeScript) ===\n');

const lot = ParkingLot.getInstance('Central Parking');

const compactFactory = new CompactSpotFactory();
const largeFactory = new LargeSpotFactory();
const handicappedFactory = new HandicappedSpotFactory();
const mcFactory = new MotorcycleSpotFactory();
const evFactory = new EVSpotFactory();

const floor1 = new Floor(1);
for (let i = 1; i <= 3; i++) floor1.addSpot(compactFactory.createSpot(`C1-${i}`, 1));
for (let i = 1; i <= 2; i++) floor1.addSpot(largeFactory.createSpot(`L1-${i}`, 1));
floor1.addSpot(handicappedFactory.createSpot('H1-1', 1));
floor1.addSpot(mcFactory.createSpot('M1-1', 1));
floor1.addSpot(evFactory.createSpot('E1-1', 1));
lot.addFloor(floor1);

const floor2 = new Floor(2);
for (let i = 1; i <= 2; i++) floor2.addSpot(compactFactory.createSpot(`C2-${i}`, 2));
floor2.addSpot(largeFactory.createSpot('L2-1', 2));
floor2.addSpot(evFactory.createSpot('E2-1', 2));
lot.addFloor(floor2);

lot.setPricingStrategy(new HourlyStrategy(4.5));

console.log(`Initial availability: ${lot.getTotalAvailable()} spots`);
lot.showBoards();

console.log('>>> Car ABC-1234 enters...');
const car = new Car('ABC-1234');
const t1 = lot.enter(car, SpotType.COMPACT);
if (t1) console.log(`Issued: ${t1.toString()}`);
lot.showBoards();

console.log('>>> Motorcycle M-XYZ enters...');
const mc = new MotorcycleVehicle('M-XYZ');
const t2 = lot.enter(mc, SpotType.MOTORCYCLE);
if (t2) console.log(`Issued: ${t2.toString()}`);
lot.showBoards();

console.log('>>> Truck T-999 enters...');
const truck = new Truck('T-999');
const t3 = lot.enter(truck, SpotType.LARGE);
if (t3) console.log(`Issued: ${t3.toString()}`);
else console.log('No large spot available!');
lot.showBoards();

console.log('>>> Car ABC-1234 exits...');
lot.exit('TKT-1', PaymentMethod.CREDIT_CARD);
lot.showBoards();

lot.setPricingStrategy(new DailyStrategy(25.0));
console.log('\n>>> Van V-555 enters (daily rate)...');
const van = new Van('V-555');
const t4 = lot.enter(van, SpotType.LARGE);

console.log('>>> Van V-555 exits...');
lot.exit('TKT-4', PaymentMethod.CASH);
lot.showBoards();

console.log('\n=== Demo Complete ===');
```

---

## 7. Sequence Diagram

```mermaid
sequenceDiagram
    participant Driver
    participant EntryGate
    participant ParkingLot
    participant Floor
    participant ParkingSpot
    participant Ticket
    participant DisplayBoard
    participant ExitGate
    participant PaymentSystem

    Note over Driver,DisplayBoard: ENTRY FLOW
    Driver->>EntryGate: Request entry (vehicle info)
    EntryGate->>ParkingLot: findAndAssignSpot(vehicle)
    ParkingLot->>Floor: findAvailableSpot(vehicleType)
    Floor->>ParkingSpot: check availability
    ParkingSpot-->>Floor: available
    Floor-->>ParkingLot: spot assigned
    ParkingLot->>Ticket: create ticket
    ParkingLot->>ParkingSpot: assign() → OCCUPIED
    ParkingLot->>DisplayBoard: notifyBoards()
    DisplayBoard->>DisplayBoard: update counts
    ParkingLot-->>EntryGate: ticket + spot info
    EntryGate-->>Driver: Ticket issued, gate opens

    Note over Driver,DisplayBoard: EXIT FLOW
    Driver->>ExitGate: Present ticket
    ExitGate->>ParkingLot: exit(ticketId)
    ParkingLot->>Ticket: calculateFee(strategy)
    Ticket->>ParkingLot: fee amount
    ParkingLot->>Driver: Display fee
    Driver->>ExitGate: Submit payment
    ExitGate->>PaymentSystem: processPayment(amount, method)
    PaymentSystem-->>ExitGate: payment confirmed
    ExitGate->>ParkingLot: confirm payment
    ParkingLot->>Ticket: close(payment)
    ParkingLot->>Floor: freeSpot(spotId)
    Floor->>ParkingSpot: release() → AVAILABLE
    ParkingLot->>DisplayBoard: notifyBoards()
    DisplayBoard->>DisplayBoard: update counts
    ExitGate-->>Driver: Gate opens, thank you
```

---

## 8. Extensibility

### Adding a New Spot Type (e.g., `RVSpot`)
1. Add a new `SpotType` enum value: `RV = 'RV'`.
2. Add the name to `SPOT_NAMES`.
3. Create `RVSpotFactory implements SpotFactory` returning `ParkingSpot(id, floor, SpotType.RV)`.
4. Update `Vehicle.canFit()` implementations for vehicles that should use RV spots.
5. No existing factory, floor, or lot code needs modification — the new factory slots in at setup time.

### Adding a New Pricing Strategy (e.g., `PeakHourStrategy`)
1. Create a new class `PeakHourStrategy implements PricingStrategy` with its own `calculate()` logic.
2. Pass it to `ParkingLot.setPricingStrategy()` at runtime.
3. No domain classes (`Ticket`, `ParkingLot`) need changes — the `PricingStrategy` interface is the extension point.

### Adding a New Payment Method (e.g., `MobileWallet`)
1. Add a `PaymentMethod` enum value: `MOBILE_WALLET`.
2. Create a `MobileWalletPayment` subclass or extend `Payment.process()` to dispatch by method.
3. The `Payment` class already holds the method — extension is a matter of adding a branch or a strategy.

### Adding Real-time Reservation System
1. Add `reserve(vehicle, spotType, duration)` method to `ParkingLot`.
2. Set spot state to `RESERVED` on reservation, with an alarm/timer to release if not claimed.
3. `DisplayBoard` automatically reflects reserved spots (they are not `AVAILABLE`), so no board changes needed.

### Adding Dynamic Pricing
1. Implement `DynamicPricingStrategy implements PricingStrategy` that takes occupancy data from `ParkingLot.getTotalAvailable()`.
2. Pass the lot reference to the strategy constructor so it can query current demand.
3. The rest of the system remains unchanged.
