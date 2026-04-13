> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: healthguard-dev
description: "HealthGuard development — health insurance analysis, benefits maximization, appointment planning, medical cost estimation, and FSA/HSA optimization. MANDATORY TRIGGERS: Working on the health insurance app, building benefits tracking features, creating appointment planners, medical cost estimators, plan comparison tools, FSA/HSA trackers, or any feature that helps users understand and maximize their health coverage. Also trigger for 'insurance', 'benefits', 'deductible', 'copay', 'FSA', 'HSA', or health-related financial planning."
---

# HealthGuard Development Skill

HealthGuard bridges the gap between "I have insurance" and "I'm using my insurance intelligently." Most people leave money on the table because they don't understand what's covered, when to schedule, or how their plan actually works. The AI bridges this knowledge gap.

## Core Intelligence Engines

### 1. Benefits Usage Tracker
Shows how much of each benefit category has been used vs available.

**Categories tracked:**
- Preventive care (usually 100% covered — most people underuse this)
- Dental (cleanings, X-rays, major work, annual max)
- Vision (exams, frames, contacts, annual allowance)
- Mental health (therapy sessions, often has a visit cap)
- Physical therapy / specialist visits
- Prescription coverage (tiers, deductible, out-of-pocket max)
- FSA/HSA balance and deadline

**Coaching:** "You've used 2 of your 4 covered therapy sessions this year. You have 3 months left — if you don't use them, they don't roll over. Want me to add appointment reminders?"

### 2. Benefits Maximization Engine
Tells users exactly what they're leaving on the table.

```
UNUSED BENEFITS ALERT:

You're leaving an estimated $1,840 in benefits unused this year:
├── 2 preventive care visits ($0 copay) — $380 value
├── 1 dental cleaning (covered 100%) — $180 value
├── Vision exam + $200 frame allowance — $350 value
├── 6 unused therapy sessions — $930 value

RECOMMENDED ACTION PLAN:
1. Schedule dental cleaning this month (call: [your dentist])
2. Book annual physical before year-end
3. Use vision allowance — frames expire Dec 31
4. Consider therapy sessions — they don't roll over

TOTAL POTENTIAL SAVINGS: $1,840 in covered services you've already paid for via premiums
```

**This is the killer coaching moment.** Users don't realize they're already paying for these benefits through premiums. Not using them is literally throwing money away.

### 3. Appointment Optimizer
Plans the most efficient schedule for maximizing coverage within benefit periods.

**Intelligence:**
- Map all annual/semi-annual benefits to a calendar
- Account for waiting periods ("dental major work" often has a 6-month wait)
- Cluster appointments to minimize time off work
- Front-load preventive care to catch issues early
- Account for deductible strategy (if close to meeting deductible, schedule more now)

**Coaching:** "You've spent $800 of your $1,500 deductible. If you schedule that specialist visit now ($300), you'll hit your deductible — and the rest of the year is covered at 90% instead of 70%. That could save $400+ if anything else comes up."

### 4. Medical Cost Estimator
Estimates out-of-pocket costs for procedures based on the user's specific plan.

```
PROCEDURE: Dental Crown

Your plan (Delta Dental PPO):
├── In-network cost: ~$1,200
├── Plan pays: 50% of major work
├── Your cost: ~$600
├── Remaining annual max after: $400 of $1,500
└── Deductible already met: Yes

Out-of-network:
├── Typical cost: $1,500-2,000
├── Plan pays: 30% of UCR
├── Your cost: ~$1,200-1,500

COACHING: "Going in-network saves you $600-900. If you need additional
dental work this year, get the crown first — it eats the most of your
annual max, and you want remaining benefits for the other work."
```

### 5. Plan Comparison Engine
Annual open enrollment decision support.

```
PLAN COMPARISON: 2026 Open Enrollment

                    | Current (PPO)    | Option B (HDHP+HSA) | Option C (HMO)
--------------------|------------------|---------------------|----------------
Monthly premium     | $450             | $280                | $380
Annual premium cost | $5,400           | $3,360              | $4,560
Deductible          | $1,500           | $3,000              | $500
Out-of-pocket max   | $6,000           | $7,000              | $4,000
HSA eligible?       | No               | Yes (+$170/mo tax-free) | No

SCENARIO MODELING:
If you use healthcare like last year ($4,200 in claims):
├── Current PPO total cost: $7,920 (premiums + OOP)
├── HDHP+HSA total cost: $6,560 (premiums + OOP - HSA tax savings)
├── HMO total cost: $6,760 (premiums + OOP)

COACHING: "The HDHP saves you $1,360/year AND builds a tax-free savings
account. The catch: you pay more upfront for each visit until you hit
$3,000. If you can handle a $3,000 worst-case year, the HDHP wins
financially. The HSA rolls over forever — it's basically a retirement
account for medical expenses."
```

### 6. FSA/HSA Optimization Engine
Maximize tax-advantaged health accounts.

**FSA tracking:**
- Balance remaining vs deadline
- Projected expenses vs balance
- "Use it or lose it" countdown
- Eligible purchase suggestions when balance is at risk

**HSA tracking:**
- Contribution vs annual limit
- Investment growth (if balance > threshold)
- Tax savings calculator
- Long-term projection (HSA as retirement vehicle)

**Coaching:** "You have $340 left in your FSA with 6 weeks until expiration. You could: buy new prescription glasses ($200), stock up on contacts ($120), or get OTC medications. Don't let this expire — it's money you already set aside tax-free."

## AI Provider Routing

| Task | Provider | Why |
|------|----------|-----|
| Benefits tracking | Rule engine | Deterministic math |
| Cost estimation | Rule engine + Claude | Rules for math, Claude for explaining trade-offs |
| Plan comparison | Claude | Complex scenario analysis with personalization |
| Appointment scheduling | Rule engine | Calendar optimization is algorithmic |
| Benefits explanation | Claude | Translating insurance jargon to plain language |

## SpendSense Integration Points

HealthGuard is a vertical integration into SpendSense:

1. **Medical expense tracking**: SpendSense auto-categorizes medical transactions → HealthGuard maps them to deductible progress
2. **FSA/HSA spending**: SpendSense flags eligible purchases → HealthGuard optimizes which account to use
3. **Premium budgeting**: Monthly premiums show up in SpendSense recurring expenses → HealthGuard shows the value received
4. **Annual cost projection**: HealthGuard's plan comparison feeds into SpendSense's annual budget forecast

## Data Model

```
InsurancePlan
├── id, name, type (PPO/HMO/HDHP), plan_year
├── premium_monthly, deductible, oop_max
├── coverage_details → CoverageCategory[]
│   ├── category, in_network_rate, out_network_rate
│   ├── annual_limit, visits_included, waiting_period
│   └── requires_referral, requires_preauth
└── hsa_eligible, fsa_eligible

BenefitsUsage
├── id, plan_id, category, period (year)
├── used_amount, used_visits
├── remaining_amount, remaining_visits
└── last_claim_date

HealthAccount (FSA/HSA)
├── id, type, balance, contribution_ytd
├── annual_limit, employer_contribution
├── deadline (FSA), investment_balance (HSA)
└── transactions[] → HealthTransaction

Appointment
├── id, type, provider, date
├── estimated_cost, actual_cost
├── covered_amount, oop_amount
└── deductible_applied, status
```

## Key User Flows

1. **Onboarding**: Upload plan documents or manually enter plan details → AI extracts coverage info
2. **Dashboard**: Benefits usage bars, upcoming appointments, FSA countdown, deductible progress
3. **"Am I covered?"**: User asks about a procedure → AI checks plan and estimates cost
4. **Annual Review**: Open enrollment → plan comparison with scenario modeling
5. **Appointment Planning**: AI suggests optimal scheduling based on benefits and deductible status
