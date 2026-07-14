# Day 18 - Behavioral Patterns: Visitor, Mediator & Memento

## Topic
**Visitor** (add operations without modifying types), **Mediator** (centralize communication between objects), and **Memento** (capture and restore state). These are advanced behavioral patterns.

---

## Why It Matters
- Visitor appears in AST processing, document export, and report generation — common LLD extensions.
- Mediator is essential when objects shouldn't communicate directly (chat rooms, air traffic control).
- Memento is the pattern for undo/redo in editors and state snapshots.

---

## 1. Visitor Pattern

**Definition:** Represent an operation to be performed on elements of an object structure. Visitor lets you define a new operation without changing the classes of the elements.

### When to Use
- You have a stable set of types but frequently add new operations (e.g., shapes: Circle, Rectangle + operations: Area, Perimeter, Draw).
- You can't modify the types (they're in a library) but need to add operations.
- AST traversal: different node types + different operations (compile, interpret, pretty-print).

### The Go Challenge
Go has no method overloading, so the Visitor's `Visit*` methods must have distinct names (`VisitCircle`, `VisitRectangle`). This is more verbose but explicit.

### Go Implementation
```go
// === Visitor interface ===
type Visitor interface {
    VisitCircle(c *Circle)
    VisitRectangle(r *Rectangle)
    VisitTriangle(t *Triangle)
}

// === Element interface ===
type Shape interface {
    Accept(v Visitor)
}

// === Concrete elements ===
type Circle struct{ Radius float64 }
func (c *Circle) Accept(v Visitor)     { v.VisitCircle(c) }

type Rectangle struct{ Width, Height float64 }
func (r *Rectangle) Accept(v Visitor)  { v.VisitRectangle(r) }

type Triangle struct{ Base, Height float64 }
func (t *Triangle) Accept(v Visitor)  { v.VisitTriangle(t) }

// === Concrete visitors (each is a new operation) ===
type AreaCalculator struct{ TotalArea float64 }
func (v *AreaCalculator) VisitCircle(c *Circle) {
    v.TotalArea += 3.14 * c.Radius * c.Radius
}
func (v *AreaCalculator) VisitRectangle(r *Rectangle) {
    v.TotalArea += r.Width * r.Height
}
func (v *AreaCalculator) VisitTriangle(t *Triangle) {
    v.TotalArea += 0.5 * t.Base * t.Height
}

type PerimeterCalculator struct{ TotalPerimeter float64 }
func (v *PerimeterCalculator) VisitCircle(c *Circle) {
    v.TotalPerimeter += 2 * 3.14 * c.Radius
}
func (v *PerimeterCalculator) VisitRectangle(r *Rectangle) {
    v.TotalPerimeter += 2 * (r.Width + r.Height)
}
func (v *PerimeterCalculator) VisitTriangle(t *Triangle) {
    // simplified: assuming equilateral
    v.TotalPerimeter += 3 * t.Base
}

// === Usage ===
func main() {
    shapes := []Shape{
        &Circle{Radius: 5},
        &Rectangle{Width: 4, Height: 6},
        &Triangle{Base: 3, Height: 4},
    }

    areaCalc := &AreaCalculator{}
    for _, s := range shapes {
        s.Accept(areaCalc)
    }
    fmt.Printf("Total area: %.2f\n", areaCalc.TotalArea)

    perimCalc := &PerimeterCalculator{}
    for _, s := range shapes {
        s.Accept(perimCalc)
    }
    fmt.Printf("Total perimeter: %.2f\n", perimCalc.TotalPerimeter)
}
```

**Key insight:** Adding a new operation (`JSONExporter`) requires adding ONE new visitor — no changes to `Circle`, `Rectangle`, or `Triangle`. This is the opposite of adding a method (which would require changing all types). **Visitor inverts the operation/type matrix.**

### Double Dispatch
The `Accept` method calls `visitor.VisitCircle(this)` — this is "double dispatch":
1. First dispatch: `shape.Accept(visitor)` — runtime picks the concrete shape.
2. Second dispatch: `visitor.VisitCircle(c)` — runtime picks the concrete visitor.

---

## 2. Mediator Pattern

**Definition:** Define an object that encapsulates how a set of objects interact. Mediator promotes loose coupling by keeping objects from referring to each other explicitly.

### When to Use
- Chat rooms (users don't message each other directly; the room mediates).
- Air traffic control (planes don't talk to each other; tower mediates).
- UI dialogs (components don't interact directly; the dialog mediates).

### Go Implementation
```go
// === Mediator interface ===
type ChatMediator interface {
    SendMessage(msg string, user *User)
    RegisterUser(user *User)
}

// === Colleague (objects that communicate via mediator) ===
type User struct {
    name     string
    mediator ChatMediator
}

func NewUser(name string, mediator ChatMediator) *User {
    return &User{name: name, mediator: mediator}
}

func (u *User) Send(msg string) {
    fmt.Printf("[%s sends]: %s\n", u.name, msg)
    u.mediator.SendMessage(msg, u)
}

func (u *User) Receive(msg string, from *User) {
    fmt.Printf("[%s receives from %s]: %s\n", u.name, from.name, msg)
}

// === Concrete mediator ===
type ChatRoom struct {
    users []*User
}

func NewChatRoom() *ChatRoom { return &ChatRoom{} }

func (c *ChatRoom) RegisterUser(user *User) {
    c.users = append(c.users, user)
}

func (c *ChatRoom) SendMessage(msg string, sender *User) {
    for _, user := range c.users {
        if user != sender {  // don't send back to sender
            user.Receive(msg, sender)
        }
    }
}

// Usage:
func main() {
    room := NewChatRoom()

    alice := NewUser("Alice", room)
    bob := NewUser("Bob", room)
    charlie := NewUser("Charlie", room)

    room.RegisterUser(alice)
    room.RegisterUser(bob)
    room.RegisterUser(charlie)

    alice.Send("Hi everyone!")
    // [Alice sends]: Hi everyone!
    // [Bob receives from Alice]: Hi everyone!
    // [Charlie receives from Alice]: Hi everyone!
}
```

**Key insight:** `User` only knows about the `ChatMediator`, not about other users. Adding/removing users doesn't require changes to `User`. The mediator centralizes the communication logic.

### Mediator vs. Observer
| Aspect | Mediator | Observer |
|--------|----------|---------|
| Communication | Through a central hub | Direct publish/subscribe |
| Direction | Bidirectional (M:N) | One-to-many (1:N) |
| Coupling | Colleagues know the mediator | Subject knows observers |
| Example | Chat room, air traffic | Event system, stock ticker |

---

## 3. Memento Pattern

**Definition:** Without violating encapsulation, capture and externalize an object's internal state so that the object can be restored to this state later.

### When to Use
- Undo/redo in editors.
- State snapshots (save game, checkpoint).
- Transaction rollback.

### Go Implementation
```go
// === Memento (the saved state) ===
type EditorMemento struct {
    content string  // unexported — only the originator can read it meaningfully
}

func (m *EditorMemento) GetContent() string { return m.content }

// === Originator (the object whose state is saved) ===
type TextEditor struct {
    content string
}

func NewTextEditor() *TextEditor { return &TextEditor{} }

func (e *TextEditor) Type(text string) {
    e.content += text
}

func (e *EditorMemento) GetContent() string { return m.content }

func (e *TextEditor) Save() *EditorMemento {
    return &EditorMemento{content: e.content}
}

func (e *TextEditor) Restore(m *EditorMemento) {
    e.content = m.GetContent()
}

func (e *TextEditor) Content() string { return e.content }

// === Caretaker (manages history) ===
type History struct {
    mementos []*EditorMemento
}

func NewHistory() *History { return &History{} }

func (h *History) Push(m *EditorMemento) {
    h.mementos = append(h.mementos, m)
}

func (h *History) Pop() *EditorMemento {
    if len(h.mementos) == 0 {
        return nil
    }
    m := h.mementos[len(h.mementos)-1]
    h.mementos = h.mementos[:len(h.mementos)-1]
    return m
}

// Usage:
func main() {
    editor := NewTextEditor()
    history := NewHistory()

    editor.Type("Hello ")
    history.Push(editor.Save())  // checkpoint

    editor.Type("World")
    fmt.Println(editor.Content())  // "Hello World"

    editor.Type("!!!")
    fmt.Println(editor.Content())  // "Hello World!!!"

    // Undo:
    editor.Restore(history.Pop())
    fmt.Println(editor.Content())  // "Hello World"

    // Undo again:
    editor.Restore(history.Pop())
    fmt.Println(editor.Content())  // "Hello "
}
```

**Key insight:** `EditorMemento` stores a snapshot. `History` (caretaker) manages the stack of mementos. `TextEditor` can save/restore without exposing its internal content field. Encapsulation is preserved.

---

## Exercise: Design a Document Editor with Visitor + Memento

**Requirements:**
1. Document elements: `Paragraph`, `Image`, `Table` (stable set of types).
2. Operations (visitors):
   - `HTMLExporter` — converts each element to HTML.
   - `WordCountVisitor` — counts words across elements.
3. Use **Memento** for undo: save document state before each edit; support multiple undos.
4. The document maintains a list of elements and a `History` of mementos.
5. Demonstrate: create a document, add elements, export to HTML, count words, undo edits.

<details>
<summary>Reference Solution</summary>

```go
package document

import "fmt"

// === Element interface ===
type DocumentElement interface {
    Accept(v Visitor)
}

// === Concrete elements ===
type Paragraph struct{ text string }
func NewParagraph(text string) *Paragraph { return &Paragraph{text: text} }
func (p *Paragraph) Accept(v Visitor)     { v.VisitParagraph(p) }
func (p *Paragraph) Text() string         { return p.text }
func (p *Paragraph) SetText(t string)     { p.text = t }

type Image struct{ src, alt string }
func NewImage(src, alt string) *Image { return &Image{src: src, alt: alt} }
func (i *Image) Accept(v Visitor)    { v.VisitImage(i) }

type Table struct{ rows, cols int; data string }
func NewTable(rows, cols int, data string) *Table { return &Table{rows: rows, cols: cols, data: data} }
func (t *Table) Accept(v Visitor)                 { v.VisitTable(t) }

// === Visitor interface ===
type Visitor interface {
    VisitParagraph(p *Paragraph)
    VisitImage(i *Image)
    VisitTable(t *Table)
}

// === Concrete visitors ===
type HTMLExporter struct{ output string }

func (v *HTMLExporter) VisitParagraph(p *Paragraph) {
    v.output += fmt.Sprintf("<p>%s</p>\n", p.text)
}
func (v *HTMLExporter) VisitImage(i *Image) {
    v.output += fmt.Sprintf("<img src=\"%s\" alt=\"%s\"/>\n", i.src, i.alt)
}
func (v *HTMLExporter) VisitTable(t *Table) {
    v.output += fmt.Sprintf("<table>%s</table>\n", t.data)
}
func (v *HTMLExporter) Output() string { return v.output }

type WordCountVisitor struct{ count int }

func (v *WordCountVisitor) VisitParagraph(p *Paragraph) {
    v.count += countWords(p.text)
}
func (v *WordCountVisitor) VisitImage(i *Image) {
    v.count += countWords(i.alt)  // count alt text
}
func (v *WordCountVisitor) VisitTable(t *Table) {
    v.count += countWords(t.data)
}
func (v *WordCountVisitor) Count() int { return v.count }

func countWords(s string) int {
    count := 0
    inWord := false
    for _, c := range s {
        if c == ' ' || c == '\t' || c == '\n' {
            inWord = false
        } else if !inWord {
            count++
            inWord = true
        }
    }
    return count
}

// === Memento ===
type DocumentMemento struct {
    elements []DocumentElement
}

// === Originator ===
type Document struct {
    elements []DocumentElement
}

func NewDocument() *Document { return &Document{} }

func (d *Document) AddElement(e DocumentElement) {
    d.elements = append(d.elements, e)
}

func (d *Document) Export(v Visitor) {
    for _, e := range d.elements {
        e.Accept(v)
    }
}

func (d *Document) Save() *DocumentMemento {
    // deep copy elements (simplified — in practice, clone each)
    cp := make([]DocumentElement, len(d.elements))
    copy(cp, d.elements)
    return &DocumentMemento{elements: cp}
}

func (d *Document) Restore(m *DocumentMemento) {
    cp := make([]DocumentElement, len(m.elements))
    copy(cp, m.elements)
    d.elements = cp
}

// === Caretaker ===
type DocumentHistory struct {
    mementos []*DocumentMemento
}

func NewDocumentHistory() *DocumentHistory { return &DocumentHistory{} }

func (h *DocumentHistory) Push(m *DocumentMemento) {
    h.mementos = append(h.mementos, m)
}

func (h *DocumentHistory) Pop() *DocumentMemento {
    if len(h.mementos) == 0 { return nil }
    m := h.mementos[len(h.mementos)-1]
    h.mementos = h.mementos[:len(h.mementos)-1]
    return m
}
```

```go
package main

import "yourmodule/document"

func main() {
    doc := document.NewDocument()
    history := document.NewDocumentHistory()

    history.Push(doc.Save())  // empty state
    doc.AddElement(document.NewParagraph("Hello world"))
    history.Push(doc.Save())
    doc.AddElement(document.NewImage("photo.jpg", "A photo"))
    doc.AddElement(document.NewTable(3, 3, "data"))

    // Export to HTML:
    htmlExporter := &document.HTMLExporter{}
    doc.Export(htmlExporter)
    fmt.Println("HTML:", htmlExporter.Output())

    // Count words:
    wordCounter := &document.WordCountVisitor{}
    doc.Export(wordCounter)
    fmt.Println("Word count:", wordCounter.Count())

    // Undo (remove image and table):
    doc.Restore(history.Pop())
    fmt.Println("After undo:")
    wordCounter2 := &document.WordCountVisitor{}
    doc.Export(wordCounter2)
    fmt.Println("Word count:", wordCounter2.Count())  // just "Hello world" = 2
}
```

**Design decisions:**
- **Visitor:** Adding `MarkdownExporter` requires one new visitor — no changes to elements.
- **Memento:** `DocumentHistory` manages undo stack; document state is saved/restored without exposing internals.
</details>

---

## Common Mistakes
- Visitor: using it when the type set changes frequently (adding a new type requires changing ALL visitors). Visitor is for stable types + variable operations.
- Mediator: making the mediator a God object — keep it focused on communication, not business logic.
- Memento: exposing the memento's state publicly — it should only be readable by the originator.
- Memento: shallow copying mutable state (slices, maps) — deep copy for true snapshots.

## Checklist Before Moving On
- [ ] Can implement Visitor with double dispatch (Accept/Visit pattern)
- [ ] Can implement Mediator for centralized communication
- [ ] Can implement Memento for undo/redo
- [ ] Understand when Visitor is appropriate (stable types, variable operations)
- [ ] Solved the Document Editor exercise
