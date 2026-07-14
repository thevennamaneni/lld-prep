# Day 11 - Structural Patterns: Adapter & Facade

## Topic
**Structural patterns** deal with how classes/structs are composed. Today: **Adapter** (make incompatible interfaces work together) and **Facade** (simplify a complex subsystem with a unified interface).

---

## Why It Matters
- Adapter is essential when integrating third-party libraries or legacy code with your interfaces.
- Facade appears in almost every LLD problem — you need a "front door" to a complex subsystem.
- These are conceptually simple but interviewers test whether you can identify when they're needed.

---

## 1. Adapter Pattern

**Definition:** Convert the interface of a class into another interface clients expect. Adapter lets classes work together that otherwise couldn't because of incompatible interfaces.

### When to Use
- You have a third-party library with a different interface than your code expects.
- You want to unify multiple legacy implementations under one interface.
- You're migrating from one system to another and need to bridge them.

### Example: Payment Gateway Integration
Your system expects a `PaymentProcessor` interface, but a third-party Stripe library has different method names.

```go
// === Target interface (what your code expects) ===
type PaymentProcessor interface {
    Pay(amount float64, currency string) error
    Refund(transactionID string) error
}

// === Adaptee (third-party library, can't modify) ===
// Simulated Stripe library with a different interface:
type StripeClient struct {
    apiKey string
}

func (s *StripeClient) Charge(amount int, currencyCode string) (string, error) {
    // Stripe uses cents (int), your code uses dollars (float64)
    fmt.Printf("[Stripe] Charged %d %s\n", amount, currencyCode)
    return "stripe_txn_123", nil
}

func (s *StripeClient) RefundCharge(chargeID string) error {
    fmt.Printf("[Stripe] Refunded %s\n", chargeID)
    return nil
}

// === Adapter: makes StripeClient compatible with PaymentProcessor ===
type StripeAdapter struct {
    stripe *StripeClient
}

func NewStripeAdapter(apiKey string) *StripeAdapter {
    return &StripeAdapter{stripe: &StripeClient{apiKey: apiKey}}
}

// Convert float64 dollars -> int cents for Stripe
func (a *StripeAdapter) Pay(amount float64, currency string) error {
    cents := int(amount * 100)  // convert dollars to cents
    _, err := a.stripe.Charge(cents, currency)
    return err
}

// Map Refund -> RefundCharge
func (a *StripeAdapter) Refund(transactionID string) error {
    return a.stripe.RefundCharge(transactionID)
}

// === Another adapter for a different payment provider ===
type PayPalClient struct{}

func (p *PayPalClient) SendPayment(amount float64, curr string) (string, error) {
    fmt.Printf("[PayPal] Sent %.2f %s\n", amount, curr)
    return "paypal_txn_456", nil
}

type PayPalAdapter struct {
    paypal *PayPalClient
}

func NewPayPalAdapter() *PayPalAdapter {
    return &PayPalAdapter{paypal: &PayPalClient{}}
}

func (a *PayPalAdapter) Pay(amount float64, currency string) error {
    _, err := a.paypal.SendPayment(amount, currency)
    return err
}

func (a *PayPalAdapter) Refund(transactionID string) error {
    fmt.Printf("[PayPal] Refunded %s\n", transactionID)
    return nil
}

// === Client code: uses the unified interface ===
type CheckoutService struct {
    processor PaymentProcessor
}

func (c *CheckoutService) Checkout(amount float64, currency string) error {
    return c.processor.Pay(amount, currency)
}

// Usage:
func main() {
    // Swap implementations via adapters:
    stripeCheckout := &CheckoutService{processor: NewStripeAdapter("sk_test_xxx")}
    stripeCheckout.Checkout(99.99, "USD")

    paypalCheckout := &CheckoutService{processor: NewPayPalAdapter()}
    paypalCheckout.Checkout(49.50, "EUR")
}
```

**Key insight:** `CheckoutService` depends on `PaymentProcessor` (your interface). The adapters translate between your interface and each third-party library's interface. Adding a new payment provider = write a new adapter. No existing code changes.

---

## 2. Facade Pattern

**Definition:** Provide a unified, simplified interface to a complex subsystem. Facade hides the complexity behind a single "front door."

### When to Use
- A subsystem has many interacting parts (e.g., a "home theater" with TV, speakers, Blu-ray, lights, etc.).
- Clients shouldn't need to know the subsystem's internal complexity.
- You want to layer your subsystem (facade for external use, direct access for internal use).

### Example: Home Theater Facade
```go
// === Complex subsystem (many classes) ===
type TV struct{}
func (t *TV) On()        { fmt.Println("TV on") }
func (t *TV) SetInput(s string) { fmt.Printf("TV input: %s\n", s) }

type SoundSystem struct{}
func (s *SoundSystem) On()        { fmt.Println("Sound system on") }
func (s *SoundSystem) SetVolume(v int) { fmt.Printf("Volume: %d\n", v) }

type BluRayPlayer struct{}
func (b *BluRayPlayer) On()       { fmt.Println("Blu-ray on") }
func (b *BluRayPlayer) Play(movie string) { fmt.Printf("Playing: %s\n", movie) }

type Lights struct{}
func (l *Lights) Dim(level int) { fmt.Printf("Lights dimmed to %d%%\n", level) }

// === Facade: one simple interface ===
type HomeTheaterFacade struct {
    tv      *TV
    sound   *SoundSystem
    player  *BluRayPlayer
    lights  *Lights
}

func NewHomeTheater() *HomeTheaterFacade {
    return &HomeTheaterFacade{
        tv:     &TV{},
        sound:  &SoundSystem{},
        player: &BluRayPlayer{},
        lights: &Lights{},
    }
}

// One method that orchestrates all subsystems:
func (f *HomeTheaterFacade) WatchMovie(movie string) {
    fmt.Println("--- Preparing to watch movie ---")
    f.lights.Dim(10)
    f.tv.On()
    f.tv.SetInput("HDMI 1")
    f.sound.On()
    f.sound.SetVolume(7)
    f.player.On()
    f.player.Play(movie)
}

func (f *HomeTheaterFacade) EndMovie() {
    fmt.Println("--- Shutting down ---")
    f.player.On() // off
    f.sound.On()  // off
    f.lights.Dim(100)
    f.tv.On()     // off
}
```

**Key insight:** The client calls `homeTheater.WatchMovie("Inception")` instead of orchestrating 5 subsystems. The facade simplifies the interface without removing the subsystems (advanced users can still access them directly).

### Facade vs. Adapter
| Aspect | Adapter | Facade |
|--------|---------|--------|
| Purpose | Make incompatible interfaces compatible | Simplify a complex interface |
| Scope | One class | An entire subsystem |
| Existing interface | Incompatible with what client needs | Too complex for what client needs |
| Result | New interface matching client's expectation | Simpler interface hiding complexity |

---

## Exercise: Design a Travel Booking System

**Requirements:**
1. Subsystem components (don't modify them):
   - `FlightSearch` — `SearchFlights(from, to, date string) []Flight`
   - `HotelSearch` — `SearchHotels(city, checkIn, checkOut string) []Hotel`
   - `CarRentalSearch` — `SearchCars(city, pickUpDate, dropOffDate string) []Car`
2. Create a **Facade** `TravelFacade` with a single method `BookCompleteTrip(...)` that searches and "books" flights, hotels, and cars in one call.
3. Create an **Adapter** for a third-party airline API `LegacyAirlineAPI` that has a method `FindPlanes(src, dst, when string) []Plane` — adapt it to your `FlightSearch` interface.
4. The facade should simplify the booking process for the client.

<details>
<summary>Reference Solution</summary>

```go
package travel

import "fmt"

// === Data types ===
type Flight struct{ Airline, From, To, Date string; Price float64 }
type Hotel struct{ Name, City string; Price float64 }
type Car   struct{ Type, City string; Price float64 }
type Trip  struct{ Flight Flight; Hotel Hotel; Car Car; TotalCost float64 }

// === Subsystem interfaces ===
type FlightSearcher interface {
    SearchFlights(from, to, date string) []Flight
}
type HotelSearcher interface {
    SearchHotels(city, checkIn, checkOut string) []Hotel
}
type CarSearcher interface {
    SearchCars(city, pickUp, dropOff string) []Car
}

// === Concrete subsystem implementations ===
type DefaultFlightSearch struct{}
func (s *DefaultFlightSearch) SearchFlights(from, to, date string) []Flight {
    return []Flight{
        {Airline: "Delta", From: from, To: to, Date: date, Price: 300},
        {Airline: "United", From: from, To: to, Date: date, Price: 280},
    }
}

type DefaultHotelSearch struct{}
func (s *DefaultHotelSearch) SearchHotels(city, checkIn, checkOut string) []Hotel {
    return []Hotel{{Name: "Grand Hotel", City: city, Price: 150}}
}

type DefaultCarSearch struct{}
func (s *DefaultCarSearch) SearchCars(city, pickUp, dropOff string) []Car {
    return []Car{{Type: "Sedan", City: city, Price: 50}}
}

// === Adapter: Legacy airline API → FlightSearcher ===
type LegacyAirlineAPI struct{}

func (l *LegacyAirlineAPI) FindPlanes(src, dst, when string) []struct {
    PlaneID   string
    Origin    string
    Dest      string
    Date      string
    Fare      float64
} {
    // Returns planes in a different format
    return []struct {
        PlaneID string
        Origin  string
        Dest    string
        Date    string
        Fare    float64
    }{
        {PlaneID: "AA123", Origin: src, Dest: dst, Date: when, Fare: 250},
    }
}

// Adapter wraps the legacy API and converts its output to Flight
type LegacyAirlineAdapter struct {
    api *LegacyAirlineAPI
}

func NewLegacyAirlineAdapter() *LegacyAirlineAdapter {
    return &LegacyAirlineAdapter{api: &LegacyAirlineAPI{}}
}

func (a *LegacyAirlineAdapter) SearchFlights(from, to, date string) []Flight {
    planes := a.api.FindPlanes(from, to, date)
    flights := make([]Flight, len(planes))
    for i, p := range planes {
        flights[i] = Flight{
            Airline: p.PlaneID,
            From:    p.Origin,
            To:      p.Dest,
            Date:    p.Date,
            Price:   p.Fare,
        }
    }
    return flights
}

// === Facade: simplifies the entire booking ===
type TravelFacade struct {
    flightSearch FlightSearcher
    hotelSearch  HotelSearcher
    carSearch    CarSearcher
}

func NewTravelFacade(fs FlightSearcher, hs HotelSearcher, cs CarSearcher) *TravelFacade {
    return &TravelFacade{
        flightSearch: fs,
        hotelSearch:  hs,
        carSearch:    cs,
    }
}

func (f *TravelFacade) BookCompleteTrip(from, to, date, checkOut string) Trip {
    fmt.Println("--- Searching for flights ---")
    flights := f.flightSearch.SearchFlights(from, to, date)
    flight := flights[0]  // pick cheapest/best (simplified)

    fmt.Println("--- Searching for hotels ---")
    hotels := f.hotelSearch.SearchHotels(to, date, checkOut)
    hotel := hotels[0]

    fmt.Println("--- Searching for cars ---")
    cars := f.carSearch.SearchCars(to, date, checkOut)
    car := cars[0]

    total := flight.Price + hotel.Price + car.Price
    fmt.Printf("Trip booked! Total: $%.2f\n", total)
    return Trip{Flight: flight, Hotel: hotel, Car: car, TotalCost: total}
}
```

```go
package main

import "yourmodule/travel"

func main() {
    // Using default subsystems:
    facade := travel.NewTravelFacade(
        &travel.DefaultFlightSearch{},
        &travel.DefaultHotelSearch{},
        &travel.DefaultCarSearch{},
    )
    facade.BookCompleteTrip("NYC", "LAX", "2024-12-25", "2024-12-30")

    // Using the legacy airline adapter instead:
    facadeWithLegacy := travel.NewTravelFacade(
        travel.NewLegacyAirlineAdapter(),  // adapted!
        &travel.DefaultHotelSearch{},
        &travel.DefaultCarSearch{},
    )
    facadeWithLegacy.BookCompleteTrip("NYC", "LAX", "2024-12-25", "2024-12-30")
}
```

**Design decisions:**
- Facade hides the 3-step search process behind one method.
- Adapter wraps `LegacyAirlineAPI` so it can plug into the facade seamlessly.
- Each subsystem can be swapped (DIP) — the facade depends on interfaces.
</details>

---

## Common Mistakes
- Adapter that adds new behavior (it should only convert, not extend — that's Decorator, Day 12).
- Facade that becomes a "God object" with 50 methods — keep it focused on the common use cases; expose subsystems for advanced needs.
- Not defining a target interface for the Adapter — the adapter must implement an interface your code expects.
- Facade hardcoding concrete subsystems — use DI for flexibility and testing.

## Checklist Before Moving On
- [ ] Can implement an Adapter to bridge incompatible interfaces
- [ ] Can implement a Facade to simplify a complex subsystem
- [ ] Understand the difference between Adapter (compatibility) and Facade (simplification)
- [ ] Solved the Travel Booking System exercise
