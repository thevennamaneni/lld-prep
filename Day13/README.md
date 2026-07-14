# Day 13 - Structural Patterns: Composite, Bridge & Flyweight

## Topic
**Composite** (tree structures), **Bridge** (decouple abstraction from implementation), and **Flyweight** (share memory for many similar objects). These are advanced structural patterns.

---

## Why It Matters
- Composite is essential for hierarchical LLD problems (file systems, org charts, UI component trees).
- Bridge separates "what" from "how" — appears in cross-cutting concerns (e.g., shape × renderer).
- Flyweight optimizes memory — relevant when problems mention "thousands of objects."

---

## 1. Composite Pattern

**Definition:** Compose objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions uniformly.

### When to Use
- Tree structures: file systems (files + folders), UI components (buttons + panels), org charts (employees + managers).
- You want clients to treat leaf nodes and composite nodes the same way.

### Go Implementation
Both `Leaf` and `Composite` implement the same interface. `Composite` holds children (which can be leaves or other composites).

```go
// === Component interface (uniform for leaves and composites) ===
type FileSystemComponent interface {
    Name() string
    Size() int
    Display(indent string)
}

// === Leaf (file) ===
type File struct {
    name string
    size int
}

func NewFile(name string, size int) *File {
    return &File{name: name, size: size}
}

func (f *File) Name() string  { return f.name }
func (f *File) Size() int     { return f.size }
func (f *File) Display(indent string) {
    fmt.Printf("%s📄 %s (%d bytes)\n", indent, f.name, f.size)
}

// === Composite (folder) ===
type Folder struct {
    name     string
    children []FileSystemComponent  // can hold Files or Folders
}

func NewFolder(name string) *Folder {
    return &Folder{name: name}
}

func (f *Folder) Name() string { return f.name }

func (f *Folder) Add(child FileSystemComponent) {
    f.children = append(f.children, child)
}

func (f *Folder) Size() int {
    total := 0
    for _, child := range f.children {
        total += child.Size()
    }
    return total
}

func (f *Folder) Display(indent string) {
    fmt.Printf("%s📁 %s/ (%d bytes)\n", indent, f.name, f.Size())
    for _, child := range f.children {
        child.Display(indent + "  ")
    }
}

// Usage:
func main() {
    root := NewFolder("root")
    root.Add(NewFile("readme.txt", 100))
    root.Add(NewFile("config.json", 50))

    sub := NewFolder("src")
    sub.Add(NewFile("main.go", 200))
    sub.Add(NewFile("utils.go", 80))
    root.Add(sub)

    root.Display("")
    // 📁 root/ (430 bytes)
    //   📄 readme.txt (100 bytes)
    //   📄 config.json (50 bytes)
    //   📁 src/ (280 bytes)
    //     📄 main.go (200 bytes)
    //     📄 utils.go (80 bytes)

    fmt.Println("Total size:", root.Size())  // 430
}
```

**Key insight:** `Folder.Size()` recursively sums children. `Folder.Display()` recursively displays children. The client treats `File` and `Folder` the same — no type checks needed.

---

## 2. Bridge Pattern

**Definition:** Decouple an abstraction from its implementation so that the two can vary independently.

### When to Use
- You have two independent dimensions of variation (e.g., Shape × Renderer, Device × Remote).
- Inheritance would create a combinatorial explosion (CircleWithOpenGL, CircleWithDirectX, SquareWithOpenGL, ...).

### Example: Shape × Renderer
```go
// === Implementation interface (one dimension) ===
type Renderer interface {
    RenderCircle(radius float64)
    RenderSquare(side float64)
}

// === Concrete implementations (renderers) ===
type OpenGLRenderer struct{}
func (r *OpenGLRenderer) RenderCircle(radius float64) {
    fmt.Printf("[OpenGL] Drawing circle, radius %.1f\n", radius)
}
func (r *OpenGLRenderer) RenderSquare(side float64) {
    fmt.Printf("[OpenGL] Drawing square, side %.1f\n", side)
}

type DirectXRenderer struct{}
func (r *DirectXRenderer) RenderCircle(radius float64) {
    fmt.Printf("[DirectX] Drawing circle, radius %.1f\n", radius)
}
func (r *DirectXRenderer) RenderSquare(side float64) {
    fmt.Printf("[DirectX] Drawing square, side %.1f\n", side)
}

// === Abstraction (other dimension) — BRIDGED to Renderer ===
type Shape interface {
    Draw()
}

type Circle struct {
    radius   float64
    renderer Renderer  // bridge: shape holds a renderer
}

func NewCircle(radius float64, renderer Renderer) *Circle {
    return &Circle{radius: radius, renderer: renderer}
}

func (c *Circle) Draw() {
    c.renderer.RenderCircle(c.radius)
}

type Square struct {
    side     float64
    renderer Renderer
}

func NewSquare(side float64, renderer Renderer) *Square {
    return &Square{side: side, renderer: renderer}
}

func (s *Square) Draw() {
    c.renderer.RenderSquare(s.side)
}

// Usage:
func main() {
    gl := &OpenGLRenderer{}
    dx := &DirectXRenderer{}

    // Same shape, different renderers:
    circle := NewCircle(5.0, gl)
    circle.Draw()  // [OpenGL] Drawing circle, radius 5.0

    circle2 := NewCircle(5.0, dx)
    circle2.Draw()  // [DirectX] Drawing circle, radius 5.0

    square := NewSquare(3.0, gl)
    square.Draw()  // [OpenGL] Drawing square, side 3.0
}
```

**Key insight:** Without Bridge, you'd need `OpenGLCircle`, `DirectXCircle`, `OpenGLSquare`, `DirectXSquare` (4 classes). With Bridge, you have 2 renderers + 2 shapes = 4 structs, but they compose into 4 combinations without explicit classes. Adding a new shape or renderer doesn't multiply.

---

## 3. Flyweight Pattern

**Definition:** Share fine-grained objects efficiently to reduce memory usage. Common intrinsic (shared) state is separated from extrinsic (unique) state.

### When to Use
- You have a huge number of similar objects (e.g., 100,000 particles in a game, each with color and texture).
- Most state is identical (intrinsic) and can be shared.
- A small part of state varies per object (extrinsic: position, velocity).

### Go Implementation
A factory caches shared objects:

```go
// === Flyweight (shared object) ===
type TreeType struct {
    name   string
    color  string
    texture string
}

// === Flyweight factory (caches shared objects) ===
var (
    treeTypeCache = map[string]*TreeType{}
)

func GetTreeType(name, color, texture string) *TreeType {
    key := name + color + texture
    if tt, ok := treeTypeCache[key]; ok {
        return tt  // shared instance
    }
    tt := &TreeType{name: name, color: color, texture: texture}
    treeTypeCache[key] = tt
    return tt
}

// === Context (extrinsic state — unique per tree) ===
type Tree struct {
    x, y  int          // extrinsic: position (unique per tree)
    treeType *TreeType // intrinsic: shared type (color, texture, name)
}

func (t *Tree) Display() {
    fmt.Printf("Tree '%s' (%s) at (%d, %d)\n",
        t.treeType.name, t.treeType.color, t.x, t.y)
}

// === Forest (manages many trees) ===
type Forest struct {
    trees []*Tree
}

func (f *Forest) PlantTree(x, y int, name, color, texture string) {
    treeType := GetTreeType(name, color, texture)  // shared!
    tree := &Tree{x: x, y: y, treeType: treeType}
    f.trees = append(f.trees, tree)
}

// Usage:
func main() {
    forest := &Forest{}
    // Plant 100,000 trees — only 3 TreeType objects are created (shared)
    for i := 0; i < 100000; i++ {
        forest.PlantTree(i, 0, "Oak", "green", "rough")
    }
    for i := 0; i < 50000; i++ {
        forest.PlantTree(i, 10, "Pine", "dark green", "smooth")
    }
    // Memory: 150,000 Tree structs (with 2 ints + 1 pointer each)
    //         + only 2 TreeType objects shared across all
}
```

---

## Exercise: Design a File System with Composite + Flyweight

**Requirements:**
1. Use **Composite** for the file system hierarchy (files + folders).
2. Files have a "type" (text, image, video) with associated icon and default app.
3. Use **Flyweight** for file types — 1000 `.txt` files share one `FileType` object.
4. Use **Bridge** to separate the file system component from a "renderer" (console vs. JSON output).
5. Demonstrate: create a folder with many files of the same type; show they share the type object.

<details>
<summary>Reference Solution</summary>

```go
package filesystem

import "fmt"

// === Flyweight: shared file type ===
type FileType struct {
    extension  string
    icon       string
    defaultApp string
}

var fileTypeCache = map[string]*FileType{}

func GetFileType(ext, icon, app string) *FileType {
    if ft, ok := fileTypeCache[ext]; ok {
        return ft
    }
    ft := &FileType{extension: ext, icon: icon, defaultApp: app}
    fileTypeCache[ext] = ft
    return ft
}

// === Bridge: renderer interface ===
type Renderer interface {
    RenderFile(name string, ft *FileType)
    RenderFolder(name string, depth int)
}

type ConsoleRenderer struct{}
func (r *ConsoleRenderer) RenderFile(name string, ft *FileType) {
    fmt.Printf("  📄 %s [%s, %s]\n", name, ft.icon, ft.defaultApp)
}
func (r *ConsoleRenderer) RenderFolder(name string, depth int) {
    indent := ""
    for i := 0; i < depth; i++ { indent += "  " }
    fmt.Printf("%s📁 %s/\n", indent, name)
}

// === Composite: file system components ===
type FSComponent interface {
    Display(renderer Renderer, depth int)
}

type FileItem struct {
    name     string
    fileType *FileType  // flyweight — shared
    renderer Renderer   // bridge — pluggable
}

func NewFileItem(name string, ft *FileType, r Renderer) *FileItem {
    return &FileItem{name: name, fileType: ft, renderer: r}
}

func (f *FileItem) Display(renderer Renderer, depth int) {
    renderer.RenderFile(f.name, f.fileType)
}

type FolderItem struct {
    name     string
    children []FSComponent
}

func NewFolderItem(name string) *FolderItem {
    return &FolderItem{name: name}
}

func (f *FolderItem) Add(c FSComponent) {
    f.children = append(f.children, c)
}

func (f *FolderItem) Display(renderer Renderer, depth int) {
    renderer.RenderFolder(f.name, depth)
    for _, c := range f.children {
        c.Display(renderer, depth+1)
    }
}
```

```go
package main

import "yourmodule/filesystem"

func main() {
    renderer := &filesystem.ConsoleRenderer{}

    // Shared file types (flyweight):
    txtType := filesystem.GetFileType("txt", "📄", "Notepad")
    imgType := filesystem.GetFileType("jpg", "🖼️", "Photos")

    root := filesystem.NewFolderItem("root")
    root.Add(filesystem.NewFileItem("readme.txt", txtType, renderer))
    root.Add(filesystem.NewFileItem("notes.txt", txtType, renderer))  // shares txtType
    root.Add(filesystem.NewFileItem("photo.jpg", imgType, renderer))

    sub := filesystem.NewFolderItem("images")
    sub.Add(filesystem.NewFileItem("pic1.jpg", imgType, renderer))  // shares imgType
    sub.Add(filesystem.NewFileItem("pic2.jpg", imgType, renderer))  // shares imgType
    root.Add(sub)

    root.Display(renderer, 0)
}
```

**Design decisions:**
- **Composite:** `FolderItem` and `FileItem` share the `FSComponent` interface — folders contain files and other folders.
- **Flyweight:** `GetFileType` caches types — 1000 .txt files share one `FileType` object.
- **Bridge:** `Renderer` is separate from `FSComponent` — switch to `JSONRenderer` without touching components.
</details>

---

## Common Mistakes
- Composite without a uniform interface — if you need type checks (`if isFolder`), the pattern is broken.
- Bridge confused with Strategy — Bridge separates two dimensions permanently; Strategy swaps one algorithm.
- Flyweight without a factory/cache — the whole point is sharing; without the cache, you create duplicates.
- Forgetting that Flyweight's intrinsic state must be immutable (if mutated, all sharing objects are affected).

## Checklist Before Moving On
- [ ] Can implement Composite for a tree structure (files + folders)
- [ ] Can implement Bridge to separate two dimensions of variation
- [ ] Can implement Flyweight with a caching factory
- [ ] Understand the difference between Bridge (permanent decoupling) and Strategy (swappable algorithm)
- [ ] Solved the File System exercise
