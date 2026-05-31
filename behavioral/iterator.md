# Iterator

## Analogy

A collection such as a binary tree, hash map, or linked list stores elements with vastly different internal structures. The Iterator pattern provides a uniform way to traverse elements without exposing how the collection stores them. The client calls `next()` and `hasNext()` — it doesn't care about linked-list pointers, tree traversal order, or hash bucket logic. Java's `Iterator<T>` and JavaScript's `Symbol.iterator` are standard implementations of this pattern.

## Intent

Lets you traverse elements of a collection without exposing its underlying representation (array, list, tree, etc.).

## Structure

- **Iterator**: Declares traversal operations such as `next()`, `hasNext()`, and optionally `current()` and `reset()`.
- **ConcreteIterator**: Implements the Iterator interface, maintaining the current position in the traversal.
- **IterableCollection**: Declares a factory method `createIterator()` that returns an iterator for the collection.
- **ConcreteCollection**: Implements the factory method to return an appropriate ConcreteIterator.

## C++

```cpp
#include <iostream>
#include <memory>
#include <vector>

template <typename T>
class Iterator {
public:
    virtual ~Iterator() = default;
    virtual bool hasNext() const = 0;
    virtual T next() = 0;
};

template <typename T>
class ArrayIterator : public Iterator<T> {
public:
    ArrayIterator(const std::vector<T>& data) : data_(data), index_(0) {}
    bool hasNext() const override { return index_ < data_.size(); }
    T next() override { return data_[index_++]; }
private:
    const std::vector<T>& data_;
    size_t index_;
};

template <typename T>
class TreeNode {
public:
    T value;
    std::unique_ptr<TreeNode<T>> left;
    std::unique_ptr<TreeNode<T>> right;
    explicit TreeNode(T val) : value(val) {}
};

template <typename T>
class TreeIterator : public Iterator<T> {
public:
    explicit TreeIterator(TreeNode<T>* root) { pushLeft(root); }
    bool hasNext() const override { return !stack_.empty(); }
    T next() override {
        auto* node = stack_.back();
        stack_.pop_back();
        pushLeft(node->right.get());
        return node->value;
    }
private:
    std::vector<TreeNode<T>*> stack_;
    void pushLeft(TreeNode<T>* node) {
        while (node) {
            stack_.push_back(node);
            node = node->left.get();
        }
    }
};

template <typename T>
class IterableCollection {
public:
    virtual ~IterableCollection() = default;
    virtual std::unique_ptr<Iterator<T>> createIterator() const = 0;
};

template <typename T>
class ArrayCollection : public IterableCollection<T> {
public:
    void add(T val) { data_.push_back(val); }
    std::unique_ptr<Iterator<T>> createIterator() const override {
        return std::make_unique<ArrayIterator<T>>(data_);
    }
private:
    std::vector<T> data_;
};

int main() {
    ArrayCollection<int> collection;
    collection.add(10);
    collection.add(20);
    collection.add(30);

    auto it = collection.createIterator();
    while (it->hasNext()) {
        std::cout << it->next() << " ";
    }
}
```

## JavaScript

```js
class RangeIterator {
    constructor(start, end) {
        this.current = start;
        this.end = end;
    }

    [Symbol.iterator]() {
        return this;
    }

    next() {
        if (this.current <= this.end) {
            return { value: this.current++, done: false };
        }
        return { value: undefined, done: true };
    }
}

class BinaryTreeIterator {
    constructor(root) {
        this.stack = [];
        this._pushLeft(root);
    }

    [Symbol.iterator]() {
        return this;
    }

    _pushLeft(node) {
        while (node) {
            this.stack.push(node);
            node = node.left;
        }
    }

    next() {
        if (this.stack.length === 0) {
            return { value: undefined, done: true };
        }
        const node = this.stack.pop();
        this._pushLeft(node.right);
        return { value: node.value, done: false };
    }
}

class TreeNode {
    constructor(value) {
        this.value = value;
        this.left = null;
        this.right = null;
    }
}

// Range iteration
console.log('Range:');
for (const n of new RangeIterator(1, 5)) {
    console.log(n);
}

// Tree iteration
const root = new TreeNode(4);
root.left = new TreeNode(2);
root.right = new TreeNode(6);
root.left.left = new TreeNode(1);
root.left.right = new TreeNode(3);

console.log('Tree inorder:');
for (const n of new BinaryTreeIterator(root)) {
    console.log(n);
}
```

## TypeScript

```ts
interface Iterator<T> {
    hasNext(): boolean;
    next(): T;
}

interface IterableCollection<T> {
    createIterator(): Iterator<T>;
}

class ArrayCollection<T> implements IterableCollection<T> {
    private items: T[] = [];

    add(item: T): void { this.items.push(item); }

    createIterator(): Iterator<T> {
        return new ArrayIterator(this.items);
    }
}

class ArrayIterator<T> implements Iterator<T> {
    private index = 0;
    constructor(private data: T[]) {}
    hasNext(): boolean { return this.index < this.data.length; }
    next(): T { return this.data[this.index++]; }
}

class TreeNode<T> {
    constructor(
        public value: T,
        public left: TreeNode<T> | null = null,
        public right: TreeNode<T> | null = null
    ) {}
}

class TreeIterator<T> implements Iterator<T> {
    private stack: TreeNode<T>[] = [];

    constructor(root: TreeNode<T> | null) {
        this.pushLeft(root);
    }

    private pushLeft(node: TreeNode<T> | null): void {
        while (node) {
            this.stack.push(node);
            node = node.left;
        }
    }

    hasNext(): boolean { return this.stack.length > 0; }

    next(): T {
        const node = this.stack.pop()!;
        this.pushLeft(node.right);
        return node.value;
    }
}

const collection = new ArrayCollection<number>();
collection.add(10);
collection.add(20);
collection.add(30);

const it = collection.createIterator();
while (it.hasNext()) {
    console.log(it.next());
}

const tree = new TreeNode(4,
    new TreeNode(2, new TreeNode(1), new TreeNode(3)),
    new TreeNode(6)
);

const treeIt = new TreeIterator(tree);
while (treeIt.hasNext()) {
    console.log(treeIt.next());
}
```
