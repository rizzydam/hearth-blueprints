> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: bizpulse-dev
description: BizPulse development — Business intelligence dashboard for freelancers and side hustle owners. Revenue tracking, expense analysis, client profitability, project intelligence, growth metrics, and tax planning.
---

# BizPulse Development Skill

## Overview

BizPulse brings SpendSense-level intelligence to anyone running a side hustle, freelancing, or building a small business. It tracks revenue streams, analyzes business expenses, identifies which clients are profitable, monitors project profitability, predicts growth, and optimizes tax deductions.

**Core Problem**: Freelancers and side hustlers often don't know if they're actually making money. They see gross revenue but don't account for taxes, equipment, subscriptions. They spend on client work but don't allocate costs properly. They don't know their burn rate or runway. BizPulse gives them the intelligence to run a real business.

---

## Six Intelligence Engines

### 1. Revenue Intelligence Engine
**Purpose**: Track income streams and identify patterns, risks, and opportunities.

**Capabilities**:
- Categorize revenue sources: Client work, products, subscriptions, passive income
- Track revenue by client: Who generates most income? Who are the high-value clients?
- Revenue forecasting: Project next 3-6 months based on pipeline and historical patterns
- Seasonality detection: Do certain months generate more revenue?
- Client concentration risk: What % of revenue comes from top 3 clients? (Risk if concentration is high)
- Growth trajectory: Month-over-month growth rate and trends
- Payment tracking: Days to payment (invoice to receipt), overdue invoice alerts

**Data Model**:
```
RevenueEntry:
  - revenue_id: UUID
  - user_id: UUID
  - revenue_date: date (when income was earned, not when paid)
  - revenue_amount: float
  - currency: str (USD, etc)
  - client_id: UUID (if from a client)
  - client_name: str
  - revenue_type: enum(client_project | product_sale | subscription | freelance_service | passive_income | other)
  - project_id: UUID (if from a project)
  - invoice_number: str (optional, for tracking)
  - payment_status: enum(pending | partially_paid | fully_paid | overdue)
  - payment_date: date (if applicable)
  - days_to_payment: integer (invoice date to payment received)
  - description: str (what was the revenue for?)
  - recurring: bool (is this recurring income?)
  - created_at: datetime

RevenueAnalysis:
  - analysis_id: UUID
  - user_id: UUID
  - analysis_period: enum(monthly | quarterly | annual)
  - period_start: date
  - period_end: date
  - total_revenue: float
  - revenue_by_source: List[Source]
    - source: str (Client A, Product X, Subscriptions)
    - amount: float
    - percentage: float (% of total revenue)
    - trend: str (increasing | stable | declining)
  - revenue_by_type: List[Type]
    - type: enum(client_project | product_sale | subscription | etc)
    - amount: float
    - percentage: float
  - client_concentration: Object
    - top_3_revenue_percentage: float (e.g., 65% means top 3 clients = 65% of revenue)
    - concentration_risk: enum(low | medium | high) (diversification health)
    - recommendation: str (if concentration risk is high)
  - growth_metrics: Object
    - month_over_month_growth: float (% change from last month)
    - quarterly_growth: float
    - year_to_date_growth: float
    - growth_trajectory: str (accelerating | steady | declining)
  - revenue_forecast_next_3_months: List[Forecast]
    - month: str
    - forecasted_revenue: float
    - confidence_level: float (0-1, based on historical variability)
  - payment_health: Object
    - average_days_to_payment: float (how long invoices take to get paid)
    - overdue_amount: float (invoices still waiting)
    - overdue_count: integer
    - payment_reliability_score: float (are clients paying on time?)

ClientRevenue:
  - client_revenue_id: UUID
  - user_id: UUID
  - client_id: UUID
  - client_name: str
  - total_revenue_lifetime: float
  - total_revenue_ytd: float
  - revenue_this_month: float
  - revenue_last_month: float
  - average_project_value: float
  - projects_completed: integer
  - projects_pending: integer
  - payment_reliability_score: float (do they pay on time?)
  - average_days_to_payment: float
  - last_paid_date: date
  - relationship_duration_months: integer (how long have you worked with them?)
  - client_value_rank: integer (where do they rank by revenue?)
  - growth_with_client: float (% change year-over-year with this client)
```

**Integration Points**:
- SpendSense: Revenue + expenses → actual profitability
- Project Intelligence: Link revenue to specific projects
- Forecasting: Use to estimate business growth and plan hiring

---

### 2. Expense Intelligence Engine
**Purpose**: Categorize business expenses and identify optimization opportunities.

**Capabilities**:
- Categorize expenses: Subcontractors, software subscriptions, equipment, marketing, office supplies, etc
- Identify tax-deductible expenses: Flag what can be deducted on Schedule C
- Burn rate calculation: How fast are you spending? Can you sustain this?
- Expense trend analysis: Are tool costs increasing? Equipment replacement cycles?
- Cost per revenue dollar: What % of revenue is spent on business operation?
- Subscription audit: All recurring software/tool costs, highlight unused ones
- Travel & mileage tracking: Categorize and track for tax deduction

**Data Model**:
```
BusinessExpense:
  - expense_id: UUID
  - user_id: UUID
  - expense_date: date
  - amount: float
  - currency: str
  - expense_category: enum(subcontracting | software | equipment | marketing | office | travel | utilities | phone | professional_services | other)
  - description: str
  - vendor: str
  - payment_method: enum(credit_card | bank_transfer | cash | check)
  - receipt_attached: bool
  - is_tax_deductible: bool
  - tax_category: str (if deductible, what schedule line?)
  - project_id: UUID (if expense is for a specific project)
  - created_at: datetime

SoftwareSubscription:
  - subscription_id: UUID
  - user_id: UUID
  - vendor_name: str
  - subscription_name: str
  - cost_monthly: float
  - cost_annual: float
  - billing_date: date (recurring)
  - renewal_date: date (when will it renew/need renewal decision?)
  - active: bool
  - business_critical: bool (essential vs nice-to-have)
  - last_used_date: date (if tracked)
  - usage_pattern: enum(daily | weekly | monthly | rarely)
  - alternatives_available: List[str] (what else could you use?)
  - cost_efficiency_score: float (value for money, 0-1)
  - cancellation_ease: enum(easy | moderate | difficult)
  - created_at: datetime

ExpenseAnalysis:
  - analysis_id: UUID
  - user_id: UUID
  - analysis_period: enum(monthly | quarterly | annual)
  - period_start: date
  - period_end: date
  - total_expenses: float
  - expenses_by_category: List[Category]
    - category: str
    - amount: float
    - percentage_of_total: float
    - percentage_of_revenue: float
  - tax_deductible_expenses: List[Deductible]
    - category: str
    - amount: float
    - tax_line_item: str (Schedule C line number)
  - recurring_expenses: List[Recurring]
    - expense: str
    - monthly_amount: float
    - annual_amount: float
    - necessity: enum(critical | important | discretionary)
  - variable_expenses: List[Variable]
    - category: str
    - fluctuation: str (how much does this vary month to month?)
  - burn_rate: float (monthly average spending)
  - cash_runway_months: float (if business shut down today, how many months could you sustain on savings?)
  - cost_per_revenue_dollar: float (e.g., 0.35 means you spend $0.35 for every $1 revenue)
  - optimization_opportunities: List[Opportunity]
    - opportunity: str
    - potential_savings: float
    - difficulty: enum(easy | moderate | hard)
  - software_spend: Object
    - total_monthly_subscriptions: float
    - total_annual_subscriptions: float
    - subscription_count: integer
    - potentially_unused_subscriptions: List[str] (likely can be canceled)
```

**Integration Points**:
- SpendSense: Business expense categorization (separate from personal)
- Tax Intelligence Engine: Feed deductible expenses to tax planning
- Project Intelligence: Allocate expenses to specific projects for profitability

---

### 3. Client Intelligence Engine
**Purpose**: Analyze which clients are actually profitable and worth serving.

**Capabilities**:
- Client profitability: Revenue minus costs allocated to that client
- Client lifetime value: Total revenue from client minus all associated costs
- Client payment reliability: Do they pay on time? Any payment issues?
- Project history with client: How many projects, scope creep patterns, changes?
- Relationship health: Are they getting more or less demanding?
- Churn risk: Identify clients likely to leave (declining projects, payment issues)
- Client acquisition cost: What did it cost (in time/marketing) to get this client?
- Client capacity: How many projects can you take on from them?

**Data Model**:
```
Client:
  - client_id: UUID
  - user_id: UUID
  - client_name: str
  - contact_info: str
  - industry: str
  - company_size: str (optional)
  - relationship_start_date: date
  - acquisition_source: enum(referral | outreach | website | job_board | cold_contact | existing_client_referral)
  - acquisition_cost_estimated: float (time/marketing spent to acquire)
  - total_projects_completed: integer
  - projects_in_progress: integer
  - total_revenue_lifetime: float
  - total_revenue_ytd: float
  - total_expenses_serving_client: float (labor, subcontractors, tools allocated to them)
  - average_project_value: float
  - average_project_duration_weeks: float
  - scope_creep_frequency: enum(rare | occasional | frequent) (do they expand scope mid-project?)
  - payment_reliability: float (0-1, 1=always on time)
  - average_days_to_payment: float
  - contract_terms: str (retainer, per-project, hourly, etc)
  - renewal_likelihood: float (0-1, will they continue working with you?)
  - churn_risk: enum(low | medium | high)
  - communication_style: str (responsive, slow, demanding, etc)
  - relationship_satisfaction: float (0-1, do you enjoy working with them?)
  - notes: str
  - active: bool (still working with them?)
  - last_engagement_date: date
  - created_at: datetime

ClientProfitability:
  - profitability_id: UUID
  - client_id: UUID
  - user_id: UUID
  - analysis_period: enum(lifetime | ytd | last_year)
  - total_revenue: float
  - direct_costs_allocated: float
    - labor_hours: float (your time, valued at hourly rate)
    - subcontractor_costs: float
    - tool_costs_allocated: float (% of subscriptions used for them)
    - materials_costs: float
  - gross_profit: float (revenue - direct costs)
  - gross_margin: float (gross_profit / revenue)
  - profitability_rating: enum(highly_profitable | profitable | breakeven | unprofitable | very_unprofitable)
  - profitability_rank: integer (where do they rank among all clients?)
  - payment_risk: float (0-1, risk they don't pay or delay payment)
  - client_lifetime_value: float (total profit expected from relationship)
  - recommendation: str
    - "MAINTAIN: Highly profitable, reliable. Great relationship."
    - "OPTIMIZE: Profitable but scope creeping. Set boundaries on revisions."
    - "RENEGOTIATE: Unprofitable at current rates. Increase price or reduce scope."
    - "EXIT: Unprofitable, unreliable, and difficult. Consider ending relationship."

ClientChurnRisk:
  - churn_analysis_id: UUID
  - client_id: UUID
  - user_id: UUID
  - risk_score: float (0-1, where 1 = extremely likely to churn)
  - risk_factors: List[Factor]
    - factor: str ("No projects in 4 months" | "Payment delays increasing" | "Reduced project frequency")
    - weight: float (how much does this factor contribute to churn risk?)
  - protective_factors: List[Factor]
    - factor: str ("Long-term retainer contract" | "Strong relationship" | "Increasing project volume")
  - predicted_churn_date: date (if applicable, when do you think they'll leave?)
  - churn_prevention_actions: List[Action]
    - action: str ("Check in about upcoming needs" | "Renegotiate contract terms")
    - timeline: str (when should this happen?)
```

**Integration Points**:
- Revenue Intelligence: Track revenue per client
- Project Intelligence: Allocate project costs to client profitability
- Growth Intelligence: Identify high-value clients for relationship investment

---

### 4. Project Intelligence Engine
**Purpose**: Track project profitability, scope creep, time allocation, and resource usage.

**Capabilities**:
- Project budget vs actual: Did the project come in on budget or over?
- Time tracking: Hours allocated, hourly profitability
- Scope creep detection: Changes to scope, impact on timeline/cost
- Project margin: Is this project profitable at the price charged?
- Resource allocation: What % of your time/tools did this project consume?
- Client delivery quality: Did you meet timeline and scope expectations?
- Lessons learned: What would you do differently next time?
- Project profitability vs industry benchmark: How does this project's margin compare?

**Data Model**:
```
Project:
  - project_id: UUID
  - user_id: UUID
  - client_id: UUID
  - project_name: str
  - project_type: str (web development, design, writing, consulting, etc)
  - start_date: date
  - end_date: date (actual completion, if done)
  - planned_end_date: date
  - status: enum(planning | in_progress | completed | on_hold | cancelled)
  - project_description: str
  - project_scope: str (what's included in this project)
  - estimated_hours: float
  - actual_hours: float (time tracking)
  - project_value: float (revenue to be generated)
  - fixed_price: bool (or hourly/retainer)
  - hourly_rate_applied: float (if applicable)
  - created_at: datetime

ProjectBudget:
  - budget_id: UUID
  - project_id: UUID
  - estimated_cost: float (labor + subcontractors + materials)
    - estimated_labor_hours: float
    - estimated_labor_cost: float (hours * your rate)
    - estimated_subcontractor_cost: float
    - estimated_materials_cost: float
    - estimated_tool_allocation: float
  - actual_cost: float (as project progresses)
    - actual_labor_hours: float
    - actual_labor_cost: float
    - actual_subcontractor_cost: float
    - actual_materials_cost: float
  - contingency_budget: float (buffer for unexpected costs)
  - budget_remaining: float
  - budget_status: enum(on_track | over | significantly_over)

ProjectProfitability:
  - profitability_id: UUID
  - project_id: UUID
  - user_id: UUID
  - revenue: float
  - direct_costs: float
  - gross_profit: float
  - gross_margin: float (profit / revenue)
  - profitability_rating: enum(highly_profitable | profitable | breakeven | unprofitable)
  - profitability_rank: integer (where does this rank among all your projects?)
  - lesson_learned: str (would you take this project again? What went well/wrong?)

ScopeTracking:
  - scope_change_id: UUID
  - project_id: UUID
  - change_date: date
  - change_description: str
  - scope_increase_or_decrease: enum(increase | decrease)
  - estimated_impact_hours: float (how many extra hours?)
  - estimated_impact_cost: float
  - approved_by_client: bool
  - impact_on_timeline: str (does this delay delivery?)
  - change_request_submitted: bool (did you get paid for this change?)
  - change_request_approved: bool
  - additional_revenue_generated: float (if approved)

TimeTracking:
  - time_entry_id: UUID
  - project_id: UUID
  - user_id: UUID
  - date: date
  - hours: float
  - description: str (what was done)
  - billable: bool (is this billable to client or overhead?)
  - created_at: datetime
```

**Integration Points**:
- Expense Intelligence: Allocate business expenses to projects
- Client Intelligence: Link to client for profitability analysis
- Revenue Intelligence: Match to invoices/revenue entries

---

### 5. Growth Intelligence Engine
**Purpose**: Track business growth metrics and predict trajectory.

**Capabilities**:
- Month-over-month revenue growth: Calculate and trend
- Revenue per hour worked: How much are you earning per hour?
- Growth rate acceleration: Is growth speeding up or slowing down?
- Milestone tracking: Revenue targets, client count targets, income targets
- Capacity planning: At current growth rate, when will you hit capacity?
- Growth levers: Which clients/projects drive growth most?
- Hiring readiness: When can you afford to hire help?
- Break-even analysis: When did business become profitable? Profit trajectory?

**Data Model**:
```
GrowthMetrics:
  - metrics_id: UUID
  - user_id: UUID
  - analysis_period: enum(monthly | quarterly | annual)
  - period_start: date
  - period_end: date
  - total_revenue: float
  - total_expenses: float
  - net_profit: float
  - profit_margin: float (net_profit / revenue)
  - month_over_month_growth_revenue: float (% change from previous month)
  - quarter_over_quarter_growth: float
  - year_over_year_growth: float
  - growth_trajectory: str (accelerating | steady | decelerating)
  - revenue_per_hour_worked: float
  - clients_acquired_this_period: integer
  - clients_lost_this_period: integer
  - net_client_change: integer
  - projects_completed: integer
  - average_project_value: float
  - repeat_client_rate: float (% of revenue from repeat clients)
  - new_client_rate: float (% of revenue from new clients)
  - created_at: datetime

Milestone:
  - milestone_id: UUID
  - user_id: UUID
  - milestone_name: str (e.g., "$10k/month revenue")
  - milestone_type: enum(revenue | client_count | profit | capacity)
  - target_value: float
  - target_date: date
  - current_progress: float (current vs target)
  - projected_completion_date: date (based on growth trajectory)
  - status: enum(not_started | on_track | at_risk | completed)
  - created_at: datetime

GrowthLever:
  - lever_id: UUID
  - user_id: UUID
  - lever_name: str (e.g., "Product-based revenue")
  - revenue_contribution: float (how much revenue comes from this?)
  - revenue_growth_rate: float (how fast is this growing?)
  - effort_required: enum(low | medium | high) (how much work to scale?)
  - potential_ceiling: float (estimated max revenue from this lever)
  - current_utilization: float (% of potential)
  - strategic_priority: enum(maintain | grow | scale | divest)

Capacity:
  - capacity_id: UUID
  - user_id: UUID
  - max_hours_per_week: integer (your working capacity)
  - billable_hours_per_week: float (hours you can charge clients for)
  - overhead_hours_per_week: float (admin, sales, etc)
  - current_utilization: float (% of available hours used)
  - revenue_per_available_hour: float (if you filled all hours)
  - capacity_status: enum(under_utilized | optimal | at_capacity | over_capacity)
  - months_until_at_capacity: float (at current growth rate)
  - hiring_readiness: str (can you afford to hire at this point?)
  - projected_revenue_with_hire: float (if you added 1 contractor/employee)

BreakEvenAnalysis:
  - analysis_id: UUID
  - user_id: UUID
  - analysis_date: date
  - fixed_monthly_costs: float (salaries, rent, insurance)
  - variable_cost_percentage: float (% of revenue spent on direct costs)
  - breakeven_revenue_monthly: float (revenue needed to cover fixed costs)
  - months_to_breakeven: float (how long until profitable, if started with this burn rate)
  - breakeven_achieved_date: date (if applicable, when did business become profitable?)
  - months_to_profitability: float (how long did it take?)
  - current_profit_trajectory: str (accelerating toward higher profitability or declining?)
```

**Integration Points**:
- Revenue + Expense Intelligence: Calculate profitability metrics
- Project Intelligence: Track which projects drive growth most

---

### 6. Tax Intelligence Engine
**Purpose**: Track deductible expenses and calculate quarterly/annual tax obligations.

**Capabilities**:
- Deductible expense tracking: Categorize and sum Schedule C deductible expenses
- Quarterly estimated tax calculation: How much should you set aside quarterly?
- Self-employment tax estimation: Calculate FICA taxes (15.3% of net profit)
- Tax deduction optimization: Identify opportunities to increase deductions
- Home office deduction: Simplified ($5/sq ft) vs detailed calculation
- Vehicle mileage tracking: Log business mileage for deduction
- Quarterly tax payment schedule: When are payments due?
- Tax liability projection: Estimate end-of-year tax bill

**Data Model**:
```
TaxDeductible:
  - deductible_id: UUID
  - user_id: UUID
  - expense_id: UUID (links to business expense)
  - tax_year: integer
  - schedule_c_line_item: str (e.g., "Line 8: Supplies")
  - schedule_c_line_number: integer
  - amount: float
  - documentation: str (receipt attached? etc)
  - created_at: datetime

HomeOfficeDeduction:
  - deduction_id: UUID
  - user_id: UUID
  - tax_year: integer
  - office_square_feet: float
  - deduction_method: enum(simplified | detailed)
  - simplified_deduction: float (square_feet * $5)
  - detailed_deduction: Object (if detailed method)
    - rent_allocated_percent: float
    - utilities_allocated_percent: float
    - insurance_allocated_percent: float
    - depreciation_allocated_percent: float
    - total_detailed_deduction: float
  - deduction_amount: float (whichever method is used)
  - created_at: datetime

MileageTracking:
  - mileage_entry_id: UUID
  - user_id: UUID
  - date: date
  - trip_purpose: str (client meeting, supply pickup, etc)
  - business_purpose: str (clearly explain why this trip is business-related)
  - miles_driven: float
  - project_id: UUID (if tied to a project)
  - client_id: UUID (if tied to a client)
  - created_at: datetime

MileageDeduction:
  - deduction_id: UUID
  - user_id: UUID
  - tax_year: integer
  - irs_standard_mileage_rate: float (set by IRS annually, e.g., 0.67 per mile for 2024)
  - total_business_miles: float
  - total_deduction: float (miles * rate)
  - mileage_log_complete: bool (did you track all your mileage?)

QuarterlyTaxEstimate:
  - estimate_id: UUID
  - user_id: UUID
  - tax_year: integer
  - quarter: enum(q1 | q2 | q3 | q4)
  - estimated_revenue: float (revenue earned this quarter)
  - estimated_expenses: float (deductible expenses)
  - estimated_net_profit: float
  - self_employment_tax: float (15.3% of net profit, but slightly reduced)
  - income_tax_estimate: float (federal, using estimated tax bracket)
  - total_quarterly_tax_estimate: float
  - tax_payment_due_date: date
  - tax_payment_made: bool
  - tax_payment_amount: float
  - tax_payment_status: enum(pending | paid | late)
  - created_at: datetime

AnnualTaxSummary:
  - summary_id: UUID
  - user_id: UUID
  - tax_year: integer
  - total_revenue: float
  - cost_of_goods_sold: float (direct costs of revenue)
  - gross_profit: float
  - total_deductible_expenses: float
    - by_category: Object (supplies, advertising, rent, utilities, etc)
  - net_profit: float
  - self_employment_tax: float
  - estimated_income_tax: float
  - total_estimated_tax_liability: float
  - estimated_tax_paid_ytd: float
  - remaining_tax_due: float (or refund due)
  - effective_tax_rate: float (total_tax / revenue)
  - created_at: datetime

TaxOptimizationOpportunity:
  - opportunity_id: UUID
  - user_id: UUID
  - opportunity: str (e.g., "Consider S-Corp election at $100k+ profit")
  - estimated_savings: float
  - complexity: enum(simple | moderate | complex)
  - requires_professional: bool (should you consult a CPA?)
  - action_required: str
```

**Integration Points**:
- Expense Intelligence: All business expenses feed into deduction tracking
- Revenue Intelligence: Gross profit calculation for tax purposes
- Project Intelligence: Allocate costs to projects for Schedule C

---

## Data Model Summary

**Primary Tables**:
- `revenue` — Income entries by source
- `business_expenses` — Deductible business spending
- `clients` — Client relationship tracking and profitability
- `projects` — Project tracking, budgeting, profitability
- `time_tracking` — Hours logged per project
- `growth_metrics` — Business growth KPIs
- `tax_deductibles` — Tax year tracking and deduction calculation

**Integration Tables**:
- `project_expenses` — Allocate expenses to projects
- `client_projects` — Link projects to clients
- `software_subscriptions` — Recurring tool costs

---

## User Coaching Examples

### For Revenue Analysis
**Scenario**: Freelancer reviews monthly revenue.
```
"Your March revenue: $8,500 (up 12% from February)

REVENUE BREAKDOWN:
  - Client A (web projects): $5,200 (61%)
  - Client B (design work): $2,100 (25%)
  - Product sales: $1,200 (14%)

OPPORTUNITY: Client A generates 61% of your revenue. That's concentration risk.
If you lost them, your business would be severely impacted. Consider:
  • Diversifying to 3-4 primary clients instead of 2
  • Selling more products (1099 retainer revenue)
  • Onboarding 2-3 new clients this quarter

FORECAST: At current growth (12%/month), you'll hit $15k/month by September."
```

### For Profitability Analysis
**Scenario**: Freelancer reviews project profitability.
```
"PROJECT PROFITABILITY SUMMARY:

Project 'Website Redesign' (Client A)
  Revenue: $6,000
  Your labor: 80 hours @ $100/hr = $8,000
  Subcontractor: -$2,000
  Tools allocated: -$500
  ━━━━━━━━━━━━━━━━━━━━
  Gross Profit: -$4,500 ❌ LOSS

PROBLEM: This project is unprofitable because:
  • You underestimated scope (planned 60 hours, took 80)
  • Scope creep: Client added 4 rounds of revisions
  • You're working below your rate

LESSON: Client A pushes scope. Next project with them:
  • Increase quote by 20% (for your rate/scope creep)
  • Set revision limit: 3 rounds max
  • Charge $500/hour for out-of-scope changes

At proper pricing, this would be a $1,500 profit."
```

### For Tax Planning
**Scenario**: Freelancer planning Q2 tax payment.
```
"Q2 TAX ESTIMATE (April-June)

Estimated Revenue: $26,000
Deductible Expenses: $5,200 (software, supplies, home office)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Net Self-Employment Income: $20,800

Taxes Owed:
  • Self-employment tax (15.3%): $3,182
  • Federal income tax (24% bracket): $4,800
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Total Q2 Tax: $7,982

DUE: June 17, 2024

PLANNING:
  • Set aside $7,982 for payment
  • Increase deductions if possible (buy software before June 30)
  • Home office: You qualified for $150/month deduction (doesn't count toward quarterly estimate, but reduces annual liability)

Your YTD tax liability is $22,500. You've paid $15,000 so far.
You're on track—keep setting aside 30% of profit."
```

### For Client Profitability
**Scenario**: Freelancer reviews which clients are most profitable.
```
"CLIENT PROFITABILITY ANALYSIS:

Client A (Web Development)
  Revenue YTD: $15,000
  Costs YTD: $7,200 (your labor + subcontractors)
  Profit: $7,800
  Margin: 52%
  Status: HIGHLY PROFITABLE ✓

Client B (Graphic Design)
  Revenue YTD: $8,500
  Costs YTD: $5,100 (your labor mainly)
  Profit: $3,400
  Margin: 40%
  Status: PROFITABLE ✓

Client C (Consulting)
  Revenue YTD: $4,200
  Costs YTD: $3,800 (your time, communication overhead)
  Profit: $400
  Margin: 9%
  Status: BARELY PROFITABLE ⚠️

RECOMMENDATION:
  • MAINTAIN Client A (high value, healthy margin)
  • GROW Client B (good margin, could do more work)
  • RENEGOTIATE Client C: Increase rates 25% or reduce scope. At 9% margin, you're essentially giving away labor."
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Income entry: Add revenue manually or import from invoicing tool
2. Expense categorization: Tax-deductible vs personal
3. Monthly summary: Revenue, expenses, profit (simple)
4. Client roster: Track clients and revenue per client
5. Project tracking: Start/end, hours logged, budget tracking
6. Basic tax deduction categorization
7. Monthly profit/loss statement

**Essential Integrations**:
- SpendSense: Separate business vs personal spending
- SkillForge: Link business skill-building to tax deduction (professional development)

**Not MVP** (Phase 2):
- Time tracking app integration
- Invoicing integration (Stripe, PayPal sync)
- Client concentration risk analysis
- Churn prediction
- Advanced tax estimation
- Hiring readiness prediction
- Scenario modeling

---

## Integration Architecture

### With SpendSense
- **Data Flow**: Business expenses tagged separately from personal spending
- **Intelligence**: Cost analysis, profit calculation (revenue - expenses)
- **Example**: Freelancer logs invoice in BizPulse, SpendSense shows expense breakdown, BizPulse calculates profit

### With SkillForge
- **Data Flow**: Professional development courses linked to tax deduction (continuing education)
- **Intelligence**: Track learning paths tied to business growth (new skill → new service offering)
- **Example**: "You completed the Advanced Python course ($500). This qualifies as professional development deduction."

### With HealthGuard
- **Data Flow**: Business health insurance costs fed to tax deduction
- **Intelligence**: Calculate HSA/FSA impact on business profitability
- **Example**: "Your health insurance premium is $450/month. This is a Schedule C deduction if you're self-employed."

### With CareerPath
- **Data Flow**: Freelance rate benchmarking vs industry standards
- **Intelligence**: Salary negotiation for contract work
- **Example**: "Your effective hourly rate is $95. Market rate for similar work is $120. Consider raising rates 15-20%."

---

## Implementation Patterns

### Separate Business from Personal
All money is business by default until explicitly marked personal. This ensures proper tax tracking.

### Real-Time Profitability
Dashboard shows live profit: Revenue - Expenses = Profit, updated as transactions come in.

### Tax Readiness
Every deductible expense is categorized to Schedule C line item so year-end tax filing is simplified.

### Client/Project Accountability
Every revenue dollar and expense is linked to client and/or project so profitability is transparent.

---

## Success Metrics

**For Users**:
- Profit visibility: Users know within $100 what they'll make this month
- Tax readiness: Year-end tax filing takes <1 hour (vs 10+ hours without tools)
- Client profitability: Know which clients are worth serving
- Project pricing: Avoid future unprofitable projects by learning from past ones

**For Business**:
- Expense categorization accuracy: % of expenses correctly categorized
- Tax deduction completeness: % of eligible deductions captured
- User retention: Freelancers continue using tool (indicates value)

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- Revenue/expense tracking: CRUD operations with categorization
- Profitability calculation: SQL aggregate functions
- Tax calculation: Configurable tax rates and deduction schedules
- Growth forecasting: Time-series analysis of revenue trends

**Frontend**: Next.js 15 + React
- Dashboard: KPI cards (revenue, profit, growth %)
- Income entry: Forms for manual invoice logging or CSV import
- Expense categorization: Drag-and-drop assignment to categories
- Reports: Monthly P&L, client profitability, tax summary

**Integrations**: APIs to SpendSense, SkillForge, invoicing tools (Stripe, Square)

---

## Phase 2: Advanced Features

**Time Tracking Integration**:
- Connect to Toggl, Harvest, or Clockify
- Auto-calculate project profitability based on time logged

**Invoicing Integration**:
- Sync revenue from Stripe, Wave, FreshBooks
- Auto-match invoices to payments
- Payment tracking and aging

**Forecasting & Scenario Modeling**:
- "If I raise rates 10%, what's my profit impact?"
- "What if I hire a contractor? Breakeven analysis."
- "Seasonal forecasting: I'm busiest in Q4."

**Advanced Tax Planning**:
- S-Corp election recommendation (when does it make sense?)
- Quarterly tax payment optimization
- Estimated tax adjustment (if business changes seasonally)

