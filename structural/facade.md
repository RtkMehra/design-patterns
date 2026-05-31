# Facade

## Analogy

When you click "Compile" in an IDE, a complex sequence of operations occurs: lexical analysis, parsing, semantic analysis, optimization, and code generation. The Facade pattern hides this subsystem complexity behind a single `Compiler` class with a `compile()` method. The client interacts only with the facade, while the subsystems remain independently maintainable. A change to the optimizer doesn't affect the client code.

## Intent

Provides a simplified interface to a complex subsystem.

## Structure

- **Facade** — Provides a simple interface to the complex subsystem. Knows which subsystem classes are responsible for a request and delegates to them.
- **Additional Facade** — Can be created to prevent a single facade from becoming too bloated.
- **Complex Subsystem** — Consists of dozens of classes that require careful coordination. The facade is their entry point.

## C++

```cpp
#include <iostream>

class Amplifier {
public:
    void on() { std::cout << "Amplifier on\n"; }
    void off() { std::cout << "Amplifier off\n"; }
    void setVolume(int level) { std::cout << "Volume set to " << level << "\n"; }
};

class DVDPlayer {
public:
    void on() { std::cout << "DVD Player on\n"; }
    void play(std::string movie) {
        std::cout << "Playing \"" << movie << "\"\n";
    }
    void off() { std::cout << "DVD Player off\n"; }
};

class Projector {
public:
    void on() { std::cout << "Projector on\n"; }
    void setInput(DVDPlayer&) {
        std::cout << "Projector input set to DVD\n";
    }
    void off() { std::cout << "Projector off\n"; }
};

class Screen {
public:
    void down() { std::cout << "Screen lowered\n"; }
    void up() { std::cout << "Screen raised\n"; }
};

class HomeTheaterFacade {
    Amplifier& amp;
    DVDPlayer& dvd;
    Projector& projector;
    Screen& screen;
public:
    HomeTheaterFacade(Amplifier& a, DVDPlayer& d, Projector& p, Screen& s)
        : amp(a), dvd(d), projector(p), screen(s) {}

    void watchMovie(std::string movie) {
        std::cout << "--- Starting movie ---\n";
        screen.down();
        projector.on();
        projector.setInput(dvd);
        amp.on();
        amp.setVolume(30);
        dvd.on();
        dvd.play(movie);
    }

    void endMovie() {
        std::cout << "--- Ending movie ---\n";
        dvd.off();
        amp.off();
        projector.off();
        screen.up();
    }
};

int main() {
    Amplifier amp;
    DVDPlayer dvd;
    Projector projector;
    Screen screen;

    HomeTheaterFacade homeTheater(amp, dvd, projector, screen);
    homeTheater.watchMovie("Inception");
    homeTheater.endMovie();
    return 0;
}
```

## JavaScript

```javascript
class CPU {
    start() { console.log('CPU started'); }
    execute() { console.log('CPU executing'); }
    shutdown() { console.log('CPU shutdown'); }
}

class Memory {
    load(position, data) {
        console.log(`Memory loaded "${data}" at position ${position}`);
    }
}

class HardDrive {
    read(position, size) {
        return 'some data';
    }
}

class ComputerFacade {
    constructor() {
        this.cpu = new CPU();
        this.memory = new Memory();
        this.hardDrive = new HardDrive();
    }
    start() {
        console.log('--- Computer starting ---');
        this.cpu.start();
        const bootSector = this.hardDrive.read(0, 512);
        this.memory.load(0, bootSector);
        this.cpu.execute();
    }
    shutdown() {
        console.log('--- Computer shutting down ---');
        this.cpu.shutdown();
    }
}

const computer = new ComputerFacade();
computer.start();
computer.shutdown();
```

## TypeScript

```javascript
class CPU {
    start(): void { console.log('CPU started'); }
    execute(): void { console.log('CPU executing'); }
    shutdown(): void { console.log('CPU shutdown'); }
}

class Memory {
    load(position: number, data: string): void {
        console.log(`Memory loaded "${data}" at position ${position}`);
    }
}

class HardDrive {
    read(position: number, size: number): string {
        return 'some data';
    }
}

class ComputerFacade {
    private cpu = new CPU();
    private memory = new Memory();
    private hardDrive = new HardDrive();

    start(): void {
        console.log('--- Computer starting ---');
        this.cpu.start();
        const bootSector = this.hardDrive.read(0, 512);
        this.memory.load(0, bootSector);
        this.cpu.execute();
    }

    shutdown(): void {
        console.log('--- Computer shutting down ---');
        this.cpu.shutdown();
    }
}

const computer = new ComputerFacade();
computer.start();
computer.shutdown();
```
