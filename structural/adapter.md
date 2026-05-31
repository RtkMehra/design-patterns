# Adapter

## Analogy

When integrating a third-party analytics library that consumes JSON, but your application produces XML, you face an interface mismatch. Rather than modifying the library (which may not have available source code) or converting your entire data pipeline, you create an Adapter. The adapter implements the interface your app expects, wraps the analytics service, and translates XML calls into the JSON interface the library understands — without either side knowing about the other.

## Intent

Allows objects with incompatible interfaces to collaborate.

## Structure

- **Target** — Defines the domain-specific interface the client uses.
- **Adaptee** — Defines an existing incompatible interface that needs adapting.
- **Adapter** — Wraps the Adaptee and implements the Target interface, translating calls between the two.
- **Client** — Collaborates with objects conforming to the Target interface.

## C++

```cpp
#include <iostream>
#include <memory>

// Round hole expects round pegs (Target interface)
class RoundHole {
public:
    int radius;
    RoundHole(int r) : radius(r) {}
    bool fits(class RoundPeg& peg);
};

class RoundPeg {
public:
    int radius;
    RoundPeg() : radius(0) {}
    RoundPeg(int r) : radius(r) {}
};

bool RoundHole::fits(RoundPeg& peg) {
    return radius >= peg.radius;
}

// Square peg (Adaptee) has a completely different interface
class SquarePeg {
public:
    int width;
    SquarePeg(int w) : width(w) {}
};

// Adapter makes SquarePeg work with RoundHole
class SquarePegAdapter : public RoundPeg {
public:
    SquarePeg peg;
    SquarePegAdapter(SquarePeg p) : peg(p) {}
    // Adapts square peg's width to a compatible round radius
    int radius() {
        return peg.width * 0.707; // half of diagonal
    }
};

int main() {
    auto hole = RoundHole(5);
    auto rpeg = RoundPeg(5);
    std::cout << "Round peg fits: " << hole.fits(rpeg) << "\n";

    auto small_sqpeg = SquarePeg(5);
    auto large_sqpeg = SquarePeg(10);
    auto small_adapter = SquarePegAdapter(small_sqpeg);
    auto large_adapter = SquarePegAdapter(large_sqpeg);

    std::cout << "Small square peg fits: " << hole.fits(small_adapter) << "\n";
    std::cout << "Large square peg fits: " << hole.fits(large_adapter) << "\n";
    return 0;
}
```

## JavaScript

```javascript
class RoundHole {
    constructor(radius) {
        this.radius = radius;
    }
    fits(peg) {
        return this.radius >= peg.radius;
    }
}

class RoundPeg {
    constructor(radius = 0) {
        this.radius = radius;
    }
}

class SquarePeg {
    constructor(width) {
        this.width = width;
    }
}

class SquarePegAdapter extends RoundPeg {
    constructor(sqPeg) {
        super();
        this.peg = sqPeg;
    }
    get radius() {
        return this.peg.width * 0.707;
    }
}

const hole = new RoundHole(5);
console.log(hole.fits(new RoundPeg(5))); // true

const smallAdapter = new SquarePegAdapter(new SquarePeg(5));
const largeAdapter = new SquarePegAdapter(new SquarePeg(10));
console.log(hole.fits(smallAdapter)); // true
console.log(hole.fits(largeAdapter)); // false
```

## TypeScript

```typescript
interface RoundPegInterface {
    radius: number;
}

class RoundHole {
    constructor(public radius: number) {}
    fits(peg: RoundPegInterface): boolean {
        return this.radius >= peg.radius;
    }
}

class RoundPeg implements RoundPegInterface {
    constructor(public radius: number = 0) {}
}

class SquarePeg {
    constructor(public width: number) {}
}

class SquarePegAdapter implements RoundPegInterface {
    private peg: SquarePeg;
    constructor(peg: SquarePeg) {
        this.peg = peg;
    }
    get radius(): number {
        return this.peg.width * 0.707;
    }
}

const hole = new RoundHole(5);
console.log(hole.fits(new RoundPeg(5)));

const smallAdapter = new SquarePegAdapter(new SquarePeg(5));
const largeAdapter = new SquarePegAdapter(new SquarePeg(10));
console.log(hole.fits(smallAdapter));
console.log(hole.fits(largeAdapter));
```
