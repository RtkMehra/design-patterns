# Singleton

## Analogy

An application requires exactly one shared resource manager — a thread-pool, a logger, or a database connection pool — with a well-known access point. The Singleton pattern enforces this by making the constructor private and providing a static `getInstance()` method that returns the cached instance. All callers receive the same object, eliminating the need to pass the resource manager through every constructor.

## Intent

Ensures a class has only one instance and provides a global access point to it.

## Structure

| Component | Role |
|-----------|------|
| **Singleton** | Class with a private constructor, static field holding the single instance, and a static `getInstance()` method |

The constructor is hidden from the outside world. All requests go through `getInstance()`, which either creates the instance the first time or returns the existing one. The class also prevents cloning and deserialization from creating duplicates.

---

## C++

```cpp
#include <iostream>
#include <mutex>
#include <string>

class Database {
public:
    // Delete copy and assignment operators
    Database(const Database&) = delete;
    Database& operator=(const Database&) = delete;

    static Database& getInstance() {
        std::call_once(initFlag_, []() {
            instance_.reset(new Database());
        });
        return *instance_;
    }

    void query(const std::string& sql) {
        std::cout << "Executing query: " << sql << std::endl;
    }

private:
    Database() {
        std::cout << "Database instance created." << std::endl;
    }

    ~Database() = default;

    static std::unique_ptr<Database> instance_;
    static std::once_flag initFlag_;
};

// Static member definitions
std::unique_ptr<Database> Database::instance_;
std::once_flag Database::initFlag_;

int main() {
    // Access the singleton
    Database& db1 = Database::getInstance();
    Database& db2 = Database::getInstance();

    db1.query("SELECT * FROM users");

    std::cout << "Same instance? " << (&db1 == &db2 ? "Yes" : "No") << std::endl;
    // "Database instance created." (only once)
    // "Executing query: SELECT * FROM users"
    // "Same instance? Yes"

    return 0;
}
```

---

## JavaScript

```javascript
class Database {
    constructor() {
        // Guard against direct instantiation
        if (Database.instance) {
            throw new Error('Use Database.getInstance() to get the singleton instance.');
        }
        this.connected = false;
    }

    static getInstance() {
        if (!Database.instance) {
            Database.instance = new Database();
            Database.instance.connected = true;
            console.log('Database instance created.');
        }
        return Database.instance;
    }

    query(sql) {
        if (!this.connected) {
            throw new Error('Not connected.');
        }
        console.log(`Executing query: ${sql}`);
    }
}

// Prevent reassignment of the instance property
Object.freeze(Database);

// Usage
function main() {
    const db1 = Database.getInstance();
    const db2 = Database.getInstance();

    db1.query('SELECT * FROM users');
    // "Database instance created." (only once)
    // "Executing query: SELECT * FROM users"

    console.log(`Same instance? ${db1 === db2 ? 'Yes' : 'No'}`);
    // "Same instance? Yes"

    // This would throw:
    // const db3 = new Database();
}

main();
```

---

## TypeScript

```typescript
class Database {
    private static instance: Database | null = null;
    private connected: boolean = false;

    private constructor() {
        this.connected = true;
        console.log('Database instance created.');
    }

    static getInstance(): Database {
        if (!Database.instance) {
            Database.instance = new Database();
        }
        return Database.instance;
    }

    query(sql: string): void {
        if (!this.connected) {
            throw new Error('Not connected.');
        }
        console.log(`Executing query: ${sql}`);
    }
}

// Usage
function main(): void {
    const db1 = Database.getInstance();
    const db2 = Database.getInstance();

    db1.query('SELECT * FROM users');
    // "Database instance created." (only once)
    // "Executing query: SELECT * FROM users"

    console.log(`Same instance? ${db1 === db2 ? 'Yes' : 'No'}`);
    // "Same instance? Yes"

    // This would cause a compile error:
    // const db3 = new Database();
    // Error: Constructor of class 'Database' is private
}

main();
```
