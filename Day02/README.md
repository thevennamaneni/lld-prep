# Day 2 - Encapsulation, Abstraction & Access Control in Depth

## Topic
Deep dive into **encapsulation** (data hiding via access control) and **abstraction** (interface-based design). These are the two pillars interviewers most directly evaluate in LLD rounds.

---

## Why It Matters
- LLD interviewers check: "Are internal details hidden?" and "Does the design depend on abstractions?"
- Poor encapsulation = tight coupling = brittle code. Interviewers reject designs where every component reaches into every other component's internals.
- Abstraction via interfaces is the **#1 tool** for extensibility. If you can't design good interfaces, you can't pass an LLD round.

---

## Encapsulation in Depth

### Access Control in Go
Go has only **two levels** of visibility (no `protected`, `package-private`, etc.):

| Visibility | Syntax | Visible to |
|-----------|--------|------------|
| Exported (public) | Uppercase first letter | All packages |
| Unexported (private) | Lowercase first letter | Same package only |

```go
package inventory

type Product struct {
    ID       string  // exported: anyone can read/write
    name     string  // unexported: only within package 'inventory'
    stock    int     // unexported
    price    float64 // unexported
}

// Exported method controls access to unexported field
func (p *Product) Price() float64 {
    return p.price
}

func (p *Product) SetPrice(price float64) error {
    if price < 0 {
        return errors.New("price cannot be negative")
    }
    p.price = price
    return nil
}
```

### When to Export vs. Unexport Fields
| Field type | Export? | Example |
|-----------|---------|---------|
| Immutable identity (ID) | Sometimes | `ID string` (set once at construction) |
| Mutable state | NO | `balance`, `stock`, `status` |
| Configuration (set once) | Maybe | `MaxRetries int` |
| Internal helper | NO | `cache map[string]string` |

**Rule of thumb:** If a field can be modified, and that modification should be validated, make it unexported and provide a method.

### Package as an Encapsulation Boundary
In Go, the **package** is your encapsulation boundary. Related types live in one package and can access each other's unexported fields. External packages only see exported names.

```
store/
├── product.go      # type Product (fields unexported)
├── cart.go         # type Cart (can access Product fields - same package)
└── checkout.go     # type CheckoutService
```

In an LLD interview, you can mention: "I'll use package-level encapsulation so internal types can collaborate without exposing their internals to callers."

---

## Abstraction in Depth

### Interfaces Define Abstractions
An interface defines **what** a type can do, not **how** it does it. Code that depends on an interface is decoupled from implementation details.

```go
// ABSTRACTION: defines what a notifier does
type Notifier interface {
    Notify(to string, message string) error
}

// CONCRETE IMPLEMENTATIONS: define how
type EmailNotifier struct {
    smtpHost string
}

func (e *EmailNotifier) Notify(to, message string) error {
    // send email via SMTP
    return nil
}

type SMSNotifier struct {
    apiKey string
}

func (s *SMSNotifier) Notify(to, message string) error {
    // send SMS via Twilio API
    return nil
}

// DEPEND ON ABSTRACTION: NotificationService doesn't know HOW
type NotificationService struct {
    notifier Notifier  // interface, not concrete type
}

func (n *NotificationService) Send(to, message string) error {
    return n.notifier.Notify(to, message)
}
```

### The "Accept Interfaces, Return Structs" Principle
```go
// GOOD: accept an interface — callers can pass any implementation
func ProcessOrder(repo OrderRepository, notifier Notifier) error {
    // ...
}

// BAD: accept a concrete type — tightly coupled, hard to test
func ProcessOrder(repo *PostgresOrderRepo, notifier *EmailNotifier) error {
    // ...
}
```

### Interface Segregation (preview of SOLID Day 5-7)
Don't create one giant interface. Split into small, focused ones:

```go
// BAD: fat interface
type DataStore interface {
    Read(key string) (string, error)
    Write(key string, value string) error
    Delete(key string) error
    List() ([]string, error)
    Backup() error
    Restore(snapshot string) error
}

// GOOD: segregated interfaces
type Reader interface {
    Read(key string) (string, error)
}
type Writer interface {
    Write(key string, value string) error
}
type Deleter interface {
    Delete(key string) error
}
// A type can implement multiple interfaces.
```

### Implicit Interface Implementation (Duck Typing)
In Java/C++, you explicitly declare `class Foo implements Bar`. In Go, a type implements an interface **automatically** if it has the right methods — no declaration needed.

```go
// Define an interface
type Stringer interface {
    String() string
}

// This struct doesn't declare it implements Stringer...
type Money struct {
    cents int
}

// ...but it has a String() method, so it DOES implement Stringer.
func (m *Money) String() string {
    return fmt.Sprintf("$%d.%02d", m.cents/100, m.cents%100)
}

// Usage:
func print(s Stringer) { fmt.Println(s) }
print(&Money{cents: 1099})  // "$10.99"
```

**Why this matters for LLD:** You can define interfaces in the *consuming* package, not the *implementing* package. This is powerful for decoupling.

---

## Exercise: Design a Logging System

**Requirements:**
1. A `Logger` abstraction that can log messages at levels: `INFO`, `WARN`, `ERROR`.
2. Multiple concrete implementations:
   - `ConsoleLogger` — prints to stdout.
   - `FileLogger` — writes to a file (simulate with a struct that stores lines).
3. A `LogManager` that uses a `Logger` (via interface) and can switch implementations at runtime.
4. The `LogManager` should not know *how* the logger works — only that it can log.
5. Nobody should be able to create a `LogManager` without a logger.

<details>
<summary>Reference Solution</summary>

```go
package logging

import "fmt"

// === Abstraction ===

type LogLevel int

const (
    INFO LogLevel = iota
    WARN
    ERROR
)

func (l LogLevel) String() string {
    return [...]string{"INFO", "WARN", "ERROR"}[l]
}

// Interface: defines WHAT a logger does, not HOW.
type Logger interface {
    Log(level LogLevel, message string)
}

// === Concrete Implementations ===

type ConsoleLogger struct{}

func NewConsoleLogger() *ConsoleLogger { return &ConsoleLogger{} }

func (c *ConsoleLogger) Log(level LogLevel, message string) {
    fmt.Printf("[%s] %s\n", level, message)
}

type FileLogger struct {
    lines []string  // unexported
}

func NewFileLogger() *FileLogger { return &FileLogger{} }

func (f *FileLogger) Log(level LogLevel, message string) {
    entry := fmt.Sprintf("[%s] %s", level, message)
    f.lines = append(f.lines, entry)
}

// Exported method to retrieve lines (controlled access)
func (f *FileLogger) Lines() []string {
    cp := make([]string, len(f.lines))
    copy(cp, f.lines)
    return cp
}

// === Consumer (depends on abstraction) ===

type LogManager struct {
    logger Logger  // interface — doesn't know the concrete type
}

func NewLogManager(logger Logger) *LogManager {
    if logger == nil {
        panic("logger cannot be nil")
    }
    return &LogManager{logger: logger}
}

func (m *LogManager) SetLogger(logger Logger) {
    m.logger = logger
}

func (m *LogManager) Info(msg string)  { m.logger.Log(INFO, msg) }
func (m *LogManager) Warn(msg string)  { m.logger.Log(WARN, msg) }
func (m *LogManager) Error(msg string) { m.logger.Log(ERROR, msg) }
```

```go
package main

import "yourmodule/logging"

func main() {
    fileLogger := logging.NewFileLogger()
    manager := logging.NewLogManager(fileLogger)

    manager.Info("System started")
    manager.Warn("Disk space low")
    manager.Error("Database connection lost")

    // Switch to console at runtime — LogManager doesn't care!
    manager.SetLogger(logging.NewConsoleLogger())
    manager.Info("Now logging to console")
}
```
</details>

---

## Common Mistakes
- Exporting all fields "for convenience" — destroys encapsulation. Always ask: "Can this field be set to an invalid value?"
- Creating interfaces with one implementation "for future flexibility" — YAGNI. Define an interface when you have 2+ implementations or need decoupling for testing.
- Accepting concrete types in function parameters — makes the function untestable and inflexible.
- Defining interfaces in the implementing package — define them in the consuming package for better decoupling.

## Checklist Before Moving On
- [ ] Understand Go's two-level access control (exported vs unexported)
- [ ] Can design a struct with encapsulated (unexported) fields and controlled access methods
- [ ] Understand "accept interfaces, return structs"
- [ ] Can explain why implicit interface implementation is powerful for decoupling
- [ ] Solved the Logging System exercise
