> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: buildcalc-dev
description: "BuildCalc development — construction estimation, material calculation, labor costing, project timelines, and budget tracking for renovation and building projects. MANDATORY TRIGGERS: Working on the construction estimator app, building material calculators, labor estimators, project timeline tools, construction budget trackers, or any feature for home renovation or building projects. Also trigger for 'construction', 'renovation', 'materials', 'labor costs', 'contractor', 'building project', or estimate/bid creation."
---

# BuildCalc Development Skill

BuildCalc turns "how much will this renovation cost?" from a stressful guessing game into an informed, data-backed decision. The AI fills the knowledge gap between homeowner and contractor — teaching users what things should cost, what to watch for, and how to manage their project.

## Core Intelligence Engines

### 1. Material Calculator Engine
Converts project dimensions into material lists with waste factors.

**Calculation formulas (proven industry standards):**
```python
MATERIAL_FORMULAS = {
    "drywall_sheets": lambda sqft: math.ceil(sqft / 32 * 1.10),     # 4x8 sheets, 10% waste
    "paint_gallons": lambda sqft: math.ceil(sqft / 350 * 2),         # 2 coats, 350sqft/gal
    "flooring_sqft": lambda sqft: math.ceil(sqft * 1.10),            # 10% waste/cuts
    "tile_sqft": lambda sqft: math.ceil(sqft * 1.15),                # 15% waste for tile
    "lumber_2x4_studs": lambda linear_ft: math.ceil(linear_ft / 16), # 16" on center
    "insulation_batts": lambda sqft: math.ceil(sqft / 40),           # R-13 batts per 40sqft
    "electrical_outlets": lambda sqft: max(1, math.ceil(sqft / 60)), # Code: 1 per 60sqft
    "plumbing_fixtures": "manual",                                    # User specifies
}
```

**Coaching:** "I estimated 34 sheets of drywall for your 980 sq ft kitchen. That includes 10% extra for cuts and waste — most pros recommend 10-15%. If your walls have a lot of windows or odd angles, bump to 15% waste (37 sheets)."

### 2. Labor Cost Engine
Estimates labor hours and costs by trade with regional adjustments.

**Base rates (2024-2026 averages, adjustable):**
```python
LABOR_RATES = {
    "demolition":    {"rate": 35, "hours_per_sqft": 0.08},
    "framing":       {"rate": 45, "hours_per_sqft": 0.15},
    "electrical":    {"rate": 75, "hours_per_sqft": 0.10},
    "plumbing":      {"rate": 80, "hours_per_sqft": 0.08},
    "drywall":       {"rate": 40, "hours_per_sqft": 0.06},
    "painting":      {"rate": 35, "hours_per_sqft": 0.04},
    "flooring":      {"rate": 45, "hours_per_sqft": 0.05},
    "tile":          {"rate": 55, "hours_per_sqft": 0.08},
    "cabinetry":     {"rate": 55, "hours_per_unit": 2.0},
    "countertops":   {"rate": 50, "hours_per_linear_ft": 0.5},
}

REGIONAL_MULTIPLIERS = {
    "midwest":       0.85,
    "south":         0.90,
    "mountain_west": 0.95,
    "northeast":     1.15,
    "pacific":       1.30,
    "metro_premium": 1.20,  # Additional for major cities
}
```

**Coaching:** "Labor for your kitchen is estimated at $8,200. That's based on Midwest rates ($45/hr average). If you're getting bids, anything within 15% of this is normal. A bid more than 25% higher should include an explanation — ask what's driving the extra cost. A bid 30%+ lower might mean corners will be cut."

### 3. Project Estimator Engine
Combines materials + labor + overhead into a complete estimate.

```
ESTIMATE BREAKDOWN:
├── Materials:    $12,400 (42%)
├── Labor:        $8,200  (28%)
├── Permits:      $800    (3%)
├── Contingency:  $3,210  (11%) — 15% of materials+labor
├── Equipment:    $600    (2%)
└── Overhead:     $4,200  (14%) — contractor markup if hiring out

TOTAL: $29,410
├── Low estimate (-15%):  $25,000
├── Mid estimate:         $29,410
└── High estimate (+15%): $33,820
```

**Coaching:** "For a kitchen renovation of this scope, $25K-34K is a realistic range. The biggest variable is your countertop and cabinet choices — upgrading from laminate to quartz adds $3,000-5,000 alone. I'd recommend finalizing those selections first since they swing the budget most."

### 4. Timeline Engine
Generates project schedule with dependencies.

**Phase dependencies (can't start B until A completes):**
```
Demo (3-5 days)
  → Rough Framing (5-7 days)
    → Rough Electrical + Plumbing (3-5 days, can overlap)
      → Inspection checkpoint (1-2 days wait)
        → Insulation + Drywall (5-7 days)
          → Paint + Prime (3-4 days)
            → Flooring (3-5 days)
              → Cabinets + Countertops (3-5 days)
                → Fixtures + Trim (2-3 days)
                  → Final Inspection (1 day)
                    → Punch list (1-3 days)
```

**Coaching:** "Your kitchen renovation should take 6-8 weeks if everything goes smoothly. In reality, plan for 8-10 weeks — inspections can delay by a week, material backorders happen, and weather affects some trades. The critical path is framing → rough-in → inspection. If that inspection fails, everything shifts. Make sure your contractor pulls permits before demo starts."

### 5. Budget vs Actual Tracker
Real-time project cost tracking against estimates.

**Intelligence features:**
- Variance alerts: "Plumbing is 30% over estimate — $2,400 vs $1,800 budgeted"
- Projected final cost: "At current pace, project will finish $4,200 over budget"
- Change order tracking: "3 change orders totaling $2,800 have been added"
- Contingency burn rate: "You've used 60% of contingency with 40% of project remaining"

**Coaching:** "Your plumbing came in $600 over because of the gas line reroute — that's a legitimate add, not a red flag. But you've now used half your contingency before drywall. I'd recommend holding firm on fixture selections for the rest of the project to protect the remaining buffer."

### 6. Material Comparison Engine
Compare options at different price/quality tiers.

```
FLOORING COMPARISON (980 sq ft kitchen):

                    | Vinyl Plank  | Laminate     | Engineered Hardwood |
--------------------|-------------|-------------|---------------------|
Material $/sqft     | $3.50       | $2.50       | $7.00               |
Total material      | $3,773      | $2,695      | $7,546              |
Installation $/sqft | $2.00       | $2.50       | $4.00               |
Total installed     | $5,929      | $5,390      | $11,466             |
Durability          | 15-20 years | 10-15 years | 25+ years           |
Moisture resistance | Excellent   | Poor        | Good                |
Resale value impact | Neutral     | Slight neg  | Positive (+$3-5K)   |
Cost per year*      | $330        | $425        | $459                |

* Amortized over expected lifespan
```

**Coaching:** "For a kitchen specifically, I'd avoid laminate — moisture from sinks and dishwashers degrades it faster. Vinyl plank gives you the best value: waterproof, durable, and the lowest cost-per-year. Engineered hardwood adds resale value but costs twice as much installed. Your call — both vinyl and hardwood are solid kitchen choices."

## AI Provider Routing

| Task | Provider | Why |
|------|----------|-----|
| Material calculations | Rule engine | Pure math, no AI needed |
| Labor estimation | Rule engine + regional data | Deterministic with multipliers |
| Cost explanations | Claude | Contextual advice needs reasoning |
| Material comparisons | Claude | Trade-off analysis is nuanced |
| Timeline generation | Rule engine | Dependency chains are algorithmic |
| Budget coaching | Claude | Requires understanding user priorities |

## SpendSense Integration Points

1. **Project budgeting**: BuildCalc total feeds into SpendSense as a planned expense
2. **Payment tracking**: As contractor invoices come in, SpendSense categorizes them → BuildCalc tracks against estimate
3. **Material receipts**: SpendSense identifies Home Depot/Lowe's transactions → BuildCalc tracks material spending
4. **ROI calculation**: BuildCalc estimates renovation value increase → SpendSense tracks as asset appreciation

## Data Model

```
Project
├── id, name, type, sqft, location, status
├── budget_low, budget_mid, budget_high
├── actual_spent, projected_final
├── materials[] → MaterialItem
│   ├── category, name, quantity, unit, unit_price, total
│   └── alternative_id (links to comparison options)
├── labor[] → LaborItem
│   ├── trade, hours, rate, regional_multiplier, total
│   └── contractor_name, bid_amount
├── timeline[] → Phase
│   ├── name, start_date, end_date, duration_days
│   ├── depends_on[], status
│   └── actual_start, actual_end
├── change_orders[] → ChangeOrder
│   ├── description, amount, approved, date
│   └── impact_on_timeline, impact_on_budget
└── contingency_budget, contingency_used
```
