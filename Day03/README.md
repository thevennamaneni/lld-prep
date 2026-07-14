# Day 3 - Composition & Embedding (Go's "Inheritance")

## Topic
**Composition over inheritance** — the principle that drives modern OOD — and Go's mechanism for it: **struct embedding**. Learn when to embed, when to use interfaces, and the critical differences from Java inheritance.

---

## Why It Matters
- LLD interviewers test whether you favor composition over inheritance. Deep inheritance hierarchies are a red flag.
- Go has no inheritance at all — embedding is the only reuse mechanism. Understanding its nuances is essential.
- Many LLD problems (Vehicle hierarchy, Employee types, Shape hierarchy) are essentially tests of composition vs. inheritance.

---

## The Problem with Inheritance

In classical OOP, inheritance creates tight coupling:
- Subclasses depend on parent implementation details.
- Changes to a parent break all children.
- Deep hierarchies (Animal → Mammal → Dog → ServiceDog → GuideDog) become rigid.
- You can't change parent at runtime (inheritance is static).

**The principle:** *Favor composition over inheritance.* (Gang of Four, 1994)

---

## Struct Embedding in Go

### Basic Embedding
```go
type Engine struct {
    power int
}

func (e *Engine) Start() {
    fmt.Println("Engine starting...")
}

type Car struct {
    Engine   // embedded — Car "has-an" Engine, but can call its methods directly
    brand string
}

func main() {
    c := &Car{
        Engine: Engine{power: 200},
        brand: "Honda",
    }
    c.Start()        // Engine's method, accessible directly
    fmt.Println(c.power)  // Engine's field, accessible directly
}
```

**What embedding gives you:**
- `Car` "has" all fields and methods of `Engine`.
- You can call `c.Start()` instead of `c.Engine.Start()` (though both work).
- It's **composition** (Car contains an Engine), not inheritance (Car is-an Engine).

### What Embedding Does NOT Give You
```go
type Vehicle interface {
    Start()
}

func startVehicle(v Vehicle) {
    v.Start()
}

func main() {
    c := &Car{Engine: Engine{power: 200}, brand: "Honda"}
    startVehicle(c)  // This works! Car does implement Vehicle...
                     // ...because Car has Start() via embedding.
}
```

Wait — that actually works. But there's a subtlety:

```go
type Engine struct{}

func (e *Engine) Start() {
    fmt.Println("Engine.Start called")
    e.ignite()
}

func (e *Engine) ignite() {
    fmt.Println("Engine.ignite called")
}

type Car struct {
    Engine
}

// Car "overrides" Start
func (c *Car) Start() {
    fmt.Println("Car.Start called")
}

func main() {
    c := &Car{}
    c.Start()  // "Car.Start called"
    // But c.Engine.Start() still calls Engine.Start
}
```

**The key difference from Java override:**
- In Java, if `Car` overrides `Start()` and `Start()` calls `ignite()`, the `Car.ignite()` is called (virtual dispatch).
- In Go, `Engine.Start()` always calls `Engine.ignite()`. There's no virtual dispatch within struct methods. Embedding is **not** inheritance.

### Multiple Embedding (Multiple "Inheritance")
Go allows embedding multiple structs:

```go
type Engine struct{}
func (e *Engine) Start() { fmt.Println("Engine started") }

type Radio struct{}
func (r *Radio) Play() { fmt.Println("Playing music") }

type Car struct {
    Engine   // embed Engine
    Radio    // embed Radio (multiple embedding)
    brand string
}

func main() {
    c := &Car{brand: "Tesla"}
    c.Start()  // Engine.Start
    c.Play()   // Radio.Play
}
```

### Embedding Interfaces
You can embed interfaces in structs (useful for decorators and mocks):

```go
type Notifier interface {
    Notify(msg string)
}

// LoggingNotifier wraps any Notifier, adding logging
type LoggingNotifier struct {
    Notifier  // embedded interface — must be set to a concrete impl
}

func (l *LoggingNotifier) Notify(msg string) {
    fmt.Println("About to notify:", msg)
    l.Notifier.Notify(msg)  // delegate to wrapped implementation
    fmt.Println("Notification sent")
}

func main() {
    email := &EmailNotifier{}
    logged := &LoggingNotifier{Notifier: email}
    logged.Notify("Hello")  // logs before and after, then sends email
}
```

This is the **Decorator pattern** (Day 12) in Go's idiomatic form.

---

## Composition: "Has-A" vs "Is-A"

| Relationship | Meaning | Go Mechanism | Example |
|-------------|---------|--------------|---------|
| Has-A | Car has-a Engine | Embedding or field | `Car { Engine }` |
| Is-A | Car is-a Vehicle (polymorphic) | Interface | `Car` implements `Vehicle` |
| Uses-A | Car uses-a FuelStation | Parameter/field | `Car.refuel(s FuelStation)` |

### When to Use Embedding vs. Interface
| Situation | Use |
|-----------|-----|
| Code reuse: Car wants Engine's methods | Embedding |
| Polymorphism: multiple types share behavior | Interface |
| Wrapping/decorating: add behavior to existing type | Embed an interface |
| Runtime substitution: swap implementations | Interface field |

---

## Exercise: Design a Vehicle Hierarchy

**Requirements:**
1. A `Vehicle` interface with `Start()`, `Stop()`, and `Speed() int`.
2. An `Engine` struct with `Start()`, `Stop()`, and RPM tracking (embedded for reuse).
3. A `Car` struct that embeds `Engine`, implements `Vehicle`, and has doors.
4. A `Motorcycle` struct that embeds `Engine`, implements `Vehicle`, and has no doors.
5. A `Garage` that stores multiple `Vehicle` (interface) types and can start all of them.

<details>
<summary>Reference Solution</summary>

```go
package vehicle

import "fmt"

// === Abstraction ===
type Vehicle interface {
    Start()
    Stop()
    Speed() int
}

// === Reusable component (for embedding) ===
type Engine struct {
    rpm   int
    running bool
}

func NewEngine() *Engine { return &Engine{} }

func (e *Engine) StartEngine() {
    e.running = true
    e.rpm = 800  // idle
    fmt.Println("Engine started")
}

func (e *Engine) StopEngine() {
    e.running = false
    e.rpm = 0
    fmt.Println("Engine stopped")
}

func (e *Engine) SetRPM(rpm int) {
    if e.running {
        e.rpm = rpm
    }
}

func (e *Engine) RPM() int { return e.rpm }

// === Car (composition + interface implementation) ===
type Car struct {
    *Engine          // embed Engine (pointer for shared identity)
    brand    string
    topSpeed int
    numDoors int
}

func NewCar(brand string, topSpeed, numDoors int) *Car {
    return &Car{
        Engine:   NewEngine(),
        brand:    brand,
        topSpeed: topSpeed,
        numDoors: numDoors,
    }
}

func (c *Car) Start() { c.StartEngine() }
func (c *Car) Stop()  { c.StopEngine() }
func (c *Car) Speed() int {
    if !c.running { return 0 }
    return c.topSpeed * c.rpm / 6000  // simplified speed calc
}

// === Motorcycle (composition + interface implementation) ===
type Motorcycle struct {
    *Engine
    brand    string
    topSpeed int
}

func NewMotorcycle(brand string, topSpeed int) *Motorcycle {
    return &Motorcycle{
        Engine:   NewEngine(),
        brand:    brand,
        topSpeed: topSpeed,
    }
}

func (m *Motorcycle) Start() { m.StartEngine() }
func (m *Motorcycle) Stop()  { m.StopEngine() }
func (m *Motorcycle) Speed() int {
    if !m.running { return 0 }
    return m.topSpeed * m.rpm / 6000
}

// === Garage (uses Vehicle abstraction) ===
type Garage struct {
    vehicles []Vehicle
}

func NewGarage() *Garage { return &Garage{} }

func (g *Garage) Park(v Vehicle) {
    g.vehicles = append(g.vehicles, v)
}

func (g *Garage) StartAll() {
    for _, v := range g.vehicles {
        v.Start()
    }
}
```

```go
package main

import "yourmodule/vehicle"

func main() {
    garage := vehicle.NewGarage()
    garage.Park(vehicle.NewCar("Honda", 180, 4))
    garage.Park(vehicle.NewMotorcycle("Yamaha", 250))
    garage.StartAll()  // starts both — polymorphic!
}
```

**Key design decisions to discuss in an interview:**
- `Engine` is embedded, not inherited — composition, not inheritance.
- `Car` and `Motorcycle` implement `Vehicle` explicitly — this gives polymorphism.
- `Garage` depends on `Vehicle` interface — it doesn't know about Car or Motorcycle.
- `Engine` methods are named `StartEngine`/`StopEngine` to avoid shadowing confusion.
</details>

---

## Common Mistakes
- Trying to use embedding as if it were Java inheritance — overriding doesn't work polymorphically.
- Embedding a struct by value when you need to share its state (use pointer embedding `*Engine`).
- Creating deep embedding chains (A embeds B embeds C embeds D) — this is just inheritance in disguise; prefer composition with explicit fields.
- Forgetting that embedded interface fields must be initialized before use (nil pointer panic).

## Checklist Before Moving On
- [ ] Understand that embedding = composition (has-a), not inheritance (is-a)
- [ ] Know the difference between Java's virtual dispatch and Go's method shadowing
- [ ] Can embed a struct to reuse code AND implement an interface for polymorphism
- [ ] Know when to use embedding vs. interface vs. explicit field
- [ ] Solved the Vehicle Hierarchy exercise
