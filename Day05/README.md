# Day 5 - SOLID Principles: S, O, L

## Topic
The first three **SOLID principles** — Single Responsibility, Open/Closed, and Liskov Substitution. These are the most frequently tested design principles in LLD interviews.

---

## Why It Matters
- SOLID is the **explicit criteria** interviewers use to evaluate your code. They'll ask: "Does this violate SRP?" or "Is this open for extension?"
- Violating SOLID leads to code that's hard to extend — exactly what the interviewer will test by adding a new requirement.
- "SOLID" is a buzzword you must not just know, but actively apply and articulate.

---

## S - Single Responsibility Principle (SRP)

**Definition:** A class/struct should have **one, and only one, reason to change.**

A struct should do one thing. If it handles multiple concerns (e.g., business logic + data access + logging), it violates SRP.

### Violation Example
```go
// BAD: Invoice does EVERYTHING
type Invoice struct {
    items []Item
}

func (i *Invoice) CalculateTotal() float64 { ... }   // business logic
func (i *Invoice) SaveToDB(db *sql.DB) error { ... }  // data access
func (i *Invoice) GeneratePDF() []byte { ... }         // presentation
func (i *Invoice) SendEmail(to string) error { ... }   // notification
```
Why bad? If the email format changes, or the DB schema changes, or the PDF library changes, you modify this one struct. Four reasons to change.

### Fix: Separate Responsibilities
```go
// Business logic only
type Invoice struct {
    items []Item
}
func (i *Invoice) CalculateTotal() float64 { ... }

// Data access (separate struct)
type InvoiceRepository struct {
    db *sql.DB
}
func (r *InvoiceRepository) Save(inv *Invoice) error { ... }

// Presentation (separate struct)
type InvoicePrinter struct{}
func (p *InvoicePrinter) GeneratePDF(inv *Invoice) []byte { ... }

// Notification (separate struct)
type InvoiceNotifier struct {
    notifier Notifier
}
func (n *InvoiceNotifier) Send(inv *Invoice, to string) error { ... }
```
Now each struct has one reason to change.

---

## O - Open/Closed Principle (OCP)

**Definition:** Software entities should be **open for extension, closed for modification.**

You should be able to add new behavior without changing existing code. Achieve this with **interfaces and polymorphism**.

### Violation Example
```go
// BAD: adding a new discount type requires modifying this function
func CalculatePrice(userType string, price float64) float64 {
    switch userType {
    case "regular":
        return price
    case "premium":
        return price * 0.9
    case "vip":
        return price * 0.8
    // Adding "super_vip" requires CHANGING this function — violates OCP
    }
}
```

### Fix: Use Strategy Pattern (interfaces)
```go
// ABSTRACTION: each discount type implements this
type DiscountStrategy interface {
    Apply(price float64) float64
}

type NoDiscount struct{}
func (n *NoDiscount) Apply(price float64) float64 { return price }

type PremiumDiscount struct{}
func (p *PremiumDiscount) Apply(price float64) float64 { return price * 0.9 }

type VIPDiscount struct{}
func (v *VIPDiscount) Apply(price float64) float64 { return price * 0.8 }

// Adding SuperVIPDiscount requires NO changes to existing code:
type SuperVIPDiscount struct{}
func (s *SuperVIPDiscount) Apply(price float64) float64 { return price * 0.7 }

// The pricing logic is CLOSED for modification:
type PricingService struct {
    discount DiscountStrategy
}
func (p *PricingService) Calculate(basePrice float64) float64 {
    return p.discount.Apply(basePrice)
}
```
Adding a new discount type = add a new struct. Existing code is untouched. **Open for extension, closed for modification.**

---

## L - Liskov Substitution Principle (LSP)

**Definition:** Objects of a subtype should be **substitutable** for objects of the parent type without breaking the program.

If `B` is-a `A`, then anywhere `A` is expected, `B` should work without surprises.

### Violation Example (Classic: Square/Rectangle)
```go
type Rectangle struct {
    width, height int
}
func (r *Rectangle) SetWidth(w int)  { r.width = w }
func (r *Rectangle) SetHeight(h int) { r.height = h }
func (r *Rectangle) Area() int       { return r.width * r.height }

type Square struct {
    Rectangle  // embedded — Square "is-a" Rectangle
}
// Square overrides to keep sides equal:
func (s *Square) SetWidth(w int)  { s.width = w; s.height = w }
func (s *Square) SetHeight(h int) { s.width = h; s.height = h }

// PROBLEM: This function expects a Rectangle's behavior:
func Resize(r *Rectangle) {
    r.SetWidth(5)
    r.SetHeight(10)
    // Expects area = 50 (5 * 10)
    // But if r is actually a Square, area = 100 (10 * 10)!
}
```
The `Square` can't be substituted for `Rectangle` without breaking expectations. LSP violated.

### How to Discuss LSP in Go
Go has no inheritance, so LSP is less about subtypes and more about **interface contracts**:
- If a type implements an interface, it must honor the interface's **documented contract** (preconditions, postconditions, invariants).
- Don't implement an interface in a way that violates the caller's expectations.

**Example of LSP-safe design:**
```go
type Shape interface {
    Area() float64
}
// Both Circle and Rectangle honor the contract:
// Area() always returns a non-negative float.
// Any code using Shape works correctly with either.
```

---

## Exercise: Refactor an SRP Violator into a SOLID Design

**Given this violation:**
```go
type UserService struct {
    db *sql.DB
}

func (s *UserService) Register(name, email, password string) error {
    // 1. Validate
    if len(password) < 8 {
        return errors.New("password too short")
    }
    if !strings.Contains(email, "@") {
        return errors.New("invalid email")
    }
    // 2. Hash password
    hashed := hashPassword(password)
    // 3. Save to DB
    _, err := s.db.Exec("INSERT INTO users (name, email, password) VALUES (?, ?, ?)",
        name, email, hashed)
    if err != nil { return err }
    // 4. Send welcome email
    sendEmail(email, "Welcome!", "Thanks for registering")
    // 5. Log
    log.Printf("User %s registered", name)
    return nil
}
```

**Your task:** Refactor this into a SOLID-compliant design:
1. Separate validation, password hashing, persistence, email, and logging.
2. Use interfaces so each concern can be swapped (e.g., for testing).
3. The `UserService.Register` method should orchestrate but not contain the logic.
4. Adding a new validation rule or a new notification method should not modify `UserService`.

<details>
<summary>Reference Solution</summary>

```go
package user

import "fmt"

// === Separate responsibilities via interfaces ===

type UserValidator interface {
    Validate(name, email, password string) error
}

type PasswordHasher interface {
    Hash(password string) string
}

type UserRepository interface {
    Save(name, email, hashedPassword string) error
}

type Notifier interface {
    Notify(to, subject, body string) error
}

// === Concrete implementations (each has one reason to change) ===

type DefaultValidator struct{}

func (v *DefaultValidator) Validate(name, email, password string) error {
    if len(password) < 8 {
        return fmt.Errorf("password too short: need >= 8, got %d", len(password))
    }
    if !contains(email, "@") {
        return fmt.Errorf("invalid email: %s", email)
    }
    if name == "" {
        return fmt.Errorf("name cannot be empty")
    }
    return nil
}

func contains(s, sub string) bool {
    for i := 0; i <= len(s)-len(sub); i++ {
        if s[i:i+len(sub)] == sub { return true }
    }
    return false
}

type BCryptHasher struct{}

func (h *BCryptHasher) Hash(password string) string {
    // simplified — in practice use golang.org/x/crypto/bcrypt
    return "hashed_" + password
}

type PostgresUserRepo struct {
    // db *sql.DB  (omitted for simplicity)
}

func (r *PostgresUserRepo) Save(name, email, hashedPassword string) error {
    // db.Exec(...)
    fmt.Printf("Saved user %s to DB\n", name)
    return nil
}

type EmailNotifier struct{}

func (n *EmailNotifier) Notify(to, subject, body string) error {
    fmt.Printf("Email to %s: %s\n", to, subject)
    return nil
}

// === Orchestrator (SRP: orchestrates registration, nothing else) ===

type UserService struct {
    validator  UserValidator
    hasher     PasswordHasher
    repo       UserRepository
    notifier   Notifier
}

func NewUserService(v UserValidator, h PasswordHasher, r UserRepository, n Notifier) *UserService {
    return &UserService{validator: v, hasher: h, repo: r, notifier: n}
}

func (s *UserService) Register(name, email, password string) error {
    if err := s.validator.Validate(name, email, password); err != nil {
        return fmt.Errorf("validation failed: %w", err)
    }
    hashed := s.hasher.Hash(password)
    if err := s.repo.Save(name, email, hashed); err != nil {
        return fmt.Errorf("save failed: %w", err)
    }
    if err := s.notifier.Notify(email, "Welcome!", "Thanks for registering"); err != nil {
        // notification failure shouldn't block registration
        fmt.Printf("warning: notification failed: %v\n", err)
    }
    return nil
}
```

**Why this is SOLID:**
- **S (SRP):** Each component does one thing. `UserService` orchestrates; `Validator` validates; `Hasher` hashes; etc.
- **O (OCP):** Add `SMSNotifier` without touching `UserService`. Add `StrongPasswordValidator` without touching `UserService`.
- **L (LSP):** Any `Notifier` implementation works — they all honor the contract: `Notify(to, subject, body) error`.
</details>

---

## Common Mistakes
- SRP is often misread as "one method per struct." It's "one reason to change" — a struct can have multiple methods if they all serve the same responsibility.
- OCP is often "solved" with config flags (`if mode == X`) — that's still modification, not extension. Use interfaces.
- LSP violations are subtle in Go (no inheritance) — watch for interface implementations that have hidden preconditions or throw panics.
- Not articulating SOLID by name in interviews — say "This follows SRP because..." explicitly.

## Checklist Before Moving On
- [ ] Can state S, O, L definitions precisely
- [ ] Can identify SRP violations in code
- [ ] Can refactor a switch statement into the Strategy pattern (OCP)
- [ ] Understand the Square/Rectangle LSP violation
- [ ] Solved the UserService refactor exercise
