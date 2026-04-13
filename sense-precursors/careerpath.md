> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: careerpath-dev
description: CareerPath development — Career development intelligence for resume optimization, interview preparation, salary negotiation, skill gap analysis, job market tracking, and network intelligence.
---

# CareerPath Development Skill

## Overview

CareerPath is an AI-powered career navigation system. It optimizes resumes for specific roles, prepares for interviews with role-specific questions and frameworks, provides salary negotiation intelligence (based on market data + cost of living), identifies skill gaps and creates learning paths (via SkillForge), tracks job opportunities and application status, analyzes job market trends, and builds network strategies.

**Core Problem**: Career decisions are made with incomplete information. Resumes are poorly tailored. Interviews are entered unprepared. Salary negotiations are guessed at. Skill development is random. Networks are not strategically cultivated. CareerPath closes these gaps.

---

## Six Intelligence Engines

### 1. Resume Intelligence Engine
**Purpose**: Parse, score, and optimize resumes for specific roles.

**Capabilities**:
- Resume parsing: Extract structure (contact, summary, experience, education, skills)
- Resume scoring: Rate against job posting requirements (0-100)
- Keyword matching: What keywords from job posting are in resume? What's missing?
- Achievement quantification: Identify claims and suggest metrics (e.g., "Improved sales" → "Increased sales 34%")
- ATS optimization: Ensure resume will pass applicant tracking systems (spacing, formatting, keywords)
- Gap identification: What required skills/experience are missing?
- Strength highlighting: What are the strongest achievements to emphasize?
- Industry/role tailoring: Different resume versions for different roles

**Data Model**:
```
Resume:
  - resume_id: UUID
  - user_id: UUID
  - version: integer (v1, v2, etc for different versions)
  - file_name: str
  - upload_date: datetime
  - is_current_version: bool
  - parsed_content: Object
    - contact_info: Object
      - name: str
      - email: str
      - phone: str
      - location: str
      - linkedin_url: str
    - professional_summary: str
    - experience: List[Position]
      - company: str
      - title: str
      - start_date: date
      - end_date: date
      - description: str
      - key_achievements: List[str]
    - education: List[Education]
      - school: str
      - degree: str
      - field: str
      - graduation_date: date
    - skills: List[Skill]
      - skill_name: str
      - proficiency: enum(beginner | intermediate | advanced | expert)
      - years_experience: float
  - created_at: datetime

ResumeScore:
  - score_id: UUID
  - resume_id: UUID
  - user_id: UUID
  - job_posting_id: UUID
  - job_title: str
  - company_name: str
  - overall_score: float (0-100)
  - match_details: Object
    - required_skills_match: Object
      - skill: str
      - in_resume: bool
      - match_strength: float (0-1)
    - years_experience_match: bool (meets min years?)
    - education_match: bool (meets education requirement?)
    - industry_experience_match: bool (similar industry?)
  - resume_strength_areas: List[str]
    - "Strong project management background"
    - "Quantified achievements (19 metrics found)"
  - resume_weakness_areas: List[str]
    - "Missing: Cloud architecture skills"
    - "Limited leadership experience"
  - ats_optimization_score: float (0-100, will ATS parse this correctly?)
  - ats_issues: List[str]
    - "Image detected in PDF (ATS can't read images)"
    - "Table formatting may not parse correctly"
  - recommendations: List[Recommendation]
    - recommendation: str
    - impact: str (if implemented, how much would this help?)
    - effort: enum(easy | moderate | hard)
  - created_at: datetime

ResumeVersion:
  - version_id: UUID
  - resume_id: UUID
  - user_id: UUID
  - purpose: str (e.g., "Software Engineer at TechCorp")
  - tailored_for_role: str
  - tailored_for_company: str
  - customizations_made: List[str]
    - "Reordered experience to emphasize backend skills"
    - "Highlighted cloud architecture projects"
  - keywords_added: List[str]
  - results: Object
    - interviews_received: integer
    - interview_rate: float (% of applications → interviews)
    - created_at: datetime

AchievementQuantification:
  - quantification_id: UUID
  - resume_id: UUID
  - user_id: UUID
  - original_claim: str (e.g., "Improved sales performance")
  - suggested_quantified_version: str (e.g., "Increased sales 34% YoY ($2.3M impact)")
  - metric_type: enum(revenue | time | efficiency | cost_savings | users | engagement)
  - suggested_metric_value: float
  - suggested_metric_unit: str
  - impact_description: str
  - confidence_level: float (0-1, how confident is suggestion?)
  - user_accepted: bool
  - actual_metric_used: str (if user provided real metric)
```

**Integration Points**:
- Input: User uploads resume or creates new one
- SkillForge: Skills section parsed for gap analysis
- Job postings: Compare resume against specific roles
- Output: Optimized resume for specific role

---

### 2. Interview Preparation Engine
**Purpose**: Generate role-specific interview questions, frameworks, and company research.

**Capabilities**:
- Interview question generation: Behavioral (STAR format), technical, situational
- Question sourcing: Common questions for specific roles/companies
- STAR framework: Help user structure answers (Situation, Task, Action, Result)
- Mock interview: Generate interview scenarios with follow-up questions
- Company research summary: Company background, mission, recent news
- Role-specific focus: What this role typically asks about
- Interview type prediction: Phone screen vs technical vs final round likely questions
- Confidence building: Practice scenarios with feedback

**Data Model**:
```
InterviewPrep:
  - prep_id: UUID
  - user_id: UUID
  - job_id: UUID
  - company_id: UUID
  - job_title: str
  - interview_type: enum(phone_screen | technical | behavioral | case | final_round | panel | group)
  - interview_stage: enum(initial | second | final)
  - interview_date: date (if scheduled)
  - prepared_questions: List[InterviewQuestion]
    - question_id: UUID
    - question_text: str
    - question_category: enum(behavioral | technical | situational | role_specific)
    - difficulty: enum(easy | moderate | hard)
    - frequency: str (how common is this question?)
    - framework: str (if behavioral, "STAR" framework)
  - company_research: Object
    - company_name: str
    - company_summary: str (50-word overview)
    - mission_statement: str
    - founded_year: integer
    - employee_count: integer
    - recent_news: List[NewsItem]
      - headline: str
      - date: date
      - source: str
    - key_products_services: List[str]
    - major_competitors: List[str]
    - industry_challenges: List[str] (what's hard about this industry?)
  - interview_tips: List[str]
    - "This company values innovation—highlight creative solutions"
    - "They've had 3 rounds historically, prepare for depth"
  - created_at: datetime

InterviewQuestion:
  - question_id: UUID
  - question_text: str
  - question_type: enum(behavioral | technical | situational)
  - role_relevance: List[str] (e.g., "Software Engineer", "Product Manager")
  - suggested_framework: str (e.g., "STAR" for behavioral)
  - example_answer: str
  - red_flags: List[str] (what NOT to say)
  - follow_up_questions: List[str]
  - difficulty: enum(easy | moderate | hard)
  - frequency_score: float (how often is this asked? 0-1)

STARFramework:
  - framework_id: UUID
  - user_id: UUID
  - question: str
  - situation: str (what was the context?)
  - task: str (what was your responsibility?)
  - action: str (what did you do? focus on YOUR actions)
  - result: str (what happened? include metrics)
  - practice_response: str (full answer)
  - strength_assessment: str (what worked well?)
  - improvement_suggestions: List[str]
  - created_at: datetime

MockInterview:
  - interview_id: UUID
  - user_id: UUID
  - interview_type: str
  - prepared_by_ai: bool
  - interview_questions: List[Question]
  - user_responses: List[Response]
    - question: str
    - user_response: str
    - response_quality: float (0-1)
    - feedback: str
    - improvement_tips: List[str]
  - overall_performance: float (0-1)
  - strengths: List[str]
  - areas_to_improve: List[str]
  - confidence_boost_tips: List[str]
  - created_at: datetime
```

**Integration Points**:
- Resume Intelligence: Use experience to inform likely questions
- Company research: Tailor questions to specific company
- User coaching: Teach STAR framework, help structure answers

---

### 3. Salary Intelligence Engine
**Purpose**: Market rate analysis, negotiation scripts, total compensation comparison.

**Capabilities**:
- Market rate research: Aggregate data from Levels.fyi, Blind, Bureau of Labor Statistics, etc
- Role/level matching: Find market rates for same role, experience level, location
- Cost-of-living adjustment: Adjust salary for location (e.g., NYC vs Austin)
- Benefits valuation: Stock options, bonuses, benefits as % of compensation
- Negotiation script: Customize ask based on market data
- Counter-offer analysis: Evaluate competing offers
- Equity value estimation: What are stock options worth?
- Scenario modeling: "If I move to SF, what salary should I ask for?"

**Data Model**:
```
SalaryData:
  - salary_id: UUID
  - user_id: UUID
  - role_title: str
  - experience_level: enum(junior | mid | senior | lead | manager | director | executive)
  - years_experience: integer
  - location: str
  - company_size: enum(startup | small | medium | large | mega)
  - industry: str
  - company_name: str (optional, for specific company data)
  - salary_base: float
  - salary_min: float
  - salary_max: float
  - bonus_percentage: float (% of base)
  - equity_value_annual: float
  - benefits_value: float (estimated annual value of benefits)
  - total_compensation: float
  - data_sources: List[str] (where was this data from?)
  - sample_size: integer (how many data points averaged?)
  - collection_date: date
  - created_at: datetime

MarketRate:
  - market_rate_id: UUID
  - user_id: UUID
  - role_title: str
  - experience_level: str
  - location: str
  - salary_p25: float (25th percentile)
  - salary_p50: float (median)
  - salary_p75: float (75th percentile)
  - salary_p90: float (90th percentile)
  - bonus_average: float
  - equity_average: float
  - total_comp_median: float
  - market_trend: str (increasing | stable | decreasing)
  - trend_percentage: float (% change year-over-year)
  - sample_size: integer
  - last_updated: date

CostOfLivingAdjustment:
  - adjustment_id: UUID
  - user_id: UUID
  - from_location: str
  - to_location: str
  - from_salary: float
  - adjustment_factor: float (multiplier)
  - adjusted_salary: float
  - breakdown: Object
    - housing_cost_ratio: float (% of salary)
    - food_cost_ratio: float
    - transportation_cost_ratio: float
    - other_cost_ratio: float
  - quality_of_life_note: str (is this location more/less expensive overall?)

EquityValuation:
  - equity_id: UUID
  - user_id: UUID
  - company_name: str
  - grant_amount: integer (shares)
  - grant_date: date
  - vesting_schedule: str (e.g., "4-year vest, 1-year cliff")
  - current_strike_price: float
  - current_estimated_valuation: float (per share)
  - current_total_value: float (grant_amount * current_valuation)
  - value_at_ipo_estimate: float (if company IPOs)
  - fully_vested_date: date
  - vested_to_date: date
  - vested_percentage: float
  - created_at: datetime

NegotiationScript:
  - script_id: UUID
  - user_id: UUID
  - job_id: UUID
  - company_name: str
  - role_title: str
  - salary_offer: float
  - market_rate: float
  - gap_percentage: float (offer vs market)
  - recommended_ask: float
  - script_approach: enum(data_driven | collaborative | assertive)
  - opening_statement: str
  - supporting_arguments: List[str]
    - "Market rate for this role: $[X-Y]"
    - "My experience level aligns with senior tier"
  - closing_statement: str
  - fallback_requests: List[str] (if salary won't move, ask for...)
    - "Additional vacation days"
    - "Signing bonus"
    - "Remote work flexibility"
  - best_negotiation_timing: str (when is best to negotiate?)
  - created_at: datetime

TotalCompensationComparison:
  - comparison_id: UUID
  - user_id: UUID
  - offer_1: Object
    - company: str
    - salary: float
    - bonus: float
    - equity: float
    - benefits_value: float
    - other_benefits: str
    - total: float
  - offer_2: Object (same structure)
  - comparison_analysis: Object
    - offer_1_is_better_by: float (dollars)
    - if_equity_becomes_worthless: Object (offer_1_vs_offer_2 without equity)
    - after_cost_of_living_adjustment: Object (adjusted for location differences)
  - recommendation: str (which offer is better and why?)
  - intangible_factors: List[str] (culture, learning, network, location, etc)
```

**Integration Points**:
- SpendSense: Salary impact on personal budget and financial goals
- BizPulse: Freelance rate benchmarking
- Location data: Adjust salary for cost of living

---

### 4. Skill Gap Engine
**Purpose**: Compare current skills to target role, generate learning paths.

**Capabilities**:
- Current skill assessment: What skills does user have (from resume, SkillForge)
- Target role skill requirements: What skills does target role need?
- Gap identification: What's missing? What needs improvement?
- Priority ranking: Which gaps are most critical?
- Learning path creation: Recommendations for learning (via SkillForge)
- Timeline estimation: How long to close gaps?
- Resource recommendation: Books, courses, projects to learn
- Verification: How to demonstrate skill is learned (certifications, projects, portfolio)

**Data Model**:
```
SkillGap:
  - gap_id: UUID
  - user_id: UUID
  - job_id: UUID
  - target_role: str
  - current_skills: List[Skill]
    - skill: str
    - current_level: enum(beginner | intermediate | advanced | expert)
    - years_experience: float
    - proficiency_score: float (0-1)
  - required_skills: List[RequiredSkill]
    - skill: str
    - required_level: enum(beginner | intermediate | advanced | expert)
    - criticality: enum(must_have | important | nice_to_have)
    - frequency_in_job: float (how important in this role?)
  - skill_gaps: List[Gap]
    - skill: str
    - current_level: str
    - required_level: str
    - gap_severity: enum(critical | high | medium | low)
    - timeline_to_close: str (e.g., "3 months if part-time")
    - priority_ranking: integer
  - learning_paths: List[LearningPath]
    - gap_skill: str
    - course_recommendation: str
    - course_duration: str
    - course_provider: str (SkillForge, Coursera, etc)
    - estimated_time_to_proficiency: str
    - verification_method: str (how to prove skill?)
  - created_at: datetime

LearningPath:
  - path_id: UUID
  - user_id: UUID
  - job_id: UUID
  - skill_to_learn: str
  - current_level: str
  - target_level: str
  - learning_steps: List[Step]
    - step_number: integer
    - step_name: str
    - learning_resources: List[Resource]
      - resource_type: enum(course | book | project | certification | tutorial)
      - resource_name: str
      - duration: str
      - cost: float
      - provider: str
    - expected_duration: str
    - success_metrics: List[str] (how to know you've learned it?)
  - total_estimated_duration: str
  - estimated_completion_date: date
  - optional_accelerators: List[str] (ways to go faster)
  - checkpoints: List[Checkpoint]
    - checkpoint: str (proof of learning)
    - date_planned: date
    - date_completed: date
  - created_at: datetime

SkillVerification:
  - verification_id: UUID
  - user_id: UUID
  - skill: str
  - verification_method: enum(certification | portfolio_project | open_source_contribution | interview_question_success | linkedin_endorsement)
  - verification_description: str
  - date_verified: date
  - evidence_url: str (if applicable, link to verification)
  - verified: bool
```

**Integration Points**:
- SkillForge: Create learning paths in SkillForge
- Resume Intelligence: Current skills extracted from resume
- Interview Preparation: Help prepare for role-specific technical questions

---

### 5. Job Market Engine
**Purpose**: Track opportunities, monitor trends, identify emerging roles.

**Capabilities**:
- Opportunity tracking: Search results tracked, application status monitored
- Trending roles: What roles are hot in your field/location?
- Salary trends: How are salaries changing over time?
- Demand analysis: Where are companies hiring most?
- Industry trends: Which industries are growing?
- Skill demand: What skills are increasingly in demand?
- Response rate tracking: Of applications sent, what % lead to interviews?
- Market intelligence: What's the current hiring market like?

**Data Model**:
```
JobOpportunity:
  - opportunity_id: UUID
  - user_id: UUID
  - job_title: str
  - company_name: str
  - company_id: UUID (if matched in system)
  - location: str
  - remote: bool
  - job_url: str
  - posted_date: date
  - application_status: enum(bookmarked | applied | rejected | interviewing | offer_received | accepted | declined)
  - application_date: date
  - response_date: date
  - interview_date: date
  - offer_date: date
  - salary_posted: float (if disclosed)
  - salary_range_low: float
  - salary_range_high: float
  - job_description: text
  - requirements: List[str]
  - preferred_skills: List[str]
  - match_score: float (how well does user match?)
  - interview_count: integer
  - interview_types: List[str]
  - notes: str (user notes about role/company)
  - created_at: datetime

ApplicationMetrics:
  - metrics_id: UUID
  - user_id: UUID
  - time_period: enum(week | month | quarter)
  - applications_sent: integer
  - interviews_scheduled: integer
  - interview_rate: float (%)
  - offers_received: integer
  - offer_rate: float (%)
  - average_days_to_interview: float
  - average_days_to_offer: float
  - most_successful_keywords: List[str] (what keywords led to responses?)
  - least_successful_keywords: List[str]
  - insights: str (trends in application success)

JobMarketTrend:
  - trend_id: UUID
  - user_id: UUID
  - date: date
  - trending_roles: List[Role]
    - role_title: str
    - trend_direction: enum(increasing | stable | decreasing)
    - job_posting_count: integer (active postings)
    - salary_trend: float (% change YoY)
  - trending_skills: List[Skill]
    - skill: str
    - demand_level: enum(high | medium | low)
    - demand_change: float (% change YoY)
    - median_salary_impact: float (premium for this skill)
  - hot_companies: List[Company]
    - company: str
    - hiring_volume: integer (current open roles)
    - growth_rate: str
  - industry_trends: List[Trend]
    - industry: str
    - outlook: str (strong | stable | declining)
    - hiring_trend: str

CompetitorAnalysis:
  - analysis_id: UUID
  - user_id: UUID
  - role_title: str
  - experience_level: str
  - company_id: UUID
  - competing_candidates_estimated: integer (rough estimate of competition)
  - applicant_competition_level: enum(low | medium | high | very_high)
  - similar_roles_available: integer
  - hiring_difficulty: enum(easy | moderate | difficult | very_difficult)
  - best_strategies: List[str]
    - "Less competition for remote roles"
    - "Companies prefer candidates from tech hubs"
```

**Integration Points**:
- Resume Intelligence: Match resume against job requirements
- Salary Intelligence: Track salary data from job postings
- Skill Gap Engine: Identify skill trends in job postings
- Interview Prep: Prepare for specific company/role

---

### 6. Network Intelligence Engine
**Purpose**: Build relationships strategically, track contacts, identify valuable connections.

**Capabilities**:
- Contact management: Track professional relationships
- Relationship value assessment: Who can help with career goals?
- Outreach strategy: How/when/what to say when reaching out
- Follow-up tracking: Did you follow up? When should you?
- Introduction bridge-building: Who can introduce you to your target?
- Mentorship identification: Who would be a good mentor?
- Network gap analysis: Are you missing important connection types?
- Alumni network leverage: Are there alumni connections at target companies?

**Data Model**:
```
NetworkContact:
  - contact_id: UUID
  - user_id: UUID
  - name: str
  - title: str
  - company: str
  - company_id: UUID
  - email: str
  - phone: str
  - linkedin_url: str
  - connection_type: enum(direct | friend_referred | alumni | mentor | mentee | colleague)
  - relationship_strength: enum(weak | moderate | strong | very_strong)
  - last_contact_date: date
  - context_of_relationship: str (how do you know them?)
  - mutual_contacts: List[str] (who do you both know?)
  - value_for_target_role: enum(none | low | medium | high | critical)
    - can_provide: List[str] (advice, introduction, referral, etc)
  - frequency_of_contact: enum(rare | occasional | regular | frequent)
  - next_outreach_date: date
  - outreach_plan: str (what will you say?)
  - notes: str
  - created_at: datetime

NetworkGap:
  - gap_id: UUID
  - user_id: UUID
  - target_role: str
  - gap_type: enum(company_connection | industry_expert | mentor | recruiter | peer)
  - gap_description: str
  - who_can_help_close_gap: str (identify bridge contact)
  - outreach_strategy: str
  - priority: enum(critical | important | nice_to_have)

OutreachStrategy:
  - strategy_id: UUID
  - user_id: UUID
  - contact_id: UUID
  - outreach_goal: enum(informational_interview | job_opportunity | advice | introduction | mentorship)
  - suggested_approach: str
  - email_draft: str (suggested email)
  - timing: str (when to reach out?)
  - followup_plan: List[str]
    - "If no response in 1 week, send followup"
    - "Reference [mutual contact] to build rapport"
  - expected_outcome: str
  - created_at: datetime

MentorshipMatch:
  - match_id: UUID
  - user_id: UUID
  - mentor_candidate: Object
    - contact_id: UUID
    - name: str
    - expertise_areas: List[str]
    - experience_level: str
    - location: str
    - would_mentor: bool (have they indicated willingness?)
  - alignment_score: float (0-1, how well matched?)
  - alignment_reasons: List[str]
  - introduction_strategy: str (how to ask?)
  - frequency_suggestion: str (monthly, quarterly, etc?)

AffiliationLeverage:
  - leverage_id: UUID
  - user_id: UUID
  - affiliation_type: enum(alumni | employee | customer | certifications | communities)
  - affiliation: str (e.g., "Stanford class of 2015")
  - target_company: str
  - connections_in_target: List[Contact]
    - name: str
    - current_role: str
    - alumni_connection: bool
  - introduction_possibility: bool
  - outreach_strategy: str
```

**Integration Points**:
- Resume Intelligence: Use background to identify relevant network
- Salary Intelligence: Use network for salary benchmarking
- Interview Prep: Use network for company research and interview prep
- Job opportunities: Use network to find unadvertised roles

---

## Data Privacy & Ethical Considerations

### Contact Privacy
- Contacts only stored with user consent
- No scraping LinkedIn without authorization
- Contacts not shared with third parties
- User can delete contact records anytime

### Negotiation Fairness
- Market data from public sources (aggregated, not individual company secrets)
- Advice is educational, not guaranteed outcomes
- Encourage win-win negotiation strategies
- Transparency: Users know data sources for salary information

### Career Guidance
- Not employment advice (only informational)
- Encourage consultation with mentors and trusted contacts
- Acknowledge individual variations (market rates are averages)
- Encourage ethical networking (mutual benefit)

---

## Data Model Summary

**Primary Tables**:
- `resumes` — Resume versions and parsing
- `resume_scores` — Job-specific resume scoring
- `interview_prep` — Interview preparation and company research
- `interview_questions` — Question bank
- `salary_data` — Market rate information
- `salary_negotiations` — Negotiation scripts and analysis
- `skill_gaps` — Gap analysis and learning paths
- `job_opportunities` — Tracked opportunities and applications
- `network_contacts` — Professional network management

**Integration Tables**:
- `job_matches` — Resume scored against specific jobs
- `skill_requirements` — Skills by role
- `salary_comparisons` — Offers compared

---

## User Coaching Examples

### For Resume Optimization
**Scenario**: User uploads resume for Software Engineer role at TechCorp.
```
"RESUME SCORE for TechCorp Software Engineer: 72/100

STRENGTHS:
  ✓ 6 years backend experience (requirement: 5+)
  ✓ Strong cloud architecture background
  ✓ Quantified achievements (Great! Most resumes lack metrics)

IMPROVEMENT OPPORTUNITIES:
  → Add 2 more quantified metrics (hiring managers want numbers)
     Current: "Improved API performance"
     Better: "Reduced API latency by 40% ($500k annual server cost savings)"

  → Emphasize distributed systems experience (role lists this as priority)
     Suggestion: Highlight 2-3 projects using Kafka/RabbitMQ

ATS OPTIMIZATION:
  ✓ PDF format: Good (ATS-friendly)
  ✓ Keywords: 8/10 (add 'microservices' once more)
  → Action: Add these keywords naturally in experience section

PREDICTION: With these changes, score would be 85/100 (strong interview rate)"
```

### For Interview Preparation
**Scenario**: User preparing for interview at TechCorp.
```
"INTERVIEW PREP: TechCorp Software Engineer (Phone Screen)

COMPANY OVERVIEW:
  Founded: 2012, 500+ employees
  Mission: Make cloud services accessible to small businesses
  Recent: Series C funding ($50M, 3 months ago)
  Culture: Fast-paced, test-driven development, remote-friendly

LIKELY QUESTIONS & FRAMEWORKS:
  1. BEHAVIORAL: "Tell me about a time you dealt with a difficult team member"
     → STAR Framework:
        Situation: What was the conflict?
        Task: Why was it your responsibility?
        Action: What specific steps did you take?
        Result: How did it resolve? What did you learn?

  2. TECHNICAL: "Design a system that handles 1M concurrent users"
     → Key areas they care about: Scalability, load balancing, database design

COMPANY-SPECIFIC INSIGHTS:
  • They've grown 300% in 2 years—they value rapid execution
  • Recent funding means hiring for growth—mention ideas for scaling
  • They use React/Node stack—highlight JavaScript experience

RECOMMENDED PREPARATION:
  → Practice 3 STAR examples from your background
  → Review system design patterns (they'll likely ask)
  → Prepare 3 questions about their architecture/roadmap

→ MOCK INTERVIEW AVAILABLE: Practice with AI before real interview?"
```

### For Salary Negotiation
**Scenario**: User received offer and wants to negotiate.
```
"OFFER ANALYSIS: TechCorp Software Engineer

OFFER SUMMARY:
  Base salary: $180,000
  Signing bonus: $10,000
  Stock options: 0.1% (vesting: 4-year cliff 1-year)
  Total first-year compensation: ~$193,000

MARKET COMPARISON:
  Market range: $165k - $210k (based on 450 data points)
  Your experience level: Upper range ($190k - $210k)
  → Your offer: $180k (14% below market)

NEGOTIATION RECOMMENDATION:
  Ask for: $195,000 base
  Reasoning: "Market rate for my experience level is $190-210k. I have 6 years
  backend experience and shipped 3 major systems at scale. My skills match the
  senior tier."

  Fallback if they won't move on base:
    → Ask for higher equity (0.15% vs 0.1%)
    → Ask for signing bonus increase ($15k → $20k)
    → Ask for extra vacation days

NEGOTIATION SCRIPT:
  \"Thank you for the offer—I'm excited about TechCorp. Before I accept,
  I wanted to discuss the salary. Market research shows $190-210k for this
  role and experience level. Based on my background, I'd like to propose
  $195k. Would that work?\"

COST OF LIVING ADJUSTMENT:
  TechCorp location: San Francisco
  Your current location: Austin
  Adjusted salary needed: $180k SF ≈ $130k Austin (you're actually being
  overpaid relative to cost of living!)
  → Counterpoint: You're moving for higher salary, so negotiate higher

RECOMMENDATION: Negotiate to $195k base + 0.15% equity. You have strong
market data and experience to support it."
```

### For Skill Gap
**Scenario**: User targeting Senior Engineer role at FAANG company.
```
"SKILL GAP ANALYSIS: Senior Engineer → FAANG Company

CURRENT SKILLS:
  ✓ Backend development: Advanced (7 years)
  ✓ Cloud architecture: Advanced (AWS/GCP)
  ✓ System design: Intermediate
  ✓ Distributed systems: Intermediate
  ✗ Machine learning: Beginner
  ✗ Large-scale data: Beginner

REQUIRED FOR SENIOR ENGINEER (FAANG):
  ✓ Backend development: Expert (need to strengthen)
  → System design: Advanced (critical for interviews)
  → Distributed systems: Advanced (critical for actual role)
  → Data at scale: Advanced
  ? Machine learning: Medium (depends on team)

PRIORITY SKILL GAPS:
  1. CRITICAL: System design depth
     Current: Intermediate
     Required: Advanced
     Timeline: 2-3 months (intensive)
     How to learn: System design course + design 5 complex systems

  2. CRITICAL: Large-scale data handling
     Current: Beginner
     Required: Advanced
     Timeline: 3-4 months
     How to learn: Coursework + build side project handling 1M+ records

  3. IMPORTANT: Distributed systems patterns
     Current: Intermediate
     Required: Advanced
     Timeline: 2 months
     How to learn: Deep dive into Kafka, consensus algorithms, CAP theorem

LEARNING TIMELINE: 4-5 months of focused study to reach 'interview ready'

SKILL VERIFICATION:
  → System design: Technical interview performance (mock interviews)
  → Large-scale data: GitHub portfolio project (build a system handling scale)
  → Distributed systems: Technical interviews + side projects

ACCELERATORS:
  → Could compress to 3 months with full-time focus
  → Join SkillForge learning path for structured progression"
```

---

## MVP Feature Set (Phase 1)

**Core**:
1. Resume upload and parsing
2. Basic resume scoring against job posting
3. Market salary data lookup (by role, location, experience)
4. Interview question generation (basic behavioral + technical)
5. Company research summary (from public sources)
6. Contact management: Add and track professional relationships
7. Job opportunity tracking: Apply status management

**Essential Integrations**:
- SkillForge: For skill gap analysis and learning paths
- SpendSense: Salary impact on personal budget
- BizPulse: Freelance rate benchmarking

**Not MVP** (Phase 2):
- Resume tailoring for specific roles
- STAR framework coaching and mock interviews
- Detailed salary negotiation with scripts
- Network intelligence and outreach strategy
- Skill gap analysis with timeline
- Job market trend analysis
- Alumni network leveraging

---

## Integration Architecture

### With SkillForge
- **Data Flow**: Skill gaps identified → Create learning paths in SkillForge
- **Intelligence**: Track skill mastery from SkillForge to update resume
- **Example**: User identifies gap in "Distributed Systems", SkillForge creates learning path, CareerPath tracks progress and updates resume

### With SpendSense
- **Data Flow**: Salary negotiation → Budget impact modeled in SpendSense
- **Intelligence**: Can user afford to change roles? What salary do they need?
- **Example**: Two job offers. CareerPath shows salary difference is $20k. SpendSense shows impact on 5-year financial plan.

### With BizPulse
- **Data Flow**: Freelance rate benchmarking using CareerPath salary data
- **Intelligence**: What should freelancer charge for their expertise?
- **Example**: Freelancer is skilled backend engineer. CareerPath shows FTE salary is $200k. BizPulse suggests hourly rate of $120-150/hr.

### With HealthGuard
- **Data Flow**: Job change impacts health insurance (new employer plan)
- **Intelligence**: Understand health insurance changes when switching jobs
- **Example**: New job offers insurance with different deductible. HealthGuard shows cost impact.

---

## Implementation Patterns

### Data Freshness
- Salary data updated quarterly from multiple sources
- Job postings refreshed daily
- Company news updated as available

### User Privacy
- Contact information stored locally (not shared)
- Resume only compared against jobs user applies for
- Salary data anonymized and aggregated

### Guidance Without Pressure
- Recommendations are data-informed, not prescriptive
- Users make final decisions
- Encourage consultation with mentors

---

## Success Metrics

**For Users**:
- Time to successful hire: Reduced from months to weeks
- Salary negotiation success: % of users who successfully negotiate higher offers
- Interview preparation confidence: Self-reported improvement
- Skill development: % of identified gaps closed

**For Business**:
- Resume improvement impact: Do improved resumes lead to more interviews?
- Salary data accuracy: Market data aligned with actual offers users receive?
- User retention: Frequency of tool usage during job search

---

## Technology Stack

**Backend**: FastAPI + PostgreSQL + Redis
- Resume parsing: Spacy + custom models for structured extraction
- Job posting analysis: Text similarity (embeddings) + regex for requirements
- Market rate data: Aggregation from public APIs (Levels.fyi, BLS, etc)
- Interview question generation: LLM-powered (Claude) for context-aware questions
- Network analysis: Graph DB patterns for relationship insights

**Frontend**: Next.js 15 + React
- Resume builder: WYSIWYG editor with ATS optimization hints
- Interview prep: Interactive scenario simulator with feedback
- Salary calculator: Interactive total compensation comparison
- Network dashboard: Contact relationship visualization

**Integrations**: APIs to SkillForge, SpendSense, job boards, salary data sources

---

## Phase 2: Advanced Features

**Resume Intelligence**:
- Tailored resume versions for different roles (auto-generated)
- Achievements extraction and quantification suggestions
- Portfolio/project linking from GitHub/portfolio sites

**Interview Mastery**:
- Video mock interviews with AI feedback
- Real-time behavioral/technical interview practice
- Post-interview feedback from AI "interviewer"

**Salary Negotiation**:
- Multi-offer comparison with total compensation modeling
- Negotiation script generation based on market data
- Follow-up strategy for counter-offers

**Network Building**:
- Introduce alumni connections at target companies
- Identify mutual connections and introduction paths
- Mentor matching based on career goals and background

**Market Intelligence**:
- Predictive model: When to job search (market heating/cooling)
- Skill demand forecasting (what skills trending?)
- Career trajectory modeling (typical path from current role to goal role)

