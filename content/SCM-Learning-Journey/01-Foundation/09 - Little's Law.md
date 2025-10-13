
---
title: "Little's Law"
description: "Khám phá Little's Law - định lý cơ bản trong lý thuyết hàng đợi, công cụ mạnh mẽ để phân tích và tối ưu hóa chuỗi cung ứng."
tags:
  - foundation
  - littles-law
  - inventory-management
  - lead-time
  - throughput
  - operations-research
  - queuing-theory
publish: true
date: 2025-10-13T08:40:00.000Z
difficulty: intermediate
timeToComplete: "60-75 minutes"
status: "Foundation Module"
---

## Definition

**Little's Law** is a fundamental theorem in queueing theory that establishes the mathematical relationship between three key operational metrics:

### **The Formula:**

```
L = λ × W
```

Where:
- **L** = Average number of items in the system (Inventory or Work-in-Process)
- **λ** (lambda) = Average arrival/throughput rate (items per time period)
- **W** = Average time an item spends in the system (Lead Time or Cycle Time)

**In simple terms:**
```
Inventory = Throughput × Lead Time
```

**Discovered by:** Dr. John D.C. Little (MIT) in 1961, proven in 1961

> "Little's Law is like the E=mc² of operations management - simple, elegant, and profoundly powerful." - Operations Management textbook

## Why It Matters

### Universal Application

**Little's Law works for ANY system in steady state:**
- Factory floor (WIP inventory)
- Warehouse (finished goods inventory)
- Transportation network (goods in transit)
- Port (ships waiting)
- Hospital emergency room (patients)
- Restaurant (customers)
- Supply chain (total inventory)

### Three Key Insights

**1. You can only improve one variable by changing another**
- Want less inventory (L)? → Must reduce lead time (W) or throughput (λ)
- Want faster throughput (λ)? → Must accept more inventory (L) or reduce lead time (W)
- Want shorter lead time (W)? → Must reduce inventory (L) or throughput (λ)

**2. Hidden inventory cost calculator**
- If you know any two variables, you can calculate the third
- Reveals true inventory levels needed for target service levels

**3. Diagnostic tool**
- If L ≠ λ × W, your system is not in steady state (growing or shrinking inventory)
- Can predict future inventory levels based on throughput and lead time changes

## The Law in Different Forms

### Form 1: Inventory Formula
```
Inventory = Throughput × Lead Time
I = R × T
```

**Example:**
- Throughput = 100 units/day
- Lead Time = 5 days
- Inventory = 100 × 5 = 500 units

### Form 2: Lead Time Formula
```
Lead Time = Inventory / Throughput
T = I / R
```

**Example:**
- Inventory = 1,000 units
- Throughput = 200 units/day
- Lead Time = 1,000 / 200 = 5 days

### Form 3: Throughput Formula
```
Throughput = Inventory / Lead Time
R = I / T
```

**Example:**
- Inventory = 600 units
- Lead Time = 3 days
- Throughput = 600 / 3 = 200 units/day

## 🌍 Real-World Example (2025)

### Case Study: Semiconductor Supply Chain - Little's Law Reveals Hidden Problem

**Background:**
- During 2020-2023 chip shortage, automotive manufacturers couldn't get chips
- Industry blamed "capacity shortage" at foundries
- But Little's Law revealed a different story...

**The Analysis:**

**Before Crisis (2019):**
- Average semiconductor lead time: **12 weeks**
- Average orders: 10,000 wafers/week
- Pipeline inventory: 12 weeks × 10,000 = **120,000 wafers**

**During Crisis (2021):**
- Reported lead time: **52 weeks** (4× increase!)
- Orders: 15,000 wafers/week (50% increase due to safety stock building)
- Expected pipeline inventory: 52 weeks × 15,000 = **780,000 wafers**
- Actual foundry capacity increase: ~10% (not 650%!)

**What happened?**
**Bullwhip Effect × Little's Law:**

1. **Initial disruption** → Customers order extra (safety stock)
2. **Lead times increase** → Customers order even more to cover longer wait
3. **More orders** → Even longer lead times
4. **Vicious cycle** → L = λ × W, both λ and W increasing!

**The math:**
- Real capacity: 11,000 wafers/week (10% increase from 10,000)
- Orders: 15,000 wafers/week
- Backlog growing: 15,000 - 11,000 = 4,000 wafers/week shortage
- Lead time keeps extending: Current inventory / throughput = growing denominator

**Intel CEO (2021):**
> "The problem isn't just capacity - it's that everyone is ordering 2-3× their actual needs due to fear of shortage. This artificially inflates lead times through Little's Law."

**Resolution (2023-2025):**
- As panic subsided, orders returned to ~12,000 wafers/week
- With capacity now at 12,500 wafers/week (new fabs online)
- Backlog clearing: 500 wafers/week surplus
- Lead times compressing: 52 weeks → 40 weeks → 30 weeks → 20 weeks (2025)
- Little's Law in reverse: As W decreases, λ can normalize, further decreasing W

**Key Learning:**
Little's Law shows that **lead time and order rate interact**. Panic ordering increases both, creating explosive growth in pipeline inventory. Calming the order rate is as important as adding capacity.

## 🍎 Fresh Produce Application: Vietnam Durian Pipeline Management

### Scenario: Durian Export to China via Land Border

**Given data:**
- **Throughput (λ):** 50 tons per day average
- **Lead time (W):** From harvest to customer receipt = 3 days
  - Day 1: Harvest, collection, transport to packhouse (8 hours)
  - Day 2: Sorting, packing, cooling, customs clearance (24 hours)
  - Day 3: Land transport to China, border clearance, delivery (32 hours)

**Apply Little's Law:**
```
Inventory (L) = Throughput (λ) × Lead Time (W)
L = 50 tons/day × 3 days = 150 tons
```

**Interpretation:**
At any given moment, there are **150 tons of durian** somewhere in the pipeline:
- 50 tons harvested/in-transit to packhouse
- 50 tons being processed at packhouse
- 50 tons in-transit/at border/delivering

**This is normal and necessary!** This is your **pipeline inventory**.

### Application 1: Impact of Lead Time Reduction

**Improvement project:** Streamline processes to reduce lead time

**Target:** 3 days → 2.5 days (12 hours saved through process improvements)
- Faster customs clearance (4 hours saved)
- Better truck scheduling (4 hours saved)
- Express border lane (4 hours saved)

**New inventory calculation:**
```
L = 50 tons/day × 2.5 days = 125 tons
```

**Result:** 150 tons → 125 tons = **25 tons reduction in pipeline inventory!**

**Financial impact:**
- Value per ton: $6,000 (average)
- Inventory reduction: 25 tons × $6,000 = **$150,000** less capital tied up
- Holding cost: 20% annually = **$30,000/year savings**

**Quality impact:**
- Durian delivered 12 hours fresher
- Shelf life at retail: +1 day
- Customer satisfaction: improved
- Potential premium pricing: +$0.20/kg = $5,000/day additional revenue

### Application 2: Seasonal Throughput Increase

**Peak season:** Throughput increases to 80 tons/day

**If lead time stays at 3 days:**
```
L = 80 tons/day × 3 days = 240 tons
```

**Required capacity:**
- Packhouse must handle 240 tons pipeline (vs. 150 tons normal)
- Cold storage must accommodate 80 tons/day throughput
- Transport fleet must handle 60% increase

**Planning question:** Do we have sufficient capacity at each stage?

**If packhouse bottleneck = 60 tons/day:**
- Throughput limited to 60 tons/day (not 80!)
- Excess 20 tons/day accumulates at farm
- Lead time increases: L = accumulating, λ = 60, so W must increase!
- Quality degradation as fruit waits longer

**Solution options:**
1. **Add capacity:** Elevate bottleneck to handle 80 tons/day
2. **Extend season:** Spread harvest over longer period (reduce λ)
3. **Reduce lead time:** Process faster to clear pipeline (reduce W)

### Application 3: Inventory Diagnostic

**Observation:** Physical count shows **200 tons** in pipeline, but expected only 150 tons

**Little's Law diagnosis:**
```
Expected: L = λ × W = 50 tons/day × 3 days = 150 tons
Actual: L = 200 tons
```

**What's wrong?**

**Possibility 1: Lead time increased**
```
W = L / λ = 200 tons / 50 tons/day = 4 days
```
- Lead time extended from 3 → 4 days (24 hours)
- Investigation: Where is delay? Border congestion? Processing backlog?

**Possibility 2: Throughput decreased**
```
λ = L / W = 200 tons / 3 days = 67 tons/day
```
- Should be moving 67 tons/day to maintain 3-day lead time
- But only processing 50 tons/day
- Result: Inventory accumulating at 17 tons/day
- Investigation: Demand dropped? Processing bottleneck?

**Possibility 3: System not in steady state**
- Ramping up for peak season (inventory building intentionally)
- Or ramping down (inventory intentionally being depleted)

**Action:** Use Little's Law as diagnostic tool to investigate discrepancies!

## Practical Applications

### 1. **Inventory Planning**

**Question:** How much inventory do I need for 95% service level?

**Approach:**
- Determine target lead time (W) = Order time + production time + shipping time
- Determine expected throughput/demand (λ)
- Calculate base inventory: L = λ × W
- Add safety stock for variability

**Example:**
- Lead time: 14 days
- Daily demand: 5 tons
- Base inventory: 5 × 14 = 70 tons
- Safety stock (for variability): +20 tons
- **Total inventory: 90 tons**

### 2. **Lead Time Reduction ROI**

**Question:** Is it worth investing $50,000 to reduce lead time by 2 days?

**Calculation:**
- Current: L = 10 units/day × 10 days = 100 units
- Proposed: L = 10 units/day × 8 days = 80 units
- Reduction: 20 units
- Value per unit: $5,000
- Inventory reduction value: 20 × $5,000 = $100,000
- Holding cost savings: 20% annually = $20,000/year
- **ROI:** $50,000 investment / $20,000 annual savings = 2.5 year payback ✅

### 3. **Capacity Planning**

**Question:** We want to double our sales. How much inventory do we need?

**Calculation:**
- Current: λ = 100 units/day, W = 5 days, L = 500 units
- Future: λ = 200 units/day, W = 5 days (assuming no bottleneck!)
- Future inventory: L = 200 × 5 = 1,000 units
- **Need to double inventory to support doubled throughput**

**Critical check:** Can we maintain 5-day lead time at 200 units/day?
- If bottleneck exists, lead time may increase → Even more inventory needed!

### 4. **Transportation Planning**

**Question:** How many trucks do we need in our fleet?

**Data:**
- Daily shipments: 20 trucks/day (λ)
- Round-trip time: 3 days (W) - load, transport, unload, return
- Little's Law: L = 20 × 3 = **60 trucks needed**

**Interpretation:**
- 20 trucks loading
- 20 trucks in-transit
- 20 trucks unloading/returning
- Total fleet required: 60 trucks

### 5. **Port Congestion Analysis**

**Question:** Why are so many ships waiting at port?

**2025 Example: Los Angeles/Long Beach Port (2021-2023)**
- Pre-COVID: 0-1 ships waiting (W = 0.5 days)
- Peak congestion: 100+ ships waiting (L = 100 ships)
- Throughput: 10 ships/day (λ)

**Little's Law:**
```
W = L / λ = 100 ships / 10 ships/day = 10 days wait time
```

**Root cause:** Throughput couldn't scale with arrival rate
- Arrivals: 12-14 ships/day (pandemic demand surge)
- Throughput: 10 ships/day (labor shortage, equipment limits)
- Queue growing: 2-4 ships/day accumulation
- Wait time increasing each day

**Resolution (2024-2025):**
- Throughput improved to 13-14 ships/day (extended hours, more workers, process improvements)
- Arrivals normalized to 12 ships/day
- Queue clearing: 1-2 ships/day surplus
- Wait time compressing: 10 days → 5 days → 2 days → <1 day

## Limitations and Assumptions

### **Little's Law requires:**

**1. Steady State**
- System not rapidly growing or shrinking
- Average arrival rate = Average departure rate
- Over long enough time period

**If not steady state:** L ≠ λ × W (use this as diagnostic signal!)

**2. Conservation**
- Items entering system eventually leave
- Nothing disappears or is created mid-process

**Fresh produce caveat:** Spoilage violates this! Must account separately.

**3. Proper definitions**
- L, λ, W must use consistent time units
- Must define "system" boundaries clearly

### **Common Mistakes:**

❌ **Mixing time units**
- Example: λ in units/day, W in hours → Must convert!

❌ **Wrong throughput metric**
- Using demand (orders) instead of actual throughput (completions)
- If demand > capacity, use capacity as λ!

❌ **Ignoring variability**
- Little's Law gives averages
- High variability requires safety stock above Little's Law baseline

❌ **Wrong inventory count**
- Not including all pipeline stages
- Only counting visible inventory (warehouse) but ignoring in-transit, WIP, etc.

## Connection to Other Concepts

### Little's Law + Bottleneck Analysis

**Bottleneck determines maximum throughput (λ)**
- If bottleneck = 100 units/day, λ cannot exceed 100 units/day
- Inventory (L) directly proportional to bottleneck capacity

**Example:**
- Improve bottleneck from 100 → 120 units/day (+20%)
- If lead time stays 10 days:
  - Old inventory: 100 × 10 = 1,000 units
  - New inventory: 120 × 10 = 1,200 units (+200 units needed!)

**Lesson:** Increasing throughput requires more inventory (unless lead time reduced proportionally)

### Little's Law + Safety Stock

**Little's Law gives *average* inventory for *average* conditions**

**Real world has variability:**
- Demand variability (sales spikes, seasonality)
- Supply variability (quality issues, transport delays)
- Lead time variability (customs delays, weather)

**Total inventory = Cycle stock (Little's Law) + Safety stock (covers variability)**

**Example:**
- Cycle stock: L = 5 units/day × 10 days = 50 units (Little's Law)
- Safety stock: 15 units (for demand variability)
- **Total: 65 units**

## Practical Framework: Using Little's Law

### **Step 1: Define Your System**
- What is start point? (Order placed? Production started?)
- What is end point? (Customer receipt? Payment received?)
- What counts as "in system"? (WIP, in-transit, warehouse, etc.)

### **Step 2: Measure or Estimate Variables**
- **Throughput (λ):** Units per day/week/month leaving system
- **Lead Time (W):** Average time from entering to leaving system
- **Inventory (L):** Count everything in system (if measuring)

### **Step 3: Calculate the Unknown**
- If know λ and W → Calculate L (inventory planning)
- If know L and λ → Calculate W (lead time diagnostic)
- If know L and W → Calculate λ (throughput diagnostic)

### **Step 4: Compare to Reality**
- Does calculation match observation?
- If not → System not in steady state, or measurement error

### **Step 5: Apply Insights**
- Want less inventory → Focus on lead time reduction or throughput reduction
- Want more throughput → Accept more inventory or reduce lead time
- Use for planning, diagnostics, improvement prioritization

## Related Concepts

- [[01 - What is Supply Chain Management]] - Little's Law applies to all SCM systems
- [[02 - Supply Chain Flows (Product-Info-Finance)]] - L, λ, W apply to each flow
- [[03 - Supply Chain Trade-offs]] - Little's Law reveals trade-offs
- [[06 - Key Performance Metrics in SCM]] - Inventory turnover related to Little's Law
- [[07 - Process Analysis & Mapping]] - Use to measure W (lead time)
- [[08 - Bottleneck Analysis]] - Bottleneck determines λ (throughput)
- [[11 - Financial Basics for SCM]] - Inventory holding costs from L

## Sources

- John D.C. Little, "A Proof for the Queuing Formula: L = λW" (Operations Research, 1961)
- Factory Physics (Hopp & Spearman) - Excellent treatment of Little's Law
- Port of Los Angeles/Long Beach - Congestion data (2021-2025)
- Semiconductor Industry Association reports (2021-2025)
- Vietnam durian export data (2024-2025)

## Personal Insights & Notes

**Reflection Questions:**
1. What is the lead time in your key process? (Can you measure it?)
2. What is your throughput? (Units per day/week)
3. Calculate your pipeline inventory using Little's Law. Does it match your actual inventory count?
4. If you reduced lead time by 20%, how much inventory could you eliminate?

**Space for your notes:**

---

**Exercise:**
Pick one process (work or personal):
1. Define start and end points
2. Measure or estimate W (lead time) and λ (throughput)
3. Calculate L (inventory) using Little's Law
4. Count actual inventory - does it match?
5. If discrepancy, investigate why!

---

**For fresh produce context:**
- Calculate your pipeline inventory from harvest to customer
- How much value is tied up in transit/processing?
- If you could reduce lead time 1 day, how much inventory (and capital) would you free up?

---

*Remember: Little's Law is deceptively simple but profoundly powerful. Master it, and you'll have a superpower for understanding and improving supply chains!*

---

**Tags:** #littles-law #inventory-management #lead-time #throughput #queuing-theory #operations-research #fresh-produce

**Related Modules:**
- Module 4: Inventory Management
- Module 3: Process Analysis
- Module 6: Transportation & Logistics
- Module 28: Fresh Produce Supply Chain Management

---

*Last updated: 2025-10-11*
*Part of Foundation Learning - Week 1*
