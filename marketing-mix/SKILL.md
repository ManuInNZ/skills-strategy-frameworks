---
name: marketing-mix
version: "1.0.0"
description: "Marketing Mix 4P/7P Framework (McCarthy/Booms & Bitner) — Product, Price, Place, Promotion + People, Process, Physical Evidence for services. The tactical execution layer of marketing strategy."
user-invocable: false
tools: ["Read", "Write", "Edit", "Agent"]
---

# Marketing Mix 4P/7P Framework

The marketing mix is the **tactical execution layer** of marketing strategy.
The 4Ps introduced by Jerome McCarthy (1960), extended to the service 7Ps by Booms and Bitner (1981).

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   TARGET MARKET                         │
│                                                         │
│   ┌───────────┐  ┌───────────┐                          │
│   │  Product   │  │   Price   │                          │
│   │            │  │            │     ◄── Core 4P         │
│   └─────┬─────┘  └─────┬─────┘         (McCarthy)       │
│         │              │                                │
│         ▼              ▼                                │
│   ┌─────────────────────────┐                           │
│   │     CUSTOMER VALUE      │                           │
│   │                           │                           │
│   └─────────────────────────┘                           │
│         ▲              ▲                                │
│         │              │                                │
│   ┌───────────┐  ┌───────────┐                          │
│   │   Place   │  │ Promotion │                          │
│   │            │  │            │     ◄── Core 4P         │
│   └───────────┘  └───────────┘                          │
│                                                         │
│   ─ ─ ─ ─ ─ ─ ─ Extended for Services ─ ─ ─ ─ ─ ─ ─   │
│                                                         │
│   ┌───────────┐  ┌───────────┐  ┌────────────────┐     │
│   │  People   │  │  Process  │  │   Physical     │     │
│   │            │  │            │  │   Evidence     │     │
│   │           │  │           │  │                  │     │
│   └───────────┘  └───────────┘  └────────────────┘     │
│                                                         │
│              ◄── Extended 7P (Booms & Bitner) ──►       │
└─────────────────────────────────────────────────────────┘

        4C Alternative View (Lauterborn, 1990)
        ┌──────────────────────────────────┐
        │  Product  →  Customer Value      │
        │  Price    →  Cost to Customer    │
        │  Place    →  Convenience         │
        │  Promotion → Communication       │
        └──────────────────────────────────┘
```

---

## 1. 📦 Product

A tangible or intangible offering that satisfies customers' needs and wants.

### Kotler's Three Product Levels

```
┌─────────────────────────────────────┐
│        Augmented Product            │
│                                     │
│   warranty, delivery, after-service │
│                                     │
│   ┌─────────────────────────────┐   │
│   │     Actual Product          │   │
│   │                             │   │
│   │   brand, design, quality,   │   │
│   │   features, packaging       │   │
│   │                             │   │
│   │   ┌─────────────────────┐   │   │
│   │   │   Core Product      │   │   │
│   │   │                     │   │   │
│   │   │   core benefit      │   │   │
│   │   │   the customer is   │   │   │
│   │   │   really buying     │   │   │
│   │   └─────────────────────┘   │   │
│   └─────────────────────────────┘   │
└─────────────────────────────────────┘
```

- **Core product**: The benefit customers are really buying. "People don't buy a drill; they buy a hole."
- **Actual product**: Brand, design, quality level, features and packaging
- **Augmented product**: Warranty, delivery, installation, after-sales service and credit

### Product Life Cycle

```
  Revenue/Profit
  ▲
  │         ★ Growth      ★ Maturity
  │        /  Growth      /  Maturity
  │       /              /─────────\
  │      /              /           \  ★ Decline
  │     /              /             \  Decline
  │    /              /               \
  │   / ★ Introduction /               \
  │  /  Introduction /                   \
  │ /               /                     \
  └──────────────────────────────────────────► Time
```

| Stage | Strategic focus | Price | Promotion |
|------|----------|------|------|
| Introduction | Build awareness | Skimming or penetration | High advertising spend |
| Growth | Expand market share | Respond to competition | Brand differentiation |
| Maturity | Maximise profit | Competitive pricing | Reminder advertising |
| Decline | Reduce costs or exit | Discounting | Minimise promotion |

### Product Mix Decisions

- **Width/Breadth**: Number of product lines
- **Depth**: Number of items in each line
- **Length**: Total number of items across all lines
- **Consistency**: Relatedness between product lines

---

## 2. 💰 Price

The total cost customers pay to obtain a product or service.

### Pricing Strategies

| Strategy | Description | When to use |
|------|------|----------|
| **Cost-Plus** | Cost + markup percentage | Manufacturing, B2B tenders |
| **Value-Based** | Price based on perceived customer value | Differentiated and premium products |
| **Competitive** | Reference competitors' prices | Mature markets, homogeneous products |
| **Penetration** | Enter a market at a low initial price | New markets, economies of scale |
| **Skimming** | High initial price, reduced gradually | Innovative products, early adopters |
| **Psychological** | ₩9,900 vs ₩10,000 | B2C, consumer goods |
| **Dynamic** | Varies by demand or time | Airlines, hotels, e-commerce |
| **Premium** | Deliberately high-price positioning | Luxury goods, professional services |

### Price Elasticity of Demand

```
  Ed = (% change in quantity demanded) / (% change in price)

  |Ed| > 1  →  Elastic: a price reduction increases revenue
  |Ed| < 1  →  Inelastic: a price increase increases revenue
  |Ed| = 1  →  Unit elastic
```

**Inelastic product characteristics**: Necessity, few substitutes, high brand loyalty, low share of expenditure
**Elastic product characteristics**: Luxury, many substitutes, low switching costs, high share of expenditure

---

## 3. 🏪 Place

The channels and methods by which products reach customers.

### Distribution Channel Structure

```
  Direct distribution
  ┌──────────┐                    ┌──────────┐
  │ Producer  │ ──────────────────► │ Consumer │
  │ Producer │                    │ Consumer │
  └──────────┘                    └──────────┘

  One-level indirect distribution
  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ Producer  │ ──►│ Retailer │ ──►│ Consumer │
  │ Producer │    │ Retailer │    │ Consumer │
  └──────────┘    └──────────┘    └──────────┘

  Two-level indirect distribution
  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │ Producer  │►│Wholesaler│►│ Retailer │►│ Consumer │
  │ Producer │  │Wholesaler│  │ Retailer │  │ Consumer │
  └──────────┘  └──────────┘  └──────────┘  └──────────┘
```

### Channel Strategies

| Strategy | Description | Examples |
|------|------|------|
| **Intensive** | Use as many outlets as possible | Drinks, snacks, essentials |
| **Selective** | Use selected distribution partners | Appliances, clothing, cosmetics |
| **Exclusive** | Use a limited number of outlets | Luxury goods, cars, franchises |

### Direct vs Indirect Distribution

| Dimension | Direct | Indirect |
|------|--------------|-----------------|
| Control | High | Low |
| Margin | High | Intermediate channel margin |
| Reach | Limited | Wide |
| Initial investment | High | Low |
| Customer data | Directly collected | Indirect |
| Examples | D2C, company-owned shop, sales representatives | Distributors, dealers, marketplaces |

---

## 4. 📣 Promotion

All communication activities that inform customers about a product or service and encourage them to buy.

### Promotional Mix

| Method | Description | Advantages | Disadvantages |
|------|------|------|------|
| **Advertising** | Impersonal communication through paid media | Wide reach | High cost, one-way |
| **PR (Public Relations)** | Media, events, corporate social responsibility | High credibility | Difficult to control |
| **Sales Promotion** | Coupons, discounts, samples, prizes | Immediate response | Short-term, risk of brand damage |
| **Personal Selling** | Direct interaction with a sales representative | Tailored response, relationships | High cost, limited reach |
| **Digital Marketing** | SEO, social media, content, email | Measurable, targetable | Intense competition, changing algorithms |
| **Direct Marketing** | Direct mail, telemarketing, catalogues | Personalised | Risk of being seen as spam |

### Integrated Marketing Communications (IMC)

**Integrated Marketing Communications** — bring all promotional methods together under one consistent message.

```
                    ┌─────────────────┐
                    │  Brand Message  │
                    │                 │
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
     ┌─────▼─────┐   ┌──────▼──────┐   ┌──────▼──────┐
     │  Online    │   │  Offline     │   │ Experience   │
     │  Online   │   │  Offline    │   │ Experience  │
     ├───────────┤   ├─────────────┤   ├─────────────┤
     │ Social    │   │ TV/radio    │   │ Events      │
     │ Search ads│   │ Print       │   │ Pop-up shops│
     │ Content   │   │ Outdoor ads │   │ Exhibitions │
     │ Email     │   │ Direct mail│   │ Experiential│
     └───────────┘   └─────────────┘   └─────────────┘
                             │
                    ┌────────▼────────┐
                    │  Consistent     │
                    │  ONE VOICE      │
                    │                 │
                    └─────────────────┘
```

**Core IMC principles**:
1. Keep messaging consistent across all customer touchpoints
2. Maximise synergy between channels
3. Design around the customer journey
4. Track measurable ROI

---

## 5. 🤝 People — Service 7P Extension

Everyone involved in service delivery (employees, customers and other customers).

### Key Elements

- **Employee Training**: A key determinant of service quality
- **Internal Marketing**: Treat employees as the first customers
- **Customer Interaction**: Manage service touchpoints (MOT: Moments of Truth)
- **Service Culture**: Build a customer-centred organisational culture
- **Hiring Criteria**: Skills + attitude + service mindset

### Service-Profit Chain

```
Internal service quality → Employee satisfaction → Employee retention → External service quality
                                                                          → Customer satisfaction → Customer loyalty → Revenue/growth
```

---

## 6. ⚙️ Process — Service 7P Extension

The procedures, mechanisms and activity flows through which a service is delivered.

### Key Elements

- **Service Blueprinting**: Customer actions + front- and backstage + support processes
- **Standardisation vs Customisation**: Balance consistency and flexibility
- **Queue Management**: Manage perceived waiting time and booking systems
- **Automation**: Self-service, kiosks, chatbots and online booking
- **Service Recovery**: Recovery protocols for service failures

### Service Blueprint Structure

```
┌─────────────────────────────────────────────────────┐
│  Customer Actions                                    │
│  Arrive → Wait → Order → Receive → Use → Feedback    │
├─────── Line of Interaction ─────────────────────────┤
│  Onstage / Front Stage                               │
│  Welcome → Guide → Consult → Deliver service → Follow up │
├─────── Line of Visibility ──────────────────────────┤
│  Backstage                                           │
│  Prepare → Check quality → Manage stock → Write reports │
├─────── Line of Internal Interaction ────────────────┤
│  Support Processes                                   │
│  IT systems → CRM → Logistics → Training → HR        │
└─────────────────────────────────────────────────────┘
```

---

## 7. 🏢 Physical Evidence — Service 7P Extension

Tangible cues and environments that compensate for the intangibility of services.

### Key Elements

- **Servicescape**: The physical environment in which a service is delivered (Bitner, 1992)
  - Ambient conditions: temperature, lighting, music, scent
  - Spatial layout: customer flow, equipment placement, functionality
  - Signs and symbols: signage, interior design, uniforms
- **Tangible cues**:
  - Quality of brochures, business cards and reports
  - Website and app interface
  - Uniforms and equipment condition
  - Facility cleanliness and interior design
- **Digital physical evidence**: UI/UX, reviews, certificates and portfolio

---

## 8. 🔄 4C Alternative View (Lauterborn, 1990)

Shift from the company perspective (4P) to the **customer perspective (4C)**.

| 4P (company view) | 4C (customer view) | What changes |
|:---:|:---:|---|
| Product | **Customer Value** | "What should we make?" → "What does the customer want?" |
| Price | **Cost to Customer** | Price tag → total cost of ownership (including time, effort and psychological cost) |
| Place | **Convenience** | Distribution channel → the easiest way for customers to buy |
| Promotion | **Communication** | One-way advertising → two-way dialogue and relationship-building |

**Tip**: Plan with the 4Ps, then validate through the 4C lens.

---

## Output Format

Present the analysis in this format:

```markdown
# 🎯 Marketing Mix Analysis: {Company/product name}

## 📋 Analysis Overview
- Subject: {Subject of analysis}
- Industry: {Industry}
- Purpose: {Purpose of analysis}

## 📦 Product
- Core benefit:
- Product lines:
- Differentiators:
- PLC stage:

## 💰 Price
- Pricing strategy:
- Price range:
- Compared with competitors:
- Estimated elasticity:

## 🏪 Place
- Channel strategy:
- Main channels:
- Coverage:
- Digital share:

## 📣 Promotion
- IMC strategy:
- Main methods:
- Core message:
- Digital strategy:

## 🤝 People (if applicable)
- Key personnel:
- Training/capabilities:
- MOT management:

## ⚙️ Process (if applicable)
- Service flow:
- Level of standardisation:
- Digitisation:

## 🏢 Physical Evidence (if applicable)
- Servicescape:
- Tangible cues:

## 🔄 4C Validation
| 4P | Assessment through the 4C lens | Improvement opportunities |
|----|-------------|----------|

## 💡 Key Recommendations
1.
2.
3.
```

---

## Sub-Commands

### `/think:marketing-mix` — Full 7P Analysis
Full 7P marketing mix analysis, applicable to all industries, including services.

**Process**:
1. Identify the company, product or service
2. Analyse the current state of each of the 4Ps
3. Extend the analysis to 7Ps where services are involved
4. Cross-check through the 4C perspective
5. Assess marketing mix coherence
6. Develop key recommendations

### `/think:marketing-mix:4p` — 4P Product-Focused Analysis
Product-focused 4P analysis for manufacturing, consumer goods and B2B products.

**Focus**:
- In-depth analysis of the three product levels
- Determine the PLC stage and recommend a strategy
- Assess product mix (width, depth and length)
- Map the price-quality matrix
- Evaluate distribution channel efficiency

### `/think:marketing-mix:service` — Service-Specific 7P Analysis
7P analysis tailored to services, centred on IHIP characteristics (intangibility, heterogeneity, inseparability and perishability).

**Focus**:
- Create a service blueprint
- Identify and manage Moments of Truth (MOT)
- Apply the service quality gap model (SERVQUAL)
- Analyse People, Process and Physical Evidence in depth
- Assess the Service-Profit Chain

### `/think:marketing-mix:audit` — Marketing Mix Audit
Audit the coherence and effectiveness of the current marketing mix.

**Audit areas**:
1. **Internal consistency**: Coherence between 4P/7P elements (price and positioning, place and target, etc.)
2. **External fit**: Fit with the market environment, competition and customer needs
3. **Strategic alignment**: Alignment with STP (segmentation, targeting, positioning)
4. **Gap analysis**: Current state vs ideal state
5. **Prioritisation matrix**: Rank improvements by impact and ease of implementation

**Output**: Score each 4P/7P element from 1–5; provide a coherence matrix and improvement roadmap
