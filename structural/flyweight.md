# Flyweight

## Analogy

A text editor renders a document containing thousands of characters. If each character object stored its font, size, color, and glyph shape individually, memory consumption would be prohibitive. The Flyweight pattern separates intrinsic state (shared: the glyph shape 'A') from extrinsic state (context-dependent: position, size). A single 'A' glyph object is stored in a flyweight pool and referenced by every 'A' in the document. The per-character cost drops to the extrinsic data only.

## Intent

Lets you fit more objects into available RAM by sharing common parts of state between multiple objects.

## Structure

- **Flyweight** — Contains the intrinsic (shared) state that can be reused across many objects.
- **Context** — Contains the extrinsic (unique) state that varies per object.
- **FlyweightFactory** — Manages a pool of flyweights. Returns existing flyweight if found, or creates a new one.
- **Client** — Computes or stores the extrinsic state and passes it to the flyweight methods.

## C++

```cpp
#include <iostream>
#include <unordered_map>
#include <memory>
#include <string>

// Flyweight — shared intrinsic state
class TreeType {
public:
    std::string name;
    std::string color;
    std::string texture;

    TreeType(std::string n, std::string c, std::string t)
        : name(n), color(c), texture(t) {}

    void display(int x, int y) {
        std::cout << name << " tree at (" << x << ", " << y
                  << "), color: " << color << ", texture: " << texture << "\n";
    }
};

// Flyweight Factory
class TreeFactory {
    std::unordered_map<std::string, std::shared_ptr<TreeType>> treeTypes;

    std::string key(std::string name, std::string color, std::string texture) {
        return name + "|" + color + "|" + texture;
    }

public:
    std::shared_ptr<TreeType> getTreeType(
        std::string name, std::string color, std::string texture) {

        auto k = key(name, color, texture);
        if (treeTypes.find(k) == treeTypes.end()) {
            treeTypes[k] = std::make_shared<TreeType>(name, color, texture);
            std::cout << "Created new TreeType: " << k << "\n";
        }
        return treeTypes[k];
    }
};

// Context object — extrinsic state
class Tree {
    int x, y;
    std::shared_ptr<TreeType> type;
public:
    Tree(int x, int y, std::shared_ptr<TreeType> type)
        : x(x), y(y), type(type) {}
    void display() { type->display(x, y); }
};

int main() {
    TreeFactory factory;
    std::vector<Tree> forest;

    // Create 10,000 oak trees at different positions — only 1 TreeType created
    for (int i = 0; i < 10000; i++) {
        auto type = factory.getTreeType("Oak", "Green", "OakTexture");
        forest.emplace_back(i, i * 2, type);
    }

    // Create 5,000 birch trees — only 1 more TreeType created
    for (int i = 0; i < 5000; i++) {
        auto type = factory.getTreeType("Birch", "White", "BirchTexture");
        forest.emplace_back(i * 3, i, type);
    }

    std::cout << "Total trees: " << forest.size() << "\n";
    forest[0].display();
    forest[10000].display();
    return 0;
}
```

## JavaScript

```javascript
class TreeType {
    constructor(name, color, texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }
    display(x, y) {
        console.log(`${this.name} tree at (${x}, ${y})`);
    }
}

class TreeFactory {
    constructor() {
        this.treeTypes = {};
    }
    getTreeType(name, color, texture) {
        const key = `${name}|${color}|${texture}`;
        if (!this.treeTypes[key]) {
            this.treeTypes[key] = new TreeType(name, color, texture);
            console.log(`Created new TreeType: ${key}`);
        }
        return this.treeTypes[key];
    }
}

class Tree {
    constructor(x, y, type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }
    display() { this.type.display(this.x, this.y); }
}

const factory = new TreeFactory();
const forest = [];

for (let i = 0; i < 10000; i++) {
    forest.push(new Tree(i, i * 2, factory.getTreeType('Oak', 'Green', 'OakTexture')));
}
for (let i = 0; i < 5000; i++) {
    forest.push(new Tree(i * 3, i, factory.getTreeType('Birch', 'White', 'BirchTexture')));
}

console.log(`Total trees: ${forest.length}`);
forest[0].display();
forest[10000].display();
```

## TypeScript

```typescript
class TreeType {
    constructor(
        public name: string,
        public color: string,
        public texture: string
    ) {}
    display(x: number, y: number): void {
        console.log(`${this.name} tree at (${x}, ${y})`);
    }
}

class TreeFactory {
    private treeTypes: Map<string, TreeType> = new Map();

    getTreeType(name: string, color: string, texture: string): TreeType {
        const key = `${name}|${color}|${texture}`;
        if (!this.treeTypes.has(key)) {
            this.treeTypes.set(key, new TreeType(name, color, texture));
            console.log(`Created new TreeType: ${key}`);
        }
        return this.treeTypes.get(key)!;
    }
}

class Tree {
    constructor(
        private x: number,
        private y: number,
        private type: TreeType
    ) {}
    display(): void { this.type.display(this.x, this.y); }
}

const factory = new TreeFactory();
const forest: Tree[] = [];

for (let i = 0; i < 10000; i++) {
    forest.push(new Tree(i, i * 2, factory.getTreeType('Oak', 'Green', 'OakTexture')));
}
for (let i = 0; i < 5000; i++) {
    forest.push(new Tree(i * 3, i, factory.getTreeType('Birch', 'White', 'BirchTexture')));
}

console.log(`Total trees: ${forest.length}`);
forest[0].display();
forest[10000].display();
```
