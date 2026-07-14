# Day 27 - LLD Mock Interview (Self-Guided)

## Topic
**Mock LLD interview.** Design and implement a system under time pressure, following the 6-step process. Today simulates the real interview.

---

## Why This Day Matters
- Days 22-26 taught you how to solve LLD problems step-by-step. Today you practice doing it **without guidance**.
- The LLD interview tests process as much as result — you need to rehearse thinking out loud.
- This mock reveals your weak spots before the real interview.

---

## Mock Interview Protocol

### Setup
1. Pick ONE problem from the list below that you have NOT solved.
2. Set a timer for **60 minutes**.
3. Use a whiteboard/notes app for the design sketch.
4. Code in a blank editor — no LeetCode/discussion tabs.
5. Narrate out loud as if an interviewer is watching (record yourself if possible).

### The 60-Minute Structure (from Day 20)
| Time | Activity |
|------|----------|
| 0-7 min | Understand requirements: clarify, ask questions, write them down |
| 7-15 min | Identify entities, relationships; sketch UML or entity list |
| 15-20 min | Identify patterns (Strategy, Factory, etc.); justify choices |
| 20-45 min | Code the core (enums → structs → interfaces → main class) |
| 45-55 min | Handle edge cases; discuss concurrency |
| 55-60 min | Discuss extensions, testing, complexity |

### What to Narrate (even though you're alone)
- "Let me clarify the requirements first. Can I assume...?"
- "The entities here are X, Y, Z. X has-a Y. Z uses-a Y."
- "I'll use the Strategy pattern for pricing because... This follows OCP."
- "For thread safety, I'll add a mutex here because..."
- "Edge case: what if the inventory is empty? I'll handle it here."

---

## Mock Problems (pick one you haven't done)

### 1. Movie Ticket Booking System (BookMyShow)
**Requirements:**
- Multiple theaters, each with screens and seats.
- Movies shown at different times on different screens.
- User searches by movie, theater, or time.
- User books seats (select specific seats).
- Handle concurrent booking (two users booking the same seat).
- Payment integration.

**Patterns to consider:** Facade (booking service), State (seat lifecycle: Available → Locked → Booked), Strategy (pricing: weekday/weekend/premium), Observer (notifications).

### 2. Food Delivery System (Swiggy/Zomato)
**Requirements:**
- Restaurants with menus.
- Customer places an order from a restaurant.
- Delivery agent assigned to pick up and deliver.
- Order states: Placed → Confirmed → Preparing → PickedUp → Delivered.
- Track delivery agent location in real-time.

**Patterns to consider:** State (order lifecycle), Strategy (agent assignment), Observer (location updates), Factory (order creation).

### 3. E-Commerce System (Amazon-lite)
**Requirements:**
- Product catalog (categories, search).
- Shopping cart (add, remove, update quantity).
- Order placement → payment → shipping.
- Multiple payment methods.
- Order tracking.

**Patterns to consider:** Facade (storefront), Strategy (payment, discount), State (order lifecycle), Observer (order status updates), Factory (product creation).

### 4. ATM System
**Requirements:**
- ATM has cash denominations (100s, 500s, 1000s).
- User authenticates with card + PIN.
- Withdraw, deposit, check balance.
- Insufficient cash in ATM → reject or partial dispense.
- States: Idle → Authenticated → Transaction → Dispensing → Idle.

**Patterns to consider:** State (ATM lifecycle), Strategy (cash dispensing algorithm), Factory (transaction creation).

---

## Self-Evaluation Rubric

| Dimension | Score (1-5) | Notes |
|-----------|-------------|-------|
| Requirements clarification | | Did you ask questions? Write them down? |
| Entity identification | | Did you list all key entities? Miss any? |
| Relationship modeling | | Correct has-a/is-a? Multiplicities? |
| Pattern selection | | Did you identify patterns? Justify them? |
| Code quality | | Clean? Idiomatic Go? Interfaces used? |
| Edge cases | | Did you handle empty, concurrent, invalid? |
| Concurrency | | Thread-safe where needed? Mutex used? |
| Communication | | Did you narrate throughout? |
| Time management | | Done in 60 min? If not, where did time go? |
| Extensions | | Could you discuss how to add features? |

**Total: ___ / 50.** Target 35+ before the real interview.

---

## Post-Mock Reflection (write answers)
1. Did I spend enough time on requirements, or jump to code too fast?
2. Did I identify all patterns, or did I miss some that fit?
3. Was my code thread-safe where it needed to be?
4. Could I explain every design decision to an interviewer?
5. What's the single biggest improvement for the real interview?

---

## If You Got Stuck
This is normal — it's a mock. After 60 min:
1. Review what blocked you (design? pattern? Go syntax?).
2. Re-read the relevant day's material.
3. Re-attempt the problem tomorrow before starting Day 28.
4. Add the blocking concept to your weak list.

---

## Bonus (if finished early)
Do a second mock with a different problem. Repetition builds the "muscle memory" of the LLD process.

---

## Checklist Before Moving On
- [ ] Completed one full 60-min mock interview
- [ ] Filled out the self-evaluation rubric
- [ ] Identified one process weakness to fix
- [ ] Ready for the final review (Day 28)
