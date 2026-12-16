---
name: disruptive-innovation
version: "1.0.0"
description: "Disruptive Innovation (Clayton Christensen) — predict and respond to market disruption. Understand why great companies fail, how low-end and new-market disruption works, and how incumbents can defend or disrupt themselves."
user-invocable: false
tools: ["Read", "Write", "Edit", "Agent"]
---

# Disruptive Innovation Framework

> "The reason why it is so difficult for existing firms to capitalize on disruptive innovations is that their processes and their business model that make them good at the existing business actually make them bad at competing for the disruption." — Clayton Christensen

## Sub-commands

| Command | Purpose |
|---------|---------|
| `/think:disruptive-innovation` | Full disruption analysis — theory, trajectories, RPV, JTBD, response strategy |
| `/think:disruptive-innovation:test` | Disruption Litmus Test — evaluate whether a threat is truly disruptive |
| `/think:disruptive-innovation:respond` | Incumbent Response Strategy — what to do when disruption is confirmed |

---

## 1. 🧠 Core Theory: The Innovator's Dilemma

### Why Good Management Leads to Failure

The central paradox: **companies fail not because they are poorly managed, but because they are well managed.** Good managers do exactly what they are trained to do:

1. **Listen to their best customers** — but best customers demand sustaining improvements, not disruptive ones
2. **Invest in highest-margin opportunities** — but disruptive products start in low-margin, small markets
3. **Target large, growing markets** — but disruptive markets start small and uncertain
4. **Analyse data rigorously** — but disruptive markets have no data yet

### The Mechanism of Failure

```
┌─────────────────────────────────────────────────────────┐
│              WHY GREAT COMPANIES FAIL                    │
│                                                         │
│  Step 1: Disruptive product appears (worse performance) │
│          → Best customers reject it                     │
│          → Rational decision: ignore it                 │
│                                                         │
│  Step 2: Disruptor improves in low-end / new market     │
│          → Still below mainstream needs                  │
│          → Rational decision: focus on premium           │
│                                                         │
│  Step 3: Disruptive product becomes "good enough"       │
│          → Mainstream customers switch (cheaper/simpler) │
│          → Incumbent's position collapses rapidly        │
│                                                         │
│  Step 4: Incumbent tries to respond                     │
│          → Too late — cost structure, culture, values    │
│            prevent effective competition                 │
└─────────────────────────────────────────────────────────┘
```

**Key insight**: At every step, the incumbent made the "right" decision according to conventional management wisdom. The failure is **systemic**, not managerial.

---

## 2. 📊 Two Types of Disruption

### Type A: Low-End Disruption

**Target**: Overserved customers — those paying for more performance than they need.

```
  Performance
  Performance
       │
   High│          ╱ Incumbent's trajectory
       │        ╱   (sustaining innovation)
       │      ╱
       │    ╱ ─ ─ ─ ─ ─ ─ ─  What HIGH-end customers need
       │  ╱
       │╱─ ─ ─ ─ ─ ─ ─ ─ ─  What MAINSTREAM customers need
       │
       │─ ─ ─ ─ ─ ─ ─ ─ ─ ─  What LOW-end customers need
       │         ╱
       │       ╱  Disruptor enters HERE
       │     ╱    (simpler, cheaper, "worse")
       │   ╱
       │ ╱
       └──────────────────────────────── Time
```

**Mechanism**:
- Incumbent overshoots what low-end customers need
- Disruptor offers "good enough" at much lower price/complexity
- Low-end customers switch (they were overpaying anyway)
- Disruptor improves, eventually pulls mainstream customers

**Examples**:
| Disruptor | Incumbent | Overserved Segment |
|-----------|-----------|-------------------|
| Southwest Airlines | Full-service airlines | Short-haul business travelers |
| Mini-mills (Nucor) | Integrated steel mills | Rebar / low-grade steel buyers |
| Discount retailers | Department stores | Price-sensitive shoppers |
| Android phones | Premium smartphones | Price-sensitive phone buyers |

### Type B: New-Market Disruption

**Target**: Non-consumers — people who couldn't use existing solutions due to cost, skill, or access barriers.

```
  Performance
  Performance
       │
       │           Incumbent's market
       │          ┌─────────────┐
       │          │  Existing   │
       │          │  customers  │
       │          │  Existing customers │
       │          └─────────────┘
       │
       │                        New-market disruptor
       │                       ┌─────────────────────┐
       │                       │   Non-consumers      │
       │                       │   Non-consumers        │
       │                       │   "I couldn't use    │
       │                       │    the old solution" │
       │                       └─────────────────────┘
       │
       └──────────────────────────────── Accessibility / Simplicity
                                        Accessibility / Simplicity
```

**Mechanism**:
- Existing solutions require too much money, skill, or access
- Disruptor creates a simpler/more accessible alternative
- Non-consumers adopt it (any solution beats no solution)
- Disruptor improves, eventually competes for mainstream

**Examples**:
| Disruptor | Non-consumers Created | Barrier Removed |
|-----------|----------------------|-----------------|
| Personal computers | People who couldn't afford mainframes | Cost, size, expertise |
| Transistor radios | Teenagers (couldn't own a tube radio) | Portability, price |
| eBay | People who couldn't run auctions | Access, infrastructure |
| YouTube | People who couldn't broadcast video | Equipment, distribution |

---

## 3. 📈 Performance Trajectory Diagram

This is the **single most important diagram** in disruption theory:

```
  Performance
  Performance
       │
       │                                    ╱ Sustaining trajectory
       │                                  ╱   Incumbent's sustaining innovation
       │                                ╱
       │                              ╱
       │                            ╱
       │  ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄╱┄┄┄┄┄  Demand ceiling
       │                        ╱         Maximum performance customers need
       │                      ╱
       │                    ╱
       │                  ╱               THE GAP
       │                ╱          ← Overserved performance →
       │              ╱
       │            ╱
       │          ╱       ┄┄┄┄┄┄┄┄┄┄┄┄┄  Demand floor
       │        ╱         ↗               "Good enough" performance level
       │      ╱        ╱
       │    ╱       ╱  Disruptive trajectory
       │  ╱      ╱     Disruptive trajectory
       │╱     ╱
       │   ╱          ← DISRUPTION ZONE →
       │╱               Disruption occurs here
       └──────────────────────────────────────── Time
            T1        T2        T3        T4

  T1: Disruptor enters (low performance, low price)
  T2: Disruptor improves, still below mainstream needs
  T3: Disruptor crosses "good enough" line → DISRUPTION BEGINS
  T4: Incumbent's premium erodes, market shifts
```

**Critical insight**: The sustaining trajectory always overshoots customer needs. This creates the opening for disruption. The **demand floor** (minimum acceptable performance) is where disruption happens — when the disruptive product crosses this line, customers switch because it is cheaper/simpler and "good enough."

---

## 4. ✅ Disruption Litmus Test

**All three conditions must be TRUE** for a genuine disruption threat:

### Condition 1: Does the entrant target overserved customers or non-consumers?

```
  ┌────────────────────────────────────────────────┐
  │  YES if:                                        │
  │  • Low-end: Customers who don't need/want all   │
  │    the features they're paying for              │
  │  • New-market: People who currently go without   │
  │    because existing solutions are too expensive, │
  │    complex, or inaccessible                     │
  │                                                 │
  │  NO if:                                         │
  │  • Entrant targets the BEST customers of the    │
  │    incumbent with a BETTER product              │
  │    (that's sustaining innovation)               │
  └────────────────────────────────────────────────┘
```

### Condition 2: Does the innovation have a trajectory that will eventually meet mainstream needs?

```
  ┌────────────────────────────────────────────────┐
  │  YES if:                                        │
  │  • Technology is improving over time             │
  │  • Performance gap with mainstream is closing    │
  │  • Business model allows reinvestment in R&D     │
  │                                                 │
  │  NO if:                                         │
  │  • Fundamental physics/limits prevent improvement│
  │  • Product is permanently inferior with no path  │
  │    to "good enough"                             │
  └────────────────────────────────────────────────┘
```

### Condition 3: Is the incumbent's business model unable to respond?

```
  ┌────────────────────────────────────────────────┐
  │  YES if:                                        │
  │  • Responding would cannibalize existing profits │
  │  • Incumbent's cost structure can't match price  │
  │  • Customers/channel would resist the change     │
  │  • Incumbent's values rank it as unattractive    │
  │                                                 │
  │  NO if:                                         │
  │  • Incumbent can adopt the innovation without    │
  │    disrupting its own business model             │
  └────────────────────────────────────────────────┘
```

### Scoring

| Result | Interpretation |
|--------|---------------|
| 3/3 TRUE | **Genuine disruption** — urgent strategic response needed |
| 2/3 TRUE | **Potential disruption** — monitor closely, prepare contingency |
| 1/3 TRUE | **Likely sustaining** — respond through normal competitive means |
| 0/3 TRUE | **Not disruptive** — standard competition |

---

## 5. 🎯 Jobs to Be Done (JTBD) Integration

### Why Customers "Hire" Products

Customers don't buy products — they **hire** them to get a **job** done. Disruption succeeds when it does the customer's job better on the dimensions that matter most.

```
┌──────────────────────────────────────────────────────────┐
│                    JTBD Framework                         │
│                                                          │
│  "When I _______ , I want to _______ , so I can _______"│
│       (situation)      (motivation)     (outcome)        │
│                                                          │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐           │
│  │Functional│    │ Emotional│    │  Social   │           │
│  │   Job    │    │   Job    │    │   Job     │           │
│  │Functional│    │Emotional │    │Social     │           │
│  └──────────┘    └──────────┘    └──────────┘           │
│       │               │               │                  │
│       v               v               v                  │
│  "Does it work?"  "How do I feel?"  "How do others       │
│                                      see me?"            │
└──────────────────────────────────────────────────────────┘
```

### JTBD + Disruption Connection

| Dimension | Incumbent Focus | Disruptor Focus |
|-----------|----------------|-----------------|
| Performance | More features, higher specs | "Good enough" on core job |
| Convenience | Complex, expert-oriented | Simple, accessible |
| Price | Premium pricing | Dramatically lower |
| Access | Established channels | New channels, self-service |

**Key question**: What job is the customer actually hiring this product for? If the disruptor does *that specific job* well enough at a lower price, performance superiority on other dimensions won't save the incumbent.

### Milkshake Example (Christensen's Famous Case)

A fast-food chain wanted to sell more milkshakes. Traditional segmentation (demographics) failed. JTBD analysis revealed:
- **Morning job**: "Make my boring commute more interesting and keep me full until lunch" — competing with bagels and bananas, not other shakes
- **Afternoon job**: "Be a good parent and give my kid a treat" — competing with toys and trips to the park

Same product, two completely different jobs, two different competitive sets.

---

## 6. 🛡️ Incumbent's Response Options

### Option A: Create an Autonomous Unit

```
┌─────────────────────────────────────────┐
│         Parent Company                   │
│  ┌────────────────────────────────────┐ │
│  │  Existing Business                  │ │
│  │  • Same customers, processes, P&L  │ │
│  └────────────────────────────────────┘ │
│                                         │
│  ┌────────────────────────────────────┐ │
│  │  Autonomous Unit ★                 │ │
│  │  • Different customers             │ │
│  │  • Different cost structure         │ │
│  │  • Different success metrics        │ │
│  │  • Own P&L, own leadership          │ │
│  │  • Physical separation preferred    │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**When to use**: When disruption requires fundamentally different processes and values
**Example**: IBM creating the PC division in Boca Raton, separate from mainframe HQ
**Success rate**: Highest when truly autonomous (own budget, leadership, location)

### Option B: Acquire the Disruptor

**When to use**: When the disruptor has already built the right processes and values
**Key rule**: **Keep the acquired company separate.** Do NOT integrate it into the parent.
**Example**: Amazon acquiring Zappos and preserving its culture
**Risk**: Integration pressure ("synergies") destroys what made the acquisition valuable

### Option C: Transform the Core

**When to use**: Only when disruption is the clear future and the core business is declining
**Reality check**: This is the hardest path and rarely succeeds
**Example**: Netflix shifting from DVD-by-mail to streaming (rare success)
**Requirement**: CEO-level commitment, willingness to cannibalize existing revenue

### Decision Tree

```
Is the disruption confirmed (Litmus Test 3/3)?
│
├── NO → Monitor. Compete through sustaining innovation.
│
└── YES → Can your current organization respond?
    │
    ├── YES (rare) → Transform the Core (Option C)
    │                  Only if leadership fully committed
    │
    └── NO → Is there a disruptor to acquire?
        │
        ├── YES → Acquire but keep separate (Option B)
        │
        └── NO → Create Autonomous Unit (Option A)
                  Different location, different P&L,
                  different success metrics
```

---

## 7. 🏗️ RPV Framework (Resources, Processes, Values)

### Why Incumbents Can't Just "Try Harder"

The RPV framework explains **why** incumbents fail even when they see disruption coming. It is not a lack of resources — it is the **processes** and **values** that are hardwired to reject disruption.

```
┌─────────────────────────────────────────────────────────┐
│                   RPV Framework                          │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │  Resources   │  │  Processes   │  │   Values     │    │
│  │              │  │              │  │              │    │
│  │             │  │             │  │             │    │
│  │ • People    │  │ • How work  │  │ • What the  │    │
│  │ • Tech      │  │   gets done │  │   company   │    │
│  │ • Cash      │  │ • Decision  │  │   prioritizes│    │
│  │ • Brand     │  │   patterns  │  │ • Margin     │    │
│  │ • Equipment │  │ • Hiring    │  │   thresholds│    │
│  │             │  │ • Budgeting │  │ • Market size│    │
│  │             │  │ • Planning  │  │   thresholds│    │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘    │
│         │               │               │             │
│    Transferable    Hard to change   Hardest to change  │
│    Transferable   Hard to change   Hardest to change       │
│                                                         │
│  You can BUY      You can't just    You can't just     │
│  resources.       "install" new     decide to value    │
│                   processes.        low margins.       │
└─────────────────────────────────────────────────────────┘
```

### Why Each Element Matters

| Element | Incumbent Advantage | Incumbent Trap |
|---------|-------------------|----------------|
| **Resources** | Have plenty — money, talent, tech | Resources alone cannot solve the problem |
| **Processes** | Optimised for current business | Reject disruptive projects at every stage — planning, budgeting, approval, execution |
| **Values** | Clear priorities drive focus | "This market is too small," "margins are too low," "our customers don't want this" |

### The RPV Diagnosis

Ask these questions for any disruption response:

1. **Resources**: "Do we have the people, technology, and capital?" → Usually YES
2. **Processes**: "Are our existing processes capable of executing this?" → Usually NO
   - Planning cycles too slow for uncertain markets
   - Stage-gate processes kill immature ideas
   - Cost structure demands high margins
3. **Values**: "Would our organization naturally prioritize this?" → Almost always NO
   - Too small to matter to a large company
   - Margins too low vs. existing business
   - Best customers actively oppose it

**Conclusion**: If Processes and Values say NO, **no amount of Resources will fix the problem.** You need a separate organization with different processes and values (→ Autonomous Unit).

---

## 8. 📋 Output Format

When applying this framework, structure the output as follows:

### `/think:disruptive-innovation` (Full Analysis)

```
🔬 Disruptive Innovation Analysis: [Subject]

📖 Situation Summary
[Brief description of the market/technology/competitor being analyzed]

📊 Innovation Type
• Type: [Low-end / New-market / Both / Not disruptive]
• Target: [Overserved customers / Non-consumers / description]
• Current trajectory: [Where the disruptor is on the performance curve]

✅ Disruption Litmus Test
1. Targets overserved customers or non-consumers? [YES/NO — reasoning]
2. Trajectory can reach mainstream needs? [YES/NO — reasoning]
3. Incumbent's business model unable to respond? [YES/NO — reasoning]
→ Result: [X/3] — [Interpretation]

🎯 Jobs to Be Done Analysis
• Core job: [What job customers hire this product for]
• Functional: [...]
• Emotional: [...]
• Social: [...]
• Disruptor's advantage on job dimensions: [...]

🏗️ RPV Diagnosis
• Resources: [Assessment]
• Processes: [Assessment]
• Values: [Assessment]
→ Diagnosis: [Can the incumbent respond with existing organization?]

🛡️ Recommended Response Strategy
[Option A/B/C with specific recommendations]

⚠️ Timeline & Urgency
[How quickly is the disruption progressing? When does it cross "good enough"?]
```

### `/think:disruptive-innovation:test` (Disruption Litmus Test Only)

```
✅ Disruption Litmus Test

Subject: [What is being tested]

Condition 1 — Targets overserved customers or non-consumers?
[Detailed analysis]
→ [YES / NO]

Condition 2 — Trajectory can reach mainstream needs?
[Detailed analysis]
→ [YES / NO]

Condition 3 — Incumbent's business model unable to respond?
[Detailed analysis]
→ [YES / NO]

━━━━━━━━━━━━━━━━━━━━━━━━
Result: [X/3] — [Genuine disruption / Potential / Sustaining / Not disruptive]
Recommended action: [Next step]
```

### `/think:disruptive-innovation:respond` (Incumbent Response Strategy Only)

```
🛡️ Incumbent Response Strategy

Threat: [Description of the disruptive threat]

🏗️ RPV Assessment
• Resources: [What you have]
• Processes: [What blocks you]
• Values: [What rejects disruption]

🎯 Recommended Response
Option: [A / B / C]
Rationale: [Why this option]

📋 Action Plan
1. [Step 1]
2. [Step 2]
3. [Step 3]
...

⚠️ Pitfalls to Avoid
• [Common mistake 1]
• [Common mistake 2]
• [Common mistake 3]

📅 Timeline
[Urgency and milestones]
```

---

## 9. 📚 Key References

- **The Innovator's Dilemma** (1997) — Clayton Christensen — the foundational work
- **The Innovator's Solution** (2003) — Christensen & Raynor — RPV framework, response strategies
- **Competing Against Luck** (2016) — Christensen et al. — Jobs to Be Done theory
- **Seeing What's Next** (2004) — Christensen, Anthony & Roth — predicting industry change
- **The Innovator's DNA** (2011) — Dyer, Gregersen & Christensen — personal innovation skills
