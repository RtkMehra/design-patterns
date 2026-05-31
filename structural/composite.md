# Composite

## Analogy

In a graphics editor, a user should be able to group shapes and treat the group as a single selectable, moveable, drawable entity. The Composite pattern defines a `Graphic` interface with operations like `draw()` and `move()`. Both primitive shapes (`Dot`, `Circle`) and compound shapes (`CompoundGraphic` containing children) implement this interface. The client works with all graphics uniformly — it doesn't need to distinguish between a single dot and a group of a hundred shapes.

## Intent

Composes objects into tree structures and lets clients work with individual objects and compositions uniformly.

## Structure

- **Component** — Declares the common interface for both leaf and composite objects.
- **Leaf** — A leaf node that has no children. It implements the Component interface directly.
- **Composite** — A container that stores child Components and implements the Component interface by delegating to its children.

## C++

```cpp
#include <iostream>
#include <vector>
#include <memory>

class Graphic {
public:
    virtual ~Graphic() = default;
    virtual void draw() = 0;
};

class Dot : public Graphic {
    int x, y;
public:
    Dot(int x, int y) : x(x), y(y) {}
    void draw() override {
        std::cout << "Dot at (" << x << ", " << y << ")\n";
    }
};

class Circle : public Graphic {
    int x, y, radius;
public:
    Circle(int x, int y, int r) : x(x), y(y), radius(r) {}
    void draw() override {
        std::cout << "Circle at (" << x << ", " << y << ") radius " << radius << "\n";
    }
};

class CompoundGraphic : public Graphic {
    std::vector<std::shared_ptr<Graphic>> children;
public:
    void add(std::shared_ptr<Graphic> child) {
        children.push_back(child);
    }
    void remove(std::shared_ptr<Graphic> child) {
        children.erase(std::remove(children.begin(), children.end(), child), children.end());
    }
    void draw() override {
        for (auto& child : children) {
            child->draw();
        }
    }
};

int main() {
    auto dot1 = std::make_shared<Dot>(1, 2);
    auto circle = std::make_shared<Circle>(5, 7, 10);

    auto group = std::make_shared<CompoundGraphic>();
    group->add(dot1);
    group->add(circle);

    auto dot2 = std::make_shared<Dot>(8, 9);
    auto bigGroup = std::make_shared<CompoundGraphic>();
    bigGroup->add(dot2);
    bigGroup->add(group);

    bigGroup->draw();
    return 0;
}
```

## JavaScript

```javascript
class Graphic {
    draw() { throw new Error('Not implemented'); }
}

class Dot extends Graphic {
    constructor(x, y) {
        super();
        this.x = x;
        this.y = y;
    }
    draw() {
        console.log(`Dot at (${this.x}, ${this.y})`);
    }
}

class Circle extends Graphic {
    constructor(x, y, radius) {
        super();
        this.x = x;
        this.y = y;
        this.radius = radius;
    }
    draw() {
        console.log(`Circle at (${this.x}, ${this.y}) radius ${this.radius}`);
    }
}

class CompoundGraphic extends Graphic {
    constructor() {
        super();
        this.children = [];
    }
    add(child) { this.children.push(child); }
    remove(child) {
        this.children = this.children.filter(c => c !== child);
    }
    draw() {
        for (const child of this.children) {
            child.draw();
        }
    }
}

const dot1 = new Dot(1, 2);
const circle = new Circle(5, 7, 10);
const group = new CompoundGraphic();
group.add(dot1);
group.add(circle);

const dot2 = new Dot(8, 9);
const bigGroup = new CompoundGraphic();
bigGroup.add(dot2);
bigGroup.add(group);
bigGroup.draw();
```

## TypeScript

```typescript
interface Graphic {
    draw(): void;
}

class Dot implements Graphic {
    constructor(private x: number, private y: number) {}
    draw(): void {
        console.log(`Dot at (${this.x}, ${this.y})`);
    }
}

class Circle implements Graphic {
    constructor(
        private x: number,
        private y: number,
        private radius: number
    ) {}
    draw(): void {
        console.log(`Circle at (${this.x}, ${this.y}) radius ${this.radius}`);
    }
}

class CompoundGraphic implements Graphic {
    private children: Graphic[] = [];
    add(child: Graphic): void { this.children.push(child); }
    remove(child: Graphic): void {
        this.children = this.children.filter(c => c !== child);
    }
    draw(): void {
        for (const child of this.children) {
            child.draw();
        }
    }
}

const dot1 = new Dot(1, 2);
const circle = new Circle(5, 7, 10);
const group = new CompoundGraphic();
group.add(dot1);
group.add(circle);

const dot2 = new Dot(8, 9);
const bigGroup = new CompoundGraphic();
bigGroup.add(dot2);
bigGroup.add(group);
bigGroup.draw();
```
