# Day 7 - Week 1 Review: OOA&D Foundations & SOLID

## Topic
**Consolidation day.** Re-implement the week's key exercises from memory, audit your understanding of SOLID, and build a personal cheat sheet. No new concepts.

---

## Why This Day Matters
- SOLID and OOP fundamentals are the **vocabulary** of every LLD interview. If you can't articulate them fluently, patterns (Week 2-3) won't save you.
- Interviewers will probe: "Why did you use an interface here?" or "Does this violate SRP?" You need reflexive, confident answers.
- Patterns build on these foundations. Weak foundation = shaky patterns.

---

## Review Exercises (re-implement from memory, no peeking)

| # | Exercise | Day | Focus |
|---|----------|-----|-------|
| 1 | Bank Account (encapsulation) | 1 | Unexported fields, factory function, pointer receivers |
| 2 | Logging System (abstraction) | 2 | Interface, multiple implementations, runtime swap |
| 3 | Vehicle Hierarchy (composition) | 3 | Embedding + interface, polymorphic garage |
| 4 | Payment System (polymorphism) | 4 | Interface map, type switch, nil safety |
| 5 | UserService Refactor (SOL/D) | 5 | SRP separation, OCP via interfaces, LSP contracts |
| 6 | Notification Service (DI) | 6 | Dependency injection, ISP, mock-based test |

> Time-box: 20-25 min per exercise. If you can't reproduce it from memory, re-study that day and re-attempt.

---

## SOLID Self-Assessment

For each principle, answer these three questions **without looking at notes**:

### S - Single Responsibility
1. Definition in one sentence?
2. Name one violation you've seen (in this plan or your own code).
3. How do you fix it?

### O - Open/Closed
1. Definition in one sentence?
2. What Go mechanism achieves OCP?
3. Why is a `switch` on type often an OCP violation?

### L - Liskov Substitution
1. Definition in one sentence?
2. Explain the Square/Rectangle violation.
3. How does LSP apply in Go (which has no inheritance)?

### I - Interface Segregation
1. Definition in one sentence?
2. How do you know an interface is too fat?
3. What's the Go proverb about interface size?

### D - Dependency Inversion
1. Definition (both parts) in two sentences?
2. What's the practical benefit of DIP for testing?
3. How is DI done in Go (no Spring framework)?

<details>
<summary>Quick answers (check after attempting)</summary>

**S:** A struct should have one reason to change. Fix: separate concerns into different structs.

**O:** Open for extension, closed for modification. Mechanism: interfaces + new implementations. A `switch` violates OCP because adding a new case requires modifying the function.

**L:** Subtypes must be substitutable for base types. Square/Rectangle: Square overrides SetWidth/SetHeight to keep sides equal, breaking Rectangle's area invariant. In Go, LSP means: any implementation must honor the interface's documented contract.

**I:** Clients shouldn't depend on methods they don't use. An interface is too fat if a type must stub methods with `panic`. Proverb: "The bigger the interface, the weaker the abstraction."

**D:** High-level modules shouldn't depend on low-level modules; both depend on abstractions. Abstractions shouldn't depend on details. Benefit: testability (inject mocks). In Go: constructor injection (pass interfaces to `NewXxx()`).
</details>

---

## The Go ↔ OOP Mapping Drill

Fill in the Go equivalent from memory:

| OOP Concept | Go Equivalent |
|-----------|---------------|
| Class | ? |
| Constructor | ? |
| `private` field | ? |
| `public` method | ? |
| Inheritance | ? |
| Abstract class | ? |
| Polymorphism | ? |
| `this` / `self` | ? |
| Interface implementation | ? |
| `static` method | ? |
| Enum | ? |
| Exception | ? |

---

## Build Your LLD Cheat Sheet (start today, expand weekly)

Create a file `cheatsheet.md` in the `lld-prep/` folder. Today, add these sections:

```
## OOP Pillars
- Encapsulation: unexported fields + exported methods
- Abstraction: interfaces define WHAT, structs define HOW
- Inheritance: NOT in Go — use embedding (composition)
- Polymorphism: interface variables hold different concrete types

## SOLID
- S: one reason to change per struct
- O: interfaces for extension, no modification of existing code
- L: implementations honor interface contracts
- I: small, focused interfaces (1-3 methods)
- D: depend on interfaces, inject via constructor

## Go Idioms
- Pointer receivers for mutable objects: func (c *Car) Drive()
- Factory functions: func NewCar(...) *Car
- Accept interfaces, return structs
- Package = encapsulation boundary
- No constructor overloading — use NewXxxWithConfig()
```

---

## Pattern Recognition Drill

For each scenario, name the SOLID principle violated (or "OK"):

1. A `User` struct with methods `Save()`, `SendEmail()`, `GenerateReport()`, `Validate()`.
2. A `PaymentService` that takes `*StripeGateway` as a field (concrete type).
3. An interface `Worker` with methods `Work()`, `Eat()`, `Sleep()`, `Manage()`, `Hire()`.
4. A `Square` struct that embeds `Rectangle` and overrides `SetWidth` to also set height.
5. Adding a new payment method requires changing a `switch` statement in `Checkout()`.
6. A `Logger` interface with one method `Log(msg string)`.

<details>
<summary>Answers</summary>

1. SRP violation — User has 4 responsibilities (persistence, notification, reporting, validation).
2. DIP violation — depends on concrete type, not abstraction.
3. ISP violation — fat interface; not all workers manage/hire.
4. LSP violation — Square can't substitute for Rectangle.
5. OCP violation — should use Strategy/interface.
6. OK — small, focused interface.
</details>

---

## Bonus (if time allows)
- Re-read your Day 1-6 solutions. Can you make them cleaner? More idiomatic Go?
- Write a one-paragraph justification for each design decision in the Payment System. Interviewers want to hear justifications, not just code.

---

## Checklist Before Moving On
- [ ] Re-implemented at least 4 of the 6 exercises from memory
- [ ] Answered all SOLID self-assessment questions
- [ ] Completed the Go ↔ OOP mapping drill
- [ ] Started your personal cheat sheet
- [ ] Pattern recognition drill answered correctly
- [ ] Ready for design patterns (Week 2)
