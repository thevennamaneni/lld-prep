# Day 19 - UML Class Diagrams for LLD

## Topic
**UML Class Diagrams** — the visual language of LLD. Learn to read and draw class diagrams, the notation for relationships, and how to represent Go-specific designs.

---

## Why It Matters
- In LLD interviews, you'll often **whiteboard your design** before coding. UML is the expected notation.
- Interviewers draw UML to explain the problem; you must read it fluently.
- Clear diagrams show structured thinking — a positive signal.

---

## UML Class Diagram Basics

### Class Representation
A UML class box has three compartments:

```
┌─────────────────────┐
│      ClassName       │  ← name (bold, centered)
├─────────────────────┤
│ - privateField: Type │  ← attributes (fields)
│ + publicField: Type  │     - = private, + = public, # = protected
├─────────────────────┤
│ + method(): Type     │  ← operations (methods)
│ - helper(): void     │
└─────────────────────┘
```

In Go terms:
- `-` = unexported (lowercase)
- `+` = exported (uppercase)
- `#` = package-level (Go's package visibility, roughly)

### Example: BankAccount in UML
```
┌──────────────────────────┐
│        BankAccount        │
├──────────────────────────┤
│ - accountNumber: string  │
│ - owner: string           │
│ - balance: float64        │
├──────────────────────────┤
│ + Deposit(amt: float64)  │
│ + Withdraw(amt: float64) │
│ + Balance(): float64      │
└──────────────────────────┘
```

---

## Relationships (CRITICAL — know these symbols)

### 1. Inheritance (Is-A) — Solid line with hollow triangle
```
┌────────┐
│ Vehicle │
└────┬─────┘
     △
     │
┌────┴───┐
│  Car   │
└────────┘
```
**Go:** No inheritance. Use embedding (composition). In interviews, you can say "in Go, I'd use composition instead."

### 2. Implementation (Implements interface) — Dashed line with hollow triangle
```
┌────────────────┐
│ «interface»     │
│   Payment       │
│   + Pay()       │
└────────┬────────┘
         △
         ┊ (dashed)
         │
┌────────┴────────┐
│  CreditCard     │
│  + Pay()        │
└─────────────────┘
```
**Go:** A struct implements an interface implicitly (no `implements` keyword).

### 3. Association (Uses-A) — Solid line
```
┌──────────┐                ┌──────────┐
│  Order   │───────────────→│ Customer │
└──────────┘   uses         └──────────┘
```
One object uses another as a parameter or local variable. Loose coupling.

### 4. Aggregation (Has-A, weak ownership) — Solid line with hollow diamond
```
┌──────────┐                ┌──────────┐
│  Team    │◇──────────────→│ Player   │
└──────────┘  has            └──────────┘
```
The part can exist without the whole. If Team is destroyed, Players continue to exist.

### 5. Composition (Has-A, strong ownership) — Solid line with filled diamond
```
┌──────────┐                ┌──────────┐
│  Car     │◆──────────────→│ Engine   │
└──────────┘  owns           └──────────┘
```
The part cannot exist without the whole. If Car is destroyed, Engine is destroyed too.

**Go distinction:**
- Aggregation: `team.players = []*Player{...}` — players exist independently.
- Composition: `car := &Car{engine: &Engine{}}` — engine is created with/inside the car.

### 6. Dependency — Dashed line with arrow
```
┌──────────┐                ┌──────────┐
│ Service  │┈┈┈┈┈┈┈┈┈┈┈┈┈┈→│ Logger   │
└──────────┘ depends on     └──────────┘
```
One class uses another temporarily (e.g., as a method parameter).

---

## Multiplicity (Cardinality)
Add numbers to relationship ends:

| Notation | Meaning |
|----------|---------|
| `1` | Exactly one |
| `0..1` | Zero or one |
| `*` or `0..*` | Zero or more |
| `1..*` | One or more |
| `2..5` | Between 2 and 5 |

```
┌──────────┐ 1    * ┌──────────┐
│  Order   │─────────│ LineItem │
└──────────┘         └──────────┘
```
"One order has many line items."

---

## Drawing Patterns in UML

### Strategy Pattern
```
┌──────────────┐         ┌─────────────────┐
│   Context    │────────→│ «interface»      │
│ - strategy   │  uses   │   Strategy        │
├──────────────┤         │ + Execute()       │
│ + Execute()  │         └────────┬──────────┘
└──────────────┘                  △
                          ┈┈┈┈┈┈┈┈┈┊┊┈┈┈┈┈┈
                          ┊        ┊
                   ┌──────┴───┐ ┌──┴───────┐
                   │ ConA     │ │ ConB      │
                   │ +Exec()  │ │ +Exec()   │
                   └──────────┘ └───────────┘
```

### Observer Pattern
```
┌──────────────┐  notify  ┌─────────────────┐
│   Subject    │─────────→│ «interface»      │
│ - observers  │  1    *  │   Observer       │
├──────────────┤          │ + Update()       │
│ + Notify()   │          └────────┬──────────┘
│ + Attach()   │                   △
└──────────────┘            ┈┈┈┈┈┈┊┈┈┈┈┈
                            ┊     ┊
                     ┌──────┴──┐ ┌┴──────┐
                     │ ConA    │ │ ConB   │
                     └─────────┘ └───────┘
```

### Decorator Pattern
```
┌──────────────────┐
│ «interface»      │
│   Component      │
│ + Operation()    │
└────────┬─────────┘
         △
    ┈┈┈┈┊┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈
    ┊                                ┊
┌───┴──────────┐    ┌────────────────┴──┐
│ ConcreteComp  │    │   Decorator       │
│ + Operation() │    │ - component: Comp │
└───────────────┘    │ + Operation()    │
                     └────────┬──────────┘
                              △
                       ┈┈┈┈┈┈┈┊┈┈┈┈┈
                       ┊       ┊
                ┌──────┴──┐ ┌──┴──────┐
                │ DecA    │ │ DecB     │
                └─────────┘ └─────────┘
```
Decorator implements Component AND holds a Component (wrap).

### Composite Pattern
```
┌──────────────────┐
│ «interface»      │
│   Component      │
│ + Operation()    │
└────────┬─────────┘
         △
    ┈┈┈┈┊┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈┈
    ┊                                ┊
┌───┴──────────┐    ┌────────────────┴──┐
│ Leaf          │    │   Composite       │
│ + Operation() │    │ - children: []   │
└───────────────┘    │ + Operation()    │
                     │ + Add(c: Comp)   │
                     └────┬──────────────┘
                          │ 1 *
                          │
                          └─→ Component (self-reference: tree)
```

---

## Go-Specific UML Notes

Since Go has no inheritance, your UML should reflect composition:
- Use **aggregation/composition** arrows, not inheritance arrows, when you embed structs.
- Use **«interface»** stereotypes for Go interfaces.
- Add notes like «Go: embedding» or «Go: implicit implementation» if needed.

### Example: Go-style Vehicle Hierarchy
```
┌──────────────────────┐
│ «interface»          │
│    Vehicle           │
│ + Start()            │
│ + Stop()             │
│ + Speed(): int       │
└──────────┬───────────┘
           △
     ┈┈┈┈┈┈┊┈┈┈┈┈ (implicit implementation)
     ┊              ┊
┌────┴────┐   ┌──────┴─────┐
│  Car    │   │ Motorcycle │
│ - engine │   │ - engine   │
│ + Start()│   │ + Start()   │
│ + Stop() │   │ + Stop()   │
│ + Speed()│   │ + Speed()  │
└──────────┘   └────────────┘
     │ has         │ has
     ▼             ▼
┌──────────┐
│  Engine  │  (shared struct, embedded)
│ + Start()│
│ + Stop() │
└──────────┘
```

---

## Exercise: Draw and Code a Library Management System

**Requirements:**
1. Draw a UML class diagram for:
   - `Library` (has `Book` copies and `Member`s)
   - `Book` (title, author, ISBN)
   - `BookCopy` (specific physical copy, with status: available/borrowed)
   - `Member` (can borrow up to 5 books)
   - `Librarian` (can add books, register members)
2. Show the relationships (composition, aggregation, association) and multiplicities.
3. Then implement in Go following your diagram.

<details>
<summary>Reference UML + Solution Sketch</summary>

```
┌──────────────────────────────┐
│          Library             │
├──────────────────────────────┤
│ - name: string               │
│ - books: map[string]*Book    │
│ - members: map[int]*Member   │
├──────────────────────────────┤
│ + AddBook(b: Book)           │
│ + RegisterMember(m: Member)  │
│ + BorrowBook(isbn, memberID) │
│ + ReturnBook(copyID, memberID)│
└────────────┬─────────────────┘
             │ 1
             │
       ┌─────┴──────┐
       │            │
       │ *          │ *
       ▼            ▼
┌──────────┐  ┌────────────────┐
│   Book    │  │    Member      │
├──────────┤  ├────────────────┤
│ - isbn    │  │ - id           │
│ - title   │  │ - name         │
│ - author  │  │ - borrowed: []*│
│ - copies  │  │   BookCopy     │
├──────────┤  │   (max 5)      │
│ + AddCopy│  ├────────────────┤
└────┬─────┘  │ + Borrow(b)    │
     │ 1      │ + Return(b)    │
     │        └────────────────┘
     │ *
     ▼
┌──────────────┐
│  BookCopy    │
├──────────────┤
│ - id: string  │
│ - status      │
│ + Borrow()    │
│ + Return()    │
└──────────────┘

Relationships:
- Library ◆—— Book         (composition: books belong to library)
- Library ◆—— Member       (composition: members belong to library)
- Book    ◆—— BookCopy     (composition: copies belong to book)
- Member  ◇—— BookCopy     (aggregation: borrowed copies, can be returned)
```

**Key design points:**
- `Library` is the facade — all operations go through it.
- `Book` is the catalog entry; `BookCopy` is the physical item (can be borrowed).
- `Member` has a list of borrowed `BookCopy` (not `Book` — you borrow a specific copy).
- `Librarian` (not shown) would use `Library` methods — it's a role, not a separate struct necessarily.
</details>

---

## Common Mistakes
- Confusing aggregation (hollow diamond) with composition (filled diamond).
- Using inheritance arrows for Go embedding — use composition/aggregation arrows instead.
- Forgetting multiplicities — interviewers check "how many?"
- Drawing too much detail — focus on key entities and relationships; don't draw every getter/setter.

## Checklist Before Moving On
- [ ] Can read UML class diagrams (classes, relationships, multiplicities)
- [ ] Can draw the 6 relationship types (inheritance, implementation, association, aggregation, composition, dependency)
- [ ] Can represent Go-specific concepts (embedding, implicit interfaces) in UML
- [ ] Can sketch a design on a whiteboard before coding
- [ ] Solved the Library Management System UML + code
