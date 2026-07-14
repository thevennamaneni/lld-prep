# Day 26 - LLD Problem: Ride-Sharing System (Uber/Lyft)

## Topic
**Ride-Sharing System** (Uber/Lyft) — models users, drivers, rides, matching, and pricing. Exercises Strategy (pricing/matching), Observer (driver notifications), and Factory (ride creation).

---

## Why This Problem Matters
- It's a FAANG favorite (Uber, Lyft, Meta all ask variants).
- It combines multiple patterns in one problem — realistic for senior interviews.
- It tests concurrency (multiple rides happening simultaneously) and real-time matching.

---

## Requirements

**Functional:**
1. Two user types: Riders and Drivers.
2. A Rider requests a ride (pickup, dropoff location).
3. The system finds nearby Drivers (within a radius) and notifies them.
4. A Driver accepts or rejects the ride.
5. First driver to accept gets the ride.
6. Ride states: Requested → DriverAssigned → Ongoing → Completed.
7. Fare calculated based on distance + surge multiplier.

**Non-functional:**
8. Thread-safe (concurrent ride requests and driver accepts).
9. Extensible: new pricing strategies, new matching strategies.

---

## Design

### Entities
| Entity | Responsibility |
|--------|---------------|
| `User` | Base: id, name, location |
| `Rider` | User who requests rides |
| `Driver` | User who accepts rides; has vehicle, status |
| `Ride` | One trip: rider, driver, pickup, dropoff, state, fare |
| `Location` | Lat/Long coordinates |
| `PricingStrategy` (interface) | Different fare calculations |
| `MatchingStrategy` (interface) | Different driver-matching algorithms |
| `Notifier` (interface) | Notify drivers of new ride requests |

### Patterns
- **Strategy:** `PricingStrategy` (distance-based, surge, flat) and `MatchingStrategy` (nearest, highest-rated).
- **Observer:** Drivers subscribe to ride requests in their area.
- **State:** Ride lifecycle (Requested → Assigned → Ongoing → Completed).
- **Factory:** `NewRide()` creates rides with initial state.

### Code (Core Structure)

```go
package rideshare

import (
    "fmt"
    "math"
    "sync"
)

// === Location ===
type Location struct {
    Lat, Lng float64
}

func (l Location) DistanceTo(other Location) float64 {
    // Simplified: Euclidean distance (use Haversine in real GPS)
    return math.Sqrt(math.Pow(l.Lat-other.Lat, 2) + math.Pow(l.Lng-other.Lng, 2))
}

// === Enums ===
type RideState int
const (
    Requested RideState = iota
    DriverAssigned
    Ongoing
    Completed
    Cancelled
)
func (s RideState) String() string {
    return [...]string{"Requested", "DriverAssigned", "Ongoing", "Completed", "Cancelled"}[s]
}

type DriverStatus int
const (
    Available DriverStatus = iota
    Busy
    Offline
)

// === Driver ===
type Driver struct {
    id       int
    name     string
    location Location
    status   DriverStatus
    rating   float64
    mu       sync.Mutex
}

func NewDriver(id int, name string, loc Location, rating float64) *Driver {
    return &Driver{id: id, name: name, location: loc, rating: rating, status: Available}
}

func (d *Driver) Status() DriverStatus {
    d.mu.Lock()
    defer d.mu.Unlock()
    return d.status
}

func (d *Driver) SetStatus(s DriverStatus) {
    d.mu.Lock()
    defer d.mu.Unlock()
    d.status = s
}

func (d *Driver) Location() Location {
    d.mu.Lock()
    defer d.mu.Unlock()
    return d.location
}

func (d *Driver) UpdateLocation(loc Location) {
    d.mu.Lock()
    defer d.mu.Unlock()
    d.location = loc
}

// === Rider ===
type Rider struct {
    id   int
    name string
}

func NewRider(id int, name string) *Rider { return &Rider{id: id, name: name} }

// === Ride ===
type Ride struct {
    id          int
    rider       *Rider
    driver      *Driver
    pickup      Location
    dropoff     Location
    state       RideState
    fare        float64
    mu          sync.Mutex
}

func NewRide(id int, rider *Rider, pickup, dropoff Location) *Ride {
    return &Ride{
        id:      id,
        rider:   rider,
        pickup:  pickup,
        dropoff: dropoff,
        state:   Requested,
    }
}

func (r *Ride) State() RideState {
    r.mu.Lock()
    defer r.mu.Unlock()
    return r.state
}

func (r *Ride) AssignDriver(d *Driver) bool {
    r.mu.Lock()
    defer r.mu.Unlock()
    if r.state != Requested {
        return false  // already assigned or cancelled
    }
    if d.Status() != Available {
        return false
    }
    r.driver = d
    r.state = DriverAssigned
    d.SetStatus(Busy)
    return true
}

func (r *Ride) Start() {
    r.mu.Lock()
    defer r.mu.Unlock()
    if r.state == DriverAssigned {
        r.state = Ongoing
    }
}

func (r *Ride) Complete(fare float64) {
    r.mu.Lock()
    defer r.mu.Unlock()
    if r.state == Ongoing {
        r.state = Completed
        r.fare = fare
        if r.driver != nil {
            r.driver.SetStatus(Available)
        }
    }
}

func (r *Ride) Cancel() {
    r.mu.Lock()
    defer r.mu.Unlock()
    if r.state == Requested || r.state == DriverAssigned {
        r.state = Cancelled
        if r.driver != nil {
            r.driver.SetStatus(Available)
        }
    }
}

// === Pricing Strategy ===
type PricingStrategy interface {
    CalculateFare(pickup, dropoff Location) float64
}

type DistancePricing struct {
    perUnitRate float64
}

func NewDistancePricing(rate float64) *DistancePricing {
    return &DistancePricing{perUnitRate: rate}
}

func (p *DistancePricing) CalculateFare(pickup, dropoff Location) float64 {
    return pickup.DistanceTo(dropoff) * p.perUnitRate
}

type SurgePricing struct {
    base    *DistancePricing
    multiplier float64
}

func NewSurgePricing(base *DistancePricing, mult float64) *SurgePricing {
    return &SurgePricing{base: base, multiplier: mult}
}

func (s *SurgePricing) CalculateFare(pickup, dropoff Location) float64 {
    return s.base.CalculateFare(pickup, dropoff) * s.multiplier
}

// === Matching Strategy ===
type MatchingStrategy interface {
    FindDriver(drivers []*Driver, pickup Location) *Driver
}

type NearestDriverMatch struct{}

func (m *NearestDriverMatch) FindDriver(drivers []*Driver, pickup Location) *Driver {
    var best *Driver
    minDist := math.MaxFloat64
    for _, d := range drivers {
        if d.Status() != Available {
            continue
        }
        dist := d.Location().DistanceTo(pickup)
        if dist < minDist {
            minDist = dist
            best = d
        }
    }
    return best
}

type HighestRatedMatch struct {
    minRating float64
}

func NewHighestRatedMatch(minRating float64) *HighestRatedMatch {
    return &HighestRatedMatch{minRating: minRating}
}

func (m *HighestRatedMatch) FindDriver(drivers []*Driver, pickup Location) *Driver {
    var best *Driver
    bestRating := m.minRating
    for _, d := range drivers {
        if d.Status() != Available {
            continue
        }
        if d.rating >= bestRating {
            bestRating = d.rating
            best = d
        }
    }
    return best
}

// === Ride Service (Facade) ===
type RideService struct {
    riders    []*Rider
    drivers   []*Driver
    pricing   PricingStrategy
    matching  MatchingStrategy
    nextRideID int
    mu        sync.Mutex
}

func NewRideService(pricing PricingStrategy, matching MatchingStrategy) *RideService {
    return &RideService{pricing: pricing, matching: matching}
}

func (s *RideService) AddDriver(d *Driver) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.drivers = append(s.drivers, d)
}

func (s *RideService) AddRider(r *Rider) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.riders = append(s.riders, r)
}

func (s *RideService) RequestRide(rider *Rider, pickup, dropoff Location) (*Ride, error) {
    s.mu.Lock()
    drivers := make([]*Driver, len(s.drivers))
    copy(drivers, s.drivers)
    s.nextRideID++
    rideID := s.nextRideID
    s.mu.Unlock()

    ride := NewRide(rideID, rider, pickup, dropoff)
    fmt.Printf("[Service] Ride %d requested by %s\n", rideID, rider.name)

    // Find a driver
    driver := s.matching.FindDriver(drivers, pickup)
    if driver == nil {
        return ride, fmt.Errorf("no drivers available")
    }

    if ride.AssignDriver(driver) {
        fmt.Printf("[Service] Driver %s assigned to ride %d\n", driver.name, rideID)
    } else {
        return ride, fmt.Errorf("driver could not be assigned")
    }

    return ride, nil
}

func (s *RideService) CompleteRide(ride *Ride) {
    fare := s.pricing.CalculateFare(ride.pickup, ride.dropoff)
    ride.Complete(fare)
    fmt.Printf("[Service] Ride %d completed. Fare: $%.2f\n", ride.id, fare)
}
```

```go
package main

import "yourmodule/rideshare"

func main() {
    service := rideshare.NewRideService(
        rideshare.NewSurgePricing(rideshare.NewDistancePricing(10.0), 1.5),
        &rideshare.NearestDriverMatch{},
    )

    // Register drivers
    service.AddDriver(rideshare.NewDriver(1, "Alice", rideshare.Location{Lat: 1.0, Lng: 1.0}, 4.8))
    service.AddDriver(rideshare.NewDriver(2, "Bob", rideshare.Location{Lat: 5.0, Lng: 5.0}, 4.5))

    // Register rider
    rider := rideshare.NewRider(101, "Charlie")
    service.AddRider(rider)

    // Request ride
    ride, err := service.RequestRide(rider,
        rideshare.Location{Lat: 1.1, Lng: 1.1},  // pickup
        rideshare.Location{Lat: 3.0, Lng: 3.0},  // dropoff
    )
    if err != nil { fmt.Println(err) }

    // Complete ride
    service.CompleteRide(ride)
}
```

---

## Extensions (interviewer may ask)
1. **Multiple drivers notified (Observer):** Notify all nearby drivers; first to accept gets the ride (need an atomic "claim" with a mutex).
2. **Surge zones:** Different multipliers based on geographic zones (Strategy + Factory).
3. **Ride cancellation:** Rider cancels within 2 min → no charge; after 2 min → cancellation fee.
4. **Driver earnings tracking:** Track each driver's total earnings over time.
5. **Rating system:** After ride, rider rates driver and vice versa; affects matching.

---

## Common Mistakes
- Not making ride assignment atomic — two drivers could "accept" the same ride. Use a mutex.
- Not releasing the driver (setting back to Available) when ride completes/cancels.
- Hardcoding pricing — always use a Strategy interface.
- Forgetting that matching should only consider Available drivers.
- Not handling the "no drivers available" case gracefully.

## Checklist Before Moving On
- [ ] Implemented Rider, Driver, Ride entities
- [ ] Used Strategy for pricing and matching
- [ ] Used State for ride lifecycle
- [ ] Made ride assignment thread-safe (atomic accept)
- [ ] Can articulate how to add surge pricing or new matching algorithms
