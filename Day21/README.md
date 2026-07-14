# Day 21 - Review: Behavioral Patterns & LLD Process

## Topic
**Consolidation.** Re-implement behavioral patterns from memory, finalize your cheat sheet, and rehearse the LLD interview process. No new concepts.

---

## Why This Day Matters
- You've now learned all 23 GoF patterns. Without review, you'll confuse them under pressure.
- Week 4 is full mock interviews — you need pattern recognition to be **automatic**.
- The LLD process (from Day 20) must be muscle memory before you attempt a mock.

---

## Review Exercises (re-implement from memory)

| # | Exercise | Day | Patterns |
|---|----------|-----|----------|
| 1 | Stock Trading Alert System | 15 | Strategy + Observer |
| 2 | Media Player | 16 | State + Command |
| 3 | Support Ticket System | 17 | Chain of Responsibility + Template Method |
| 4 | Document Editor | 18 | Visitor + Memento |
| 5 | Thread-Safe Bank | 20 | Concurrency (Mutex, lock ordering) |

> Time-box: 25 min per exercise. Focus on identifying the pattern and sketching the design — full implementation is secondary.

---

## All-Patterns Recognition Drill

For each scenario, name the pattern(s):

1. "A message queue where each message is processed by authenticate → validate → log → handle."
2. "Undo/redo in a text editor."
3. "A coffee shop where you add milk, sugar, whipped cream — each adds cost."
4. "A vending machine with states: idle, has money, dispensing."
5. "A stock exchange notifying multiple displays when prices change."
6. "Creating either all-light or all-dark UI components."
7. "A remote control where buttons can be reassigned to different devices."
8. "A file system with files and folders; folders contain files or folders."
9. "Sharing 100,000 tree objects with shared color/texture data."
10. "A third-party library with a different interface than your code expects."
11. "A chat room where users don't communicate directly."
12. "A report generator that exports documents to HTML, PDF, JSON."
13. "A game where monsters are cloned from prototypes."
14. "A lazy-loading document viewer."
15. "A navigation app with driving, walking, cycling routes."

<details>
<summary>Answers</summary>

1. Chain of Responsibility
2. Memento (+ Command for the actions)
3. Decorator
4. State
5. Observer
6. Abstract Factory
7. Command
8. Composite
9. Flyweight
10. Adapter
11. Mediator
12. Visitor
13. Prototype
14. Proxy (virtual)
15. Strategy
</details>

---

## Finalize Your Pattern Cheat Sheet

Add behavioral patterns to `cheatsheet.md`:

```
## Behavioral Patterns

### Strategy
- Family of interchangeable algorithms
- Go: interface + concrete strategies + context that holds one
- Use: eliminate switch statements, runtime-swappable behavior
- vs. State: Strategy set externally; State transitions internally

### Observer
- One-to-many notification
- Go: Subject holds []Observer, calls Update() on each
- Use: events, pub/sub, price alerts
- Thread-safe: protect subscriber list with mutex

### Command
- Encapsulate a request as an object
- Go: Command interface with Execute() + Undo()
- Use: undo/redo, job queues, macros, remote controls

### State
- Behavior changes based on internal state
- Go: State interface, context holds current state, states transition context
- Use: vending machines, elevators, order lifecycles, media players

### Iterator
- Sequential access to collection elements
- Go: callback-based (ForEach) or channel-based (for range)
- Use: custom collections, multiple traversal orders

### Template Method
- Algorithm skeleton with deferred steps
- Go: struct with Execute() skeleton + hooks interface for variable steps
- Use: data pipelines, frameworks (fixed skeleton, variable steps)

### Chain of Responsibility
- Pass request along a chain of handlers
- Go: Handler interface with SetNext() + Handle(), BaseHandler for chaining
- Use: middleware, support escalation, request pipelines

### Visitor
- Add operations without modifying types (double dispatch)
- Go: Visitor interface with VisitX() methods, Element.Accept(Visitor)
- Use: stable types + variable operations (AST, reports)
- When NOT: types change frequently (requires changing all visitors)

### Mediator
- Centralize communication between objects
- Go: Mediator interface, colleagues talk to mediator not each other
- Use: chat rooms, air traffic control, UI dialogs

### Memento
- Capture and restore object state (undo/redo)
- Go: Memento struct (snapshot), Originator (Save/Restore), Caretaker (history stack)
- Use: undo/redo, save game, transaction rollback
```

---

## LLD Process Rehearsal

Without looking at Day 20, write down the 6 steps:

1. ?
2. ?
3. ?
4. ?
5. ?
6. ?

<details>
<summary>Steps</summary>

1. Understand Requirements (clarify, scope, actors)
2. Identify Entities & Relationships (nouns → entities, verbs → methods)
3. Define Interfaces & Patterns (abstractions, pattern choices, justify)
4. Code the Core (enums → structs → interfaces → main class → methods)
5. Handle Edge Cases & Extensions
6. Discuss (complexity, concurrency, testing, extensions)
</details>

---

## Concurrency Review

From memory, write:
1. How to make a struct thread-safe for read-heavy access.
2. The deadlock-free lock ordering strategy for multi-lock operations.
3. The difference between `sync.Mutex` and `sync.RWMutex`.
4. When to use channels vs. mutexes.

---

## Bonus (if time allows)
- Pick any LLD problem (Parking Lot, Elevator, Vending Machine) and go through all 6 steps on paper. Don't code — just design. This rehearses the process without the time sink of coding.
- Review Go's `context.Context` — it's used for cancellation and timeouts in concurrent code. Know `context.WithCancel`, `context.WithTimeout`.

---

## Checklist Before Moving On
- [ ] Re-implemented at least 3 of the 5 review exercises
- [ ] Pattern recognition drill answered 13/15 correctly
- [ ] Cheat sheet complete with all 23 patterns
- [ ] Wrote the 6-step LLD process from memory
- [ ] Answered the concurrency review questions
- [ ] Ready for full LLD problem practice (Week 4)
