# Observer

## Analogy

A stock trading platform needs to update multiple displays (price ticker, chart widget, portfolio summary) whenever a stock price changes. The Observer pattern defines a one-to-many dependency: the `Stock` (subject) maintains a list of `Observer` widgets. When the price changes, the subject calls `update()` on each observer automatically. New display types can be added without modifying the stock class, and observers can be removed at runtime.

## Intent

Defines a subscription mechanism to notify multiple objects about any events that happen to the object they're observing.

## Structure

- **Subject**: Maintains a list of observers. Provides methods to attach, detach, and notify observers.
- **ConcreteSubject**: Stores state of interest and notifies observers when state changes.
- **Observer**: Declares the update interface (typically `update()`) used by subjects.
- **ConcreteObserver**: Implements the update interface to keep its state consistent with the subject's state.

## C++

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Observer {
public:
    virtual ~Observer() = default;
    virtual void update(float temperature) = 0;
};

class Subject {
public:
    virtual ~Subject() = default;
    virtual void attach(std::shared_ptr<Observer> observer) = 0;
    virtual void detach(std::shared_ptr<Observer> observer) = 0;
    virtual void notify() = 0;
};

class WeatherStation : public Subject {
public:
    void setTemperature(float temp) {
        temperature_ = temp;
        notify();
    }

    void attach(std::shared_ptr<Observer> observer) override {
        observers_.push_back(std::move(observer));
    }

    void detach(std::shared_ptr<Observer> observer) override {
        observers_.erase(
            std::remove_if(observers_.begin(), observers_.end(),
                [&](const auto& obs) { return obs.get() == observer.get(); }),
            observers_.end()
        );
    }

    void notify() override {
        for (const auto& obs : observers_) {
            obs->update(temperature_);
        }
    }

private:
    float temperature_ = 0.0f;
    std::vector<std::shared_ptr<Observer>> observers_;
};

class PhoneDisplay : public Observer {
public:
    void update(float temperature) override {
        std::cout << "[PhoneDisplay] Temperature: " << temperature << "°C\n";
    }
};

class WindowDisplay : public Observer {
public:
    void update(float temperature) override {
        std::cout << "[WindowDisplay] Temperature: " << temperature << "°C\n";
    }
};

int main() {
    auto station = std::make_shared<WeatherStation>();

    auto phone = std::make_shared<PhoneDisplay>();
    auto window = std::make_shared<WindowDisplay>();

    station->attach(phone);
    station->attach(window);

    station->setTemperature(25.5f);
    station->setTemperature(30.0f);
}
```

## JavaScript

```js
class WeatherStation {
    constructor() {
        this.observers = [];
        this.temperature = 0;
    }

    attach(observer) {
        this.observers.push(observer);
    }

    detach(observer) {
        this.observers = this.observers.filter(obs => obs !== observer);
    }

    notify() {
        for (const observer of this.observers) {
            observer.update(this.temperature);
        }
    }

    setTemperature(temp) {
        console.log(`WeatherStation: new temperature ${temp}°C`);
        this.temperature = temp;
        this.notify();
    }
}

class PhoneDisplay {
    update(temperature) {
        console.log(`[PhoneDisplay] Temperature: ${temperature}°C`);
    }
}

class WindowDisplay {
    update(temperature) {
        console.log(`[WindowDisplay] Temperature: ${temperature}°C`);
    }
}

const station = new WeatherStation();
const phone = new PhoneDisplay();
const window = new WindowDisplay();

station.attach(phone);
station.attach(window);

station.setTemperature(25.5);
station.setTemperature(30.0);
```

## TypeScript

```ts
interface Observer {
    update(temperature: number): void;
}

interface Subject {
    attach(observer: Observer): void;
    detach(observer: Observer): void;
    notify(): void;
}

class WeatherStation implements Subject {
    private observers: Observer[] = [];
    private _temperature = 0;

    get temperature(): number { return this._temperature; }

    setTemperature(temp: number): void {
        console.log(`WeatherStation: new temperature ${temp}°C`);
        this._temperature = temp;
        this.notify();
    }

    attach(observer: Observer): void {
        this.observers.push(observer);
    }

    detach(observer: Observer): void {
        this.observers = this.observers.filter(obs => obs !== observer);
    }

    notify(): void {
        for (const observer of this.observers) {
            observer.update(this._temperature);
        }
    }
}

class PhoneDisplay implements Observer {
    update(temperature: number): void {
        console.log(`[PhoneDisplay] Temperature: ${temperature}°C`);
    }
}

class WindowDisplay implements Observer {
    update(temperature: number): void {
        console.log(`[WindowDisplay] Temperature: ${temperature}°C`);
    }
}

const station = new WeatherStation();
const phone = new PhoneDisplay();
const window = new WindowDisplay();

station.attach(phone);
station.attach(window);

station.setTemperature(25.5);
station.setTemperature(30.0);
```
