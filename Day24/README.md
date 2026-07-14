# Day 24 - LLD Problem: Library Management System

## Topic
**Library Management System** — models catalog, members, lending, and reservations. Exercises Composite (catalog hierarchy), State (book copy lifecycle), and Observer (reservation notifications).

---

## Why This Problem Matters
- Common at Amazon (book-related!) and Microsoft.
- It tests modeling real-world entities with complex lifecycles (book copies go through states).
- It combines multiple patterns in one problem — exactly what a real interview demands.

---

## Requirements

**Functional:**
1. A library has a catalog of books. Each book (by ISBN) can have multiple physical copies.
2. Book copies have states: Available, Borrowed, Reserved, Lost.
3. Members can borrow up to 5 books at a time for 14 days.
4. Members can reserve a book if all copies are borrowed.
5. When a copy is returned, if someone has reserved it, notify them.
6. Librarians can add books, add copies, register members.
7. Late returns incur a fine ($1/day after due date).

**Non-functional:**
8. Thread-safe (multiple members borrowing/returning simultaneously).
9. Extensible: new notification channels (email, SMS).

---

## Design

### Entities
| Entity | Responsibility |
|--------|---------------|
| `Library` | Facade: manages catalog, members |
| `Book` | Catalog entry (ISBN, title, author) — has copies |
| `BookCopy` | Physical copy with state |
| `Member` | Library patron; can borrow/reserve |
| `Librarian` | Staff role; adds books/members |
| `Loan` | Tracks a borrowed copy: member, copy, dates, fine |
| `Reservation` | Tracks a reserved book: member, book, date |
| `Notifier` (interface) | Email, SMS notifications |

### Patterns
- **State:** `BookCopy` state (Available → Borrowed → Available; Available → Reserved).
- **Observer:** When a copy is returned, notify reserving members.
- **Facade:** `Library` is the single entry point.
- **Factory:** `NewBookCopy()` creates copies with proper initial state.

### Code (Core Structure)

```go
package library

import (
    "fmt"
    "sync"
    "time"
)

// === Enums ===
type CopyState int
const (
    Available CopyState = iota
    Borrowed
    Reserved
    Lost
)
func (s CopyState) String() string {
    return [...]string{"Available", "Borrowed", "Reserved", "Lost"}[s]
}

// === Notifier (Observer pattern) ===
type Notifier interface {
    Notify(memberID int, message string)
}

type EmailNotifier struct{}
func (e *EmailNotifier) Notify(memberID int, msg string) {
    fmt.Printf("[Email to member %d] %s\n", memberID, msg)
}

type SMSNotifier struct{}
func (s *SMSNotifier) Notify(memberID int, msg string) {
    fmt.Printf("[SMS to member %d] %s\n", memberID, msg)
}

// === Book Copy ===
type BookCopy struct {
    id        string
    isbn      string
    state     CopyState
    borrowedBy int  // member ID, 0 if not borrowed
    dueDate   time.Time
    mu        sync.Mutex
}

func NewBookCopy(id, isbn string) *BookCopy {
    return &BookCopy{id: id, isbn: isbn, state: Available}
}

func (c *BookCopy) State() CopyState {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.state
}

func (c *BookCopy) Borrow(memberID int) bool {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.state != Available {
        return false
    }
    c.state = Borrowed
    c.borrowedBy = memberID
    c.dueDate = time.Now().Add(14 * 24 * time.Hour)  // 14 days
    return true
}

func (c *BookCopy) Return() (int, float64) {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.state != Borrowed {
        return 0, 0
    }
    memberID := c.borrowedBy
    // Calculate fine
    fine := 0.0
    if time.Now().After(c.dueDate) {
        daysLate := int(time.Now().Sub(c.dueDate).Hours() / 24)
        fine = float64(daysLate) * 1.0
    }
    c.state = Available
    c.borrowedBy = 0
    return memberID, fine
}

func (c *BookCopy) Reserve(memberID int) bool {
    c.mu.Lock()
    defer c.mu.Unlock()
    if c.state != Available {
        return false
    }
    c.state = Reserved
    c.borrowedBy = memberID
    return true
}

// === Book (Catalog Entry) ===
type Book struct {
    isbn   string
    title  string
    author string
    copies []*BookCopy
    mu     sync.Mutex
    // Reservation queue: members waiting for this book
    reservations []int  // member IDs
}

func NewBook(isbn, title, author string) *Book {
    return &Book{isbn: isbn, title: title, author: author}
}

func (b *Book) AddCopy(copy *BookCopy) {
    b.mu.Lock()
    defer b.mu.Unlock()
    b.copies = append(b.copies, copy)
}

func (b *Book) FindAvailableCopy() *BookCopy {
    b.mu.Lock()
    defer b.mu.Unlock()
    for _, c := range b.copies {
        if c.State() == Available {
            return c
        }
    }
    return nil
}

func (b *Book) AddReservation(memberID int) {
    b.mu.Lock()
    defer b.mu.Unlock()
    b.reservations = append(b.reservations, memberID)
}

func (b *Book) PopReservation() (int, bool) {
    b.mu.Lock()
    defer b.mu.Unlock()
    if len(b.reservations) == 0 {
        return 0, false
    }
    memberID := b.reservations[0]
    b.reservations = b.reservations[1:]
    return memberID, true
}

// === Member ===
type Member struct {
    id       int
    name     string
    borrowed int  // count of currently borrowed books
    mu       sync.Mutex
}

func NewMember(id int, name string) *Member {
    return &Member{id: id, name: name}
}

func (m *Member) CanBorrow() bool {
    m.mu.Lock()
    defer m.mu.Unlock()
    return m.borrowed < 5
}

func (m *Member) IncrementBorrowed() {
    m.mu.Lock()
    defer m.mu.Unlock()
    m.borrowed++
}

func (m *Member) DecrementBorrowed() {
    m.mu.Lock()
    defer m.mu.Unlock()
    m.borrowed--
}

// === Library (Facade) ===
type Library struct {
    books     map[string]*Book      // isbn -> Book
    members   map[int]*Member       // id -> Member
    notifier  Notifier
    mu        sync.Mutex
}

func NewLibrary(notifier Notifier) *Library {
    return &Library{
        books:    map[string]*Book{},
        members:  map[int]*Member{},
        notifier: notifier,
    }
}

func (l *Library) AddBook(isbn, title, author string) {
    l.mu.Lock()
    defer l.mu.Unlock()
    if _, exists := l.books[isbn]; !exists {
        l.books[isbn] = NewBook(isbn, title, author)
    }
}

func (l *Library) AddCopy(isbn, copyID string) error {
    l.mu.Lock()
    defer l.mu.Unlock()
    book, exists := l.books[isbn]
    if !exists {
        return fmt.Errorf("book %s not found", isbn)
    }
    book.AddCopy(NewBookCopy(copyID, isbn))
    return nil
}

func (l *Library) RegisterMember(id int, name string) {
    l.mu.Lock()
    defer l.mu.Unlock()
    l.members[id] = NewMember(id, name)
}

func (l *Library) BorrowBook(isbn string, memberID int) error {
    l.mu.Lock()
    book, exists := l.books[isbn]
    l.mu.Unlock()
    if !exists {
        return fmt.Errorf("book %s not in catalog", isbn)
    }

    l.mu.Lock()
    member, exists := l.members[memberID]
    l.mu.Unlock()
    if !exists {
        return fmt.Errorf("member %d not registered", memberID)
    }

    if !member.CanBorrow() {
        return fmt.Errorf("member %d has reached borrow limit (5)", memberID)
    }

    copy := book.FindAvailableCopy()
    if copy == nil {
        // No available copy — offer reservation
        book.AddReservation(memberID)
        return fmt.Errorf("no available copies — you've been added to the reservation queue")
    }

    if !copy.Borrow(memberID) {
        return fmt.Errorf("copy became unavailable")
    }
    member.IncrementBorrowed()
    fmt.Printf("[Library] Member %d borrowed copy %s of '%s'\n",
        memberID, copy.id, book.title)
    return nil
}

func (l *Library) ReturnBook(copyID, isbn string) error {
    l.mu.Lock()
    book, exists := l.books[isbn]
    l.mu.Unlock()
    if !exists {
        return fmt.Errorf("book %s not in catalog", isbn)
    }

    // Find the copy
    book.mu.Lock()
    var copy *BookCopy
    for _, c := range book.copies {
        if c.id == copyID {
            copy = c
            break
        }
    }
    book.mu.Unlock()

    if copy == nil {
        return fmt.Errorf("copy %s not found", copyID)
    }

    memberID, fine := copy.Return()
    if memberID == 0 {
        return fmt.Errorf("copy was not borrowed")
    }

    l.mu.Lock()
    member := l.members[memberID]
    l.mu.Unlock()
    if member != nil {
        member.DecrementBorrowed()
    }

    fmt.Printf("[Library] Copy %s returned by member %d. Fine: $%.2f\n",
        copyID, memberID, fine)

    // Check if someone reserved this book (Observer)
    if reservedMemberID, ok := book.PopReservation(); ok {
        l.notifier.Notify(reservedMemberID,
            fmt.Sprintf("The book '%s' is now available for pickup!", book.title))
    }

    return nil
}
```

```go
package main

import "yourmodule/library"

func main() {
    lib := library.NewLibrary(&library.EmailNotifier{})

    // Librarian adds books and copies
    lib.AddBook("978-0132350884", "Clean Code", "Robert Martin")
    lib.AddCopy("978-0132350884", "copy-1")
    lib.AddCopy("978-0132350884", "copy-2")

    // Register members
    lib.RegisterMember(1, "Alice")
    lib.RegisterMember(2, "Bob")

    // Borrow
    lib.BorrowBook("978-0132350884", 1)  // Alice borrows copy-1
    lib.BorrowBook("978-0132350884", 2)  // Bob borrows copy-2

    // Charlie tries to borrow — no copies, gets reserved
    lib.RegisterMember(3, "Charlie")
    err := lib.BorrowBook("978-0132350884", 3)
    fmt.Println(err)  // "no available copies — added to reservation queue"

    // Alice returns — Charlie gets notified
    lib.ReturnBook("copy-1", "978-0132350884")
    // [Email to member 3] The book 'Clean Code' is now available for pickup!
}
```

---

## Extensions (interviewer may ask)
1. **Multiple notification channels:** Notify via both email and SMS (use a `MultiNotifier` that wraps several `Notifier`s).
2. **Book search:** Search by title, author, or ISBN.
3. **Fine payment:** Members must pay fines before borrowing more books.
4. **Book categories:** Fiction, Non-fiction, Reference — with different borrowing rules.

---

## Common Mistakes
- Confusing `Book` (catalog) with `BookCopy` (physical item) — members borrow copies, not catalog entries.
- Not using a mutex on shared maps (`books`, `members`) — data races in concurrent access.
- Not handling the reservation queue when a book is returned — members never get notified.
- Hardcoding the notifier (e.g., `sendEmail()`) instead of using an interface — not extensible.
- Forgetting the borrow limit (5 books) — members can borrow unlimited.

## Checklist Before Moving On
- [ ] Modeled Book vs. BookCopy distinction
- [ ] Used State for book copy lifecycle (Available, Borrowed, Reserved)
- [ ] Used Observer for reservation notifications
- [ ] Used Facade (Library) as the single entry point
- [ ] Made it thread-safe
