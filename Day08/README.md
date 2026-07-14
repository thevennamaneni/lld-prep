# Day 8 - Creational Patterns: Singleton & Factory Method

## Topic
**Creational patterns** deal with object creation. Today: **Singleton** (one instance) and **Factory Method** (create via interface, not concrete type).

---

## Why It Matters
- Singleton appears in nearly every LLD problem (managers, configurations, connection pools).
- Factory Method is the foundation of "code to abstractions" — it decouples creation from usage.
- Interviewers love asking: "How would you ensure only one instance exists?" and "How do you create objects without knowing the concrete type?"

---

## 1. Singleton Pattern

**Definition:** Ensure a class has **only one instance** and provide a global access point to it.

### When to Use
- Configuration manager (one config for the whole app).
- Connection pool (shared across handlers).
- Logger (one logger instance).
- Cache / in-memory store.

### When NOT to Use
- When you genuinely need multiple instances.
- When it introduces hidden global state (makes testing hard). Prefer DI for testability.

### Go Implementation with `sync.Once`
Go's `sync.Once` guarantees a function executes exactly once, even with concurrent calls. This is the **idiomatic Go singleton**.

```go
package config

import "sync"

type Config struct {
    DatabaseURL string
    Port        int
    Environment string
}

var (
    instance *Config
    once     sync.Once
)

// GetInstance returns the singleton Config.
// Thread-safe: sync.Once ensures initialization happens exactly once.
func GetInstance() *Config {
    once.Do(func() {
        instance = &Config{
            DatabaseURL: "postgres://localhost:5432/mydb",
            Port:        8080,
            Environment: "production",
        }
    })
    return instance
}
```

**Key points:**
- `once.Do(func() { ... })` runs the function only once, even if called from 100 goroutines simultaneously.
- The `instance` is created lazily (on first call), not at package init.
- This is thread-safe without explicit locking.

### Eager Initialization (simpler, for always-needed singletons)
```go
var instance = &Config{DatabaseURL: "...", Port: 8080}

func GetInstance() *Config {
    return instance
}
```
This is simpler but the singleton is created at package load time (even if never used). Use `sync.Once` for lazy initialization.

### Why Not Just a Global Variable?
```go
var Config = &Config{...}  // global
```
This works but:
- No lazy initialization.
- No protection against reassignment (`Config = nil` can be called).
- Can't add logic to initialization.
`sync.Once` is the robust pattern.

---

## 2. Factory Method Pattern

**Definition:** Define an interface for creating objects, but let the implementation decide which concrete type to instantiate. The factory method lets a class defer instantiation to subclasses (or in Go: to different factory implementations).

### The Problem It Solves
Without a factory, client code must know concrete types:
```go
// BAD: client knows about concrete types
func getTransport(kind string) {
    var t Transport
    if kind == "car" {
        t = &Car{brand: "Toyota"}     // client knows Car
    } else if kind == "bike" {
        t = &Bike{brand: "Honda"}     // client knows Bike
    }
    t.Deliver()
}
```
Adding a new transport type requires changing this `if` chain. Violates OCP.

### The Factory Method Solution
```go
// Product interface (the abstraction)
type Transport interface {
    Deliver() string
}

// Concrete products
type Car struct{ brand string }
func (c *Car) Deliver() string { return "Delivering by car: " + c.brand }

type Bike struct{ brand string }
func (b *Bike) Deliver() string { return "Delivering by bike: " + b.brand }

type Truck struct{ capacity int }
func (t *Truck) Deliver() string { return "Delivering by truck, capacity: " + strconv.Itoa(t.capacity) }

// Factory: creates Transport without exposing concrete types
type TransportFactory interface {
    Create() Transport
}

type CarFactory struct{ brand string }
func (f *CarFactory) Create() Transport {
    return &Car{brand: f.brand}
}

type BikeFactory struct{ brand string }
func (f *BikeFactory) Create() Transport {
    return &Bike{brand: f.brand}
}

// Client: depends on factory interface, not concrete types
func DeliverPackage(factory TransportFactory) {
    transport := factory.Create()  // doesn't know if it's Car or Bike
    fmt.Println(transport.Deliver())
}
```

### Simpler Factory (Static Factory / Factory Function)
When the "factory" doesn't need to be polymorphic, a simple function suffices:

```go
func NewTransport(kind string) (Transport, error) {
    switch kind {
    case "car":
        return &Car{brand: "default"}, nil
    case "bike":
        return &Bike{brand: "default"}, nil
    case "truck":
        return &Truck{capacity: 1000}, nil
    default:
        return nil, fmt.Errorf("unknown transport: %s", kind)
    }
}
```

**When to use Factory Method (interface) vs. simple factory (function)?**
- Simple factory: when there's one creation logic. Fine for most cases.
- Factory Method: when different factories have different creation logic (e.g., `USACarFactory` vs `EuropeCarFactory` with different regulations).

---

## Exercise: Design a Database Connection Manager

**Requirements:**
1. A `ConnectionManager` singleton that manages a pool of DB connections.
2. A `Database` interface with `Query(sql string) (string, error)` and `Close()`.
3. Two implementations: `PostgresDB` and `MySQLDB`.
4. A factory function `NewDatabase(dbType, connStr string) (Database, error)` that creates the right type.
5. The `ConnectionManager` uses the factory to create connections and stores them in a pool.
6. Thread-safe (the singleton must be).

<details>
<summary>Reference Solution</summary>

```go
package db

import (
    "fmt"
    "sync"
)

// === Product (abstraction) ===
type Database interface {
    Query(sql string) (string, error)
    Close() error
}

// === Concrete products ===
type PostgresDB struct {
    connStr string
}

func NewPostgresDB(connStr string) *PostgresDB {
    return &PostgresDB{connStr: connStr}
}

func (p *PostgresDB) Query(sql string) (string, error) {
    return fmt.Sprintf("[Postgres] Query: %s", sql), nil
}

func (p *PostgresDB) Close() error {
    fmt.Println("[Postgres] Connection closed")
    return nil
}

type MySQLDB struct {
    connStr string
}

func NewMySQLDB(connStr string) *MySQLDB {
    return &MySQLDB{connStr: connStr}
}

func (m *MySQLDB) Query(sql string) (string, error) {
    return fmt.Sprintf("[MySQL] Query: %s", sql), nil
}

func (m *MySQLDB) Close() error {
    fmt.Println("[MySQL] Connection closed")
    return nil
}

// === Factory function ===
func NewDatabase(dbType, connStr string) (Database, error) {
    switch dbType {
    case "postgres":
        return NewPostgresDB(connStr), nil
    case "mysql":
        return NewMySQLDB(connStr), nil
    default:
        return nil, fmt.Errorf("unsupported database type: %s", dbType)
    }
}

// === Singleton Connection Manager ===
type ConnectionManager struct {
    pool []Database
    mu   sync.Mutex
}

var (
    cmInstance *ConnectionManager
    cmOnce     sync.Once
)

func GetConnectionManager() *ConnectionManager {
    cmOnce.Do(func() {
        cmInstance = &ConnectionManager{pool: []Database{}}
    })
    return cmInstance
}

func (cm *ConnectionManager) Connect(dbType, connStr string) (Database, error) {
    db, err := NewDatabase(dbType, connStr)
    if err != nil {
        return nil, err
    }
    cm.mu.Lock()
    defer cm.mu.Unlock()
    cm.pool = append(cm.pool, db)
    return db, nil
}

func (cm *ConnectionManager) CloseAll() {
    cm.mu.Lock()
    defer cm.mu.Unlock()
    for _, db := range cm.pool {
        db.Close()
    }
    cm.pool = []Database{}
}
```

```go
package main

import "yourmodule/db"

func main() {
    cm := db.GetConnectionManager()

    pg, _ := cm.Connect("postgres", "postgres://localhost")
    result, _ := pg.Query("SELECT * FROM users")
    fmt.Println(result)

    mysql, _ := cm.Connect("mysql", "mysql://localhost")
    result2, _ := mysql.Query("SELECT * FROM orders")
    fmt.Println(result2)

    cm.CloseAll()
}
```

**Design decisions to articulate:**
- `ConnectionManager` is a singleton via `sync.Once` — one pool for the whole app.
- `Database` is an interface — adding a new DB type (e.g., MongoDB) doesn't change `ConnectionManager`.
- The factory `NewDatabase` encapsulates creation logic — clients call `cm.Connect("postgres", ...)` without knowing about `PostgresDB`.
- `sync.Mutex` protects the pool from concurrent access.
</details>

---

## Common Mistakes
- Implementing Singleton without `sync.Once` — race conditions on concurrent first-access.
- Making everything a Singleton — overuse creates hidden global state, making testing painful.
- Confusing Factory Method (interface-based) with simple factory (function) — know the difference; use the simple version unless you need polymorphic factories.
- Returning concrete types from factories — defeats the purpose. Always return the interface.

## Checklist Before Moving On
- [ ] Can implement a thread-safe Singleton with `sync.Once`
- [ ] Can implement a Factory Method with an interface
- [ ] Understand when to use simple factory vs. Factory Method
- [ ] Solved the Database Connection Manager exercise
