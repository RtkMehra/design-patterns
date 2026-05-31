# Mediator

## Analogy

In an airport, planes don't communicate directly with each other about landing order — that would be chaotic and dangerous. Instead, all communication goes through the air traffic controller (the mediator). The controller coordinates landings, takeoffs, and gate assignments, reducing coupling between planes. Similarly, in a UI dialog, components like buttons, text fields, and dropdowns communicate through a mediator instead of referencing each other directly.

## Intent

Reduces chaotic dependencies between objects by restricting direct communications and forcing them to collaborate only via a mediator object.

## Structure

- **Mediator**: Declares the communication interface used by components.
- **ConcreteMediator**: Coordinates communication between colleague objects. Knows and maintains references to all colleagues.
- **Colleague**: Each colleague communicates with other colleagues only through the mediator, never directly.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

class User;

class ChatRoomMediator {
public:
    virtual ~ChatRoomMediator() = default;
    virtual void sendMessage(const std::string& message, User* sender) = 0;
};

class User {
public:
    User(const std::string& name, std::shared_ptr<ChatRoomMediator> mediator)
        : name_(name), mediator_(std::move(mediator)) {}

    void send(const std::string& message) {
        std::cout << "[" << name_ << " sends]: " << message << "\n";
        mediator_->sendMessage(message, this);
    }

    void receive(const std::string& message, const std::string& from) {
        std::cout << "[" << name_ << " receives from " << from << "]: " << message << "\n";
    }

    const std::string& getName() const { return name_; }

private:
    std::string name_;
    std::shared_ptr<ChatRoomMediator> mediator_;
};

class ChatRoom : public ChatRoomMediator {
public:
    void addUser(std::shared_ptr<User> user) {
        users_.push_back(std::move(user));
    }

    void sendMessage(const std::string& message, User* sender) override {
        for (const auto& user : users_) {
            if (user.get() != sender) {
                user->receive(message, sender->getName());
            }
        }
    }

private:
    std::vector<std::shared_ptr<User>> users_;
};

int main() {
    auto chatRoom = std::make_shared<ChatRoom>();

    auto alice = std::make_shared<User>("Alice", chatRoom);
    auto bob   = std::make_shared<User>("Bob", chatRoom);
    auto charlie = std::make_shared<User>("Charlie", chatRoom);

    chatRoom->addUser(alice);
    chatRoom->addUser(bob);
    chatRoom->addUser(charlie);

    alice->send("Hello everyone!");
    bob->send("Hey Alice!");
}
```

## JavaScript

```js
class ChatRoom {
    constructor() {
        this.users = [];
    }

    addUser(user) {
        this.users.push(user);
        user.mediator = this;
    }

    sendMessage(message, sender) {
        for (const user of this.users) {
            if (user !== sender) {
                user.receive(message, sender.name);
            }
        }
    }
}

class User {
    constructor(name) {
        this.name = name;
        this.mediator = null;
    }

    send(message) {
        console.log(`[${this.name} sends]: ${message}`);
        this.mediator.sendMessage(message, this);
    }

    receive(message, from) {
        console.log(`[${this.name} receives from ${from}]: ${message}`);
    }
}

const chatRoom = new ChatRoom();

const alice   = new User('Alice');
const bob     = new User('Bob');
const charlie = new User('Charlie');

chatRoom.addUser(alice);
chatRoom.addUser(bob);
chatRoom.addUser(charlie);

alice.send('Hello everyone!');
bob.send('Hey Alice!');
charlie.send('Hi Bob!');
```

## TypeScript

```ts
interface Mediator {
    sendMessage(message: string, sender: Colleague): void;
}

abstract class Colleague {
    protected mediator: Mediator | null = null;

    constructor(public readonly name: string) {}

    setMediator(mediator: Mediator): void {
        this.mediator = mediator;
    }

    abstract send(message: string): void;
    abstract receive(message: string, from: string): void;
}

class ChatRoomMediator implements Mediator {
    private colleagues: Colleague[] = [];

    addColleague(colleague: Colleague): void {
        this.colleagues.push(colleague);
        colleague.setMediator(this);
    }

    sendMessage(message: string, sender: Colleague): void {
        for (const colleague of this.colleagues) {
            if (colleague !== sender) {
                colleague.receive(message, sender.name);
            }
        }
    }
}

class User extends Colleague {
    send(message: string): void {
        console.log(`[${this.name} sends]: ${message}`);
        this.mediator?.sendMessage(message, this);
    }

    receive(message: string, from: string): void {
        console.log(`[${this.name} receives from ${from}]: ${message}`);
    }
}

const chatRoom = new ChatRoomMediator();

const alice   = new User('Alice');
const bob     = new User('Bob');
const charlie = new User('Charlie');

chatRoom.addColleague(alice);
chatRoom.addColleague(bob);
chatRoom.addColleague(charlie);

alice.send('Hello everyone!');
bob.send('Hey Alice!');
charlie.send('Hi Bob!');
```
