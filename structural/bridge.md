# Bridge

## Analogy

Building a remote control application that must support multiple device types (TV, radio, projector) across multiple brands requires managing two independent dimensions of variation. The Bridge pattern separates the remote control abstraction from the device implementation. The `RemoteControl` class holds a reference to a `Device` interface. You can extend remotes (add `AdvancedRemoteControl`) and devices (add `TV`, `Radio`, `Projector`) independently — no combinatorial explosion of subclasses.

## Intent

Splits a large class into two separate hierarchies — abstraction and implementation — that can be developed independently.

## Structure

- **Abstraction** — Provides high-level control logic. Delegates the actual work to the implementation.
- **RefinedAbstraction** — Extends the abstraction with extra features.
- **Implementor** — Declares the interface for implementation classes.
- **ConcreteImplementor** — Implements the implementor interface with platform-specific code.

## C++

```cpp
#include <iostream>
#include <memory>

class Device {
public:
    virtual ~Device() = default;
    virtual bool isEnabled() = 0;
    virtual void enable() = 0;
    virtual void disable() = 0;
    virtual int getVolume() = 0;
    virtual void setVolume(int percent) = 0;
};

class TV : public Device {
    bool on = false;
    int volume = 30;
public:
    bool isEnabled() override { return on; }
    void enable() override { on = true; }
    void disable() override { on = false; }
    int getVolume() override { return volume; }
    void setVolume(int percent) override { volume = std::min(100, std::max(0, percent)); }
};

class Radio : public Device {
    bool on = false;
    int volume = 20;
public:
    bool isEnabled() override { return on; }
    void enable() override { on = true; }
    void disable() override { on = false; }
    int getVolume() override { return volume; }
    void setVolume(int percent) override { volume = std::min(100, std::max(0, percent)); }
};

class RemoteControl {
protected:
    Device& device;
public:
    RemoteControl(Device& d) : device(d) {}
    void togglePower() {
        if (device.isEnabled()) device.disable();
        else device.enable();
    }
    void volumeDown() { device.setVolume(device.getVolume() - 10); }
    void volumeUp() { device.setVolume(device.getVolume() + 10); }
};

class AdvancedRemoteControl : public RemoteControl {
public:
    AdvancedRemoteControl(Device& d) : RemoteControl(d) {}
    void mute() { device.setVolume(0); }
};

int main() {
    auto tv = TV();
    auto remote = AdvancedRemoteControl(tv);
    remote.togglePower();
    remote.volumeUp();
    std::cout << "TV volume: " << tv.getVolume() << "\n";
    remote.mute();
    std::cout << "TV volume after mute: " << tv.getVolume() << "\n";
    return 0;
}
```

## JavaScript

```javascript
class TV {
    constructor() {
        this.on = false;
        this.volume = 30;
    }
    isEnabled() { return this.on; }
    enable() { this.on = true; }
    disable() { this.on = false; }
    getVolume() { return this.volume; }
    setVolume(percent) { this.volume = Math.max(0, Math.min(100, percent)); }
}

class Radio {
    constructor() {
        this.on = false;
        this.volume = 20;
    }
    isEnabled() { return this.on; }
    enable() { this.on = true; }
    disable() { this.on = false; }
    getVolume() { return this.volume; }
    setVolume(percent) { this.volume = Math.max(0, Math.min(100, percent)); }
}

class RemoteControl {
    constructor(device) {
        this.device = device;
    }
    togglePower() {
        if (this.device.isEnabled()) this.device.disable();
        else this.device.enable();
    }
    volumeDown() { this.device.setVolume(this.device.getVolume() - 10); }
    volumeUp() { this.device.setVolume(this.device.getVolume() + 10); }
}

class AdvancedRemoteControl extends RemoteControl {
    mute() { this.device.setVolume(0); }
}

const tv = new TV();
const remote = new AdvancedRemoteControl(tv);
remote.togglePower();
remote.volumeUp();
console.log(tv.getVolume()); // 40
remote.mute();
console.log(tv.getVolume()); // 0
```

## TypeScript

```typescript
interface Device {
    isEnabled(): boolean;
    enable(): void;
    disable(): void;
    getVolume(): number;
    setVolume(percent: number): void;
}

class TV implements Device {
    private on = false;
    private volume = 30;
    isEnabled(): boolean { return this.on; }
    enable(): void { this.on = true; }
    disable(): void { this.on = false; }
    getVolume(): number { return this.volume; }
    setVolume(percent: number): void { this.volume = Math.max(0, Math.min(100, percent)); }
}

class Radio implements Device {
    private on = false;
    private volume = 20;
    isEnabled(): boolean { return this.on; }
    enable(): void { this.on = true; }
    disable(): void { this.on = false; }
    getVolume(): number { return this.volume; }
    setVolume(percent: number): void { this.volume = Math.max(0, Math.min(100, percent)); }
}

class RemoteControl {
    constructor(protected device: Device) {}
    togglePower(): void {
        if (this.device.isEnabled()) this.device.disable();
        else this.device.enable();
    }
    volumeDown(): void { this.device.setVolume(this.device.getVolume() - 10); }
    volumeUp(): void { this.device.setVolume(this.device.getVolume() + 10); }
}

class AdvancedRemoteControl extends RemoteControl {
    mute(): void { this.device.setVolume(0); }
}

const tv = new TV();
const remote = new AdvancedRemoteControl(tv);
remote.togglePower();
remote.volumeUp();
console.log(tv.getVolume());
remote.mute();
console.log(tv.getVolume());
```
