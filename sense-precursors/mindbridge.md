> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: mindbridge-dev
description: MindBridge development — AI-assisted mental health platform augmenting therapist care with between-session support, mood tracking, crisis detection, and integrated wellness intelligence.
---

# MindBridge Development Skill

## Overview

MindBridge is an AI-assisted mental health platform that augments (not replaces) therapist care. It serves as a contextual between-session support system that helps contracted psychologists extend care, process session notes for patterns, and provide evidence-based guidance within the therapist's treatment framework.

**Core Philosophy**: The AI is a therapist's extension tool — it never diagnoses, never provides therapy, never overrides professional judgment. It amplifies therapist effectiveness and provides immediate support when the therapist isn't available.

---

## Six Intelligence Engines

### 1. Session Analysis Engine
**Purpose**: Transform therapist notes into structured insights without interpretation bias.

**Capabilities**:
- Parse unstructured session notes (voice, handwritten, typed) into structured data
- Extract session metadata: duration, topics discussed, homework assigned, client affect/presentation
- Identify recurring themes across sessions: patterns in triggers, coping mechanisms, relationship dynamics
- Detect progress markers: small wins, skill mastery, emotional regulation improvements
- Flag risk indicators: increased isolation, substance use mentions, self-harm ideation escalation, suicidal language
- Generate session summaries at therapist-configured detail levels (brief clinical notes vs comprehensive analysis)

**Data Model**:
```
SessionAnalysis:
  - session_id: UUID
  - therapist_id: UUID (licensed provider)
  - client_id: UUID
  - session_date: datetime
  - duration_minutes: integer
  - notes_raw: text (therapist input)
  - extracted_topics: List[str] (depression, anxiety, relationship, work, etc)
  - themes_detected: List[Theme]
    - theme: str
    - frequency_across_sessions: integer
    - first_appearance_date: date
    - last_appearance_date: date
    - sentiment_trajectory: List[float] (how sentiment about this theme evolved)
  - progress_markers: List[ProgressMarker]
    - marker: str
    - date_identified: date
    - category: str (skill_mastery | insight_gained | behavior_changed | emotion_regulated)
  - risk_indicators: List[RiskIndicator]
    - indicator: str
    - severity: enum(low | medium | high | critical)
    - date_mentioned: date
    - requires_immediate_attention: bool
  - homework_assigned: List[Homework]
    - assignment: str
    - due_date: date
    - assigned_framework: str (CBT | DBT | ACT | psychoeducation)
  - therapist_notes: str (therapist's private clinical notes)
  - created_at: datetime
  - updated_at: datetime
```

**Integration Points**:
- Input: Therapist voice recordings → TranscribeIQ (with speaker identification)
- Output: Theme data → Between-Session Support Engine; Risk indicators → Crisis Detection Engine
- SkillForge: Homework assignments become learning paths with progress tracking

---

### 2. Between-Session Support Engine
**Purpose**: Provide evidence-based support between appointments using therapist-approved frameworks.

**Capabilities**:
- Offer structured check-ins: "How are you feeling today? (scale 1-10) What's one thing that happened since our last session?"
- Deliver homework reminders with optional guided walkthroughs
- Provide CBT/DBT/ACT exercises matched to client's diagnosed condition and treatment plan
- Suggest grounding techniques when client indicates distress
- Offer journal prompts aligned with session topics
- Detect when client needs to escalate to therapist (vs routine support)
- Never diagnose, never interpret emotional states, always defer clinical judgment to therapist

**Data Model**:
```
BetweenSessionSupport:
  - client_id: UUID
  - therapist_id: UUID
  - created_interaction_id: UUID
  - interaction_type: enum(check_in | homework_reminder | exercise_guided | grounding_technique | journal_prompt)
  - framework_used: enum(CBT | DBT | ACT | psychoeducation | mindfulness)
  - content_offered: str
  - client_response: str (optional, captured if client engages)
  - client_completed_exercise: bool (if applicable)
  - distress_detected: bool
  - escalation_recommended: bool
  - escalation_reason: str (if recommended)
  - therapist_was_notified: bool
  - notification_sent_at: datetime (if notified)
  - created_at: datetime

InteractionTemplate:
  - template_id: UUID
  - therapist_id: UUID (who created/customized)
  - framework: str (CBT | DBT | etc)
  - exercise_name: str
  - instructions: str
  - expected_duration_minutes: integer
  - difficulty_level: enum(beginner | intermediate | advanced)
  - condition_categories: List[str] (anxiety | depression | PTSD | OCD | etc)
  - customization_by_therapist: str (therapist's modifications to standard exercise)
  - created_at: datetime
```

**Integration Points**:
- SpendSense: When financial stress detected → suggest financial-related coping strategies
- FamilyHub: Relationship tension signals → relationship-focused exercises
- HealthGuard: Medication adherence → gentle reminders
- Therapist approval required before any new exercise type is offered

---

### 3. Mood & Wellness Tracker
**Purpose**: Build longitudinal mood and wellness patterns, correlate with external stressors.

**Capabilities**:
- Daily check-ins: mood (1-10), sleep quality, exercise, substance use, social connection
- Trend analysis: 7-day, 30-day, 90-day patterns
- Correlation detection: mood changes correlated with spending patterns (SpendSense), family conflicts (FamilyHub), sleep disruption
- Weekly wellness summaries for therapist review
- Prediction of potential mood dips based on historical patterns
- Client-controlled data sharing with therapist

**Data Model**:
```
MoodCheckIn:
  - checkin_id: UUID
  - client_id: UUID
  - timestamp: datetime
  - mood_score: integer (1-10)
  - mood_descriptor: str (optional, free text: "anxious", "hopeful", "sad", etc)
  - sleep_quality: integer (1-10)
  - sleep_hours: float
  - exercise_minutes: integer
  - substance_use: List[Substance]
    - substance: str (alcohol | caffeine | cannabis | nicotine | prescribed_med)
    - amount: str
    - time_of_day: str
  - social_connection_score: integer (1-10, how connected did you feel today?)
  - stress_sources: List[str] (optional, free text)
  - notes: str (optional)
  - created_at: datetime

WellnessPattern:
  - pattern_id: UUID
  - client_id: UUID
  - therapist_id: UUID (can view)
  - time_period: enum(weekly | monthly | quarterly)
  - average_mood: float
  - mood_std_dev: float (volatility)
  - lowest_day_of_week: str (Monday, Tuesday, etc)
  - highest_day_of_week: str
  - sleep_trend: str (improving | stable | declining)
  - exercise_trend: str
  - correlation_with_spends: List[Correlation]
    - spend_category: str
    - correlation_coefficient: float
    - example: "High spending on self-care correlates with improved mood (+0.42)"
  - correlation_with_family_events: List[str] (detected from FamilyHub if authorized)
  - detected_at: datetime

WellnessAlert:
  - alert_id: UUID
  - client_id: UUID
  - therapist_id: UUID
  - alert_type: enum(mood_declining | sleep_disruption | isolation_pattern | substance_increase)
  - severity: enum(info | warning | concern)
  - message: str
  - triggered_by: str (what data pattern triggered this)
  - therapist_can_act: bool (true if alert warrants therapist action)
  - client_notified: bool
  - therapist_notified: bool
  - created_at: datetime
```

**Integration Points**:
- SpendSense: Mood correlated with spending categories
- FamilyHub: Events (conflicts, celebrations) correlated with mood
- HealthGuard: Sleep patterns, medication adherence
- SkillForge: Exercise tracking (if wellness exercises assigned)

---

### 4. Crisis Detection Engine
**Purpose**: Recognize escalating distress signals across the ecosystem and trigger appropriate responses.

**Capabilities**:
- Monitor for explicit risk language: suicidal ideation, self-harm planning, homicidal thoughts
- Detect behavioral distress patterns: spending escalation (impulsivity), social withdrawal (no check-ins), sleep disappearance
- Assess severity: ideation with no plan vs ideation with specific plan vs active attempt
- Trigger response protocols: gentle check-in, therapist notification, crisis resources, 988 Suicide & Crisis Lifeline
- Never delay escalation for "confidence" in prediction — err toward caution
- Maintain audit trail of all crisis detections and responses

**Data Model**:
```
CrisisIndicator:
  - indicator_id: UUID
  - client_id: UUID
  - therapist_id: UUID
  - detection_time: datetime
  - indicator_type: enum(explicit_language | behavioral_pattern | ecosystem_signal | clinical_deterioration)
  - source: str (mood_checkin | between_session_interaction | spending_pattern | social_withdrawal | therapist_concern)
  - detected_content: str (verbatim quote if applicable, HIPAA-aware)
  - severity_assessment: enum(low | moderate | high | critical)
  - risk_factors_present: List[str]
    - "Recent breakup from FamilyHub"
    - "Sudden financial crisis from SpendSense"
    - "Stopped attending SkillForge activities"
    - "Sleep disruption detected in mood tracker"
    - "Recent hospitalization in HealthGuard"
  - protective_factors_present: List[str]
    - "Strong family support"
    - "Engaged in therapy"
    - "Recently completed skills workshop"
  - ai_confidence_score: float (0-1, how certain is this a true crisis signal?)
  - requires_immediate_intervention: bool
  - created_at: datetime

CrisisResponse:
  - response_id: UUID
  - crisis_indicator_id: UUID (foreign key)
  - response_type: enum(client_checkup | therapist_notification | crisis_resources | emergency_contact | safety_plan_activation)
  - action_taken: str
  - timestamp: datetime
  - therapist_response_status: enum(acknowledged | acted_on | overridden) (if therapist_notification)
  - therapist_override_reason: str (if overridden)
  - client_acknowledged: bool
  - client_response: str (if applicable)
  - escalated_to_emergency: bool
  - emergency_contact_made: bool
  - created_at: datetime

SafetyPlan:
  - plan_id: UUID
  - client_id: UUID
  - therapist_id: UUID
  - warning_signs: List[str] (what signals that crisis is coming)
  - internal_coping_strategies: List[str] (techniques client can use alone)
  - people_to_contact: List[Contact]
    - name: str
    - relationship: str
    - phone: str (encrypted)
  - professional_contacts: List[Contact]
    - therapist_phone: str (encrypted)
    - crisis_line: str
    - psychiatrist: str (if applicable)
  - access_to_means: List[str] (safety planning: what needs to be made less accessible)
  - created_at: datetime
  - last_reviewed_with_therapist: date
```

**Crisis Response Protocols**:
1. **Explicit Suicidal/Self-Harm Language**: Immediate therapist notification + crisis resources + potential emergency contact
2. **Behavioral Red Flags** (withdrawal, spending spirals): Gentle AI check-in offering support, document pattern, flag for therapist review
3. **Escalating Pattern** (mood decline over days): Increased check-in frequency, therapist alert, safety plan review
4. **Critical Assessment**: Never assume AI judgment is superior — always escalate to human (therapist or crisis line)

**Integration Points**:
- SpendSense: Spending anomalies (sudden large purchases, rapid account depletion)
- FamilyHub: Social withdrawal signals, relationship trauma events
- HealthGuard: Medication changes, missed appointments
- SkillForge: Disengagement from wellness activities
- All: Cross-app behavior monitoring (with client consent)

---

### 5. Treatment Plan Engine
**Purpose**: Help therapists build, track, and adapt treatment plans with clear progress visibility.

**Capabilities**:
- Collaboratively build treatment plans: goals, interventions, timelines
- Track homework assignments and completion rates
- Measure progress on treatment goals with quantifiable metrics
- Adapt treatment plan based on progress data (what's working, what isn't)
- Generate session agendas based on pending goals and homework
- Provide therapist with pre-session client data (mood trends, homework completion)

**Data Model**:
```
TreatmentPlan:
  - plan_id: UUID
  - client_id: UUID
  - therapist_id: UUID
  - created_date: date
  - target_duration_weeks: integer
  - primary_presenting_problem: str (anxiety, depression, trauma, etc)
  - treatment_modality: enum(CBT | DBT | ACT | psychodynamic | integrative)
  - overall_goal: str (client's primary goal in therapy)
  - treatment_goals: List[Goal]
    - goal_id: UUID
    - goal_statement: str
    - target_completion_date: date
    - progress_metric: str (how will we measure success?)
    - baseline_measurement: str (starting point)
    - current_measurement: str (updated with each session)
    - status: enum(not_started | in_progress | achieved | modified | discontinued)
  - interventions: List[Intervention]
    - intervention_id: UUID
    - intervention_name: str (Thought Record | Behavioral Activation | Imaginal Exposure, etc)
    - framework: str (CBT, DBT, etc)
    - frequency: str (every session, 2x/week homework, etc)
    - assigned_date: date
    - homework_components: List[Homework]
  - risk_factors_documented: List[str]
  - strengths_documented: List[str]
  - cultural_considerations: str
  - medication_status: str (if applicable, from HealthGuard)
  - created_at: datetime
  - updated_at: datetime
  - last_reviewed_with_client: date

HomeworkAssignment:
  - assignment_id: UUID
  - plan_id: UUID
  - assigned_in_session: integer (session number)
  - assignment_description: str
  - framework: str (CBT | DBT | etc)
  - due_date: date
  - assigned_at: datetime
  - completion_status: enum(not_started | in_progress | completed | partially_completed | not_completed)
  - client_report: str (how it went, what they learned)
  - therapist_review: str (therapist's feedback)
  - integration_with_skills: bool (is this also a SkillForge learning path?)
  - reviewed_at: datetime

ProgressReview:
  - review_id: UUID
  - plan_id: UUID
  - review_date: date
  - goals_on_track: List[Goal] (which goals are progressing)
  - goals_stalled: List[Goal] (which goals need intervention)
  - homework_completion_rate: float (percent of assigned homework completed)
  - client_engagement_assessment: str (therapist's notes on motivation, resistance, etc)
  - plan_modifications: List[Modification]
    - modification: str (what changed and why)
    - effective: bool (is the change helping?)
  - estimated_completion_date_updated: date
  - next_session_focus: str
```

**Integration Points**:
- SkillForge: Homework assignments as learning paths with progress tracking
- Session Analysis Engine: Progress markers inform goal tracking
- Between-Session Support: Treatment plan guides exercise selection
- HealthGuard: Medication changes documented in plan

---

### 6. Resource Matching Engine
**Purpose**: Identify and recommend resources (articles, exercises, groups, specialists) based on client needs and treatment plan.

**Capabilities**:
- Match clients to relevant evidence-based articles/psychoeducation
- Recommend skill-building exercises from SkillForge aligned with treatment goals
- Identify support groups (anxiety groups, depression support, grief groups, etc)
- Suggest specialized resources based on specific conditions (trauma specialists, addiction treatment, eating disorder resources, etc)
- Track resource engagement: what did client read, complete, find helpful?
- Therapist can curate resources to match client's learning style and needs

**Data Model**:
```
Resource:
  - resource_id: UUID
  - resource_type: enum(article | skill_exercise | support_group | specialist_referral | workbook | podcast | meditation_app)
  - title: str
  - description: str
  - evidence_base: str (what research supports this resource?)
  - applicable_conditions: List[str] (anxiety, depression, PTSD, etc)
  - applicable_modalities: List[str] (CBT, DBT, mindfulness, etc)
  - readiness_level: enum(psychoeducation | skill_building | advanced_work)
  - author_or_source: str
  - url: str (if applicable)
  - content_rating: float (average user/therapist rating)
  - accessibility_notes: str (is this appropriate for different learning styles/languages?)
  - created_at: datetime

ResourceMatch:
  - match_id: UUID
  - client_id: UUID
  - therapist_id: UUID (made the recommendation)
  - resource_id: UUID
  - match_reason: str (why this resource for this client right now)
  - assigned_date: date
  - assignment_due_date: date (optional)
  - client_notified: bool
  - client_engagement: enum(not_started | started | completed | abandoned)
  - client_feedback: str (optional, what did they think?)
  - client_found_helpful: bool (optional)
  - therapist_notes: str (follow-up notes on how this resource impacted client)
  - created_at: datetime

SpecialistReferral:
  - referral_id: UUID
  - client_id: UUID
  - therapist_id: UUID (who made referral)
  - specialist_type: str (psychiatrist | trauma specialist | addiction counselor | etc)
  - reason: str (why this specialist)
  - referred_at: datetime
  - contact_attempt_date: date (when client tried to reach out)
  - contact_successful: bool
  - specialist_started_treatment: bool
  - specialist_integration_notes: str (how this specialist coordinates with MindBridge therapy)
```

**Integration Points**:
- SkillForge: Skill exercises recommended and tracked
- FamilyHub: Family therapy resources if relationship is treatment focus
- HealthGuard: Psychiatrist coordination, medication management resources
- TranscribeIQ: Process therapy discussions to identify knowledge gaps → match resources

---

## Data Privacy & Ethical Guardrails

### HIPAA Awareness (Not HIPAA Compliance)
MindBridge handles mental health information (PHI under HIPAA). While this implementation doesn't achieve full HIPAA compliance, all systems should:
- Encrypt sensitive data at rest and in transit
- Maintain audit logs of who accessed what data and when
- Support data deletion upon client request
- Store data only where client consent permits
- Never share PHI with third parties without explicit authorization

### Clinical Safeguards
1. **AI Never Diagnoses**: The engine suggests themes and patterns, but never diagnoses conditions. Therapist retains all diagnostic authority.
2. **Therapist Oversight Required**: Every exercise offered, every escalation made, every recommendation given is logged and reversible by therapist.
3. **Client Consent**: Clients control what data is analyzed and how. They can opt out of mood tracking, ecosystem correlation, crisis detection.
4. **Transparent Limits**: AI clearly states when it reaches its limits (e.g., "I can't diagnose, but your therapist can help you explore this").
5. **Crisis Protocols Override**: If there's any doubt about safety, escalate to human (therapist or 988).

### Ethical Boundaries
- **No Emergency Response Authority**: AI can identify crisis signals and notify human responders, but never acts alone.
- **No Medication Advice**: No changes, recommendations, or assessment of medication effectiveness — HealthGuard integration only for tracking.
- **No Replacement of Professional Care**: AI is explicitly framed as a between-appointment tool, never as a substitute for therapy.
- **Power Dynamics**: AI's tone is always collaborative with therapist, never undermining their authority.
- **Cultural Sensitivity**: Exercise selection considers cultural background, values, and spiritual beliefs (if provided).

---

## Data Model Summary

**Primary Tables**:
- `sessions` — Session records and analysis
- `between_session_interactions` — Support interactions between appointments
- `mood_checkins` — Daily mood/wellness tracking
- `crisis_indicators` — Detected risk signals
- `treatment_plans` — Structured treatment goals and interventions
- `resources` — Library of articles, exercises, referrals
- `resource_matches` — Recommendations for specific clients
- `safety_plans` — Crisis safety planning documents

**Integration Tables**:
- `ecosystem_correlations` — Mood correlated with spending, family events, health
- `homework_tracking` — Assignment completion and therapist review
- `therapist_notifications` — Log of all alerts sent to therapist

---

## User Coaching Examples

### For Therapists
**Scenario**: Therapist reviews session analysis after complex PTSD session.
```
"I detected 3 recurring trauma triggers across your last 4 sessions:
  1. Crowded spaces (mentioned in sessions 15, 18, 22)
  2. Unexpected loud noises (sessions 16, 19, 22)
  3. Authority figures (sessions 13, 18, 20)

Your client has been using the grounding technique we discussed in 7/8
homework assignments. Would you like me to suggest complementary exercises
for exposure work when you're ready?

⚠️ Note: Client's mood score declined from 6.2 (week 1) to 4.8 (this week).
This might warrant discussing coping strategies at your next session."
```

**Scenario**: Therapist building treatment plan.
```
"I see your goal is 'Reduce anxiety in social situations.' Here are evidence-based
interventions for social anxiety:

• Cognitive Restructuring (CBT) — challenge catastrophic thoughts
• Behavioral Activation (CBT) — gradually increase social exposure
• Values-Based Action (ACT) — approach anxiety as normal, live according to values
• Mindfulness (multiple) — observe anxiety without judgment

Which modality matches your approach with this client? I'll create homework
assignments and track progress accordingly."
```

### For Clients
**Scenario**: Client checking in and feeling distressed.
```
"I noticed your mood today is lower than usual (you're at 3/10).
You mentioned feeling overwhelmed.

Would any of these help right now?
  □ A grounding technique to calm anxiety (5 min)
  □ Check-in with your therapist (I can send them a message)
  □ Journal prompt: 'What triggered this today?'
  □ Just talk about what happened

Remember: You're safe, and these feelings will pass. Your therapist
will see this check-in at your next appointment."
```

**Scenario**: Homework reminder with guided walkthrough.
```
"Your therapist asked you to do a Thought Record about your anxiety
before your next session. This is a skill that helps you see patterns
in anxious thoughts.

Today's situation for your Thought Record:
• Situation: You felt anxious at work
• Automatic Thought: ?
• Evidence for/against that thought: ?
• Alternative thought: ?

Want me to walk you through this together, or would you rather do it on your own?"
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Therapist login and patient roster management
2. Session note input (text, voice recording)
3. Session analysis: Theme detection, progress markers, risk flag extraction
4. Simple mood tracking: Daily 1-10 + descriptor
5. Between-session exercises: 3-5 therapist-approved CBT/mindfulness exercises
6. Crisis alert: Explicit language detection + therapist notification
7. Treatment plan builder: Simple goal + intervention structure

**Essential Integrations**:
- HealthGuard: View medication, appointment calendar
- SkillForge: Assign exercises as learning paths
- TranscribeIQ: Transcribe voice session notes

**Not MVP** (Phase 2):
- Ecosystem correlation (SpendSense, FamilyHub linking)
- Specialist matching/referral system
- Support group discovery
- Advanced crisis prediction (ML models)
- Family/couples modules

---

## Integration Architecture

### With SpendSense
- **Data Flow**: Client permits spending data access (opt-in)
- **Intelligence**: Detect financial stress patterns → offer coping strategies
- **Example**: "I notice your spending on stress-relief items (fast food, shopping) increased 40% this week. Would it help to talk about what's going on? Your therapist can help with this too."

### With FamilyHub
- **Data Flow**: Family events, relationship updates (opt-in)
- **Intelligence**: Correlate family conflicts with mood dips
- **Example**: "I see your mood dropped the day after the family call. Want to talk about what happened?"

### With SkillForge
- **Data Flow**: Therapist assigns homework → becomes SkillForge learning path
- **Intelligence**: Track completion, identify engagement patterns
- **Example**: Therapist assigns "10 min daily mindfulness." Client completes 8/10 days → therapist receives completion summary

### With HealthGuard
- **Data Flow**: Medication list, appointment calendar, vitals (if available)
- **Intelligence**: Correlate medication changes with mood shifts
- **Example**: "I notice you started a new medication 3 days ago. Let's check in on how you're adjusting."

### With TranscribeIQ
- **Data Flow**: Therapist voice-records session notes
- **Intelligence**: TranscribeIQ transcribes and timestamped, MindBridge analyzes for themes/patterns
- **Example**: Therapist records 45-min session, TranscribeIQ transcribes, MindBridge extracts themes and homework in real-time

---

## Implementation Patterns

### Therapist-Centric Design
Every feature is designed to amplify therapist effectiveness, not replace it. The therapist remains the decision-maker, and AI provides data and suggestions.

### Progressive Disclosure
Information is presented in layers:
1. **Therapist Dashboard**: What needs attention right now (crisis alerts, stalled goals, disengaged clients)
2. **Session Prep**: Pre-session data (mood trends, homework status, recent challenges)
3. **Analysis Depth**: Deep dive into session themes, patterns, correlations (if therapist wants to explore)

### Consent & Control
- Clients control what data feeds into analysis
- Therapists can disable specific engines (e.g., "I don't want ecosystem correlations")
- All AI outputs are suggestions, not directives — therapist always makes final call

### Audit & Transparency
- Every AI recommendation, alert, and analysis is logged with reasoning
- Therapist can see why the AI surfaced a particular insight
- Clear separation between AI observations and clinical judgment

---

## Error Handling & Limits

**AI Limitations to Communicate**:
- "I detected possible anxiety triggers, but I can't diagnose anxiety disorder. Your therapist can assess this."
- "Your mood has been declining, but I don't know the cause. Let's explore this together in your next session."
- "I'm not confident in this crisis signal (62% confidence). I'm escalating to your therapist to be safe."

**Failure Modes & Recovery**:
- Therapist note parsing fails → offer manual extraction with therapist confirmation
- Crisis detection false alarm → client can dismiss alert, pattern logged for AI improvement
- Ecosystem data inaccessible → gracefully degrade to single-app analysis
- Client disengages from tracking → therapist notified, can explore reasons

---

## Success Metrics

**For Therapists**:
- Time saved on session note processing: 20-30 min/week
- Themes identified via AI that client didn't explicitly mention: Engagement metric
- Homework completion tracking reducing admin burden
- Crisis alerts: Catch at-risk clients earlier

**For Clients**:
- Increased support between sessions (reduced time in crisis before help)
- Improved homework completion rates (guided walkthroughs increase engagement)
- Better understanding of their own patterns (coaching on mood/trigger correlations)
- Sense of therapist knowing them more deeply (continuous tracking between sessions)

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- Session analysis: LLM-powered extraction (Claude for semantic analysis)
- Mood tracking: Time-series queries for trend analysis
- Crisis detection: LLM for language understanding + rule-based for explicit keywords
- Theme detection: Embeddings for semantic similarity across sessions

**Frontend**: Next.js 15 + React
- Therapist dashboard: Session queue, alerts, client roster
- Client interface: Mood check-in, exercise guidance, homework tracker
- Session note input: Voice transcription + text editing
- Treatment plan builder: Collaborative goal/intervention forms

**Integrations**: API connections to SpendSense, FamilyHub, HealthGuard, SkillForge, TranscribeIQ

---

## Compliance & Regulations

**HIPAA Considerations** (not full compliance, but foundational):
- All data encrypted (AES-256 at rest, TLS in transit)
- Audit logs of data access
- Business Associate Agreement with therapists (if applicable)
- Data retention policies (client can request deletion)
- Breach notification protocol (if data compromised)

**State Psychology Board Requirements**:
- Therapist maintains clinical responsibility
- Clear documentation that this is a tool, not independent clinical service
- Informed consent: client understands what data is collected and how
- Crisis protocol: Clear escalation path (not autonomous)

---

## Long-Term Vision

**Phase 2**: Ecosystem intelligence
- Spending anxiety (financial stress) + mood correlation + treatment plan adaptation
- Family relationship intelligence (conflicts detected via FamilyHub)
- Health behavior integration (sleep, exercise, medication adherence)

**Phase 3**: Predictive prevention
- ML models to identify at-risk clients before crisis
- Proactive intervention recommendations
- Outcome prediction (which treatments most likely to help this client)

**Phase 4**: Specialized modules
- Couples/family therapy support
- Group therapy facilitation
- Specialized trauma/PTSD protocols
- Adolescent mental health (age-appropriate)

