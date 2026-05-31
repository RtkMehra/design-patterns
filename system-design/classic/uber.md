# Uber/Lyft — Ride-Sharing Platform

## Problem Statement

Design a ride-sharing platform that connects riders with drivers in real-time. The system must handle GPS tracking, match riders to nearby drivers, calculate dynamic pricing based on supply and demand, manage the full trip lifecycle from request to completion, process payments, and maintain a rating system for trust and safety.

## Requirements

### Functional Requirements
- Rider can request a ride from a pickup location to a destination
- Driver matching based on proximity, availability, and vehicle type
- Real-time GPS tracking of drivers on a map
- Fare calculation with surge pricing during high demand
- Trip lifecycle management (REQUESTING → MATCHED → ARRIVING → IN_PROGRESS → COMPLETED)
- Payment processing with split fare option
- Rider and driver ratings after trip completion
- Estimated time of arrival (ETA) for driver and trip
- Ride type selection (economy, premium, XL, etc.)
- Ride history for both riders and drivers

### Non-Functional Requirements
- Low-latency driver matching (< 2 seconds)
- Handle 10M+ active users and 1M+ concurrent trips
- High availability (99.99%) — no rider should be stranded
- Consistent geospatial indexing for nearest-driver queries
- Secure payment processing (PCI-DSS compliant)
- Fair surge pricing with transparency
- Scalable to support global coverage

## Core Entities / Domain Model

| Entity | Description |
|--------|-------------|
| Rider | Person requesting a ride |
| Driver | Person providing transportation |
| Trip | A ride from pickup to destination |
| Location | GPS coordinates (lat, lng) with timestamp |
| RideRequest | An open request for a ride before matching |
| Fare | Pricing details including base fare, distance, time, surge |
| Payment | Transaction record for a completed trip |
| Rating | Score and feedback left by rider/driver |
| Vehicle | Driver's car with type, capacity, features |

## Design Patterns Used

| Pattern | Why It Applies |
|---------|----------------|
| **Strategy** | Pricing strategies — surge pricing during high demand, normal pricing during regular hours, flat pricing for scheduled rides. The pricing algorithm is swapped at runtime based on demand. |
| **State** | Trip lifecycle is a classic state machine: REQUESTING → MATCHED → DRIVER_ARRIVING → IN_PROGRESS → COMPLETED / CANCELLED. Each state has valid transitions and distinct behavior. |
| **Observer** | Real-time GPS location updates are pushed to riders via pub-sub. The rider subscribes to their matched driver's location stream. |
| **Mediator** | The matching engine mediates between riders and drivers. It processes ride requests, finds optimal drivers, and coordinates the handshake without direct rider-driver coupling. |
| **Command** | Ride requests, cancellations, and payment actions are encapsulated as commands for queuing, logging, and audit trails. |
| **Facade** | The ride booking flow (request → match → track → pay → rate) is exposed through a unified `RideService` facade that coordinates all subsystems. |

## Class Diagram

```mermaid
classDiagram
    class Rider {
        +String riderId
        +String name
        +String phoneNumber
        +PaymentMethod defaultPayment
        +Location currentLocation
        +requestRide()
        +cancelTrip()
        +rateDriver()
        +splitPayment()
        +getRideHistory()
    }

    class Driver {
        +String driverId
        +String name
        +String phoneNumber
        +Vehicle vehicle
        +DriverStatus status
        +Location currentLocation
        +double rating
        +acceptRide()
        +startTrip()
        +completeTrip()
        +updateLocation()
        +toggleAvailability()
    }

    class Trip {
        +String tripId
        +Rider rider
        +Driver driver
        +Location pickup
        +Location destination
        +TripState state
        +DateTime startTime
        +DateTime endTime
        +Fare fare
        +start()
        +cancel()
        +complete()
        +transitionTo()
    }

    class TripState {
        <<interface>>
        +handleRequest()
        +handleCancel()
        +handleComplete()
    }

    class RequestingState {
        +handleRequest()
        +handleCancel()
    }

    class MatchedState {
        +handleRequest()
        +handleCancel()
    }

    class InProgressState {
        +handleRequest()
        +handleCancel()
        +handleComplete()
    }

    class CompletedState {
        +handleRequest()
        +handleCancel()
    }

    class Location {
        +double latitude
        +double longitude
        +DateTime timestamp
        +distanceTo()
    }

    class RideRequest {
        +String requestId
        +Rider rider
        +Location pickup
        +Location destination
        +RideType rideType
        +RequestStatus status
        +DateTime createdAt
        +matchDriver()
        +expire()
    }

    class PricingStrategy {
        <<interface>>
        +calculateFare()
    }

    class NormalPricing {
        +calculateFare()
    }

    class SurgePricing {
        +calculateFare()
    }

    class FlatPricing {
        +calculateFare()
    }

    class Fare {
        +double baseFare
        +double distanceCharge
        +double timeCharge
        +double surgeMultiplier
        +double total
        +calculate()
    }

    class MatchingEngine {
        +findNearestDrivers()
        +matchRiderToDriver()
        +calculateETA()
        +calculateSurgeMultiplier()
    }

    class RideServiceFacade {
        +requestRide()
        +cancelRide()
        +trackTrip()
        +processPayment()
        +rateTrip()
    }

    class Payment {
        +String paymentId
        +String tripId
        +double amount
        +PaymentStatus status
        +PaymentMethod method
        +process()
        +refund()
        +split()
    }

    class Rating {
        +String ratingId
        +String tripId
        +String fromUserId
        +String toUserId
        +int score
        +String comment
    }

    Trip --> TripState : state
    TripState <|.. RequestingState
    TripState <|.. MatchedState
    TripState <|.. InProgressState
    TripState <|.. CompletedState
    Fare --> PricingStrategy : uses
    PricingStrategy <|.. NormalPricing
    PricingStrategy <|.. SurgePricing
    PricingStrategy <|.. FlatPricing
    Trip "1" --> "1" Fare : has
    Trip "1" --> "0..1" Payment : has
    Trip "1" --> "0..2" Rating : has
    Rider "1" --> "*" Trip : requests
    Driver "1" --> "*" Trip : drives
    RideRequest --> MatchingEngine : processed by
    RideServiceFacade --> Rider
    RideServiceFacade --> Driver
    RideServiceFacade --> Trip
    RideServiceFacade --> Payment
```

## Implementation

### C++ Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <functional>
#include <chrono>
#include <random>
#include <cmath>
#include <unordered_map>
#include <map>
#include <set>
#include <queue>
#include <mutex>
#include <sstream>
#include <iomanip>
#include <limits>

// ---------- Enums ----------
enum class TripStateType { REQUESTING, MATCHED, DRIVER_ARRIVING, IN_PROGRESS, COMPLETED, CANCELLED };
enum class DriverStatus { AVAILABLE, BUSY, OFFLINE };
enum class RideType { ECONOMY, PREMIUM, XL, LUXURY };
enum class PaymentStatus { PENDING, PROCESSED, REFUNDED };
enum class RequestStatus { PENDING, MATCHED, EXPIRED, CANCELLED };

// ---------- Value Objects ----------
using UserId = std::string;
using TripId = std::string;

struct Location {
    double latitude;
    double longitude;
    std::chrono::system_clock::time_point timestamp;

    Location(double lat = 0, double lng = 0)
        : latitude(lat), longitude(lng),
          timestamp(std::chrono::system_clock::now()) {}

    double distanceTo(const Location& other) const {
        double dlat = (other.latitude - latitude) * M_PI / 180.0;
        double dlng = (other.longitude - longitude) * M_PI / 180.0;
        double a = std::sin(dlat / 2) * std::sin(dlat / 2) +
                   std::cos(latitude * M_PI / 180.0) *
                   std::cos(other.latitude * M_PI / 180.0) *
                   std::sin(dlng / 2) * std::sin(dlng / 2);
        double c = 2 * std::atan2(std::sqrt(a), std::sqrt(1 - a));
        return 6371.0 * c;
    }

    std::string toString() const {
        std::ostringstream oss;
        oss << std::fixed << std::setprecision(6) << latitude << ", " << longitude;
        return oss.str();
    }
};

// ---------- Forward Declarations ----------
class Trip;
class Rider;
class Driver;
class PricingStrategy;

// ---------- Fare ----------
class Fare {
public:
    double baseFare = 0;
    double distanceCharge = 0;
    double timeCharge = 0;
    double surgeMultiplier = 1.0;
    double total = 0;

    void calculate() {
        total = (baseFare + distanceCharge + timeCharge) * surgeMultiplier;
    }

    std::string toString() const {
        std::ostringstream oss;
        oss << "$" << std::fixed << std::setprecision(2) << total
            << " (base: $" << baseFare << ", dist: $" << distanceCharge
            << ", time: $" << timeCharge << ", surge: " << surgeMultiplier << "x)";
        return oss.str();
    }
};

// ---------- Strategy Pattern: Pricing ----------
class PricingStrategy {
public:
    virtual ~PricingStrategy() = default;
    virtual Fare calculateFare(double distanceKm, double durationMin, RideType type) = 0;
    virtual std::string getName() const = 0;
};

class NormalPricing : public PricingStrategy {
public:
    Fare calculateFare(double distanceKm, double durationMin, RideType type) override {
        Fare fare;
        switch (type) {
            case RideType::ECONOMY:
                fare.baseFare = 2.50; fare.distanceCharge = distanceKm * 1.20;
                fare.timeCharge = durationMin * 0.15; break;
            case RideType::PREMIUM:
                fare.baseFare = 5.00; fare.distanceCharge = distanceKm * 2.00;
                fare.timeCharge = durationMin * 0.30; break;
            case RideType::XL:
                fare.baseFare = 4.00; fare.distanceCharge = distanceKm * 1.80;
                fare.timeCharge = durationMin * 0.25; break;
            case RideType::LUXURY:
                fare.baseFare = 10.00; fare.distanceCharge = distanceKm * 3.50;
                fare.timeCharge = durationMin * 0.50; break;
        }
        fare.surgeMultiplier = 1.0;
        fare.calculate();
        return fare;
    }
    std::string getName() const override { return "Normal"; }
};

class SurgePricing : public PricingStrategy {
public:
    explicit SurgePricing(double multiplier) : m_multiplier(multiplier) {}
    Fare calculateFare(double distanceKm, double durationMin, RideType type) override {
        NormalPricing normal;
        Fare fare = normal.calculateFare(distanceKm, durationMin, type);
        fare.surgeMultiplier = m_multiplier;
        fare.calculate();
        std::cout << "[SurgePricing] Surge multiplier: " << m_multiplier << "x\n";
        return fare;
    }
    std::string getName() const override { return "Surge (" + std::to_string(m_multiplier) + "x)"; }
private:
    double m_multiplier;
};

class FlatPricing : public PricingStrategy {
public:
    explicit FlatPricing(double flatRate) : m_flatRate(flatRate) {}
    Fare calculateFare(double distanceKm, double durationMin, RideType type) override {
        Fare fare;
        fare.baseFare = m_flatRate;
        fare.total = m_flatRate;
        return fare;
    }
    std::string getName() const override { return "Flat ($" + std::to_string(m_flatRate) + ")"; }
private:
    double m_flatRate;
};

// ---------- State Pattern: Trip States ----------
class TripState {
public:
    virtual ~TripState() = default;
    virtual void handleRequest(std::shared_ptr<Trip> trip) = 0;
    virtual void handleCancel(std::shared_ptr<Trip> trip) = 0;
    virtual void handleComplete(std::shared_ptr<Trip> trip) = 0;
    virtual TripStateType getType() const = 0;
};

class RequestingState : public TripState {
public:
    void handleRequest(std::shared_ptr<Trip> trip) override;
    void handleCancel(std::shared_ptr<Trip> trip) override;
    void handleComplete(std::shared_ptr<Trip> trip) override {
        std::cout << "[State] Cannot complete a trip in REQUESTING state\n";
    }
    TripStateType getType() const override { return TripStateType::REQUESTING; }
};

class MatchedState : public TripState {
public:
    void handleRequest(std::shared_ptr<Trip> trip) override {
        std::cout << "[State] Trip already has a driver assigned\n";
    }
    void handleCancel(std::shared_ptr<Trip> trip) override;
    void handleComplete(std::shared_ptr<Trip> trip) override {
        std::cout << "[State] Cannot complete a trip in MATCHED state\n";
    }
    TripStateType getType() const override { return TripStateType::MATCHED; }
};

class InProgressState : public TripState {
public:
    void handleRequest(std::shared_ptr<Trip> trip) override {
        std::cout << "[State] Trip already in progress\n";
    }
    void handleCancel(std::shared_ptr<Trip> trip) override {
        std::cout << "[State] Cannot cancel — trip is in progress\n";
    }
    void handleComplete(std::shared_ptr<Trip> trip) override;
    TripStateType getType() const override { return TripStateType::IN_PROGRESS; }
};

class CompletedState : public TripState {
public:
    void handleRequest(std::shared_ptr<Trip> trip) override { std::cout << "[State] Trip already completed\n"; }
    void handleCancel(std::shared_ptr<Trip> trip) override { std::cout << "[State] Cannot cancel completed trip\n"; }
    void handleComplete(std::shared_ptr<Trip> trip) override { std::cout << "[State] Already completed\n"; }
    TripStateType getType() const override { return TripStateType::COMPLETED; }
};

class CancelledState : public TripState {
public:
    void handleRequest(std::shared_ptr<Trip> trip) override { std::cout << "[State] Trip was cancelled\n"; }
    void handleCancel(std::shared_ptr<Trip> trip) override { std::cout << "[State] Already cancelled\n"; }
    void handleComplete(std::shared_ptr<Trip> trip) override { std::cout << "[State] Cannot complete cancelled trip\n"; }
    TripStateType getType() const override { return TripStateType::CANCELLED; }
};

// ---------- Trip (Context for State pattern) ----------
class Trip : public std::enable_shared_from_this<Trip> {
public:
    Trip(TripId id, std::shared_ptr<Rider> rider, Location pickup, Location destination)
        : m_id(std::move(id)), m_rider(std::move(rider)),
          m_pickup(pickup), m_destination(destination),
          m_state(std::make_shared<RequestingState>()),
          m_startTime(std::chrono::system_clock::now()) {}

    void setDriver(std::shared_ptr<Driver> driver) { m_driver = std::move(driver); }
    void setFare(const Fare& fare) { m_fare = fare; }

    void transitionTo(std::shared_ptr<TripState> newState) {
        m_state = std::move(newState);
        std::cout << "[Trip] State transition → " << stateToString(m_state->getType()) << "\n";
    }

    void requestMatch() { m_state->handleRequest(shared_from_this()); }
    void cancel() { m_state->handleCancel(shared_from_this()); }
    void complete() { m_state->handleComplete(shared_from_this()); }

    std::shared_ptr<Driver> getDriver() const { return m_driver; }
    std::shared_ptr<Rider> getRider() const { return m_rider; }
    const TripId& getTripId() const { return m_id; }
    TripStateType getStateType() const { return m_state->getType(); }
    const Location& getPickup() const { return m_pickup; }
    const Location& getDestination() const { return m_destination; }
    const Fare& getFare() const { return m_fare; }

    static std::string stateToString(TripStateType t) {
        switch (t) {
            case TripStateType::REQUESTING: return "REQUESTING";
            case TripStateType::MATCHED: return "MATCHED";
            case TripStateType::DRIVER_ARRIVING: return "DRIVER_ARRIVING";
            case TripStateType::IN_PROGRESS: return "IN_PROGRESS";
            case TripStateType::COMPLETED: return "COMPLETED";
            case TripStateType::CANCELLED: return "CANCELLED";
        }
        return "UNKNOWN";
    }

private:
    TripId m_id;
    std::shared_ptr<Rider> m_rider;
    std::shared_ptr<Driver> m_driver;
    Location m_pickup;
    Location m_destination;
    std::shared_ptr<TripState> m_state;
    Fare m_fare;
    std::chrono::system_clock::time_point m_startTime;
};

void RequestingState::handleRequest(std::shared_ptr<Trip> trip) {
    std::cout << "[State] Trip " << trip->getTripId() << ": REQUESTING → waiting for driver\n";
}
void RequestingState::handleCancel(std::shared_ptr<Trip> trip) {
    std::cout << "[State] Trip " << trip->getTripId() << ": CANCELLED\n";
    trip->transitionTo(std::make_shared<CancelledState>());
}
void MatchedState::handleCancel(std::shared_ptr<Trip> trip) {
    std::cout << "[State] Trip " << trip->getTripId() << ": CANCELLED (was matched)\n";
    trip->transitionTo(std::make_shared<CancelledState>());
}
void InProgressState::handleComplete(std::shared_ptr<Trip> trip) {
    std::cout << "[State] Trip " << trip->getTripId() << ": COMPLETED!\n";
    trip->transitionTo(std::make_shared<CompletedState>());
}

// ---------- LocationTracker (Observer Subject) ----------
using LocationObserver = std::function<void(const std::string& driverId, const Location&)>;

class LocationTracker {
public:
    void updateLocation(const std::string& driverId, const Location& loc) {
        m_locations[driverId] = loc;
        notifyObservers(driverId, loc);
    }
    Location getLocation(const std::string& driverId) const {
        auto it = m_locations.find(driverId);
        return it != m_locations.end() ? it->second : Location();
    }
    void subscribe(const std::string& riderId, LocationObserver obs) {
        m_subscriptions[riderId].push_back(std::move(obs));
    }
private:
    void notifyObservers(const std::string& driverId, const Location& loc) {
        for (auto& [riderId, observers] : m_subscriptions)
            for (auto& obs : observers) obs(driverId, loc);
    }
    std::unordered_map<std::string, Location> m_locations;
    std::unordered_map<std::string, std::vector<LocationObserver>> m_subscriptions;
};

// ---------- MatchingEngine (Mediator) ----------
class MatchingEngine {
public:
    MatchingEngine() : m_locationTracker(std::make_shared<LocationTracker>()) {}

    void registerDriver(std::shared_ptr<Driver> driver) {
        m_availableDrivers[driver->getDriverId()] = driver;
        m_allDrivers[driver->getDriverId()] = driver;
    }

    void markDriverBusy(const std::string& id) { m_availableDrivers.erase(id); }
    void markDriverAvailable(const std::string& id) {
        if (auto it = m_allDrivers.find(id); it != m_allDrivers.end())
            m_availableDrivers[id] = it->second;
    }

    std::shared_ptr<Driver> findNearestDriver(const Location& pickup, RideType type) {
        std::shared_ptr<Driver> nearest;
        double minDist = std::numeric_limits<double>::max();
        for (auto& [id, driver] : m_availableDrivers) {
            if (driver->getStatus() == DriverStatus::AVAILABLE) {
                Location driverLoc = m_locationTracker->getLocation(id);
                double dist = pickup.distanceTo(driverLoc);
                if (dist < minDist) { minDist = dist; nearest = driver; }
            }
        }
        if (nearest)
            std::cout << "[MatchingEngine] Found " << nearest->getName()
                      << " at " << minDist << "km\n";
        return nearest;
    }

    double calculateSurgeMultiplier(int activeRequests, int availableDrivers) {
        if (availableDrivers == 0) return 3.0;
        double ratio = static_cast<double>(activeRequests) / availableDrivers;
        if (ratio > 5.0) return 3.0;
        if (ratio > 3.0) return 2.0;
        if (ratio > 1.5) return 1.5;
        return 1.0;
    }

    std::shared_ptr<LocationTracker> getLocationTracker() const { return m_locationTracker; }

private:
    std::unordered_map<std::string, std::shared_ptr<Driver>> m_availableDrivers;
    std::unordered_map<std::string, std::shared_ptr<Driver>> m_allDrivers;
    std::shared_ptr<LocationTracker> m_locationTracker;
};

// ---------- Command Pattern ----------
class RideCommand {
public:
    virtual ~RideCommand() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
    virtual std::string description() const = 0;
};

class RequestRideCommand : public RideCommand {
public:
    RequestRideCommand(std::shared_ptr<Rider> rider, Location pickup,
                       Location destination, RideType type, std::shared_ptr<MatchingEngine> engine)
        : m_rider(std::move(rider)), m_pickup(pickup), m_destination(destination),
          m_rideType(type), m_engine(std::move(engine)) {}

    void execute() override {
        auto driver = m_engine->findNearestDriver(m_pickup, m_rideType);
        if (driver) {
            m_matchedDriver = driver;
            m_engine->markDriverBusy(driver->getDriverId());
            std::cout << "[Command] Ride matched with " << driver->getName() << "\n";
        } else {
            std::cout << "[Command] No drivers available\n";
        }
    }

    void undo() override {
        if (m_matchedDriver) {
            m_engine->markDriverAvailable(m_matchedDriver->getDriverId());
            std::cout << "[Command] Undo: freed " << m_matchedDriver->getName() << "\n";
        }
    }

    std::string description() const override { return "RequestRide: " + m_rider->getName(); }
    std::shared_ptr<Driver> getMatchedDriver() const { return m_matchedDriver; }

private:
    std::shared_ptr<Rider> m_rider;
    Location m_pickup, m_destination;
    RideType m_rideType;
    std::shared_ptr<MatchingEngine> m_engine;
    std::shared_ptr<Driver> m_matchedDriver;
};

// ---------- Payment ----------
class Payment {
public:
    Payment(std::string paymentId, std::string tripId, double amount)
        : m_paymentId(std::move(paymentId)), m_tripId(std::move(tripId)),
          m_amount(amount), m_status(PaymentStatus::PENDING) {}

    void process() {
        m_status = PaymentStatus::PROCESSED;
        std::cout << "[Payment] Processed $" << std::fixed << std::setprecision(2)
                  << m_amount << " for trip " << m_tripId << "\n";
    }

    void splitWith(const std::vector<std::string>& riders) {
        double each = m_amount / (riders.size() + 1);
        std::cout << "[Payment] Split $" << std::fixed << std::setprecision(2)
                  << m_amount << " among " << (riders.size() + 1) << ": $"
                  << each << " each\n";
    }

private:
    std::string m_paymentId, m_tripId;
    double m_amount;
    PaymentStatus m_status;
};

// ---------- Rating ----------
class Rating {
public:
    Rating(std::string ratingId, UserId from, UserId to, int score, std::string comment)
        : m_ratingId(std::move(ratingId)), m_from(std::move(from)), m_to(std::move(to)),
          m_score(score), m_comment(std::move(comment)) {}
private:
    std::string m_ratingId, m_from, m_to, m_comment;
    int m_score;
};

// ---------- Vehicle ----------
class Vehicle {
public:
    Vehicle(std::string make, std::string model, int year, RideType type, int capacity)
        : m_make(std::move(make)), m_model(std::move(model)), m_year(year),
          m_type(type), m_capacity(capacity) {}
    RideType getType() const { return m_type; }
private:
    std::string m_make, m_model;
    int m_year, m_capacity;
    RideType m_type;
};

// ---------- Rider ----------
class Rider : public std::enable_shared_from_this<Rider> {
public:
    Rider(std::string id, std::string name) : m_id(std::move(id)), m_name(std::move(name)) {}
    const std::string& getRiderId() const { return m_id; }
    const std::string& getName() const { return m_name; }
private:
    std::string m_id, m_name;
};

// ---------- Driver ----------
class Driver : public std::enable_shared_from_this<Driver> {
public:
    Driver(std::string id, std::string name, Vehicle vehicle)
        : m_id(std::move(id)), m_name(std::move(name)),
          m_vehicle(std::move(vehicle)), m_status(DriverStatus::AVAILABLE) {}

    void acceptRide(std::shared_ptr<Trip> trip) {
        std::cout << "[Driver] " << m_name << " accepted trip " << trip->getTripId() << "\n";
        trip->setDriver(shared_from_this());
        trip->transitionTo(std::make_shared<MatchedState>());
        m_status = DriverStatus::BUSY;
    }

    void startTrip(std::shared_ptr<Trip> trip) {
        trip->transitionTo(std::make_shared<InProgressState>());
        std::cout << "[Driver] Trip " << trip->getTripId() << " started\n";
    }

    void completeTrip(std::shared_ptr<Trip> trip) {
        trip->complete();
        m_status = DriverStatus::AVAILABLE;
    }

    void updateLocation(Location loc, std::shared_ptr<LocationTracker> tracker) {
        m_currentLocation = loc;
        tracker->updateLocation(m_id, loc);
    }

    void setStatus(DriverStatus s) { m_status = s; }
    DriverStatus getStatus() const { return m_status; }
    const std::string& getDriverId() const { return m_id; }
    const std::string& getName() const { return m_name; }
    const Vehicle& getVehicle() const { return m_vehicle; }

private:
    std::string m_id, m_name;
    Vehicle m_vehicle;
    DriverStatus m_status;
    Location m_currentLocation;
};

// ---------- RideServiceFacade (Facade Pattern) ----------
class RideServiceFacade {
public:
    RideServiceFacade() : m_matchingEngine(std::make_shared<MatchingEngine>()) {}

    void registerRider(std::shared_ptr<Rider> rider) { m_riders[rider->getRiderId()] = rider; }

    void registerDriver(std::shared_ptr<Driver> driver) {
        m_drivers[driver->getDriverId()] = driver;
        m_matchingEngine->registerDriver(driver);
    }

    std::shared_ptr<Trip> requestRide(UserId riderId, Location pickup,
                                       Location destination, RideType type) {
        auto rider = m_riders[riderId];
        if (!rider) return nullptr;

        auto trip = std::make_shared<Trip>(
            "trip_" + std::to_string(m_tripCounter++), rider, pickup, destination);

        int activeRequests = 10;
        int availableDrivers = m_drivers.size();
        double surge = m_matchingEngine->calculateSurgeMultiplier(activeRequests, availableDrivers);

        std::shared_ptr<PricingStrategy> strategy;
        if (surge > 1.0) strategy = std::make_shared<SurgePricing>(surge);
        else strategy = std::make_shared<NormalPricing>();

        Fare fare = strategy->calculateFare(pickup.distanceTo(destination), 15.0, type);
        trip->setFare(fare);
        std::cout << "[Facade] Fare: " << fare.toString() << " (" << strategy->getName() << ")\n";

        auto driver = m_matchingEngine->findNearestDriver(pickup, type);
        if (driver) { driver->acceptRide(trip); m_matchingEngine->markDriverBusy(driver->getDriverId()); }

        m_trips[trip->getTripId()] = trip;
        trip->requestMatch();
        return trip;
    }

    bool processPayment(const TripId& tripId) {
        auto it = m_trips.find(tripId);
        if (it == m_trips.end() || it->second->getStateType() != TripStateType::COMPLETED) return false;
        auto payment = std::make_shared<Payment>("pay_" + tripId, tripId, it->second->getFare().total);
        payment->process();
        m_payments[tripId] = payment;
        return true;
    }

    void rateTrip(const TripId& tripId, UserId from, UserId to, int score, const std::string& comment) {
        auto rating = std::make_shared<Rating>("r_" + tripId, from, to, score, comment);
        m_ratings.push_back(rating);
        std::cout << "[Facade] Rating: " << score << "/5 by " << from << " for " << to << "\n";
    }

    std::shared_ptr<MatchingEngine> getMatchingEngine() const { return m_matchingEngine; }

private:
    std::shared_ptr<MatchingEngine> m_matchingEngine;
    std::unordered_map<UserId, std::shared_ptr<Rider>> m_riders;
    std::unordered_map<UserId, std::shared_ptr<Driver>> m_drivers;
    std::unordered_map<TripId, std::shared_ptr<Trip>> m_trips;
    std::unordered_map<TripId, std::shared_ptr<Payment>> m_payments;
    std::vector<std::shared_ptr<Rating>> m_ratings;
    int m_tripCounter = 1000;
};

// ---------- Main ----------
int main() {
    std::cout << "=== Uber/Lyft Ride-Sharing Demo ===\n\n";

    RideServiceFacade rideService;

    auto alice = std::make_shared<Rider>("rider_001", "Alice");
    auto bob = std::make_shared<Rider>("rider_002", "Bob");
    rideService.registerRider(alice);
    rideService.registerRider(bob);

    Vehicle toyota("Toyota", "Camry", 2022, RideType::ECONOMY, 4);
    Vehicle bmw("BMW", "7 Series", 2023, RideType::LUXURY, 4);

    auto carlos = std::make_shared<Driver>("driver_001", "Carlos", toyota);
    auto elena = std::make_shared<Driver>("driver_002", "Elena", bmw);
    rideService.registerDriver(carlos);
    rideService.registerDriver(elena);

    auto tracker = rideService.getMatchingEngine()->getLocationTracker();
    carlos->updateLocation(Location(40.7128, -74.0060), tracker);
    elena->updateLocation(Location(40.7200, -74.0100), tracker);

    tracker->subscribe("rider_001", [](const std::string& did, const Location& loc) {
        std::cout << "[GPS] Driver " << did << " at " << loc.toString() << "\n";
    });

    std::cout << "\n--- Alice requests Economy ride ---\n";
    Location home(40.7484, -73.9856);
    Location office(40.7614, -73.9776);
    auto trip1 = rideService.requestRide("rider_001", home, office, RideType::ECONOMY);

    std::cout << "\n--- GPS updates ---\n";
    carlos->updateLocation(Location(40.7500, -73.9900), tracker);
    carlos->updateLocation(Location(40.7540, -73.9860), tracker);

    std::cout << "\n--- Trip lifecycle ---\n";
    carlos->startTrip(trip1);
    carlos->completeTrip(trip1);

    std::cout << "\n--- Payment & rating ---\n";
    rideService.processPayment(trip1->getTripId());
    rideService.rateTrip(trip1->getTripId(), "rider_001", "driver_001", 5, "Great!");

    std::cout << "\n=== Demo Complete ===\n";
    return 0;
}
```

### JavaScript Implementation

```javascript
// ---------- Enums ----------
const TripStateType = Object.freeze({
  REQUESTING: 'REQUESTING', MATCHED: 'MATCHED', DRIVER_ARRIVING: 'DRIVER_ARRIVING',
  IN_PROGRESS: 'IN_PROGRESS', COMPLETED: 'COMPLETED', CANCELLED: 'CANCELLED'
});
const DriverStatus = Object.freeze({ AVAILABLE: 'AVAILABLE', BUSY: 'BUSY', OFFLINE: 'OFFLINE' });
const RideType = Object.freeze({ ECONOMY: 0, PREMIUM: 1, XL: 2, LUXURY: 3 });
const PaymentStatus = Object.freeze({ PENDING: 'PENDING', PROCESSED: 'PROCESSED', REFUNDED: 'REFUNDED' });

// ---------- Location ----------
class Location {
  constructor(latitude = 0, longitude = 0) {
    this.latitude = latitude; this.longitude = longitude;
    this.timestamp = new Date();
  }
  distanceTo(other) {
    const dlat = (other.latitude - this.latitude) * Math.PI / 180;
    const dlng = (other.longitude - this.longitude) * Math.PI / 180;
    return 6371 * 2 * Math.atan2(Math.sqrt(
      Math.sin(dlat/2)**2 + Math.cos(this.latitude*Math.PI/180) *
      Math.cos(other.latitude*Math.PI/180) * Math.sin(dlng/2)**2
    ), Math.sqrt(1 - (
      Math.sin(dlat/2)**2 + Math.cos(this.latitude*Math.PI/180) *
      Math.cos(other.latitude*Math.PI/180) * Math.sin(dlng/2)**2
    )));
  }
  toString() { return `${this.latitude.toFixed(6)}, ${this.longitude.toFixed(6)}`; }
}

// ---------- Fare ----------
class Fare {
  constructor() {
    this.baseFare = 0; this.distanceCharge = 0; this.timeCharge = 0;
    this.surgeMultiplier = 1.0; this.total = 0;
  }
  calculate() { this.total = (this.baseFare + this.distanceCharge + this.timeCharge) * this.surgeMultiplier; }
  toString() {
    return `$${this.total.toFixed(2)} (base: $${this.baseFare.toFixed(2)}, ` +
      `dist: $${this.distanceCharge.toFixed(2)}, surge: ${this.surgeMultiplier}x)`;
  }
}

// ---------- Strategy Pattern ----------
class PricingStrategy {
  calculateFare(distanceKm, durationMin, type) { throw new Error('Not implemented'); }
  getName() { throw new Error('Not implemented'); }
}

class NormalPricing extends PricingStrategy {
  calculateFare(distanceKm, durationMin, type) {
    const fare = new Fare();
    switch (type) {
      case RideType.ECONOMY: fare.baseFare = 2.50; fare.distanceCharge = distanceKm * 1.20; fare.timeCharge = durationMin * 0.15; break;
      case RideType.PREMIUM: fare.baseFare = 5.00; fare.distanceCharge = distanceKm * 2.00; fare.timeCharge = durationMin * 0.30; break;
      case RideType.XL: fare.baseFare = 4.00; fare.distanceCharge = distanceKm * 1.80; fare.timeCharge = durationMin * 0.25; break;
      case RideType.LUXURY: fare.baseFare = 10.00; fare.distanceCharge = distanceKm * 3.50; fare.timeCharge = durationMin * 0.50; break;
    }
    fare.calculate(); return fare;
  }
  getName() { return 'Normal'; }
}

class SurgePricing extends PricingStrategy {
  constructor(multiplier) { super(); this._multiplier = multiplier; }
  calculateFare(distanceKm, durationMin, type) {
    const fare = new NormalPricing().calculateFare(distanceKm, durationMin, type);
    fare.surgeMultiplier = this._multiplier; fare.calculate();
    console.log(`[SurgePricing] Surge: ${this._multiplier}x`);
    return fare;
  }
  getName() { return `Surge (${this._multiplier}x)`; }
}

// ---------- State Pattern ----------
class TripState {
  handleRequest(trip) { throw new Error('Not implemented'); }
  handleCancel(trip) { throw new Error('Not implemented'); }
  handleComplete(trip) { throw new Error('Not implemented'); }
  getType() { throw new Error('Not implemented'); }
}

class RequestingState extends TripState {
  handleRequest(trip) { console.log(`[State] ${trip.id}: REQUESTING`); }
  handleCancel(trip) { console.log(`[State] ${trip.id}: CANCELLED`); trip._transitionTo(new CancelledState()); }
  handleComplete() { console.log('[State] Cannot complete in REQUESTING'); }
  getType() { return TripStateType.REQUESTING; }
}

class MatchedState extends TripState {
  handleRequest() { console.log('[State] Already has driver'); }
  handleCancel(trip) { console.log(`[State] ${trip.id}: CANCELLED (matched)`); trip._transitionTo(new CancelledState()); }
  handleComplete() { console.log('[State] Cannot complete in MATCHED'); }
  getType() { return TripStateType.MATCHED; }
}

class InProgressState extends TripState {
  handleRequest() { console.log('[State] Already in progress'); }
  handleCancel() { console.log('[State] Cannot cancel in progress'); }
  handleComplete(trip) { console.log(`[State] ${trip.id}: COMPLETED!`); trip._transitionTo(new CompletedState()); }
  getType() { return TripStateType.IN_PROGRESS; }
}

class CompletedState extends TripState {
  handleRequest() { console.log('[State] Already completed'); }
  handleCancel() { console.log('[State] Cannot cancel completed'); }
  handleComplete() { console.log('[State] Already completed'); }
  getType() { return TripStateType.COMPLETED; }
}

class CancelledState extends TripState {
  handleRequest() { console.log('[State] Was cancelled'); }
  handleCancel() { console.log('[State] Already cancelled'); }
  handleComplete() { console.log('[State] Cannot complete cancelled'); }
  getType() { return TripStateType.CANCELLED; }
}

// ---------- Trip ----------
class Trip {
  constructor(id, rider, pickup, destination) {
    this.id = id; this.rider = rider; this.driver = null;
    this.pickup = pickup; this.destination = destination;
    this._state = new RequestingState(); this.fare = null;
    this.startTime = new Date();
  }
  _transitionTo(newState) { this._state = newState; console.log(`[Trip] → ${newState.getType()}`); }
  requestMatch() { this._state.handleRequest(this); }
  cancel() { this._state.handleCancel(this); }
  complete() { this._state.handleComplete(this); }
  get stateType() { return this._state.getType(); }
}

// ---------- LocationTracker ----------
class LocationTracker {
  constructor() { this._locations = new Map(); this._subscriptions = new Map(); }
  updateLocation(driverId, location) {
    this._locations.set(driverId, location);
    for (const [, obs] of this._subscriptions) for (const o of obs) o(driverId, location);
  }
  getLocation(driverId) { return this._locations.get(driverId) || null; }
  subscribe(riderId, observer) {
    if (!this._subscriptions.has(riderId)) this._subscriptions.set(riderId, []);
    this._subscriptions.get(riderId).push(observer);
  }
}

// ---------- MatchingEngine ----------
class MatchingEngine {
  constructor() {
    this._available = new Map(); this._all = new Map();
    this.locationTracker = new LocationTracker();
  }
  registerDriver(d) { this._all.set(d.driverId, d); this._available.set(d.driverId, d); }
  markBusy(id) { this._available.delete(id); }
  markAvailable(id) { const d = this._all.get(id); if (d) this._available.set(id, d); }
  findNearestDriver(pickup, type) {
    let nearest = null, minDist = Infinity;
    for (const [, d] of this._available) {
      const loc = this.locationTracker.getLocation(d.driverId);
      if (loc) { const dist = pickup.distanceTo(loc); if (dist < minDist) { minDist = dist; nearest = d; } }
    }
    if (nearest) console.log(`[Matching] Found ${nearest.name} at ${minDist.toFixed(2)}km`);
    return nearest;
  }
  calcSurge(active, avail) {
    if (avail === 0) return 3.0; const r = active / avail;
    return r > 5 ? 3.0 : r > 3 ? 2.0 : r > 1.5 ? 1.5 : 1.0;
  }
}

// ---------- Command Pattern ----------
class RideCommand {
  execute() { throw new Error('Not implemented'); }
  undo() { throw new Error('Not implemented'); }
}

class RequestRideCommand extends RideCommand {
  constructor(rider, pickup, dest, type, engine) {
    super(); this._rider = rider; this._pickup = pickup; this._dest = dest;
    this._type = type; this._engine = engine; this._matched = null;
  }
  execute() {
    const d = this._engine.findNearestDriver(this._pickup, this._type);
    if (d) { this._matched = d; this._engine.markBusy(d.driverId); console.log(`[Cmd] Matched ${d.name}`); }
    else console.log('[Cmd] No drivers');
  }
  undo() { if (this._matched) { this._engine.markAvailable(this._matched.driverId); console.log('[Cmd] Undo'); } }
}

// ---------- Payment, Rating, Vehicle, Rider, Driver ----------
class Payment {
  constructor(id, tripId, amount) { this.id = id; this.tripId = tripId; this.amount = amount; this._status = PaymentStatus.PENDING; }
  process() { this._status = PaymentStatus.PROCESSED; console.log(`[Payment] $${this.amount.toFixed(2)}`); }
}
class Rating {
  constructor(id, from, to, score, comment) { this.id = id; this.from = from; this.to = to; this.score = score; this.comment = comment; }
}
class Vehicle {
  constructor(make, model, year, type, capacity) { this.make = make; this.model = model; this.year = year; this.type = type; this.capacity = capacity; }
}
class Rider {
  constructor(id, name) { this.id = id; this.name = name; }
  get riderId() { return this.id; }
}
class Driver {
  constructor(id, name, vehicle) {
    this.id = id; this.name = name; this.vehicle = vehicle;
    this._status = DriverStatus.AVAILABLE; this._loc = null;
  }
  get driverId() { return this.id; }
  get status() { return this._status; }
  set status(s) { this._status = s; }
  acceptRide(trip) { console.log(`[Driver] ${this.name} accepted ${trip.id}`); trip.driver = this; trip._transitionTo(new MatchedState()); this._status = DriverStatus.BUSY; }
  startTrip(trip) { trip._transitionTo(new InProgressState()); console.log(`[Driver] ${trip.id} started`); }
  completeTrip(trip) { trip.complete(); this._status = DriverStatus.AVAILABLE; }
  updateLocation(loc, tracker) { this._loc = loc; tracker.updateLocation(this.id, loc); }
}

// ---------- RideServiceFacade ----------
class RideServiceFacade {
  constructor() {
    this._riders = new Map(); this._drivers = new Map(); this._trips = new Map();
    this._payments = new Map(); this._ratings = []; this._counter = 1000;
    this._engine = new MatchingEngine();
  }
  registerRider(r) { this._riders.set(r.riderId, r); }
  registerDriver(d) { this._drivers.set(d.driverId, d); this._engine.registerDriver(d); }
  get matchingEngine() { return this._engine; }
  requestRide(riderId, pickup, dest, type) {
    const rider = this._riders.get(riderId); if (!rider) return null;
    const trip = new Trip(`trip_${this._counter++}`, rider, pickup, dest);
    const surge = this._engine.calcSurge(10, this._drivers.size);
    const strategy = surge > 1.0 ? new SurgePricing(surge) : new NormalPricing();
    const fare = strategy.calculateFare(pickup.distanceTo(dest), 15.0, type);
    trip.fare = fare;
    console.log(`[Facade] Fare: ${fare.toString()} (${strategy.getName()})`);
    const driver = this._engine.findNearestDriver(pickup, type);
    if (driver) { driver.acceptRide(trip); this._engine.markBusy(driver.driverId); }
    this._trips.set(trip.id, trip); trip.requestMatch(); return trip;
  }
  processPayment(tripId) {
    const t = this._trips.get(tripId); if (!t || t.stateType !== TripStateType.COMPLETED) return false;
    const p = new Payment(`pay_${tripId}`, tripId, t.fare.total); p.process(); this._payments.set(tripId, p); return true;
  }
  rateTrip(tripId, from, to, score, comment) {
    this._ratings.push(new Rating(`r_${tripId}`, from, to, score, comment));
    console.log(`[Facade] Rating: ${score}/5`);
  }
}

// ---------- Main ----------
console.log('=== Uber/Lyft Ride-Sharing Demo (JavaScript) ===\n');
const facade = new RideServiceFacade();
const alice = new Rider('r_001', 'Alice');
facade.registerRider(alice);
const carlos = new Driver('d_001', 'Carlos', new Vehicle('Toyota','Camry',2022,RideType.ECONOMY,4));
facade.registerDriver(carlos);
carlos.updateLocation(new Location(40.7128, -74.0060), facade.matchingEngine.locationTracker);
let trip = facade.requestRide('r_001', new Location(40.7484,-73.9856), new Location(40.7614,-73.9776), RideType.ECONOMY);
carlos.startTrip(trip);
carlos.completeTrip(trip);
facade.processPayment(trip.id);
facade.rateTrip(trip.id, 'r_001', 'd_001', 5, 'Great!');
console.log('\n=== Demo Complete ===');
```

### TypeScript Implementation

```typescript
enum TripStateType { REQUESTING = 'REQUESTING', MATCHED = 'MATCHED', DRIVER_ARRIVING = 'DRIVER_ARRIVING',
  IN_PROGRESS = 'IN_PROGRESS', COMPLETED = 'COMPLETED', CANCELLED = 'CANCELLED' }
enum DriverStatus { AVAILABLE = 'AVAILABLE', BUSY = 'BUSY', OFFLINE = 'OFFLINE' }
enum RideType { ECONOMY, PREMIUM, XL, LUXURY }
enum PaymentStatus { PENDING = 'PENDING', PROCESSED = 'PROCESSED', REFUNDED = 'REFUNDED' }

interface ILocationObserver { (driverId: string, location: Location): void }

class Location {
  public readonly timestamp: Date = new Date();
  constructor(public latitude: number = 0, public longitude: number = 0) {}
  distanceTo(other: Location): number {
    const dlat = (other.latitude - this.latitude) * Math.PI / 180;
    const dlng = (other.longitude - this.longitude) * Math.PI / 180;
    const a = Math.sin(dlat/2)**2 + Math.cos(this.latitude*Math.PI/180) *
              Math.cos(other.latitude*Math.PI/180) * Math.sin(dlng/2)**2;
    return 6371 * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
  }
  toString(): string { return `${this.latitude.toFixed(6)}, ${this.longitude.toFixed(6)}`; }
}

class Fare {
  baseFare: number = 0; distanceCharge: number = 0; timeCharge: number = 0;
  surgeMultiplier: number = 1.0; total: number = 0;
  calculate(): void { this.total = (this.baseFare + this.distanceCharge + this.timeCharge) * this.surgeMultiplier; }
  toString(): string { return `$${this.total.toFixed(2)} (base: $${this.baseFare.toFixed(2)})`; }
}

interface IPricingStrategy {
  calculateFare(distanceKm: number, durationMin: number, type: RideType): Fare;
  getName(): string;
}

class NormalPricing implements IPricingStrategy {
  calculateFare(distanceKm: number, durationMin: number, type: RideType): Fare {
    const f = new Fare();
    switch (type) {
      case RideType.ECONOMY: f.baseFare = 2.50; f.distanceCharge = distanceKm * 1.20; f.timeCharge = durationMin * 0.15; break;
      case RideType.PREMIUM: f.baseFare = 5.00; f.distanceCharge = distanceKm * 2.00; f.timeCharge = durationMin * 0.30; break;
      case RideType.XL: f.baseFare = 4.00; f.distanceCharge = distanceKm * 1.80; f.timeCharge = durationMin * 0.25; break;
      case RideType.LUXURY: f.baseFare = 10.00; f.distanceCharge = distanceKm * 3.50; f.timeCharge = durationMin * 0.50; break;
    }
    f.calculate(); return f;
  }
  getName(): string { return 'Normal'; }
}

class SurgePricing implements IPricingStrategy {
  constructor(private _m: number) {}
  calculateFare(distanceKm: number, durationMin: number, type: RideType): Fare {
    const f = new NormalPricing().calculateFare(distanceKm, durationMin, type);
    f.surgeMultiplier = this._m; f.calculate();
    console.log(`[SurgePricing] ${this._m}x`); return f;
  }
  getName(): string { return `Surge (${this._m}x)`; }
}

abstract class TripState {
  abstract handleRequest(trip: Trip): void;
  abstract handleCancel(trip: Trip): void;
  abstract handleComplete(trip: Trip): void;
  abstract getType(): TripStateType;
}

class RequestingState extends TripState {
  handleRequest(trip: Trip): void { console.log(`[State] ${trip.id}: REQUESTING`); }
  handleCancel(trip: Trip): void { trip['_transitionTo'](new CancelledState()); }
  handleComplete(): void { console.log('[State] Cannot complete in REQUESTING'); }
  getType(): TripStateType { return TripStateType.REQUESTING; }
}
class MatchedState extends TripState {
  handleRequest(): void { console.log('[State] Already matched'); }
  handleCancel(trip: Trip): void { trip['_transitionTo'](new CancelledState()); }
  handleComplete(): void { console.log('[State] Cannot complete in MATCHED'); }
  getType(): TripStateType { return TripStateType.MATCHED; }
}
class InProgressState extends TripState {
  handleRequest(): void { console.log('[State] In progress'); }
  handleCancel(): void { console.log('[State] Cannot cancel in progress'); }
  handleComplete(trip: Trip): void { trip['_transitionTo'](new CompletedState()); }
  getType(): TripStateType { return TripStateType.IN_PROGRESS; }
}
class CompletedState extends TripState {
  handleRequest(): void { console.log('[State] Completed'); }
  handleCancel(): void { console.log('[State] Cannot cancel completed'); }
  handleComplete(): void { console.log('[State] Already completed'); }
  getType(): TripStateType { return TripStateType.COMPLETED; }
}
class CancelledState extends TripState {
  handleRequest(): void { console.log('[State] Was cancelled'); }
  handleCancel(): void { console.log('[State] Already cancelled'); }
  handleComplete(): void { console.log('[State] Cannot complete cancelled'); }
  getType(): TripStateType { return TripStateType.CANCELLED; }
}

class Trip {
  driver: Driver | null = null; fare: Fare | null = null;
  readonly startTime: Date = new Date();
  private _state: TripState = new RequestingState();
  constructor(public readonly id: string, public readonly rider: Rider,
    public readonly pickup: Location, public readonly destination: Location) {}
  private _transitionTo(s: TripState): void { this._state = s; console.log(`[Trip] → ${s.getType()}`); }
  requestMatch(): void { this._state.handleRequest(this); }
  cancel(): void { this._state.handleCancel(this); }
  complete(): void { this._state.handleComplete(this); }
  get stateType(): TripStateType { return this._state.getType(); }
}

class LocationTracker {
  private _locs = new Map<string, Location>();
  private _subs = new Map<string, ILocationObserver[]>();
  updateLocation(id: string, loc: Location): void {
    this._locs.set(id, loc);
    for (const [, obs] of this._subs) for (const o of obs) o(id, loc);
  }
  getLocation(id: string): Location | null { return this._locs.get(id) ?? null; }
  subscribe(riderId: string, observer: ILocationObserver): void {
    if (!this._subs.has(riderId)) this._subs.set(riderId, []);
    this._subs.get(riderId)!.push(observer);
  }
}

class MatchingEngine {
  private _avail = new Map<string, Driver>();
  private _all = new Map<string, Driver>();
  readonly locationTracker = new LocationTracker();

  registerDriver(d: Driver): void { this._all.set(d.driverId, d); this._avail.set(d.driverId, d); }
  markBusy(id: string): void { this._avail.delete(id); }
  markAvailable(id: string): void { const d = this._all.get(id); if (d) this._avail.set(id, d); }
  findNearestDriver(pickup: Location, type: RideType): Driver | null {
    let nearest: Driver | null = null, minDist = Infinity;
    for (const [, d] of this._avail) {
      const loc = this.locationTracker.getLocation(d.driverId);
      if (loc) { const dist = pickup.distanceTo(loc); if (dist < minDist) { minDist = dist; nearest = d; } }
    }
    return nearest;
  }
  calcSurge(active: number, avail: number): number {
    if (avail === 0) return 3.0; const r = active / avail;
    return r > 5 ? 3.0 : r > 3 ? 2.0 : r > 1.5 ? 1.5 : 1.0;
  }
}

class Payment {
  private _status: PaymentStatus = PaymentStatus.PENDING;
  constructor(public id: string, public tripId: string, public amount: number) {}
  process(): void { this._status = PaymentStatus.PROCESSED; console.log(`[Payment] $${this.amount.toFixed(2)}`); }
}
class Rating {
  constructor(public id: string, public from: string, public to: string, public score: number, public comment: string) {}
}
class Vehicle {
  constructor(public make: string, public model: string, public year: number, public type: RideType, public capacity: number) {}
}
class Rider { constructor(public readonly id: string, public readonly name: string) {} }
class Driver {
  private _status: DriverStatus = DriverStatus.AVAILABLE;
  constructor(public readonly id: string, public readonly name: string, public readonly vehicle: Vehicle) {}
  get driverId(): string { return this.id; }
  get status(): DriverStatus { return this._status; }
  set status(s: DriverStatus) { this._status = s; }
  acceptRide(trip: Trip): void { trip.driver = this; trip['_transitionTo'](new MatchedState()); this._status = DriverStatus.BUSY; }
  startTrip(trip: Trip): void { trip['_transitionTo'](new InProgressState()); }
  completeTrip(trip: Trip): void { trip.complete(); this._status = DriverStatus.AVAILABLE; }
  updateLocation(loc: Location, tracker: LocationTracker): void { tracker.updateLocation(this.id, loc); }
}

class RideServiceFacade {
  private _riders = new Map<string, Rider>(); private _drivers = new Map<string, Driver>();
  private _trips = new Map<string, Trip>(); private _payments = new Map<string, Payment>();
  private _ratings: Rating[] = []; private _counter = 1000;
  private _engine = new MatchingEngine();

  registerRider(r: Rider): void { this._riders.set(r.id, r); }
  registerDriver(d: Driver): void { this._drivers.set(d.id, d); this._engine.registerDriver(d); }
  get matchingEngine(): MatchingEngine { return this._engine; }

  requestRide(riderId: string, pickup: Location, dest: Location, type: RideType): Trip | null {
    const rider = this._riders.get(riderId); if (!rider) return null;
    const trip = new Trip(`trip_${this._counter++}`, rider, pickup, dest);
    const surge = this._engine.calcSurge(10, this._drivers.size);
    const strat = surge > 1.0 ? new SurgePricing(surge) : new NormalPricing();
    trip.fare = strat.calculateFare(pickup.distanceTo(dest), 15.0, type);
    console.log(`[Facade] ${strat.getName()} Fare: ${trip.fare.toString()}`);
    const driver = this._engine.findNearestDriver(pickup, type);
    if (driver) { driver.acceptRide(trip); this._engine.markBusy(driver.driverId); }
    this._trips.set(trip.id, trip); trip.requestMatch(); return trip;
  }

  processPayment(tripId: string): boolean {
    const t = this._trips.get(tripId); if (!t || !t.fare || t.stateType !== TripStateType.COMPLETED) return false;
    const p = new Payment(`pay_${tripId}`, tripId, t.fare.total); p.process(); this._payments.set(tripId, p); return true;
  }
  rateTrip(tripId: string, from: string, to: string, score: number, comment: string): void {
    this._ratings.push(new Rating(`r_${tripId}`, from, to, score, comment));
    console.log(`[Facade] ${score}/5 by ${from}`);
  }
}

function main(): void {
  console.log('=== Uber/Lyft Demo (TypeScript) ===\n');
  const facade = new RideServiceFacade();
  const alice = new Rider('r_001', 'Alice');
  facade.registerRider(alice);
  const carlos = new Driver('d_001', 'Carlos', new Vehicle('Toyota','Camry',2022,RideType.ECONOMY,4));
  facade.registerDriver(carlos);
  carlos.updateLocation(new Location(40.7128,-74.0060), facade.matchingEngine.locationTracker);
  const trip = facade.requestRide('r_001', new Location(40.7484,-73.9856), new Location(40.7614,-73.9776), RideType.ECONOMY);
  if (trip) { carlos.startTrip(trip); carlos.completeTrip(trip); facade.processPayment(trip.id); }
  console.log('\n=== Demo Complete ===');
}
main();
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant Rider as Rider App
    participant Facade as RideService Facade
    participant Strategy as Pricing Strategy
    participant Engine as MatchingEngine (Mediator)
    participant Tracker as LocationTracker (Observer)
    participant Driver as Driver App

    Rider->>Facade: requestRide(pickup, dest, type)
    Facade->>Strategy: calculateFare(distance, time, type)
    Strategy->>Facade: Fare (with surge if applicable)
    Facade->>Engine: findNearestDriver(pickup)
    Engine->>Tracker: getLocation(drivers)
    Tracker->>Engine: driver locations
    Engine->>Facade: nearest driver found
    Facade->>Driver: ride request notification
    Driver->>Facade: acceptRide(trip)
    Facade->>Rider: driver matched + ETA

    Note over Rider,Driver: Trip in MATCHED state
    Driver->>Tracker: updateLocation(GPS)
    Tracker->>Rider: location update (Observer)
    Driver->>Facade: startTrip()
    Facade->>Rider: trip started notification

    Note over Rider,Driver: Trip in IN_PROGRESS state
    Driver->>Facade: completeTrip()
    Facade->>Rider: trip complete, fare summary
    Facade->>Facade: processPayment()
    Rider->>Facade: rateDriver(5 stars)
    Driver->>Facade: ratePassenger(4 stars)
```

## Extensibility

| Extension | How to Add |
|-----------|-----------|
| **Scheduled rides** | Add `FlatPricing` strategy. Extend `Trip` with a scheduled time. Use Command pattern to enqueue scheduled ride dispatch. |
| **Carpool / pooled rides** | Add `PoolTrip` subclass. MatchingEngine groups riders heading same direction. Fare splits among pool participants. |
| **Driver earnings report** | Add `EarningsReport` entity. Aggregate Payments by driver over time range. Use Strategy pattern for different report formats (daily, weekly, monthly). |
| **Real-time driver re-routing** | Extend LocationTracker with geofence boundaries. Notify drivers of high-demand zones via Observer pattern. |
| **Multi-city / global** | Add `City` entity with local pricing strategies. Each city has its own MatchingEngine instance. Use Registry pattern for city lookup. |
| **Electric vehicle preference** | Add `VehicleFeature` enum (EV, HYBRID). Riders select preferred vehicle features. MatchingEngine filters by feature during nearest-driver search. |
| **In-app navigation** | Add `NavigationService` with turn-by-turn directions. Facade orchestrates location updates from GPS → route calculation → display. |
| **Fraud detection** | Add Chain of Responsibility: fraud checks on ride requests (unusual pickup, payment method mismatch, etc.). |
