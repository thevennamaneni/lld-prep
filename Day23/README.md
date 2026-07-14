# Day 23 - LLD Problem: Elevator System

## Topic
**Elevator System** — models state machines, strategy (dispatch algorithms), and observer (floor requests). A classic LLD problem testing real-time system design.

---

## Why This Problem Matters
- It's a top-5 LLD problem at Amazon, Google, and Meta.
- It exercises **State pattern** (elevator states), **Strategy pattern** (dispatch algorithms), and **Observer** (request handling).
- It tests your ability to model concurrent state transitions.

---

## Requirements

**Functional:**
1. A building has N floors and M elevators.
2. Elevators move: idle → moving up → moving down → door open → door closed.
3. A passenger presses up/down button on a floor → a dispatcher assigns an elevator.
4. Inside the elevator, passenger presses a floor number → adds to destination queue.
5. Elevator processes requests in its current direction, then reverses (SCAN algorithm).
6. Door opens for a fixed time, then closes.

**Non-functional:**
7. Thread-safe: multiple elevators operate concurrently.
8. Extensible: new dispatch algorithms (nearest, least-load, zone-based).

---

## Design

### Entities
| Entity | Responsibility |
|--------|---------------|
| `Building` | Holds elevators and floor buttons |
| `Elevator` | One elevator car with state, current floor, requests |
| `ElevatorState` (interface) | Idle, MovingUp, MovingDown, DoorOpen |
| `Request` | Floor number + direction (up/down) |
| `Dispatcher` (interface) | Assigns elevators to floor requests |
| `Direction` enum | Up, Down, Idle |

### Patterns
- **State:** Elevator behavior changes based on state (Idle, MovingUp, MovingDown, DoorOpen).
- **Strategy:** `Dispatcher` interface — different algorithms (nearest, least-load).
- **Observer:** Floor buttons notify the dispatcher; dispatcher notifies elevators.

### Code

```go
package elevator

import (
    "fmt"
    "math"
    "sync"
    "time"
)

// === Enums ===
type Direction int
const (
    Up Direction = iota
    Down
    Idle
)
func (d Direction) String() string {
    return [...]string{"Up", "Down", "Idle"}[d]
}

// === Elevator State Interface ===
type ElevatorState interface {
    Move(elevator *Elevator)
    Name() string
}

// === Elevator (Context) ===
type Elevator struct {
    id         int
    currentFloor int
    direction  Direction
    state      ElevatorState
    requests   []int  // destination floors
    mu         sync.Mutex
}

func NewElevator(id, startFloor int) *Elevator {
    e := &Elevator{
        id:           id,
        currentFloor: startFloor,
        direction:    Idle,
    }
    e.state = &IdleState{}
    return e
}

func (e *Elevator) AddRequest(floor int) {
    e.mu.Lock()
    defer e.mu.Unlock()
    // Don't add duplicates
    for _, f := range e.requests {
        if f == floor { return }
    }
    e.requests = append(e.requests, floor)
    fmt.Printf("[Elevator %d] Request added for floor %d. Requests: %v\n", e.id, floor, e.requests)
}

func (e *Elevator) SetState(s ElevatorState) { e.state = s }
func (e *Elevator) Direction() Direction     { return e.direction }
func (e *Elevator) CurrentFloor() int         { return e.currentFloor }
func (e *Elevator) ID() int                   { return e.id }

func (e *Elevator) Run() {
    for {
        e.state.Move(e)
        time.Sleep(100 * time.Millisecond)  // simulate time between moves
    }
}

// === States ===
type IdleState struct{}

func (s *IdleState) Move(e *Elevator) {
    e.mu.Lock()
    defer e.mu.Unlock()

    if len(e.requests) == 0 {
        e.direction = Idle
        return
    }

    // Determine direction: up if next request is above, down if below
    target := e.requests[0]
    if target > e.currentFloor {
        e.direction = Up
        e.SetState(&MovingUpState{})
    } else if target < e.currentFloor {
        e.direction = Down
        e.SetState(&MovingDownState{})
    } else {
        // Already at target floor — open doors
        e.SetState(&DoorOpenState{})
    }
}
func (s *IdleState) Name() string { return "Idle" }

type MovingUpState struct{}

func (s *MovingUpState) Move(e *Elevator) {
    e.mu.Lock()
    defer e.mu.Unlock()

    e.currentFloor++
    fmt.Printf("[Elevator %d] Moving up: floor %d\n", e.id, e.currentFloor)

    // Check if this floor is a request
    for i, f := range e.requests {
        if f == e.currentFloor {
            // Reached a requested floor — remove it, open doors
            e.requests = append(e.requests[:i], e.requests[i+1:]...)
            e.SetState(&DoorOpenState{})
            return
        }
    }

    // No more requests above? Reverse direction
    hasAbove := false
    for _, f := range e.requests {
        if f > e.currentFloor { hasAbove = true; break }
    }
    if !hasAbove {
        e.direction = Down
        if len(e.requests) == 0 {
            e.SetState(&IdleState{})
        } else {
            e.SetState(&MovingDownState{})
        }
    }
}
func (s *MovingUpState) Name() string { return "MovingUp" }

type MovingDownState struct{}

func (s *MovingDownState) Move(e *Elevator) {
    e.mu.Lock()
    defer e.mu.Unlock()

    e.currentFloor--
    fmt.Printf("[Elevator %d] Moving down: floor %d\n", e.id, e.currentFloor)

    for i, f := range e.requests {
        if f == e.currentFloor {
            e.requests = append(e.requests[:i], e.requests[i+1:]...)
            e.SetState(&DoorOpenState{})
            return
        }
    }

    hasBelow := false
    for _, f := range e.requests {
        if f < e.currentFloor { hasBelow = true; break }
    }
    if !hasBelow {
        e.direction = Up
        if len(e.requests) == 0 {
            e.SetState(&IdleState{})
        } else {
            e.SetState(&MovingUpState{})
        }
    }
}
func (s *MovingDownState) Name() string { return "MovingDown" }

type DoorOpenState struct{}

func (s *DoorOpenState) Move(e *Elevator) {
    fmt.Printf("[Elevator %d] Door opening at floor %d...\n", e.id, e.currentFloor)
    time.Sleep(1 * time.Second)  // simulate door open time
    fmt.Printf("[Elevator %d] Door closing...\n", e.id)
    time.Sleep(500 * time.Millisecond)

    e.mu.Lock()
    defer e.mu.Unlock()
    if len(e.requests) == 0 {
        e.direction = Idle
        e.SetState(&IdleState{})
    } else {
        target := e.requests[0]
        if target > e.currentFloor {
            e.direction = Up
            e.SetState(&MovingUpState{})
        } else if target < e.currentFloor {
            e.direction = Down
            e.SetState(&MovingDownState{})
        }
    }
}
func (s *DoorOpenState) Name() string { return "DoorOpen" }

// === Dispatcher (Strategy) ===
type Dispatcher interface {
    Assign(elevators []*Elevator, requestedFloor int, direction Direction) *Elevator
}

type NearestDispatcher struct{}

func (d *NearestDispatcher) Assign(elevators []*Elevator, floor int, dir Direction) *Elevator {
    bestElevator := (*Elevator)(nil)
    minDistance := math.MaxInt

    for _, e := range elevators {
        e.mu.Lock()
        dist := abs(e.currentFloor - floor)
        // Prefer elevators that are idle or moving in the same direction
        if e.direction == Idle || e.direction == dir {
            if dist < minDistance {
                minDistance = dist
                bestElevator = e
            }
        }
        e.mu.Unlock()
    }
    return bestElevator
}

func abs(x int) int { if x < 0 { return -x }; return x }

// === Building ===
type Building struct {
    elevators   []*Elevator
    dispatcher Dispatcher
}

func NewBuilding(numElevators, numFloors int, dispatcher Dispatcher) *Building {
    elevators := []*Elevator{}
    for i := 0; i < numElevators; i++ {
        e := NewElevator(i+1, 0)
        elevators = append(elevators, e)
        go e.Run()  // start the elevator's event loop
    }
    return &Building{elevators: elevators, dispatcher: dispatcher}
}

// Called when someone presses the up/down button on a floor
func (b *Building) RequestElevator(floor int, direction Direction) {
    elevator := b.dispatcher.Assign(b.elevators, floor, direction)
    if elevator == nil {
        fmt.Println("No available elevator")
        return
    }
    elevator.AddRequest(floor)
    fmt.Printf("[Building] Assigned elevator %d to floor %d (%s)\n",
        elevator.ID(), floor, direction)
}

// Called when someone presses a floor button inside the elevator
func (b *Building) RequestFloor(elevatorID, floor int) {
    for _, e := range b.elevators {
        if e.ID() == elevatorID {
            e.AddRequest(floor)
            return
        }
    }
}
```

```go
package main

import "yourmodule/elevator"

func main() {
    building := elevator.NewBuilding(2, 10, &elevator.NearestDispatcher{})

    // Someone on floor 5 presses "up"
    building.RequestElevator(5, elevator.Up)
    // Someone on floor 3 presses "down"
    building.RequestElevator(3, elevator.Down)

    // Inside elevator 1, press floor 8
    building.RequestFloor(1, 8)

    // Let it run...
    select {}  // block forever (elevators run in goroutines)
}
```

---

## Extensions (interviewer may ask)
1. **Different dispatch algorithms:** `LeastLoadDispatcher` (assign the elevator with fewest requests), `ZoneDispatcher` (each elevator handles a floor range).
2. **Weight sensor:** Don't accept more passengers if elevator is at capacity.
3. **Priority requests:** Emergency/VIP requests get immediate dispatch.
4. **Multiple stops optimization:** Use the SCAN/elevator algorithm properly (already partially implemented).

---

## Common Mistakes
- Modeling elevator as a single `if direction == up` block instead of the State pattern — becomes unmaintainable.
- Not making it thread-safe — multiple elevators sharing state without locks causes data races.
- Infinite loops in `Run()` without a sleep — busy-waiting consumes CPU.
- Not handling the "no requests" case — elevator should go idle, not crash.
- Forgetting to remove fulfilled requests from the queue.

## Checklist Before Moving On
- [ ] Implemented the core Elevator with State pattern (Idle, MovingUp, MovingDown, DoorOpen)
- [ ] Used Strategy for the dispatcher
- [ ] Made it thread-safe with mutexes
- [ ] Ran elevators concurrently in goroutines
- [ ] Can explain the SCAN-like request processing
