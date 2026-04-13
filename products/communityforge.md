> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: communityforge-dev
description: "Community & Network Intelligence. For building and nurturing communities — group dynamics intelligence, shared resource management, collective decision-making tools"
---

# CommunityForge: Community & Network Intelligence App

CommunityForge is the community orchestration platform for the SpendSense ecosystem. It enables users to build, nurture, and scale communities—whether family groups, friend circles, professional networks, or cause-based organizations. The platform provides intelligence for understanding group dynamics, coordinating shared resources, and making collective decisions wisely.

## Core Philosophy

Communities are where real value happens—not in isolation, but in connection. CommunityForge operates on the principle that:

- **Connection is Intelligence**: The power to understand, coordinate, and decide collectively is amplified
- **Shared Context**: Groups function better when everyone understands the same situation
- **Collective Wisdom**: Better decisions emerge from diverse perspectives synthesized well
- **Economic Fairness**: Shared resources managed transparently prevent resentment and conflict
- **Psychological Safety**: Communities thrive when members feel safe to contribute fully

## Intelligence Engines

### 1. Group Dynamics Intelligence Engine

**Purpose**: Real-time understanding of group health, engagement patterns, and relational dynamics.

**Capabilities**:
- Engagement pattern analysis (who participates, how often, types of contributions)
- Sentiment analysis across communications (mood, satisfaction, conflict indicators)
- Network graph analysis (who connects with whom, clusters, isolated members)
- Power dynamic detection (whose voice dominates, whose is silent, equity issues)
- Psychological safety scoring (can people be vulnerable and disagree safely)
- Cohesion tracking (how unified vs fragmented is the group)
- Conflict pattern detection (early warning for relationship breakdown)

**Key Metrics**:
- `group_health_score` (0-100): Overall community health and cohesion
- `engagement_equity` (0-100): How evenly distributed is participation
- `psychological_safety_score` (0-100): How safe members feel to be authentic
- `conflict_risk_level`: Early warning for relationship breakdown
- `member_satisfaction_trend`: Trending up/stable/declining
- `network_density`: How interconnected is the group vs isolated clusters

**Example Output**:
```json
{
  "group_id": "family_2025",
  "group_health_score": 72,
  "member_count": 8,
  "engagement_equity": 58,
  "psychological_safety_score": 64,
  "conflict_risk": "medium",
  "member_satisfaction": 7.2,
  "sentiment_distribution": {
    "positive": 62,
    "neutral": 28,
    "negative": 10
  },
  "engagement_analysis": {
    "active_members": 5,
    "passive_members": 2,
    "inactive_members": 1,
    "engagement_patterns": [
      {
        "member": "Jordan",
        "participation_rate": 0.92,
        "contribution_type": "decision_maker",
        "avg_response_time": "2.3 hours"
      },
      {
        "member": "Alex",
        "participation_rate": 0.12,
        "contribution_type": "silent_observer",
        "avg_response_time": "48 hours"
      }
    ]
  },
  "power_dynamics": {
    "voice_distribution": {
      "equal": false,
      "dominance_ratio": 0.68,
      "concern": "Jordan's voice is 3x louder than average"
    },
    "recommendations": [
      "Actively solicit quiet members' input before decisions",
      "Rotate facilitation to give others leadership experience"
    ]
  },
  "network_visualization": {
    "clusters": 2,
    "isolated_members": 1,
    "cluster_1": ["Jordan", "Casey", "Morgan", "Alex"],
    "cluster_2": ["Taylor", "Riley"],
    "isolated": ["Jamie"]
  }
}
```

### 2. Shared Resource Management Engine

**Purpose**: Intelligent management of shared resources (money, time, goods, spaces) with fair allocation and conflict minimization.

**Capabilities**:
- Shared expense tracking (who paid, who benefited, fair split calculation)
- Smart rebalancing (who owes whom, minimized payment flows)
- Contribution tracking (goods, time, labor - convert to common units)
- Fair allocation systems (proportional, equal, needs-based options)
- Budget coordination (shared vs individual spending)
- Conflict detection (unfair allocations, payment delays, pattern inequities)
- Transparency reporting (everyone sees the financial picture)

**Key Metrics**:
- `financial_equity_score` (0-100): How fair is resource distribution
- `payment_resolution_rate` (%): % of transactions resolved quickly
- `expense_reconciliation_lag` (days): Time to settle shared expenses
- `contribution_variance` (%): How uneven is member contribution
- `fairness_confidence` (0-100): Do members feel allocation is fair

**Example Output**:
```json
{
  "community_id": "roommates_2025",
  "financial_equity_score": 78,
  "period": "march_2025",
  "shared_expenses": {
    "total_spent": 4250,
    "rent_utilities": 3200,
    "groceries_household": 800,
    "entertainment": 250,
    "allocation_method": "proportional_income"
  },
  "current_balances": {
    "Jordan": {
      "income": 95000,
      "income_share": 0.42,
      "fair_contribution": 1785,
      "actual_spent": 1750,
      "balance": -35,
      "status": "almost_even"
    },
    "Casey": {
      "income": 72000,
      "income_share": 0.32,
      "fair_contribution": 1360,
      "actual_spent": 1400,
      "balance": 40,
      "status": "owed_slightly"
    },
    "Morgan": {
      "income": 48000,
      "income_share": 0.21,
      "fair_contribution": 890,
      "actual_spent": 900,
      "balance": 10,
      "status": "even"
    }
  },
  "payment_flows": [
    {
      "from": "Casey",
      "to": "Jordan",
      "amount": 40,
      "description": "March rebalancing - utilities share"
    }
  ],
  "contribution_analysis": {
    "rent": {
      "split_method": "equal",
      "per_person": 800,
      "why_equal": "Everyone benefits equally from housing"
    },
    "groceries": {
      "split_method": "consumption_tracking",
      "tracking_enabled": true,
      "recent_purchases": [
        {
          "date": "2025-03-18",
          "item": "Groceries",
          "cost": 45,
          "purchased_by": "Jordan",
          "benefited": ["Jordan", "Casey"],
          "fair_split": 22.50
        }
      ]
    }
  },
  "fairness_concerns": [
    {
      "type": "contribution_variance",
      "description": "Jordan paid 98% of entertainment, but benefits were shared",
      "recommendation": "Discuss whether entertainment should be split"
    }
  ]
}
```

### 3. Collective Decision-Making Engine

**Purpose**: Structure group decision processes to be inclusive, fair, and high-quality.

**Capabilities**:
- Decision type classification (quick decisions, consensus decisions, major decisions)
- Participation tracking (who voted, who abstained, voices heard)
- Consensus building tools (structured deliberation, perspective mapping)
- Decision quality scoring (Did we decide well? Was it inclusive? Did it work?)
- Outcomes tracking (what actually happened vs expected)
- Learning loops (improving decision quality over time)
- Dissent management (capturing minority views for future reference)

**Key Metrics**:
- `decision_quality_score` (0-100): Quality of decisions made
- `participation_rate` (%): % of eligible members participating in decisions
- `consensus_strength` (0-100): Level of agreement/alignment on decision
- `decision_satisfaction` (0-100): Retrospective - did the decision work well
- `dissent_respect_score` (0-100): Were minority views heard and honored

**Example Output**:
```json
{
  "community_id": "housing_cooperative_2025",
  "decision_log": [
    {
      "decision_id": "rent_increase_2025",
      "title": "Whether to increase rent to cover maintenance costs",
      "decision_type": "major_decision",
      "date_initiated": "2025-03-01",
      "date_decided": "2025-03-15",
      "decision_window": "14 days",
      "process_used": "structured_consensus",
      "votes": {
        "in_favor": 12,
        "concerns": 3,
        "opposed": 0,
        "abstained": 0,
        "total_eligible": 15,
        "participation_rate": 1.0,
        "consensus_strength": 92
      },
      "deliberation_phases": [
        {
          "phase": "information_sharing",
          "duration": "2 days",
          "participants": 15,
          "outputs": "Everyone had financial facts"
        },
        {
          "phase": "perspective_mapping",
          "duration": "4 days",
          "participants": 14,
          "key_concerns": [
            "Increase might push out fixed-income members",
            "Maintenance backlog is real safety issue",
            "Phased increases might be more manageable"
          ]
        },
        {
          "phase": "solution_generation",
          "duration": "3 days",
          "participants": 8,
          "proposals": [
            "Tiered increases based on income",
            "3-year phase in at lower rates",
            "Efficiency improvements to reduce costs"
          ]
        },
        {
          "phase": "consensus_seeking",
          "duration": "5 days",
          "participants": 15,
          "final_outcome": "3-year phase in + efficiency committee"
        }
      ],
      "dissenting_views": [
        {
          "member": "Taylor",
          "concern": "Phase-in still feels unfair to fixed-income",
          "proposal": "Consider income-based tiers",
          "noted_for": "future_review"
        }
      ],
      "decision_outcome": {
        "status": "implemented",
        "start_date": "2025-04-01",
        "expected_impact": "Cover 60% of maintenance costs by 2028"
      },
      "retrospective": {
        "date_reviewed": "2025-09-15",
        "decision_satisfaction": 8.2,
        "working_well": "Phase-in approach prevented member displacement",
        "unexpected": "Efficiency committee found more savings than expected",
        "learning": "Structured consensus process took time but high buy-in"
      }
    }
  ],
  "aggregate_metrics": {
    "decisions_made": 23,
    "avg_participation_rate": 0.87,
    "avg_consensus_strength": 81,
    "avg_satisfaction_retrospective": 7.8,
    "decision_process_trend": "improving"
  }
}
```

### 4. Member Lifecycle Intelligence Engine

**Purpose**: Understand and support members through their journey in the community (onboarding, engagement, conflict, departure).

**Capabilities**:
- Onboarding tracking (new members integrated successfully)
- Engagement trajectory (engaged, stable, declining, at-risk)
- Conflict involvement (early warning when members are in tension)
- Contribution valuation (recognizing different types of value)
- Churn risk prediction (who might leave and why)
- Alumni relationship maintenance (keeping departed members as resources)
- Role evolution (supporting members as they take on new roles)

**Key Metrics**:
- `member_tenure_distribution`: Mix of new/established/veteran members
- `engagement_trajectory` (per member): Trend of participation over time
- `churn_risk_score` (per member, 0-100): Likelihood of leaving in next 90 days
- `role_clarity_score` (per member): Does member understand their role
- `value_recognition_score` (per member): Feels their contributions are valued

**Example Output**:
```json
{
  "community_id": "mentorship_network_2025",
  "member_lifecycle_analysis": {
    "total_members": 42,
    "lifecycle_distribution": {
      "new_members": 6,
      "onboarding_phase": 5,
      "established_members": 28,
      "veteran_members": 3
    },
    "member_profiles": [
      {
        "member_id": "alex_2025",
        "tenure_months": 2,
        "lifecycle_stage": "onboarding_phase",
        "engagement_trajectory": "strong_upward",
        "current_engagement": 0.8,
        "engagement_trend": "accelerating",
        "assigned_mentor": "Jordan",
        "integration_score": 82,
        "next_milestone": "independent_mentoring",
        "estimated_milestone_date": "2025-06-01"
      },
      {
        "member_id": "casey_2025",
        "tenure_months": 18,
        "lifecycle_stage": "established_member",
        "engagement_trajectory": "stable",
        "current_engagement": 0.65,
        "engagement_trend": "stable",
        "primary_role": "peer_mentor",
        "secondary_role": "group_facilitator",
        "value_recognition": 85,
        "satisfaction": 7.9
      },
      {
        "member_id": "morgan_2025",
        "tenure_months": 42,
        "lifecycle_stage": "veteran_member",
        "engagement_trajectory": "declining",
        "current_engagement": 0.35,
        "engagement_trend": "slowly_declining",
        "roles_held": ["co_founder", "advisor"],
        "churn_risk": "low",
        "concern": "Reduced availability due to life changes",
        "support_needed": "Flexible participation path for mentors with limited time"
      },
      {
        "member_id": "riley_2025",
        "tenure_months": 8,
        "lifecycle_stage": "established_member",
        "engagement_trajectory": "declining",
        "current_engagement": 0.25,
        "engagement_trend": "declining_sharply",
        "churn_risk": 78,
        "risk_factors": [
          "Participated regularly, now minimal",
          "Mentioned family time constraints",
          "No mentorship relationships formed",
          "Hasn't attended group event in 6 weeks"
        ],
        "intervention_recommended": true,
        "intervention_suggestion": "Outreach from core member to understand needs and find better fit"
      }
    ]
  }
}
```

### 5. Resource Coordination Engine

**Purpose**: Orchestrate shared access to time, skills, and goods across the community.

**Capabilities**:
- Skill inventory and matching (who has what skills, who needs them)
- Time availability calendars (when is everyone available)
- Goods sharing and lending (track shared items, return cycles)
- Labor exchange system (track time contributions, convert to value)
- Service bartering (trade skills without money)
- Capacity planning (can the community handle a project)
- Commitment tracking (who promised what, are they delivering)

**Key Metrics**:
- `resource_utilization_rate` (%): How much of available resources are in use
- `skill_match_rate` (%): % of skill requests matched
- `goods_circulation_rate` (%): How active is lending/sharing
- `labor_fair_exchange_score` (0-100): Are time exchanges fair
- `commitment_reliability` (%): % of promised contributions delivered

**Example Output**:
```json
{
  "community_id": "skill_share_network_2025",
  "resource_inventory": {
    "skills_available": [
      {
        "skill": "home_repair",
        "providers": 3,
        "total_hours_available": 120,
        "recent_requests": 8,
        "match_rate": 0.75,
        "average_response_time": "1.2 days"
      },
      {
        "skill": "financial_coaching",
        "providers": 2,
        "total_hours_available": 40,
        "recent_requests": 12,
        "match_rate": 0.33,
        "bottleneck": true,
        "recommendation": "Recruit additional financial coaches or create peer teaching"
      }
    ],
    "goods_sharing": {
      "items_in_circulation": 18,
      "active_borrowings": 7,
      "average_borrowing_duration": "14 days",
      "items_not_circulating": 11,
      "concern": "Items sitting unused - consider return to owners or donation"
    },
    "time_availability": {
      "weekday_evenings": "12 people available",
      "weekends": "8 people available",
      "peak_times": ["Wednesday 7pm", "Saturday afternoon"],
      "community_activities": [
        {
          "activity": "group_skill_share",
          "scheduled": "2025-04-02 Wednesday 7pm",
          "expected_attendance": 8
        }
      ]
    }
  },
  "labor_exchange": {
    "members_contributing": 24,
    "total_hours_tracked": 480,
    "exchange_rate": "$25/hour equivalent",
    "individual_balances": [
      {
        "member": "Jordan",
        "hours_contributed": 28,
        "hours_received": 12,
        "balance_in_hours": 16,
        "balance_in_value": 400,
        "status": "positive_contributor"
      }
    ]
  }
}
```

### 6. Community Growth & Evolution Engine

**Purpose**: Guide the community through growth phases and help it evolve in healthy ways.

**Capabilities**:
- Growth stage identification (small group, growing, established, maturing)
- Structure adequacy assessment (current structure supports current size?)
- Process scaling challenges (what breaks as we grow)
- Culture preservation (staying true to values as scale increases)
- Leadership succession planning (developing new leaders)
- Capability expansion (what new capabilities does the community need)
- Health checkup assessments (periodic deep dives on community vitality)

**Key Metrics**:
- `growth_stage`: Current phase of community evolution
- `growth_readiness` (0-100): Is community prepared for next phase
- `structure_adequacy` (0-100): Do current systems support current size
- `culture_health_score` (0-100): Are original values intact
- `leadership_bench_strength` (0-100): Quality of emerging leaders

**Example Output**:
```json
{
  "community_id": "neighborhood_association_2025",
  "growth_analysis": {
    "current_stage": "transition_to_established",
    "member_count": 87,
    "growth_rate": "15% annually",
    "stage_description": "Moving from intimate group to formal organization"
  },
  "structure_adequacy": {
    "overall_score": 62,
    "communications_system": {
      "score": 58,
      "description": "Email list works but getting unwieldy",
      "bottleneck": "No way to organize discussions by topic",
      "recommendation": "Implement forum/Slack by Q2 2025"
    },
    "decision_making": {
      "score": 78,
      "description": "Monthly meetings work, but attendance dropping",
      "bottleneck": "One-way information flow, limited participation",
      "recommendation": "Add online voting, async input options"
    },
    "member_support": {
      "score": 48,
      "description": "No formal onboarding for new members",
      "bottleneck": "New members unsure how to get involved",
      "recommendation": "Create onboarding buddy system"
    }
  },
  "culture_assessment": {
    "original_values": [
      "Neighborly support",
      "Environmental stewardship",
      "Inclusive of all ages",
      "Decision by consensus"
    ],
    "current_cultural_health": {
      "neighborly_support": "Strong - neighborhood response to crisis was heartwarming",
      "environmental_stewardship": "Weakening - fewer people participating in cleanups",
      "inclusive_of_all_ages": "Declining - older members less visible",
      "decision_by_consensus": "At risk - larger size making consensus harder"
    },
    "culture_preservation_actions": [
      "Explicitly remind community of original values quarterly",
      "Create 'values keeper' role to track cultural drift",
      "Implement feedback loops on culture health",
      "Develop mentorship of newer members by veterans"
    ]
  },
  "leadership_succession": {
    "current_leadership": 3,
    "emerging_leaders": 2,
    "succession_risk": "medium",
    "emerging_leader_1": {
      "name": "Alex",
      "strength_area": "Environmental initiatives",
      "development_needed": "Meeting facilitation skills",
      "mentorship_plan": "6-month shadowing with current leader Casey"
    }
  },
  "capability_expansion_needs": [
    {
      "capability": "Conflict resolution",
      "current": "informal handling",
      "needed_by": "Q3 2025",
      "reason": "Growing group = more interpersonal tensions"
    },
    {
      "capability": "Financial management",
      "current": "minimal",
      "needed_by": "Q2 2025",
      "reason": "Now collecting dues and managing shared resources"
    }
  ]
}
```

## Data Models

### Community
```python
class Community:
    community_id: str
    name: str
    created_date: datetime
    member_count: int
    founding_members: List[str]
    
    # Intelligence Scores
    group_health_score: int  # 0-100
    financial_equity_score: int  # 0-100
    decision_quality_score: int  # 0-100
    
    # Operational
    governance_model: str  # consensus, voting, democratic, hierarchical
    financial_model: str  # pooled, shared_expenses, individual
    decision_process: str  # async_voting, meetings, consensus_seeking
    
    def get_health_summary(self) -> HealthSummary:
        """Get overall community health assessment"""
    
    def get_recommendations(self) -> List[Recommendation]:
        """Get improvement recommendations based on scores"""
```

### Member
```python
class Member:
    member_id: str
    community_id: str
    name: str
    joined_date: datetime
    roles: List[str]
    
    # Engagement
    participation_rate: float  # 0-1
    contribution_hours: float  # total time contributed
    value_units_contributed: float  # normalized value across types
    
    # Status
    lifecycle_stage: str  # onboarding, established, veteran, at_risk
    engagement_trajectory: str  # improving, stable, declining
    churn_risk_score: int  # 0-100
    
    def get_contribution_breakdown(self) -> Dict[str, float]:
        """Get member's contribution by category (time, money, goods, skills)"""
    
    def get_engagement_analysis(self) -> EngagementAnalysis:
        """Detailed analysis of how member is engaging"""
```

### SharedExpense
```python
class SharedExpense:
    expense_id: str
    community_id: str
    paid_by: str  # member_id
    amount: float
    date: datetime
    category: str  # rent, utilities, groceries, supplies
    beneficiaries: List[BenefitRecord]
    split_method: str  # equal, proportional, consumption
    
    class BenefitRecord:
        member_id: str
        benefit_amount: float
        benefit_reason: str
    
    def calculate_fair_split(self, method: str) -> Dict[str, float]:
        """Recalculate splits based on different allocation methods"""
```

### Decision
```python
class Decision:
    decision_id: str
    community_id: str
    title: str
    decision_type: str  # quick, consensus, major
    
    # Process
    initiated_date: datetime
    decided_date: datetime
    deliberation_phases: List[DeliberationPhase]
    
    # Outcome
    votes: VoteRecord
    dissenting_views: List[str]
    final_decision: str
    
    # Retrospective
    implementation_status: str
    satisfaction_score: int  # 0-100 after implementation
    actual_outcome: str
    
    def calculate_quality_score(self) -> int:
        """Score decision based on inclusion, quality, and outcomes"""
```

### CommunityResource
```python
class CommunityResource:
    resource_id: str
    community_id: str
    resource_type: str  # skill, time, goods, money
    owner: str  # member_id
    
    # For skills
    skill_name: Optional[str]
    expertise_level: Optional[str]  # beginner, intermediate, expert
    available_hours: Optional[float]
    
    # For goods
    item_name: Optional[str]
    current_borrower: Optional[str]
    borrow_date: Optional[datetime]
    condition: Optional[str]
    
    def get_utilization_stats(self) -> UtilizationStats:
        """How much is this resource being used"""
```

## Integration Map

CommunityForge integrates with all ecosystem services, enabling coordinated community engagement:

```
CommunityForge (Community & Network Intelligence)
├─ ▶ SpendSense (Financial Intelligence)
│  ├─ Shared expense tracking and fair allocation
│  ├─ Community budgets and financial planning
│  ├─ Multi-person wealth coordination
│  └─ Household/community financial health
│
├─ ▶ HealthGuard (Health Intelligence)
│  ├─ Shared health goals (family fitness challenges)
│  ├─ Collective wellness initiatives
│  ├─ Group health data sharing (with privacy)
│  └─ Community mental health resource coordination
│
├─ ▶ FamilyHub (Family Coordination)
│  ├─ Family-level coordination and decision-making
│  ├─ Multi-generational consensus building
│  ├─ Shared family resources and chores
│  └─ Family conflict resolution tools
│
├─ ▶ CareerPath (Career Development)
│  ├─ Professional network intelligence
│  ├─ Peer mentorship coordination
│  ├─ Skill-sharing within professional community
│  └─ Collective career planning
│
├─ ▶ HomeBase (Home Intelligence)
│  ├─ Shared home/cooperative intelligence
│  ├─ Multi-resident coordination
│  ├─ Shared appliance/equipment scheduling
│  └─ Home maintenance task coordination
│
├─ ▶ SkillForge (Learning Platform)
│  ├─ Group learning cohorts
│  ├─ Peer teaching and mentorship
│  ├─ Skill-share events
│  └─ Collective learning goals
│
├─ ▶ MindBridge (Mental Wellness)
│  ├─ Support group coordination
│  ├─ Peer counseling networks
│  ├─ Collective resilience building
│  └─ Shared wellness practices
│
└─ ▶ Guardian (Privacy & Security)
   ├─ Group data sharing governance
   ├─ Collective privacy policies
   ├─ Shared account security
   └─ Family member permission management

External Integrations:
├─ Calendar Services (Availability coordination)
├─ Payment Services (Shared expense settlement)
├─ Communication Platforms (Group coordination)
└─ Project Management Tools (Resource tracking)
```

## User Coaching Examples

### Example 1: Starting a Community

```
SCENARIO: Jordan wants to start a neighborhood skill-sharing community

COACHING:

Step 1 - Define Purpose & Values
CommunityForge guides: "What problem does this community solve?"
Options:
- Skill sharing (we have skills to give each other)
- Economic cooperation (reduce costs through sharing)
- Social connection (combat isolation)
- Environmental (shared resource stewardship)
- All of the above

Jordan selects: Skill sharing + social connection

Step 2 - Determine Initial Size & Structure
CommunityForge recommends: "Start small (8-20 people) for early trust building"
Options for governance:
- Consensus (everyone gets a say, slower decisions)
- Rotating leadership (share power over time)
- Core team coordination (small leadership group)

Recommendation: Start with consensus for first year, add structure if grows

Step 3 - Identify Founding Members
CommunityForge helps: "Who shares these values?"
- Neighbors you trust
- People who've expressed interest
- Mix of skills and personalities
- Geographic proximity (easier to meet)

Launch plan:
- Invite 12 neighbors (expect 8 to join)
- Plan first in-person gathering
- Set monthly meeting rhythm

Step 4 - Design Initial Agreements
CommunityForge provides templates for:
- Community values document
- Decision-making process
- Skill-sharing guidelines (etiquette, confidentiality)
- Conflict resolution approach
- Resource sharing (if doing goods exchange)

Step 5 - Launch Communication
Options:
- Email list (simple, everyone has email)
- WhatsApp group (real-time coordination)
- Forum (organized by topic)
- Combination (email for decisions, group for chat)

CommunityForge recommendation: Email for decisions, WhatsApp for casual chat
(Upgrade to forum later if becomes unwieldy)

Step 6 - First Gathering Agenda
20:00 - Welcome & Icebreaker (15 min)
20:15 - Share why you joined this community (30 min)
20:45 - Skill inventory (what skills do we have?) (30 min)
21:15 - First skill exchange (someone teaches quick 15-min skill) (15 min)
21:30 - Wrap-up & next steps (15 min)

Expected outcome: People feel connected, see immediate value

Next steps:
- Follow up within 2 days with photo + notes from meeting
- Schedule next gathering in 2 weeks
- Have members share skill descriptions
- Facilitate first exchanges
```

### Example 2: Fair Shared Expense Management

```
SCENARIO: Four roommates need to split household expenses fairly

COACHING:

Current Situation:
- Jordan: $120K salary
- Casey: $85K salary
- Morgan: $65K salary
- Riley: $50K salary

Monthly shared expenses:
- Rent: $2,000 (housing benefit equal to everyone)
- Utilities: $300 (usage tracked)
- Groceries: $400 (consumption tracked)
- Supplies: $150 (benefit roughly equal)

Fair Allocation Plan (Income-proportional for housing, consumption-based for goods):

Rent ($2,000):
Method: Proportional to income (everyone needs housing equally, but can afford different amounts)
Total income: $320,000
- Jordan: 37.5% × $2,000 = $750
- Casey: 26.6% × $2,000 = $532
- Morgan: 20.3% × $2,000 = $406
- Riley: 15.6% × $2,000 = $312

Utilities ($300):
Method: Consumption tracking (smart meter shows who uses most)
Last month usage: Jordan 35%, Casey 30%, Morgan 20%, Riley 15%
- Jordan: 35% × $300 = $105
- Casey: 30% × $300 = $90
- Morgan: 20% × $300 = $60
- Riley: 15% × $300 = $45

Groceries ($400):
Method: Consumption tracking (track who eats what)
Actual consumption from shared groceries: Jordan 40%, Casey 35%, Morgan 15%, Riley 10%
- Jordan: 40% × $400 = $160
- Casey: 35% × $400 = $140
- Morgan: 15% × $400 = $60
- Riley: 10% × $400 = $40

Supplies ($150):
Method: Equal benefit (toilet paper, cleaning supplies benefit everyone)
- Jordan: 25% × $150 = $37.50
- Casey: 25% × $150 = $37.50
- Morgan: 25% × $150 = $37.50
- Riley: 25% × $150 = $37.50

Total Fair Split (March 2025):
- Jordan should pay: $750 + $105 + $160 + $37.50 = $1,052.50
- Casey should pay: $532 + $90 + $140 + $37.50 = $799.50
- Morgan should pay: $406 + $60 + $60 + $37.50 = $563.50
- Riley should pay: $312 + $45 + $40 + $37.50 = $434.50

Actual Payments (Credit card on file):
- Jordan paid: $1,000 (usually covers rent + utilities)
- Casey paid: $800
- Morgan paid: $600
- Riley paid: $650

Rebalancing (who owes whom):
- Jordan owes: -$52.50 (Casey or Morgan can cover)
- Casey owes: +$0.50 (essentially even)
- Morgan owes: +$36.50 (needs reimbursement)
- Riley owes: +$215.50 (paid too much, gets refund)

CommunityForge calculates optimal payment flows:
1. Riley → Jordan: $215.50 (pays back overpayment)
   New split: Jordan $1,052.50, Casey $799.50, Morgan $563.50, Riley $434.50
2. Morgan gets $36.50 from Jordan's overpayment
   Final: All settled

Implementation in CommunityForge:
- Mark Riley's large payment as intended for future months
- Schedule automatic rebalancing monthly
- Set monthly reminder: "Review shared expenses and rebalance"

Conflict Prevention:
✓ Everyone understands fairness methodology
✓ Usage is transparent and trackable
✓ No surprise bills or resentment
✓ Quick, automated settlements
✓ Income differences acknowledged fairly
```

### Example 3: Group Decision-Making Process

```
SCENARIO: Neighborhood association deciding whether to install a community garden

COACHING:

Decision Type: MAJOR DECISION
(Affects budget, shared space, long-term commitment)

Recommended Process: Structured Consensus (14-day deliberation)

Day 1 - Information Sharing
Goal: Everyone has the facts
Activities:
- Share garden proposal details (cost, maintenance, timeline)
- Show photos of proposed location
- Share example budgets from similar gardens
- Discuss benefits (food, community, environmental)
- Discuss costs (soil, tools, water, maintenance time)

Output: Everyone has same factual baseline

Day 2-3 - Perspective Mapping
Goal: Understand different viewpoints
Discussion prompts:
- "What excites you about this idea?"
- "What concerns do you have?"
- "Who might this benefit most?"
- "Who might face challenges?"

CommunityForge captures:
- Excited people: 12 members
- Concerned people: 8 members
- On the fence: 5 members

Key concerns identified:
- "I'm not interested in gardening but it would be nice to see"
- "I worry about water usage in drought"
- "Maintenance might become my responsibility"
- "What if it fails? We've wasted money"
- "I love this idea and want to help"

Day 4-6 - Solution Generation
Goal: Address concerns creatively
Solutions proposed:
1. "Start small (2 beds) to test, expand if successful"
2. "Create rotating maintenance schedule so burden shared"
3. "Use drip irrigation to minimize water"
4. "Budget carefully for failure - accept some waste"
5. "Combine with educational program (teach gardening)"

Poll: Which solutions appeal to concerned folks?
- Solution 1 (start small): 6 of 8 concerned members like it
- Solution 2 (rotating care): 7 of 8 like it
- Solution 3 (water efficiency): 8 of 8 support it

Day 7-10 - Consensus Seeking
Revised proposal (addressing concerns):
"Start with 4 community garden beds, rotating maintenance schedule,
drip irrigation, 1-year trial period, then decide to expand or stop"

Poll responses:
- Fully support: 18 members
- Support with concerns: 5 members
- Opposed: 2 members
- Abstain: 0 members

CommunityForge consensus strength: 92 (very high)

Dissenting Views (captured for future):
Member #1: "I still think this is water-wasting even with drip irrigation"
Response: Garden will use less water than current lawn watering

Member #2: "Who decides what we grow? What if it's weird vegetables?"
Response: Gardeners decide by consensus, community gets share of harvest

DECISION MADE: Garden approved with conditions
- Start date: April 2025
- Maintenance rotation: Weekly team assignments
- Water: Drip irrigation system
- Budget: $800 for setup
- Review: December 2025 to decide future

Follow-up Process:
✓ Communicate decision clearly to all members
✓ Thank people who engaged constructively
✓ Acknowledge concerns (even from opposed members)
✓ Next steps (gardeners meet to plan, setup crew forms)

6 Months Later - Retrospective:
"Did this decision work out?"
- Garden thriving: Yes
- Community more connected: Yes
- Water usage manageable: Yes
- Maintenance sustainable: Mostly (some volunteers worn out)
- Original opposed members participating: One is now a regular gardener

Learning: "Next time, plan for volunteer burnout earlier"
```

### Example 4: Community Growing & Structure Transition

```
SCENARIO: 30-person community growing to 75 members - systems breaking down

COACHING:

Signs the Community is Outgrowing Its Structure:

Current System:
- All communication via email list
- Monthly all-hands meetings
- Informal volunteer coordination
- Ad-hoc decision making

Problems emerging:
- Email list has 200+ messages/month (overwhelm)
- Meeting attendance dropping (from 85% to 45%)
- Volunteers unclear on roles (conflicts/duplicated work)
- Decisions feel rushed (no time for deliberation)
- New members don't know how to get involved
- Informal culture getting lost

CommunityForge Assessment:
Structure adequacy score: 42 (needs upgrade)

Recommended Transition Plan (Phased over 4 months):

Phase 1 (Month 1): Communication Structure
Current: Email list chaos
Issue: No way to organize by topic, people miss important info

Solution: Implement Slack/Discord
- #announcements (community-wide info)
- #decisions (voting on proposals)
- #introductions (new members meet community)
- #gardening #social #finances etc. (topic-based channels)
- #volunteer-coordination (who's doing what)

Benefits:
- Searchable, organized by topic
- Threading prevents long discussions derailing main flow
- New members can lurk and understand culture
- Real-time coordination possible

Phase 2 (Month 2): Governance Structure
Current: All decisions informal
Issue: No process, feels chaotic, people don't trust it's fair

Solution: Establish clear decision types
- Quick decisions (respond in 2 days, async voting)
- Consensus decisions (respond in 5 days, structured discussion)
- Major decisions (respond in 10 days, multiple deliberation phases)

Examples:
- "Which day for potluck?" = Quick decision
- "How much should we spend on community tool kit?" = Consensus decision
- "Should we formalize our community as nonprofit?" = Major decision

Phase 3 (Month 2-3): Leadership Development
Current: Everyone relies on 2-3 volunteers
Issue: Volunteer burnout, no succession plan

Solution: Create distributed leadership model
- Core team: 5 people rotating leadership roles
- Leads: One lead for each major function (communications, events, finances, facilities)
- Volunteers: 15-20 people doing specific tasks

Example new structure:
- Communications Lead (Casey)
- Events Lead (Morgan)
- Finance Lead (Jordan)
- Facilities Lead (Riley)
- Member Engagement Lead (Alex)

Each lead has 2-3 volunteers supporting them

Phase 4 (Month 3-4): Onboarding
Current: New members dropped into chaos
Issue: They don't know what the community is or how to contribute

Solution: Formal onboarding process
- Welcome email with community story and values
- 30-min video tour of how community works
- Buddy system (assign established member as guide)
- New member meetup monthly
- Clear path to contribution (try this first → explore these → take on role)

Implementation timeline:
Week 1: Announce the transition, explain why
Week 2: Set up Slack, invite everyone to new channels
Week 3: Run first test decision in new structure
Week 4: Elect core team + leads
Week 5-8: Establish and refine all systems
Week 9+: Monitor and adjust

Expected outcome:
- Communication clarity: 75% improvement
- Member satisfaction: +20 points
- Volunteer sustainability: +40% (better distributed)
- Community culture preserved: Yes (with intentional reinforcement)
```

## MVP Feature Set

### Phase 1 (Weeks 1-4): Foundation
- [ ] Community dashboard with basic health score
- [ ] Member roster and basic profiles
- [ ] Simple shared expense tracker (who paid, who owes)
- [ ] Discussion/communication board
- [ ] Basic engagement tracking (participation percentage)
- [ ] Monthly meeting notes template

### Phase 2 (Weeks 5-8): Intelligence
- [ ] Group dynamics analysis (who participates, engagement patterns)
- [ ] Fair expense rebalancing calculations
- [ ] Decision logging and tracking
- [ ] Member lifecycle stage identification
- [ ] Skill inventory and matching
- [ ] Satisfaction surveys and sentiment tracking

### Phase 3 (Weeks 9-12): Coaching & Workflows
- [ ] Guided workflows (start community, fair splits, make decisions)
- [ ] Breach detection alerts (member at risk of churn)
- [ ] Permission management and role assignment
- [ ] Consensus-building tools (structured deliberation)
- [ ] Automated rebalancing recommendations
- [ ] New member onboarding paths

### Phase 4 (Weeks 13+): Advanced Intelligence
- [ ] Churn risk prediction and retention recommendations
- [ ] Growth readiness assessment and scaling guidance
- [ ] Culture health tracking (values preservation as scale changes)
- [ ] Leadership succession planning
- [ ] Conflict resolution support tools
- [ ] Long-term community health trends and learning

## Ethical Considerations

### Community Autonomy
- CommunityForge informs but doesn't control community decisions
- Communities decide their own governance, not CommunityForge
- Intelligence engines provide data, community interprets it
- Guard against imposing external values on community culture

### Financial Fairness
- Splitting systems are transparent, never hidden
- Communities choose allocation methods (equal, proportional, consumption)
- Income data (if used) handled with extreme care
- Never create situations where inequality is obscured

### Power Dynamics
- Actively work to amplify quiet voices, not reinforce dominant ones
- Highlight when decisions exclude people or perspectives
- Recommend mechanisms to bring in diverse views
- Warn when small groups are making decisions for whole community

### Privacy Within Community
- Just because you're in a community doesn't mean all your data is shared
- Clear boundaries on who sees what information
- Ability to opt out of certain data sharing while staying in community
- Child safety and vulnerable member protections

### Scale Ethics
- Small communities operate on trust and informal structures
- As size grows, more formal systems needed (but at what cost?)
- Document when culture shifts with scale
- Provide tools to intentionally preserve culture while scaling

---

**Status**: Ready for integration
**Data Classification**: Community-sensitive - Requires community consent for data sharing
**Access Control**: Community members only, shared at member discretion, admin oversight
**Update Cycle**: Real-time (engagement), Daily (expense tracking), Weekly (health assessment), Monthly (growth analysis)
