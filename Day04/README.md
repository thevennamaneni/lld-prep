# Day 4 - Polymorphism & Interfaces in Go

## Topic
**Polymorphism** — the ability for the same code to work with different types — and how Go interfaces achieve it. Master interface design, type assertions, type switches, and empty interfaces.

---

## Why It Matters
- Polymorphism is the backbone of every LLD problem. You will ALWAYS design with interfaces.
- Interviewers ask: "How would you add a new type without modifying existing code?" The answer is polymorphism via interfaces.
- Go's interface system differs from Java's — implicit implementation, structural typing. Understanding the nuances prevents design mistakes.

---

## Types of Polymorphism

### 1. Compile-Time (Ad-hoc) Polymorphism
In Java: method overloading (same name, different params). **Go doesn't support this.**
Workarounds:
- Use variadic functions: `func Add(nums ...int)`
- Use the functional options pattern (Day 9).
- Use different method names: `AddInt`, `AddFloat`.

### 2. Runtime (Subtype) Polymorphism
The key one for LLD. An interface variable holds different concrete types at runtime, and method calls dispatch to the correct implementation.

```go
type Shape interface {
    Area() float64
}

type Circle struct{ radius float64 }
func (c *Circle) Area() float64 { return 3.14 * c.radius * c.radius }

type Rectangle struct{ width, height float64 }
func (r *Rectangle) Area() float64 { return r.width * r.height }

func PrintArea(s Shape) {
    fmt.Printf("Area: %.2f\n", s.Area())  // polymorphic dispatch
}
```

---

## Interface Design Principles

### 1. Small Interfaces (Interface Segregation)
Go proverb: **"The bigger the interface, the weaker the abstraction."**

```go
// BAD: a fat interface that every type must fully implement
type FileManager interface {
    Read(path string) ([]byte, error)
    Write(path string, data []byte) error
    Delete(path string) error
    List(dir string) ([]string, error)
    Copy(src, dst string) error
    Move(src, dst string) error
    Create(path string) error
}

// GOOD: small, focused interfaces — types implement only what they need
type Reader interface {
    Read(path string) ([]byte, error)
}
type Writer interface {
    Write(path string, data []byte) error
}
type Deleter interface {
    Delete(path string) error
}
// Compose interfaces when needed:
type ReadWriter interface {
    Reader
    Writer
}
```

### 2. Define Interfaces Where They're Consumed
In Go, the consumer (not the producer) should define the interface. This keeps packages decoupled.

```go
// In package 'store' (consumer):
type OrderSaver interface {
    Save(order *Order) error
}

type OrderService struct {
    repo OrderSaver  // interface defined HERE
}

// In package 'db' (producer):
type PostgresRepo struct{}

func (p *PostgresRepo) Save(o *store.Order) error {
    // implementation
}
// PostgresRepo implements store.OrderSaver implicitly — no import needed!
```

### 3. One Method = Maximum Reuse
The most reusable interfaces have exactly **one method**:

```go
type Stringer interface { String() string }
type Reader interface { Read(p []byte) (n int, err error) }
type Closer interface { Close() error }
```

### 4. Empty Interface (`any`)
Go 1.18+ aliases `any` to `interface{}` (the empty interface). Every type implements it.

```go
func PrintAnything(v any) {
    fmt.Println(v)
}
```
**Avoid using `any` in LLD interviews unless necessary.** It sacrifices type safety. Prefer generics (Go 1.18+) or specific interfaces.

---

## Type Assertions and Type Switches

### Type Assertion
Extract the concrete type from an interface variable:

```go
var s Shape = &Circle{radius: 5}

c, ok := s.(*Circle)  // ok = true if s holds *Circle
if ok {
    fmt.Println("Radius:", c.radius)
} else {
    fmt.Println("Not a circle")
}
```

**Always use the `ok` form** to avoid panics.

### Type Switch
Handle multiple concrete types:

```go
func describe(s Shape) {
    switch v := s.(type) {
    case *Circle:
        fmt.Printf("Circle with radius %f\n", v.radius)
    case *Rectangle:
        fmt.Printf("Rectangle %fx%f\n", v.width, v.height)
    default:
        fmt.Printf("Unknown shape: %T\n", v)
    }
}
```

> **Note:** Overusing type switches is an anti-pattern — it usually means your interface is too thin. If you're switching on type, ask whether the behavior should be a method on the interface instead.

---

## Nil Interfaces
An interface is `nil` only when **both** its type and value are nil:

```go
var s Shape          // nil interface (type=nil, value=nil)
fmt.Println(s == nil) // true

var p *Circle        // nil pointer (type=*Circle, value=nil)
s = p                // interface now has type=*Circle, value=nil
fmt.Println(s == nil) // FALSE! s is not nil — it has a type
```

This is a famous Go gotcha. Always check for nil before assigning to an interface, or your methods will panic.

---

## Exercise: Design a Payment System

**Requirements:**
1. A `PaymentMethod` interface with `Pay(amount float64) error` and `Refund(txnID string) error`.
2. Three implementations:
   - `CreditCard` (has card number, CVV, balance)
   - `PayPal` (has email, balance)
   - `CryptoWallet` (has wallet address, balance)
3. A `PaymentProcessor` that:
   - Holds a map of payment methods keyed by name.
   - Can `Process(name, amount)` — finds the method, calls `Pay`, returns txn ID.
   - Can `Refund(name, txnID)` — finds the method, calls `Refund`.
4. Handle the case where the method doesn't exist (return an error).
5. Use a type switch in a `Describe(method)` function.

<details>
<summary>Reference Solution</summary>

```go
package payment

import (
    "fmt"
    "math/rand"
)

// === Abstraction ===
type PaymentMethod interface {
    Pay(amount float64) (string, error)
    Refund(txnID string) error
    Balance() float64
}

// === Concrete Implementations ===

type CreditCard struct {
    cardNumber string
    cvv        string
    balance    float64
}

func NewCreditCard(cardNumber, cvv string, balance float64) *CreditCard {
    return &CreditCard{cardNumber: cardNumber, cvv: cvv, balance: balance}
}

func (c *CreditCard) Pay(amount float64) (string, error) {
    if amount > c.balance {
        return "", fmt.Errorf("insufficient funds: have %.2f, need %.2f", c.balance, amount)
    }
    c.balance -= amount
    txnID := fmt.Sprintf("CC-%d", rand.Intn(1000000))
    return txnID, nil
}

func (c *CreditCard) Refund(txnID string) error {
    fmt.Printf("Refunding txn %s to card %s\n", txnID, c.cardNumber)
    return nil
}

func (c *CreditCard) Balance() float64 { return c.balance }

type PayPal struct {
    email   string
    balance float64
}

func NewPayPal(email string, balance float64) *PayPal {
    return &PayPal{email: email, balance: balance}
}

func (p *PayPal) Pay(amount float64) (string, error) {
    if amount > p.balance {
        return "", fmt.Errorf("insufficient PayPal funds")
    }
    p.balance -= amount
    return fmt.Sprintf("PP-%d", rand.Intn(1000000)), nil
}

func (p *PayPal) Refund(txnID string) error {
    fmt.Printf("Refunding %s to PayPal %s\n", txnID, p.email)
    return nil
}

func (p *PayPal) Balance() float64 { return p.balance }

type CryptoWallet struct {
    address string
    balance float64
}

func NewCryptoWallet(address string, balance float64) *CryptoWallet {
    return &CryptoWallet{address: address, balance: balance}
}

func (w *CryptoWallet) Pay(amount float64) (string, error) {
    if amount > w.balance {
        return "", fmt.Errorf("insufficient crypto")
    }
    w.balance -= amount
    return fmt.Sprintf("CR-%d", rand.Intn(1000000)), nil
}

func (w *CryptoWallet) Refund(txnID string) error {
    fmt.Printf("Refunding %s to wallet %s\n", txnID, w.address)
    return nil
}

func (w *CryptoWallet) Balance() float64 { return w.balance }

// === Consumer (depends on abstraction) ===
type PaymentProcessor struct {
    methods map[string]PaymentMethod
}

func NewPaymentProcessor() *PaymentProcessor {
    return &PaymentProcessor{methods: make(map[string]PaymentMethod)}
}

func (p *PaymentProcessor) Register(name string, method PaymentMethod) {
    p.methods[name] = method
}

func (p *PaymentProcessor) Process(name string, amount float64) (string, error) {
    method, ok := p.methods[name]
    if !ok {
        return "", fmt.Errorf("payment method %q not found", name)
    }
    return method.Pay(amount)
}

func (p *PaymentProcessor) Refund(name, txnID string) error {
    method, ok := p.methods[name]
    if !ok {
        return fmt.Errorf("payment method %q not found", name)
    }
    return method.Refund(txnID)
}

// === Type Switch demonstration ===
func Describe(method PaymentMethod) string {
    switch m := method.(type) {
    case *CreditCard:
        return fmt.Sprintf("CreditCard ending in %s, balance: %.2f",
            m.cardNumber[len(m.cardNumber)-4:], m.balance)
    case *PayPal:
        return fmt.Sprintf("PayPal account %s, balance: %.2f", m.email, m.balance)
    case *CryptoWallet:
        return fmt.Sprintf("Crypto wallet %s, balance: %.2f", m.address, m.balance)
    default:
        return fmt.Sprintf("Unknown payment method: %T", m)
    }
}
```

```go
package main

import (
    "fmt"
    "yourmodule/payment"
)

func main() {
    processor := payment.NewPaymentProcessor()
    processor.Register("cc", payment.NewCreditCard("1234567812345678", "123", 5000))
    processor.Register("paypal", payment.NewPayPal("alice@example.com", 3000))
    processor.Register("crypto", payment.NewCryptoWallet("0xABC123", 10000))

    txnID, err := processor.Process("cc", 100)
    if err != nil { fmt.Println(err) }
    fmt.Println("Transaction:", txnID)

    fmt.Println(payment.Describe(processor.Method("cc")))
}
```

**Design decisions to articulate:**
- `PaymentProcessor` depends on `PaymentMethod` interface — adding a new method (e.g., Apple Pay) requires zero changes to the processor.
- Each payment method encapsulates its own balance and validation.
- Type switch is used only for `Describe` (a presentation concern), not for core logic.
</details>

---

## Common Mistakes
- Defining fat interfaces with many methods — violates Interface Segregation.
- Defining interfaces in the same package as the implementation — loses decoupling benefits.
- Using `any` everywhere — sacrifices type safety; use specific interfaces or generics.
- Forgetting the nil-interface gotcha (interface with nil pointer is not nil).
- Overusing type switches instead of adding methods to the interface.

## Checklist Before Moving On
- [ ] Understand runtime polymorphism via interfaces
- [ ] Can design small, focused interfaces (1-3 methods)
- [ ] Know how to use type assertions and type switches (with the `ok` form)
- [ ] Understand the nil interface gotcha
- [ ] Solved the Payment System exercise
