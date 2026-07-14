# Day 17 - Behavioral Patterns: Iterator, Template Method & Chain of Responsibility

## Topic
**Iterator** (traverse collections uniformly), **Template Method** (define algorithm skeleton, defer steps), and **Chain of Responsibility** (pass requests along a chain of handlers).

---

## Why It Matters
- Iterator is built into Go's `range` and `container/list` — understanding it helps you design custom collections.
- Template Method is essential for frameworks where you define the "what" and users provide the "how."
- Chain of Responsibility appears in middleware, logging pipelines, and request processing — very common in LLD.

---

## 1. Iterator Pattern

**Definition:** Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.

### When to Use
- Custom collections (trees, graphs, custom lists).
- Multiple traversal orders (in-order, pre-order, level-order for a tree).
- When you want to decouple collection from traversal.

### Go Implementation
Go doesn't have built-in iterator interfaces like Java's `Iterable`. The idiomatic Go approach is a **callback-based iterator** (using a function passed to `ForEach`):

```go
// === Custom collection ===
type Playlist struct {
    songs []string
}

func NewPlaylist(songs ...string) *Playlist {
    return &Playlist{songs: songs}
}

// Idiomatic Go iterator: callback-based
func (p *Playlist) ForEach(fn func(index int, song string) bool) {
    for i, song := range p.songs {
        if !fn(i, song) {
            break  // caller can stop iteration by returning false
        }
    }
}

// Alternative: channel-based iterator (for concurrent use)
func (p *Playlist) Iterate() <-chan string {
    ch := make(chan string)
    go func() {
        defer close(ch)
        for _, song := range p.songs {
            ch <- song
        }
    }()
    return ch
}

// Usage:
func main() {
    playlist := NewPlaylist("Song A", "Song B", "Song C")

    // Callback-based:
    playlist.ForEach(func(i int, song string) bool {
        fmt.Printf("%d: %s\n", i, song)
        return true  // continue
    })

    // Channel-based:
    for song := range playlist.Iterate() {
        fmt.Println("Playing:", song)
    }
}
```

### Iterator Interface (Java-style, for interview familiarity)
If an interviewer expects a Java-style iterator, you can define one:
```go
type Iterator interface {
    HasNext() bool
    Next() any
}

type PlaylistIterator struct {
    playlist *Playlist
    index    int
}

func (p *Playlist) Iterator() Iterator {
    return &PlaylistIterator{playlist: p}
}

func (it *PlaylistIterator) HasNext() bool {
    return it.index < len(it.playlist.songs)
}

func (it *PlaylistIterator) Next() any {
    song := it.playlist.songs[it.index]
    it.index++
    return song
}
```

---

## 2. Template Method Pattern

**Definition:** Define the skeleton of an algorithm in a method, deferring some steps to subclasses. Template Method lets subclasses redefine parts of an algorithm without changing its structure.

### The Go Challenge
Go has no inheritance and no abstract methods. The workaround:
1. Define a struct with the algorithm skeleton (concrete methods).
2. Use a "hook" interface for the variable steps.
3. Embed the hook interface in the struct; subclasses set it.

### Go Implementation
```go
// === Hook interface (the variable steps) ===
type DataProcessorHooks interface {
    ReadData() string
    ProcessData(raw string) string
    WriteData(processed string)
}

// === Template (the fixed skeleton) ===
type DataProcessor struct {
    hooks DataProcessorHooks  // the variable parts
}

func NewDataProcessor(hooks DataProcessorHooks) *DataProcessor {
    return &DataProcessor{hooks: hooks}
}

// Template method: defines the skeleton (fixed)
func (p *DataProcessor) Execute() {
    raw := p.hooks.ReadData()           // Step 1 (variable)
    processed := p.hooks.ProcessData(raw) // Step 2 (variable)
    p.hooks.WriteData(processed)         // Step 3 (variable)
    fmt.Println("Pipeline complete")
}

// === Concrete implementations (the "subclasses") ===
type CSVProcessor struct{}

func (c *CSVProcessor) ReadData() string  { return "name,age\nAlice,30" }
func (c *CSVProcessor) ProcessData(raw string) string {
    return "Processed CSV: " + raw
}
func (c *CSVProcessor) WriteData(data string) {
    fmt.Println("Writing CSV output:", data)
}

type JSONProcessor struct{}

func (j *JSONProcessor) ReadData() string  { return `{"name":"Bob","age":25}` }
func (j *JSONProcessor) ProcessData(raw string) string {
    return "Processed JSON: " + raw
}
func (j *JSONProcessor) WriteData(data string) {
    fmt.Println("Writing JSON output:", data)
}

// Usage:
func main() {
    csvProcessor := NewDataProcessor(&CSVProcessor{})
    csvProcessor.Execute()  // runs ReadCSV → ProcessCSV → WriteCSV

    jsonProcessor := NewDataProcessor(&JSONProcessor{})
    jsonProcessor.Execute()  // runs ReadJSON → ProcessJSON → WriteJSON
}
```

**Key insight:** `Execute()` is the template — the skeleton is fixed (read → process → write). The variable steps are provided by the hooks. Adding a new processor (e.g., `XMLProcessor`) requires no changes to `DataProcessor`.

---

## 3. Chain of Responsibility Pattern

**Definition:** Pass a request along a chain of handlers. Each handler decides to process the request or pass it to the next handler.

### When to Use
- Middleware pipelines (authenticate → validate → log → handle).
- Logging (debug → info → error → critical, each decides to handle).
- Support escalation (Level 1 → Level 2 → Level 3).
- Request processing (CORS → Auth → RateLimit → BusinessLogic).

### Go Implementation
```go
// === Handler interface ===
type Handler interface {
    SetNext(handler Handler) Handler
    Handle(request string) string
}

// === Base handler (for chaining) ===
type BaseHandler struct {
    next Handler
}

func (b *BaseHandler) SetNext(h Handler) Handler {
    b.next = h
    return h  // return for fluent chaining: a.SetNext(b).SetNext(c)
}

// === Concrete handlers ===
type AuthHandler struct {
    BaseHandler
}

func (h *AuthHandler) Handle(request string) string {
    if !isAuthorized(request) {
        return "401 Unauthorized"
    }
    fmt.Println("[Auth] Authorized")
    if h.next != nil {
        return h.next.Handle(request)
    }
    return "OK"
}

type ValidationHandler struct {
    BaseHandler
}

func (h *ValidationHandler) Handle(request string) string {
    if !isValid(request) {
        return "400 Bad Request"
    }
    fmt.Println("[Validation] Valid")
    if h.next != nil {
        return h.next.Handle(request)
    }
    return "OK"
}

type LoggingHandler struct {
    BaseHandler
}

func (h *LoggingHandler) Handle(request string) string {
    fmt.Printf("[Log] Processing: %s\n", request)
    if h.next != nil {
        return h.next.Handle(request)
    }
    return "OK"
}

type BusinessLogicHandler struct {
    BaseHandler
}

func (h *BusinessLogicHandler) Handle(request string) string {
    fmt.Println("[Business] Processing request")
    return "200 OK"
}

// Helpers (simplified)
func isAuthorized(req string) bool { return true }
func isValid(req string) bool      { return true }

// Usage:
func main() {
    auth := &AuthHandler{}
    validation := &ValidationHandler{}
    logging := &LoggingHandler{}
    business := &BusinessLogicHandler{}

    // Build the chain:
    auth.SetNext(validation)
    validation.SetNext(logging)
    logging.SetNext(business)

    result := auth.Handle("user request")
    fmt.Println("Result:", result)
    // [Log] Processing: user request
    // [Auth] Authorized
    // [Validation] Valid
    // [Business] Processing request
    // Result: 200 OK
}
```

**Key insight:** Each handler knows only about the next handler. The order of the chain determines the processing pipeline. Adding a new handler (e.g., `RateLimitHandler`) requires no changes to existing handlers.

### Middleware in Go (Real-World Chain of Responsibility)
Go's HTTP middleware is a real-world CoR pattern:
```go
func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        log.Printf("Request: %s %s", r.Method, r.URL.Path)
        next.ServeHTTP(w, r)
    })
}

func Auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Header.Get("Authorization") == "" {
            http.Error(w, "Unauthorized", 401)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// Chain: Logger → Auth → finalHandler
http.Handle("/", Logger(Auth(finalHandler)))
```

---

## Exercise: Design a Customer Support Ticket System

**Requirements:**
1. Tickets have a priority: `Low`, `Medium`, `High`, `Critical`.
2. Use **Chain of Responsibility**: Level 1 → Level 2 → Level 3 → Manager.
   - Level 1 handles `Low`, `Medium`.
   - Level 2 handles `High`.
   - Level 3 handles `Critical`.
   - Manager handles anything unhandled (escalation).
3. Use **Template Method** for ticket processing: `Classify → Assign → Resolve → Close`.
4. Each support level has different classify/resolve implementations.
5. Demonstrate: create tickets of different priorities, show they're routed correctly.

<details>
<summary>Reference Solution</summary>

```go
package support

import "fmt"

// === Data ===
type Priority int
const (
    Low Priority = iota
    Medium
    High
    Critical
)
func (p Priority) String() string {
    return [...]string{"Low", "Medium", "High", "Critical"}[p]
}

type Ticket struct {
    id       int
    subject  string
    priority Priority
}

// === Chain of Responsibility ===
type SupportHandler interface {
    SetNext(handler SupportHandler) SupportHandler
    Handle(ticket *Ticket) string
}

type BaseHandler struct {
    next SupportHandler
}

func (b *BaseHandler) SetNext(h SupportHandler) SupportHandler {
    b.next = h
    return h
}

type Level1Handler struct {
    BaseHandler
    canHandle []Priority
}

func NewLevel1() *Level1Handler {
    return &Level1Handler{canHandle: []Priority{Low, Medium}}
}

func (h *Level1Handler) Handle(t *Ticket) string {
    for _, p := range h.canHandle {
        if t.priority == p {
            return fmt.Sprintf("[L1] Resolved ticket #%d (%s)", t.id, t.priority)
        }
    }
    if h.next != nil {
        return h.next.Handle(t)
    }
    return fmt.Sprintf("[L1] Cannot handle ticket #%d", t.id)
}

type Level2Handler struct {
    BaseHandler
}
func NewLevel2() *Level2Handler { return &Level2Handler{} }
func (h *Level2Handler) Handle(t *Ticket) string {
    if t.priority == High {
        return fmt.Sprintf("[L2] Resolved ticket #%d (%s)", t.id, t.priority)
    }
    if h.next != nil {
        return h.next.Handle(t)
    }
    return fmt.Sprintf("[L2] Cannot handle ticket #%d", t.id)
}

type Level3Handler struct {
    BaseHandler
}
func NewLevel3() *Level3Handler { return &Level3Handler{} }
func (h *Level3Handler) Handle(t *Ticket) string {
    if t.priority == Critical {
        return fmt.Sprintf("[L3] Resolved ticket #%d (%s)", t.id, t.priority)
    }
    if h.next != nil {
        return h.next.Handle(t)
    }
    return fmt.Sprintf("[L3] Cannot handle ticket #%d", t.id)
}

type ManagerHandler struct {
    BaseHandler
}
func NewManager() *ManagerHandler { return &ManagerHandler{} }
func (h *ManagerHandler) Handle(t *Ticket) string {
    return fmt.Sprintf("[Manager] Escalated ticket #%d (%s) for manual review", t.id, t.priority)
}

// === Template Method for ticket processing ===
type TicketProcessorHooks interface {
    Classify(t *Ticket)
    Assign(t *Ticket) string
    Resolve(t *Ticket) string
}

type TicketProcessor struct {
    hooks TicketProcessorHooks
}

func NewTicketProcessor(hooks TicketProcessorHooks) *TicketProcessor {
    return &TicketProcessor{hooks: hooks}
}

// Template method (skeleton):
func (p *TicketProcessor) Process(t *Ticket) string {
    p.hooks.Classify(t)               // Step 1: classify
    assignee := p.hooks.Assign(t)     // Step 2: assign
    result := p.hooks.Resolve(t)     // Step 3: resolve
    fmt.Printf("Ticket #%d closed by %s\n", t.id, assignee)
    return result
}

// === Concrete processors ===
type StandardProcessor struct{}
func (s *StandardProcessor) Classify(t *Ticket) { fmt.Printf("Classifying #%d...\n", t.id) }
func (s *StandardProcessor) Assign(t *Ticket) string { return "Standard Team" }
func (s *StandardProcessor) Resolve(t *Ticket) string { return "Resolved via standard process" }

type PriorityProcessor struct{}
func (p *PriorityProcessor) Classify(t *Ticket) { fmt.Printf("Urgent classification for #%d!\n", t.id) }
func (p *PriorityProcessor) Assign(t *Ticket) string { return "Priority Team" }
func (p *PriorityProcessor) Resolve(t *Ticket) string { return "Resolved via priority process" }
```

```go
package main

import "yourmodule/support"

func main() {
    // Build chain:
    l1 := support.NewLevel1()
    l2 := support.NewLevel2()
    l3 := support.NewLevel3()
    mgr := support.NewManager()

    l1.SetNext(l2)
    l2.SetNext(l3)
    l3.SetNext(mgr)

    // Create tickets:
    tickets := []*support.Ticket{
        {id: 1, subject: "Password reset", priority: support.Low},
        {id: 2, subject: "Payment failed", priority: support.High},
        {id: 3, subject: "Data breach!", priority: support.Critical},
    }

    for _, t := range tickets {
        result := l1.Handle(t)
        fmt.Println(result)
    }

    // Template method for processing:
    processor := support.NewTicketProcessor(&support.StandardProcessor{})
    processor.Process(tickets[0])

    priorityProcessor := support.NewTicketProcessor(&support.PriorityProcessor{})
    priorityProcessor.Process(tickets[2])
}
```

**Design decisions:**
- **Chain of Responsibility:** Tickets escalate through levels until one handles them.
- **Template Method:** Processing skeleton (Classify → Assign → Resolve) is fixed; implementations vary.
- Each handler/processor is independently testable and replaceable.
</details>

---

## Common Mistakes
- Iterator: implementing a complex iterator when `range` or `ForEach` callback suffices.
- Template Method: in Go, trying to use embedding + shadowing (doesn't give true virtual dispatch). Use a hooks interface.
- Chain of Responsibility: creating a cycle (A → B → A) — causes infinite loops.
- Chain of Responsibility: not checking `next != nil` before calling — panic.

## Checklist Before Moving On
- [ ] Can implement a callback-based iterator (Go-idiomatic)
- [ ] Can implement Template Method using a hooks interface
- [ ] Can implement Chain of Responsibility with a handler chain
- [ ] Understand the difference between CoR (pass along) and Middleware (wrap)
- [ ] Solved the Support Ticket System exercise
