> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: policypilot-dev
description: PolicyPilot development — Policy and document intelligence for parsing, analyzing, and explaining insurance policies, contracts, benefits documents, and government policies in plain language.
---

# PolicyPilot Development Skill

## Overview

PolicyPilot makes policies and legal documents comprehensible. It ingests insurance policies, employment contracts, lease agreements, government benefits documents, and tax policies — then explains what they mean, what's covered vs excluded, what timelines matter, and what gotchas exist — all in plain English at the user's reading level.

**Core Problem**: Legal and policy documents are intentionally complex. Users buy insurance and have no idea what's actually covered. Contracts are signed without understanding obligations. Benefits go unclaimed because the rules are opaque. PolicyPilot closes this gap.

---

## Six Intelligence Engines

### 1. Document Parser Engine
**Purpose**: Ingest any policy document (PDF, image, text) and extract structured data without human review.

**Capabilities**:
- PDF parsing: Extract text from PDFs, handle scanned images (OCR), preserve document structure
- Document classification: Identify document type (insurance policy, contract, benefits statement, government form, etc)
- Section identification: Locate key sections (coverage details, exclusions, deductibles, effective dates, termination clauses)
- Data extraction: Pull structured fields (deductible amount, copay, effective dates, renewal dates, claim deadlines, exclusions)
- Entity recognition: Identify parties (policy holder, insurance company, employer, government agency), amounts, dates, conditions
- Validation: Cross-check extracted data against raw document text to ensure accuracy

**Data Model**:
```
ParsedDocument:
  - document_id: UUID
  - user_id: UUID
  - document_type: enum(insurance_policy | employment_contract | lease_agreement | benefits_summary | government_policy | tax_document | warranty | subscription_terms)
  - document_name: str (original filename)
  - document_date: date (document creation/effective date)
  - upload_date: datetime
  - source_document_text: text (raw text extracted from PDF)
  - document_confidence: float (0-1, how confident is the parser in its extraction?)
  - extracted_data: JSONObject
    - parties: List[Party] (names and roles)
    - effective_dates: Object
      - start_date: date
      - end_date: date
      - renewal_date: date
    - key_amounts: Object
      - deductible: float
      - copay: float
      - max_out_of_pocket: float
      - premium: float
    - coverages: List[str] (what's covered, extracted verbatim)
    - exclusions: List[str] (what's NOT covered, extracted verbatim)
    - claim_procedures: str (how to file a claim)
    - termination_clauses: List[str] (how to cancel)
    - renewal_process: str (how to renew)
  - parser_errors: List[str] (if extraction had problems, what were they?)
  - created_at: datetime
  - updated_at: datetime

DocumentSection:
  - section_id: UUID
  - document_id: UUID
  - section_title: str (Coverage, Exclusions, Claim Process, etc)
  - section_text: text (raw section text)
  - section_number: str (page 3-5, section 2.1)
  - importance_score: float (is this section important to understand?)
  - extracted_fields: JSONObject (key data from this section)
```

**Integration Points**:
- DocuSense: PolicyPilot documents also classify and organize in DocuSense
- Input: User uploads PDF → PolicyPilot parses → DocuSense catalogs
- HealthGuard: Insurance policies routed to health-specific analysis
- SpendSense: Subscription/service contract terms routed to cost analysis

---

### 2. Plain Language Engine
**Purpose**: Translate legal/policy jargon into understandable English at user's reading level.

**Capabilities**:
- Legalese translation: "Insured" → "You", "Deductible" → "Amount you pay before insurance kicks in"
- Reading level adaptation: Adjust complexity (5th grade, 8th grade, college level) based on user preference or detected comprehension
- Concept explanation: Define specialized terms in context
- Conciseness: Compress dense paragraphs into readable summaries
- Tone: Professional but conversational, never patronizing
- Accessibility: Support multiple languages, dyslexia-friendly formatting

**Data Model**:
```
PlainLanguageTranslation:
  - translation_id: UUID
  - document_section_id: UUID
  - original_text: text (legalese)
  - plain_language_translation: text (understandable version)
  - reading_level: enum(elementary | middle_school | high_school | college | technical)
  - translation_confidence: float (0-1, how confident is the LLM?)
  - key_terms_defined: List[TermDefinition]
    - term: str (e.g., "Deductible")
    - definition: str ("The amount of money you must pay out of your own pocket before your insurance starts covering expenses")
    - example: str (concrete example relevant to this document)
  - summary_version: str (ultra-condensed 1-2 sentence version)
  - created_at: datetime

ReadabilityProfile:
  - user_id: UUID
  - preferred_reading_level: enum (or detected from user behavior)
  - use_analogies: bool (does user respond better to examples?)
  - use_bullet_points: bool (vs paragraph form)
  - translation_style: enum(concise | thorough | technical)
```

**Example Translations**:
```
Legal: "In the event that the Insured is unable to
meet the deductible obligation as defined herein,
such obligation may be deferred to the subsequent
calendar year, provided such deferral does not
exceed one hundred and eighty (180) days."

Plain: "If you can't pay your deductible this year,
you can push it to next year. But you have to pay
it within 6 months."
```

**Integration Points**:
- User coaching: Translations become teaching moments
- HealthGuard: Health insurance jargon translated for cost awareness
- SpendSense: Contract cost terms explained in context of budget
- Diction-intelligence: Match reading level to user's knowledge and preferences

---

### 3. Coverage Analysis Engine
**Purpose**: Identify what's covered, what's not, gaps between what user thinks vs reality.

**Capabilities**:
- Extract coverage details: What specific services/items are covered and at what percentage
- Identify exclusions: What's explicitly NOT covered and why
- Find gaps: What common scenarios are NOT covered (out-of-network, pre-existing conditions, experimental treatments)
- Assess overlap: When coverage exists, what are the terms (copay, coinsurance, deductible application?)
- Quantify impact: What does coverage (or lack thereof) mean in dollars
- Highlight gotchas: Pre-authorization requirements, step-therapy, quantity limits, time restrictions

**Data Model**:
```
CoverageAnalysis:
  - analysis_id: UUID
  - document_id: UUID
  - coverage_type: enum(medical | dental | vision | life | property | liability | other)
  - coverage_details: List[Coverage]
    - service_category: str (Primary Care, Emergency, Hospitalization, Medications, etc)
    - what_is_covered: str (plain language description)
    - coverage_percentage: integer (what % does insurance pay, 0-100)
    - deductible_applies: bool
    - copay_amount: float (if applicable)
    - coinsurance_percent: float (20% means you pay 20% after deductible)
    - out_of_pocket_max: float (most you'll pay in a year)
    - pre_auth_required: bool (need approval before service?)
    - step_therapy_required: bool (must try generic first?)
    - quantity_limits: str (e.g., "5 physical therapy visits per year")
    - time_restrictions: str (e.g., "Only covers once every 12 months")
    - in_network_only: bool (or OON coverage varies)
    - estimated_user_cost_per_service: float (what you'd typically pay)
  - exclusions: List[Exclusion]
    - what_is_excluded: str
    - reason_if_stated: str (why is this excluded?)
    - impact: str (what does this mean to the user?)
    - workaround: str (if applicable, how can user work around this?)
  - coverage_gaps: List[Gap]
    - gap_description: str (e.g., "No coverage for cosmetic procedures")
    - frequency: enum(rare | occasional | common) (how often does this gap matter?)
    - estimated_annual_cost_uncovered: float (ballpark what gap might cost)
  - gotchas: List[Gotcha]
    - gotcha: str (confusing rule or limit)
    - impact: str (why does this matter?)
    - example: str (concrete scenario)
  - coverage_score: float (0-1, how comprehensive is this coverage?)
    - calculation: considers breadth, depth, cost-sharing, exclusions
  - analysis_date: datetime
```

**Integration Points**:
- HealthGuard: Medical insurance coverage analysis
- SpendSense: Estimate healthcare costs in budget
- Scenario modeling: "If I use 10 physical therapy visits, what will I pay?"

---

### 4. Comparison Engine
**Purpose**: Side-by-side policy comparison with scoring (like PriceHawk for policies).

**Capabilities**:
- Compare multiple policies on same dimensions (coverage, cost, limits, exclusions)
- Score each policy on user's priorities (comprehensive coverage vs low cost vs specific needs)
- Identify best-in-class: Which policy is best on each dimension
- Calculate total cost of ownership: Not just premium, but typical costs across common scenarios
- Highlight trade-offs: What you gain/lose switching from policy A to B
- Scenario comparison: "What would my costs be under each plan if I had X condition?"

**Data Model**:
```
PolicyComparison:
  - comparison_id: UUID
  - user_id: UUID
  - policy_ids: List[UUID] (2-5 policies being compared)
  - comparison_type: enum(insurance_plans | contract_terms | lease_agreements)
  - comparison_dimensions: List[str]
    - Premium (annual cost)
    - Deductible
    - Out-of-pocket max
    - Copay
    - Coinsurance
    - Network size
    - Drug formulary (if medical)
    - Excluded services
    - Claim turnaround time
  - comparison_matrix: JSONObject
    - policy_a: { dimension: value, ... }
    - policy_b: { dimension: value, ... }
  - scoring: JSONObject
    - by_user_priority: Object
      - user_priorities: List[str] (user's top 3 criteria)
      - scores: Object
        - policy_a: float (0-100 score based on priorities)
        - policy_b: float
    - overall_value_score: Object
      - policy_a: float
      - policy_b: float
  - best_in_class: Object
    - lowest_cost: UUID (which policy)
    - most_comprehensive: UUID
    - best_network: UUID (if applicable)
  - scenario_analysis: List[Scenario]
    - scenario: str (e.g., "Have 1 ER visit + 5 PT visits")
    - costs_by_policy: Object
      - policy_a: float (total out-of-pocket)
      - policy_b: float
    - recommendation: str (which is better for this scenario)
  - trade_off_analysis: str
    - "Policy B has higher deductible but lower copays. You'd save money
      if you use frequent services, pay more if you rarely use healthcare."
  - created_at: datetime
```

**Integration Points**:
- PriceHawk: Apply PriceHawk deal-scoring logic to policy comparison
- User coaching: Help user think through what matters to them
- HealthGuard: Compare insurance plans during open enrollment
- SpendSense: Total cost of ownership calculation

---

### 5. Benefits Maximization Engine
**Purpose**: Cross-reference what user is paying for vs what they're using, identify unclaimed benefits.

**Capabilities**:
- Audit policy usage: What services are covered but not being used?
- Identify unclaimed benefits: HSA/FSA unused balance, wellness program perks, preventive care benefits
- Optimization recommendations: "Your plan covers annual physical and dental cleaning — you haven't done either"
- Preventive care alerts: "X preventive service is covered 100% before deductible"
- Cost-sharing strategy: "You're close to out-of-pocket max; schedule remaining services now"
- Claim reconciliation: Check if past claims were processed correctly and paid appropriately

**Data Model**:
```
BenefitsMaximization:
  - analysis_id: UUID
  - user_id: UUID
  - policy_id: UUID
  - analysis_period: enum(monthly | quarterly | annual)
  - covered_benefits: List[Benefit]
    - benefit: str (Annual physical, Eye exam, Dental cleaning, etc)
    - coverage_level: str (100% covered | Copay | Coinsurance)
    - frequency_allowed: str (once per year | 2x per year)
    - last_used_date: date (if ever used)
    - next_allowed_date: date (when can it be used again?)
    - estimated_cost_if_used: float (what would it cost you?)
    - user_is_utilizing: bool
    - optimization_opportunity: bool (is this a gap?)
  - unclaimed_benefits: List[UnclaimedBenefit]
    - benefit: str
    - reason_unclaimed: enum(user_unaware | user_not_interested | provider_not_available | eligibility_issue)
    - estimated_annual_value: float (what they're leaving on table)
    - recommendation: str (should they pursue this?)
  - savings_opportunities: List[Opportunity]
    - opportunity: str
    - estimated_annual_savings: float
    - action_required: str
    - urgency: enum(low | medium | high) (is there a deadline?)
  - accounts_analysis: Object (HSA/FSA/other accounts, if applicable)
    - account_type: str
    - current_balance: float
    - annual_contribution_limit: float
    - annual_used: float
    - expiration_date: date
    - recommended_usage: str
  - preventive_care_tracking: List[PreventiveService]
    - service: str (annual physical, mammogram, colonoscopy, etc)
    - age_of_user: integer (determines if relevant)
    - coverage_percentage: integer (typically 100% for preventive)
    - last_completed: date (when last done?)
    - due_for_next: date (recommended frequency)
    - status: enum(current | overdue | not_done_yet)
  - claims_audit: List[ClaimReview] (if user grants access to claims data)
    - claim_id: str
    - service: str
    - date_of_service: date
    - provider_charge: float
    - insurance_paid: float
    - user_paid: float
    - processing_status: enum(approved | denied | pending)
    - anomaly_detected: bool (was this claim processed correctly?)
  - total_estimated_annual_benefit_value: float (if user utilizes all covered services)
  - current_utilization_rate: float (percent of available benefits being used)
  - optimization_potential: float (estimated savings from recommendations)
  - created_at: datetime
```

**Integration Points**:
- HealthGuard: Medical/dental/vision benefit tracking and appointment scheduling
- SpendSense: Preventive care costs in budget, HSA/FSA balance tracking
- Alerts: "You're due for your annual physical (covered 100%)" — link to HealthGuard appointment booking

---

### 6. Deadline & Renewal Engine
**Purpose**: Track all policy-related deadlines, renewals, cancellation windows, claim deadlines.

**Capabilities**:
- Extract all dates: Policy effective/expiration, enrollment periods, claim deadlines, pre-authorization windows
- Create renewal reminders: Proactive notifications before policy expires or renewal period closes
- Track cancellation windows: When can you cancel without penalty?
- Monitor claim deadlines: How long do you have to file a claim?
- Alert on approaching limits: "You've used 8 of 10 annual visits; 1 more would exceed deductible"
- Renewal decision support: Compare current policy to options before renewal deadline

**Data Model**:
```
DeadlineTracking:
  - deadline_id: UUID
  - policy_id: UUID
  - user_id: UUID
  - deadline_type: enum(policy_expiration | renewal_enrollment | claim_filing | open_enrollment | cancellation_window | pre_auth_window | appeal_deadline | benefit_reset)
  - deadline_date: date
  - deadline_label: str (e.g., "Open Enrollment Ends")
  - deadline_description: str (why does this matter?)
  - days_until_deadline: integer (calculated)
  - reminder_sent: bool
  - reminder_dates: List[date] (when to send reminders: 30 days before, 7 days before, etc)
  - action_required: str (what should user do?)
  - action_url: str (if applicable, link to take action)
  - consequences_if_missed: str (what happens if deadline passes?)
  - created_at: datetime

RenewalProcess:
  - renewal_id: UUID
  - policy_id: UUID
  - user_id: UUID
  - renewal_date: date
  - current_policy_details: Object (coverage, cost, key terms)
  - alternative_policies_available: List[Policy]
    - available_plan: str
    - cost_change: float (+ or -)
    - coverage_change: str
  - enrollment_deadline: date
  - recommendation: str (based on usage and benefits maximization analysis)
  - decision_made: bool
  - decision_action: enum(renew_current | switch_to_alternative | cancel)
  - decision_date: date
  - created_at: datetime

CancellationWindow:
  - cancellation_id: UUID
  - policy_id: UUID
  - user_id: UUID
  - can_cancel_anytime: bool (or only during certain windows?)
  - earliest_cancel_date: date
  - latest_cancel_date: date (last day to cancel before next renewal)
  - early_termination_penalty: float (if applicable)
  - notice_period_required: integer (days)
  - how_to_cancel: str (instructions)
  - escalation_needed: bool (is cancellation difficult/requires steps?)

ClaimDeadline:
  - claim_deadline_id: UUID
  - policy_id: UUID
  - claim_type: str (medical | dental | vision | etc)
  - service_date: date (when was the service?)
  - deadline_to_file_claim: date (how long after service to file?)
  - days_remaining: integer
  - claim_filed: bool
  - claim_status: str (if filed)

AlertSchedule:
  - alert_id: UUID
  - deadline_id: UUID
  - user_id: UUID
  - alert_type: enum(policy_expiring | enrollment_opening | enrollment_closing | claim_deadline | appeal_deadline)
  - scheduled_alert_date: date
  - alert_sent: bool
  - alert_acknowledged_by_user: bool
  - action_taken_by_user: bool
```

**Integration Points**:
- Calendar integration: Add deadlines to user's calendar (Google Calendar, etc)
- Email/SMS alerts: Send reminders at key intervals (30 days, 7 days, 1 day before)
- HealthGuard: Appointment scheduling before policy expires
- SpendSense: Budget impact of policy changes

---

## Data Privacy & Security

### Document Storage
- All uploaded documents encrypted at rest (AES-256)
- PDFs stored separately from extracted data
- User can request document deletion at any time
- Audit log of who accessed which documents

### Data Access Control
- Only user and authorized providers (e.g., insurance agent, benefits counselor) can access
- Clear consent: User explicitly approves what data is extracted and shared
- No third-party selling or analytics on policy data

### Sensitive Information Handling
- Policy numbers, member IDs encrypted
- SSNs, DOBs masked in displays
- Plan comparison outputs don't include identifying information

---

## Data Model Summary

**Primary Tables**:
- `parsed_documents` — Uploaded documents and extracted data
- `coverage_analysis` — What's covered, what's not, gaps
- `plain_language_translations` — Legalese → English
- `policy_comparisons` — Side-by-side analysis
- `benefits_maximization` — Usage audit and unclaimed benefits
- `deadlines` — Renewal dates, claim deadlines, cancellation windows
- `scenarios` — Cost modeling for different usage patterns

**Integration Tables**:
- `document_to_app_routing` — Link documents to relevant apps (HealthGuard, SpendSense)
- `user_policy_preferences` — User's priorities for comparison/optimization

---

## User Coaching Examples

### For Insurance Shoppers
**Scenario**: User uploads 2 health insurance plans to compare.
```
"I've analyzed both plans. Here's what matters most:

COST COMPARISON:
        Plan A    Plan B
Premium:  $350/mo  $280/mo (+savings: $840/yr)
Deductible: $1500   $3000 (+$1500 more you'd pay)
Out-of-pocket max: $7000  $8000

BEST FOR YOUR SITUATION:
I see you use healthcare regularly (3-4 visits/year, medications).
Plan A: You'd pay ~$4200/year total (premium + copays + deductible)
Plan B: You'd pay ~$4340/year total (lower premium but higher out-of-pocket)

Recommendation: Plan A saves you ~$140/year AND has better coverage for
your needs. The higher out-of-pocket max matters less if you'll hit the
deductible anyway."
```

### For Contract Review
**Scenario**: User uploads employment contract.
```
"I found 3 key things in your contract:

1. NON-COMPETE CLAUSE: You can't work for competitors for 12 months
   after leaving. This is standard.

2. INTELLECTUAL PROPERTY: Anything you create on company time belongs
   to the company (even side projects?). Check with HR on this.

3. AT-WILL EMPLOYMENT: Either you or the company can end employment
   at any time, for any reason. This is typical.

Red flag: The severance clause seems unclear. You might want a lawyer
to review before signing."
```

### For Benefits Awareness
**Scenario**: User's annual benefits summary.
```
"You're leaving money on the table:

✓ $1,500 in FSA contributions this year
  You've used $800. You have $700 left.
  ⚠️ DEADLINE: Dec 31 to use or lose it
  Suggestion: Schedule dental cleaning, buy OTC allergy meds before year-end

✓ 6 physical therapy visits/year (covered 100%)
  You've used 0. You're due a check-in.
  This is a great benefit — don't waste it.

✓ Annual wellness visit (FREE)
  You haven't had yours yet.
  Schedule with your doctor.

Opportunity: You could access ~$700 more in benefits this year
if you use them before they expire."
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Document upload and parsing (PDF only, no OCR)
2. Coverage analysis: Extract and display what's covered/excluded
3. Plain language translation: Legalese → simple English
4. Deadline extraction and reminder scheduling
5. Simple 2-policy comparison (cost and deductible side-by-side)
6. Unclaimed benefits identification (if data available)

**Essential Integrations**:
- HealthGuard: Route medical insurance policies
- SpendSense: Contract cost tracking
- DocuSense: Document classification and filing
- Calendar integration: Add renewal reminders

**Not MVP** (Phase 2):
- OCR for scanned documents
- Multi-policy complex comparison (5+ policies)
- Claim audit and processing verification
- Scenario modeling and cost projection
- AI-powered chat for policy questions
- Specialist/provider network search

---

## Integration Architecture

### With HealthGuard
- **Data Flow**: Medical/dental/vision insurance policies uploaded to PolicyPilot
- **Intelligence**: Coverage analysis informs HealthGuard benefit maximization
- **Example**: "Your plan covers preventive dental cleaning 2x/year at no cost. Schedule them in HealthGuard."

### With SpendSense
- **Data Flow**: Contract terms and coverage costs linked to spending categories
- **Intelligence**: Budget impact of plan changes, cost-sharing aligned with spending patterns
- **Example**: "Switching to Plan B would increase your deductible but lower premium. For your typical spending, you'd save $140/year."

### With DocuSense
- **Data Flow**: Every document PolicyPilot processes also classified and filed in DocuSense
- **Intelligence**: Universal document library with smart routing to relevant apps
- **Example**: User uploads insurance EOB → PolicyPilot analyzes coverage → DocuSense files under "Insurance" + links to HealthGuard

### With User Coaching
- **Data Flow**: Plain language translations become teaching moments
- **Intelligence**: Explain what coverage means, why limits exist, how to maximize benefits
- **Example**: "Here's what 'coinsurance' means: After you meet your deductible, you and the insurance company split costs. Your plan has 20% coinsurance, meaning you pay 20% of the remaining cost."

---

## Implementation Patterns

### Progressive Complexity
1. **Simple View**: Just the essentials (coverage yes/no, cost, deadline)
2. **Standard View**: Organized by category (medical, dental, out-of-pocket limits)
3. **Expert View**: All details, extracted verbatim from policy with full context

### Guidance Without Decisiveness
PolicyPilot presents facts and highlights gaps, but never tells user which policy to pick or whether to cancel. The user makes the decision.

### Document Confidence Levels
- Green: High confidence extraction (dates, dollar amounts, clear sections)
- Yellow: Medium confidence (complex exclusion language, context-dependent terms)
- Red: Low confidence (ambiguous phrasing, conflicting policy language)

When confidence is low, PolicyPilot suggests asking the insurance company directly.

### Document Refresh
- Policies change annually → prompt user to re-upload before renewal
- Audit log shows when documents were last reviewed
- Comparison persists but flags if underlying policies have been updated

---

## Error Handling & Limits

**AI Limitations to Communicate**:
- "I extracted your deductible as $1500, but this wording is ambiguous. Contact your insurance company to confirm."
- "I can't tell if this exclusion applies to your situation. Ask your provider."
- "This contract has legal language I'm not confident translating. Consider consulting a lawyer."

**Failure Modes**:
- PDF parsing fails → suggest trying image format or contacting company for digital copy
- No coverage found for service → "This service doesn't appear in your policy. Contact insurer for clarification."
- Conflicting policy language → "The policy says both X and Y, which seems contradictory. Ask your insurer which applies."

---

## Success Metrics

**For Users**:
- Time to understand a policy: Reduced from hours to minutes
- Unclaimed benefits identified per user: Number of optimization opportunities found
- Claims processed correctly: User catches processing errors via audit
- Confidence in policy decisions: Self-reported post-analysis

**For Business**:
- Document parsing accuracy: % of extractions validated correct
- User retention: Return rate for policy management
- Premium/cost savings: Estimated savings users achieve through optimization

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- PDF parsing: pdfplumber or PyPDF2
- OCR: Tesseract or AWS Textract (future)
- LLM for translation: Claude for semantic understanding + custom prompts for reading level
- Information extraction: Regex + LLM semantic parsing for complex fields

**Frontend**: Next.js 15 + React
- Document upload: Drag-and-drop PDF upload
- Policy viewer: Side-by-side document viewer with highlighting
- Comparison engine: Interactive matrix with filtering/sorting
- Plain language display: Readable typography, progressive disclosure

**Integrations**: APIs to HealthGuard, SpendSense, DocuSense, calendar services

---

## Phase 2: Advanced Features

**Scenario Modeling**:
- "If I have 10 doctor visits and 1 ER visit, what's my total out-of-pocket?"
- Model total cost of different usage patterns under different plans

**Claim Verification**:
- Parse claim EOBs and verify processing
- Flag overcharges, denials that might be appealable
- Track appeal deadlines

**Network Analysis**:
- Provider network search: "Is my doctor in-network?"
- Network quality scoring: How many providers vs competitors

**Open Enrollment Assistant**:
- Yearly policy comparison during open enrollment windows
- Usage-based recommendation engine
- Decision history and year-over-year changes

