# Airport Management System — System Design

---

## Section 1: Problem Statement

Modern airports are highly dynamic environments where hundreds of flights, thousands of passengers, and dozens of crew members must be coordinated in real time. Runways must be allocated without conflict, gates must be assigned as aircraft arrive and depart, passengers must flow through check-in and boarding, and baggage must track reliably from drop-off to reclaim. The system must handle state transitions (scheduled → boarding → departed → arrived → baggage claim), resolve resource contention (two flights cannot share the same runway or gate simultaneously), and push status notifications to passengers, crew, and airport displays — all while remaining extensible as airports grow.

---

## Section 2: Requirements

### Functional Requirements

| ID | Requirement |
|----|-------------|
| F1 | Schedule flights with origin, destination, departure/arrival times, and aircraft type |
| F2 | Assign gates to flights, enforcing one-flight-per-gate at any given time |
| F3 | Coordinate runway usage for takeoffs and landings (no concurrent use of same runway) |
| F4 | Manage passenger check-in with seat assignment and boarding pass generation |
| F5 | Track baggage from check-in to aircraft loading to reclaim |
| F6 | Maintain flight state machine with valid transitions |
| F7 | Notify passengers, crew, and displays when flight status changes |
| F8 | Assign crew (pilots, flight attendants) to flights |
| F9 | Provide a simplified facade for the common checkin→baggage→boarding flow |

### Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| N1 | Handle concurrent operations safely (multiple agents scheduling, reassigning) |
| N2 | Respond to status changes in near-real-time (notifications pushed within seconds) |
| N3 | Support adding new aircraft types, notification channels, and airport extensions without modifying core logic |
| N4 | Be testable in isolation without external infrastructure |

---

## Section 3: Core Entities / Domain Model

```
Airport
  ├── name: string
  ├── runways: Runway[]
  ├── gates: Gate[]
  └── flights: Flight[]

Flight
  ├── flightNumber: string
  ├── origin: string
  ├── destination: string
  ├── departureTime: DateTime
  ├── arrivalTime: DateTime
  ├── status: FlightState
  ├── gate: Gate | null
  ├── runway: Runway | null
  ├── aircraft: AircraftType
  ├── passengers: Passenger[]
  ├── crew: CrewMember[]
  └── baggage: Baggage[]

Gate
  ├── id: string
  ├── terminal: string
  ├── isOccupied: boolean
  ├── currentFlight: Flight | null
  └── assign(flight) / release()

Runway
  ├── id: string
  ├── isOccupied: boolean
  ├── currentFlight: Flight | null
  └── assign(flight) / release()

Passenger
  ├── id: string
  ├── name: string
  ├── flight: Flight
  ├── seat: string | null
  ├── checkedIn: boolean
  ├── boardingPass: BoardingPass | null
  └── baggage: Baggage[]

Baggage
  ├── id: string
  ├── tag: string
  ├── owner: Passenger
  ├── status: BaggageState
  └── flight: Flight

CrewMember
  ├── id: string
  ├── name: string
  ├── role: CrewRole (PILOT, CO_PILOT, FLIGHT_ATTENDANT)
  └── flights: Flight[]

AirTrafficControl
  ├── coordinates runway/gate/flight interactions
  └── singleton mediator

FlightStatusNotifier
  ├── observes flight state changes
  ├── notifies passengers, crew, displays
  └── subscriber management

AirportOperations
  ├── facade for checkin → baggage → boarding
  └── simplifies common workflows
```

---

## Section 4: Class Diagram (Mermaid)

```mermaid
classDiagram
    class Airport {
        -name: string
        -runways: Runway[]
        -gates: Gate[]
        -flights: Flight[]
        +getInstance(): Airport
        +addFlight(flight): void
        +getFlight(number): Flight
    }

    class Flight {
        -flightNumber: string
        -origin: string
        -destination: string
        -departureTime: Date
        -arrivalTime: Date
        -status: FlightState
        -gate: Gate
        -runway: Runway
        -aircraft: string
        -passengers: Passenger[]
        -crew: CrewMember[]
        -baggage: Baggage[]
        +changeState(state): void
        +assignGate(gate): void
        +assignRunway(runway): void
        +addPassenger(p): void
        +addCrewMember(c): void
        +addBaggage(b): void
    }

    class FlightState {
        <<enumeration>>
        SCHEDULED
        CHECK_IN
        BOARDING
        DEPARTED
        AIRBORNE
        LANDING
        ARRIVED
        CANCELLED
    }

    class BaggageState {
        <<enumeration>>
        CHECKED_IN
        LOADED
        IN_TRANSIT
        ARRIVED
        CLAIMED
        LOST
    }

    class Gate {
        -id: string
        -terminal: string
        -isOccupied: bool
        -currentFlight: Flight
        +assign(flight): bool
        +release(): void
    }

    class Runway {
        -id: string
        -isOccupied: bool
        -currentFlight: Flight
        +assign(flight): bool
        +release(): void
    }

    class Passenger {
        -id: string
        -name: string
        -seat: string
        -checkedIn: bool
        -boardingPass: BoardingPass
        +checkIn(): void
    }

    class Baggage {
        -id: string
        -tag: string
        -owner: Passenger
        -status: BaggageState
        +updateStatus(state): void
    }

    class CrewMember {
        -id: string
        -name: string
        -role: CrewRole
    }

    class AirTrafficControl {
        -instance: AirTrafficControl
        -runways: Runway[]
        -gates: Gate[]
        +getInstance(): AirTrafficControl
        +requestRunway(flight): Runway
        +releaseRunway(runway): void
        +requestGate(flight): Gate
        +releaseGate(gate): void
        +coordinateLanding(flight): void
        +coordinateTakeoff(flight): void
    }

    class FlightStatusNotifier {
        -subscribers: NotificationSubscriber[]
        +subscribe(sub): void
        +unsubscribe(sub): void
        +notify(flight, oldState, newState): void
    }

    class NotificationSubscriber {
        <<interface>>
        +onFlightStatusChanged(flight, oldState, newState): void
    }

    class PassengerNotifier {
        +onFlightStatusChanged(flight, oldState, newState): void
    }

    class DisplayBoard {
        +onFlightStatusChanged(flight, oldState, newState): void
    }

    class AirportOperations {
        -atc: AirTrafficControl
        -notifier: FlightStatusNotifier
        +processCheckin(passenger, flight): BoardingPass
        +processBoarding(flight): void
        +processArrival(flight): void
    }

    class FlightCommand {
        <<interface>>
        +execute(): void
    }

    class TakeoffCommand {
        -flight: Flight
        -atc: AirTrafficControl
        +execute(): void
    }

    class LandingCommand {
        -flight: Flight
        -atc: AirTrafficControl
        +execute(): void
    }

    Airport --> Gate
    Airport --> Runway
    Airport --> Flight
    Flight --> FlightState
    Flight --> Gate
    Flight --> Runway
    Flight --> Passenger
    Flight --> CrewMember
    Flight --> Baggage
    Passenger --> Baggage
    Baggage --> BaggageState
    AirTrafficControl --> Runway
    AirTrafficControl --> Gate
    FlightStatusNotifier --> NotificationSubscriber
    NotificationSubscriber <|.. PassengerNotifier
    NotificationSubscriber <|.. DisplayBoard
    AirportOperations --> AirTrafficControl
    AirportOperations --> FlightStatusNotifier
    FlightCommand <|.. TakeoffCommand
    FlightCommand <|.. LandingCommand
    AirTrafficControl --> FlightCommand
```

---

## Section 5: Design Patterns Used

### 1. Mediator — `AirTrafficControl`
Centralizes communication between `Runway`, `Gate`, and `Flight`. Flights do not directly acquire resources; they request them through ATC, which resolves conflicts. This avoids many-to-many coupling.

### 2. Observer — `FlightStatusNotifier`
`Flight` emits state changes. `FlightStatusNotifier` pushes notifications to subscribed `PassengerNotifier`, `DisplayBoard`, and `CrewNotifier` instances. Adding new notification channels (SMS, email, app push) requires zero changes to `Flight`.

### 3. State — `Flight` state machine
`Flight` transitions through a well-defined lifecycle: `SCHEDULED → CHECK_IN → BOARDING → DEPARTED → AIRBORNE → LANDING → ARRIVED`. Invalid transitions (e.g., BOARDING → ARRIVED) are rejected. Each state may trigger side effects (e.g., entering BOARDING locks the gate).

### 4. Command — `FlightCommand` queue
Takeoff and landing requests are wrapped as `Command` objects. ATC queues them, enforcing ordering and resource availability. This enables undo, logging, and retry without coupling to the caller.

### 5. Facade — `AirportOperations`
The `processCheckin()`, `processBoarding()`, and `processArrival()` methods orchestrate multi-step workflows across Passenger, Baggage, Gate, Runway, and Notifier subsystems — hiding internal complexity from callers.

### 6. Singleton — `Airport` and `AirTrafficControl`
Single instances per airport. ATC in particular must be a single point of coordination to avoid conflicting runway/gate assignments.

---

## Section 6: Implementation

### C++ Implementation

```cpp
// airport.hpp
#include <string>
#include <vector>
#include <memory>
#include <functional>
#include <list>
#include <map>
#include <set>
#include <algorithm>
#include <iostream>
#include <stdexcept>

// --- Enums ---
enum class FlightState {
    SCHEDULED, CHECK_IN, BOARDING, DEPARTED, AIRBORNE, LANDING, ARRIVED, CANCELLED
};

std::string flightStateToString(FlightState s) {
    switch (s) {
        case FlightState::SCHEDULED:  return "SCHEDULED";
        case FlightState::CHECK_IN:   return "CHECK_IN";
        case FlightState::BOARDING:   return "BOARDING";
        case FlightState::DEPARTED:   return "DEPARTED";
        case FlightState::AIRBORNE:   return "AIRBORNE";
        case FlightState::LANDING:    return "LANDING";
        case FlightState::ARRIVED:    return "ARRIVED";
        case FlightState::CANCELLED:  return "CANCELLED";
    }
    return "UNKNOWN";
}

bool isValidTransition(FlightState from, FlightState to) {
    static const std::map<FlightState, std::set<FlightState>> transitions = {
        {FlightState::SCHEDULED,  {FlightState::CHECK_IN, FlightState::AIRBORNE, FlightState::CANCELLED}},
        {FlightState::CHECK_IN,   {FlightState::BOARDING, FlightState::CANCELLED}},
        {FlightState::BOARDING,   {FlightState::DEPARTED, FlightState::CANCELLED}},
        {FlightState::DEPARTED,   {FlightState::AIRBORNE}},
        {FlightState::AIRBORNE,   {FlightState::LANDING}},
        {FlightState::LANDING,    {FlightState::ARRIVED}},
        {FlightState::ARRIVED,    {}}
    };
    auto it = transitions.find(from);
    if (it == transitions.end()) return false;
    return it->second.count(to) > 0;
}

enum class BaggageState { CHECKED_IN, LOADED, IN_TRANSIT, ARRIVED, CLAIMED, LOST };

std::string baggageStateToString(BaggageState s) {
    switch (s) {
        case BaggageState::CHECKED_IN: return "CHECKED_IN";
        case BaggageState::LOADED:     return "LOADED";
        case BaggageState::IN_TRANSIT: return "IN_TRANSIT";
        case BaggageState::ARRIVED:    return "ARRIVED";
        case BaggageState::CLAIMED:    return "CLAIMED";
        case BaggageState::LOST:       return "LOST";
    }
    return "UNKNOWN";
}

// --- Forward declarations ---
class Flight;
class Gate;
class Runway;
class AirTrafficControl;

// --- Observer pattern ---
class FlightStatusListener {
public:
    virtual ~FlightStatusListener() = default;
    virtual void onFlightStatusChanged(const Flight& flight, FlightState oldState, FlightState newState) = 0;
};

class FlightStatusNotifier {
    std::list<FlightStatusListener*> subscribers_;
public:
    void subscribe(FlightStatusListener* l) { subscribers_.push_back(l); }
    void unsubscribe(FlightStatusListener* l) { subscribers_.remove(l); }
    void notify(const Flight& flight, FlightState oldState, FlightState newState) const {
        for (auto* s : subscribers_)
            s->onFlightStatusChanged(flight, oldState, newState);
    }
};

// --- Baggage ---
class Baggage {
public:
    std::string id;
    std::string tag;
    std::string ownerId;
    BaggageState status;

    Baggage(std::string id, std::string ownerId)
        : id(std::move(id)), tag("TAG-" + this->id), ownerId(std::move(ownerId)), status(BaggageState::CHECKED_IN) {}

    void updateStatus(BaggageState s) { status = s; }
};

// --- Passenger ---
class Passenger {
public:
    std::string id;
    std::string name;
    std::string seat;
    bool checkedIn;
    std::vector<Baggage> baggage;

    Passenger(std::string id, std::string name)
        : id(std::move(id)), name(std::move(name)), checkedIn(false) {}

    void checkIn() { checkedIn = true; }
    void addBaggage(const Baggage& b) { baggage.push_back(b); }
};

// --- CrewMember ---
enum class CrewRole { PILOT, CO_PILOT, FLIGHT_ATTENDANT };

class CrewMember {
public:
    std::string id;
    std::string name;
    CrewRole role;

    CrewMember(std::string id, std::string name, CrewRole role)
        : id(std::move(id)), name(std::move(name)), role(role) {}

    std::string roleToString() const {
        switch (role) {
            case CrewRole::PILOT:           return "PILOT";
            case CrewRole::CO_PILOT:        return "CO_PILOT";
            case CrewRole::FLIGHT_ATTENDANT: return "FLIGHT_ATTENDANT";
        }
        return "UNKNOWN";
    }
};

// --- Gate ---
class Gate {
public:
    std::string id;
    std::string terminal;
    bool isOccupied;
    Flight* currentFlight;

    Gate(std::string id, std::string terminal)
        : id(std::move(id)), terminal(std::move(terminal)), isOccupied(false), currentFlight(nullptr) {}

    bool assign(Flight& flight);
    void release();
};

// --- Runway ---
class Runway {
public:
    std::string id;
    bool isOccupied;
    Flight* currentFlight;

    explicit Runway(std::string id) : id(std::move(id)), isOccupied(false), currentFlight(nullptr) {}

    bool assign(Flight& flight);
    void release();
};

// --- Command pattern ---
class FlightCommand {
public:
    virtual ~FlightCommand() = default;
    virtual void execute() = 0;
    virtual std::string description() const = 0;
};

// --- AirTrafficControl (Mediator + Singleton) ---
class AirTrafficControl {
    static AirTrafficControl* instance_;
    std::vector<Runway*> runways_;
    std::vector<Gate*> gates_;
    std::vector<std::unique_ptr<FlightCommand>> commandQueue_;
    AirTrafficControl() = default;

    static constexpr const char* ANSI_GREEN = "\033[32m";
    static constexpr const char* ANSI_RESET = "\033[0m";

public:
    static AirTrafficControl* getInstance() {
        if (!instance_) instance_ = new AirTrafficControl();
        return instance_;
    }

    void addRunway(Runway& r) { runways_.push_back(&r); }
    void addGate(Gate& g) { gates_.push_back(&g); }

    // Mediator: find first available runway
    Runway* requestRunway(Flight& flight) {
        for (auto* r : runways_) {
            if (!r->isOccupied) {
                r->assign(flight);
                return r;
            }
        }
        return nullptr;
    }

    void releaseRunway(Runway& runway) {
        runway.release();
        std::cout << ANSI_GREEN << "[ATC] Runway " << runway.id << " released" << ANSI_RESET << std::endl;
    }

    // Mediator: find first available gate in terminal
    Gate* requestGate(Flight& flight, const std::string& terminal = "") {
        for (auto* g : gates_) {
            if (!g->isOccupied && (terminal.empty() || g->terminal == terminal)) {
                g->assign(flight);
                return g;
            }
        }
        return nullptr;
    }

    void releaseGate(Gate& gate) {
        gate.release();
        std::cout << ANSI_GREEN << "[ATC] Gate " << gate.id << " released" << ANSI_RESET << std::endl;
    }

    // Queue commands
    void queueCommand(std::unique_ptr<FlightCommand> cmd) {
        std::cout << "[ATC] Queued: " << cmd->description() << std::endl;
        commandQueue_.push_back(std::move(cmd));
    }

    void processQueue() {
        for (auto& cmd : commandQueue_) cmd->execute();
        commandQueue_.clear();
    }

    void coordinateLanding(Flight& flight);
    void coordinateTakeoff(Flight& flight);
};

AirTrafficControl* AirTrafficControl::instance_ = nullptr;

// --- Flight (State pattern) ---
class Flight {
    FlightState state_;
    std::vector<std::unique_ptr<Passenger>> passengers_;
    std::vector<std::unique_ptr<CrewMember>> crew_;
    std::vector<std::unique_ptr<Baggage>> baggage_;
    Gate* gate_;
    Runway* runway_;
    FlightStatusNotifier& notifier_;
    static int nextId_;

    void validateState(FlightState newState) const {
        if (!isValidTransition(state_, newState))
            throw std::runtime_error("Invalid transition: " + flightStateToString(state_) +
                                     " -> " + flightStateToString(newState));
    }

    void transition(FlightState newState) {
        validateState(newState);
        auto old = state_;
        state_ = newState;
        std::cout << "[Flight " << flightNumber_ << "] " << flightStateToString(old)
                  << " -> " << flightStateToString(newState) << std::endl;
        notifier_.notify(*this, old, newState);
    }

public:
    std::string flightNumber_;
    std::string origin_;
    std::string destination_;
    std::string departureTime_;
    std::string arrivalTime_;
    std::string aircraft_;

    Flight(std::string flightNumber, std::string origin, std::string destination,
           std::string departureTime, std::string arrivalTime, std::string aircraft,
           FlightStatusNotifier& notifier)
        : state_(FlightState::SCHEDULED), gate_(nullptr), runway_(nullptr), notifier_(notifier),
          flightNumber_(std::move(flightNumber)), origin_(std::move(origin)),
          destination_(std::move(destination)), departureTime_(std::move(departureTime)),
          arrivalTime_(std::move(arrivalTime)), aircraft_(std::move(aircraft)) {}

    const std::string& flightNumber() const { return flightNumber_; }
    FlightState state() const { return state_; }
    Gate* gate() const { return gate_; }
    Runway* runway() const { return runway_; }

    void assignGate(Gate& g) { gate_ = &g; }
    void assignRunway(Runway& r) { runway_ = &r; }

    void openCheckIn() { transition(FlightState::CHECK_IN); }
    void startBoarding() { transition(FlightState::BOARDING); }
    void depart() { transition(FlightState::DEPARTED); }
    void takeoff() { transition(FlightState::AIRBORNE); }
    void enterAirspace() { transition(FlightState::AIRBORNE); }  // SCHEDULED -> AIRBORNE for inbound
    void beginLanding() { transition(FlightState::LANDING); }
    void arrive() { transition(FlightState::ARRIVED); }
    void cancel() { transition(FlightState::CANCELLED); }

    Passenger* addPassenger(const std::string& id, const std::string& name) {
        auto p = std::make_unique<Passenger>(id, name);
        auto* ptr = p.get();
        passengers_.push_back(std::move(p));
        return ptr;
    }

    CrewMember* addCrewMember(const std::string& id, const std::string& name, CrewRole role) {
        auto c = std::make_unique<CrewMember>(id, name, role);
        auto* ptr = c.get();
        crew_.push_back(std::move(c));
        return ptr;
    }

    Baggage* addBaggage(const std::string& id, Passenger& owner) {
        auto b = std::make_unique<Baggage>(id, owner.id);
        auto* ptr = b.get();
        baggage_.push_back(std::move(b));
        return ptr;
    }
};

// --- Command implementations ---
class TakeoffCommand : public FlightCommand {
    Flight& flight_;
    AirTrafficControl& atc_;
public:
    TakeoffCommand(Flight& flight, AirTrafficControl& atc)
        : flight_(flight), atc_(atc) {}
    void execute() override {
        atc_.coordinateTakeoff(flight_);
    }
    std::string description() const override {
        return "TAKEOFF " + flight_.flightNumber_;
    }
};

class LandingCommand : public FlightCommand {
    Flight& flight_;
    AirTrafficControl& atc_;
public:
    LandingCommand(Flight& flight, AirTrafficControl& atc)
        : flight_(flight), atc_(atc) {}
    void execute() override {
        atc_.coordinateLanding(flight_);
    }
    std::string description() const override {
        return "LAND " + flight_.flightNumber_;
    }
};

// --- ATC implementations (now that Flight is complete) ---
void AirTrafficControl::coordinateLanding(Flight& flight) {
    std::cout << "[ATC] Coordinating landing for " << flight.flightNumber_ << std::endl;
    flight.beginLanding();
    auto* rwy = requestRunway(flight);
    if (!rwy) throw std::runtime_error("No available runway for landing");
    std::cout << "[ATC] Assigned runway " << rwy->id << " for landing" << std::endl;
    flight.arrive();
    releaseRunway(*rwy);
    auto* gate = requestGate(flight);
    if (!gate) throw std::runtime_error("No available gate for arrival");
    std::cout << "[ATC] Assigned gate " << gate->id << " for arrival" << std::endl;
}

void AirTrafficControl::coordinateTakeoff(Flight& flight) {
    std::cout << "[ATC] Coordinating takeoff for " << flight.flightNumber_ << std::endl;
    auto* rwy = requestRunway(flight);
    if (!rwy) throw std::runtime_error("No available runway for takeoff");
    std::cout << "[ATC] Assigned runway " << rwy->id << " for takeoff" << std::endl;
    flight.takeoff();
    releaseRunway(*rwy);
    if (flight.gate()) releaseGate(*flight.gate());
}

// --- Gate/Runway methods that need Flight ---
bool Gate::assign(Flight& flight) {
    if (isOccupied) return false;
    isOccupied = true;
    currentFlight = &flight;
    flight.assignGate(*this);
    return true;
}

void Gate::release() {
    isOccupied = false;
    currentFlight = nullptr;
}

bool Runway::assign(Flight& flight) {
    if (isOccupied) return false;
    isOccupied = true;
    currentFlight = &flight;
    flight.assignRunway(*this);
    return true;
}

void Runway::release() {
    isOccupied = false;
    currentFlight = nullptr;
}

// --- Observer: concrete subscribers ---
class PassengerNotifier : public FlightStatusListener {
public:
    void onFlightStatusChanged(const Flight& flight, FlightState oldState, FlightState newState) override {
        std::cout << "  [Notifier->Passengers] Flight " << flight.flightNumber_
                  << " is now " << flightStateToString(newState) << std::endl;
    }
};

class DisplayBoard : public FlightStatusListener {
public:
    void onFlightStatusChanged(const Flight& flight, FlightState oldState, FlightState newState) override {
        std::cout << "  [DisplayBoard] " << flight.flightNumber_
                  << " -> " << flightStateToString(newState) << std::endl;
    }
};

class CrewNotifier : public FlightStatusListener {
public:
    void onFlightStatusChanged(const Flight& flight, FlightState oldState, FlightState newState) override {
        std::cout << "  [Notifier->Crew] " << flight.flightNumber_
                  << " status changed to " << flightStateToString(newState) << std::endl;
    }
};

// --- Facade: AirportOperations ---
class AirportOperations {
    AirTrafficControl& atc_;
    FlightStatusNotifier& notifier_;

public:
    AirportOperations(AirTrafficControl& atc, FlightStatusNotifier& notifier)
        : atc_(atc), notifier_(notifier) {}

    void processCheckIn(Flight& flight, Passenger& passenger) {
        std::cout << "\n=== Check-in: " << passenger.name << " for " << flight.flightNumber_ << " ===\n";
        if (flight.state() != FlightState::CHECK_IN && flight.state() != FlightState::SCHEDULED) {
            throw std::runtime_error("Cannot check in at current flight state");
        }
        if (flight.state() == FlightState::SCHEDULED) flight.openCheckIn();
        passenger.checkIn();
        auto& bag = *flight.addBaggage("BAG-" + passenger.id, passenger);
        passenger.addBaggage(bag);
        std::cout << "  Check-in complete. Baggage " << bag.tag << " tagged.\n";
    }

    void processBoarding(Flight& flight) {
        std::cout << "\n=== Boarding " << flight.flightNumber_ << " ===\n";
        flight.startBoarding();
        std::cout << "  Boarding complete.\n";
    }

    void processDeparture(Flight& flight) {
        std::cout << "\n=== Departure: " << flight.flightNumber_ << " ===\n";
        flight.depart();
        atc_.queueCommand(std::make_unique<TakeoffCommand>(flight, atc_));
        atc_.processQueue();
    }

    void processArrival(Flight& flight) {
        std::cout << "\n=== Arrival: " << flight.flightNumber_ << " ===\n";
        atc_.queueCommand(std::make_unique<LandingCommand>(flight, atc_));
        atc_.processQueue();
    }
};

// --- Airport (Singleton) ---
class Airport {
    static Airport* instance_;
    std::string name_;
    std::vector<std::unique_ptr<Runway>> runways_;
    std::vector<std::unique_ptr<Gate>> gates_;
    std::vector<std::unique_ptr<Flight>> flights_;
    AirTrafficControl& atc_;
    FlightStatusNotifier& notifier_;

    Airport(const std::string& name, AirTrafficControl& atc, FlightStatusNotifier& notifier)
        : name_(name), atc_(atc), notifier_(notifier) {}

public:
    static Airport* getInstance(const std::string& name = "",
                                 AirTrafficControl* atc = nullptr,
                                 FlightStatusNotifier* notifier = nullptr) {
        if (!instance_) {
            if (!atc || !notifier)
                throw std::runtime_error("First call must provide ATC and Notifier");
            instance_ = new Airport(name, *atc, *notifier);
        }
        return instance_;
    }

    void addRunway(const std::string& id) {
        auto r = std::make_unique<Runway>(id);
        atc_.addRunway(*r);
        runways_.push_back(std::move(r));
    }

    void addGate(const std::string& id, const std::string& terminal) {
        auto g = std::make_unique<Gate>(id, terminal);
        atc_.addGate(*g);
        gates_.push_back(std::move(g));
    }

    Flight* addFlight(const std::string& number, const std::string& origin,
                      const std::string& dest, const std::string& dep,
                      const std::string& arr, const std::string& aircraft) {
        auto f = std::make_unique<Flight>(number, origin, dest, dep, arr, aircraft, notifier_);
        auto* ptr = f.get();
        flights_.push_back(std::move(f));
        return ptr;
    }
};

Airport* Airport::instance_ = nullptr;

// --- Demo ---
int main() {
    auto& notifier = *new FlightStatusNotifier();
    auto& atc = *AirTrafficControl::getInstance();
    auto* airport = Airport::getInstance("JFK International", &atc, &notifier);

    // Infrastructure
    airport->addRunway("RWY-04L");
    airport->addRunway("RWY-04R");
    airport->addGate("A1", "T1");
    airport->addGate("A2", "T1");
    airport->addGate("B1", "T2");

    // Subscribers
    PassengerNotifier pn;
    DisplayBoard db;
    CrewNotifier cn;
    notifier.subscribe(&pn);
    notifier.subscribe(&db);
    notifier.subscribe(&cn);

    // Flight setup
    auto* f1 = airport->addFlight("AA100", "JFK", "LAX", "08:00", "11:00", "Boeing 737");
    auto* p1 = f1->addPassenger("P001", "Alice Johnson");
    f1->addCrewMember("C001", "Capt. Smith", CrewRole::PILOT);
    f1->addCrewMember("C002", "FA. Davis", CrewRole::FLIGHT_ATTENDANT);

    AirportOperations ops(atc, notifier);

    // Full workflow
    try {
        ops.processCheckIn(*f1, *p1);
        ops.processBoarding(*f1);
        ops.processDeparture(*f1);
        // Inbound flight: already en route, entering airspace
        auto* f2 = airport->addFlight("UA202", "ORD", "JFK", "14:00", "17:00", "Airbus A320");
        f2->addPassenger("P002", "Bob Williams");
        f2->enterAirspace();
        std::cout << "\n--- Inbound flight arriving ---\n";
        ops.processArrival(*f2);
    } catch (const std::exception& e) {
        std::cerr << "ERROR: " << e.what() << std::endl;
        return 1;
    }

    return 0;
}
```

---

### JavaScript Implementation

```javascript
// airport.js

// --- Enums (simulated with frozen objects) ---
const FlightState = Object.freeze({
    SCHEDULED: 'SCHEDULED',
    CHECK_IN: 'CHECK_IN',
    BOARDING: 'BOARDING',
    DEPARTED: 'DEPARTED',
    AIRBORNE: 'AIRBORNE',
    LANDING: 'LANDING',
    ARRIVED: 'ARRIVED',
    CANCELLED: 'CANCELLED',
});

const VALID_TRANSITIONS = {
    [FlightState.SCHEDULED]: [FlightState.CHECK_IN, FlightState.AIRBORNE, FlightState.CANCELLED],
    [FlightState.CHECK_IN]: [FlightState.BOARDING, FlightState.CANCELLED],
    [FlightState.BOARDING]: [FlightState.DEPARTED, FlightState.CANCELLED],
    [FlightState.DEPARTED]: [FlightState.AIRBORNE],
    [FlightState.AIRBORNE]: [FlightState.LANDING],
    [FlightState.LANDING]: [FlightState.ARRIVED],
    [FlightState.ARRIVED]: [],
    [FlightState.CANCELLED]: [],
};

function isValidTransition(from, to) {
    return (VALID_TRANSITIONS[from] || []).includes(to);
}

const BaggageState = Object.freeze({
    CHECKED_IN: 'CHECKED_IN',
    LOADED: 'LOADED',
    IN_TRANSIT: 'IN_TRANSIT',
    ARRIVED: 'ARRIVED',
    CLAIMED: 'CLAIMED',
    LOST: 'LOST',
});

const CrewRole = Object.freeze({
    PILOT: 'PILOT',
    CO_PILOT: 'CO_PILOT',
    FLIGHT_ATTENDANT: 'FLIGHT_ATTENDANT',
});

// --- Observer (EventEmitter pattern) ---
class FlightStatusNotifier {
    constructor() {
        this._subscribers = new Set();
    }

    subscribe(listener) {
        this._subscribers.add(listener);
    }

    unsubscribe(listener) {
        this._subscribers.delete(listener);
    }

    notify(flight, oldState, newState) {
        for (const sub of this._subscribers) {
            sub.onFlightStatusChanged(flight, oldState, newState);
        }
    }
}

// --- Baggage ---
class Baggage {
    constructor(ownerId) {
        this.id = crypto.randomUUID();
        this.tag = `TAG-${this.id.slice(0, 8)}`;
        this.ownerId = ownerId;
        this.status = BaggageState.CHECKED_IN;
    }

    updateStatus(status) {
        this.status = status;
    }
}

// --- Passenger ---
class Passenger {
    constructor(name) {
        this.id = crypto.randomUUID();
        this.name = name;
        this.seat = null;
        this.checkedIn = false;
        this.baggage = [];
    }

    checkIn() {
        this.checkedIn = true;
    }
}

// --- CrewMember ---
class CrewMember {
    constructor(name, role) {
        this.id = crypto.randomUUID();
        this.name = name;
        this.role = role;
    }
}

// --- Gate ---
class Gate {
    constructor(id, terminal) {
        this.id = id;
        this.terminal = terminal;
        this.isOccupied = false;
        this.currentFlight = null;
    }

    assign(flight) {
        if (this.isOccupied) return false;
        this.isOccupied = true;
        this.currentFlight = flight;
        flight._gate = this;
        return true;
    }

    release() {
        this.isOccupied = false;
        this.currentFlight = null;
    }
}

// --- Runway ---
class Runway {
    constructor(id) {
        this.id = id;
        this.isOccupied = false;
        this.currentFlight = null;
    }

    assign(flight) {
        if (this.isOccupied) return false;
        this.isOccupied = true;
        this.currentFlight = flight;
        flight._runway = this;
        return true;
    }

    release() {
        this.isOccupied = false;
        this.currentFlight = null;
    }
}

// --- Flight (State pattern) ---
class Flight {
    constructor(flightNumber, origin, destination, departureTime, arrivalTime, aircraft, notifier) {
        this.flightNumber = flightNumber;
        this.origin = origin;
        this.destination = destination;
        this.departureTime = departureTime;
        this.arrivalTime = arrivalTime;
        this.aircraft = aircraft;
        this._state = FlightState.SCHEDULED;
        this._gate = null;
        this._runway = null;
        this._notifier = notifier;
        this._passengers = [];
        this._crew = [];
        this._baggage = [];
    }

    get state() { return this._state; }

    _transition(newState) {
        if (!isValidTransition(this._state, newState)) {
            throw new Error(`Invalid transition: ${this._state} -> ${newState}`);
        }
        const old = this._state;
        this._state = newState;
        console.log(`[Flight ${this.flightNumber}] ${old} -> ${newState}`);
        this._notifier.notify(this, old, newState);
    }

    openCheckIn() { this._transition(FlightState.CHECK_IN); }
    startBoarding() { this._transition(FlightState.BOARDING); }
    depart() { this._transition(FlightState.DEPARTED); }
    takeoff() { this._transition(FlightState.AIRBORNE); }
    enterAirspace() { this._transition(FlightState.AIRBORNE); }
    beginLanding() { this._transition(FlightState.LANDING); }
    arrive() { this._transition(FlightState.ARRIVED); }
    cancel() { this._transition(FlightState.CANCELLED); }

    addPassenger(name) {
        const p = new Passenger(name);
        this._passengers.push(p);
        return p;
    }

    addCrewMember(name, role) {
        const c = new CrewMember(name, role);
        this._crew.push(c);
        return c;
    }

    addBaggage(owner) {
        const b = new Baggage(owner.id);
        this._baggage.push(b);
        return b;
    }
}

// --- AirTrafficControl (Mediator + Singleton) ---
class AirTrafficControl {
    static _instance = null;

    constructor() {
        this._runways = [];
        this._gates = [];
        this._commandQueue = [];
    }

    static getInstance() {
        if (!AirTrafficControl._instance) {
            AirTrafficControl._instance = new AirTrafficControl();
        }
        return AirTrafficControl._instance;
    }

    addRunway(runway) { this._runways.push(runway); }
    addGate(gate) { this._gates.push(gate); }

    requestRunway(flight) {
        const rwy = this._runways.find(r => !r.isOccupied);
        if (rwy) rwy.assign(flight);
        return rwy || null;
    }

    releaseRunway(runway) {
        runway.release();
        console.log(`\x1b[32m[ATC] Runway ${runway.id} released\x1b[0m`);
    }

    requestGate(flight, terminal = '') {
        const gate = this._gates.find(g => !g.isOccupied && (!terminal || g.terminal === terminal));
        if (gate) gate.assign(flight);
        return gate || null;
    }

    releaseGate(gate) {
        gate.release();
        console.log(`\x1b[32m[ATC] Gate ${gate.id} released\x1b[0m`);
    }

    queueCommand(cmd) {
        console.log(`[ATC] Queued: ${cmd.description()}`);
        this._commandQueue.push(cmd);
    }

    processQueue() {
        for (const cmd of this._commandQueue) cmd.execute();
        this._commandQueue = [];
    }

    coordinateLanding(flight) {
        console.log(`[ATC] Coordinating landing for ${flight.flightNumber}`);
        flight.beginLanding();
        const rwy = this.requestRunway(flight);
        if (!rwy) throw new Error('No available runway for landing');
        console.log(`[ATC] Assigned runway ${rwy.id} for landing`);
        flight.arrive();
        this.releaseRunway(rwy);
        const gate = this.requestGate(flight);
        if (!gate) throw new Error('No available gate for arrival');
        console.log(`[ATC] Assigned gate ${gate.id} for arrival`);
    }

    coordinateTakeoff(flight) {
        console.log(`[ATC] Coordinating takeoff for ${flight.flightNumber}`);
        const rwy = this.requestRunway(flight);
        if (!rwy) throw new Error('No available runway for takeoff');
        console.log(`[ATC] Assigned runway ${rwy.id} for takeoff`);
        flight.takeoff();
        this.releaseRunway(rwy);
        if (flight._gate) this.releaseGate(flight._gate);
    }
}

// --- Command implementations ---
class TakeoffCommand {
    constructor(flight, atc) {
        this._flight = flight;
        this._atc = atc;
    }
    execute() { this._atc.coordinateTakeoff(this._flight); }
    description() { return `TAKEOFF ${this._flight.flightNumber}`; }
}

class LandingCommand {
    constructor(flight, atc) {
        this._flight = flight;
        this._atc = atc;
    }
    execute() { this._atc.coordinateLanding(this._flight); }
    description() { return `LAND ${this._flight.flightNumber}`; }
}

// --- Observer: concrete subscribers ---
class PassengerNotifier {
    onFlightStatusChanged(flight, oldState, newState) {
        console.log(`  [Notifier->Passengers] Flight ${flight.flightNumber} is now ${newState}`);
    }
}

class DisplayBoard {
    onFlightStatusChanged(flight, oldState, newState) {
        console.log(`  [DisplayBoard] ${flight.flightNumber} -> ${newState}`);
    }
}

class CrewNotifier {
    onFlightStatusChanged(flight, oldState, newState) {
        console.log(`  [Notifier->Crew] ${flight.flightNumber} status changed to ${newState}`);
    }
}

// --- Facade: AirportOperations ---
class AirportOperations {
    constructor(atc, notifier) {
        this._atc = atc;
        this._notifier = notifier;
    }

    processCheckIn(flight, passenger) {
        console.log(`\n=== Check-in: ${passenger.name} for ${flight.flightNumber} ===`);
        if (![FlightState.CHECK_IN, FlightState.SCHEDULED].includes(flight.state)) {
            throw new Error('Cannot check in at current flight state');
        }
        if (flight.state === FlightState.SCHEDULED) flight.openCheckIn();
        passenger.checkIn();
        const bag = flight.addBaggage(passenger);
        passenger.baggage.push(bag);
        console.log(`  Check-in complete. Baggage ${bag.tag} tagged.`);
    }

    processBoarding(flight) {
        console.log(`\n=== Boarding ${flight.flightNumber} ===`);
        flight.startBoarding();
        console.log('  Boarding complete.');
    }

    processDeparture(flight) {
        console.log(`\n=== Departure: ${flight.flightNumber} ===`);
        flight.depart();
        this._atc.queueCommand(new TakeoffCommand(flight, this._atc));
        this._atc.processQueue();
    }

    processArrival(flight) {
        console.log(`\n=== Arrival: ${flight.flightNumber} ===`);
        this._atc.queueCommand(new LandingCommand(flight, this._atc));
        this._atc.processQueue();
    }
}

// --- Airport (Singleton) ---
class Airport {
    static _instance = null;

    constructor(name, atc, notifier) {
        if (Airport._instance) return Airport._instance;
        this.name = name;
        this._atc = atc;
        this._notifier = notifier;
        this._runways = [];
        this._gates = [];
        this._flights = [];
        Airport._instance = this;
    }

    static getInstance(name, atc, notifier) {
        if (!Airport._instance) {
            if (!name || !atc || !notifier) throw new Error('First call must provide all args');
            new Airport(name, atc, notifier);
        }
        return Airport._instance;
    }

    addRunway(id) {
        const r = new Runway(id);
        this._atc.addRunway(r);
        this._runways.push(r);
    }

    addGate(id, terminal) {
        const g = new Gate(id, terminal);
        this._atc.addGate(g);
        this._gates.push(g);
    }

    addFlight(number, origin, dest, dep, arr, aircraft) {
        const f = new Flight(number, origin, dest, dep, arr, aircraft, this._notifier);
        this._flights.push(f);
        return f;
    }
}

// --- Demo ---
function main() {
    const notifier = new FlightStatusNotifier();
    const atc = AirTrafficControl.getInstance();
    const airport = Airport.getInstance('JFK International', atc, notifier);

    // Infrastructure
    airport.addRunway('RWY-04L');
    airport.addRunway('RWY-04R');
    airport.addGate('A1', 'T1');
    airport.addGate('A2', 'T1');
    airport.addGate('B1', 'T2');

    // Subscribers
    const pn = new PassengerNotifier();
    const db = new DisplayBoard();
    const cn = new CrewNotifier();
    notifier.subscribe(pn);
    notifier.subscribe(db);
    notifier.subscribe(cn);

    // Flight setup
    const f1 = airport.addFlight('AA100', 'JFK', 'LAX', '08:00', '11:00', 'Boeing 737');
    const p1 = f1.addPassenger('Alice Johnson');
    f1.addCrewMember('Capt. Smith', CrewRole.PILOT);
    f1.addCrewMember('FA. Davis', CrewRole.FLIGHT_ATTENDANT);

    const ops = new AirportOperations(atc, notifier);

    try {
        ops.processCheckIn(f1, p1);
        ops.processBoarding(f1);
        ops.processDeparture(f1);

        // Inbound flight: already en route, entering airspace
        const f2 = airport.addFlight('UA202', 'ORD', 'JFK', '14:00', '17:00', 'Airbus A320');
        f2.addPassenger('Bob Williams');
        f2.enterAirspace();
        console.log('\n--- Inbound flight arriving ---');
        ops.processArrival(f2);
    } catch (err) {
        console.error('ERROR:', err instanceof Error ? err.message : err);
    }
}

main();
```

---

### TypeScript Implementation

```typescript
// airport.ts

// --- Enums ---
enum FlightState {
    SCHEDULED = 'SCHEDULED',
    CHECK_IN = 'CHECK_IN',
    BOARDING = 'BOARDING',
    DEPARTED = 'DEPARTED',
    AIRBORNE = 'AIRBORNE',
    LANDING = 'LANDING',
    ARRIVED = 'ARRIVED',
    CANCELLED = 'CANCELLED',
}

const VALID_TRANSITIONS: Record<FlightState, FlightState[]> = {
    [FlightState.SCHEDULED]: [FlightState.CHECK_IN, FlightState.AIRBORNE, FlightState.CANCELLED],
    [FlightState.CHECK_IN]: [FlightState.BOARDING, FlightState.CANCELLED],
    [FlightState.BOARDING]: [FlightState.DEPARTED, FlightState.CANCELLED],
    [FlightState.DEPARTED]: [FlightState.AIRBORNE],
    [FlightState.AIRBORNE]: [FlightState.LANDING],
    [FlightState.LANDING]: [FlightState.ARRIVED],
    [FlightState.ARRIVED]: [],
    [FlightState.CANCELLED]: [],
};

function isValidTransition(from: FlightState, to: FlightState): boolean {
    return VALID_TRANSITIONS[from]?.includes(to) ?? false;
}

enum BaggageState {
    CHECKED_IN = 'CHECKED_IN',
    LOADED = 'LOADED',
    IN_TRANSIT = 'IN_TRANSIT',
    ARRIVED = 'ARRIVED',
    CLAIMED = 'CLAIMED',
    LOST = 'LOST',
}

enum CrewRole {
    PILOT = 'PILOT',
    CO_PILOT = 'CO_PILOT',
    FLIGHT_ATTENDANT = 'FLIGHT_ATTENDANT',
}

// --- Observer interfaces ---
interface FlightStatusListener {
    onFlightStatusChanged(flight: Flight, oldState: FlightState, newState: FlightState): void;
}

class FlightStatusNotifier {
    private subscribers = new Set<FlightStatusListener>();

    subscribe(listener: FlightStatusListener): void {
        this.subscribers.add(listener);
    }

    unsubscribe(listener: FlightStatusListener): void {
        this.subscribers.delete(listener);
    }

    notify(flight: Flight, oldState: FlightState, newState: FlightState): void {
        for (const sub of this.subscribers) {
            sub.onFlightStatusChanged(flight, oldState, newState);
        }
    }
}

// --- Baggage ---
class Baggage {
    readonly id: string;
    readonly tag: string;
    readonly ownerId: string;
    status: BaggageState = BaggageState.CHECKED_IN;

    constructor(ownerId: string) {
        this.id = crypto.randomUUID();
        this.tag = `TAG-${this.id.slice(0, 8)}`;
        this.ownerId = ownerId;
    }

    updateStatus(status: BaggageState): void {
        this.status = status;
    }
}

// --- Passenger ---
class Passenger {
    readonly id: string;
    readonly name: string;
    seat: string | null = null;
    checkedIn = false;
    baggage: Baggage[] = [];

    constructor(name: string) {
        this.id = crypto.randomUUID();
        this.name = name;
    }

    checkIn(): void {
        this.checkedIn = true;
    }
}

// --- CrewMember ---
class CrewMember {
    readonly id: string;
    readonly name: string;
    readonly role: CrewRole;

    constructor(name: string, role: CrewRole) {
        this.id = crypto.randomUUID();
        this.name = name;
        this.role = role;
    }
}

// --- Gate ---
class Gate {
    readonly id: string;
    readonly terminal: string;
    isOccupied = false;
    currentFlight: Flight | null = null;

    constructor(id: string, terminal: string) {
        this.id = id;
        this.terminal = terminal;
    }

    assign(flight: Flight): boolean {
        if (this.isOccupied) return false;
        this.isOccupied = true;
        this.currentFlight = flight;
        flight.assignGate(this);
        return true;
    }

    release(): void {
        this.isOccupied = false;
        this.currentFlight = null;
    }
}

// --- Runway ---
class Runway {
    readonly id: string;
    isOccupied = false;
    currentFlight: Flight | null = null;

    constructor(id: string) {
        this.id = id;
    }

    assign(flight: Flight): boolean {
        if (this.isOccupied) return false;
        this.isOccupied = true;
        this.currentFlight = flight;
        flight.assignRunway(this);
        return true;
    }

    release(): void {
        this.isOccupied = false;
        this.currentFlight = null;
    }
}

// --- Flight (State pattern) ---
class Flight {
    readonly flightNumber: string;
    readonly origin: string;
    readonly destination: string;
    readonly departureTime: string;
    readonly arrivalTime: string;
    readonly aircraft: string;

    private _state: FlightState = FlightState.SCHEDULED;
    private _gate: Gate | null = null;
    private _runway: Runway | null = null;
    private _passengers: Passenger[] = [];
    private _crew: CrewMember[] = [];
    private _baggage: Baggage[] = [];
    private readonly _notifier: FlightStatusNotifier;

    constructor(
        flightNumber: string,
        origin: string,
        destination: string,
        departureTime: string,
        arrivalTime: string,
        aircraft: string,
        notifier: FlightStatusNotifier,
    ) {
        this.flightNumber = flightNumber;
        this.origin = origin;
        this.destination = destination;
        this.departureTime = departureTime;
        this.arrivalTime = arrivalTime;
        this.aircraft = aircraft;
        this._notifier = notifier;
    }

    get state(): FlightState { return this._state; }
    get gate(): Gate | null { return this._gate; }
    get runway(): Runway | null { return this._runway; }

    assignGate(gate: Gate): void { this._gate = gate; }
    assignRunway(runway: Runway): void { this._runway = runway; }

    private transition(newState: FlightState): void {
        if (!isValidTransition(this._state, newState)) {
            throw new Error(`Invalid transition: ${this._state} -> ${newState}`);
        }
        const old = this._state;
        this._state = newState;
        console.log(`[Flight ${this.flightNumber}] ${old} -> ${newState}`);
        this._notifier.notify(this, old, newState);
    }

    openCheckIn(): void { this.transition(FlightState.CHECK_IN); }
    startBoarding(): void { this.transition(FlightState.BOARDING); }
    depart(): void { this.transition(FlightState.DEPARTED); }
    takeoff(): void { this.transition(FlightState.AIRBORNE); }
    enterAirspace(): void { this.transition(FlightState.AIRBORNE); }
    beginLanding(): void { this.transition(FlightState.LANDING); }
    arrive(): void { this.transition(FlightState.ARRIVED); }
    cancel(): void { this.transition(FlightState.CANCELLED); }

    addPassenger(name: string): Passenger {
        const p = new Passenger(name);
        this._passengers.push(p);
        return p;
    }

    addCrewMember(name: string, role: CrewRole): CrewMember {
        const c = new CrewMember(name, role);
        this._crew.push(c);
        return c;
    }

    addBaggage(owner: Passenger): Baggage {
        const b = new Baggage(owner.id);
        this._baggage.push(b);
        return b;
    }
}

// --- Command pattern ---
interface FlightCommand {
    execute(): void;
    description(): string;
}

// --- AirTrafficControl (Mediator + Singleton) ---
class AirTrafficControl {
    private static _instance: AirTrafficControl | null = null;

    private readonly _runways: Runway[] = [];
    private readonly _gates: Gate[] = [];
    private readonly _commandQueue: FlightCommand[] = [];

    private constructor() {}

    static getInstance(): AirTrafficControl {
        if (!AirTrafficControl._instance) {
            AirTrafficControl._instance = new AirTrafficControl();
        }
        return AirTrafficControl._instance;
    }

    addRunway(runway: Runway): void { this._runways.push(runway); }
    addGate(gate: Gate): void { this._gates.push(gate); }

    requestRunway(flight: Flight): Runway | null {
        const rwy = this._runways.find(r => !r.isOccupied);
        if (rwy) rwy.assign(flight);
        return rwy ?? null;
    }

    releaseRunway(runway: Runway): void {
        runway.release();
        console.log(`\x1b[32m[ATC] Runway ${runway.id} released\x1b[0m`);
    }

    requestGate(flight: Flight, terminal: string = ''): Gate | null {
        const gate = this._gates.find(
            g => !g.isOccupied && (!terminal || g.terminal === terminal),
        );
        if (gate) gate.assign(flight);
        return gate ?? null;
    }

    releaseGate(gate: Gate): void {
        gate.release();
        console.log(`\x1b[32m[ATC] Gate ${gate.id} released\x1b[0m`);
    }

    queueCommand(cmd: FlightCommand): void {
        console.log(`[ATC] Queued: ${cmd.description()}`);
        this._commandQueue.push(cmd);
    }

    processQueue(): void {
        for (const cmd of this._commandQueue) cmd.execute();
        this._commandQueue.length = 0;
    }

    coordinateLanding(flight: Flight): void {
        console.log(`[ATC] Coordinating landing for ${flight.flightNumber}`);
        flight.beginLanding();
        const rwy = this.requestRunway(flight);
        if (!rwy) throw new Error('No available runway for landing');
        console.log(`[ATC] Assigned runway ${rwy.id} for landing`);
        flight.arrive();
        this.releaseRunway(rwy);
        const gate = this.requestGate(flight);
        if (!gate) throw new Error('No available gate for arrival');
        console.log(`[ATC] Assigned gate ${gate.id} for arrival`);
    }

    coordinateTakeoff(flight: Flight): void {
        console.log(`[ATC] Coordinating takeoff for ${flight.flightNumber}`);
        const rwy = this.requestRunway(flight);
        if (!rwy) throw new Error('No available runway for takeoff');
        console.log(`[ATC] Assigned runway ${rwy.id} for takeoff`);
        flight.takeoff();
        this.releaseRunway(rwy);
        if (flight.gate) this.releaseGate(flight.gate);
    }
}

// --- Command implementations ---
class TakeoffCommand implements FlightCommand {
    constructor(
        private readonly flight: Flight,
        private readonly atc: AirTrafficControl,
    ) {}

    execute(): void { this.atc.coordinateTakeoff(this.flight); }
    description(): string { return `TAKEOFF ${this.flight.flightNumber}`; }
}

class LandingCommand implements FlightCommand {
    constructor(
        private readonly flight: Flight,
        private readonly atc: AirTrafficControl,
    ) {}

    execute(): void { this.atc.coordinateLanding(this.flight); }
    description(): string { return `LAND ${this.flight.flightNumber}`; }
}

// --- Observer: concrete subscribers ---
class PassengerNotifier implements FlightStatusListener {
    onFlightStatusChanged(flight: Flight, _oldState: FlightState, newState: FlightState): void {
        console.log(`  [Notifier->Passengers] Flight ${flight.flightNumber} is now ${newState}`);
    }
}

class DisplayBoard implements FlightStatusListener {
    onFlightStatusChanged(flight: Flight, _oldState: FlightState, newState: FlightState): void {
        console.log(`  [DisplayBoard] ${flight.flightNumber} -> ${newState}`);
    }
}

class CrewNotifier implements FlightStatusListener {
    onFlightStatusChanged(flight: Flight, _oldState: FlightState, newState: FlightState): void {
        console.log(`  [Notifier->Crew] ${flight.flightNumber} status changed to ${newState}`);
    }
}

// --- Facade: AirportOperations ---
class AirportOperations {
    constructor(
        private readonly atc: AirTrafficControl,
        private readonly notifier: FlightStatusNotifier,
    ) {}

    processCheckIn(flight: Flight, passenger: Passenger): void {
        console.log(`\n=== Check-in: ${passenger.name} for ${flight.flightNumber} ===`);
        if (![FlightState.CHECK_IN, FlightState.SCHEDULED].includes(flight.state)) {
            throw new Error('Cannot check in at current flight state');
        }
        if (flight.state === FlightState.SCHEDULED) flight.openCheckIn();
        passenger.checkIn();
        const bag = flight.addBaggage(passenger);
        passenger.baggage.push(bag);
        console.log(`  Check-in complete. Baggage ${bag.tag} tagged.`);
    }

    processBoarding(flight: Flight): void {
        console.log(`\n=== Boarding ${flight.flightNumber} ===`);
        flight.startBoarding();
        console.log('  Boarding complete.');
    }

    processDeparture(flight: Flight): void {
        console.log(`\n=== Departure: ${flight.flightNumber} ===`);
        flight.depart();
        this.atc.queueCommand(new TakeoffCommand(flight, this.atc));
        this.atc.processQueue();
    }

    processArrival(flight: Flight): void {
        console.log(`\n=== Arrival: ${flight.flightNumber} ===`);
        this.atc.queueCommand(new LandingCommand(flight, this.atc));
        this.atc.processQueue();
    }
}

// --- Airport (Singleton) ---
class Airport {
    private static _instance: Airport | null = null;

    readonly name: string;
    private readonly atc: AirTrafficControl;
    private readonly notifier: FlightStatusNotifier;
    private readonly runways: Runway[] = [];
    private readonly gates: Gate[] = [];
    private readonly flights: Flight[] = [];

    private constructor(name: string, atc: AirTrafficControl, notifier: FlightStatusNotifier) {
        this.name = name;
        this.atc = atc;
        this.notifier = notifier;
    }

    static getInstance(
        name: string,
        atc: AirTrafficControl,
        notifier: FlightStatusNotifier,
    ): Airport {
        if (!Airport._instance) {
            Airport._instance = new Airport(name, atc, notifier);
        }
        return Airport._instance;
    }

    addRunway(id: string): void {
        const r = new Runway(id);
        this.atc.addRunway(r);
        this.runways.push(r);
    }

    addGate(id: string, terminal: string): void {
        const g = new Gate(id, terminal);
        this.atc.addGate(g);
        this.gates.push(g);
    }

    addFlight(
        number: string,
        origin: string,
        dest: string,
        dep: string,
        arr: string,
        aircraft: string,
    ): Flight {
        const f = new Flight(number, origin, dest, dep, arr, aircraft, this.notifier);
        this.flights.push(f);
        return f;
    }
}

// --- Demo ---
function main(): void {
    const notifier = new FlightStatusNotifier();
    const atc = AirTrafficControl.getInstance();
    const airport = Airport.getInstance('JFK International', atc, notifier);

    // Infrastructure
    airport.addRunway('RWY-04L');
    airport.addRunway('RWY-04R');
    airport.addGate('A1', 'T1');
    airport.addGate('A2', 'T1');
    airport.addGate('B1', 'T2');

    // Subscribers
    const pn = new PassengerNotifier();
    const db = new DisplayBoard();
    const cn = new CrewNotifier();
    notifier.subscribe(pn);
    notifier.subscribe(db);
    notifier.subscribe(cn);

    // Flight setup
    const f1 = airport.addFlight('AA100', 'JFK', 'LAX', '08:00', '11:00', 'Boeing 737');
    const p1 = f1.addPassenger('Alice Johnson');
    f1.addCrewMember('Capt. Smith', CrewRole.PILOT);
    f1.addCrewMember('FA. Davis', CrewRole.FLIGHT_ATTENDANT);

    const ops = new AirportOperations(atc, notifier);

    try {
        ops.processCheckIn(f1, p1);
        ops.processBoarding(f1);
        ops.processDeparture(f1);

        // Inbound flight: already en route, entering airspace
        const f2 = airport.addFlight('UA202', 'ORD', 'JFK', '14:00', '17:00', 'Airbus A320');
        f2.addPassenger('Bob Williams');
        f2.enterAirspace();
        console.log('\n--- Inbound flight arriving ---');
        ops.processArrival(f2);
    } catch (err) {
        console.error('ERROR:', err instanceof Error ? err.message : err);
    }
}

main();
```

---

## Section 7: Sequence Diagram

### Arrival Sequence: Approach → Runway → Gate → Disembark → Baggage Claim

```mermaid
sequenceDiagram
    participant Flight
    participant ATC as AirTrafficControl
    participant Runway
    participant Gate
    participant Notifier as FlightStatusNotifier
    participant Display as DisplayBoard
    passenger P as PassengerNotifier
    participant Ops as AirportOperations

    Note over Flight: State = AIRBORNE

    Flight->>ATC: requests landing clearance
    ATC->>ATC: queueCommand(LandingCommand)
    ATC->>ATC: processQueue()

    ATC->>Flight: beginLanding()
    Flight->>Notifier: notify(AIRBORNE → LANDING)
    par Notification
        Notifier->>Display: onFlightStatusChanged
        Notifier->>P: onFlightStatusChanged
    end

    ATC->>Runway: requestRunway(flight)
    Runway-->>ATC: runway assigned
    ATC->>Flight: arrive()
    Flight->>Notifier: notify(LANDING → ARRIVED)
    par Notification
        Notifier->>Display: onFlightStatusChanged
        Notifier->>P: onFlightStatusChanged
    end

    ATC->>Runway: releaseRunway()
    Runway-->>ATC: runway free

    ATC->>Gate: requestGate(flight)
    Gate-->>ATC: gate assigned
    ATC->>Gate: assign(flight)

    Note over Ops: processArrival complete
    Note over Flight: Passengers disembark
    Note over Flight: Baggage → BaggageClaim
```

### Departure Sequence: Check-in → Boarding → Takeoff

```mermaid
sequenceDiagram
    participant P as Passenger
    participant Ops as AirportOperations
    participant Flight
    participant ATC as AirTrafficControl
    participant Gate
    participant Runway
    participant Notifier as FlightStatusNotifier

    P->>Ops: processCheckIn(flight)
    Ops->>Flight: openCheckIn()
    Flight->>Notifier: notify(SCHEDULED → CHECK_IN)
    Ops->>P: checkIn()
    Ops->>Flight: addBaggage(owner)
    Note over Ops: Boarding pass issued

    Ops->>Ops: processBoarding(flight)
    Ops->>Flight: startBoarding()
    Flight->>Notifier: notify(CHECK_IN → BOARDING)

    Ops->>Ops: processDeparture(flight)
    Ops->>Flight: depart()
    Flight->>Notifier: notify(BOARDING → DEPARTED)

    Ops->>ATC: queueCommand(TakeoffCommand)
    ATC->>ATC: processQueue()

    ATC->>Runway: requestRunway(flight)
    Runway-->>ATC: runway assigned
    ATC->>Flight: takeoff()
    Flight->>Notifier: notify(DEPARTED → AIRBORNE)
    ATC->>Runway: releaseRunway()
    ATC->>Gate: releaseGate()
```

---

## Section 8: Extensibility

The system is designed to accommodate growth and change across several dimensions:

### 1. New Aircraft Types
The `aircraft` field on `Flight` is a string in the core domain. Type-specific characteristics (wingspan, fuel requirements, noise category) can be added as an `AircraftType` entity without modifying any pattern — simply extend the `Runway` entity with compatibility checks that ATC uses during `requestRunway()`.

### 2. New Notification Channels
The Observer pattern (`FlightStatusNotifier` + `FlightStatusListener` interface) is channel-agnostic. Add an `SMSNotifier`, `EmailNotifier`, `MobilePushNotifier`, or `WebhookNotifier` — each implements `onFlightStatusChanged()`. No changes to `Flight`, `ATC`, or existing notifiers.

### 3. Priority / Emergency Flights
Extend the Command pattern with `PriorityTakeoffCommand` / `PriorityLandingCommand`. The command queue in ATC can be replaced with a priority queue (`PriorityQueue<FlightCommand>`) without touching `Flight` or `Runway`.

### 4. Multiple Terminals / Concourses
The `Gate` entity already has a `terminal` field. ATC's `requestGate()` filters by terminal. To add a new terminal, create gates and register them with ATC — the Mediator pattern keeps routing centralized.

### 5. Baggage Tracking & RFID
The `Baggage` entity has a lightweight state machine (`BaggageState`). A `BaggageTrackingSystem` can subscribe to baggage state changes via a separate `BaggageNotifier` (reusing the Observer pattern), or baggage can be linked to RFID scan events through a new `BaggageScanEvent` entity.

### 6. Crew Scheduling & Compliance
The `CrewMember` can be extended with `workHours`, `certifications`, and `restPeriod` fields. Add a `CrewScheduler` that validates legality before assignment (e.g., FAA flight-time limits). This sits alongside `AirportOperations` as an additional facade or service.

### 7. Internationalization & Airlines
`Airport` can own a collection of `Airline` entities, each with their own gates, flight prefixes, and branding. `Flight` gains an `airline` reference. The Mediator continues to resolve resource contention regardless of airline.

### 8. Persistent Storage
The current implementation is in-memory. To persist, inject repository interfaces (`FlightRepository`, `GateRepository`, etc.) via constructor. The existing patterns remain unchanged — repositories sit behind the facade.

### 9. Testing
Every pattern enables isolated testing:
- **Mediator**: Mock ATC to test Gate/Runway in isolation
- **Observer**: Use a `SpyNotifier` that records calls for assertions
- **State**: Test every transition independently
- **Command**: Execute commands directly without queuing
- **Facade**: Mock the underlying subsystems
- **Singleton**: Provide a `reset()` method for test teardown (test-only)

### 10. Airline-Specific Gate Allocation
Add a `GateAllocationStrategy` interface (Strategy pattern). Implement `NearestToSecurityStrategy`, `AirlinePreferredStrategy`, `InternationalFirstStrategy`. Inject into ATC. This allows gate allocation policies to vary without modifying the mediator's resource allocation logic.
