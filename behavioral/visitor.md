# Visitor

## Analogy

A compiler's abstract syntax tree (AST) consists of node types like `VariableDeclaration`, `FunctionCall`, and `BinaryExpression`. Adding a new operation — such as type-checking, code generation, or linting — would require modifying every node class if implemented naively. The Visitor pattern lets you define a new operation (visitor) that can traverse the entire AST and handle each node type via method overloading (`visitVariableDeclaration`, `visitFunctionCall`, etc.), without modifying the node classes.

## Intent

Lets you separate algorithms from the objects they operate on. Add new operations without changing the classes of the elements.

## Structure

- **Visitor**: Declares a visit method for each ConcreteElement type (e.g., `visit(Circle)`, `visit(Rectangle)`).
- **ConcreteVisitor**: Implements each variant of the visitor interface, defining the operation for each element type.
- **Element**: Declares an `accept(Visitor)` method that takes a visitor as argument.
- **ConcreteElement**: Implements `accept()` by calling the visitor's appropriate visit method on itself.

## C++

```cpp
#include <iostream>
#include <memory>
#include <vector>

class Circle;
class Rectangle;

class Visitor {
public:
    virtual ~Visitor() = default;
    virtual void visit(Circle& circle) = 0;
    virtual void visit(Rectangle& rectangle) = 0;
};

class Shape {
public:
    virtual ~Shape() = default;
    virtual void accept(Visitor& visitor) = 0;
};

class Circle : public Shape {
public:
    explicit Circle(double radius) : radius_(radius) {}
    double radius() const { return radius_; }
    void accept(Visitor& visitor) override { visitor.visit(*this); }
private:
    double radius_;
};

class Rectangle : public Shape {
public:
    Rectangle(double width, double height) : width_(width), height_(height) {}
    double width() const { return width_; }
    double height() const { return height_; }
    void accept(Visitor& visitor) override { visitor.visit(*this); }
private:
    double width_;
    double height_;
};

class AreaCalculator : public Visitor {
public:
    void visit(Circle& circle) override {
        std::cout << "Circle area: " << 3.14159 * circle.radius() * circle.radius() << "\n";
    }
    void visit(Rectangle& rectangle) override {
        std::cout << "Rectangle area: " << rectangle.width() * rectangle.height() << "\n";
    }
};

class XMLExporter : public Visitor {
public:
    void visit(Circle& circle) override {
        std::cout << "<circle radius=\"" << circle.radius() << "\"/>\n";
    }
    void visit(Rectangle& rectangle) override {
        std::cout << "<rectangle width=\"" << rectangle.width()
                  << "\" height=\"" << rectangle.height() << "\"/>\n";
    }
};

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(5.0));
    shapes.push_back(std::make_unique<Rectangle>(3.0, 4.0));

    AreaCalculator areaCalc;
    XMLExporter xmlExport;

    std::cout << "=== Area Calculation ===\n";
    for (auto& shape : shapes) {
        shape->accept(areaCalc);
    }

    std::cout << "\n=== XML Export ===\n";
    for (auto& shape : shapes) {
        shape->accept(xmlExport);
    }
}
```

## JavaScript

```js
class Circle {
    constructor(radius) {
        this.radius = radius;
    }

    accept(visitor) {
        visitor.visitCircle(this);
    }
}

class Rectangle {
    constructor(width, height) {
        this.width = width;
        this.height = height;
    }

    accept(visitor) {
        visitor.visitRectangle(this);
    }
}

class AreaCalculator {
    visitCircle(circle) {
        console.log(`Circle area: ${Math.PI * circle.radius * circle.radius}`);
    }

    visitRectangle(rectangle) {
        console.log(`Rectangle area: ${rectangle.width * rectangle.height}`);
    }
}

class DrawVisitor {
    visitCircle(circle) {
        console.log(`Drawing a circle with radius ${circle.radius}`);
    }

    visitRectangle(rectangle) {
        console.log(`Drawing a rectangle ${rectangle.width}x${rectangle.height}`);
    }
}

const shapes = [
    new Circle(5),
    new Rectangle(3, 4),
];

console.log('=== Area Calculation ===');
const areaCalc = new AreaCalculator();
for (const shape of shapes) {
    shape.accept(areaCalc);
}

console.log('\n=== Drawing ===');
const drawer = new DrawVisitor();
for (const shape of shapes) {
    shape.accept(drawer);
}
```

## TypeScript

```ts
interface Visitor {
    visitCircle(circle: Circle): void;
    visitRectangle(rectangle: Rectangle): void;
}

interface Shape {
    accept(visitor: Visitor): void;
}

class Circle implements Shape {
    constructor(public readonly radius: number) {}

    accept(visitor: Visitor): void {
        visitor.visitCircle(this);
    }
}

class Rectangle implements Shape {
    constructor(
        public readonly width: number,
        public readonly height: number
    ) {}

    accept(visitor: Visitor): void {
        visitor.visitRectangle(this);
    }
}

class AreaCalculator implements Visitor {
    visitCircle(circle: Circle): void {
        const area = Math.PI * circle.radius * circle.radius;
        console.log(`Circle area: ${area}`);
    }

    visitRectangle(rectangle: Rectangle): void {
        const area = rectangle.width * rectangle.height;
        console.log(`Rectangle area: ${area}`);
    }
}

class ExportVisitor implements Visitor {
    visitCircle(circle: Circle): void {
        console.log(`<circle radius="${circle.radius}"/>`);
    }

    visitRectangle(rectangle: Rectangle): void {
        console.log(`<rectangle width="${rectangle.width}" height="${rectangle.height}"/>`);
    }
}

const shapes: Shape[] = [
    new Circle(5),
    new Rectangle(3, 4),
];

console.log('=== Area Calculation ===');
const areaCalc = new AreaCalculator();
for (const shape of shapes) {
    shape.accept(areaCalc);
}

console.log('\n=== Export ===');
const exporter = new ExportVisitor();
for (const shape of shapes) {
    shape.accept(exporter);
}
```
