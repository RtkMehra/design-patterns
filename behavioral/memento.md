# Memento

## Analogy

A text editor's undo system must be able to restore the document to any previous state without exposing the editor's internal data structures. The Memento pattern captures a snapshot of the editor's state in a separate `EditorState` object. The editor produces and consumes mementos, while a `History` class stores them. Importantly, the `History` class cannot inspect the memento's contents — it only stores and retrieves opaque snapshots.

## Intent

Lets you save and restore the previous state of an object without revealing the details of its implementation.

## Structure

- **Originator**: Creates a memento containing a snapshot of its current state and uses the memento to restore its state later.
- **Memento**: An immutable object that stores the internal state of the Originator. Its interface is narrow: the Originator can access full state, but other objects can only see metadata.
- **Caretaker**: Responsible for keeping track of mementos. It never operates on or examines the contents of a memento.

## C++

```cpp
#include <iostream>
#include <memory>
#include <stack>
#include <string>

class EditorMemento {
public:
    EditorMemento(const std::string& content) : content_(content) {}
    std::string getContent() const { return content_; }
private:
    std::string content_;
};

class Editor {
public:
    void write(const std::string& text) { content_ += text; }
    std::string getContent() const { return content_; }

    EditorMemento save() const {
        return EditorMemento(content_);
    }

    void restore(const EditorMemento& memento) {
        content_ = memento.getContent();
    }

private:
    std::string content_;
};

class History {
public:
    void push(const EditorMemento& memento) {
        history_.push(memento);
    }

    EditorMemento pop() {
        auto memento = history_.top();
        history_.pop();
        return memento;
    }

    bool empty() const { return history_.empty(); }

private:
    std::stack<EditorMemento> history_;
};

int main() {
    Editor editor;
    History history;

    editor.write("Hello, ");
    history.push(editor.save());

    editor.write("World!");
    history.push(editor.save());

    editor.write(" This is extra.");

    std::cout << "Current: " << editor.getContent() << "\n";

    editor.restore(history.pop());
    std::cout << "After undo: " << editor.getContent() << "\n";

    editor.restore(history.pop());
    std::cout << "After second undo: " << editor.getContent() << "\n";
}
```

## JavaScript

```js
class EditorMemento {
    constructor(content) {
        this.content = content;
    }

    getContent() {
        return this.content;
    }
}

class TextEditor {
    constructor() {
        this.content = '';
    }

    write(text) {
        this.content += text;
    }

    getContent() {
        return this.content;
    }

    save() {
        return new EditorMemento(this.content);
    }

    restore(memento) {
        this.content = memento.getContent();
    }
}

class History {
    constructor() {
        this.states = [];
    }

    push(memento) {
        this.states.push(memento);
    }

    pop() {
        return this.states.pop();
    }
}

const editor = new TextEditor();
const history = new History();

editor.write('Hello, ');
history.push(editor.save());

editor.write('World!');
history.push(editor.save());

editor.write(' This is extra.');

console.log('Current:', editor.getContent());

editor.restore(history.pop());
console.log('After undo:', editor.getContent());

editor.restore(history.pop());
console.log('After second undo:', editor.getContent());
```

## TypeScript

```ts
class EditorMemento {
    private constructor(private readonly content: string) {}

    static create(content: string): EditorMemento {
        return new EditorMemento(content);
    }

    getContent(): string {
        return this.content;
    }
}

class TextEditor {
    private content = '';

    write(text: string): void {
        this.content += text;
    }

    getContent(): string {
        return this.content;
    }

    save(): EditorMemento {
        return EditorMemento.create(this.content);
    }

    restore(memento: EditorMemento): void {
        this.content = memento.getContent();
    }
}

class History {
    private mementos: EditorMemento[] = [];

    push(memento: EditorMemento): void {
        this.mementos.push(memento);
    }

    pop(): EditorMemento | undefined {
        return this.mementos.pop();
    }

    get length(): number {
        return this.mementos.length;
    }
}

const editor = new TextEditor();
const history = new History();

editor.write('Hello, ');
history.push(editor.save());

editor.write('World!');
history.push(editor.save());

editor.write(' This is extra.');

console.log('Current:', editor.getContent());

const memento1 = history.pop();
if (memento1) {
    editor.restore(memento1);
    console.log('After undo:', editor.getContent());
}

const memento2 = history.pop();
if (memento2) {
    editor.restore(memento2);
    console.log('After second undo:', editor.getContent());
}
```
