> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: stressmap-dev
description: "StressMap — Stress & Duress Intelligence. Compound stress intelligence hub aggregating stress signals from EVERY app in the ecosystem (financial, health, family, career, home). 6 intelligence engines. MANDATORY TRIGGERS: Building stress detection features, creating wellness dashboards, designing mental health integrations, stress monitoring, burnout prevention, resilience tracking, ecosystem-wide wellbeing intelligence, stress aggregation across apps, or 'how should we detect stress', 'which apps signal stress', connecting to MindBridge for escalation."
---

## StressMap: Stress & Duress Intelligence

### Core Purpose
The compound stress intelligence hub. StressMap is not a standalone app—it's the ecosystem's nervous system for stress detection and intervention. It aggregates stress signals from EVERY app: financial stress (SpendSense overdrafts, payment anxiety), health stress (HealthGuard missed appointments, medication gaps), family stress (FamilyHub calendar chaos, unbalanced responsibilities), career stress (CareerPath job search duration, skill gaps), home stress (HomeBase deferred maintenance, utility spikes). StressMap detects stress patterns, models how stressors compound, recommends interventions, tracks resilience, and escalates to MindBridge when professional help is needed.

### Value Proposition
- **Early Warning System**: Detect stress escalation before crisis
- **Cross-Domain Insight**: See how financial stress triggers health neglect, which triggers more financial stress
- **Smart Intervention**: Match stressors to coping strategies
- **Empowering, Not Surveilling**: User controls what gets shared. Opt-in detection. Transparent data flow.

---

## 6 Intelligence Engines

### 1. Stress Signal Aggregator
**Purpose**: Normalize stress indicators from all connected apps into unified stress profile.

**Data Model**:
```python
class StressSignal(Base):
    __tablename__ = "stress_signals"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    signal_type: str  # 'financial', 'health', 'family', 'career', 'home', 'academic'
    source_app: str  # 'SpendSense', 'HealthGuard', 'FamilyHub', 'CareerPath', 'HomeBase', 'SkillForge'
    severity: float  # 0.0-1.0
    raw_value: dict  # Original signal from source app
    normalized_score: float  # 0.0-1.0, normalized across signal types
    timestamp: datetime
    context: str  # What triggered this signal

class StressProfile(Base):
    __tablename__ = "stress_profiles"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    overall_stress_level: float  # Weighted composite 0.0-1.0
    stress_by_domain: dict  # {'financial': 0.7, 'health': 0.3, ...}
    active_signal_count: int
    trends: dict  # 7-day, 30-day, 90-day trends
    last_updated: datetime
```

**Implementation**:
- **Signal Normalization**: Convert diverse signals to 0.0-1.0 scale
  - SpendSense: overdraft frequency → severity
  - HealthGuard: missed appointments/medication gaps → severity
  - FamilyHub: calendar overload percentage → severity
  - CareerPath: job search duration, skill gap depth → severity
  - HomeBase: maintenance age, utility spike percentage → severity
- **Aggregation Pipeline**: Collect signals from connected apps via webhook/scheduler
- **Recency Weighting**: Recent signals weighted more heavily
- **Domain Composition**: Track stress by domain + overall composite

**API Endpoints**:
```
POST /api/stress/signals/ingest
  - Receive signal from source app (webhook-based)

GET /api/stress/profile
  - Return current stress profile + domain breakdown

GET /api/stress/signals?domain=financial&hours=24
  - Historical signal stream with filtering
```

---

### 2. Stressor Identification Engine
**Purpose**: Categorize and rank active stressors. Which are acute vs chronic? What's actually causing the stress?

**Data Model**:
```python
class Stressor(Base):
    __tablename__ = "stressors"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    name: str  # "Credit card debt", "Missed health appointments", "Family calendar chaos"
    category: str  # Primary domain
    sub_category: str  # Specificity
    severity: float  # 0.0-1.0, current severity
    acuity: str  # 'acute' (days), 'subacute' (weeks), 'chronic' (months)
    onset_date: datetime
    resolved_date: Optional[datetime]
    contributing_signals: list[str]  # Signal IDs that created this stressor
    intervention_history: list[dict]  # [{intervention_id, date, effectiveness}]

class StressorRanking(Base):
    __tablename__ = "stressor_rankings"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    ranked_stressors: list[dict]  # [{stressor_id, rank, severity, acuity, impact_score}]
    ranking_algorithm: str  # Version of ranking algorithm
    timestamp: datetime
```

**Implementation**:
- **Signal → Stressor Mapping**: Cluster signals into coherent stressors
  - Multiple overdraft signals → "Credit card debt" stressor
  - Missed appointments + medication gaps → "Health neglect" stressor
  - Calendar overload + unbalanced tasks → "Family stress" stressor
- **Acuity Classification**: Determine if acute/subacute/chronic based on duration + intensity
- **Ranking Algorithm**:
  - Severity (current intensity)
  - Acuity (recent signals weighted more)
  - Scope (how many life domains affected)
  - Trajectory (getting worse or better?)
- **Causality Detection**: Identify if one stressor is causing another

**User Coaching Example**:
```
"Your top stressor right now is Credit Card Debt (Severe, Acute).
This is showing up as:
- 3 overdraft events in the last 7 days
- Late payment alert yesterday
- $2,400 credit utilization (78% of limit)

This acuity suggests you need immediate action. Your next top stressor is
Health Neglect (Moderate, Chronic) which might be compounded by financial anxiety."
```

---

### 3. Impact Modeling Engine
**Purpose**: Model how stressors compound. Show the vicious cycles and intervention points.

**Data Model**:
```python
class StressorRelationship(Base):
    __tablename__ = "stressor_relationships"
    id: str = Column(String, primary_key=True)
    source_stressor_id: str  # Which stressor causes/worsens another
    target_stressor_id: str
    relationship_type: str  # 'causes', 'worsens', 'feeds_into', 'blocks_recovery'
    confidence: float  # 0.0-1.0, based on data correlation
    mechanism: str  # Narrative explanation of the relationship
    user_id: str

class CompoundingCycle(Base):
    __tablename__ = "compounding_cycles"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    cycle_name: str  # "Financial Stress → Health Neglect → More Financial Stress"
    stressor_ids: list[str]  # In sequence order
    cycle_strength: float  # 0.0-1.0, how strongly correlated
    intervention_points: list[dict]  # [{stressor_id, intervention_type, expected_impact}]
    detected_date: datetime
```

**Implementation**:
- **Correlation Analysis**: Track how signals in one domain correlate with signals in others
  - Financial stress → health appointment cancellations (data-driven)
  - Career stress → family calendar chaos (data-driven)
- **Causal Modeling**: Use temporal data to infer causality
  - If financial stress precedes health neglect 80% of the time → likely causes
- **Cycle Detection**: Identify feedback loops
  - Financial stress → health neglect → worse health → more medical debt → more financial stress
- **Intervention Point Analysis**: Where to break the cycle for maximum impact?
  - Breaking financial stress might have highest ROI (breaks entire cycle)

**User Coaching Example**:
```
"We detected a Stress Compounding Cycle:
Financial Anxiety → Sleep Disruption → Missed Workouts → Lower Mood → More Spending → Worse Finances

This is a 5-step cycle. Here are the intervention points ranked by impact:
1. HIGHEST IMPACT: Stabilize finances with SpendSense (breaks cycle at root)
2. HIGH IMPACT: Resume 3x/week workouts (breaks cycle at mood/spending)
3. MODERATE IMPACT: Sleep routine (helps mood, indirectly helps finances)

We recommend starting with SpendSense budget review, then add 1 workout this week."
```

---

### 4. Coping Resource Engine
**Purpose**: Match stressors to coping strategies. If financial stress detected, surface budgeting tools. If health stress, surface appointment scheduling. If overwhelm, surface MindBridge.

**Data Model**:
```python
class CopingStrategy(Base):
    __tablename__ = "coping_strategies"
    id: str = Column(String, primary_key=True)
    name: str  # "Emergency Budget Review", "Schedule Health Appointment", "Therapy Session"
    stressor_categories: list[str]  # Which stressor types it addresses
    app_integration: str  # 'SpendSense', 'HealthGuard', 'MindBridge', etc.
    effectiveness_estimate: float  # Based on user's historical data
    effort_level: str  # 'minimal', 'moderate', 'substantial'
    time_to_relief: str  # "immediate", "hours", "days"
    evidence_base: str  # Why this helps

class CopingRecommendation(Base):
    __tablename__ = "coping_recommendations"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    stressor_id: str
    recommended_strategies: list[dict]  # [{strategy_id, rank, reasoning}]
    personalization: dict  # Based on user's preferences, past effectiveness
    timestamp: datetime
```

**Implementation**:
- **Strategy Library**: Curated set of evidence-based coping strategies
  - Financial: emergency budget, debt consolidation consultation, expense freeze, SpendSense audit
  - Health: schedule appointment, medication reminder setup, workout scheduling
  - Family: calendar balancing, delegation, FamilyHub role realignment
  - Career: skill gap analysis, job search pause/reset, CareerPath review
  - Home: maintenance scheduling, utility audit, HomeBase prioritization
  - Mental Health: MindBridge session, peer support, journaling, meditation
- **Personalized Ranking**: Order by effectiveness for THIS user
  - Did this user respond well to financial interventions before?
  - Does this user prefer quick wins or deep work?
- **Integration Deeplinks**: One-click access to intervention
  - "Start Emergency Budget Review" → Opens SpendSense
  - "Schedule Appointment" → Opens HealthGuard
  - "Book Therapy Session" → Opens MindBridge

**User Coaching Example**:
```
"For your Current Stressor: Credit Card Debt (Acute, Severe)

RECOMMENDED COPING STRATEGIES:
1. Emergency Budget Review (via SpendSense)
   - Effort: 15 minutes
   - Expected relief: Immediate sense of control
   - Why: You've successfully used this before; it's low effort, high clarity

2. Expense Freeze (7-day challenge)
   - Effort: Daily awareness
   - Expected relief: 3-5 days (quick wins)
   - Why: Quick visible progress reduces anxiety

3. Debt Consolidation Consultation
   - Effort: Moderate research + 1 call
   - Expected relief: Strategic confidence
   - Why: Might reduce total interest, creates long-term plan

Start with #1 today (15 min), then do #2 this week. Schedule #3 for next week."
```

---

### 5. Resilience Tracking Engine
**Purpose**: Track recovery patterns, coping effectiveness, stress trends over time. What helps THIS user? What doesn't?

**Data Model**:
```python
class ResilienceMetric(Base):
    __tablename__ = "resilience_metrics"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    metric_type: str  # 'recovery_speed', 'coping_effectiveness', 'stress_baseline', 'pattern_recognition'
    value: float  # 0.0-1.0
    time_period: str  # '7d', '30d', '90d'
    context: dict  # Supporting data for this metric
    timestamp: datetime

class CopingEffectiveness(Base):
    __tablename__ = "coping_effectiveness"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    strategy_id: str
    application_date: datetime
    stressor_severity_before: float
    stressor_severity_after: float
    severity_reduction: float  # (before - after) / before
    time_to_relief: str  # How long until user reported relief?
    user_satisfaction: float  # 1-5 self-report

class StressTrend(Base):
    __tablename__ = "stress_trends"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    period: str  # '7d', '30d', '90d', '1y'
    overall_trend: str  # 'improving', 'stable', 'worsening', 'volatile'
    trend_data: dict  # Time series of stress levels
    key_events: list[dict]  # Major stressors, interventions, improvements
```

**Implementation**:
- **Effectiveness Scoring**: Track which strategies actually work for THIS user
  - Did emergency budget review reduce credit card stress? (Quantify impact)
  - Did therapy sessions improve overall stress levels? (Compare 30 days before/after)
- **Recovery Velocity**: How fast does user bounce back from stress?
  - Average time from acute stress to "back to baseline"
  - Improving or declining over time?
- **Optimal Conditions**: When is user most resilient? (patterns)
  - After workouts? After social connection? After wins?
- **Coping Skill Development**: Which strategies is user getting better at?
  - First time using emergency budget review, took 45 min, reduced stress 20%
  - Fifth time, took 20 min, reduced stress 60% (more effective, faster)

**User Coaching Example**:
```
RESILIENCE DASHBOARD (Last 90 Days):

Overall Stress Trend: IMPROVING (↓ 23% from 90 days ago)
Current Baseline: 0.42 (down from 0.55)

YOUR MOST EFFECTIVE COPING STRATEGIES:
1. Emergency Budget Review: 68% avg effectiveness, 15 min avg time
2. 30-min Workout: 45% effectiveness, immediate relief
3. Therapy Session (MindBridge): 72% effectiveness, 24-48 hr delayed relief

YOUR PATTERNS:
- Stress peaks Tuesday-Thursday
- Stress drops after workouts (2x more effective on exercise days)
- Recovery speed: 2-3 days avg (improved from 4-5 days, 90 days ago)

NEXT LEVEL: You're developing mastery of budget reviews. Try pairing with workout
for compound effect. You haven't used meditation yet—might complement therapy."
```

---

### 6. Early Warning Engine
**Purpose**: Detect stress escalation BEFORE crisis. Pattern recognition that says "multiple things are trending wrong simultaneously."

**Data Model**:
```python
class WarningPattern(Base):
    __tablename__ = "warning_patterns"
    id: str = Column(String, primary_key=True)
    pattern_name: str  # "Multi-Domain Deterioration", "Cascade Failure", "Burnout Trajectory"
    triggering_conditions: list[dict]  # Conditions that trigger alert
    severity_threshold: float  # Warn if this serious
    confidence: float  # 0.0-1.0, how predictive

class EarlyWarning(Base):
    __tablename__ = "early_warnings"
    id: str = Column(String, primary_key=True)
    user_id: str = Column(String, ForeignKey("users.id"))
    warning_type: str  # Specific warning pattern triggered
    severity: float  # 0.0-1.0
    detected_at: datetime
    predicted_crisis_timeframe: str  # "1-2 days", "1 week", "2-3 weeks"
    contributing_factors: list[str]  # Which stressors/signals triggered this
    recommended_actions: list[dict]  # Escalation path
    escalation_recommended: bool  # Should user contact MindBridge?
```

**Implementation**:
- **Multi-Domain Monitoring**: Flag when 3+ domains simultaneously worsen
  - Financial stress ↑ + health stress ↑ + family stress ↑ = red flag
- **Velocity Detection**: Rate of change matters more than absolute level
  - Slow gradual increase: manageable
  - Rapid escalation: warning sign
- **Cascade Pattern**: Detect when one domain's collapse triggers others
  - Job loss → financial stress → health neglect → relationship stress → burnout
- **Predictive Modeling**: Use historical data to predict crisis timeline
  - "Based on your patterns, if this continues 5 more days, risk of crisis/breakdown"
- **Escalation Protocol**: When to involve MindBridge
  - User's resilience dropping + multiple domains worsening + warning flags
  - Recommend professional support BEFORE crisis

**User Coaching Example**:
```
⚠️ EARLY WARNING: Multi-Domain Deterioration Detected

Severity: HIGH | Predicted Timeline: 1-2 weeks

WHAT'S HAPPENING:
- Financial Stress: ↑↑ (3 overdrafts, late payment)
- Health Stress: ↑ (missed 2 appointments, skipped meds)
- Family Stress: ↑ (calendar chaos, 2 conflicts with partner)
- Career Stress: ↑ (job search plateau for 6 weeks)
- Sleep/Wellness: ↓↓ (avg 4.5 hrs/night, down from 7)

RISK: This is a cascade pattern. Financial stress is spreading to health and relationships.
Your resilience indicators show fatigue (recovery speed ↓, coping effectiveness ↓).

IMMEDIATE ACTIONS:
1. Today: Emergency Budget Review (SpendSense) - stabilize finances
2. This Week: Resume workouts (your #1 stress reliever)
3. This Week: Schedule MindBridge therapy session (professional support)

Your stress levels are still manageable with intervention.
Without action, predicted crisis risk: 65% in 7-10 days.

Ready to start? [Budget Review] [Schedule Therapy] [View Full Plan]
```

---

## Data Flow Architecture

```
ALL APPS → StressMap Ingestion Webhooks
    ↓
Signal Aggregator (normalize to 0.0-1.0)
    ↓
Stressor Identification (cluster → ranked stressors)
    ↓
Impact Modeling (detect compounding cycles)
    ↓
Coping Resource Engine (match to strategies)
    ↓
Resilience Tracking (measure effectiveness)
    ↓
Early Warning Engine (detect escalation)
    ↓
API → User Dashboard / Notifications / MindBridge Escalation
```

### Webhook Schema (Receiving Signals from Apps)

```python
POST /api/stress/ingest

{
  "source_app": "SpendSense",  # Required: which app sending signal
  "signal_type": "financial",  # Required: domain
  "severity_raw": 0.8,          # Required: 0.0-1.0
  "context": "3 overdrafts in 7 days",
  "data": {
    "overdraft_count": 3,
    "total_overdraft_amount": 450,
    "days_span": 7
  },
  "timestamp": "2026-03-28T14:30:00Z"
}
```

---

## Integration Map

| App | Signals Provided | Integrations Received |
|-----|-------------------|----------------------|
| **SpendSense** | Overdrafts, late payments, spending anxiety, debt acceleration | Stress-aware budget recommendations |
| **HealthGuard** | Missed appointments, medication gaps, health metric declines | Stress-aware health scheduling |
| **FamilyHub** | Calendar overload, unbalanced tasks, conflict frequency | Stress-aware role/responsibility redistribution |
| **CareerPath** | Job search duration, skill gap depth, application plateau | Stress-aware skill prioritization |
| **HomeBase** | Deferred maintenance, utility spikes, living conditions | Stress-aware maintenance scheduling |
| **SkillForge** | Learning abandonment, skill acquisition plateaus | Stress-aware learning pace adjustment |
| **MindBridge** | Therapy effectiveness, session frequency needs | Primary escalation partner; receives recommendations |
| **NexusHub** | Feeds overall stress trend data | Receives life score impact of stress |

---

## User Coaching Examples

### Scenario 1: Financial Stress Detecting Health Impact
```
SpendSense detects: 3 overdrafts, credit card 85% utilized
HealthGuard signals: 2 missed appointments, skipped medication
StressMap detects: Financial stress → Health stress correlation

Coaching: "Your stress is spreading. Credit card anxiety is affecting your health habits.
Quick win: Review your budget in SpendSense (15 min). Schedule your health appointment
for Friday. These two actions will reduce stress compounding."
```

### Scenario 2: Early Career Crisis Detection
```
CareerPath: 8 weeks job searching, 15 rejections, skill gap in primary domain
SpendSense: Beginning to see spending increase (stress shopping)
FamilyHub: Partner noting increased irritability, calendar chaos
SkillForge: 2 learning sessions started, neither completed

StressMap early warning: "Your career stress is escalating. We see 4 domains affected.
Recommendation: Career reset (CareerPath deep review) + mental health support (MindBridge).
One therapy session this week might clarify your next move."
```

### Scenario 3: Recognition of Positive Progress
```
30 days ago: Overall stress 0.72 (severe)
Today: Overall stress 0.48 (moderate)

Trend: ↓ 33% improvement

Contributing factors:
- Started weekly therapy (MindBridge): ↓ 15% stress
- Emergency budget review + expense tracking: ↓ 12% stress
- Resumed 3x/week workouts: ↓ 8% stress
- Medication consistency (HealthGuard reminder): ↓ 3% stress

Coaching: "You've made real progress. Your strategy is working. Stick with:
1. Weekly therapy (most impactful)
2. 3x workouts (keeps stress from escalating)
3. Continued budget awareness

Your stress is still moderate but trending right. Keep momentum."
```

---

## MVP Feature Set (Phased)

### Phase 1: Foundation (Weeks 1-2)
- Stress Signal ingestion from SpendSense + HealthGuard
- Basic aggregation + dashboard showing current stress level
- Stressor identification (clustering signals into coherent stressors)
- Top 5 ranked stressors display

### Phase 2: Intelligence (Weeks 3-4)
- Impact modeling (detect 1-2 domain connections)
- Coping resource matching (basic strategy recommendations)
- Resilience tracking (track strategy effectiveness)
- Integration with MindBridge (escalation pathway)

### Phase 3: Prediction (Weeks 5-6)
- Early warning patterns (detect 2-3 key escalation patterns)
- Multi-domain monitoring dashboard
- Predictive crisis timeline
- Trend analysis (7d, 30d, 90d views)

### Phase 4: Ecosystem Expansion (Weeks 7-8)
- Full integration with all 6 apps (FamilyHub, CareerPath, HomeBase, SkillForge)
- Advanced cascade pattern detection
- Personalized resilience coaching
- Automated intervention sequencing

---

## Ethical Guidelines

**CRITICAL: Stress detection must be opt-in, transparent, and empowering.**

1. **User Control**
   - Every user explicitly opts into stress monitoring
   - Users control which apps can share stress signals
   - Users can view all stress data about themselves
   - Users can request deletion of stress history

2. **Transparency**
   - Clear explanation of what signals are collected and why
   - User sees the stress algorithm's reasoning ("You show financial stress because X, Y, Z")
   - Clear escalation criteria for MindBridge involvement
   - No hidden scoring or undisclosed analysis

3. **Non-Surveillance**
   - Never share stress data with employers, insurance, or third parties
   - Never use stress data for discrimination
   - Stress data never affects app functionality (e.g., SpendSense limits)
   - StressMap is tool FOR user, not tool ABOUT user for others

4. **Empowerment**
   - Every stress alert includes actionable next steps
   - Recommendations are suggestions, never mandates
   - User remains in control of decisions
   - Stress coaching teaches skills, not dependency

5. **Professional Escalation**
   - Clear criteria for MindBridge referral (severe multi-domain deterioration)
   - Escalation is recommendation, not automatic
   - Never diagnose mental health conditions
   - Always position as "professional support can help" not "you're broken"

6. **Data Privacy**
   - Stress data encrypted at rest and in transit
   - No mixing with financial/health data if user doesn't consent
   - Stress history retained only as long as useful (90-day rolling window default)
   - User can request complete privacy-preserving deletion

---

## API Overview

```python
# Ingest stress signal from source app
POST /api/stress/ingest
  Body: {source_app, signal_type, severity_raw, context, data}
  Returns: {signal_id, normalized_score, acknowledged}

# Get current stress profile
GET /api/stress/profile
  Returns: {overall_stress_level, stress_by_domain, active_stressors, recommendations}

# Get ranked stressors
GET /api/stress/stressors?sort=severity
  Returns: [{stressor_id, name, severity, acuity, contributing_signals}]

# Get coping recommendations for specific stressor
GET /api/stress/coping?stressor_id=<id>
  Returns: [{strategy_id, name, effectiveness_estimate, integration_app, deeplink}]

# Record coping strategy application
POST /api/stress/coping/<strategy_id>/apply
  Body: {stressor_id, timestamp, follow_up_severity}
  Returns: {tracked, effectiveness_score_will_update_after_24h}

# Get resilience metrics
GET /api/stress/resilience?period=30d
  Returns: {recovery_speed, coping_effectiveness_by_strategy, trends}

# Get trend analysis
GET /api/stress/trends?period=90d
  Returns: {overall_trend, domain_trends, key_events, resilience_development}

# Get early warnings
GET /api/stress/warnings
  Returns: [{warning_type, severity, predicted_crisis_timeline, recommended_actions}]

# Escalate to MindBridge
POST /api/stress/escalate
  Body: {reason, severity, context_for_therapist}
  Returns: {escalation_id, mindbridge_booking_link}
```

---

## Success Metrics

1. **Adoption**: 60%+ of connected users opt into stress monitoring within 30 days
2. **Accuracy**: 70%+ agreement between detected stressors and user's own stress assessment
3. **Actionability**: 50%+ of users apply recommended coping strategies within 48 hours
4. **Effectiveness**: Avg 40%+ stress reduction for users who implement recommendations
5. **Early Warning**: 80%+ of users report feeling "warned before crisis" rather than "caught in crisis"
6. **Professional Escalation**: MindBridge receives 15-20% of StressMap users for therapy support
7. **Trust**: 80%+ user satisfaction with transparency and privacy practices

---

## Technical Dependencies

- PostgreSQL (stress signal storage, trend analysis)
- Redis (real-time stress level caching, alert queues)
- FastAPI (webhook ingestion, API endpoints)
- Scheduled jobs (daily trend analysis, early warning pattern evaluation)
- Webhook integration framework (receiving signals from all apps)
- Data visualization (stress dashboard + trends)

---

## Notes for Implementation

1. **Start with signal ingestion first** — Get comfortable receiving diverse signals from different apps
2. **Build human-readable stressor names** — User needs to understand what "stress cluster #7" actually means
3. **Invest in resilience tracking early** — The more data you have on what works for THIS user, the better recommendations
4. **Involve MindBridge early** — Get therapist feedback on escalation criteria and coaching language
5. **Test early warning patterns with real data** — Patterns that look good in theory may not match real user experience
6. **User research on anxiety** — Some users will worry that stress detection is surveillance; address proactively with transparency
