# Prototype

## Analogy

Consider a game engine spawning thousands of enemy entities at runtime. Instantiating each enemy via its class constructor with full initialization is expensive and couples the spawning code to concrete enemy types. The Prototype pattern maintains a registry of pre-configured prototype objects. Spawning a new enemy is a single `clone()` call — the new object is an exact copy of the prototype, and the spawning code never needs to know the concrete class.

## Intent

Lets you copy existing objects without making your code dependent on their classes.

## Structure

| Component | Role |
|-----------|------|
| **Prototype** (interface) | Declares the `clone()` method |
| **ConcretePrototype** | Implements `clone()` to copy itself |
| **Client** | Calls `clone()` on any prototype without knowing its concrete type |

The key benefit: the client can produce copies of objects without knowing their exact type — it just calls `clone()`. This avoids repeating expensive construction logic.

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

// === Prototype Interface ===
class Shape {
public:
    virtual ~Shape() = default;
    virtual std::unique_ptr<Shape> clone() const = 0;
    virtual void draw() const = 0;
};

// === ConcretePrototype A ===
class Circle : public Shape {
public:
    explicit Circle(int radius) : radius_(radius) {}

    std::unique_ptr<Shape> clone() const override {
        return std::make_unique<Circle>(*this);
    }

    void draw() const override {
        std::cout << "Drawing a Circle with radius " << radius_ << std::endl;
    }

    void setRadius(int r) { radius_ = r; }

private:
    int radius_;
};

// === ConcretePrototype B ===
class Rectangle : public Shape {
public:
    Rectangle(int width, int height)
        : width_(width), height_(height) {}

    std::unique_ptr<Shape> clone() const override {
        return std::make_unique<Rectangle>(*this);
    }

    void draw() const override {
        std::cout << "Drawing a Rectangle " << width_ << "x" << height_ << std::endl;
    }

private:
    int width_;
    int height_;
};

// === Client / Registry ===
class ShapeCache {
public:
    void loadCache() {
        shapes_["big_circle"] = std::make_unique<Circle>(50);
        shapes_["small_rect"] = std::make_unique<Rectangle>(10, 20);
    }

    std::unique_ptr<Shape> getShape(const std::string& key) const {
        auto it = shapes_.find(key);
        if (it != shapes_.end()) {
            return it->second->clone();
        }
        return nullptr;
    }

private:
    std::unordered_map<std::string, std::unique_ptr<Shape>> shapes_;
};

int main() {
    ShapeCache cache;
    cache.loadCache();

    auto shape1 = cache.getShape("big_circle");
    auto shape2 = cache.getShape("small_rect");

    shape1->draw(); // "Drawing a Circle with radius 50"
    shape2->draw(); // "Drawing a Rectangle 10x20"

    // shape1 and shape2 are independent copies
    auto shape3 = cache.getShape("big_circle");
    shape3->draw(); // "Drawing a Circle with radius 50"

    return 0;
}
```

---

## JavaScript

```javascript
// === Prototype interface (implicit) ===
class Shape {
    clone() {
        throw new Error('Subclass must implement clone()');
    }
    draw() {
        throw new Error('Subclass must implement draw()');
    }
}

// === ConcretePrototype A ===
class Circle extends Shape {
    constructor(radius) {
        super();
        this.radius = radius;
    }

    clone() {
        // Object.create preserves the prototype chain,
        // then copy own properties
        const copy = Object.create(Object.getPrototypeOf(this));
        copy.radius = this.radius;
        return copy;
    }

    draw() {
        console.log(`Drawing a Circle with radius ${this.radius}`);
    }
}

// === ConcretePrototype B ===
class Rectangle extends Shape {
    constructor(width, height) {
        super();
        this.width = width;
        this.height = height;
    }

    clone() {
        const copy = Object.create(Object.getPrototypeOf(this));
        copy.width = this.width;
        copy.height = this.height;
        return copy;
    }

    draw() {
        console.log(`Drawing a Rectangle ${this.width}x${this.height}`);
    }
}

// === Client / Registry ===
class ShapeCache {
    constructor() {
        this.shapes = {};
    }

    loadCache() {
        this.shapes['big_circle'] = new Circle(50);
        this.shapes['small_rect'] = new Rectangle(10, 20);
    }

    getShape(key) {
        const shape = this.shapes[key];
        return shape ? shape.clone() : null;
    }
}

// Usage
function main() {
    const cache = new ShapeCache();
    cache.loadCache();

    const shape1 = cache.getShape('big_circle');
    const shape2 = cache.getShape('small_rect');

    shape1.draw(); // "Drawing a Circle with radius 50"
    shape2.draw(); // "Drawing a Rectangle 10x20"

    // Independent copy
    const shape3 = cache.getShape('big_circle');
    shape3.draw(); // "Drawing a Circle with radius 50"
}

main();
```

---

## TypeScript

```typescript
// === Prototype Interface ===
interface Shape {
    clone(): Shape;
    draw(): void;
}

// === ConcretePrototype A ===
class Circle implements Shape {
    constructor(public radius: number) {}

    clone(): Shape {
        // Object.create for prototype chain + manual property copy
        const copy = Object.create(Object.getPrototypeOf(this)) as Circle;
        copy.radius = this.radius;
        return copy;
    }

    draw(): void {
        console.log(`Drawing a Circle with radius ${this.radius}`);
    }
}

// === ConcretePrototype B ===
class Rectangle implements Shape {
    constructor(public width: number, public height: number) {}

    clone(): Shape {
        const copy = Object.create(Object.getPrototypeOf(this)) as Rectangle;
        copy.width = this.width;
        copy.height = this.height;
        return copy;
    }

    draw(): void {
        console.log(`Drawing a Rectangle ${this.width}x${this.height}`);
    }
}

// === Client / Registry ===
class ShapeCache {
    private shapes: Map<string, Shape> = new Map();

    loadCache(): void {
        this.shapes.set('big_circle', new Circle(50));
        this.shapes.set('small_rect', new Rectangle(10, 20));
    }

    getShape(key: string): Shape | null {
        const shape = this.shapes.get(key);
        return shape ? shape.clone() : null;
    }
}

// Usage
function main(): void {
    const cache = new ShapeCache();
    cache.loadCache();

    const shape1 = cache.getShape('big_circle');
    const shape2 = cache.getShape('small_rect');

    shape1?.draw(); // "Drawing a Circle with radius 50"
    shape2?.draw(); // "Drawing a Rectangle 10x20"

    // Independent copy
    const shape3 = cache.getShape('big_circle');
    shape3?.draw(); // "Drawing a Circle with radius 50"
}

main();
```
