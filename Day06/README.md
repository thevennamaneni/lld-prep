# Day 6 - SOLID Principles: I, D

## Topic
The last two SOLID principles: **Interface Segregation (ISP)** and **Dependency Inversion (DIP)**. These are the principles most directly about decoupling — the heart of good LLD.

---

## Why It Matters
- ISP and DIP are the principles interviewers test when they ask: "How would you make this testable?" or "How would you swap implementations?"
- DIP specifically is the foundation of dependency injection, which every FAANG codebase uses heavily.
- Violating these creates "God objects" that are impossible to unit-test — an instant red flag.

---

## I - Interface Segregation Principle (ISP)

**Definition:** Clients should not be forced to depend on interfaces they don't use.

Don't create fat interfaces. Split them into small, focused ones so that a type only implements what it actually needs.

### Violation Example
```go
// BAD: fat interface — a type that only reads must still implement Write, Delete, List
type DataStore interface {
    Read(key string) (string, error)
    Write(key string, value string) error
    Delete(key string) error
    List() ([]string, error)
    Backup() error
}

// A read-only cache is forced to implement Write/Delete/List/Backup — which it can't!
type ReadOnlyCache struct{}
func (r *ReadOnlyCache) Read(key string) (string, error) { return "cached", nil }
// ... but it must stub out Write, Delete, List, Backup with panic() — terrible.
```

### Fix: Segregate
```go
// SMALL, focused interfaces:
type Reader interface {
    Read(key string) (string, error)
}
type Writer interface {
    Write(key string, value string) error
}
type Deleter interface {
    Delete(key string) error
}
type Lister interface {
    List() ([]string, error)
}
type Backupper interface {
    Backup() error
}

// ReadOnlyCache only implements Reader — nothing else required:
type ReadOnlyCache struct{}
func (r *ReadOnlyCache) Read(key string) (string, error) { return "cached", nil }

// PostgresStore implements multiple interfaces:
type PostgresStore struct{}
func (p *PostgresStore) Read(key string) (string, error)   { ... }
func (p *PostgresStore) Write(key string, value string) error { ... }
func (p *PostgresStore) Delete(key string) error            { ... }

// Compose interfaces when you need multiple capabilities:
type ReadWriter interface {
    Reader
    Writer
}
```

**ISP rule:** If a type implements an interface method as a no-op or panic, you're violating ISP.

---

## D - Dependency Inversion Principle (DIP)

**Definition:**
1. High-level modules should not depend on low-level modules. Both should depend on **abstractions** (interfaces).
2. Abstractions should not depend on details. Details should depend on abstractions.

In short: **depend on interfaces, not concrete types.** This is the principle behind Dependency Injection.

### Violation Example
```go
// BAD: high-level OrderService depends on low-level concrete type
type OrderService struct {
    repo *PostgresOrderRepo  // CONCRETE — tightly coupled
    email *SMTPNotifier       // CONCRETE — can't swap
}

func (s *OrderService) PlaceOrder(order *Order) error {
    if err := s.repo.Save(order); err != nil {  // depends on Postgres
        return err
    }
    return s.email.Send(order.Email, "Order placed")  // depends on SMTP
}
```
Problems:
- Can't unit test `OrderService` without a running Postgres.
- Can't swap to `MongoOrderRepo` without changing `OrderService`.
- Can't replace email with a mock for testing.

### Fix: Depend on Abstractions + Inject Dependencies
```go
// ABSTRACTIONS (interfaces) — defined in the high-level package
type OrderRepository interface {
    Save(order *Order) error
}

type Notifier interface {
    Send(to, subject, body string) error
}

// HIGH-LEVEL module depends on ABSTRACTIONS:
type OrderService struct {
    repo    OrderRepository  // interface, not concrete
    notifier Notifier         // interface, not concrete
}

// Dependency Injection: pass implementations via constructor
func NewOrderService(repo OrderRepository, notifier Notifier) *OrderService {
    return &OrderService{repo: repo, notifier: notifier}
}

func (s *OrderService) PlaceOrder(order *Order) error {
    if err := s.repo.Save(order); err != nil {
        return err
    }
    return s.notifier.Send(order.Email, "Order placed", "Your order is confirmed")
}
```

### Dependency Injection (DI) in Go
Go doesn't have DI frameworks (like Spring in Java). DI is done manually via **constructor injection**:

```go
// Wiring (composition root):
func main() {
    // Low-level implementations:
    dbRepo := &PostgresOrderRepo{db: dbConn}
    emailNotifier := &SMTPNotifier{server: "smtp.example.com"}

    // INJECT into high-level service:
    service := NewOrderService(dbRepo, emailNotifier)

    // Now service works with real implementations.
    // For testing, inject mocks instead:
    // service := NewOrderService(&MockOrderRepo{}, &MockNotifier{})
}
```

**The payoff:** For testing, you inject mock implementations:

```go
type MockOrderRepo struct {
    savedOrders []*Order
}
func (m *MockOrderRepo) Save(order *Order) error {
    m.savedOrders = append(m.savedOrders, order)
    return nil
}

type MockNotifier struct {
    sentTo []string
}
func (m *MockNotifier) Send(to, subject, body string) error {
    m.sentTo = append(m.sentTo, to)
    return nil
}

func TestPlaceOrder(t *testing.T) {
    repo := &MockOrderRepo{}
    notifier := &MockNotifier{}
    service := NewOrderService(repo, notifier)

    err := service.PlaceOrder(&Order{Email: "alice@example.com"})
    if err != nil { t.Fatal(err) }
    if len(repo.savedOrders) != 1 { t.Error("order not saved") }
    if len(notifier.sentTo) != 1 { t.Error("notification not sent") }
}
```

---

## Exercise: Design a Notification Service with DI

**Requirements:**
1. A `NotificationService` that can send notifications via multiple channels (email, SMS, push).
2. The service should NOT know which channel it's using — it depends on an abstraction.
3. A `Notification` struct with `to`, `subject`, `body`.
4. Support **multiple channels** — the service should try multiple notifiers in order (fallback chain).
5. Each channel can be independently configured (e.g., Email needs SMTP host; SMS needs API key).
6. Write a test that verifies the service uses a mock notifier.

<details>
<summary>Reference Solution</summary>

```go
package notification

import "fmt"

// === Abstractions (ISP: each interface is small) ===

type Notifier interface {
    Send(notification *Notification) error
}

type Notification struct {
    To      string
    Subject string
    Body    string
}

// === Low-level implementations (DIP: details depend on abstraction) ===

type EmailNotifier struct {
    smtpHost string
    port     int
}

func NewEmailNotifier(host string, port int) *EmailNotifier {
    return &EmailNotifier{smtpHost: host, port: port}
}

func (e *EmailNotifier) Send(n *Notification) error {
    fmt.Printf("[EMAIL] To: %s | Subject: %s | Body: %s\n", n.To, n.Subject, n.Body)
    return nil
}

type SMSNotifier struct {
    apiKey string
}

func NewSMSNotifier(apiKey string) *SMSNotifier {
    return &SMSNotifier{apiKey: apiKey}
}

func (s *SMSNotifier) Send(n *Notification) error {
    fmt.Printf("[SMS] To: %s | Body: %s\n", n.To, n.Body)
    return nil
}

type PushNotifier struct {
    fcmKey string
}

func NewPushNotifier(fcmKey string) *PushNotifier {
    return &PushNotifier{fcmKey: fcmKey}
}

func (p *PushNotifier) Send(n *Notification) error {
    fmt.Printf("[PUSH] To: %s | Body: %s\n", n.To, n.Body)
    return nil
}

// === High-level service (DIP: depends on abstractions) ===

type NotificationService struct {
    notifiers []Notifier  // chain of notifiers (fallback)
}

func NewNotificationService(notifiers ...Notifier) *NotificationService {
    return &NotificationService{notifiers: notifiers}
}

func (s *NotificationService) Notify(n *Notification) error {
    if len(s.notifiers) == 0 {
        return fmt.Errorf("no notifiers configured")
    }
    var lastErr error
    for _, notifier := range s.notifiers {
        if err := notifier.Send(n); err == nil {
            return nil  // success — stop trying
        } else {
            lastErr = err  // remember failure, try next
        }
    }
    return fmt.Errorf("all notifiers failed, last error: %w", lastErr)
}
```

**Test with mock (DIP makes this possible):**
```go
package notification

import "testing"

type MockNotifier struct {
    sentNotifications []*Notification
    shouldFail       bool
}

func (m *MockNotifier) Send(n *Notification) error {
    if m.shouldFail {
        return fmt.Errorf("mock failure")
    }
    m.sentNotifications = append(m.sentNotifications, n)
    return nil
}

func TestNotificationService(t *testing.T) {
    mock := &MockNotifier{}
    service := NewNotificationService(mock)

    err := service.Notify(&Notification{To: "alice@example.com", Subject: "Hi", Body: "Hello"})
    if err != nil { t.Fatal(err) }
    if len(mock.sentNotifications) != 1 {
        t.Errorf("expected 1 notification, got %d", len(mock.sentNotifications))
    }
}

func TestFallback(t *testing.T) {
    failing := &MockNotifier{shouldFail: true}
    success := &MockNotifier{}
    service := NewNotificationService(failing, success)

    err := service.Notify(&Notification{To: "bob@example.com", Subject: "Test", Body: "Fallback"})
    if err != nil { t.Fatal(err) }
    if len(failing.sentNotifications) != 0 || len(success.sentNotifications) != 1 {
        t.Error("fallback didn't work")
    }
}
```

**Design decisions to articulate:**
- **ISP:** `Notifier` has one method — minimal interface.
- **DIP:** `NotificationService` depends on `Notifier` interface, not concrete types.
- **DI:** Notifiers are injected via the constructor.
- **OCP:** Adding a Slack notifier requires zero changes to `NotificationService`.
- **Fallback chain:** A practical extension — notifiers tried in order.
</details>

---

## Common Mistakes
- Creating one interface with many methods "for convenience" — violates ISP.
- Depending on concrete types in struct fields — violates DIP, makes testing impossible.
- Forgetting to inject dependencies (hardcoding `NewSMTPNotifier()` inside the service) — defeats the purpose.
- Not mentioning DI by name — interviewers want to hear "dependency injection" and "inversion of control."

## Checklist Before Moving On
- [ ] Can state ISP and DIP definitions precisely
- [ ] Can split a fat interface into segregated ones
- [ ] Can design a service with constructor-injected dependencies
- [ ] Understand why DIP enables testing with mocks
- [ ] Solved the Notification Service exercise with a mock-based test
