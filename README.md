# Design Patterns

> From [Refactoring.Guru](https://refactoring.guru) — design patterns explained with real-world analogies and code in C++, JavaScript & TypeScript.

## What's a Design Pattern?

A **design pattern** is a general, reusable solution to a commonly occurring problem in software design. It's not a finished piece of code — it's a template for how to solve a problem that can be adapted to different situations. Patterns formalize best practices so developers can communicate solutions using a shared vocabulary.

Instead of re-inventing architectures for every project, you recognize the problem, recall the applicable pattern, and apply its proven structure.

---

## Creational Patterns

*How to make objects without making a mess.*

| Pattern | What It Does | Real-World Analogy |
|---------|-------------|-------------------|
| [Factory Method](creational/factory-method.md) | Defines an interface for creating objects, letting subclasses decide which class to instantiate | A logistics company that dispatches either trucks or ships depending on the route — the caller doesn't control the vehicle type |
| [Abstract Factory](creational/abstract-factory.md) | Produces families of related objects without specifying their concrete classes | A furniture catalog organized by style: choosing "Modern" gives you a matching chair, sofa, and table — no mixing across styles |
| [Builder](creational/builder.md) | Constructs complex objects step by step, allowing different representations from the same construction process | A sandwich assembly line: bread, protein, toppings, sauce — the steps are fixed, but each builder produces a different sandwich |
| [Prototype](creational/prototype.md) | Creates new objects by copying an existing object (the prototype) | A document template system: you duplicate a master document and fill in the fields rather than building from scratch each time |
| [Singleton](creational/singleton.md) | Ensures a class has only one instance with a global access point | A database connection pool shared across the entire application — every module talks to the same pool manager |

## Structural Patterns

*How to put objects together into bigger structures.*

| Pattern | What It Does | Real-World Analogy |
|---------|-------------|-------------------|
| [Adapter](structural/adapter.md) | Allows objects with incompatible interfaces to collaborate | A power plug adapter — a US plug won't fit a European socket, but the adapter bridges the mismatch without modifying either end |
| [Bridge](structural/bridge.md) | Decouples an abstraction from its implementation so both can evolve independently | A universal remote control that works with any TV brand — change the remote or the TV without affecting the other |
| [Composite](structural/composite.md) | Composes objects into tree structures and lets clients treat individuals and compositions uniformly | A file system where both a single file and a directory full of nested subdirectories support the same `size()` operation |
| [Decorator](structural/decorator.md) | Attaches new responsibilities to objects dynamically by wrapping them | Adding optional features to a coffee order — milk, sugar, whipped cream — without changing the coffee class itself |
| [Facade](structural/facade.md) | Provides a simplified interface to a complex subsystem | A single "compile" button in an IDE that invokes the lexer, parser, optimizer, and code generator behind the scenes |
| [Flyweight](structural/flyweight.md) | Reduces memory usage by sharing common state across many objects | A text editor reusing glyph objects — the letter 'A' shape is stored once and referenced by every 'A' in the document |
| [Proxy](structural/proxy.md) | Provides a surrogate or placeholder to control access to another object | A lazy-loading image proxy — a placeholder is shown immediately while the full-resolution image loads in the background |

## Behavioral Patterns

*How objects communicate and cooperate.*

| Pattern | What It Does | Real-World Analogy |
|---------|-------------|-------------------|
| [Chain of Responsibility](behavioral/chain-of-responsibility.md) | Passes a request along a chain of handlers until one handles it | A customer support ticket that escalates from Level 1 to Level 2 to management until someone can resolve it |
| [Command](behavioral/command.md) | Encapsulates a request as an object, allowing parameterization, queuing, and undo | An order at a restaurant: the waiter writes a ticket (command) that decouples the customer request from the kitchen's execution |
| [Iterator](behavioral/iterator.md) | Provides a way to access elements of a collection sequentially without exposing its underlying structure | A playlist player with `next()` and `previous()` — you traverse songs regardless of whether they're stored in an array, linked list, or database |
| [Mediator](behavioral/mediator.md) | Centralizes complex communication between objects to reduce coupling | An air traffic controller — planes don't talk to each other directly; the controller coordinates all landings and takeoffs |
| [Memento](behavioral/memento.md) | Captures and externalizes an object's internal state so it can be restored later | A text editor's undo system — it stores snapshots of the document state that can be restored at any point |
| [Observer](behavioral/observer.md) | Defines a one-to-many dependency so that when one object changes state, all dependents are notified | A publish-subscribe system: YouTube notifies all subscribers when a new video is uploaded — the creator never calls each subscriber individually |
| [State](behavioral/state.md) | Allows an object to alter its behavior when its internal state changes | A network connection: a `Connection` object behaves differently in `Connecting`, `Connected`, and `Disconnected` states without conditional branches |
| [Strategy](behavioral/strategy.md) | Defines a family of interchangeable algorithms and makes them swappable at runtime | A payment processor that supports credit card, PayPal, and cryptocurrency — the checkout flow stays the same, the payment method is pluggable |
| [Template Method](behavioral/template-method.md) | Defines the skeleton of an algorithm, letting subclasses fill in specific steps | A data migration pipeline: `extract → transform → load` is fixed, but each database type implements the steps differently |
| [Visitor](behavioral/visitor.md) | Lets you define new operations on a set of objects without changing the objects themselves | A code linter that walks every node of an AST — add a new lint rule without modifying any of the AST node classes |

---

## Structure

```
creational/     — 5 patterns
structural/     — 7 patterns
behavioral/     — 10 patterns
```

Each pattern file has:
- **Intent** — the problem it solves
- **Analogy** — a real-world comparison to ground the concept
- **Structure** — the classes and relationships involved
- **C++ example** — modern C++ (C++17)
- **JavaScript example** — ES6+ class syntax
- **TypeScript example** — typed with interfaces

---

All content based on [Refactoring.Guru](https://refactoring.guru) by Alexander Shvets.
