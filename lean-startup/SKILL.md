---
name: lean-startup
version: "1.0.0"
description: "Lean Startup (Eric Ries) — Build-Measure-Learn loop for rapid validated learning. MVP, pivot-or-persevere decisions, innovation accounting. Reduce waste by testing assumptions before building."
user-invocable: false
tools: ["Read", "Write", "Edit", "Agent"]
---

# Lean Startup Framework

> "The only way to win is to learn faster than anyone else." — Eric Ries

## 1. Core Philosophy

**Validated Learning over Intuition**

The Lean Startup applies Toyota's lean manufacturing principles to new ventures and innovation.

### Three Pillars
1. **Validated Learning** — only learning validated directly with customers represents real progress
2. **Eliminate Waste** — building something customers do not want is the greatest waste
3. **Scientific Experimentation** — repeat the cycle of hypothesis → experiment → measurement → learning

### Key Insight
- Most startups fail not because they build a product badly, but because they **build something nobody wants**
- The greater the uncertainty, the more important learning is than planning
- Failure is not inherently bad — the key is to **fail fast and learn fast**

---

## 2. Build-Measure-Learn Loop

This is the Lean Startup's core engine. The aim is to run this feedback loop as quickly as possible.

```
    ┌─────────────────────────────────────────────┐
    │                                             │
    │   ╔═══════════╗     PLANNING direction      │
    │   ║  IDEAS    ║ ←───────────────────────┐   │
    │   ║   IDEA      ║                         │   │
    │   ╚═════╤═════╝                         │   │
    │         │                               │   │
    │         │  BUILD                         │   │
    │         │  • Code MVP                   │   │
    │         │  • Design experiment          │   │
    │         ▼                               │   │
    │   ╔═══════════╗                         │   │
    │   ║ PRODUCT   ║                         │   │
    │   ║ PRODUCT/MVP║                         │   │
    │   ╚═════╤═════╝                         │   │
    │         │                               │   │
    │         │  MEASURE                       │   │
    │         │  • A/B test                   │   │
    │         │  • Cohort analysis            │   │
    │         ▼                               │   │
    │   ╔═══════════╗                         │   │
    │   ║   DATA    ║                         │   │
    │   ║   DATA     ║                         │   │
    │   ╚═════╤═════╝                         │   │
    │         │                               │   │
    │         │  LEARN                         │   │
    │         │  • Validate/invalidate        │   │
    │         │  • Pivot or persevere?        │   │
    │         ▼                               │   │
    │   ╔═══════════╗                         │   │
    │   ║ LEARNING  ║─────────────────────────┘   │
    │   ║  LEARNING  ║                             │
    │   ╚═══════════╝     EXECUTION direction     │
    │                                             │
    └─────────────────────────────────────────────┘
```

### CRITICAL: Plan in REVERSE Order

| Step | Execution | Planning |
|------|------------------|-----------------|
| 1st  | Build            | **Learn** — What do we need to learn? |
| 2nd  | Measure          | **Measure** — Which metric will validate it? |
| 3rd  | Learn            | **Build** — What is the minimum we need to build? |

> When planning, think in the order Learn → Measure → Build.
> When executing, proceed in the order Build → Measure → Learn.

---

## 3. MVP — Minimum Viable Product

> "If you're not embarrassed by the first version of your product, you've launched too late." — Reid Hoffman

An MVP is **a product designed to complete one Build-Measure-Learn cycle at the lowest possible cost**.

### MVP Types

| Type | Description | When to Use | Example |
|------|-------------|-------------|---------|
| **Concierge MVP** | A person delivers the service without automation | The customer need itself is uncertain | Food on the Table — the founder shopped for customers |
| **Wizard of Oz MVP** | The back end is manual but appears automated to users | Technical feasibility is proven, but demand is uncertain | Zappos — bought shoes manually when orders arrived |
| **Landing Page MVP** | Product description with a sign-up or purchase button | Testing the value proposition | Buffer — measured demand with a pricing page |
| **Video MVP** | Measure response to a product demonstration video | Validating the concept for a complex product | Dropbox — built a waiting list with a three-minute demo |
| **Piecemeal MVP** | Combine existing tools and services | A rapid prototype is needed | Groupon — WordPress, PDF and email |
| **Single-Feature MVP** | Implement only one core feature | The core value hypothesis is clear | Early Twitter — text messages of up to 140 characters |

### MVP Design Principles
1. **Focus on one hypothesis** — validate one hypothesis per MVP
2. **Choose a measure** — define success and failure criteria before building the MVP
3. **Optimise for learning** — choose the format that enables the fastest learning
4. **Avoid perfectionism** — an MVP should feel a little embarrassing

---

## 4. Hypothesis Testing

### Leap-of-Faith Assumptions

Every business plan contains untested assumptions. The two most dangerous are:

#### Value Hypothesis
> "Do customers **genuinely value** this product or service?"

- Do customers use it? (active usage rate)
- Will they pay for it? (willingness to pay)
- Do they return? (repeat visit or purchase rate)

#### Growth Hypothesis
> "Are new customers **continuously arriving**?"

- Do existing customers make referrals? (viral coefficient)
- Are paid channels profitable? (CAC < LTV)
- Does product use naturally generate exposure? (network effects)

### Experiment Design

```
┌──────────────────────────────────────────┐
│  1. HYPOTHESIS                             │
│     "If we [action], then [result] will    │
│      happen because [rationale]."          │
│                                          │
│  2. METRIC                                │
│     What will we measure?                 │
│     What is the success threshold?        │
│                                          │
│  3. EXPERIMENT                            │
│     How can we validate this at minimum   │
│     cost? Choose an MVP type.             │
│                                          │
│  4. RESULT                                │
│     Hypothesis supported / rejected       │
│     → Persevere / Pivot                  │
└──────────────────────────────────────────┘
```

---

## 5. Innovation Accounting

Traditional financial metrics (revenue, profit) are meaningless in the earliest stages. Innovation accounting **measures learning progress**.

### Three Milestones

| Milestone | Name | Description |
|-----------|------|-------------|
| **1** | **Establish the Baseline** | Use the MVP to collect real data on the current state. Establish current levels for key metrics such as conversion, sign-up and revenue. |
| **2** | **Tune the Engine** | Improve from the baseline towards the ideal through experiments and optimisation. Change one variable at a time. |
| **3** | **Pivot or Persevere** | If the ideal remains out of reach after sufficient effort, **pivot**. If improvement is evident, **persevere**. |

### Vanity Metrics vs Actionable Metrics

| Vanity Metrics ❌ | Actionable Metrics ✅ |
|-------------------------------|----------------------------------|
| Total sign-ups | Growth in weekly active users (WAU) |
| Total page views | Conversion rate by cohort |
| Total downloads | Customer lifetime value (LTV) |
| "Feels good" | Specific behavioural data |

### The 3A Criteria for Actionable Metrics
- **Actionable** — Is cause and effect clear enough to determine the next action?
- **Accessible** — Can the whole team understand and access the metric easily?
- **Auditable** — Does the data come from real user behaviour?

---

## 6. Pivot Types

**A pivot is a strategic change of direction, not a failure.** Keep one foot anchored while exploring a new direction with the other.

| # | Pivot Type | Description | Example |
|---|-----------|-------------|---------|
| 1 | **Zoom-in** | One feature becomes the whole product | Burbn's photo feature → Instagram |
| 2 | **Zoom-out** | The whole product becomes a feature of a larger product | Standalone feature → part of a platform |
| 3 | **Customer Segment** | Keep the product, change the customer segment | Business-to-consumer → consumer, or vice versa |
| 4 | **Customer Need** | Keep the customer, solve a different problem | Potbelly — antique shop → sandwich shop |
| 5 | **Platform** | Change from app to platform, or platform to app | Standalone service → marketplace |
| 6 | **Business Architecture** | High-margin/low-volume ↔ low-margin/high-volume | B2B ↔ B2C |
| 7 | **Value Capture** | Change the monetisation approach | Paid → freemium; subscription → advertising |
| 8 | **Engine of Growth** | Switch between viral, paid and sticky growth | Paid marketing → word of mouth |
| 9 | **Channel** | Change the distribution or sales channel | Direct sales → online → partners |
| 10 | **Technology** | Implement the same solution using different technology | Existing technology → AI/cloud |

### Pivot Decision Framework
```
Is the current strategy working?
    │
    ├── YES → Persevere → optimise the engine
    │
    └── NO → Have we experimented enough?
              │
              ├── NO → Experiment further (iterate)
              │
              └── YES → PIVOT
                        → Which type of pivot?
                        → Form a new hypothesis
                        → Restart the BML loop
```

---

## 7. Three Engines of Growth

Every business relies on one primary engine of growth. **Focus on one engine at a time.**

### Engine 1: Sticky

> Core idea: retain existing customers.

| Metric | Formula |
|--------|---------|
| **Churn rate** | Customers lost / total customers |
| **Growth condition** | New customer acquisition rate > churn rate |
| **Key metrics** | Retention, DAU/MAU, repeat purchase rate |

Strategy: improve product quality and customer experience, and increase switching costs.

### Engine 2: Viral

> Core idea: users naturally bring in other users.

| Metric | Formula |
|--------|---------|
| **Viral coefficient** | Existing users × invitations sent × conversion rate |
| **Growth condition** | Viral coefficient > 1.0 |
| **Key metrics** | Invitation rate, sharing rate, K-factor |

Strategy: build in-product sharing, network effects and referral incentives.

### Engine 3: Paid

> Core idea: spend money to acquire customers, while keeping the economics viable.

| Metric | Formula |
|--------|---------|
| **CAC (customer acquisition cost)** | Marketing costs / number of new customers |
| **LTV (customer lifetime value)** | Average revenue × margin × customer lifetime |
| **Growth condition** | LTV > CAC (at least 3× is recommended) |
| **Key metrics** | CAC, LTV, LTV/CAC ratio, payback period |

Strategy: maximise margins, reduce CAC and extend customer lifetime.

---

## 8. Lean Canvas vs Business Model Canvas

### Lean Canvas (Ash Maurya)

A one-page business model tailored to lean startups. It replaces the BMC components with the greatest uncertainty.

```
┌──────────────┬──────────────┬──────────────┬──────────────┬──────────────┐
│  2. PROBLEM  │  4. SOLUTION │  3. UVP      │  9. UNFAIR   │  1. CUSTOMER │
│  PROBLEM     │  SOLUTION    │  UNIQUE VALUE │ UNFAIR       │ CUSTOMER     │
│              │              │  PROPOSITION  │ ADVANTAGE    │ SEGMENTS     │
│  Top 3       │  Top 3       │              │              │              │
│  problems    │  features    │  Single,     │  Can't be    │  Target      │
│              │              │  clear,      │  easily      │  customers   │
│  Existing    │              │  compelling  │  copied or   │              │
│  alternatives│              │  message     │  bought      │  Early       │
│              │              │              │              │  adopters    │
├──────────────┼──────────────┴──────────────┼──────────────┼──────────────┤
│  8. KEY      │  5. CHANNELS                │              │              │
│   METRICS    │  CHANNELS                    │              │              │
│              │  Path to customers          │              │              │
├──────────────┼─────────────────────────────┴──────────────┴──────────────┤
│  7. COST     │  6. REVENUE STREAMS                                      │
│  COST        │  REVENUE STREAMS                                          │
│  STRUCTURE   │  Revenue model, LTV, Revenue, Gross margin                │
└──────────────┴──────────────────────────────────────────────────────────┘
```

### Lean Canvas vs BMC

| Lean Canvas | Business Model Canvas (BMC) |
|------------------------|---------------------------|
| Problem | ← Not included in the BMC |
| Solution | ← Not included |
| Key Metrics | ← Not included |
| Unfair Advantage | ← Not included |
| Not included → | Key Partners |
| Not included → | Key Activities |
| Not included → | Key Resources |
| Not included → | Customer Relationships |

> **When to use the Lean Canvas:** early-stage startups, new ventures and high uncertainty.
> **When to use the BMC:** analysing an established business or a model where partners and resources matter.

---

## 9. Output Format

### Full Analysis (`/think:lean-startup`)

```
🔬 Lean Startup Analysis: [Business/product name]

📋 Current Stage
• Problem-Solution Fit / Product-Market Fit / Scale
• Current state of the BML loop

🎯 Leap-of-Faith Assumptions
• Value Hypothesis: ...
• Growth Hypothesis: ...

🧪 Experiment Design
| # | Hypothesis | MVP Type | Metric | Threshold |
|---|-----------|----------|--------|-----------|
| 1 | ...       | ...      | ...    | ...       |

📊 Innovation Accounting
• Baseline: current level of key metrics
• Target: target metric level
• Current trajectory: pivot or persevere?

🔄 Pivot Assessment
• Pivot types considered and rationale

📈 Growth Engine
• Recommended engine: Sticky / Viral / Paid
• Key metrics and targets

📝 Lean Canvas
[Nine-box canvas]

⚡ Next Actions
1. Experiments to run immediately
2. Data to collect
3. Decision point (date of the pivot-or-persevere meeting)
```

### MVP Design (`/lean-startup:mvp`)

```
🛠️ MVP Design: [Product/service name]

🎯 Target Hypothesis
• ...

📐 MVP Specification
• Type: [Concierge / Wizard of Oz / Landing Page / ...]
• Scope: features included and excluded
• Timeline: estimated build time
• Cost: estimated cost

📊 Success Criteria
| Metric | Baseline | Target | Measurement Method |
|--------|----------|--------|--------------------|

🏗️ Build Plan
1. ...
2. ...

⚠️ Risks & Mitigations
• ...
```

### Pivot Decision (`/lean-startup:pivot`)

```
🔄 Pivot-or-Persevere Decision: [Business/product name]

📊 Current Performance
| Metric | Baseline | Current | Target | Gap |
|--------|----------|---------|--------|-----|

🧪 Experiments Conducted
| # | What we tried | What we learned | Impact |
|---|--------------|-----------------|--------|

🔍 Analysis
• Is there a trend of improvement?
• Are there experiments left to try?
• Are the core assumptions still valid?

⚖️ Recommendation
• **PERSEVERE** / **PIVOT**
• Rationale: ...

🔄 If Pivot
• Recommended pivot type: ...
• New hypothesis: ...
• New MVP plan: ...

📅 Next Review Date
• ...
```

---

## 10. Sub-commands

| Command | Description |
|---------|-------------|
| `/think:lean-startup` | Full Lean Startup analysis — hypotheses, experiments, accounting and canvas |
| `/lean-startup:mvp` | Design an MVP — select type, define success criteria and create a build plan |
| `/lean-startup:pivot` | Pivot-or-persevere decision — performance analysis, experiment review and recommendation |

---

## References

- Eric Ries, *The Lean Startup* (2011)
- Ash Maurya, *Running Lean* (2012) — original Lean Canvas
- Steve Blank, *The Four Steps to the Epiphany* (2005) — Customer Development
- Eric Ries, *The Startup Way* (2017) — application in large organisations
