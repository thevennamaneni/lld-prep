# Day 20 - The LLD Interview Process & Concurrency in Go

## Topic
The **step-by-step process** for an LLD interview, plus **concurrency patterns** in Go (goroutines, channels, mutexes, `sync` primitives). LLD problems often require thread-safety.

---

## Why It Matters
- Knowing patterns isn't enough — you need a **repeatable process** to apply them under time pressure.
- FAANG LLD rounds frequently add: "Make this thread-safe." Go's concurrency model (CSP) is your advantage — use it correctly.
- A structured approach prevents the #1 failure mode: jumping to code without designing.

---

## The LLD Interview Process (MEMORIZE)

### Step 1: Understand Requirements (5-7 min)
**Do NOT start coding.** Ask clarifying questions:

1. **Functional requirements:** What should the system DO?
   - "Design a parking lot" → What types of vehicles? Multiple floors? Payment? Reserved spots?
2. **Non-functional requirements:** What constraints exist?
   - Thread-safe? Scalable? Persistent? Real-time?
3. **Actors:** Who uses the system?
   - Admin, customer, driver, etc.
4. **Scope:** What's in/out?
   - "Should I handle payments or just spot allocation?"

**Pro tip:** Write down the requirements as you clarify them. Interviewers want to see this.

### Step 2: Identify Entities & Relationships (5 min)
List the nouns in the requirements → candidate entities. List the verbs → candidate methods.

**Example (Parking Lot):**
- Nouns: ParkingLot, Floor, Spot, Vehicle, Ticket, Payment
- Verbs: park, leave, pay, findSpot, issueTicket

Sketch a quick UML or entity list on the whiteboard.

### Step 3: Define Interfaces & Patterns (5 min)
Decide:
- Which abstractions (interfaces) do you need?
- Which patterns apply? (Strategy for pricing, Observer for notifications, Factory for vehicle creation, etc.)
- What are the key methods on each entity?

**Articulate your choices:** "I'll use Strategy for pricing because different spot types have different rates, and this lets me add new rates without modifying the parking lot."

### Step 4: Code the Core (15-20 min)
Start with:
1. Enums and constants (VehicleType, SpotType, etc.)
2. Core structs (ParkingSpot, Vehicle, Ticket)
3. Interfaces (PricingStrategy, etc.)
4. The main orchestration class (ParkingLot)
5. Key methods (Park, Unpark)

**Code incrementally.** Don't write 200 lines then test — write 30, verify, continue.

### Step 5: Handle Edge Cases & Extensions (5 min)
- What if the lot is full? → return error / wait
- What if the vehicle is already parked? → check and reject
- What if payment fails? → don't open the gate
- Extension: "Add a VIP tier" → should be a new PricingStrategy, not a code change

### Step 6: Discuss (3-5 min)
- Time/space complexity of key operations
- Concurrency: "If multiple cars enter simultaneously, the spot allocation must be locked."
- Testing: "I'd test PricingStrategy with mocks because I depend on an interface."
- Extensions: how to add new features

---

## Concurrency in Go for LLD

### When Interviewers Ask for Thread-Safety
They'll say: "Multiple users can access this simultaneously" or "Make this concurrent-safe." In Go, you have two main tools:

### 1. Mutex (Lock-Based)
Use when protecting shared mutable state:
```go
type Account struct {
    balance float64
    mu      sync.Mutex
}

func (a *Account) Deposit(amount float64) {
    a.mu.Lock()
    defer a.mu.Unlock()
    a.balance += amount
}

func (a *Account) Balance() float64 {
    a.mu.Lock()
    defer a.mu.Unlock()
    return a.balance
}
```

**`sync.RWMutex`** for read-heavy workloads (multiple readers, one writer):
```go
type Cache struct {
    data map[string]string
    mu   sync.RWMutex
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    val, ok := c.data[key]
    return val, ok
}

func (c *Cache) Set(key, val string) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.data[key] = val
}
```

### 2. Channels (CSP — Communicating Sequential Processes)
Use when passing data between goroutines (producer-consumer, event streams):
```go
type TaskQueue struct {
    tasks chan Task
}

func NewTaskQueue(bufferSize int) *TaskQueue {
    return &TaskQueue{tasks: make(chan Task, bufferSize)}
}

func (q *TaskQueue) Submit(task Task) error {
    select {
    case q.tasks <- task:
        return nil
    default:
        return errors.New("queue full")
    }
}

func (q *TaskQueue) Worker() {
    for task := range q.tasks {  // processes until channel closed
        task.Execute()
    }
}
```

### 3. `sync.Once` (Singleton initialization)
Already covered on Day 8 — thread-safe lazy initialization.

### 4. `sync.WaitGroup` (wait for goroutines)
```go
func ProcessAll(items []Item) {
    var wg sync.WaitGroup
    for _, item := range items {
        wg.Add(1)
        go func(i Item) {
            defer wg.Done()
            process(i)
        }(item)
    }
    wg.Wait()  // blocks until all goroutines finish
}
```

### 5. `sync.Cond` (wait for condition)
```go
type BoundedBuffer struct {
    queue []int
    mu    sync.Mutex
    cond  *sync.Cond
    capacity int
}

func NewBoundedBuffer(cap int) *BoundedBuffer {
    b := &BoundedBuffer{capacity: cap}
    b.cond = sync.NewCond(&b.mu)
    return b
}

func (b *BoundedBuffer) Put(x int) {
    b.mu.Lock()
    defer b.mu.Unlock()
    for len(b.queue) == b.capacity {
        b.cond.Wait()  // release lock, wait, reacquire
    }
    b.queue = append(b.queue, x)
    b.cond.Signal()  // wake one waiter
}

func (b *BoundedBuffer) Get() int {
    b.mu.Lock()
    defer b.mu.Unlock()
    for len(b.queue) == 0 {
        b.cond.Wait()
    }
    x := b.queue[0]
    b.queue = b.queue[1:]
    b.cond.Signal()
    return x
}
```

### Concurrency in LLD Problems: When to Use What

| Scenario | Use |
|----------|-----|
| Shared mutable state (balance, count) | `sync.Mutex` or `sync.RWMutex` |
| Read-heavy, write-rare | `sync.RWMutex` |
| Producer-consumer (task queue) | Buffered channel |
| One-time init (singleton, config) | `sync.Once` |
| Fan-out/fan-in (parallel processing) | Goroutines + `sync.WaitGroup` |
| Condition waiting (buffer full/empty) | `sync.Cond` |
| Fan-in (merge multiple channels) | Select + channels |

### Common Concurrency Bugs
1. **Race condition:** Two goroutines modify `balance` without a lock. Fix: `sync.Mutex`.
2. **Deadlock:** Goroutine A holds lock1, waits for lock2. Goroutine B holds lock2, waits for lock1. Fix: always acquire locks in the same order.
3. **Goroutine leak:** Started a goroutine that blocks forever (channel never receives). Fix: use `context.Context` for cancellation.
4. **Forgetting `defer Unlock`:** If the function panics, the lock is never released. Fix: `defer a.mu.Unlock()` immediately after `Lock()`.

---

## Exercise: Design a Thread-Safe Bank with Concurrent Transfers

**Requirements:**
1. A `Bank` with multiple `Account`s.
2. `Transfer(fromID, toID, amount)` — must be thread-safe.
3. Multiple concurrent transfers must not corrupt balances.
4. Avoid deadlock when transferring between accounts (A→B and B→A simultaneously).
5. Use a consistent lock-ordering strategy to prevent deadlock.
6. Demonstrate with goroutines: spawn 100 concurrent transfers, verify no money is lost.

<details>
<summary>Reference Solution</summary>

```go
package bank

import (
    "fmt"
    "sync"
)

type Account struct {
    id      int
    balance float64
    mu      sync.Mutex
}

func NewAccount(id int, balance float64) *Account {
    return &Account{id: id, balance: balance}
}

type Bank struct {
    accounts map[int]*Account
    mu       sync.RWMutex
}

func NewBank() *Bank {
    return &Bank{accounts: map[int]*Account{}}
}

func (b *Bank) CreateAccount(id int, balance float64) {
    b.mu.Lock()
    defer b.mu.Unlock()
    b.accounts[id] = NewAccount(id, balance)
}

func (b *Bank) GetAccount(id int) *Account {
    b.mu.RLock()
    defer b.mu.RUnlock()
    return b.accounts[id]
}

// Transfer — deadlock-free via consistent lock ordering
func (b *Bank) Transfer(fromID, toID int, amount float64) error {
    from := b.GetAccount(fromID)
    to := b.GetAccount(toID)
    if from == nil || to == nil {
        return fmt.Errorf("account not found")
    }

    // Deadlock prevention: always lock the LOWER id first
    first, second := from, to
    if from.id > to.id {
        first, second = to, from
    }

    first.mu.Lock()
    defer first.mu.Unlock()
    second.mu.Lock()
    defer second.mu.Unlock()

    if from.balance < amount {
        return fmt.Errorf("insufficient funds in account %d", from.id)
    }
    from.balance -= amount
    to.balance += amount
    return nil
}

func (b *Bank) TotalBalance() float64 {
    b.mu.RLock()
    defer b.mu.RUnlock()
    total := 0.0
    for _, acc := range b.accounts {
        acc.mu.Lock()
        total += acc.balance
        acc.mu.Unlock()
    }
    return total
}
```

```go
package main

import (
    "fmt"
    "sync"
    "yourmodule/bank"
)

func main() {
    b := bank.NewBank()
    b.CreateAccount(1, 1000)
    b.CreateAccount(2, 1000)

    initialTotal := b.TotalBalance()  // 2000

    var wg sync.WaitGroup
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            b.Transfer(1, 2, 10)  // 1→2
        }()
        wg.Add(1)
        go func() {
            defer wg.Done()
            b.Transfer(2, 1, 10)  // 2→1 (opposite direction — deadlock risk!)
        }()
    }
    wg.Wait()

    finalTotal := b.TotalBalance()
    fmt.Printf("Initial: %.2f, Final: %.2f\n", initialTotal, finalTotal)
    // Both should be 2000 — no money lost, no deadlock!
    if initialTotal == finalTotal {
        fmt.Println("PASS: No money lost!")
    }
}
```

**Key design decision:** Lock ordering (lower ID first) prevents the classic deadlock where Transfer(A→B) locks A then B, while Transfer(B→A) locks B then A — they'd wait forever. By always locking the lower-ID account first, both transfers acquire locks in the same order.
</details>

---

## Common Mistakes
- Skipping the requirements/clarification phase — the #1 LLD interview failure.
- Jumping to code without drawing even a rough sketch.
- Not mentioning patterns by name — interviewers want to hear "I'm using Strategy here."
- Using `sync.Mutex` everywhere when `sync.RWMutex` is better (read-heavy).
- Forgetting `defer Unlock()` — leads to deadlocks on panic.
- Not considering deadlock in multi-lock scenarios — always use lock ordering.

## Checklist Before Moving On
- [ ] Memorized the 6-step LLD interview process
- [ ] Can use `sync.Mutex` and `sync.RWMutex` correctly
- [ ] Understand when to use channels vs. mutexes
- [ ] Know the deadlock-free lock ordering strategy
- [ ] Solved the Thread-Safe Bank exercise
