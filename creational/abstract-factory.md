# Abstract Factory

## Analogy

A cross-platform GUI toolkit needs to render buttons, checkboxes, and text fields consistently within the same operating system's look-and-feel. An abstract factory interface declares creation methods for each UI component. Concrete factories (`WinFactory`, `MacFactory`) produce matching product families. The client code remains platform-independent — it only depends on the abstract factory and abstract product interfaces.

## Intent

Lets you produce families of related objects without specifying their concrete classes.

## Structure

| Component | Role |
|-----------|------|
| **AbstractFactory** | Declares creation methods for each product family |
| **ConcreteFactory** | Implements creation methods for a specific family |
| **AbstractProduct** | Interface for a type of product (e.g., Button, Checkbox) |
| **ConcreteProduct** | Implements a product for a specific variant |
| **Client** | Uses factory to get products; works only with abstract types |

The client never instantiates concrete products. It gets a factory, calls factory methods, and receives fully matching product families.

---

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

// === Abstract Products ===
class Button {
public:
    virtual ~Button() = default;
    virtual void paint() const = 0;
};

class Checkbox {
public:
    virtual ~Checkbox() = default;
    virtual void paint() const = 0;
};

// === Concrete Products for Windows ===
class WinButton : public Button {
public:
    void paint() const override {
        std::cout << "Rendered a Windows-style button." << std::endl;
    }
};

class WinCheckbox : public Checkbox {
public:
    void paint() const override {
        std::cout << "Rendered a Windows-style checkbox." << std::endl;
    }
};

// === Concrete Products for Mac ===
class MacButton : public Button {
public:
    void paint() const override {
        std::cout << "Rendered a Mac-style button." << std::endl;
    }
};

class MacCheckbox : public Checkbox {
public:
    void paint() const override {
        std::cout << "Rendered a Mac-style checkbox." << std::endl;
    }
};

// === Abstract Factory ===
class GUIFactory {
public:
    virtual ~GUIFactory() = default;
    virtual std::unique_ptr<Button> createButton() const = 0;
    virtual std::unique_ptr<Checkbox> createCheckbox() const = 0;
};

// === Concrete Factories ===
class WinFactory : public GUIFactory {
public:
    std::unique_ptr<Button> createButton() const override {
        return std::make_unique<WinButton>();
    }
    std::unique_ptr<Checkbox> createCheckbox() const override {
        return std::make_unique<WinCheckbox>();
    }
};

class MacFactory : public GUIFactory {
public:
    std::unique_ptr<Button> createButton() const override {
        return std::make_unique<MacButton>();
    }
    std::unique_ptr<Checkbox> createCheckbox() const override {
        return std::make_unique<MacCheckbox>();
    }
};

// === Client ===
class Application {
public:
    explicit Application(std::unique_ptr<GUIFactory> factory)
        : factory_(std::move(factory)) {}

    void render() const {
        auto button = factory_->createButton();
        auto checkbox = factory_->createCheckbox();
        button->paint();
        checkbox->paint();
    }

private:
    std::unique_ptr<GUIFactory> factory_;
};

int main() {
    Application appWin(std::make_unique<WinFactory>());
    appWin.render();
    // "Rendered a Windows-style button."
    // "Rendered a Windows-style checkbox."

    Application appMac(std::make_unique<MacFactory>());
    appMac.render();
    // "Rendered a Mac-style button."
    // "Rendered a Mac-style checkbox."

    return 0;
}
```

---

## JavaScript

```javascript
// === Abstract Products (implicit interfaces) ===
class Button {
    paint() {
        throw new Error('Subclass must implement paint()');
    }
}

class Checkbox {
    paint() {
        throw new Error('Subclass must implement paint()');
    }
}

// === Concrete Products for Windows ===
class WinButton extends Button {
    paint() {
        console.log('Rendered a Windows-style button.');
    }
}

class WinCheckbox extends Checkbox {
    paint() {
        console.log('Rendered a Windows-style checkbox.');
    }
}

// === Concrete Products for Mac ===
class MacButton extends Button {
    paint() {
        console.log('Rendered a Mac-style button.');
    }
}

class MacCheckbox extends Checkbox {
    paint() {
        console.log('Rendered a Mac-style checkbox.');
    }
}

// === Abstract Factory (implicit interface) ===
class GUIFactory {
    createButton() {
        throw new Error('Subclass must implement createButton()');
    }
    createCheckbox() {
        throw new Error('Subclass must implement createCheckbox()');
    }
}

// === Concrete Factories ===
class WinFactory extends GUIFactory {
    createButton() {
        return new WinButton();
    }
    createCheckbox() {
        return new WinCheckbox();
    }
}

class MacFactory extends GUIFactory {
    createButton() {
        return new MacButton();
    }
    createCheckbox() {
        return new MacCheckbox();
    }
}

// === Client ===
class Application {
    constructor(factory) {
        this.factory = factory;
    }

    render() {
        const button = this.factory.createButton();
        const checkbox = this.factory.createCheckbox();
        button.paint();
        checkbox.paint();
    }
}

// Usage
function main() {
    const appWin = new Application(new WinFactory());
    appWin.render();
    // "Rendered a Windows-style button."
    // "Rendered a Windows-style checkbox."

    const appMac = new Application(new MacFactory());
    appMac.render();
    // "Rendered a Mac-style button."
    // "Rendered a Mac-style checkbox."
}

main();
```

---

## TypeScript

```typescript
// === Abstract Products ===
interface Button {
    paint(): void;
}

interface Checkbox {
    paint(): void;
}

// === Concrete Products for Windows ===
class WinButton implements Button {
    paint(): void {
        console.log('Rendered a Windows-style button.');
    }
}

class WinCheckbox implements Checkbox {
    paint(): void {
        console.log('Rendered a Windows-style checkbox.');
    }
}

// === Concrete Products for Mac ===
class MacButton implements Button {
    paint(): void {
        console.log('Rendered a Mac-style button.');
    }
}

class MacCheckbox implements Checkbox {
    paint(): void {
        console.log('Rendered a Mac-style checkbox.');
    }
}

// === Abstract Factory ===
interface GUIFactory {
    createButton(): Button;
    createCheckbox(): Checkbox;
}

// === Concrete Factories ===
class WinFactory implements GUIFactory {
    createButton(): Button {
        return new WinButton();
    }
    createCheckbox(): Checkbox {
        return new WinCheckbox();
    }
}

class MacFactory implements GUIFactory {
    createButton(): Button {
        return new MacButton();
    }
    createCheckbox(): Checkbox {
        return new MacCheckbox();
    }
}

// === Client ===
class Application {
    private factory: GUIFactory;

    constructor(factory: GUIFactory) {
        this.factory = factory;
    }

    render(): void {
        const button = this.factory.createButton();
        const checkbox = this.factory.createCheckbox();
        button.paint();
        checkbox.paint();
    }
}

// Usage
function main(): void {
    const appWin = new Application(new WinFactory());
    appWin.render();
    // "Rendered a Windows-style button."
    // "Rendered a Windows-style checkbox."

    const appMac = new Application(new MacFactory());
    appMac.render();
    // "Rendered a Mac-style button."
    // "Rendered a Mac-style checkbox."
}

main();
```
