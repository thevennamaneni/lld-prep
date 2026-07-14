# Day 9 - Creational Patterns: Abstract Factory & Builder

## Topic
**Abstract Factory** (families of related objects) and **Builder** (construct complex objects step-by-step). These handle more sophisticated creation scenarios than Factory Method.

---

## Why It Matters
- Abstract Factory appears when an LLD problem has "families" of related objects (e.g., UI themes: light/dark buttons, light/dark text fields).
- Builder is essential for constructing objects with many optional fields — far cleaner than telescoping constructors.
- Both are high-frequency patterns in FAANG LLD rounds.

---

## 1. Abstract Factory

**Definition:** Provide an interface for creating **families of related or dependent objects** without specifying their concrete classes.

### When to Use
- You need to create a *set* of related objects (e.g., a UI theme: Button + TextField + Dialog).
- The objects must be consistent (all "light" or all "dark").
- You want to swap the entire family at once.

### Example: Cross-Platform UI Kit
```go
// === Abstract products (interfaces) ===
type Button interface {
    Render() string
}
type TextField interface {
    Render() string
}

// === Concrete products: Light theme ===
type LightButton struct{}
func (b *LightButton) Render() string { return "[Light Button]" }

type LightTextField struct{}
func (t *LightTextField) Render() string { return "[Light TextField]" }

// === Concrete products: Dark theme ===
type DarkButton struct{}
func (b *DarkButton) Render() string { return "[Dark Button]" }

type DarkTextField struct{}
func (t *DarkTextField) Render() string { return "[Dark TextField]" }

// === Abstract factory (interface) ===
type UIFactory interface {
    CreateButton() Button
    CreateTextField() TextField
}

// === Concrete factories ===
type LightUIFactory struct{}
func (f *LightUIFactory) CreateButton() Button     { return &LightButton{} }
func (f *LightUIFactory) CreateTextField() TextField { return &LightTextField{} }

type DarkUIFactory struct{}
func (f *DarkUIFactory) CreateButton() Button     { return &DarkButton{} }
func (f *DarkUIFactory) CreateTextField() TextField { return &DarkTextField{} }

// === Client: depends on abstract factory ===
type Application struct {
    factory UIFactory
}

func NewApplication(factory UIFactory) *Application {
    return &Application{factory: factory}
}

func (a *Application) RenderUI() {
    button := a.factory.CreateButton()
    textField := a.factory.CreateTextField()
    fmt.Println(button.Render())
    fmt.Println(textField.Render())
}

// Usage:
func main() {
    // Light theme:
    lightApp := NewApplication(&LightUIFactory{})
    lightApp.RenderUI()
    // Output: [Light Button], [Light TextField]

    // Dark theme:
    darkApp := NewApplication(&DarkUIFactory{})
    darkApp.RenderUI()
    // Output: [Dark Button], [Dark TextField]
}
```

**Key insight:** The `Application` doesn't know whether it's rendering light or dark — it just calls `factory.CreateButton()`. Swapping themes = swapping the factory. **All products from one factory are consistent.**

### Abstract Factory vs. Factory Method
| Aspect | Factory Method | Abstract Factory |
|--------|---------------|-----------------|
| Creates | One product | A family of related products |
| Mechanism | Single method returning a product | Multiple methods, each returning a product |
| Use case | One type, multiple implementations | Multiple related types, multiple families |

---

## 2. Builder Pattern

**Definition:** Separate the construction of a complex object from its representation, allowing the same construction process to create different representations.

### The Problem: Telescoping Constructors
When a struct has many optional fields, you end up with:
```go
// BAD: combinatorial explosion of constructors
func NewPizza() *Pizza
func NewPizzaWithCheese(cheese string) *Pizza
func NewPizzaWithCheeseAndSauce(cheese, sauce string) *Pizza
func NewPizzaWithCheeseAndSauceAndToppings(cheese, sauce string, toppings []string) *Pizza
func NewPizzaWithEverything(size int, cheese, sauce string, toppings []string, crust string, ...) *Pizza
```

### The Builder Solution
```go
type Pizza struct {
    size      int
    cheese    string
    sauce     string
    toppings  []string
    crust     string
    stuffed    bool
}

type PizzaBuilder struct {
    pizza *Pizza
}

func NewPizzaBuilder() *PizzaBuilder {
    return &PizzaBuilder{pizza: &Pizza{}}
}

// Each method returns the builder for chaining (fluent API)
func (b *PizzaBuilder) Size(size int) *PizzaBuilder {
    b.pizza.size = size
    return b
}

func (b *PizzaBuilder) Cheese(cheese string) *PizzaBuilder {
    b.pizza.cheese = cheese
    return b
}

func (b *PizzaBuilder) Sauce(sauce string) *PizzaBuilder {
    b.pizza.sauce = sauce
    return b
}

func (b *PizzaBuilder) AddTopping(topping string) *PizzaBuilder {
    b.pizza.toppings = append(b.pizza.toppings, topping)
    return b
}

func (b *PizzaBuilder) Crust(crust string) *PizzaBuilder {
    b.pizza.crust = crust
    return b
}

func (b *PizzaBuilder) Stuffed(stuffed bool) *PizzaBuilder {
    b.pizza.stuffed = stuffed
    return b
}

// Build() validates and returns the final object
func (b *PizzaBuilder) Build() (*Pizza, error) {
    if b.pizza.size == 0 {
        return nil, errors.New("size is required")
    }
    if b.pizza.crust == "" {
        b.pizza.crust = "regular"  // default
    }
    return b.pizza, nil
}

// Usage (fluent/chained):
func main() {
    pizza, err := NewPizzaBuilder().
        Size(12).
        Cheese("mozzarella").
        Sauce("tomato").
        AddTopping("pepperoni").
        AddTopping("olives").
        Crust("thin").
        Stuffed(false).
        Build()
    if err != nil { log.Fatal(err) }
    fmt.Printf("%+v\n", pizza)
}
```

### The Functional Options Pattern (Go-Idiomatic Builder)
Go has an even more idiomatic alternative — **functional options**:

```go
type Pizza struct {
    size     int
    cheese   string
    sauce    string
    toppings []string
    crust    string
}

type PizzaOption func(*Pizza)

func WithCheese(cheese string) PizzaOption {
    return func(p *Pizza) { p.cheese = cheese }
}
func WithSauce(sauce string) PizzaOption {
    return func(p *Pizza) { p.sauce = sauce }
}
func WithToppings(toppings ...string) PizzaOption {
    return func(p *Pizza) { p.toppings = append(p.toppings, toppings...) }
}
func WithCrust(crust string) PizzaOption {
    return func(p *Pizza) { p.crust = crust }
}

func NewPizza(size int, opts ...PizzaOption) *Pizza {
    p := &Pizza{size: size, crust: "regular"}  // defaults
    for _, opt := range opts {
        opt(p)
    }
    return p
}

// Usage:
pizza := NewPizza(12,
    WithCheese("mozzarella"),
    WithSauce("tomato"),
    WithToppings("pepperoni", "olives"),
    WithCrust("thin"),
)
```

**Functional options vs. Builder:**
- Functional options: more idiomatic Go, concise, no extra builder type.
- Builder: better for complex validation, multi-step construction, or when steps have ordering.
- **In LLD interviews, either is acceptable.** Mention both; pick based on complexity.

---

## Exercise: Design a Computer Configuration System

**Requirements:**
1. A `Computer` struct with: CPU, RAM (GB), storage (GB), GPU (optional), monitor (optional), and OS.
2. Use the **Builder pattern** to construct a `Computer` step-by-step with validation (CPU and RAM are required; storage must be > 0; RAM must be >= 4).
3. Also implement the **functional options** version for comparison.
4. Create an **Abstract Factory** for `OfficeComputerFactory` (basic CPU, no GPU) and `GamingComputerFactory` (fast CPU, GPU included).
5. Each factory produces a pre-configured `Computer` using the builder.

<details>
<summary>Reference Solution</summary>

```go
package computer

import "errors"

// === Product ===
type Computer struct {
    cpu     string
    ramGB   int
    storage int
    gpu     string
    monitor string
    os      string
}

// === Builder ===
type ComputerBuilder struct {
    computer *Computer
}

func NewComputerBuilder() *ComputerBuilder {
    return &ComputerBuilder{computer: &Computer{}}
}

func (b *ComputerBuilder) CPU(cpu string) *ComputerBuilder {
    b.computer.cpu = cpu
    return b
}
func (b *ComputerBuilder) RAM(gb int) *ComputerBuilder {
    b.computer.ramGB = gb
    return b
}
func (b *ComputerBuilder) Storage(gb int) *ComputerBuilder {
    b.computer.storage = gb
    return b
}
func (b *ComputerBuilder) GPU(gpu string) *ComputerBuilder {
    b.computer.gpu = gpu
    return b
}
func (b *ComputerBuilder) Monitor(monitor string) *ComputerBuilder {
    b.computer.monitor = monitor
    return b
}
func (b *ComputerBuilder) OS(os string) *ComputerBuilder {
    b.computer.os = os
    return b
}

func (b *ComputerBuilder) Build() (*Computer, error) {
    if b.computer.cpu == "" {
        return nil, errors.New("CPU is required")
    }
    if b.computer.ramGB < 4 {
        return nil, errors.New("RAM must be at least 4GB")
    }
    if b.computer.storage <= 0 {
        return nil, errors.New("storage must be positive")
    }
    if b.computer.os == "" {
        b.computer.os = "Linux"  // default
    }
    return b.computer, nil
}

// === Functional Options version ===
type Option func(*Computer)

func WithCPU(cpu string) Option         { return func(c *Computer) { c.cpu = cpu } }
func WithRAM(gb int) Option             { return func(c *Computer) { c.ramGB = gb } }
func WithStorage(gb int) Option          { return func(c *Computer) { c.storage = gb } }
func WithGPU(gpu string) Option          { return func(c *Computer) { c.gpu = gpu } }
func WithMonitor(monitor string) Option  { return func(c *Computer) { c.monitor = monitor } }
func WithOS(os string) Option           { return func(c *Computer) { c.os = os } }

func NewComputer(opts ...Option) (*Computer, error) {
    c := &Computer{os: "Linux"}
    for _, opt := range opts { opt(c) }
    if c.cpu == "" { return nil, errors.New("CPU is required") }
    if c.ramGB < 4 { return nil, errors.New("RAM must be at least 4GB") }
    if c.storage <= 0 { return nil, errors.New("storage must be positive") }
    return c, nil
}

// === Abstract Factory ===
type ComputerFactory interface {
    CreateComputer() (*Computer, error)
}

type OfficeComputerFactory struct{}
func (f *OfficeComputerFactory) CreateComputer() (*Computer, error) {
    return NewComputerBuilder().
        CPU("i3").
        RAM(8).
        Storage(256).
        OS("Windows").
        Build()
}

type GamingComputerFactory struct{}
func (f *GamingComputerFactory) CreateComputer() (*Computer, error) {
    return NewComputerBuilder().
        CPU("i9").
        RAM(32).
        Storage(2000).
        GPU("RTX 4090").
        Monitor("4K 144Hz").
        OS("Windows").
        Build()
}
```

```go
package main

import "yourmodule/computer"

func main() {
    // Office computer via abstract factory
    officeFactory := &computer.OfficeComputerFactory{}
    officePC, _ := officeFactory.CreateComputer()

    // Gaming computer via abstract factory
    gamingFactory := &computer.GamingComputerFactory{}
    gamingPC, _ := gamingFactory.CreateComputer()

    // Custom computer via builder
    customPC, _ := computer.NewComputerBuilder().
        CPU("Ryzen 7").
        RAM(16).
        Storage(1000).
        GPU("RTX 3070").
        OS("Ubuntu").
        Build()
}
```

**Design decisions:**
- Builder handles validation and defaults.
- Abstract Factory uses the Builder internally — factories are "presets."
- Functional options provide an alternative API for users who prefer it.
</details>

---

## Common Mistakes
- Confusing Abstract Factory with Factory Method — Abstract Factory creates *families*, Factory Method creates *one product*.
- Builder without validation in `Build()` — allows invalid objects. Always validate.
- Builder methods not returning `*Builder` — breaks chaining. Always `return b`.
- Overusing Builder for simple 2-3 field structs — use it when there are many optional fields.

## Checklist Before Moving On
- [ ] Can implement Abstract Factory with a family of related products
- [ ] Can implement Builder with fluent chaining and validation
- [ ] Can implement the functional options pattern
- [ ] Understand when to use Builder vs. functional options
- [ ] Solved the Computer Configuration exercise
