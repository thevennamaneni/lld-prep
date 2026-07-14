# Day 14 - Review: Creational & Structural Patterns

## Topic
**Consolidation.** Re-implement key patterns from memory, build your pattern cheat sheet, and test your pattern recognition.

---

## Why This Day Matters
- You've learned 9 patterns in 7 days. Without review, you'll forget half by Day 28.
- LLD interviews require **instant pattern recognition** — "This problem is a Factory + Composite."
- Your cheat sheet becomes your reference during mock interviews (Day 22-28).

---

## Review Exercises (re-implement from memory)

| # | Exercise | Day | Pattern |
|---|----------|-----|---------|
| 1 | Database Connection Manager | 8 | Singleton + Factory |
| 2 | Computer Configuration | 9 | Builder + Abstract Factory |
| 3 | Game Entity System | 10 | Prototype + Object Pool |
| 4 | Travel Booking System | 11 | Facade + Adapter |
| 5 | Image Loading System | 12 | Proxy + Decorator |
| 6 | File System | 13 | Composite + Flyweight + Bridge |

> Time-box: 20-25 min per exercise. Focus on the **structure** (interfaces, relationships), not full implementation.

---

## Pattern Recognition Drill

For each scenario, name the pattern(s) and sketch the design:

1. **"A notification service that sends via email, SMS, or push, switchable at runtime."**
   → ?
2. **"A pizza ordering system where you pick size, crust, cheese, toppings — many optional fields."**
   → ?
3. **"A game with 100,000 trees, each having a color/texture (shared) and position (unique)."**
   → ?
4. **"A third-party payment library with a different interface than your `PaymentProcessor`."**
   → ?
5. **"A home theater with TV, speakers, Blu-ray, lights — clients want one button to start everything."**
   → ?
6. **"A document viewer where documents load slowly; don't load until viewed."**
   → ?
7. **"A file system with files and folders; folders can contain files or other folders."**
   → ?
8. **"A logging service that can add timing, then logging, then caching around a data service."**
   → ?
9. **"A system that creates either all 'light' or all 'dark' UI components consistently."**
   → ?
10. **"A database connection pool that reuses connections."**
    → ?

<details>
<summary>Answers</summary>

1. **Strategy** (Day 15) — interchangeable algorithms via interface. (Also doable with simple polymorphism.)
2. **Builder** or **functional options** — many optional fields, step-by-step construction.
3. **Flyweight** — shared intrinsic state (color/texture), unique extrinsic state (position).
4. **Adapter** — convert incompatible interface to target interface.
5. **Facade** — unified interface to a complex subsystem.
6. **Virtual Proxy** — defer expensive creation until needed.
7. **Composite** — uniform treatment of leaf (file) and composite (folder) nodes.
8. **Decorator** (stacked) — each decorator wraps and adds behavior.
9. **Abstract Factory** — create families of related objects consistently.
10. **Object Pool** — reuse expensive-to-create objects.
</details>

---

## Build Your Pattern Cheat Sheet

Add these entries to `cheatsheet.md`:

```
## Creational Patterns

### Singleton
- One instance, global access
- Go: sync.Once
- Use: config, connection pool, logger
- Avoid: hidden global state (prefer DI for testability)

### Factory Method
- Create via interface, defer concrete type
- Go: TransportFactory interface + Create() method
- Use: decouple creation from usage

### Abstract Factory
- Create families of related objects
- Go: UIFactory with CreateButton() + CreateTextField()
- Use: consistent families (themes, cross-platform)

### Builder
- Step-by-step construction of complex objects
- Go: fluent methods returning *Builder + Build() with validation
- Alt: functional options (WithX() funcs)
- Use: many optional fields, validation needed

### Prototype
- Clone existing objects
- Go: Clone() method with DEEP copy (slices, maps!)
- Use: expensive creation, need many similar objects

## Structural Patterns

### Adapter
- Convert incompatible interface to target
- Go: adapter struct wrapping adaptee, implementing target interface
- Use: third-party libs, legacy code

### Facade
- Simplify complex subsystem with one interface
- Go: facade struct holding subsystem components
- Use: home theater, travel booking, complex APIs

### Decorator
- Add behavior without modifying original
- Go: embed interface, wrap original, call through with added logic
- Use: logging, caching, compression on services

### Proxy
- Control access to an object
- Go: same interface as real, intercepts calls
- Use: lazy loading, access control, caching, logging

### Composite
- Tree structure, uniform leaf/composite treatment
- Go: shared interface, composite holds []Component
- Use: file systems, UI trees, org charts

### Bridge
- Decouple abstraction from implementation
- Go: abstraction holds an implementation interface
- Use: two independent dimensions (shape × renderer)

### Flyweight
- Share objects to save memory
- Go: factory with cache map[string]*Flyweight
- Use: thousands of similar objects (game particles)
```

---

## Common Mistakes Audit

Review each pattern and list its #1 gotcha:

| Pattern | #1 Gotcha |
|---------|-----------|
| Singleton | Not thread-safe without `sync.Once` |
| Factory | Returning concrete types instead of interfaces |
| Builder | No validation in `Build()` |
| Prototype | Shallow copy (slices/maps shared) |
| Adapter | Adding behavior instead of just converting |
| Facade | Becoming a God object with too many methods |
| Decorator | Forgetting to call through to the wrapped object |
| Proxy | Not implementing the same interface as real |
| Composite | Needing type checks (broken pattern) |
| Bridge | Confusing with Strategy (Bridge is permanent decoupling) |
| Flyweight | Mutable intrinsic state (corrupts all sharers) |

---

## Bonus (if time allows)
- Implement a "Smart Home" system combining Facade (one interface) + Observer (Day 15, events) + Factory (device creation).
- Read through Go's `database/sql` package — it uses Factory (drivers), Singleton (DB pool), and Proxy (lazy connection).

---

## Checklist Before Moving On
- [ ] Re-implemented at least 4 of the 6 exercises from memory
- [ ] Pattern recognition drill answered 8/10 correctly
- [ ] Cheat sheet updated with all 11 patterns (5 creational + 6 structural)
- [ ] Know each pattern's #1 gotcha
- [ ] Ready for behavioral patterns (Week 3)
