# Day 12 - Structural Patterns: Decorator & Proxy

## Topic
**Decorator** (add behavior without modifying the original) and **Proxy** (control access to an object). Both use composition with an embedded interface.

---

## Why It Matters
- Decorator is the pattern for extending functionality without inheritance — core to OCP.
- Proxy appears in caching, access control, lazy loading, and logging — all common LLD requirements.
- Both are elegantly expressed in Go via interface embedding.

---

## 1. Decorator Pattern

**Definition:** Attach additional responsibilities to an object dynamically, without modifying its structure. Decorators "wrap" the original object.

### When to Use
- You want to add behavior (logging, caching, compression, validation) to an object without changing its code.
- You want to stack behaviors (e.g., logging + caching + compression) in any order.
- You want to avoid subclassing for each combination of behaviors.

### Go Implementation (Interface Embedding)
The Go idiom: embed an interface in a struct, wrap the original, call through with added behavior.

```go
// === Component interface (the abstraction) ===
type Coffee interface {
    Cost() float64
    Description() string
}

// === Concrete component ===
type SimpleCoffee struct{}
func (c *SimpleCoffee) Cost() float64       { return 5.0 }
func (c *SimpleCoffee) Description() string  { return "Simple coffee" }

// === Base decorator (embeds the interface) ===
type CoffeeDecorator struct {
    coffee Coffee  // embedded interface — holds either original or another decorator
}

// === Concrete decorators ===
type MilkDecorator struct {
    CoffeeDecorator  // embed the base
}

func NewMilkDecorator(c Coffee) *MilkDecorator {
    return &MilkDecorator{CoffeeDecorator{coffee: c}}
}

func (d *MilkDecorator) Cost() float64 {
    return d.coffee.Cost() + 1.5  // add milk cost
}
func (d *MilkDecorator) Description() string {
    return d.coffee.Description() + ", milk"
}

type SugarDecorator struct {
    CoffeeDecorator
}

func NewSugarDecorator(c Coffee) *SugarDecorator {
    return &SugarDecorator{CoffeeDecorator{coffee: c}}
}

func (d *SugarDecorator) Cost() float64 {
    return d.coffee.Cost() + 0.5
}
func (d *SugarDecorator) Description() string {
    return d.coffee.Description() + ", sugar"
}

type WhippedCreamDecorator struct {
    CoffeeDecorator
}

func NewWhippedCreamDecorator(c Coffee) *WhippedCreamDecorator {
    return &WhippedCreamDecorator{CoffeeDecorator{coffee: c}}
}

func (d *WhippedCreamDecorator) Cost() float64 {
    return d.coffee.Cost() + 2.0
}
func (d *WhippedCreamDecorator) Description() string {
    return d.coffee.Description() + ", whipped cream"
}

// Usage — stack decorators in any order:
func main() {
    // Simple coffee
    coffee := &SimpleCoffee{}
    fmt.Printf("%s: $%.2f\n", coffee.Description(), coffee.Cost())
    // "Simple coffee: $5.00"

    // Coffee + milk + sugar
    coffee = NewSugarDecorator(NewMilkDecorator(&SimpleCoffee{}))
    fmt.Printf("%s: $%.2f\n", coffee.Description(), coffee.Cost())
    // "Simple coffee, milk, sugar: $7.00"

    // Coffee + milk + sugar + whipped cream
    coffee = NewWhippedCreamDecorator(
        NewSugarDecorator(
            NewMilkDecorator(&SimpleCoffee{})))
    fmt.Printf("%s: $%.2f\n", coffee.Description(), coffee.Cost())
    // "Simple coffee, milk, sugar, whipped cream: $9.00"
}
```

**Key insight:** Each decorator wraps another `Coffee` (original or decorated). Calling `Cost()` chains through all layers. Order can be changed freely. No modification to `SimpleCoffee`.

### Decorator for Cross-Cutting Concerns
The most common LLD use: add logging/caching/retry to a service:

```go
type DataService interface {
    GetData(key string) (string, error)
}

// Original service
type APIService struct{}
func (a *APIService) GetData(key string) (string, error) {
    // make HTTP call
    return "data", nil
}

// Logging decorator
type LoggingDecorator struct {
    inner DataService
}

func (d *LoggingDecorator) GetData(key string) (string, error) {
    fmt.Printf("[LOG] GetData(%s)\n", key)
    result, err := d.inner.GetData(key)
    if err != nil {
        fmt.Printf("[LOG] Error: %v\n", err)
    } else {
        fmt.Printf("[LOG] Success\n")
    }
    return result, err
}

// Caching decorator
type CachingDecorator struct {
    inner  DataService
    cache  map[string]string
}

func (d *CachingDecorator) GetData(key string) (string, error) {
    if v, ok := d.cache[key]; ok {
        fmt.Println("[CACHE] Hit")
        return v, nil
    }
    result, err := d.inner.GetData(key)
    if err == nil {
        d.cache[key] = result
    }
    return result, err
}
```

---

## 2. Proxy Pattern

**Definition:** Provide a surrogate or placeholder for another object to control access to it.

### When to Use
- **Virtual proxy:** lazy initialization (create expensive object only when needed).
- **Protection proxy:** access control (check permissions before calling).
- **Caching proxy:** return cached results instead of calling the real object.
- **Logging proxy:** log all calls to the real object.
- **Remote proxy:** represent a remote object locally (RPC stub).

### Go Implementation
A proxy implements the same interface as the real object, intercepts calls, and forwards to the real object (possibly with added logic).

```go
// === Subject interface ===
type Document interface {
    Display()
}

// === Real subject (expensive to create) ===
type RealDocument struct {
    filename string
    content  string
}

func NewRealDocument(filename string) *RealDocument {
    fmt.Printf("Loading document %s from disk (expensive!)...\n", filename)
    // simulate expensive load
    content := "content of " + filename
    return &RealDocument{filename: filename, content: content}
}

func (d *RealDocument) Display() {
    fmt.Printf("Displaying %s: %s\n", d.filename, d.content)
}

// === Virtual Proxy: lazy loading ===
type DocumentProxy struct {
    filename  string
    realDoc   *RealDocument  // nil until first access
}

func NewDocumentProxy(filename string) *DocumentProxy {
    return &DocumentProxy{filename: filename}  // doesn't load yet!
}

func (p *DocumentProxy) Display() {
    if p.realDoc == nil {
        p.realDoc = NewRealDocument(p.filename)  // lazy load on first use
    }
    p.realDoc.Display()
}

// === Protection Proxy: access control ===
type ProtectedDocumentProxy struct {
    realDoc   *RealDocument
    allowedUsers map[string]bool
    currentUser string
}

func NewProtectedDocumentProxy(doc *RealDocument, allowed map[string]bool, user string) *ProtectedDocumentProxy {
    return &ProtectedDocumentProxy{
        realDoc:       doc,
        allowedUsers:  allowed,
        currentUser:   user,
    }
}

func (p *ProtectedDocumentProxy) Display() {
    if !p.allowedUsers[p.currentUser] {
        fmt.Printf("Access denied for user %s\n", p.currentUser)
        return
    }
    p.realDoc.Display()
}

// Usage:
func main() {
    // Virtual proxy — document not loaded until Display() is called
    doc := NewDocumentProxy("report.pdf")
    fmt.Println("Proxy created, document not loaded yet")
    doc.Display()  // loads now
    doc.Display()  // already loaded, no reload

    // Protection proxy — access control
    realDoc := &RealDocument{filename: "secret.txt", content: "top secret"}
    allowedUsers := map[string]bool{"alice": true, "bob": false}
    proxy := NewProtectedDocumentProxy(realDoc, allowedUsers, "alice")
    proxy.Display()  // allowed
    proxy2 := NewProtectedDocumentProxy(realDoc, allowedUsers, "bob")
    proxy2.Display()  // denied
}
```

### Decorator vs. Proxy
| Aspect | Decorator | Proxy |
|--------|-----------|-------|
| Purpose | Add behavior | Control access |
| Lifetime | Wraps an existing object | May create/manage the real object |
| Knowledge | Knows it's wrapping something | May hide the real object's existence |
| Example | Logging + caching on a service | Lazy load, access control |

---

## Exercise: Design an Image Loading System

**Requirements:**
1. A `Image` interface with `Display()`.
2. A `RealImage` that loads from disk (simulated expensive operation) on construction.
3. A **Proxy** `ImageProxy` that defers loading until first `Display()` (lazy loading).
4. A **Proxy** `AccessControlProxy` that checks user permissions before displaying.
5. A **Decorator** `WatermarkDecorator` that adds a watermark when displaying.
6. A **Decorator** `LoggingDecorator` that logs each display call.
7. Stack decorators on a proxy: `LoggingDecorator(WatermarkDecorator(ImageProxy))`.

<details>
<summary>Reference Solution</summary>

```go
package image

import "fmt"

// === Component interface ===
type Image interface {
    Display()
}

// === Real subject ===
type RealImage struct {
    filename string
    content  string
}

func NewRealImage(filename string) *RealImage {
    fmt.Printf("[RealImage] Loading %s from disk...\n", filename)
    return &RealImage{filename: filename, content: "image data for " + filename}
}

func (i *RealImage) Display() {
    fmt.Printf("[RealImage] Displaying %s\n", i.filename)
}

// === Virtual Proxy: lazy loading ===
type ImageProxy struct {
    filename string
    real     *RealImage
}

func NewImageProxy(filename string) *ImageProxy {
    return &ImageProxy{filename: filename}
}

func (p *ImageProxy) Display() {
    if p.real == nil {
        p.real = NewRealImage(p.filename)
    }
    p.real.Display()
}

// === Protection Proxy: access control ===
type AccessControlProxy struct {
    image    Image  // wrap any Image (real or proxy)
    allowed  map[string]bool
    user     string
}

func NewAccessControlProxy(img Image, allowed map[string]bool, user string) *AccessControlProxy {
    return &AccessControlProxy{image: img, allowed: allowed, user: user}
}

func (p *AccessControlProxy) Display() {
    if !p.allowed[p.user] {
        fmt.Printf("[AccessControl] Denied for %s\n", p.user)
        return
    }
    p.image.Display()
}

// === Decorator: watermark ===
type WatermarkDecorator struct {
    image Image
}

func NewWatermarkDecorator(img Image) *WatermarkDecorator {
    return &WatermarkDecorator{image: img}
}

func (d *WatermarkDecorator) Display() {
    d.image.Display()
    fmt.Println("[Watermark] © 2024 My Company")
}

// === Decorator: logging ===
type LoggingDecorator struct {
    image Image
}

func NewLoggingDecorator(img Image) *LoggingDecorator {
    return &LoggingDecorator{image: img}
}

func (d *LoggingDecorator) Display() {
    fmt.Println("[LOG] Display called")
    d.image.Display()
    fmt.Println("[LOG] Display finished")
}
```

```go
package main

import "yourmodule/image"

func main() {
    // Just a proxy (lazy load)
    img := image.NewImageProxy("photo.jpg")
    img.Display()  // loads on first call, displays

    // Proxy + decorators stacked
    allowed := map[string]bool{"alice": true}
    protected := image.NewAccessControlProxy(image.NewImageProxy("secret.png"), allowed, "alice")
    watermarked := image.NewWatermarkDecorator(protected)
    logged := image.NewLoggingDecorator(watermarked)
    logged.Display()
    // Output:
    // [LOG] Display called
    // [RealImage] Loading secret.png from disk...
    // [RealImage] Displaying secret.png
    // [Watermark] © 2024 My Company
    // [LOG] Display finished
}
```

**Design decisions:**
- `ImageProxy` defers loading — the real image is only created on first `Display()`.
- `AccessControlProxy` wraps any `Image` (real or proxy) — composable.
- Decorators wrap any `Image` — they stack freely.
- The final composition `Logging(Watermark(AccessControl(Proxy)))` is built at construction time.
</details>

---

## Common Mistakes
- Decorator that modifies the original object — it should only wrap and add behavior.
- Proxy that doesn't implement the same interface as the real subject — then it's not transparent.
- Forgetting that decorators and proxies both use composition with an interface — the pattern is structurally identical; intent differs.
- Not stacking decorators — the power is in composition (logging + caching + retry).

## Checklist Before Moving On
- [ ] Can implement a Decorator using interface embedding
- [ ] Can implement a Proxy for lazy loading and access control
- [ ] Understand the difference between Decorator (add behavior) and Proxy (control access)
- [ ] Solved the Image Loading System exercise
