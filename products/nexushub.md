> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: nexushub-dev
description: "NexusHub — Personal Optimization Hub. The compound intelligence meta-app aggregating insights from ALL apps. Jordan's original \"Personal Optimization App\" realized. Complete life dashboard (finances, health, family, career, stress, learning, home). 6 intelligence engines including life score, cross-domain insights, priority recommendation, compound progress tracking, life reviews, goal orchestration. MANDATORY TRIGGERS: Building dashboard features, creating meta-intelligence, life reviews, cross-app analysis, multi-domain goals, 'how should I show everything', compound intelligence, personal optimization, 'connecting all apps', or creating unified user views."
---

## NexusHub: Personal Optimization Hub

### Core Purpose
NexusHub is Jordan's original "Personal Optimization App" vision, fully realized. It's not another standalone app—it's the compound intelligence dashboard that aggregates insights from EVERY other app in the ecosystem. One screen to see your complete life picture: finances (SpendSense), health (HealthGuard), family (FamilyHub), career (CareerPath), stress (StressMap), learning (SkillForge), home (HomeBase). NexusHub detects cross-domain patterns humans miss, recommends priorities, tracks how improvements in one domain cascade into others, provides weekly/monthly life narratives, and orchestrates goals across multiple apps.

### Value Proposition
- **Complete Life Picture**: Stop switching between 12 apps—see everything in one view
- **Cross-Domain Insight**: "Your food spending spikes correlate with therapy check-in lows"
- **Smart Prioritization**: Given 50 things happening, what should you focus on RIGHT NOW?
- **Compound Progress**: Track how better budgeting improves stress, sleep, and learning
- **Life Reviews**: AI-generated narrative summaries of your month/quarter
- **Goal Orchestration**: Set "reduce stress by 30%" and NexusHub coordinates actions across 5 apps

---

## 6 Intelligence Engines

### 1. Life Score Engine
**Purpose**: Weighted composite score across all life domains showing balance and progress.

**Data Model**:
```python
class LifeScore(Base):
    __tablename__ = "life_scores"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    timestamp: datetime
    overall_score: float  # 0.0-100, weighted composite
    domain_scores: dict  # {financial: 72, health: 68, relationships: 84, career: 61, stress: 45, learning: 70, home: 75}
    score_trajectory: str  # "improving", "stable", "declining", "volatile"
    calculation_basis: dict  # What contributed to each score

class DomainScore(Base):
    __tablename__ = "domain_scores"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    domain: str  # financial, health, relationships, career, stress, learning, home
    score: float  # 0.0-100
    subscores: dict  # Domain-specific components
    contributing_metrics: list[dict]  # [{metric, weight, value}]
    trend: str  # improving, stable, declining
    timestamp: datetime

class LifeRadarData(Base):
    __tablename__ = "life_radar_data"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    timestamp: datetime
    radar_points: dict  # {financial: 0.72, health: 0.68, ...} for radar chart
    radar_trend: dict  # How each domain changed over time
    balanced_score: float  # How balanced is life? (low variance = balanced)
```

**Implementation**:
- **Domain Scoring Methodology**
  - Financial Health: Debt ratio, savings rate, budget adherence, income stability (0-100)
  - Physical Health: Exercise frequency, sleep quality, medication adherence, health metrics (0-100)
  - Mental Health: Stress level, therapy engagement, resilience metrics, mood trends (0-100)
  - Relationships: Time with family, relationship quality, partner satisfaction, family health (0-100)
  - Career: Job satisfaction, skill growth, income progression, role fit (0-100)
  - Learning: New skills acquired, practice frequency, progress on goals (0-100)
  - Home: Maintenance, organization, safety, comfort level (0-100)
- **Weighting System**: User can set importance weights
  - Default: Equal weight (14% each)
  - Custom: "Career is most important right now" (25%), others adjust
  - Adaptive: AI suggests weights based on stated goals
- **Radar Chart Visualization**: 7-point radar showing balance
  - Ideal: All points near edge (balanced life)
  - Reality: Usually some domains strong, others weak
  - Goal: Increase overall score while improving balance
- **Trajectory Analysis**
  - If all domains declining: intervention needed
  - If one domain improving but others suffer: trade-off analysis
  - If overall stable with internal shifts: optimization happening

**User Coaching Example**:
```
YOUR LIFE SCORE: 68/100 (Moderate)
Trend: IMPROVING (↑ 8 points from 90 days ago)

DOMAIN BREAKDOWN (Radar Chart):
Financial:      72 ████████░ (Good - stable income, debt reducing)
Physical Health: 64 ███████░░ (Fair - exercise inconsistent)
Mental Health:   58 ██████░░░ (Needs work - stress elevated)
Relationships:   84 ██████████ (Excellent - family time consistent)
Career:          61 ██████░░░ (Fair - job searching, skill gaps)
Learning:        70 ████████░ (Good - 2 courses in progress)
Home:            75 ████████░ (Good - recent maintenance, organized)

BALANCE SCORE: 7/10 (Somewhat balanced)
- Relationships are strong anchor
- Mental health is weakest domain
- Financial and learning compensating

90-DAY TRAJECTORY:
- Financial: ↑ 6 points (budgeting discipline improving)
- Physical Health: ↓ 4 points (workouts reduced during job search)
- Mental Health: ↓ 8 points (stress increasing)
- Relationships: ↑ 2 points (family time stable)
- Career: ↓ 3 points (job search plateau)
- Learning: ↑ 5 points (skill development accelerating)
- Home: → 0 points (maintaining, not improving)

INTERPRETATION:
You're balancing financial improvement with career uncertainty. Mental health
declining due to stress (which is dragging down everything). Relationships and
learning are your bright spots.

RECOMMENDATION:
Priority 1: Stabilize mental health (stress is multiplier for other domains)
Priority 2: Stabilize career (job search plateau needs reset)
Priority 3: Maintain relationships (your strongest asset)

Your overall score improved despite career stress because financial discipline
and learning progress offset the losses. Good resilience strategy."
```

---

### 2. Cross-Domain Insight Engine
**Purpose**: Find connections humans miss. "Your food spending spikes when therapy drops."

**Data Model**:
```python
class CrossDomainCorrelation(Base):
    __tablename__ = "cross_domain_correlations"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    domain_1: str  # e.g., "financial" (food spending)
    metric_1: str  # e.g., "restaurant_expense"
    domain_2: str  # e.g., "mental_health" (therapy)
    metric_2: str  # e.g., "therapy_sessions"
    correlation_type: str  # "positive", "negative", "inverse"
    correlation_strength: float  # 0.0-1.0
    time_lag: str  # "immediate", "24h_lag", "week_lag"
    data_points: int  # How many samples support this correlation
    confidence: float  # 0.0-1.0 (statistical significance)
    user_acknowledgement: str  # "resonates", "surprising", "disagree"

class InsightNarrative(Base):
    __tablename__ = "insight_narratives"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    insight_title: str  # "Food Spending Spike When Therapy Drops"
    description: str  # Explanation in plain language
    supporting_correlations: list[str]  # Correlation IDs
    human_readable: str  # "When you skip therapy sessions, you eat out 40% more"
    actionability: str  # "actionable", "interesting", "informational"
    suggested_intervention: str
```

**Implementation**:
- **Correlation Detection**: Scan all apps for time-series patterns
  - Financial spending ↔ Stress level: correlation strength?
  - Exercise frequency ↔ Mood scores: positive correlation?
  - Therapy sessions ↔ Job search activity: any connection?
  - Work hours ↔ Family time: inverse relationship?
- **Temporal Analysis**: Detect time lags
  - Immediate: Same-day correlation (stress → overspending)
  - Lagged: 24h delay (skipped workouts → mood drop next day)
  - Weekly: Week-long lag (job rejection → financial anxiety)
- **Causality vs Correlation**: Flag the difference
  - Positive correlation: Both improving together
  - Causal: A actually causes B (financial stress → health neglect)
  - Confounded: Both caused by third factor (stress → bad sleep & worse eating)
- **Personalization**: Different patterns for different people
  - User A: Exercise → mood boost (immediate)
  - User B: Exercise → better sleep → better mood (48h lag)
  - Don't assume; detect the actual pattern

**User Coaching Example**:
```
CROSS-DOMAIN INSIGHTS: What We Discovered About You

INSIGHT #1: Food Spending ↔ Therapy Sessions (STRONG NEGATIVE)
When therapy frequency drops, food spending increases 40%

Pattern detected:
- Weeks with therapy: avg $180 food spending
- Weeks without therapy: avg $280 food spending
- Lag: 2-3 days (therapy dropout → spending spike)
- Confidence: 92% (15 weeks of data)

What this might mean:
"When you skip therapy, you use food/eating out as coping mechanism"

Actionable insight:
"Maintain consistent therapy schedule to keep food spending in control.
One missed session = $100 overspending typically follows."

User's acknowledgement: ✓ Resonates


INSIGHT #2: Exercise ↔ Job Search Productivity (STRONG POSITIVE)
Days you exercise, you send 3x more job applications

Pattern detected:
- Days with exercise: avg 4.2 applications sent
- Days without exercise: avg 1.3 applications sent
- Lag: Same-day effect (immediate boost in motivation)
- Confidence: 88% (6 weeks job search data)

What this might mean:
"Exercise boosts confidence and motivation for job search tasks"

Actionable insight:
"To accelerate job search, prioritize 30-min workouts.
Effect: +3 applications per day with exercise"

User's acknowledgement: ✓ Surprising (didn't realize)


INSIGHT #3: Learning Progress ↔ Overall Stress (INVERSE)
While taking courses, overall stress score decreases

Pattern detected:
- Weeks with 3+ learning sessions: stress 0.58
- Weeks with 0-1 learning sessions: stress 0.72
- Lag: 3-4 days (learning → sense of progress → lower stress)
- Confidence: 81% (12 weeks data)

What this might mean:
"Skill development and sense of progress reduce stress"

Actionable insight:
"Even during stressful periods, maintaining learning helps.
Consider doubling down on courses during career uncertainty."

User's acknowledgement: Agree


TOP 3 PRIORITIES BASED ON INSIGHTS:
1. Keep therapy consistent (highest financial impact)
2. Daily exercise when possible (highest job search impact)
3. Maintain learning pace (stress reduction multiplier)"
```

---

### 3. Priority Recommendation Engine
**Purpose**: Given 50 things happening, what should user focus on RIGHT NOW?

**Data Model**:
```python
class PriorityItem(Base):
    __tablename__ = "priority_items"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    source_app: str  # Which app surfaced this item
    item_type: str  # "task", "goal", "alert", "opportunity"
    title: str
    urgency: float  # 0.0-1.0 (time pressure)
    importance: float  # 0.0-1.0 (impact if done)
    effort: float  # 0.0-1.0 (time/energy required)
    deadline: Optional[datetime]
    domain: str  # Which life domain
    dependencies: list[str]  # What else must be done first

class PriorityRecommendation(Base):
    __tablename__ = "priority_recommendations"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    top_5_items: list[dict]  # [{rank, item_id, reasoning}]
    recommendation_time: datetime
    focus_area: str  # Which life domain should get attention
    estimated_impact: str
    timeframe: str  # "today", "this week", "this month"

class ImpactAnalysis(Base):
    __tablename__ = "impact_analysis"
    id: str = Column(String, primary_key=True)
    item_id: str
    direct_impact: dict  # Which metrics affected
    compound_impact: dict  # Downstream effects
    opportunity_cost: str  # What gets sacrificed if you do this
    impact_score: float  # 0.0-1.0
```

**Implementation**:
- **Urgency-Importance Matrix** (Eisenhower):
  - High urgency + High importance: DO TODAY
  - High importance + Low urgency: SCHEDULE/PLAN
  - High urgency + Low importance: DELEGATE/MINIMIZE
  - Low importance + Low urgency: ELIMINATE
- **Effort-Impact Analysis**:
  - High impact + Low effort: QUICK WINS (do first)
  - High impact + High effort: STRATEGIC (schedule dedicated time)
  - Low impact + Low effort: FILLER (do when energy permits)
  - Low impact + High effort: AVOID
- **Compound Effect Scoring**: How does this help other domains?
  - Therapy session: -stress, +health, +clarity, +relationships
  - Exercise: +health, +mood, +productivity
  - Budget review: +financial control, -anxiety, +confidence
- **Deadline Awareness**: Hard deadline = forced prioritization
- **User Energy Consideration**: Match effort level to available energy
  - Tired? Prioritize low-effort, high-impact tasks
  - Energized? Tackle the harder strategic items

**User Coaching Example**:
```
YOUR PRIORITIES FOR TODAY (March 28):

RECOMMENDED FOCUS: Financial Stability (SpendSense)
Reason: Financial stress is affecting 3 other domains

TOP 5 ITEMS (Ranked by impact/effort ratio):

1. ✓ QUICK WIN: Review Budget Overdraft Alerts (15 min, HIGH impact)
   - Source: SpendSense (3 overdraft alerts this week)
   - Why: Prevents future fees ($35 each = risk $140)
   - Impact: Reduces financial anxiety, psychological relief
   - Dependencies: None
   - When: Morning (builds momentum, low effort)

2. STRATEGIC: Emergency Budget Reset (45 min, VERY HIGH impact)
   - Source: SpendSense (spending 12% above budget this month)
   - Why: Stabilizes finances, breaks stress cycle
   - Impact: -financial stress, -food spending (related by 40%)
   - Dependencies: Requires focused time
   - When: This morning or tomorrow (dedicate uninterrupted 45min)
   - Alternative: Schedule 30min today + 30min tomorrow if needed

3. MAINTAIN: Therapy Session (60 min, HIGH impact)
   - Source: StressMap (therapy is your best stress tool)
   - Why: Prevents stress spike, reduces food spending
   - Impact: -stress 15%, -food spending 40%, +mood, +clarity
   - Dependencies: Schedule with therapist (MindBridge)
   - When: This week (already on calendar for Thursday?)

4. OPPORTUNITY: Interview Preparation (30 min, MEDIUM impact)
   - Source: CareerPath (job interview Friday)
   - Why: Advance career + reduce job search stress
   - Impact: +career score, potential stress reduction if hired
   - Dependencies: Review company background first
   - When: This afternoon (builds on budget clarity from morning)

5. HABIT: 30-min Workout (30 min, COMPOUND impact)
   - Source: Wellness pattern (you send 3x more applications after exercise)
   - Why: Productivity multiplier for job search
   - Impact: +productivity, +mood, +job search effectiveness
   - When: Morning or lunch (establishes routine)

TODAY'S GAME PLAN:
Morning (1.5 hrs):
  - Overdraft alerts review (15 min) ✓ QUICK WIN
  - Budget reset (45 min) ✓ STRATEGIC
  - 30-min workout (30 min) ✓ HABIT

Afternoon (1 hr):
  - Interview prep (30 min) ✓ OPPORTUNITY
  - Schedule therapy session (10 min)

Defer to this week:
  - Deep learning session (lower priority this week)
  - Home maintenance review (stable, not urgent)

EFFORT: ~3 hours focused work
IMPACT: High (stabilizes finances, improves 4 life domains)
EXPECTED OUTCOMES:
- Financial anxiety reduced (immediate)
- Food spending returns to baseline (-$100/week)
- Job search productivity up (interview prep)
- Stress maintained below critical threshold
- Week ahead feels manageable

Should you do all 5? No.
Minimum recommendation: Items 1-3 (1hr 45min, stabilizes everything)
If you have energy: Add item 4 (interview matters Friday)
Item 5 happens naturally if you have time (optional but valuable)"
```

---

### 4. Compound Progress Engine
**Purpose**: Track how improvements in one area cascade into others.

**Data Model**:
```python
class CompoundProgressEvent(Base):
    __tablename__ = "compound_progress_events"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    initiating_action: str  # "Started budget review" (from SpendSense)
    initiating_domain: str
    cascade_effects: list[dict]  # [{domain, metric, change, magnitude, lag}]
    observation_date: datetime
    total_domains_affected: int
    overall_impact: str  # "positive", "mixed", "negative"

class CompoundProgram(Base):
    __tablename__ = "compound_programs"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    name: str  # "Financial Stability Program"
    initiating_domain: str
    participating_domains: list[str]  # All affected domains
    start_date: datetime
    metrics_tracked: dict  # {domain: [metrics]}
    cascade_hypothesis: str  # What we think will happen
    observed_outcomes: dict  # What actually happened
    roi_score: float  # Overall effectiveness

class DomainConnection(Base):
    __tablename__ = "domain_connections"
    id: str = Column(String, primary_key=True)
    source_domain: str
    target_domain: str
    mechanism: str  # How improvement in one causes improvement in other
    strength: float  # 0.0-1.0 (how strong is the effect)
    observed_count: int  # How many times observed
    average_lag: str  # Typical time between source and effect
```

**Implementation**:
- **Cascade Tracking**: When one domain improves, track ripple effects
  - Budget control → lower financial anxiety → better sleep → better mood → better productivity → more job offers
  - Exercise routine → better mood → less stress eating → better spending → financial improvement
  - Consistent therapy → lower stress → better sleep → better workouts → better overall health
- **Mechanism Documentation**: Explain HOW one leads to another
  - Financial stability → Less anxiety (psychology)
  - Reduced anxiety → Better sleep (neurology)
  - Better sleep → More productivity (cognition)
  - More productivity → Career progress (action-based)
- **Lag Detection**: Not all effects are immediate
  - Financial discipline → Immediate psychological relief
  - Sleep improvement → 3-5 day mood improvement lag
  - Career progress → 2-4 week income stability lag
- **Program Tracking**: Group related improvements into programs
  - "Financial Stability Program": Budget control → spending down → savings up → anxiety down
  - "Health Improvement Program": Exercise → sleep → mood → relationships
  - Measure total impact, not just initiating domain

**User Coaching Example**:
```
COMPOUND PROGRESS TRACKING: Financial Stability Program

INITIATIVE STARTED: Jan 15 (Budget Review + Spending Freeze)
DURATION: 74 days

PRIMARY DOMAIN: Financial
- Credit card balance: $4,200 → $2,100 (50% reduction)
- Monthly overspend: $300 → $50 (83% improvement)
- Overdraft frequency: 3-4/month → 0/month

CASCADING IMPROVEMENTS (Observed):

Day 1-7: Psychological Relief
- Anxiety (self-report): 8/10 → 6/10 (immediate)
- Sense of control: "I have a plan"
- Mental clarity: Spending less mental energy on worry

Day 8-21: Sleep Improvement
- Sleep quality: 5.2 hrs/night → 6.8 hrs/night
- Waking anxiety: High → Low
- Sleep rhythm: Stabilized

Day 22-35: Mood & Energy
- Overall mood: Down 30% → Stabilized
- Daily energy: Consistently low → Consistently adequate
- Motivation: Increased (sleep effect)

Day 36-52: Health Improvement
- Exercise frequency: 1x/week → 4x/week (more energy!)
- Nutrition: Improved (less stress eating, more intentional)
- Health metrics: Stable (sleep quality maintained)

Day 53-74: Productivity & Career
- Job search applications: 2-3/week → 6-8/week
- Interview rate: 1 interview/month → 2-3 interviews/month
- Offer rate: In progress (2 offers in pipeline)

COMPOUND IMPACT ANALYSIS:

Initial change: Budget control (-$300/month overspend)
Expected ROI: $3,600/year savings

Observed cascading effects:
1. Reduced stress → Better sleep: +$0 direct, but better health
2. Better sleep → More productivity: +$0 direct, but 2-3x job applications
3. More applications → Better job prospects: Potential +$5-15k/year
4. Better health → Fewer doctor visits: -$200-300/year medical
5. Less stress eating → Lower food costs: -$40-60/month food savings

TOTAL COMPOUND ROI:
- Direct financial savings: $3,600/year (budget control)
- Indirect income improvement: $5,000-15,000/year (better job)
- Health savings: $200-300/year
- Food savings: $480-720/year

TOTAL: $9,280-19,620/year compound return from initial budget discipline

INTANGIBLE BENEFITS:
- Reduced stress (priceless)
- Better sleep quality (priceless)
- Improved family relationships (from better mood)
- Increased confidence (from visible progress)
- Career momentum (from application volume)

KEY INSIGHT:
Financial discipline didn't just save money—it unlocked improvements
across health, mood, and career. This is why it was priority #1."
```

---

### 5. Life Review Engine
**Purpose**: Weekly/monthly/quarterly AI-generated narrative summaries across all domains.

**Data Model**:
```python
class LifeReview(Base):
    __tablename__ = "life_reviews"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    review_type: str  # "weekly", "monthly", "quarterly", "annual"
    period_start: datetime
    period_end: datetime
    summary_narrative: str  # AI-generated story of what happened
    domain_summaries: dict  # {domain: narrative_summary}
    key_events: list[dict]  # Major happenings, wins, challenges
    metrics_snapshot: dict  # Domain scores, changes, trends
    emotional_tone: str  # "positive", "mixed", "challenging", "breakthrough"
    next_week_focus: str

class ReviewNarrative(Base):
    __tablename__ = "review_narratives"
    id: str = Column(String, primary_key=True)
    review_id: str
    narrative_text: str  # Human-readable story
    tone: str  # Writing voice
    length: str  # "brief", "detailed"
    highlights: list[str]  # Pull-out quotes
    themes: list[str]  # Major themes of the period
```

**Implementation**:
- **Data Aggregation**: Pull data from all 12 apps
  - What happened in finances, health, family, career, learning, etc.?
  - What were the major events, wins, and challenges?
  - How did domains interact?
- **Narrative Generation**: Convert data into readable story
  - Not just list of facts ("You exercised 12 times")
  - Real narrative ("Your fitness routine became the anchor of your week...")
  - Emotional resonance, not just data
- **Personalization**: Write for this user's voice and values
  - If user cares about family: emphasize relationship improvements
  - If user cares about career: emphasize job search progress
  - Adapt tone to their personality
- **Insights Embedded**: Weave in cross-domain discoveries
  - "Your therapy consistency was the key to your financial discipline"
  - "Better sleep enabled the career momentum we saw this month"
- **Forward-Looking**: End with what's coming
  - "Next month's focus should be..."
  - "Watch for these patterns repeating..."

**User Coaching Example**:
```
WEEKLY LIFE REVIEW: March 22-28, 2026

---

This was a week of stabilization after turbulence.

You started the week stressed and scattered—job search plateau, money worries,
family calendar chaos. But by Wednesday, you made a choice: budget review.
That one decision rippled through everything.

FINANCIAL SNAPSHOT:
Your spending freeze is holding. $127 under budget this week, first time since
January. Credit card balance down another $200. You're building real momentum.
The psychological shift is visible: less anxiety, more control.

HEALTH & WELLNESS:
Sleep improved measurably. You're averaging 6.8 hours now, up from 5.2. Better
sleep meant more workout consistency—4 sessions this week. Exercise became your
stress medicine. The physical improvements are feeding emotional resilience.

CAREER MOMENTUM:
This is the breakthrough. Six job applications this week (typically 2-3). That's
directly correlated with your exercise routine—you send 3x more applications on
workout days. Interview scheduled for Friday. This could be a turning point.

RELATIONSHIPS:
Family time consistent and quality. Partner appreciated your improved mood.
One conflict resolved smoothly (would've escalated before). Less financial stress
meant less irritability. These things connect.

STRESS & MENTAL HEALTH:
Overall stress down 2 points (0.62 → 0.60). Therapy session was stabilizing.
You're developing resilience muscles. Early warning signs (multi-domain
deterioration) are not present. You're managing well.

LEARNING:
One course completed, one in progress. Slower pace than typical, but that's
appropriate given job search intensity. Quality over quantity.

HOME:
Maintenance on track. No escalations. Organized and stable.

---

WEEK IN THEMES:

"Discipline Creates Clarity"
Your budget review was the inflection point. Discipline in one area (finances)
created clarity, which enabled better decisions everywhere else. This is the
compound effect working.

"Sleep is the Foundation"
Your biggest win was improving sleep. Everything builds from that. Better sleep
→ better mood → better decisions → better outcomes. If you ever feel like
things are falling apart again, sleep is the first place to stabilize.

"Momentum is Building"
Job search was stalled. Now you have interview Friday. Career could shift this
week. Even if Friday's interview doesn't land the job, you've recovered agency
and productivity. That matters.

---

LIFE SCORE THIS WEEK: 70/100 (↑ 2 points from last week)

Financial:      75 (↑ 3 points)  - Discipline paying off
Health:         72 (↑ 4 points)  - Sleep improved, exercise routine
Relationships:  85 (→ stable)    - Solid and consistent
Career:         64 (↑ 5 points)  - Job interview incoming, applications up
Learning:       68 (↓ 2 points)  - Slower pace, but intentional
Home:           76 (→ stable)    - Organized, no issues
Stress:         52 (↓ 2 points)  - Trending toward manageable

COMPOUND PROGRESS:
This week validates the compound effect theory. You improved financial discipline,
and it cascaded into health, career, and relationships. This is what success
looks like: improvements in one area unlocking progress everywhere.

---

NEXT WEEK FOCUS:

1. INTERVIEW FRIDAY: Prepare thoroughly. This could be significant.
2. MAINTAIN MOMENTUM: Exercise routine is working. Don't break it.
3. SLEEP CONSISTENCY: Keep that 6.8-hour average. It's your foundation.
4. CONTINUE DISCIPLINE: Budget is holding. One more week of adherence.

You've turned the week around. Keep going.

---

READER'S NOTES:
This was generated from your data across SpendSense, HealthGuard, FamilyHub,
CareerPath, StressMap, SkillForge, and HomeBase. 47 data points informed this
summary. Weekly reviews are personal—feel free to disagree, add context, or
update what actually happened.

Next review: April 4, 2026
```

---

### 6. Goal Orchestration Engine
**Purpose**: Set life goals spanning multiple apps. "Reduce stress by 30%" coordinates actions across 5 apps.

**Data Model**:
```python
class LifeGoal(Base):
    __tablename__ = "life_goals"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    goal_name: str  # "Reduce stress by 30%"
    primary_domain: str  # e.g., "stress"
    participating_domains: list[str]  # "financial", "health", "career"
    target_metric: str  # e.g., "stress_level"
    target_value: float  # e.g., 0.40 (current: 0.57)
    deadline: datetime
    priority: str  # "high", "medium", "low"
    status: str  # "active", "paused", "completed"

class GoalOrchestration(Base):
    __tablename__ = "goal_orchestrations"
    id: str = Column(String, primary_key=True)
    goal_id: str
    orchestrated_actions: list[dict]  # [{app, action, timing, owner_responsibility}]
    success_criteria: list[str]  # How will we know it worked?
    progress_tracking: dict  # Current metrics against targets
    milestone_schedule: list[dict]  # [{date, milestone, success_indicator}]

class GoalActionPlan(Base):
    __tablename__ = "goal_action_plans"
    id: str = Column(String, primary_key=True)
    goal_id: str
    coordinated_actions: list[dict]  # [{domain, app, action, priority, timing}]
    dependencies: list[dict]  # [{action_1, requires, action_2}]
    success_rate_estimate: float  # 0.0-1.0, confidence in goal achievement
```

**Implementation**:
- **Goal Definition**: User sets high-level goal
  - "Reduce stress by 30%"
  - "Lose 15 pounds"
  - "Save $10,000"
  - "Get promoted"
- **Orchestration**: System recommends coordinated actions
  - "Reduce stress by 30%":
    - SpendSense: Budget control (financial stability = less anxiety)
    - HealthGuard: Consistent sleep + exercise
    - StressMap: Therapy schedule, coping strategy tracking
    - FamilyHub: Family time, delegation of responsibilities
    - SkillForge: Limit new learning (reduce cognitive load)
    - HomeBase: Reduce maintenance worry (handle deferred items)
- **Dependency Tracking**: Some actions depend on others
  - Can't exercise consistently without sleep schedule
  - Can't therapy if finances are chaotic (distraction)
  - Career progress requires energy (which requires health)
- **Progress Monitoring**: Track goal progress across apps
  - Weekly check-in on stress level
  - Are all orchestrated actions happening?
  - Is stress reducing as predicted?
  - If not, what's blocking?
- **Adaptation**: Adjust plan if not working
  - Increase therapy frequency if stress not budging
  - Add exercise if sleep still poor
  - Pause other goals if conflicting

**User Coaching Example**:
```
GOAL: Reduce Stress by 30%

CURRENT STATE:
- Stress level: 0.57 (High)
- Target: 0.40 (Moderate, manageable)
- Deadline: June 30, 2026 (3 months)
- Confidence: 78% (achievable with commitment)

ORCHESTRATED ACTION PLAN:

PRIORITY 1: Financial Stability (Stress multiplier)
App: SpendSense
Actions:
  - Week 1: Emergency budget review & spending freeze
  - Weeks 2-12: Weekly budget check-ins
  - Success metric: Zero overdrafts, spending within budget
  - Expected stress impact: -0.08 (14% of goal)

PRIORITY 2: Sleep Foundation (Everything builds on this)
App: HealthGuard
Actions:
  - Weeks 1-4: Establish consistent sleep schedule (10pm-6am)
  - Ongoing: Track sleep quality (target 7 hrs/night)
  - Success metric: Average 7 hrs/night by week 4
  - Expected stress impact: -0.06 (10% of goal)

PRIORITY 3: Therapy Consistency (Direct stress treatment)
App: MindBridge (via StressMap)
Actions:
  - Week 1: Schedule weekly therapy appointments
  - Ongoing: Attend 100% of scheduled sessions
  - Success metric: 12 sessions completed by June 30
  - Expected stress impact: -0.12 (20% of goal)

PRIORITY 4: Exercise Routine (Mood & sleep support)
App: HealthGuard
Actions:
  - Week 1: Commit to 3x/week exercise
  - Weeks 2-12: Maintain schedule, track mood improvement
  - Success metric: 3x/week consistency, improved mood
  - Expected stress impact: -0.05 (8% of goal)

PRIORITY 5: Family/Relationship Maintenance (Support system)
App: FamilyHub
Actions:
  - Week 1: Family meeting on stress & support needs
  - Ongoing: Consistent family time (2 hours/week minimum)
  - Success metric: Partner satisfaction with support
  - Expected stress impact: -0.04 (6% of goal)

OPTIONAL: Career Reset (Remove job search as acute stressor)
App: CareerPath
Actions:
  - Week 2: Job search strategy review
  - Decision: Continue, pause, or pivot?
  - Goal: Clarity (uncertainty is stressing you)
  - Expected stress impact: -0.02 (3% of goal) if resolved

OPTIONAL: Simplify Learning (Reduce cognitive load)
App: SkillForge
Actions:
  - Weeks 1-8: Pause new learning, focus on existing courses
  - Week 9+: Resume only if stress below 0.45
  - Expected stress impact: -0.03 (5% of goal)

---

EXPECTED IMPACT BREAKDOWN:
Financial stability:      -0.08 (14%)
Sleep foundation:         -0.06 (10%)
Therapy consistency:      -0.12 (20%)
Exercise routine:         -0.05 (8%)
Family support:           -0.04 (6%)
Career clarity:           -0.02 (3%)
Reduce cognitive load:    -0.03 (5%)
Compound effects:         -0.08 (13%) ← Actions reinforce each other

TOTAL EXPECTED REDUCTION: -0.48 → but your baseline is 0.57
TARGET: 0.40 is -0.17 from current
CONFIDENCE: 78% (achievable if you do 80% of actions)

---

MILESTONE SCHEDULE:

Week 2 (April 4):
✓ Budget review completed
✓ Sleep schedule established (tracking)
✓ Therapy sessions scheduled
✓ Exercise routine started (week 1)
Checkpoint stress: Should be ~0.52 (5% down)

Week 6 (May 2):
✓ Sleep improving to 7 hrs/night average
✓ 4 therapy sessions completed
✓ Exercise routine consistency at 80%+
✓ Budget holding
✓ Family dynamics improving
Checkpoint stress: Should be ~0.45 (21% down)

Week 12 (June 13):
✓ All milestones achieved
✓ Stress approaching 0.40 target
✓ Therapy showing impact
✓ Sleep quality high
✓ Exercise is habit
Checkpoint stress: Should be ~0.40 (30% down)

---

SUCCESS CRITERIA:

Primary: Stress level reaches 0.40 or below by June 30
Secondary: Maintain improvements (don't regress after June 30)
Tertiary: All participating domains show improvement

RISKS & CONTINGENCIES:

Risk: Job search remains unresolved (ongoing stress)
Mitigation: Career reset decision by week 4 (stay/pivot/pause)

Risk: Sleep schedule disrupted by unexpected events
Mitigation: Therapy to process, quick re-stabilization, extend timeline if needed

Risk: Family support unavailable (partner busy)
Mitigation: Solo coping strategies (exercise, therapy), adjust expectations

Risk: Therapy appointments missed
Mitigation: Automatic rescheduling, calendar alerts, highest priority

---

YOUR COMMITMENT:
This is achievable if you do the work. The orchestration is designed so each
action supports others. Financial control → mental clarity → better sleep → more
productivity → family support → lower stress. It's a virtuous cycle.

Most likely outcome: 25-35% stress reduction by June 30, plus significant
improvements in sleep, exercise, and financial confidence.

Ready to start? First action: Budget review this week.
```

---

## Data Flow Architecture

```
ALL APPS → Data Aggregation
    ↓
Life Score Engine (composite score across domains)
    ↓
Cross-Domain Insight Engine (detect patterns + correlations)
    ↓
Priority Recommendation Engine (what to focus on now)
    ↓
Compound Progress Engine (track cascading improvements)
    ↓
Life Review Engine (narrative summary)
    ↓
Goal Orchestration Engine (coordinate multi-app goals)
    ↓
NexusHub Dashboard + Notifications + Reports
```

---

## Integration Map

| App | Data Feeds Into | Receives From |
|-----|-----------------|---------------|
| **SpendSense** | Life score (financial), insights (spending/mood), priorities | Financial goals, spending limits from goals |
| **HealthGuard** | Life score (health), insights (exercise/mood), priorities | Health goals, appointment scheduling from goals |
| **FamilyHub** | Life score (relationships), insights (family/stress), priorities | Relationship goals, time allocation from goals |
| **CareerPath** | Life score (career), insights (job search/mood), priorities | Career goals, skill prioritization from goals |
| **StressMap** | Life score (stress), insights (stress/behavior), priorities | Stress goals, intervention coordination from goals |
| **SkillForge** | Life score (learning), insights (learning/mood), priorities | Learning goals, pace adjustment from goals |
| **HomeBase** | Life score (home), insights (maintenance/stress), priorities | Home goals, maintenance scheduling from goals |
| **All 12 Apps** | Comprehensive data aggregation | Orchestrated actions from multi-app goals |

---

## User Coaching Examples

### Scenario 1: Goal Orchestration
```
User sets: "Get promoted by year-end"

NexusHub orchestrates:
- CareerPath: Skill gap analysis, skill development plan
- SkillForge: Priority learning (top 3 skills)
- HealthGuard: Energy/health support (career goal needs energy)
- FamilyHub: Manage time expectations (career push will be intense)
- SpendSense: Financial stability (reduce worry)
- StressMap: Stress management (promotion stress is normal)

Single goal → coordinated multi-app actions"
```

### Scenario 2: Compound Progress Tracking
```
User makes: "Start exercising 3x/week"

NexusHub tracks cascading effects:
- Week 2: Sleep improves
- Week 3: Mood improves
- Week 4: Food spending drops (less stress eating)
- Week 5: Job application rate increases
- Week 6: Interview rate increases
- Week 8: Job offer received

One change → cascades across 4 domains"
```

---

## MVP Feature Set (Phased)

### Phase 1: Life Dashboard (Weeks 1-2)
- Aggregate data from 3-4 apps (SpendSense, HealthGuard, FamilyHub, CareerPath)
- Display life score dashboard (7-point radar)
- Show domain trends

### Phase 2: Cross-Domain Insights (Weeks 3-4)
- Detect 2-3 major correlations
- Surface top insights (spending ↔ therapy, exercise ↔ job search)
- Basic narrative

### Phase 3: Priority Recommendation (Weeks 5-6)
- Top 5 priorities for this week/month
- Urgency-importance ranking
- Effort estimates

### Phase 4: Advanced Intelligence (Weeks 7-8)
- Compound progress tracking
- Life reviews (weekly narrative)
- Goal orchestration across apps

---

## Success Metrics

1. **Adoption**: 70%+ of users view NexusHub dashboard weekly
2. **Insight Quality**: 75%+ of suggested insights resonate with users
3. **Priority Accuracy**: 80%+ of recommended priorities are actually important
4. **Goal Achievement**: 65%+ of orchestrated goals are achieved
5. **Compound Effect**: 50%+ of users report unexpected improvements in non-target domains
6. **Engagement**: 40%+ of users read weekly life reviews
7. **Satisfaction**: 85%+ rate NexusHub as "reveals new perspectives"

---

## Technical Dependencies

- PostgreSQL (compound data aggregation, analytics)
- Redis (caching aggregated views for fast loading)
- FastAPI (webhook ingestion from all apps)
- Data visualization (radar chart, trend charts)
- Natural language generation (life reviews)
- Scheduled jobs (daily aggregation, insight detection, goal progress)

---

## Notes for Implementation

1. **Start with aggregation** — Get comfortable pulling data from all 12 apps
2. **Build life score carefully** — Domain weighting affects everything
3. **Test insight detection** — Not all correlations are meaningful
4. **Invest in narrative quality** — Weekly reviews must be genuinely useful, not robotic
5. **Make goal orchestration transparent** — User should understand why each action is recommended
6. **Involve users early** — This is personal; test with real users who know their life
7. **Privacy is paramount** — Aggregating everything requires explicit user consent for each connection
