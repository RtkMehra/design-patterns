# Builder

## Analogy

Building a `House` object with dozens of optional parameters (garage, swimming pool, heating system, garden) leads to telescoping constructors or unwieldy parameter lists. The Builder pattern extracts construction into separate builder classes. A `Director` orchestrates the building steps in a specific sequence, while concrete builders (`WoodenHouseBuilder`, `StoneHouseBuilder`) implement each step differently. The same construction process can produce radically different representations.

## Intent

Lets you construct complex objects step by step, allowing different representations using the same construction code.

## Structure

| Component | Role |
|-----------|------|
| **Builder** (interface) | Declares the construction steps common to all builders |
| **ConcreteBuilder** | Implements the steps; provides a way to retrieve the result |
| **Director** | Defines the order of construction steps |
| **Product** | The complex object being built |

The Director knows the recipe (which steps to call in which order). The Builder knows how to execute each step. The client chooses which builder to give to the Director.

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <sstream>

// === Product ===
class Car {
public:
    void setSeats(int n) { seats_ = n; }
    void setEngine(const std::string& e) { engine_ = e; }
    void setTripComputer(bool v) { trip_computer_ = v; }
    void setGPS(bool v) { gps_ = v; }

    std::string describe() const {
        std::ostringstream oss;
        oss << "Car with " << seats_ << " seats, "
            << engine_ << " engine"
            << (trip_computer_ ? ", trip computer" : "")
            << (gps_ ? ", GPS" : "");
        return oss.str();
    }

private:
    int seats_ = 0;
    std::string engine_;
    bool trip_computer_ = false;
    bool gps_ = false;
};

// Manual is another Product (built with the same steps)
class Manual {
public:
    void setSeats(int n) {
        seats_desc_ = "Seats: " + std::to_string(n) + "\n";
    }
    void setEngine(const std::string& e) {
        engine_desc_ = "Engine: " + e + "\n";
    }
    void setTripComputer(bool v) {
        computer_desc_ = v ? "Has trip computer\n" : "";
    }
    void setGPS(bool v) {
        gps_desc_ = v ? "Has GPS\n" : "";
    }

    std::string describe() const {
        return seats_desc_ + engine_desc_ + computer_desc_ + gps_desc_;
    }

private:
    std::string seats_desc_;
    std::string engine_desc_;
    std::string computer_desc_;
    std::string gps_desc_;
};

// === Builder Interface ===
class Builder {
public:
    virtual ~Builder() = default;
    virtual void reset() = 0;
    virtual void setSeats(int n) = 0;
    virtual void setEngine(const std::string& e) = 0;
    virtual void setTripComputer() = 0;
    virtual void setGPS() = 0;
};

// === ConcreteBuilder A: builds Car ===
class CarBuilder : public Builder {
public:
    void reset() override {
        car_ = Car();
    }

    void setSeats(int n) override {
        car_.setSeats(n);
    }

    void setEngine(const std::string& e) override {
        car_.setEngine(e);
    }

    void setTripComputer() override {
        car_.setTripComputer(true);
    }

    void setGPS() override {
        car_.setGPS(true);
    }

    Car getResult() {
        return car_;
    }

private:
    Car car_;
};

// === ConcreteBuilder B: builds Manual ===
class ManualBuilder : public Builder {
public:
    void reset() override {
        manual_ = Manual();
    }

    void setSeats(int n) override {
        manual_.setSeats(n);
    }

    void setEngine(const std::string& e) override {
        manual_.setEngine(e);
    }

    void setTripComputer() override {
        manual_.setTripComputer(true);
    }

    void setGPS() override {
        manual_.setGPS(true);
    }

    Manual getResult() {
        return manual_;
    }

private:
    Manual manual_;
};

// === Director ===
class Director {
public:
    void constructSUV(Builder& builder) const {
        builder.reset();
        builder.setSeats(5);
        builder.setEngine("V6");
        builder.setTripComputer();
        builder.setGPS();
    }

    void constructSportsCar(Builder& builder) const {
        builder.reset();
        builder.setSeats(2);
        builder.setEngine("V8");
        builder.setTripComputer();
    }
};

int main() {
    Director director;

    CarBuilder carBuilder;
    ManualBuilder manualBuilder;

    // Build SUV
    director.constructSUV(carBuilder);
    director.constructSUV(manualBuilder);

    Car car = carBuilder.getResult();
    Manual manual = manualBuilder.getResult();

    std::cout << car.describe() << std::endl;
    // "Car with 5 seats, V6 engine, trip computer, GPS"

    std::cout << manual.describe() << std::endl;
    // "Seats: 5\nEngine: V6\nHas trip computer\nHas GPS\n"

    // Build sports car
    director.constructSportsCar(carBuilder);
    Car sportsCar = carBuilder.getResult();
    std::cout << sportsCar.describe() << std::endl;
    // "Car with 2 seats, V8 engine, trip computer"

    return 0;
}
```

---

## JavaScript

```javascript
// === Product ===
class Car {
    constructor() {
        this.seats = 0;
        this.engine = '';
        this.tripComputer = false;
        this.gps = false;
    }

    describe() {
        let desc = `Car with ${this.seats} seats, ${this.engine} engine`;
        if (this.tripComputer) desc += ', trip computer';
        if (this.gps) desc += ', GPS';
        return desc;
    }
}

class Manual {
    constructor() {
        this.seatsDesc = '';
        this.engineDesc = '';
        this.computerDesc = '';
        this.gpsDesc = '';
    }

    describe() {
        return this.seatsDesc + this.engineDesc + this.computerDesc + this.gpsDesc;
    }
}

// === Builder Interface (implicit) ===
class Builder {
    reset() { throw new Error('Must override'); }
    setSeats(n) { throw new Error('Must override'); }
    setEngine(e) { throw new Error('Must override'); }
    setTripComputer() { throw new Error('Must override'); }
    setGPS() { throw new Error('Must override'); }
}

// === ConcreteBuilders ===
class CarBuilder extends Builder {
    constructor() {
        super();
        this.car = new Car();
    }

    reset() {
        this.car = new Car();
    }

    setSeats(n) {
        this.car.seats = n;
    }

    setEngine(e) {
        this.car.engine = e;
    }

    setTripComputer() {
        this.car.tripComputer = true;
    }

    setGPS() {
        this.car.gps = true;
    }

    getResult() {
        return this.car;
    }
}

class ManualBuilder extends Builder {
    constructor() {
        super();
        this.manual = new Manual();
    }

    reset() {
        this.manual = new Manual();
    }

    setSeats(n) {
        this.manual.seatsDesc = `Seats: ${n}\n`;
    }

    setEngine(e) {
        this.manual.engineDesc = `Engine: ${e}\n`;
    }

    setTripComputer() {
        this.manual.computerDesc = 'Has trip computer\n';
    }

    setGPS() {
        this.manual.gpsDesc = 'Has GPS\n';
    }

    getResult() {
        return this.manual;
    }
}

// === Director ===
class Director {
    constructSUV(builder) {
        builder.reset();
        builder.setSeats(5);
        builder.setEngine('V6');
        builder.setTripComputer();
        builder.setGPS();
    }

    constructSportsCar(builder) {
        builder.reset();
        builder.setSeats(2);
        builder.setEngine('V8');
        builder.setTripComputer();
    }
}

// Usage
function main() {
    const director = new Director();

    const carBuilder = new CarBuilder();
    const manualBuilder = new ManualBuilder();

    director.constructSUV(carBuilder);
    director.constructSUV(manualBuilder);

    console.log(carBuilder.getResult().describe());
    // "Car with 5 seats, V6 engine, trip computer, GPS"

    console.log(manualBuilder.getResult().describe());
    // "Seats: 5\nEngine: V6\nHas trip computer\nHas GPS\n"

    director.constructSportsCar(carBuilder);
    console.log(carBuilder.getResult().describe());
    // "Car with 2 seats, V8 engine, trip computer"
}

main();
```

---

## TypeScript

```typescript
// === Products ===
class Car {
    seats: number = 0;
    engine: string = '';
    tripComputer: boolean = false;
    gps: boolean = false;

    describe(): string {
        let desc = `Car with ${this.seats} seats, ${this.engine} engine`;
        if (this.tripComputer) desc += ', trip computer';
        if (this.gps) desc += ', GPS';
        return desc;
    }
}

class Manual {
    private seatsDesc: string = '';
    private engineDesc: string = '';
    private computerDesc: string = '';
    private gpsDesc: string = '';

    setSeatsDesc(n: number): void {
        this.seatsDesc = `Seats: ${n}\n`;
    }
    setEngineDesc(e: string): void {
        this.engineDesc = `Engine: ${e}\n`;
    }
    setComputerDesc(v: boolean): void {
        this.computerDesc = v ? 'Has trip computer\n' : '';
    }
    setGpsDesc(v: boolean): void {
        this.gpsDesc = v ? 'Has GPS\n' : '';
    }

    describe(): string {
        return this.seatsDesc + this.engineDesc + this.computerDesc + this.gpsDesc;
    }
}

// === Builder Interface ===
interface Builder {
    reset(): void;
    setSeats(n: number): void;
    setEngine(e: string): void;
    setTripComputer(): void;
    setGPS(): void;
}

// === ConcreteBuilder A ===
class CarBuilder implements Builder {
    private car: Car = new Car();

    reset(): void {
        this.car = new Car();
    }

    setSeats(n: number): void {
        this.car.seats = n;
    }

    setEngine(e: string): void {
        this.car.engine = e;
    }

    setTripComputer(): void {
        this.car.tripComputer = true;
    }

    setGPS(): void {
        this.car.gps = true;
    }

    getResult(): Car {
        return this.car;
    }
}

// === ConcreteBuilder B ===
class ManualBuilder implements Builder {
    private manual: Manual = new Manual();

    reset(): void {
        this.manual = new Manual();
    }

    setSeats(n: number): void {
        this.manual.setSeatsDesc(n);
    }

    setEngine(e: string): void {
        this.manual.setEngineDesc(e);
    }

    setTripComputer(): void {
        this.manual.setComputerDesc(true);
    }

    setGPS(): void {
        this.manual.setGpsDesc(true);
    }

    getResult(): Manual {
        return this.manual;
    }
}

// === Director ===
class Director {
    constructSUV(builder: Builder): void {
        builder.reset();
        builder.setSeats(5);
        builder.setEngine('V6');
        builder.setTripComputer();
        builder.setGPS();
    }

    constructSportsCar(builder: Builder): void {
        builder.reset();
        builder.setSeats(2);
        builder.setEngine('V8');
        builder.setTripComputer();
    }
}

// Usage
function main(): void {
    const director = new Director();

    const carBuilder = new CarBuilder();
    const manualBuilder = new ManualBuilder();

    director.constructSUV(carBuilder);
    director.constructSUV(manualBuilder);

    console.log(carBuilder.getResult().describe());
    // "Car with 5 seats, V6 engine, trip computer, GPS"

    console.log(manualBuilder.getResult().describe());
    // "Seats: 5\nEngine: V6\nHas trip computer\nHas GPS\n"

    director.constructSportsCar(carBuilder);
    console.log(carBuilder.getResult().describe());
    // "Car with 2 seats, V8 engine, trip computer"
}

main();
```
