# Day 22 - LLD Problem: Parking Lot System

## Topic
**Parking Lot** — the most classic LLD interview problem. Apply the full 6-step process to design and implement a parking lot system.

---

## Why This Problem Matters
- It's the #1 most-asked LLD problem across FAANG companies.
- It exercises multiple patterns: Strategy (pricing), Factory (vehicle/spot creation), Singleton (the lot itself), Observer (notifications).
- It tests your ability to model real-world entities and their relationships.

---

## Requirements (as an interviewer would state them)

**Functional:**
1. A parking lot has multiple floors, each with multiple spots.
2. Spots come in types: Compact, Large, Motorcycle, Handicapped.
3. Vehicles: Car, Motorcycle, Truck — each fits specific spot types.
4. A vehicle enters → assigned a spot → issued a ticket with entry time.
5. A vehicle exits → fee calculated based on duration and spot type → payment.
6. Display board on each floor shows available spots.

**Non-functional:**
7. Thread-safe (multiple vehicles can enter/exit simultaneously).
8. Extensible: new spot types or pricing strategies should be easy to add.

---

## Step-by-Step Design

### Step 1: Clarify (ask these in an interview)
- "Can a motorcycle park in a large spot?" → Yes (but inefficient).
- "Is payment by cash, card, or both?" → Let's support both via an interface.
- "Is there a max capacity?" → Yes, limited by spots.
- "Should I handle reserved spots?" → Out of scope for now.

### Step 2: Entities
| Noun | Entity | Responsibility |
|------|--------|---------------|
| ParkingLot | `ParkingLot` | Singleton, manages floors |
| Floor | `ParkingFloor` | Manages spots on one floor |
| Spot | `ParkingSpot` | One parking space |
| Vehicle | `Vehicle` (interface) | Car, Motorcycle, Truck |
| Ticket | `ParkingTicket` | Entry time, spot, vehicle |
| Payment | `Payment` (interface) | Cash, Card |
| Pricing | `PricingStrategy` (interface) | Hourly, flat, surge |
| DisplayBoard | `DisplayBoard` | Shows available spots |

### Step 3: Patterns
- **Singleton:** `ParkingLot` (one lot).
- **Factory:** `NewVehicle(type)` creates the right vehicle.
- **Strategy:** `PricingStrategy` — different rates for different spot types/times.
- **Observer:** `DisplayBoard` observes spot availability changes (optional).

### Step 4: Code

```go
package parkinglot

import (
    "fmt"
    "math"
    "sync"
    "time"
)

// === Enums ===
type VehicleType int
const (
    Motorcycle VehicleType = iota
    Car
    Truck
)

type SpotType int
const (
    MotorcycleSpot SpotType = iota
    CompactSpot
    LargeSpot
    HandicappedSpot
)

// === Vehicle (interface + concrete types) ===
type Vehicle interface {
    Type() VehicleType
    LicensePlate() string
    RequiredSpotType() SpotType
}

type CarVehicle struct {
    licensePlate string
}

func NewCar(plate string) *CarVehicle { return &CarVehicle{licensePlate: plate} }
func (c *CarVehicle) Type() VehicleType       { return Car }
func (c *CarVehicle) LicensePlate() string    { return c.licensePlate }
func (c *CarVehicle) RequiredSpotType() SpotType { return CompactSpot }

type MotorcycleVehicle struct {
    licensePlate string
}
func NewMotorcycle(plate string) *MotorcycleVehicle { return &MotorcycleVehicle{licensePlate: plate} }
func (m *MotorcycleVehicle) Type() VehicleType       { return Motorcycle }
func (m *MotorcycleVehicle) LicensePlate() string    { return m.licensePlate }
func (m *MotorcycleVehicle) RequiredSpotType() SpotType { return MotorcycleSpot }

type TruckVehicle struct {
    licensePlate string
}
func NewTruck(plate string) *TruckVehicle { return &TruckVehicle{licensePlate: plate} }
func (t *TruckVehicle) Type() VehicleType       { return Truck }
func (t *TruckVehicle) LicensePlate() string    { return t.licensePlate }
func (t *TruckVehicle) RequiredSpotType() SpotType { return LargeSpot }

// === Parking Spot ===
type ParkingSpot struct {
    id       int
    spotType SpotType
    vehicle  Vehicle  // nil when free
    mu       sync.Mutex
}

func NewParkingSpot(id int, spotType SpotType) *ParkingSpot {
    return &ParkingSpot{id: id, spotType: spotType}
}

func (s *ParkingSpot) IsFree() bool {
    s.mu.Lock()
    defer s.mu.Unlock()
    return s.vehicle == nil
}

func (s *ParkingSpot) Park(v Vehicle) bool {
    s.mu.Lock()
    defer s.mu.Unlock()
    if s.vehicle != nil {
        return false  // occupied
    }
    s.vehicle = v
    return true
}

func (s *ParkingSpot) RemoveVehicle() Vehicle {
    s.mu.Lock()
    defer s.mu.Unlock()
    v := s.vehicle
    s.vehicle = nil
    return v
}

func (s *ParkingSpot) SpotType() SpotType { return s.spotType }

// === Pricing Strategy ===
type PricingStrategy interface {
    CalculateFee(spotType SpotType, duration time.Duration) float64
}

type HourlyPricing struct{}
func (h *HourlyPricing) CalculateFee(spotType SpotType, duration time.Duration) float64 {
    hours := math.Ceil(duration.Hours())
    if hours < 1 { hours = 1 }
    rate := map[SpotType]float64{
        MotorcycleSpot: 1.0,
        CompactSpot:    2.0,
        LargeSpot:      3.0,
        HandicappedSpot: 1.0,
    }[spotType]
    return hours * rate
}

// === Ticket ===
type ParkingTicket struct {
    id        int
    vehicle   Vehicle
    spot      *ParkingSpot
    entryTime time.Time
    exitTime  time.Time
    fee       float64
    paid      bool
}

func NewTicket(id int, vehicle Vehicle, spot *ParkingSpot) *ParkingTicket {
    return &ParkingTicket{
        id:        id,
        vehicle:   vehicle,
        spot:      spot,
        entryTime: time.Now(),
    }
}

// === Payment ===
type PaymentMethod interface {
    Pay(amount float64) bool
}

type CashPayment struct{}
func (c *CashPayment) Pay(amount float64) bool { fmt.Printf("Paid $%.2f in cash\n", amount); return true }

type CardPayment struct{}
func (c *CardPayment) Pay(amount float64) bool { fmt.Printf("Paid $%.2f by card\n", amount); return true }

// === Parking Floor ===
type ParkingFloor struct {
    number  int
    spots   []*ParkingSpot
    mu      sync.Mutex
}

func NewParkingFloor(number int, spots []*ParkingSpot) *ParkingFloor {
    return &ParkingFloor{number: number, spots: spots}
}

func (f *ParkingFloor) FindFreeSpot(spotType SpotType) *ParkingSpot {
    f.mu.Lock()
    defer f.mu.Unlock()
    for _, spot := range f.spots {
        if spot.spotType == spotType && spot.IsFree() {
            return spot
        }
    }
    return nil
}

func (f *ParkingFloor) FreeSpots() map[SpotType]int {
    f.mu.Lock()
    defer f.mu.Unlock()
    result := map[SpotType]int{}
    for _, spot := range f.spots {
        if spot.vehicle == nil {
            result[spot.spotType]++
        }
    }
    return result
}

// === Parking Lot (Singleton) ===
type ParkingLot struct {
    floors   []*ParkingFloor
    pricing  PricingStrategy
    tickets  map[int]*ParkingTicket
    nextID   int
    mu       sync.Mutex
}

var (
    instance *ParkingLot
    once     sync.Once
)

func GetParkingLot(pricing PricingStrategy) *ParkingLot {
    once.Do(func() {
        instance = &ParkingLot{
            pricing: pricing,
            tickets: map[int]*ParkingTicket{},
        }
    })
    return instance
}

func (p *ParkingLot) AddFloor(floor *ParkingFloor) {
    p.floors = append(p.floors, floor)
}

func (p *ParkingLot) Park(vehicle Vehicle) (*ParkingTicket, error) {
    p.mu.Lock()
    defer p.mu.Unlock()

    spotType := vehicle.RequiredSpotType()
    for _, floor := range p.floors {
        spot := floor.FindFreeSpot(spotType)
        if spot != nil && spot.Park(vehicle) {
            p.nextID++
            ticket := NewTicket(p.nextID, vehicle, spot)
            p.tickets[ticket.id] = ticket
            fmt.Printf("Vehicle %s parked at floor %d, spot %d\n",
                vehicle.LicensePlate(), floor.number, spot.id)
            return ticket, nil
        }
    }
    return nil, fmt.Errorf("no free spot for %v", vehicle.Type())
}

func (p *ParkingLot) Unpark(ticketID int, payment PaymentMethod) error {
    p.mu.Lock()
    defer p.mu.Unlock()

    ticket, ok := p.tickets[ticketID]
    if !ok {
        return fmt.Errorf("ticket %d not found", ticketID)
    }
    if ticket.paid {
        return fmt.Errorf("ticket already paid")
    }

    ticket.exitTime = time.Now()
    duration := ticket.exitTime.Sub(ticket.entryTime)
    ticket.fee = p.pricing.CalculateFee(ticket.spot.SpotType(), duration)

    if !payment.Pay(ticket.fee) {
        return fmt.Errorf("payment failed")
    }

    ticket.paid = true
    ticket.spot.RemoveVehicle()
    delete(p.tickets, ticketID)

    fmt.Printf("Vehicle %s unparked. Duration: %v, Fee: $%.2f\n",
        ticket.vehicle.LicensePlate(), duration, ticket.fee)
    return nil
}
```

### Step 5: Edge Cases & Extensions
- **Lot full:** return error (handled).
- **Already parked:** check if vehicle is already in a spot (would need a vehicle→spot map).
- **Payment fails:** don't remove vehicle from spot (handled).
- **Extension: surge pricing** → new `SurgePricing` strategy, swap at runtime.
- **Extension: EV charging spots** → new `SpotType`, new vehicle type.

### Step 6: Discussion Points
- **Concurrency:** `sync.Mutex` on `ParkingSpot` and `ParkingLot` ensures thread-safe park/unpark.
- **Extensibility:** New vehicle types, spot types, pricing strategies — all via interfaces, no core changes.
- **Testing:** `PricingStrategy` and `PaymentMethod` are interfaces → mockable for unit tests.

---

## Exercise: Extend the Parking Lot

Add these features WITHOUT modifying existing code (as an interviewer would ask):

1. **Surge pricing:** During peak hours (6-9 AM, 4-7 PM), double the rate.
2. **Display board:** Each floor has a board showing free spots per type; updates when a vehicle parks/unparks.
3. **Monthly pass holders:** Members pay a flat fee, no per-hour charge.

> **Pattern hints:**
> - Surge pricing → new `PricingStrategy` implementation (Strategy pattern).
> - Display board → Observer on `ParkingFloor` (subscribe to spot changes).
> - Monthly pass → check membership in `Unpark`; if member, fee = 0.

---

## Common Mistakes
- Not using a `Vehicle` interface — hardcoding `Car` everywhere limits extensibility.
- Modeling "spot" and "spot type" as one thing — separate `ParkingSpot` (the physical space) from `SpotType` (the category).
- Not making it thread-safe — concurrent park operations corrupt spot state.
- Storing the ticket inside the vehicle (circular dependency) — keep ticket separate.
- Forgetting to remove the vehicle from the spot on unpark.

## Checklist Before Moving On
- [ ] Implemented the core Parking Lot (Park, Unpark, pricing)
- [ ] Used Singleton for ParkingLot, Strategy for pricing, Factory for vehicles
- [ ] Made it thread-safe with mutexes
- [ ] Attempted at least one extension (surge pricing or display board)
- [ ] Can articulate design decisions out loud
