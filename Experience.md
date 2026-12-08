# Microsoft (Commerce team) – Technical Interview Experience

**Format:** ~60 min video call. Intro → project discussion → DSA → LLD → my questions

### 1. Introduction
It started with a quick audio check and small talk, then I introduced myself.

### 2. Project discussion
- He asked me to pick one of my projects. I chose my **photogrammetry SaaS platform**, shared my screen and walked through the architecture, pointing out the parts I owned.
- **Q: What was your role?** Backend engineer.
- **Q: Tell me about the payments you implemented.**
  - I explained the **4-tier subscription model**: hobby users start on the basic plan, and bigger use cases move up to higher tiers based on how much work they run.
  - I offered to go deeper into how the payments were built. He said that wasn't needed and moved on.

### 3. DSA – Valid Anagram
- He asked me to open any IDE of my choice, i Opened VS code.

**Clarifications I asked:**
- `abcd` / `dcba` → anagrams ✅
- Strings of different lengths → never anagrams, so I check the length first
- Repeated characters (`abcdd` / `ddbca`) → anagrams ✅

**Approach (explained in comments before coding):**
1. Return false if the lengths differ.
2. Go through string 1 and count each character's frequency in a HashMap.
3. Go through string 2 and subtract from the counts. When a count hits 0, remove the key.
4. If the map is empty at the end, the strings are anagrams.

**Time:** O(n) | **Space:** O(k), where k is the number of distinct characters

**How the run went:**
- Run 1: syntax error (missing semicolon)
- Run 2: wrong answer, because I'd left out the length check
- Run 3: I fixed the removal condition (remove the key when the count hits 0, not -1) and every test passed

**Q: What other test cases would you try?** `abcdd`/`ddbca` (should pass) and `abcde`/`dcabf` (should fail, because of the extra `e` and `f`).

### 4. LLD – Parking Lot
**Requirements:**
- A car needs 1 spot, a truck needs 2 **contiguous** spots
- N floors with X spots on each floor

**First version (one class):**
- Fields: `floors`, `spotsPerFloor`, an `occupied[]` array (filled spots per floor), and a `VehicleType` enum (CAR, TRUCK)
- **`checkIn(vehicleType)`**
  - Spots needed = 1 for a car, 2 for a truck
  - Loop through the floors to find space. Example: with 10 spots per floor and 9 taken on floor 1, a truck goes to floor 2.
  - If no floor has space, return a "parking full" message
  - Otherwise create a ticket ID with `nextId++` (I asked whether to use int or UUID and he left it to me, so I used int) and store `ticketId → Instant.now()` in a HashMap
  - The exit time is worked out at checkout, because the user can't know in advance how long they'll stay
- **`checkOut(ticketId)`**
  - Check that the ticket exists, get the check-in time, and compute `Duration.between(checkIn, Instant.now())`
  - If `duration.toHours() == 0`, charge by minutes. Otherwise charge by hours plus minutes.

**Follow-up: He asked "How many classes do you have?", I said, "Only one class for now", He asked, "Can you make it more object-oriented?"** (Expecting to follow S.O.L.I.D principles)
- **`ParkingRepository`**: holds the ticket → check-in time map and handles insert, lookup and remove
- **`ChargeDriver`**: one method, `calculate(hours, minutes)`, with a constant rate of ₹60/hour (he let me pick the price)
- **`Parking`** (main class): uses `ParkingRepository` and `ChargeDriver`
- He asked for method signatures and a high-level explanation only, not full code.

*Note: my Bluetooth headset kept cutting out audio during this round (3–4 drops, about 2 minutes lost). It got better after I switched it off. **Use wired earphones.***

### 5. My questions
- **Me:** "If I join, what should I have done after a year (or 3–6 months) for you to feel hiring me was the right call?"
- He talked about full-time conversion (which he said isn't fully in his hands) and mentioned I'd be working with the **Microsoft Commerce** team, not his.
- I clarified that I wasn't asking about conversion. I was asking what he'd expect from me at any point along the way.

### 6. Project demo (my request)
- I asked for 5 extra minutes to demo **EvalX**, my code execution engine (a Judge0-style online judge). He agreed.
- It failed to start in the terminal, so I explained it from the code instead: submission → queue → worker → isolated sandbox → result stored in the DB.
- **Q: What is it for?** Example: a platform like LeetCode sends user code and test cases to EvalX and gets the results back.
- **Q: Is it open source?** Not yet. It's in a private GitHub repo.
