# Template Method

## Analogy

A data export pipeline must support exporting reports to CSV, JSON, and PDF. The overall algorithm is the same: query data → format → write to file. Only the formatting step varies by format. The Template Method pattern defines the skeleton (`export()`) in a base class, calling abstract methods like `formatData()` that subclasses implement. `CSVExporter` and `JSONExporter` override only the formatting step — the querying and file-writing logic is reused.

## Intent

Defines the skeleton of an algorithm in a method, deferring some steps to subclasses. Lets subclasses redefine certain steps without changing the algorithm structure.

## Structure

- **AbstractClass**: Defines the template method that outlines the algorithm. Declares abstract primitive operations that subclasses must implement.
- **ConcreteClass**: Implements the primitive operations to carry out subclass-specific steps of the algorithm.

## C++

```cpp
#include <iostream>
#include <string>

class HotDrink {
public:
    virtual ~HotDrink() = default;

    void prepare() {
        boilWater();
        pourInCup();
        brew();
        if (wantsCondiments()) {
            addCondiments();
        }
        stir();
    }

protected:
    virtual void brew() = 0;
    virtual void addCondiments() = 0;
    virtual bool wantsCondiments() const { return true; }

private:
    void boilWater() const { std::cout << "Boiling water\n"; }
    void pourInCup() const { std::cout << "Pouring into cup\n"; }
    void stir()      const { std::cout << "Stirring\n"; }
};

class Tea : public HotDrink {
protected:
    void brew() override { std::cout << "Steeping the tea bag\n"; }
    void addCondiments() override { std::cout << "Adding lemon\n"; }
};

class Coffee : public HotDrink {
protected:
    void brew() override { std::cout << "Dripping coffee through filter\n"; }
    void addCondiments() override { std::cout << "Adding sugar and milk\n"; }
    bool wantsCondiments() const override { return true; }
};

class PlainBlackTea : public Tea {
protected:
    bool wantsCondiments() const override { return false; }
};

int main() {
    Tea tea;
    Coffee coffee;
    PlainBlackTea blackTea;

    std::cout << "=== Making Tea ===\n";
    tea.prepare();

    std::cout << "\n=== Making Coffee ===\n";
    coffee.prepare();

    std::cout << "\n=== Making Plain Black Tea ===\n";
    blackTea.prepare();
}
```

## JavaScript

```js
class HotDrink {
    prepare() {
        this.boilWater();
        this.pourInCup();
        this.brew();
        if (this.wantsCondiments()) {
            this.addCondiments();
        }
        this.stir();
    }

    boilWater() { console.log('Boiling water'); }
    pourInCup() { console.log('Pouring into cup'); }
    stir()      { console.log('Stirring'); }

    brew()             { throw new Error('Must implement brew()'); }
    addCondiments()    { throw new Error('Must implement addCondiments()'); }
    wantsCondiments()  { return true; }
}

class Tea extends HotDrink {
    brew() { console.log('Steeping the tea bag'); }
    addCondiments() { console.log('Adding lemon'); }
}

class Coffee extends HotDrink {
    brew() { console.log('Dripping coffee through filter'); }
    addCondiments() { console.log('Adding sugar and milk'); }
}

class PlainBlackTea extends HotDrink {
    brew() { console.log('Steeping the tea bag'); }
    addCondiments() { console.log('Adding lemon'); }
    wantsCondiments() { return false; }
}

console.log('=== Making Tea ===');
new Tea().prepare();

console.log('\n=== Making Coffee ===');
new Coffee().prepare();

console.log('\n=== Making Plain Black Tea ===');
new PlainBlackTea().prepare();
```

## TypeScript

```ts
abstract class HotDrink {
    prepare(): void {
        this.boilWater();
        this.pourInCup();
        this.brew();
        if (this.wantsCondiments()) {
            this.addCondiments();
        }
        this.stir();
    }

    protected abstract brew(): void;
    protected abstract addCondiments(): void;

    protected wantsCondiments(): boolean {
        return true;
    }

    private boilWater(): void { console.log('Boiling water'); }
    private pourInCup(): void { console.log('Pouring into cup'); }
    private stir(): void      { console.log('Stirring'); }
}

class Tea extends HotDrink {
    protected brew(): void { console.log('Steeping the tea bag'); }
    protected addCondiments(): void { console.log('Adding lemon'); }
}

class Coffee extends HotDrink {
    protected brew(): void { console.log('Dripping coffee through filter'); }
    protected addCondiments(): void { console.log('Adding sugar and milk'); }
}

class PlainBlackTea extends HotDrink {
    protected brew(): void { console.log('Steeping the tea bag'); }
    protected addCondiments(): void { console.log('Adding lemon'); }
    protected wantsCondiments(): boolean { return false; }
}

console.log('=== Making Tea ===');
new Tea().prepare();

console.log('\n=== Making Coffee ===');
new Coffee().prepare();

console.log('\n=== Making Plain Black Tea ===');
new PlainBlackTea().prepare();
```
