# Day 1 - What is LLD? OOP Fundamentals Mapped to Go

## Topic
**Low-Level Design (LLD)** overview and the four pillars of OOP — **Encapsulation, Abstraction, Inheritance, Polymorphism** — mapped to idiomatic Go.

---

## Why It Matters
LLD interviews assume you understand OOP. But Go isn't classically object-oriented. You need to:
1. Understand OOP concepts in their classical form (to discuss them).
2. Know how to express them in Go (to code them).
Today builds that bridge. Every subsequent day depends on this mapping.

---

## The Four Pillars of OOP

### 1. Encapsulation
**Definition:** Bundling data (fields) and behavior (methods) into a single unit (class), and restricting direct access to internal state.

**In Java:** `private` fields with `public` getters/setters.
**In Go:** Use **unexported fields** (lowercase) and provide **exported methods** (uppercase) to access them. This is "package-private" — visible within the package, hidden outside.

```go
package bank

// Account is exported; balance is NOT (lowercase = unexported).
type Account struct {
    owner   string  // unexported: not accessible outside package 'bank'
    balance  int     // unexported
}

// NewAccount is the constructor (factory function).
func NewAccount(owner string, initialBalance int) *Account {
    return &Account{owner: owner, balance: initialBalance}
}

// Exported methods provide controlled access:
func (a *Account) Balance() int {
    return a.balance
}

func (a *Account) Deposit(amount int) {
    if amount > 0 {
        a.balance += amount
    }
}

func (a *Account) Withdraw(amount int) bool {
    if amount > 0 && a.balance >= amount {
        a.balance -= amount
        return true
    }
    return false
}
```

**Key insight:** External code can't directly set `account.balance = -1000`. It must go through `Withdraw`, which enforces the rules. This is encapsulation.

### 2. Abstraction
**Definition:** Exposing only essential behavior and hiding implementation details. The caller knows *what* an object does, not *how* it does it.

**In Java:** `abstract class` or `interface`.
**In Go:** Use **interfaces**. Define behavior as an interface; callers depend on the interface, not the concrete struct.

```go
// Interface defines WHAT, not HOW.
type PaymentProcessor interface {
    Pay(amount int) error
}

// Concrete implementations define HOW.
type CreditCardProcessor struct {
    // internal details hidden
}

func (c *CreditCardProcessor) Pay(amount int) error {
    // implementation details
    return nil
}

type UPIProcessor struct{}

func (u *UPIProcessor) Pay(amount int) error {
    // different implementation
    return nil
}

// Code depends on the ABSTRACTION, not the implementation.
func Checkout(pp PaymentProcessor, amount int) error {
    return pp.Pay(amount)
}
```

### 3. Inheritance (Code Reuse)
**Definition:** A child class reuses fields/methods from a parent class. "Is-a" relationship (Car is-a Vehicle).

**In Java:** `class Car extends Vehicle { }`
**In Go:** **No inheritance.** Use **embedding** (composition) to achieve code reuse.

```go
// "Base" struct (like a parent class)
type Vehicle struct {
    brand string
    speed int
}

func (v *Vehicle) Start() {
    fmt.Printf("%s vehicle starting...\n", v.brand)
}

func (v *Vehicle) SetSpeed(s int) {
    v.speed = s
}

// Car "inherits" by EMBEDDING Vehicle (composition, not inheritance).
type Car struct {
    Vehicle           // embedded - Car gets Vehicle's fields and methods
    numDoors int
}

func (c *Car) OpenTrunk() {
    fmt.Println("Trunk opened")
}

// Usage:
func main() {
    c := &Car{
        Vehicle:  Vehicle{brand: "Toyota", speed: 0},
        numDoors: 4,
    }
    c.Start()          // inherited from Vehicle
    c.SetSpeed(60)     // inherited from Vehicle
    c.OpenTrunk()      // Car's own method
    fmt.Println(c.brand) // field accessible via embedding
}
```

**Critical difference from Java inheritance:**
- In Go, embedding is **composition**. `Car` *has-a* `Vehicle`, not *is-a* `Vehicle`.
- Go has no virtual dispatch on structs. If `Car` overrides `Start()`, it shadows (hides) `Vehicle.Start()` — it doesn't polymorphically override it.
- For polymorphic behavior (runtime dispatch), you must use **interfaces** (see Day 4).

### 4. Polymorphism
**Definition:** The same operation can behave differently for different types. "One interface, many implementations."

**In Java:** Method overriding via inheritance + interfaces.
**In Go:** **Interfaces** provide polymorphism. An interface variable can hold any type that implements the interface.

```go
type Animal interface {
    Sound() string
}

type Dog struct{}
func (d *Dog) Sound() string { return "Woof" }

type Cat struct{}
func (c *Cat) Sound() string { return "Meow" }

func MakeSound(a Animal) {
    fmt.Println(a.Sound())  // polymorphic: calls Dog's or Cat's Sound()
}

func main() {
    MakeSound(&Dog{})  // "Woof"
    MakeSound(&Cat{})  // "Meow"
}
```

---

## Constructor Pattern in Go
Go has no constructors. The convention is a **factory function** named `New<TypeName>`:

```go
type User struct {
    id    int
    name  string
    email string
}

// Constructor with validation
func NewUser(id int, name, email string) (*User, error) {
    if name == "" {
        return nil, errors.New("name cannot be empty")
    }
    if !strings.Contains(email, "@") {
        return nil, errors.New("invalid email")
    }
    return &User{id: id, name: name, email: email}, nil
}
```

**Rules:**
- Always return `*Struct` (pointer) so the object has identity (mutable state).
- Return `error` if validation can fail.
- Never expose a `New()` that leaves the object in an invalid state.

---

## Enums in Go
Go has no `enum` keyword. Use a **custom type** + `const` with `iota`:

```go
type OrderStatus int

const (
    Pending OrderStatus = iota   // 0
    Confirmed                     // 1
    Shipped                       // 2
    Delivered                     // 3
    Cancelled                     // 4
)

func (s OrderStatus) String() string {
    return [...]string{"Pending", "Confirmed", "Shipped", "Delivered", "Cancelled"}[s]
}
```

---

## Exercise: Design a Bank Account System

**Requirements:**
1. A `BankAccount` has an account number, owner name, and balance.
2. You can deposit money (positive amounts only).
3. You can withdraw money (only if sufficient balance).
4. The balance must never be directly settable from outside the package.
5. Implement a `Statement()` method that returns a string summary.

**Your task:**
1. Design the struct with encapsulated fields.
2. Write a factory function `NewBankAccount()`.
3. Implement `Deposit`, `Withdraw`, and `Statement`.
4. Write a `main()` that creates an account, deposits, withdraws, and prints a statement.

<details>
<summary>Reference Solution</summary>

```go
package bank

import "fmt"

type BankAccount struct {
    accountNumber string
    owner         string
    balance       int
}

func NewBankAccount(accountNumber, owner string, initialBalance int) *BankAccount {
    if initialBalance < 0 {
        initialBalance = 0
    }
    return &BankAccount{
        accountNumber: accountNumber,
        owner:         owner,
        balance:       initialBalance,
    }
}

func (a *BankAccount) Deposit(amount int) error {
    if amount <= 0 {
        return fmt.Errorf("deposit must be positive, got %d", amount)
    }
    a.balance += amount
    return nil
}

func (a *BankAccount) Withdraw(amount int) error {
    if amount <= 0 {
        return fmt.Errorf("withdrawal must be positive, got %d", amount)
    }
    if amount > a.balance {
        return fmt.Errorf("insufficient funds: have %d, need %d", a.balance, amount)
    }
    a.balance -= amount
    return nil
}

func (a *BankAccount) Statement() string {
    return fmt.Sprintf("Account: %s | Owner: %s | Balance: %d",
        a.accountNumber, a.owner, a.balance)
}
```

```go
package main

import (
    "fmt"
    "yourmodule/bank"
)

func main() {
    acc := bank.NewBankAccount("12345", "Alice", 1000)
    acc.Deposit(500)
    acc.Withdraw(200)
    // acc.balance = -999  // compile error! balance is unexported
    fmt.Println(acc.Statement())
}
```
</details>

---

## Common Mistakes
- Using value receivers (`func (a Account)`) for methods that modify state — changes are lost. **Always use pointer receivers** for mutable objects.
- Exporting fields directly (`Balance int`) — breaks encapsulation. Make them unexported and provide methods.
- Forgetting that Go embedding is NOT inheritance — you can't upcast a `*Car` to a `*Vehicle` and get polymorphic dispatch.
- Not using factory functions — letting callers create structs with `&Account{}` directly, bypassing validation.

## Checklist Before Moving On
- [ ] Understand the four OOP pillars and can explain each in one sentence
- [ ] Know the Go equivalent for: class, constructor, inheritance, polymorphism
- [ ] Can implement an encapsulated struct with unexported fields + exported methods
- [ ] Solved the Bank Account exercise
- [ ] Know why embedding ≠ inheritance in Go
