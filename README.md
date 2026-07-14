# 4-Week LLD Interview Prep Plan

> **For:** Senior Go Developer (9 yrs exp), zero OOA&D / design pattern experience
> **Goal:** Pass a FAANG-level Low-Level Design (LLD) interview

---

## What Is an LLD Interview?

Unlike LeetCode (which tests algorithmic problem-solving), an LLD interview tests your ability to
**design the internal structure of a system at the code level**. You'll be asked to design something
like a Parking Lot, an Elevator System, or a Vending Machine, and you're expected to:

1. Identify the **entities** (classes/structs) and their **responsibilities**.
2. Define **relationships** between them (has-a, is-a, uses-a).
3. Apply **design principles** (SOLID) and **design patterns** where appropriate.
4. Write **clean, extensible code** that handles requirements and future changes.
5. Justify your design decisions out loud.

A typical LLD round is **45-60 minutes**: 5 min requirements, 10 min high-level design,
30 min detailed code, 5 min discussion/extensions.

---

## The Go Challenge (READ THIS FIRST)

LLD interviews are traditionally Java/C++ oriented because those languages have classical OOP:
classes, inheritance, abstract classes, constructors, access modifiers. **Go has none of these.**

This plan teaches you OOA&D concepts in their classical form (so you can discuss them in interviews)
and then shows you the **idiomatic Go equivalent** for every concept. Here's the master mapping:

### The Go ↔ OOP Cheat Sheet (MEMORIZE)

| OOP Concept (Java/C++) | Go Equivalent | Notes |
|------------------------|---------------|-------|
| Class | `struct` + methods | A struct with methods is your "class" |
| Object | `&Struct{...}` (pointer) | Always use pointers for objects that have identity |
| Constructor | Factory function `NewXxx()` | Convention: `NewClassName()` returns `*Struct` |
| `new ClassName()` | `&ClassName{field: val}` or `NewClassName()` | Prefer factory functions |
| Inheritance (is-a) | **Embedding** (composition) | Embed a struct to "inherit" its fields/methods |
| Abstract class | `interface` + unexported struct | Define interface; concrete types implement it |
| Interface (implements) | Go interface (implicit) | No `implements` keyword - duck typing |
| Polymorphism | Interface variables holding concrete types | A `Vehicle` var can hold `*Car` or `*Bike` |
| `protected` access | Package-level (unexported) | Same package = "protected"; uppercase = public |
| `private` access | Unexported (lowercase) | Only visible within the package |
| `public` access | Exported (uppercase) | Visible outside the package |
| Static method/field | Package-level function/variable | No `static` keyword |
| `this`/`self` | Receiver parameter (e.g., `(c *Car)`) | `c` is the receiver, like `this` |
| Method overloading | Not supported | Use different names or variadic/options pattern |
| Constructor overloading | Multiple factory functions | `NewX()`, `NewXWithConfig(cfg)` |
| Generics | Go 1.18+ type parameters | `func Foo[T any](x T)` |
| Enums | `type Status int` + `const` iota | Custom type with named constants |
| Abstract method | Interface method | Define in interface; implement in struct |
| `super.method()` | `embeddedStruct.method()` | Call the embedded type's method explicitly |
| Exception/throw | `error` return value | `if err != nil { return err }` |
| Try/catch/finally | `if err != nil` + `defer` | No exceptions; errors are values |

### Key Go Idioms for LLD
1. **Always use pointer receivers** for objects with state/identity: `func (c *Car) Drive()`.
2. **Factory functions** for construction: `func NewCar(brand string) *Car`.
3. **Interfaces define behavior**: small, focused interfaces (1-3 methods) are idiomatic.
4. **Composition over inheritance**: embed structs, don't try to fake inheritance.
5. **Accept interfaces, return structs**: function params are interfaces; return concrete types.
6. **`sync.Once`** for thread-safe singletons.
7. **`error` as a value**: every operation that can fail returns an `error`.

---

## How To Use This Plan

Each day has its own folder with a `README.md` containing:
- **Topic** - the concept(s) covered
- **Why It Matters** - relevance to LLD interviews
- **Detailed Explanation** - theory + Go code
- **Exercise** - a hands-on problem with a reference solution approach
- **Common Mistakes** - what trips up candidates
- **Checklist** - self-verification

## Daily Routine (2-3 hours/day)

1. **Read** the day's README (30 min) - understand the concept thoroughly.
2. **Code the examples** yourself (60 min) - type them out, don't just read.
3. **Solve the exercise** (60 min) - design and implement from scratch.
4. **Review** - compare your solution to the reference approach. Note gaps.
5. **Reflect** - could you explain this design to an interviewer out loud?

## Weekly Schedule

| Week | Theme | Days |
|------|-------|------|
| **Week 1** | OOA&D Foundations & SOLID Principles | 1-7 |
| **Week 2** | Creational & Structural Design Patterns | 8-14 |
| **Week 3** | Behavioral Patterns, UML & LLD Process | 15-21 |
| **Week 4** | LLD Problems & Mock Interviews | 22-28 |

## The 23 GoF Design Patterns You'll Learn

| Category | Patterns | Days |
|----------|----------|------|
| **Creational** (object creation) | Singleton, Factory Method, Abstract Factory, Builder, Prototype | 8-10 |
| **Structural** (composition) | Adapter, Facade, Decorator, Proxy, Composite, Bridge | 11-13 |
| **Behavioral** (interaction) | Strategy, Observer, Command, State, Iterator, Template Method, Chain of Responsibility, Visitor, Mediator | 15-18 |

## Golden Rules

1. **Design before code.** Spend 10+ minutes on entities, relationships, and patterns before writing a single line.
2. **Communicate constantly.** Narrate your design decisions. "I'm using the Strategy pattern here because..."
3. **Start simple, then extend.** Design the core first; handle edge cases and extensions after.
4. **Favor composition over inheritance.** Even in Java; especially in Go.
5. **Code to interfaces, not implementations.** Every parameter type should be an interface where possible.
6. **Justify patterns.** Don't just apply a pattern - explain WHY it's the right choice for this problem.
7. **Handle future requirements.** Interviewers will ask "what if we need to add X?" - design for extensibility.

---

**Let's begin. Open `Day01/README.md`.**
