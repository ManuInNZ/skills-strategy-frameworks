---
name: okr
version: "1.0.0"
description: "OKR (Objectives and Key Results) — goal-setting framework from Intel/Google. Align organization through ambitious objectives with measurable key results. Includes CFR (Conversations, Feedback, Recognition) for continuous performance management."
user-invocable: false
tools: ["Read", "Write", "Edit", "Agent"]
---

# 🎯 OKR (Objectives and Key Results)

OKRs connect goal-setting with execution. Andy Grove developed the framework at Intel, and John Doerr introduced it at Google, where it spread widely.

**Core philosophy**: "Ideas are easy. Execution is everything." — John Doerr

---

## 📐 OKR Anatomy

OKR = **Objective** (what to achieve) + **Key Results** (how to measure it)

### Structure

```
Objective: [Qualitative, inspiring goal]
├── KR1: [Measurable key result] → 0.0 ~ 1.0
├── KR2: [Measurable key result] → 0.0 ~ 1.0
└── KR3: [Measurable key result] → 0.0 ~ 1.0
```

### Examples

```
Objective: Create an onboarding experience customers love
├── KR1: Increase new-user seven-day retention from 40% to 70%
├── KR2: Increase onboarding completion from 25% to 60%
└── KR3: Reduce onboarding-related support enquiries from 200 to 50 or fewer per month
```

```
Objective: Establish clear technology leadership in industrial cleaning
├── KR1: Win five new contracts after introducing Gerotto equipment
├── KR2: Increase the technical proposal win rate from 30% to 55%
└── KR3: Increase the customer satisfaction NPS score from 60 to 80
```

---

## ✍️ Rules for Writing Objectives

| Rule | Description | Good example | Poor example |
|------|------|---------|---------|
| **Inspiring** | Something that makes the team want to get up in the morning | "Deliver the best customer experience in the industry" | "Improve customer satisfaction" |
| **Qualitative** | Put numbers in the KRs; make the objective directional | "Transform the development team's release speed" | "Increase releases to three per week" |
| **Time-bound** | Usually set for a quarter | "Achieve X in Q2" | An objective with no deadline |
| **Actionable** | Something the team can directly influence | "Improve our team's code quality" | "Our competitor exits the market" |
| **Concise** | One sentence that anyone can remember | One line | More than three lines |

**Number of Objectives**: **3–5 per organisation or team** (ideally three)

---

## 📊 Rules for Writing Key Results

| Rule | Description | Good example | Poor example |
|------|------|---------|---------|
| **Measurable** | Expressed numerically | "Reach monthly revenue of £500,000" | "Increase revenue" |
| **Specific** | Unambiguous | "Acquire 50 new customers" | "Acquire many customers" |
| **Time-bound** | A deadline within the quarter | "By the end of June" | "At some point" |
| **Verifiable** | Can be assessed as yes/no | "App Store rating of at least 4.5" | "Improve the app" |
| **Outcome-focused** | A result, not an output | "Reduce churn by 5%" | "Launch a churn-prevention feature" |

**Number of Key Results**: **2–5 per Objective** (ideally three)

### Scoring: 0.0–1.0

| Score | Status | Interpretation |
|------|------|------|
| **0.0–0.3** | Off track (red) | No meaningful progress |
| **0.4–0.6** | In progress (yellow) | Progress made, but target not reached |
| **0.7–1.0** | Achieved (green) | Target reached or exceeded |

> The **sweet spot for aspirational OKRs is 0.6–0.7**. A score of 1.0 every time suggests the goals are too easy.

---

## 🏗️ OKR Hierarchy and Cascade

```
🏢 Company OKR
    "Reach ₩15bn in revenue and a 12% operating margin in 2026"
        │
        ├── 🏬 Department OKR
        │   "Sales team: acquire 20 new accounts"
        │       │
        │       ├── 👥 Team OKR
        │       │   "Seoul team: win three additional SK group contracts"
        │       │       │
        │       │       └── 👤 Individual OKR
        │       │           "Ms Kim: secure a maintenance contract with SK hynix in Icheon"
        │       │
        │       └── 👥 Team OKR
        │           "Ulsan team: complete negotiations to increase unit prices with Kumho Petrochemical"
        │
        └── 🏬 Department OKR
            "Operations team: reduce the project cost ratio from 85% to 80%"
```

### Cascade Principles

1. **Higher-level OKRs provide context for lower-level OKRs** — direction, not commands
2. **Lower-level OKRs contribute to higher-level KRs** — alignment
3. **60% top-down + 40% bottom-up** — balance autonomy and alignment
4. **Horizontal alignment matters too** — reflect dependencies between departments

---

## 🚀 Committed vs Aspirational OKR

| Dimension | Committed OKR | Aspirational OKR (Moonshot) |
|------|----------------------|-----------------------------------|
| **Expected achievement** | 100% is required | 60–70% counts as success |
| **Resources** | Adequate resources allocated | Starts with constrained resources |
| **If missed** | Analyse the cause and correct it | An opportunity to learn |
| **Nature** | Closer to an operating plan | Innovation and stretch |
| **Proportion** | About 60% of all OKRs | About 40% of all OKRs |
| **Example** | "Reach ₩3bn in revenue in Q2" | "Build the industry's first AI-based quotation automation system" |

> **Google's principle**: "Aim for 10x improvement, not 10%."
> Even when aspirational OKRs are missed, they can produce results far better than the status quo.

---

## 🔄 Quarterly OKR Cycle

```
┌─────────────────────────────────────────────────────────┐
│                 QUARTERLY OKR CYCLE                       │
│                                                         │
│  📝 SET                 📍 CHECK-IN                      │
│  First 1–2 weeks        Every Monday                     │
│  ┌──────────┐          ┌──────────┐                     │
│  │ Set goals │ ──────▶ │ Weekly   │ ──┐                │
│  │ Check     │          │ review   │   │                │
│  │ alignment │          │ Track    │   │                │
│  │ Agree KRs │          │ progress │   │                │
│  │           │          │ Remove   │   │                │
│  │           │          │ blockers │   │                │
│  └──────────┘          └──────────┘   │ (Repeat 12 weeks)│
│       ▲                               │                 │
│       │                               ▼                 │
│  ┌──────────┐          ┌──────────┐                     │
│  │ Reflect  │ ◀────── │ Score    │                     │
│  │ and apply│          │ results  │                     │
│  │ learning │          │ Share    │                     │
│  │ Plan next│          │ results  │                     │
│  │ quarter  │          │ Celebrate│                     │
│  │          │          │ and      │                     │
│  │          │          │ recognise│                     │
│  └──────────┘          └──────────┘                     │
│  🔍 REFLECT             📊 SCORE                         │
│  Week after quarter-end Last week of quarter             │
└─────────────────────────────────────────────────────────┘
```

### Each Stage in Detail

| Stage | Timing | Activities | Output |
|------|------|------|--------|
| **Set** | First 1–2 weeks of the quarter | Brainstorm objectives, define KRs, align vertically and horizontally | Agreed OKR document |
| **Check-in** | Weekly (usually Monday) | Update KR progress, use traffic-light status (R/Y/G), discuss blockers | Weekly progress report |
| **Score** | Last week of the quarter | Score each KR from 0.0 to 1.0; self- and peer-assessment | Quarterly scorecard |
| **Reflect** | After the quarter ends | What worked, what did not, and what to carry into the next quarter | Retrospective notes |

---

## 📜 The History of OKRs: Andy Grove → John Doerr → Google

### Andy Grove at Intel: The Origins of OKRs

- **1970s**: Andy Grove adapted management by objectives (MBO) at Intel to develop **iMBO** (Intel MBO)
- **Key innovation**: Added measurable Key Results to Drucker's MBO
- **Grove's principle**: "A bad decision is better than no decision"
- **Output-oriented**: Focus on outcomes, not activities

### John Doerr's Four OKR Superpowers

John Doerr (*Measure What Matters*, 2018) was central to popularising OKRs. He introduced them at Google in 1999.

| Superpower | Meaning | Description |
|------------|------|------|
| **Focus & Commit** | Focus on a small number of priorities | 3–5 Objectives, each with 2–5 KRs |
| **Align & Connect** | Share OKRs transparently and align the organisation | All staff can see all OKRs; connect goals horizontally and vertically |
| **Track for Accountability** | Review and adjust regularly | Repeat check-ins, scoring and reflection |
| **Stretch for Amazing** | Set ambitious goals | Push beyond current limits with aspirational OKRs |

### OKRs at Google

- Larry Page and Sergey Brin learned from Doerr in 1999
- **Transparency**: Every employee's OKRs were visible on the company intranet
- **Separate from appraisal**: OKR scores do not directly affect performance reviews
- **70% achievement counts as success**: The benchmark for aspirational OKRs

---

## 💬 CFR: Conversations, Feedback, Recognition

The execution engine for OKRs. **Continuous Performance Management** replaces the annual performance review.

### 🗣️ Conversations

| Item | Description |
|------|------|
| **Frequency** | At least monthly (ideally fortnightly) |
| **Format** | One-to-one meeting between manager and employee |
| **Purpose** | Discuss progress, blockers, development and career |
| **Key principle** | The manager listens 70% of the time and speaks 30% |

**Conversation prompts**:
- "Which of your OKRs are you most confident about this quarter?"
- "What is your biggest blocker?"
- "How can I help?"
- "Where would you like to be in six months?"

### 📢 Feedback

| Principle | Description |
|------|------|
| **Timely** | Within 48 hours of the event |
| **Specific** | Not "Well done", but "Your action Y in situation X led to result Z" |
| **Bidirectional** | Upwards as well as downwards, and between peers |
| **Growth-oriented** | Point towards improvement rather than criticise |

### 🏆 Recognition

| Type | Example |
|------|------|
| **Peer-to-peer** | "MVP of the week", a thank-you message |
| **Public** | Recognise contributions at an all-staff meeting |
| **Small rewards** | Coffee, lunch or a small gift voucher |
| **Storytelling** | Share success stories across the organisation |

> **Principles of recognition**: immediate, specific, public and linked to organisational values

---

## ⚠️ Common Mistakes

| # | Mistake | Problem | Solution |
|---|------|------|------|
| 1 | **Too many OKRs** | Lack of focus; only half of every goal is achieved | Limit each team to three Objectives and three KRs per Objective |
| 2 | **KRs are a task list** | Activities are listed, but there are no outcomes | Change "launch X" to "improve metric Y by Z% as a result" |
| 3 | **Sandbagging** | Set easy goals to score 1.0 | Keep at least 40% of OKRs aspirational |
| 4 | **No check-ins** | First review happens at quarter-end | Hold a mandatory 15-minute weekly check-in |
| 5 | **Directly tied to performance reviews** | People avoid stretch goals and set conservative targets | Keep OKR scores separate from compensation |
| 6 | **One-way top-down setting** | Little autonomy and lower motivation | Set at least 40% bottom-up |
| 7 | **Numbers in the Objective** | The goal fails to inspire | Put numbers in KRs; keep Objectives qualitative |
| 8 | **KRs outside the team's control** | "Our competitor's revenue will fall" | Use only metrics the team can directly influence |
| 9 | **Abandoning OKRs mid-quarter** | Change or delete goals when they become difficult | Keep them unless the environment has genuinely changed |
| 10 | **Only individual OKRs** | No organisational alignment | Cascade from Company to Team |

---

## 📋 OKR vs KPI vs MBO

| Dimension | OKR | KPI | MBO |
|------|-----|-----|-----|
| **Meaning** | Objectives and Key Results | Key Performance Indicators | Management by Objectives |
| **Originator** | Andy Grove (Intel, 1970s) | General management practice | Peter Drucker (1954) |
| **Purpose** | Set ambitious goals and align | Monitor current performance | Achieve agreed goals between manager and employee |
| **Cadence** | Quarterly | Continuous | Annual |
| **Target level** | 60–70% counts as success (moonshot) | 100% is the norm | 100% is the norm |
| **Transparency** | Organisation-wide | Department or team | Between manager and employee |
| **Link to reward** | Recommended to keep separate | Often linked | Directly linked |
| **Direction** | Two-way (top-down and bottom-up) | Top-down | Top-down |
| **Flexibility** | Reset each quarter | Fixed through the year | Fixed annually |
| **Nature** | Change and stretch | Stability and management | Agreement and accountability |
| **Best suited to** | Innovation- and growth-oriented organisations | Operational stability | Hierarchical organisations |

### Using Them Together

```
OKR (quarterly stretch goal)
 └── "Transform the customer experience"
      ├── KR: Reach an NPS of 80
      │    └── KPI (continuous monitoring): daily NPS trend, support response time
      └── KR: Reach a 60% repeat-purchase rate
           └── KPI (continuous monitoring): weekly repeat-purchase rate, churn
```

> OKR = **where we are going** (direction), KPI = **whether we are on track** (health), MBO = **what we must do** (assignment)

---

## 📄 Output Format

### OKR Design

```markdown
# 🎯 [Organisation/team name] OKRs — [Quarter, e.g. 2026 Q2]

## Objective 1: [Inspiring goal]
> Type: Committed / Aspirational

| # | Key Result | Baseline | Target | Score |
|---|-----------|--------|------|------|
| KR1 | [Measurable result] | [Current value] | [Target value] | _/1.0 |
| KR2 | [Measurable result] | [Current value] | [Target value] | _/1.0 |
| KR3 | [Measurable result] | [Current value] | [Target value] | _/1.0 |

**Alignment**: ← [Link to higher-level OKR]
**Owner**: [Owner]
**Contributors**: [Contributors]

---

## Objective 2: ...
(Repeat the same format)

---

## 📊 Overall Progress Dashboard

| Objective | Average score | Status |
|-----------|----------|------|
| O1: ... | 0.X | 🟢/🟡/🔴 |
| O2: ... | 0.X | 🟢/🟡/🔴 |

## 💬 CFR Schedule
- One-to-one conversations: [Frequency]
- Check-ins: [Frequency]
- Recognition channel: [Method]
```

---

## 🔧 Sub-commands

### `/think:okr` — Full OKR Design

Design the complete OKR system.

**Process**:
1. Understand the organisational context (mission, vision and strategic priorities)
2. Set Company OKRs (3–5 Objectives)
3. Cascade OKRs to departments and teams
4. Classify as Committed or Aspirational
5. Plan CFR
6. Set the check-in schedule

**Required input**:
- Organisation name, quarter and strategic direction
- Current priorities and challenges
- Team structure (for cascading)

### `/okr:write` — Write and Refine OKRs

Write new OKRs or improve existing ones.

**Process**:
1. Understand the goal
2. Draft the Objective and check it against the five rules
3. Define Key Results and check them against the five rules
4. Check for the ten common mistakes
5. Classify as Committed or Aspirational
6. Present the final OKRs

**Quality checklist**:
- [ ] Is the Objective inspiring?
- [ ] Is each KR an outcome rather than an output?
- [ ] Does each KR have a baseline and target?
- [ ] Can the team directly influence each KR?
- [ ] Are there 2–5 KRs per Objective?
- [ ] Are there 3–5 Objectives in total?

### `/okr:review` — Score and Review OKRs

Score existing OKRs at quarter-end and review the results.

**Process**:
1. Review the existing OKRs
2. Enter actual achievement for each KR
3. Calculate scores from 0.0 to 1.0
4. Determine average scores and status (🟢/🟡/🔴) for each Objective
5. Use these review prompts:
   - "What contributed most to achieving the goals?"
   - "What was the biggest blocker?"
   - "What should we continue or change next quarter?"
   - "Why did any KR score 0.3 or less? Was the goal wrong, or was execution insufficient?"
6. Propose a draft of next quarter's OKRs

**Scoring guide**:
| Situation | Meaning | Action |
|------|------|------|
| Overall average 0.9+ | Goals are too easy | Set more ambitious goals next quarter |
| Overall average 0.6–0.7 | Appropriate aspirational level | Progress is on track |
| Overall average 0.4–0.6 | Some progress, but insufficient | Analyse blockers |
| Overall average 0.3 or lower | Serious execution problem | Reconsider the OKRs or resources |
