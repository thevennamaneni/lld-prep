# Day 25 - LLD Problem: Vending Machine

## Topic
**Vending Machine** — the canonical State pattern problem. Models inventory, coin/payment handling, and the complete vending lifecycle.

---

## Why This Problem Matters
- It's the #1 problem for testing the **State pattern** — every LLD resource uses it.
- It tests handling real-world state transitions (idle → has money → dispensing → idle).
- It combines State with Factory (product creation) and Observer (low-stock alerts).

---

## Requirements

**Functional:**
1. A vending machine has an inventory of products (chips, candy, soda, water).
2. Each product has a price and stock count.
3. States: Idle → HasMoney → Dispensing → ReturnChange.
4. Customer inserts money → selects product → machine dispenses → returns change.
5. If insufficient money, reject selection.
6. If out of stock, reject selection and refund.
7. Admin can restock products.

**Non-functional:**
8. Thread-safe (one machine, multiple customers — though realistically sequential).
9. Extensible: new payment types (coins, bills, card).

---

## Design

### Entities & States
```
States:
  IdleState → insertMoney → HasMoneyState
  HasMoneyState → selectProduct → DispensingState (if enough money + stock)
                → selectProduct → IdleState (if not enough money, refund)
                → selectProduct → IdleState (if out of stock, refund)
                → cancel → IdleState (refund)
  DispensingState → dispense → IdleState (return change)
```

### Patterns
- **State:** `VendingState` interface with states handling all events.
- **Factory:** `PaymentHandler` interface for coins/bills/card.
- **Observer:** `InventoryAlert` notifies admin when stock is low.

### Code

```go
package vending

import (
    "fmt"
    "sync"
)

// === Product ===
type Product struct {
    id    string
    name  string
    price float64
    stock int
}

type Inventory struct {
    products map[string]*Product
    mu       sync.Mutex
}

func NewInventory() *Inventory {
    return &Inventory{products: map[string]*Product{}}
}

func (i *Inventory) AddProduct(p *Product) {
    i.mu.Lock()
    defer i.mu.Unlock()
    i.products[p.id] = p
}

func (i *Inventory) GetProduct(id string) *Product {
    i.mu.Lock()
    defer i.mu.Unlock()
    return i.products[id]
}

func (i *Inventory) Dispense(id string) bool {
    i.mu.Lock()
    defer i.mu.Unlock()
    p, ok := i.products[id]
    if !ok || p.stock <= 0 {
        return false
    }
    p.stock--
    return true
}

func (i *Inventory) Restock(id string, amount int) {
    i.mu.Lock()
    defer i.mu.Unlock()
    if p, ok := i.products[id]; ok {
        p.stock += amount
    }
}

// === Payment ===
type PaymentHandler interface {
    InsertMoney(amount float64)
    Deduct(amount float64) (float64, error)  // returns change
    Refund() float64
    Balance() float64
}

type CashPayment struct {
    balance float64
}

func (c *CashPayment) InsertMoney(amount float64) { c.balance += amount }
func (c *CashPayment) Deduct(amount float64) (float64, error) {
    if c.balance < amount {
        return 0, fmt.Errorf("insufficient funds")
    }
    c.balance -= amount
    change := c.balance
    c.balance = 0
    return change, nil
}
func (c *CashPayment) Refund() float64 {
    r := c.balance
    c.balance = 0
    return r
}
func (c *CashPayment) Balance() float64 { return c.balance }

// === State Interface ===
type VendingState interface {
    InsertMoney(machine *VendingMachine, amount float64)
    SelectProduct(machine *VendingMachine, productID string)
    Cancel(machine *VendingMachine)
    Name() string
}

// === Vending Machine (Context) ===
type VendingMachine struct {
    inventory *Inventory
    payment   PaymentHandler
    state     VendingState
    selectedProduct *Product
}

func NewVendingMachine(inventory *Inventory, payment PaymentHandler) *VendingMachine {
    vm := &VendingMachine{
        inventory: inventory,
        payment:   payment,
    }
    vm.state = &IdleState{}
    return vm
}

func (vm *VendingMachine) SetState(s VendingState) {
    fmt.Printf("[State] %s → %s\n", vm.state.Name(), s.Name())
    vm.state = s
}

func (vm *VendingMachine) InsertMoney(amount float64) { vm.state.InsertMoney(vm, amount) }
func (vm *VendingMachine) SelectProduct(id string)    { vm.state.SelectProduct(vm, id) }
func (vm *VendingMachine) Cancel()                    { vm.state.Cancel(vm) }

// === States ===

type IdleState struct{}

func (s *IdleState) InsertMoney(vm *VendingMachine, amount float64) {
    vm.payment.InsertMoney(amount)
    fmt.Printf("[Idle] Inserted $%.2f. Balance: $%.2f\n", amount, vm.payment.Balance())
    vm.SetState(&HasMoneyState{})
}
func (s *IdleState) SelectProduct(vm *VendingMachine, id string) {
    fmt.Println("[Idle] Please insert money first")
}
func (s *IdleState) Cancel(vm *VendingMachine) {
    fmt.Println("[Idle] Nothing to cancel")
}
func (s *IdleState) Name() string { return "Idle" }

type HasMoneyState struct{}

func (s *HasMoneyState) InsertMoney(vm *VendingMachine, amount float64) {
    vm.payment.InsertMoney(amount)
    fmt.Printf("[HasMoney] Added $%.2f. Balance: $%.2f\n", amount, vm.payment.Balance())
}
func (s *HasMoneyState) SelectProduct(vm *VendingMachine, id string) {
    product := vm.inventory.GetProduct(id)
    if product == nil {
        fmt.Println("[HasMoney] Product not found")
        return
    }
    if product.stock <= 0 {
        fmt.Printf("[HasMoney] %s is out of stock. Refunding $%.2f\n",
            product.name, vm.payment.Balance())
        refund := vm.payment.Refund()
        fmt.Printf("[HasMoney] Refunded $%.2f\n", refund)
        vm.SetState(&IdleState{})
        return
    }
    if vm.payment.Balance() < product.price {
        fmt.Printf("[HasMoney] Insufficient funds: need $%.2f, have $%.2f\n",
            product.price, vm.payment.Balance())
        return
    }
    vm.selectedProduct = product
    vm.SetState(&DispensingState{})
}
func (s *HasMoneyState) Cancel(vm *VendingMachine) {
    refund := vm.payment.Refund()
    fmt.Printf("[HasMoney] Cancelled. Refunded $%.2f\n", refund)
    vm.SetState(&IdleState{})
}
func (s *HasMoneyState) Name() string { return "HasMoney" }

type DispensingState struct{}

func (s *DispensingState) InsertMoney(vm *VendingMachine, amount float64) {
    fmt.Println("[Dispensing] Please wait, dispensing in progress")
}
func (s *DispensingState) SelectProduct(vm *VendingMachine, id string) {
    fmt.Println("[Dispensing] Please wait, dispensing in progress")
}
func (s *DispensingState) Cancel(vm *VendingMachine) {
    fmt.Println("[Dispensing] Cannot cancel during dispensing")
}
func (s *DispensingState) Name() string { return "Dispensing" }

// Dispense happens automatically when entering DispensingState — simulate via a method
func (vm *VendingMachine) Dispense() {
    if vm.selectedProduct == nil {
        vm.SetState(&IdleState{})
        return
    }
    fmt.Printf("[Dispensing] Dispensing %s...\n", vm.selectedProduct.name)
    success := vm.inventory.Dispense(vm.selectedProduct.id)
    if !success {
        fmt.Println("[Dispensing] Error: out of stock during dispense")
        refund := vm.payment.Refund()
        fmt.Printf("[Dispensing] Refunded $%.2f\n", refund)
        vm.selectedProduct = nil
        vm.SetState(&IdleState{})
        return
    }
    change, err := vm.payment.Deduct(vm.selectedProduct.price)
    if err != nil {
        fmt.Println("[Dispensing] Payment error:", err)
        vm.selectedProduct = nil
        vm.SetState(&IdleState{})
        return
    }
    if change > 0 {
        fmt.Printf("[Dispensing] Returning change: $%.2f\n", change)
    }
    vm.selectedProduct = nil
    vm.SetState(&IdleState{})
}
```

```go
package main

import "yourmodule/vending"

func main() {
    inventory := vending.NewInventory()
    inventory.AddProduct(&vending.Product{id: "chips", name: "Chips", price: 1.50, stock: 5})
    inventory.AddProduct(&vending.Product{id: "soda", name: "Soda", price: 1.00, stock: 3})
    inventory.AddProduct(&vending.Product{id: "candy", name: "Candy", price: 0.75, stock: 0})

    machine := vending.NewVendingMachine(inventory, &vending.CashPayment{})

    // Scenario 1: Normal purchase
    machine.InsertMoney(2.00)
    machine.SelectProduct("chips")
    machine.Dispense()
    // Dispenses chips, returns $0.50 change

    // Scenario 2: Out of stock
    machine.InsertMoney(1.00)
    machine.SelectProduct("candy")  // out of stock — refund
    // Refunded $1.00

    // Scenario 3: Insufficient funds
    machine.InsertMoney(0.50)
    machine.SelectProduct("soda")  // need $1.00, have $0.50
    machine.Cancel()  // refund $0.50
}
```

---

## Extensions (interviewer may ask)
1. **Card payment:** New `CardPayment` implementing `PaymentHandler`.
2. **Low-stock alerts:** Observer pattern — inventory notifies admin when stock < threshold.
3. **Multiple of same product:** Buy 2 sodas — adjust state machine for quantity.
4. **Coin-specific change:** Track denominations, return exact coin change.

---

## Common Mistakes
- Using `if state == X` instead of the State pattern — unmaintainable as states grow.
- Not refunding on cancel/out-of-stock — money gets "lost" in the machine.
- Modifying inventory without checking stock first — dispense fails after payment.
- Not clearing `selectedProduct` after dispensing — stale state for next transaction.

## Checklist Before Moving On
- [ ] Implemented all 3 states (Idle, HasMoney, Dispensing)
- [ ] Used `PaymentHandler` interface (extensible to card/crypto)
- [ ] Handled refund on cancel and out-of-stock
- [ ] Made inventory thread-safe
