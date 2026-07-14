# Day 16 - Behavioral Patterns: Command & State

## Topic
**Command** (encapsulate a request as an object) and **State** (behavior changes based on internal state). Both are common in LLD problems involving workflows, undo, or state machines.

---

## Why It Matters
- Command is the foundation of undo/redo, job queues, and macro recording — all common LLD requirements.
- State pattern appears in vending machines, elevators, and order lifecycles — classic LLD problems.
- Both demonstrate the "object-oriented behavior" that interviewers look for.

---

## 1. Command Pattern

**Definition:** Encapsulate a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

### When to Use
- Undo/redo functionality.
- Job queues / task schedulers.
- Macro recording (sequence of operations).
- Remote controls (button → command).

### Go Implementation
```go
// === Command interface ===
type Command interface {
    Execute() string
    Undo() string
}

// === Receiver (the thing that does the work) ===
type Light struct {
    isOn bool
    location string
}

func NewLight(location string) *Light { return &Light{location: location} }
func (l *Light) TurnOn() string  { l.isOn = true;  return l.location + " light on" }
func (l *Light) TurnOff() string { l.isOn = false; return l.location + " light off" }

// === Concrete commands ===
type TurnOnCommand struct {
    light *Light  // receiver
}

func NewTurnOnCommand(light *Light) *TurnOnCommand {
    return &TurnOnCommand{light: light}
}
func (c *TurnOnCommand) Execute() string { return c.light.TurnOn() }
func (c *TurnOnCommand) Undo() string    { return c.light.TurnOff() }

type TurnOffCommand struct {
    light *Light
}
func NewTurnOffCommand(light *Light) *TurnOffCommand {
    return &TurnOffCommand{light: light}
}
func (c *TurnOffCommand) Execute() string { return c.light.TurnOff() }
func (c *TurnOffCommand) Undo() string    { return c.light.TurnOn() }

// === Invoker (triggers commands, tracks history for undo) ===
type RemoteControl struct {
    history []Command  // stack of executed commands
}

func NewRemoteControl() *RemoteControl { return &RemoteControl{} }

func (r *RemoteControl) PressButton(cmd Command) string {
    result := cmd.Execute()
    r.history = append(r.history, cmd)  // record for undo
    return result
}

func (r *RemoteControl) PressUndo() string {
    if len(r.history) == 0 {
        return "Nothing to undo"
    }
    last := r.history[len(r.history)-1]
    r.history = r.history[:len(r.history)-1]
    return "Undo: " + last.Undo()
}

// Usage:
func main() {
    light := NewLight("Living Room")
    remote := NewRemoteControl()

    fmt.Println(remote.PressButton(NewTurnOnCommand(light)))   // "Living Room light on"
    fmt.Println(remote.PressButton(NewTurnOffCommand(light)))  // "Living Room light off"
    fmt.Println(remote.PressUndo())  // "Undo: Living Room light on"
    fmt.Println(remote.PressUndo())  // "Undo: Living Room light off"
}
```

**Key insight:** The `RemoteControl` (invoker) doesn't know WHAT the command does — it just calls `Execute()` and `Undo()`. This decouples the button from the receiver. You could swap `TurnOnLight` with `StartDishwasher` without changing the remote.

---

## 2. State Pattern

**Definition:** Allow an object to alter its behavior when its internal state changes. The object will appear to change its class.

### When to Use
- Vending machines (idle → has money → dispensing).
- Elevators (idle → moving → door open → door closed).
- Order lifecycles (created → paid → shipped → delivered).
- Media players (playing → paused → stopped).

### Go Implementation
The key: the "context" holds a reference to a `State` interface. Each state implementation handles events differently and transitions the context to a new state.

```go
// === State interface ===
type VendingState interface {
    InsertMoney(amount float64)
    SelectProduct(product string)
    Dispense()
}

// === Context ===
type VendingMachine struct {
    state       VendingState
    balance     float64
    selected    string
    products    map[string]float64
}

func NewVendingMachine() *VendingMachine {
    vm := &VendingMachine{
        products: map[string]float64{"soda": 1.50, "chips": 1.00, "candy": 0.75},
    }
    vm.state = &IdleState{vm: vm}  // start in idle state
    return vm
}

func (vm *VendingMachine) SetState(s VendingState) { vm.state = s }
func (vm *VendingMachine) InsertMoney(amount float64) { vm.state.InsertMoney(amount) }
func (vm *VendingMachine) SelectProduct(p string)     { vm.state.SelectProduct(p) }
func (vm *VendingMachine) Dispense()                  { vm.state.Dispense() }

// === Concrete states ===

type IdleState struct{ vm *VendingMachine }

func (s *IdleState) InsertMoney(amount float64) {
    s.vm.balance += amount
    fmt.Printf("Inserted $%.2f, balance: $%.2f\n", amount, s.vm.balance)
    s.vm.SetState(&HasMoneyState{vm: s.vm})
}
func (s *IdleState) SelectProduct(p string) {
    fmt.Println("Please insert money first")
}
func (s *IdleState) Dispense() {
    fmt.Println("Please insert money and select a product")
}

type HasMoneyState struct{ vm *VendingMachine }

func (s *HasMoneyState) InsertMoney(amount float64) {
    s.vm.balance += amount
    fmt.Printf("Added $%.2f, balance: $%.2f\n", amount, s.vm.balance)
}
func (s *HasMoneyState) SelectProduct(p string) {
    price, ok := s.vm.products[p]
    if !ok {
        fmt.Println("Product not found")
        return
    }
    if s.vm.balance < price {
        fmt.Printf("Insufficient funds: need $%.2f, have $%.2f\n", price, s.vm.balance)
        return
    }
    s.vm.selected = p
    s.vm.balance -= price
    fmt.Printf("Selected %s ($%.2f), balance: $%.2f\n", p, price, s.vm.balance)
    s.vm.SetState(&DispensingState{vm: s.vm})
}
func (s *HasMoneyState) Dispense() {
    fmt.Println("Select a product first")
}

type DispensingState struct{ vm *VendingMachine }

func (s *DispensingState) InsertMoney(amount float64) {
    fmt.Println("Dispensing in progress, please wait")
}
func (s *DispensingState) SelectProduct(p string) {
    fmt.Println("Dispensing in progress, please wait")
}
func (s *DispensingState) Dispense() {
    fmt.Printf("Dispensing %s...\n", s.vm.selected)
    s.vm.selected = ""
    fmt.Printf("Returning change: $%.2f\n", s.vm.balance)
    s.vm.balance = 0
    s.vm.SetState(&IdleState{vm: s.vm})  // back to idle
}

// Usage:
func main() {
    vm := NewVendingMachine()
    vm.SelectProduct("soda")   // "Please insert money first"
    vm.InsertMoney(2.00)       // balance $2.00
    vm.SelectProduct("soda")   // selected, balance $0.50
    vm.Dispense()              // dispenses, returns $0.50
}
```

**Key insight:** Each state handles the SAME methods differently. State transitions happen inside the state handlers — the context doesn't know the transition logic. Adding a new state (e.g., `OutOfStockState`) doesn't modify existing states.

### State vs. Strategy
| Aspect | Strategy | State |
|--------|---------|-------|
| Who changes it? | Client sets it externally | Object changes it internally |
| Purpose | Swap algorithms | Change behavior based on state |
| Lifecycle | Usually short-lived | Long-lived, stateful |
| Transitions | No transitions | States transition to each other |
| Example | Sort algorithm | Vending machine lifecycle |

---

## Exercise: Design a Media Player with State + Command

**Requirements:**
1. A `MediaPlayer` with states: `PlayingState`, `PausedState`, `StoppedState`.
2. Buttons (commands): `PlayCommand`, `PauseCommand`, `StopCommand`.
3. Each command behaves differently based on current state:
   - Play from Stopped → start playing. Play from Playing → no-op. Play from Paused → resume.
   - Pause from Playing → pause. Pause from others → no-op.
   - Stop from Playing/Paused → stop. Stop from Stopped → no-op.
4. Support undo (go back to previous state).
5. Track a history of commands for undo.

<details>
<summary>Reference Solution</summary>

```go
package mediaplayer

import "fmt"

// === State interface ===
type PlayerState interface {
    Play(player *MediaPlayer)
    Pause(player *MediaPlayer)
    Stop(player *MediaPlayer)
    Name() string
}

// === Context ===
type MediaPlayer struct {
    state         PlayerState
    previousState PlayerState  // for undo
}

func NewMediaPlayer() *MediaPlayer {
    return &MediaPlayer{state: &StoppedState{}}
}

func (p *MediaPlayer) SetState(s PlayerState) {
    p.previousState = p.state
    p.state = s
    fmt.Printf("State: %s → %s\n", p.previousState.Name(), s.Name())
}

func (p *MediaPlayer) Play()  { p.state.Play(p) }
func (p *MediaPlayer) Pause() { p.state.Pause(p) }
func (p *MediaPlayer) Stop()  { p.state.Stop(p) }

func (p *MediaPlayer) Undo() {
    if p.previousState != nil {
        fmt.Printf("Undo: %s → %s\n", p.state.Name(), p.previousState.Name())
        p.state = p.previousState
        p.previousState = nil
    }
}

// === Concrete states ===
type StoppedState struct{}
func (s *StoppedState) Play(p *MediaPlayer)  { p.SetState(&PlayingState{}) }
func (s *StoppedState) Pause(p *MediaPlayer) { fmt.Println("Can't pause: stopped") }
func (s *StoppedState) Stop(p *MediaPlayer)  { fmt.Println("Already stopped") }
func (s *StoppedState) Name() string         { return "Stopped" }

type PlayingState struct{}
func (s *PlayingState) Play(p *MediaPlayer)   { fmt.Println("Already playing") }
func (s *PlayingState) Pause(p *MediaPlayer)  { p.SetState(&PausedState{}) }
func (s *PlayingState) Stop(p *MediaPlayer)   { p.SetState(&StoppedState{}) }
func (s *PlayingState) Name() string          { return "Playing" }

type PausedState struct{}
func (s *PausedState) Play(p *MediaPlayer)    { p.SetState(&PlayingState{}) }  // resume
func (s *PausedState) Pause(p *MediaPlayer)   { fmt.Println("Already paused") }
func (s *PausedState) Stop(p *MediaPlayer)    { p.SetState(&StoppedState{}) }
func (s *PausedState) Name() string          { return "Paused" }

// === Commands (wrap state transitions for undo history) ===
type Command interface {
    Execute(player *MediaPlayer)
    Undo(player *MediaPlayer)
}

type PlayCommand struct{}
func (c *PlayCommand) Execute(p *MediaPlayer) { p.Play() }
func (c *PlayCommand) Undo(p *MediaPlayer)    { p.Undo() }

type PauseCommand struct{}
func (c *PauseCommand) Execute(p *MediaPlayer) { p.Pause() }
func (c *PauseCommand) Undo(p *MediaPlayer)    { p.Undo() }

type StopCommand struct{}
func (c *StopCommand) Execute(p *MediaPlayer) { p.Stop() }
func (c *StopCommand) Undo(p *MediaPlayer)    { p.Undo() }

// === Invoker ===
type Remote struct {
    history []Command
}
func NewRemote() *Remote { return &Remote{} }
func (r *Remote) Press(cmd Command, player *MediaPlayer) {
    cmd.Execute(player)
    r.history = append(r.history, cmd)
}
func (r *Remote) PressUndo(player *MediaPlayer) {
    if len(r.history) == 0 { return }
    last := r.history[len(r.history)-1]
    r.history = r.history[:len(r.history)-1]
    last.Undo(player)
}
```

```go
package main

import "yourmodule/mediaplayer"

func main() {
    player := mediaplayer.NewMediaPlayer()
    remote := mediaplayer.NewRemote()

    remote.Press(&mediaplayer.PlayCommand{}, player)   // Stopped → Playing
    remote.Press(&mediaplayer.PauseCommand{}, player)   // Playing → Paused
    remote.Press(&mediaplayer.PlayCommand{}, player)    // Paused → Playing (resume)
    remote.Press(&mediaplayer.StopCommand{}, player)    // Playing → Stopped
    remote.PressUndo(player)  // Stopped → Playing (undo)
    remote.PressUndo(player)  // Playing → Paused
}
```

**Design decisions:**
- **State:** `MediaPlayer` delegates to its current state; each state handles transitions.
- **Command:** `Remote` wraps operations for undo history.
- States don't know about commands; commands don't know about state internals — clean separation.
</details>

---

## Common Mistakes
- Command: putting business logic in the command instead of the receiver — commands should delegate, not implement.
- State: using `if state == X` instead of polymorphism — the whole point is to avoid conditionals.
- State: states not transitioning the context — the state must call `context.SetState(new)`.
- Confusing State with Strategy — State transitions internally; Strategy is set externally.

## Checklist Before Moving On
- [ ] Can implement Command with Execute/Undo and a history stack
- [ ] Can implement State with state transitions inside state handlers
- [ ] Understand the difference between State and Strategy
- [ ] Solved the Media Player exercise
