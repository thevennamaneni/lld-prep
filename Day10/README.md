# Day 10 - Creational Patterns: Prototype & Object Pool

## Topic
**Prototype** (clone existing objects) and **Object Pool** (reuse expensive objects). These are less common but appear in specific LLD scenarios.

---

## Why It Matters
- Prototype is asked when object creation is expensive (e.g., parsing a config, building a complex object) and you want to copy a pre-built template.
- Object Pool appears in resource management problems (connection pools, thread pools, game entity pools).
- Showing you know these "lesser" patterns signals depth beyond the basics.

---

## 1. Prototype Pattern

**Definition:** Create new objects by **cloning an existing object** (the prototype), rather than constructing from scratch.

### When to Use
- Object creation is expensive (DB query, network call, complex computation to populate fields).
- You need many similar objects that differ in only a few fields.
- You want to avoid subclassing for creation.

### Go Implementation
Go doesn't have a built-in `clone()` like Java's `Cloneable`. You implement a `Clone()` method manually.

```go
type Document struct {
    title    string
    content  string
    metadata map[string]string  // note: map is a reference type!
}

func NewDocument(title, content string) *Document {
    return &Document{
        title:   title,
        content: content,
        metadata: map[string]string{
            "author": "default",
            "format": "markdown",
        },
    }
}

// Clone performs a DEEP copy (critical for maps and slices!)
func (d *Document) Clone() *Document {
    clonedMetadata := make(map[string]string)
    for k, v := range d.metadata {
        clonedMetadata[k] = v
    }
    return &Document{
        title:    d.title,
        content:  d.content,
        metadata: clonedMetadata,  // independent copy
    }
}
```

### Shallow vs. Deep Copy (CRITICAL)
```go
// SHALLOW copy: cloned.metadata points to the SAME map
clone.metadata = d.metadata  // mutating clone.metadata affects original!

// DEEP copy: cloned.metadata is a NEW map with copied entries
clonedMetadata := make(map[string]string)
for k, v := range d.metadata { clonedMetadata[k] = v }
clone.metadata = clonedMetadata  // independent
```

**Rule:** Slices, maps, and pointers in Go are reference types. A shallow copy shares them. For a true prototype clone, you must deep-copy these.

### Prototype Registry
A registry stores pre-built prototypes that can be cloned on demand:

```go
type PrototypeRegistry struct {
    prototypes map[string]*Document
}

func NewRegistry() *PrototypeRegistry {
    return &PrototypeRegistry{prototypes: map[string]*Document{}}
}

func (r *PrototypeRegistry) Register(name string, doc *Document) {
    r.prototypes[name] = doc
}

func (r *PrototypeRegistry) Get(name string) *Document {
    if proto, ok := r.prototypes[name]; ok {
        return proto.Clone()  // always return a clone
    }
    return nil
}
```

---

## 2. Object Pool Pattern

**Definition:** Reuse objects from a pool instead of creating and destroying them. Useful when object creation/destruction is expensive.

### When to Use
- Database connections (creating a TCP connection is slow).
- Thread/goroutine pools.
- Game entities (bullets, particles — create once, reuse).
- Buffer pools (e.g., `sync.Pool` in Go's stdlib).

### Go Implementation
```go
type Connection struct {
    id     int
    inUse  bool
}

func (c *Connection) Query(sql string) string {
    return fmt.Sprintf("[Conn %d] Executed: %s", c.id, sql)
}

type ConnectionPool struct {
    connections []*Connection
    mu          sync.Mutex
}

func NewConnectionPool(size int) *ConnectionPool {
    pool := &ConnectionPool{connections: make([]*Connection, size)}
    for i := 0; i < size; i++ {
        pool.connections[i] = &Connection{id: i}
    }
    return pool
}

func (p *ConnectionPool) Acquire() (*Connection, error) {
    p.mu.Lock()
    defer p.mu.Unlock()
    for _, conn := range p.connections {
        if !conn.inUse {
            conn.inUse = true
            return conn, nil
        }
    }
    return nil, errors.New("no available connections")
}

func (p *ConnectionPool) Release(conn *Connection) {
    p.mu.Lock()
    defer p.mu.Unlock()
    conn.inUse = false  // return to pool, don't destroy
}
```

### Go's `sync.Pool` (stdlib)
For non-identity-specific objects (e.g., buffers), Go's `sync.Pool` is built-in:
```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func ProcessRequest(data []byte) {
    buf := bufPool.Get().(*bytes.Buffer)
    defer bufPool.Put(buf)
    defer buf.Reset()  // clean before returning to pool
    buf.Write(data)
    // use buf...
}
```
> `sync.Pool` objects can be garbage collected at any time — don't use it for objects with identity or lifecycle requirements.

---

## Exercise: Design a Game Entity System

**Requirements:**
1. A `Monster` struct with: name, health, attack power, and a list of abilities (slice).
2. Creating a `Monster` from scratch is expensive (abilities are "loaded from config").
3. Use the **Prototype pattern** — pre-build prototype monsters, clone them for each spawn.
4. A `MonsterSpawner` that holds a registry of prototypes and spawns clones.
5. Use the **Object Pool** for `Bullet` objects — bullets are created/destroyed frequently in combat; reuse them.
6. Demonstrate deep-copy correctness: mutating a cloned monster's abilities must not affect the prototype.

<details>
<summary>Reference Solution</summary>

```go
package game

import (
    "fmt"
    "sync"
)

// === Prototype Pattern: Monster ===

type Monster struct {
    name       string
    health     int
    attack     int
    abilities  []string  // slice — must deep-copy!
}

func NewMonster(name string, health, attack int, abilities []string) *Monster {
    // Simulate expensive creation (e.g., loading from config)
    abs := make([]string, len(abilities))
    copy(abs, abilities)
    return &Monster{name: name, health: health, attack: attack, abilities: abs}
}

// Clone — deep copy
func (m *Monster) Clone() *Monster {
    clonedAbilities := make([]string, len(m.abilities))
    copy(clonedAbilities, m.abilities)
    return &Monster{
        name:      m.name,
        health:    m.health,
        attack:    m.attack,
        abilities: clonedAbilities,
    }
}

func (m *Monster) AddAbility(ability string) {
    m.abilities = append(m.abilities, ability)
}

func (m *Monster) String() string {
    return fmt.Sprintf("%s (HP:%d ATK:%d Abilities:%v)", m.name, m.health, m.attack, m.abilities)
}

// === Prototype Registry + Spawner ===
type MonsterSpawner struct {
    prototypes map[string]*Monster
}

func NewMonsterSpawner() *MonsterSpawner {
    return &MonsterSpawner{prototypes: map[string]*Monster{}}
}

func (s *MonsterSpawner) Register(name string, proto *Monster) {
    s.prototypes[name] = proto
}

func (s *MonsterSpawner) Spawn(name string) *Monster {
    if proto, ok := s.prototypes[name]; ok {
        return proto.Clone()  // always returns a fresh clone
    }
    return nil
}

// === Object Pool Pattern: Bullet ===

type Bullet struct {
    x, y    float64
    active  bool
}

func (b *Bullet) Fire(x, y float64) {
    b.x, b.y, b.active = x, y, true
}

func (b *Bullet) Reset() {
    b.x, b.y, b.active = 0, 0, false
}

func (b *Bullet) IsActive() bool { return b.active }

type BulletPool struct {
    bullets []*Bullet
    mu      sync.Mutex
}

func NewBulletPool(size int) *BulletPool {
    bp := &BulletPool{bullets: make([]*Bullet, size)}
    for i := 0; i < size; i++ {
        bp.bullets[i] = &Bullet{}
    }
    return bp
}

func (p *BulletPool) Acquire() (*Bullet, error) {
    p.mu.Lock()
    defer p.mu.Unlock()
    for _, b := range p.bullets {
        if !b.active {
            return b, nil
        }
    }
    return nil, fmt.Errorf("no bullets available")
}

func (p *BulletPool) Release(b *Bullet) {
    b.Reset()
}
```

```go
package main

import "yourmodule/game"

func main() {
    // === Prototype: register expensive-to-create monsters ===
    spawner := game.NewMonsterSpawner()
    spawner.Register("goblin", game.NewMonster("Goblin", 50, 10, []string{"bite", "scratch"}))
    spawner.Register("dragon", game.NewMonster("Dragon", 500, 50, []string{"fireball", "fly", "tail-whip"}))

    // Clone them cheaply:
    g1 := spawner.Spawn("goblin")
    g2 := spawner.Spawn("goblin")  // independent clone
    g1.AddAbility("poison")         // doesn't affect g2 or prototype

    // === Object Pool: reuse bullets ===
    pool := game.NewBulletPool(10)
    b1, _ := pool.Acquire()
    b1.Fire(100, 200)
    // ... use bullet ...
    pool.Release(b1)  // returned to pool, not destroyed
    b2, _ := pool.Acquire()  // may reuse the same bullet
}
```

**Design decisions:**
- `Monster.Clone()` deep-copies the abilities slice — mutating a clone doesn't affect the prototype or other clones.
- `MonsterSpawner` holds prototypes and always returns clones.
- `BulletPool` reuses `Bullet` objects — no allocation in the hot path.
</details>

---

## Common Mistakes
- **Shallow copy instead of deep copy** in Prototype — maps/slices are shared, mutations leak. This is the #1 bug with this pattern in Go.
- Not resetting objects in Object Pool before reuse — stale state causes bugs.
- Using `sync.Pool` for objects with identity (connections, sessions) — it can GC them at any time. Use a custom pool for those.
- Forgetting to lock the pool — race conditions when acquiring/releasing concurrently.

## Checklist Before Moving On
- [ ] Can implement Prototype with deep copy (handles slices, maps, pointers)
- [ ] Can implement an Object Pool with mutex protection
- [ ] Understand when to use a custom pool vs. `sync.Pool`
- [ ] Solved the Game Entity System exercise
