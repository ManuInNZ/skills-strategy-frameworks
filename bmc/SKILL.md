---
name: bmc
version: "1.0.0"
description: "Business Model Canvas (Osterwalder & Pigneur) — visualize, design, and pivot business models using 9 building blocks. Includes Value Proposition Canvas for customer fit analysis."
user-invocable: false
tools: ["Read", "Write", "Edit", "Agent"]
---

# Business Model Canvas (BMC)

## Overview

The Business Model Canvas (Osterwalder & Pigneur, 2010) is a strategic management tool for developing new or documenting existing business models. It describes how an organization creates, delivers, and captures value through 9 interconnected building blocks.

**Sub-commands:**
- `/think:bmc` — Full Business Model Canvas analysis
- `/bmc:vpc` — Value Proposition Canvas deep dive
- `/bmc:pattern` — Identify or apply business model patterns

---

## The 9 Building Blocks

```
+---------------------+---------------------+---------------------+---------------------+---------------------+
|                     |                     |                     |                     |                     |
|  🤝 KEY PARTNERS   |  ⚙️ KEY ACTIVITIES  |                     |  💞 CUSTOMER        |                     |
|                     |                     |                     |     RELATIONSHIPS   |                     |
|                     |                     |                     |                     |                     |
|  - Strategic        |  - Production       |                     |                     |                     |
|    alliances        |  - Problem solving  |  🎁 VALUE           |  - Personal assist  |  👥 CUSTOMER        |
|  - Coopetition      |  - Platform/network |     PROPOSITIONS    |  - Self-service     |     SEGMENTS        |
|  - Joint ventures   |  - Supply chain     |                     |  - Automated        |                     |
|  - Buyer-supplier   |                     |                     |  - Communities      |                     |
|                     +---------------------+  - Newness          |  - Co-creation      |  - Mass market      |
|                     |                     |  - Performance      |                     |  - Niche market     |
|                     |  🏗️ KEY RESOURCES   |  - Customization    +---------------------+  - Segmented        |
|                     |                     |  - Design           |                     |  - Diversified      |
|                     |                     |  - Brand/Status     |  📢 CHANNELS        |  - Multi-sided      |
|                     |  - Physical         |  - Price            |                     |    platform         |
|                     |  - Intellectual     |  - Cost reduction   |                     |                     |
|                     |  - Human            |  - Risk reduction   |  - Direct/Indirect  |                     |
|                     |  - Financial        |  - Accessibility    |  - Owned/Partner    |                     |
|                     |                     |  - Convenience      |  - 5 phases:        |                     |
|                     |                     |                     |    Aware→Eval→      |                     |
|                     |                     |                     |    Buy→Deliver→     |                     |
|                     |                     |                     |    After-sales      |                     |
+---------------------+---------------------+---------------------+---------------------+---------------------+
|                                           |                                                               |
|  💸 COST STRUCTURE                         |  💰 REVENUE STREAMS                                             |
|                                           |                                                               |
|  - Cost-driven vs Value-driven            |  - Asset sale / Usage fee / Subscription                      |
|  - Fixed costs / Variable costs           |  - Lending/Renting/Leasing / Licensing                        |
|  - Economies of scale / scope             |  - Brokerage fees / Advertising                               |
|                                           |  - Fixed pricing / Dynamic pricing                            |
+-------------------------------------------+---------------------------------------------------------------+
```

---

## Block-by-Block Analysis

### 1. 👥 Customer Segments

The different groups of people or organizations an enterprise aims to reach and serve.

**Analysis Questions:**
- For whom are we creating value?
- Who are our most important customers?
- Are we serving a mass market, niche, segmented, diversified, or multi-sided platform?
- What are the distinct needs of each segment?
- Which segments are growing/shrinking?

**Types:**
| Type | Description | Example |
|------|-------------|---------|
| Mass Market | No distinction between segments | Consumer electronics |
| Niche Market | Specialised, tailored | Luxury goods |
| Segmented | Slightly different needs | Retail banking vs. wealth management |
| Diversified | Unrelated segments | Amazon: retail + AWS |
| Multi-sided Platform | Two or more interdependent segments | Credit cards: merchants + cardholders |

---

### 2. 🎁 Value Propositions

The bundle of products and services that create value for a specific Customer Segment.

**Analysis Questions:**
- What value do we deliver to the customer?
- Which customer problems are we helping to solve?
- Which customer needs are we satisfying?
- What bundles of products/services do we offer per segment?

**Value Drivers:**
- **Newness** — satisfying entirely new needs
- **Performance** — improving product/service performance
- **Customisation** — tailoring to specific needs
- **"Getting the Job Done"** — helping customers get things done
- **Design** — superior design and UX
- **Brand/Status** — signalling status
- **Price** — comparable value at a lower price
- **Cost Reduction** — helping customers reduce costs
- **Risk Reduction** — reducing risks customers face
- **Accessibility** — making things available to new segments
- **Convenience/Usability** — making things easier to use

---

### 3. 📢 Channels

How a company communicates with and reaches its Customer Segments to deliver a Value Proposition.

**Analysis Questions:**
- Through which channels do our segments want to be reached?
- How are we reaching them now? How are our channels integrated?
- Which channels work best? Which are most cost-efficient?
- How are we integrating them with customer routines?

**Channel Phases:**
1. **Awareness** — How do we raise awareness?
2. **Evaluation** — How do we help customers evaluate our VP?
3. **Purchase** — How do customers purchase?
4. **Delivery** — How do we deliver the VP?
5. **After Sales** — How do we provide post-purchase support?

---

### 4. 💞 Customer Relationships

The types of relationships a company establishes with specific Customer Segments.

**Analysis Questions:**
- What type of relationship does each segment expect?
- Which ones have we established? At what cost?
- How are they integrated with the rest of our business model?
- What is the customer lifetime value (CLV)?

**Relationship Types:**
- **Personal Assistance** — human interaction during/after sales
- **Dedicated Personal Assistance** — assigned representative
- **Self-Service** — no direct relationship; provide the means
- **Automated Services** — automated and personalised
- **Communities** — user communities for knowledge exchange
- **Co-creation** — customers help create value (reviews, UGC)

---

### 5. 💰 Revenue Streams

The cash a company generates from each Customer Segment (costs subtracted = profit).

**Analysis Questions:**
- For what value are customers really willing to pay?
- For what do they currently pay? How are they currently paying?
- How would they prefer to pay?
- How much does each revenue stream contribute to overall revenues?

**Revenue Types:**
| Type | Description |
|------|-------------|
| Asset Sale | Selling ownership rights |
| Usage Fee | Charged per use |
| Subscription | Continuous access |
| Lending/Renting/Leasing | Temporary exclusive use |
| Licensing | Permission to use IP |
| Brokerage Fees | Intermediation services |
| Advertising | Fees for advertising a product/service |

**Pricing Mechanisms:** Fixed (list, feature-dependent, segment-dependent, volume-dependent) vs. Dynamic (negotiation, yield management, real-time market, auctions)

---

### 6. 🏗️ Key Resources

The most important assets required to make a business model work.

**Analysis Questions:**
- What key resources do our value propositions require?
- Our distribution channels? Customer relationships? Revenue streams?
- Which resources are most expensive? Most critical?

**Resource Categories:**
- **Physical** — facilities, machines, vehicles, POS, distribution networks
- **Intellectual** — brands, patents, copyrights, data, partnerships
- **Human** — essential in knowledge-intensive and creative industries
- **Financial** — cash, credit lines, stock options, guarantees

---

### 7. ⚙️ Key Activities

The most important things a company must do to make its business model work.

**Analysis Questions:**
- What key activities do our value propositions require?
- Our distribution channels? Customer relationships? Revenue streams?
- What activities differentiate us from competitors?

**Activity Categories:**
- **Production** — designing, making and delivering (manufacturing)
- **Problem Solving** — new solutions for individual customers (consulting, hospitals)
- **Platform/Network** — platform management, promotion and provisioning

---

### 8. 🤝 Key Partners

The network of suppliers and partners that make the business model work.

**Analysis Questions:**
- Who are our key partners and suppliers?
- Which key resources do we acquire from partners?
- Which key activities do partners perform?
- What are the motivations for partnerships?

**Partnership Motivations:**
- **Optimization & Economy of Scale** — reduce costs, outsource non-core
- **Reduction of Risk & Uncertainty** — strategic alliances in uncertain markets
- **Acquisition of Resources & Activities** — extend capabilities via partners

**Partnership Types:**
1. Strategic alliances between non-competitors
2. Coopetition: strategic partnerships between competitors
3. Joint ventures to develop new businesses
4. Buyer-supplier relationships for reliable supply

---

### 9. 💸 Cost Structure

All costs incurred to operate a business model.

**Analysis Questions:**
- What are the most important costs inherent in our business model?
- Which key resources are most expensive?
- Which key activities are most expensive?
- Is our model more cost-driven or value-driven?

**Characteristics:**
- **Cost-driven** — minimise costs wherever possible (no-frills airlines)
- **Value-driven** — focused on value creation (luxury hotels)
- **Fixed Costs** — remain the same regardless of volume (salaries, rent)
- **Variable Costs** — vary proportionally with volume (materials)
- **Economies of Scale** — cost advantages from increased output
- **Economies of Scope** — cost advantages from a broader scope of operations

---

## Value Proposition Canvas (VPC) Deep Dive

The Value Proposition Canvas zooms into two blocks of the BMC: **Value Propositions** and **Customer Segments**, providing a detailed tool for designing products/services that match what customers truly want.

### Customer Profile

```
                    +----------------------------------+
                   /          GAINS                    \
                  /   What outcomes and benefits        \
                 /    customers want or would be         \
                /     delighted by?                       \
               /                                          \
              +            CUSTOMER                        |
              |              JOBS                          |
              |              JOBS                          |
              |                                            |
              |   What tasks are customers               |
              |   trying to perform? What problems       |
              |   are they trying to solve?               |
               \                                          /
                \                                        /
                 \     PAINS                              /
                  \   What annoys customers?            /
                   \  What prevents them from          /
                    \ getting the job done?            /
                     +-------------------------------+
```

#### Customer Jobs
- **Functional jobs** — specific tasks to perform or problems to solve
- **Social jobs** — how customers want to be perceived (status, power, trust)
- **Emotional jobs** — desired emotional states (security, satisfaction)
- **Supporting jobs** — buyer of value, co-creator, transferrer

**Questions:**
- What functional tasks is your customer trying to get done?
- What social goals is your customer trying to achieve?
- What emotional needs is your customer trying to satisfy?
- What basic needs is your customer trying to fulfill?

#### Customer Pains
- **Undesired outcomes** — functional, social, emotional, ancillary
- **Obstacles** — things preventing getting started or slowing down
- **Risks** — potential negative outcomes that could go wrong

**Questions:**
- What does your customer find too costly? (time, money, effort)
- What makes your customer feel bad? (frustrations, annoyances)
- What are the main difficulties and challenges?
- What negative social consequences do they fear?
- What risks do they fear? (financial, social, technical)

#### Customer Gains
- **Required gains** — without these, the solution does not work
- **Expected gains** — basic expectations, even if not articulated
- **Desired gains** — beyond expectations, but customers would love to have them
- **Unexpected gains** — beyond imagination; delightful surprises

**Questions:**
- What savings would make your customer happy? (time, money, effort)
- What quality levels do they expect?
- What would make your customer's life easier?
- What positive social consequences do they desire?
- What do they dream about? What would be a big achievement?

---

### Value Map

```
                    +----------------------------------+
                   /      GAIN CREATORS                  \
                  /   How do products/services           \
                 /    create customer gains?              \
                /                                         \
               /                                          \
              +        PRODUCTS &                          |
              |        SERVICES                            |
              |       PRODUCTS & SERVICES                    |
              |                                            |
              |   What products and services              |
              |   does your VP build on?                  |
               \                                          /
                \                                        /
                 \   PAIN RELIEVERS                        /
                  \  How do products/services           /
                   \ alleviate customer pains?         /
                    +-------------------------------+
```

#### Products & Services
List all products, services, and features your VP builds on:
- Physical/tangible goods
- Intangible (copyrights, after-sales)
- Digital (downloads, online recommendations)
- Financial (investment funds, insurance)

#### Pain Relievers
How exactly do your products/services alleviate specific customer pains?
- Do they produce savings? (time, money, effort)
- Do they make customers feel better? (kill frustrations)
- Do they fix underperforming solutions?
- Do they put an end to difficulties/challenges?
- Do they eliminate risks?

#### Gain Creators
How exactly do your products/services create customer gains?
- Do they create savings that delight?
- Do they produce outcomes customers expect or exceed them?
- Do they copy or outperform current solutions?
- Do they make customers' lives easier?
- Do they create positive social consequences?
- Do they deliver something customers dream about?

---

### Fit Assessment

Three stages of fit:

| Stage | Name | Description |
|-------|------|-------------|
| 1 | **Problem-Solution Fit** | Evidence that customers care about certain jobs/pains/gains AND your VP addresses them |
| 2 | **Product-Market Fit** | Evidence that your VP actually creates value in the market (traction) |
| 3 | **Business Model Fit** | Evidence that your VP can be embedded in a profitable, scalable business model |

**Fit Checklist:**
- [ ] VP addresses the most important jobs, most severe pains, most desired gains
- [ ] VP focuses on few things but does them extremely well
- [ ] VP is aligned with how customers measure success
- [ ] VP differentiates from competition on jobs/pains/gains that matter
- [ ] VP addresses functional, social AND emotional jobs

---

## Business Model Patterns

### 1. Freemium
- **Structure:** Free basic service + premium paid tier
- **Logic:** Large free user base, small % converts to paid
- **Key Metrics:** Conversion rate, CAC, CLV, free-to-paid ratio
- **Examples:** Spotify, Dropbox, LinkedIn
- **BMC Impact:** Two customer segments (free/paid), cost structure must support large free base

### 2. Platform / Multi-sided
- **Structure:** Connect two or more distinct user groups
- **Logic:** Network effects — value increases as users join each side
- **Key Metrics:** Liquidity, match quality, cross-side network effects
- **Examples:** Uber, Airbnb, Google (users + advertisers)
- **BMC Impact:** Multiple customer segments, chicken-and-egg challenge, often subsidize one side

### 3. Razor-and-Blade
- **Structure:** Cheap/free base product + expensive consumables
- **Logic:** Lock-in through base product, recurring revenue from consumables
- **Key Metrics:** Installed base, consumable margin, repurchase rate
- **Examples:** Printers/ink, Nespresso/capsules, gaming consoles/games
- **BMC Impact:** Revenue shifts from one-time sale to repeat purchases

### 4. Subscription
- **Structure:** Recurring payments for continuous access
- **Logic:** Predictable revenue, reduced churn vs. transactional
- **Key Metrics:** MRR/ARR, churn rate, LTV, CAC payback period
- **Examples:** Netflix, SaaS tools, Dollar Shave Club
- **BMC Impact:** Revenue streams shift from transactional to recurring

### 5. Long Tail
- **Structure:** Sell less of more — many niche products alongside bestsellers
- **Logic:** Aggregated niche sales can equal/exceed hit sales
- **Key Metrics:** SKU count, niche revenue %, discovery/recommendation quality
- **Examples:** Amazon, Netflix catalog, Etsy
- **BMC Impact:** Key resource = massive inventory/platform; key activity = recommendation/curation

### Additional Patterns:
- **Open Business Model** — systematically collaborate with outside partners (P&G Connect+Develop)
- **Unbundling** — separate infrastructure, product innovation and customer relationship businesses
- **Bait & Hook** — subsidised or free initial offer plus ongoing revenue through contracts or services (unlike Razor-and-Blade, lock-in is contractual rather than consumable-based; for example, subsidised phones with carrier contracts)

---

## Canvas-to-Hypothesis Process (Lean Startup Integration)

The BMC is a tool for **hypotheses**, not facts. Each block contains assumptions to be tested.

### Step-by-Step Process:

```
 +-----------+     +-----------+     +-----------+     +-----------+
 |  1. MAP   | --> |  2. RANK  | --> | 3. TEST   | --> | 4. LEARN  |
 |           |     |           |     |           |     |           |
 | Fill the  |     | Identify  |     | Design    |     | Validate  |
 | canvas    |     | riskiest  |     | cheapest  |     | or pivot  |
 | with      |     | hypotheses|     | experiment|     | each      |
 | hypotheses|     | (leap of  |     | to test   |     | hypothesis|
 |           |     |  faith)   |     | each one  |     |           |
 +-----------+     +-----------+     +-----------+     +-----------+
                                           |
                                           v
                                   +---------------+
                                   | 5. ITERATE    |
                                   |               |
                                   | Update canvas |
                                   | Pivot or      |
                                   | persevere     |
                                   +---------------+
```

**For each building block:**

1. **State the hypothesis clearly** — "We believe [customer segment] will [pay/use/switch] for [value proposition] through [channel]"
2. **Identify the riskiest assumption** — What must be true for this to work?
3. **Design the experiment** — MVP, landing page, concierge, Wizard of Oz, A/B test
4. **Define success metrics** — What number proves/disproves the hypothesis?
5. **Run and learn** — Build-Measure-Learn loop

### Hypothesis Priority Matrix:

| | High Uncertainty | Low Uncertainty |
|---|---|---|
| **High Impact** | TEST FIRST | Monitor |
| **Low Impact** | Test later | Assume true |

### Pivot Types (from Lean Startup):
- **Zoom-in Pivot** — single feature becomes whole product
- **Zoom-out Pivot** — whole product becomes single feature
- **Customer Segment Pivot** — same product, different customers
- **Customer Need Pivot** — same customers, different problem
- **Platform Pivot** — app becomes platform (or vice versa)
- **Channel Pivot** — different distribution mechanism
- **Revenue Model Pivot** — different monetization approach
- **Value Capture Pivot** — change how you capture value

---

## Output Format

When generating a BMC analysis, use this structure:

### `/think:bmc` — Full Canvas Output

```
# 🎯 Business Model Canvas: [Company/Product Name]

## 👥 Customer Segments
[Segment analysis]

## 🎁 Value Propositions
[Value proposition per segment]

## 📢 Channels
[Channel strategy per phase]

## 💞 Customer Relationships
[Relationship type per segment]

## 💰 Revenue Streams
[Revenue model with pricing]

## 🏗️ Key Resources
[Critical resources]

## ⚙️ Key Activities
[Essential activities]

## 🤝 Key Partners
[Partner network]

## 💸 Cost Structure
[Cost model]

---

## 🔗 Block Interactions
[How blocks reinforce or conflict with each other]

## ⚠️ Riskiest Hypotheses
[Top 3 assumptions to test first]

## 💡 Recommendations
[Strategic suggestions]
```

### `/bmc:vpc` — Value Proposition Canvas Output

```
# 🎯 Value Proposition Canvas: [Product] → [Segment]

## 👤 Customer Profile

### 📋 Jobs to Be Done
- Functional: ...
- Social: ...
- Emotional: ...

### 😣 Pains
- [Severity: 🔴 Extreme / 🟠 High / 🟡 Moderate / 🟢 Low]

### 😊 Gains
- [Importance: ⭐ Required / 🌟 Expected / ✨ Desired / 💫 Unexpected]

## 📦 Value Map

### 🛠️ Products & Services
[List]

### 💊 Pain Relievers
[Mapping to specific pains]

### 🚀 Gain Creators
[Mapping to specific gains]

## ✅ Fit Assessment
[Problem-Solution / Product-Market / Business Model fit status]
```

### `/bmc:pattern` — Pattern Analysis Output

```
# 🔄 Business Model Pattern Analysis: [Company/Product]

## Current Pattern
[Identified pattern(s)]

## Pattern Fit Assessment
[Why this pattern works/doesn't work]

## Alternative Patterns
[Other patterns to consider with pros/cons]

## Hybrid Opportunity
[How to combine patterns for competitive advantage]
```

---

## Process Guidelines

1. **Always start with Customer Segments** — the customer is the heart of any business model
2. **Work right-to-left** — Segments → VP → Channels → Relationships → Revenue → then left side
3. **One canvas per significant customer segment** if segments have very different needs
4. **Use the VPC before filling the main canvas** for deeper customer understanding
5. **Test hypotheses in order of risk** — start with the ones that could kill the business
6. **Revisit and iterate** — the canvas is a living document, not a one-time exercise
7. **Compare before/after** — when pivoting, create a new canvas and compare side by side
