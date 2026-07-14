# Day 15 - Behavioral Patterns: Strategy & Observer

## Topic
**Behavioral patterns** deal with communication between objects. Today: **Strategy** (swap algorithms at runtime) and **Observer** (publish-subscribe for events). These are the two most common behavioral patterns in LLD interviews.

---

## Why It Matters
- Strategy is the #1 pattern for eliminating `switch` statements — directly applies OCP.
- Observer is essential for event-driven designs (notifications, stock tickers, weather stations).
- Both appear in the most frequently asked LLD problems (Parking Lot, Elevator, Notification System).

---

## 1. Strategy Pattern

**Definition:** Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

### When to Use
- You have multiple ways to do something (sort, navigate, discount, pay).
- You see a `switch` or `if-else` chain that selects behavior based on a type/flag.
- You want to add new algorithms without modifying existing code (OCP).

### Go Implementation
```go
// === Strategy interface ===
type NavigationStrategy interface {
    Navigate(from, to string) string
}

// === Concrete strategies ===
type DrivingStrategy struct{}
func (s *DrivingStrategy) Navigate(from, to string) string {
    return fmt.Sprintf("Driving from %s to %s via highway", from, to)
}

type WalkingStrategy struct{}
func (s *WalkingStrategy) Navigate(from, to string) string {
    return fmt.Sprintf("Walking from %s to %s via park", from, to)
}

type CyclingStrategy struct{}
func (s *CyclingStrategy) Navigate(from, to string) string {
    return fmt.Sprintf("Cycling from %s to %s via bike lane", from, to)
}

type TransitStrategy struct{}
func (s *TransitStrategy) Navigate(from, to string) string {
    return fmt.Sprintf("Taking bus from %s to %s", from, to)
}

// === Context (uses the strategy) ===
type Navigator struct {
    strategy NavigationStrategy
}

func NewNavigator(strategy NavigationStrategy) *Navigator {
    return &Navigator{strategy: strategy}
}

func (n *Navigator) SetStrategy(strategy NavigationStrategy) {
    n.strategy = strategy  // swap at runtime
}

func (n *Navigator) Route(from, to string) string {
    return n.strategy.Navigate(from, to)
}

// Usage:
func main() {
    nav := NewNavigator(&DrivingStrategy{})
    fmt.Println(nav.Route("Home", "Airport"))

    nav.SetStrategy(&TransitStrategy{})  // change strategy at runtime
    fmt.Println(nav.Route("Home", "Airport"))
}
```

**Key insight:** `Navigator` doesn't know HOW to navigate — it delegates to the strategy. Adding a new strategy (e.g., `FlyingStrategy`) requires no changes to `Navigator`. This is OCP in action.

---

## 2. Observer Pattern

**Definition:** Define a one-to-many dependency so that when one object (subject) changes state, all its dependents (observers) are notified automatically.

### When to Use
- Event-driven systems (button click → handlers, stock price change → alerts).
- Broadcasting state changes (weather station → multiple displays).
- Pub/sub messaging (YouTube channel → subscribers).

### Go Implementation
```go
// === Observer interface ===
type Observer interface {
    Update(event string)
}

// === Subject interface ===
type Subject interface {
    Subscribe(observer Observer)
    Unsubscribe(observer Observer)
    Notify(event string)
}

// === Concrete subject ===
type YouTubeChannel struct {
    name     string
    subscribers []Observer
}

func NewYouTubeChannel(name string) *YouTubeChannel {
    return &YouTubeChannel{name: name}
}

func (c *YouTubeChannel) Subscribe(o Observer) {
    c.subscribers = append(c.subscribers, o)
}

func (c *YouTubeChannel) Unsubscribe(o Observer) {
    for i, sub := range c.subscribers {
        if sub == o {
            c.subscribers = append(c.subscribers[:i], c.subscribers[i+1:]...)
            break
        }
    }
}

func (c *YouTubeChannel) Notify(videoTitle string) {
    for _, sub := range c.subscribers {
        sub.Update("New video on " + c.name + ": " + videoTitle)
    }
}

func (c *YouTubeChannel) UploadVideo(title string) {
    fmt.Printf("%s uploaded: %s\n", c.name, title)
    c.Notify(title)
}

// === Concrete observers ===
type Subscriber struct {
    name string
}

func NewSubscriber(name string) *Subscriber {
    return &Subscriber{name: name}
}

func (s *Subscriber) Update(event string) {
    fmt.Printf("[%s's phone] Notification: %s\n", s.name, event)
}

// Usage:
func main() {
    channel := NewYouTubeChannel("TechWithTim")

    alice := NewSubscriber("Alice")
    bob := NewSubscriber("Bob")

    channel.Subscribe(alice)
    channel.Subscribe(bob)

    channel.UploadVideo("Go Tutorial #1")
    // Output:
    // TechWithTim uploaded: Go Tutorial #1
    // [Alice's phone] Notification: New video on TechWithTim: Go Tutorial #1
    // [Bob's phone] Notification: New video on TechWithTim: Go Tutorial #1

    channel.Unsubscribe(alice)
    channel.UploadVideo("Go Tutorial #2")
    // Only Bob gets notified
}
```

**Key insight:** `YouTubeChannel` doesn't know what subscribers DO with the notification — it just calls `Update()`. This is **decoupling**: subject and observers are independent.

### Thread-Safety Note
In concurrent code, protect the subscribers list with a mutex:
```go
type YouTubeChannel struct {
    name         string
    subscribers  []Observer
    mu           sync.RWMutex
}

func (c *YouTubeChannel) Subscribe(o Observer) {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.subscribers = append(c.subscribers, o)
}
```

---

## Exercise: Design a Stock Trading Alert System

**Requirements:**
1. A `StockExchange` (subject) that tracks stock prices.
2. Multiple observer types:
   - `EmailAlerter` — sends email when a stock moves > 5%.
   - `SMSAlerter` — sends SMS when a stock moves > 10%.
   - `Logger` — logs all price changes.
3. A `PricingStrategy` interface for how price updates are processed:
   - `ImmediateStrategy` — notifies immediately.
   - `BatchedStrategy` — collects updates, notifies every N changes.
4. The exchange uses a strategy (swappable) for processing updates.
5. Demonstrate: register observers, update a price, swap strategy, update again.

<details>
<summary>Reference Solution</summary>

```go
package stock

import (
    "fmt"
    "sync"
)

// === Observer ===
type StockObserver interface {
    OnPriceUpdate(symbol string, oldPrice, newPrice float64)
}

// === Concrete observers ===
type EmailAlerter struct{ threshold float64 }
func NewEmailAlerter(t float64) *EmailAlerter { return &EmailAlerter{threshold: t} }
func (e *EmailAlerter) OnPriceUpdate(symbol string, old, new float64) {
    pctChange := (new - old) / old * 100
    if abs(pctChange) > e.threshold {
        direction := "up"
        if new < old { direction = "down" }
        fmt.Printf("[EMAIL] %s moved %.1f%% %s: $%.2f → $%.2f\n",
            symbol, abs(pctChange), direction, old, new)
    }
}

type SMSAlerter struct{ threshold float64 }
func NewSMSAlerter(t float64) *SMSAlerter { return &SMSAlerter{threshold: t} }
func (s *SMSAlerter) OnPriceUpdate(symbol string, old, new float64) {
    pctChange := (new - old) / old * 100
    if abs(pctChange) > s.threshold {
        fmt.Printf("[SMS] %s alert: %.1f%% change\n", symbol, abs(pctChange))
    }
}

type Logger struct{}
func (l *Logger) OnPriceUpdate(symbol string, old, new float64) {
    fmt.Printf("[LOG] %s: $%.2f → $%.2f\n", symbol, old, new)
}

func abs(x float64) float64 { if x < 0 { return -x }; return x }

// === Strategy for processing updates ===
type UpdateStrategy interface {
    Process(symbol string, old, new float64, observers []StockObserver)
}

type ImmediateStrategy struct{}
func (s *ImmediateStrategy) Process(symbol string, old, new float64, observers []StockObserver) {
    for _, o := range observers {
        o.OnPriceUpdate(symbol, old, new)
    }
}

type BatchedStrategy struct {
    batchSize int
    pending   []struct{ symbol string; old, new float64 }
}

func NewBatchedStrategy(batchSize int) *BatchedStrategy {
    return &BatchedStrategy{batchSize: batchSize}
}

func (s *BatchedStrategy) Process(symbol string, old, new float64, observers []StockObserver) {
    s.pending = append(s.pending, struct{ symbol string; old, new float64 }{symbol, old, new})
    if len(s.pending) >= s.batchSize {
        for _, p := range s.pending {
            for _, o := range observers {
                o.OnPriceUpdate(p.symbol, p.old, p.new)
            }
        }
        s.pending = s.pending[:0]  // clear
    }
}

// === Subject: Stock Exchange ===
type StockExchange struct {
    prices    map[string]float64
    observers []StockObserver
    strategy  UpdateStrategy
    mu        sync.Mutex
}

func NewStockExchange(strategy UpdateStrategy) *StockExchange {
    return &StockExchange{
        prices:   map[string]float64{},
        strategy: strategy,
    }
}

func (e *StockExchange) Subscribe(o StockObserver) {
    e.observers = append(e.observers, o)
}

func (e *StockExchange) SetStrategy(s UpdateStrategy) {
    e.strategy = s
}

func (e *StockExchange) UpdatePrice(symbol string, newPrice float64) {
    e.mu.Lock()
    defer e.mu.Unlock()
    oldPrice := e.prices[symbol]
    e.prices[symbol] = newPrice
    if oldPrice > 0 {
        e.strategy.Process(symbol, oldPrice, newPrice, e.observers)
    }
}
```

```go
package main

import "yourmodule/stock"

func main() {
    exchange := stock.NewStockExchange(&stock.ImmediateStrategy{})
    exchange.Subscribe(stock.NewEmailAlerter(5))
    exchange.Subscribe(stock.NewSMSAlerter(10))
    exchange.Subscribe(&stock.Logger{})

    exchange.UpdatePrice("AAPL", 150)  // initial, no alert
    exchange.UpdatePrice("AAPL", 160)  // +6.7% — email + log
    exchange.UpdatePrice("AAPL", 175)  // +9.4% — email + log

    // Swap to batched strategy
    exchange.SetStrategy(stock.NewBatchedStrategy(3))
    exchange.UpdatePrice("AAPL", 150)  // buffered
    exchange.UpdatePrice("GOOG", 2800) // buffered
    exchange.UpdatePrice("MSFT", 350)  // 3rd update — flushes all
}
```

**Design decisions:**
- **Observer:** `StockExchange` notifies all observers on price change — decoupled from what they do.
- **Strategy:** `UpdateStrategy` controls how/when notifications fire — swappable at runtime.
- **OCP:** New observers or strategies can be added without changing `StockExchange`.
</details>

---

## Common Mistakes
- Strategy: holding a concrete strategy instead of an interface — can't swap at runtime.
- Observer: subject knowing about specific observer types — defeats decoupling. Use the interface.
- Observer: not handling unsubscribe (memory leak — observers never removed).
- Observer: not thread-safe in concurrent code — use a mutex around the subscriber list.
- Confusing Strategy with State (Day 16) — Strategy is chosen externally; State changes itself.

## Checklist Before Moving On
- [ ] Can implement Strategy to eliminate a switch statement
- [ ] Can implement Observer with subscribe/unsubscribe/notify
- [ ] Understand the decoupling benefit of Observer (subject doesn't know what observers do)
- [ ] Solved the Stock Trading Alert System exercise
