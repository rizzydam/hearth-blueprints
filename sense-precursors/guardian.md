> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: guardian-dev
description: "Personal data protection intelligence. Track what data you've shared with whom, monitor for breaches, manage permissions across services, password health scoring, privacy policy analysis"
---

# Guardian: Privacy & Security Intelligence App

Guardian is the personal data protection hub for the SpendSense ecosystem. It provides real-time visibility into data exposure, intelligent breach monitoring, permission management across all connected services, and proactive security hardening recommendations.

## Core Philosophy

Privacy is a fundamental right, not a trade-off. Guardian operates on the principle that users should have complete visibility and control over their personal data, understand exactly what they're sharing, why it matters, and what risks exist. The system emphasizes:

- **Radical Transparency**: Every data point, permission, and exposure is visible and explainable
- **User Empowerment**: Easy controls for revoking access, managing permissions, and exercising data rights
- **Proactive Defense**: Continuous monitoring for breaches, weak credentials, and suspicious access patterns
- **Privacy-First Architecture**: Minimal data collection, strong encryption, secure processing

## Intelligence Engines

### 1. Data Exposure Mapper Engine

**Purpose**: Comprehensive inventory of personal data shared across all services and platforms.

**Capabilities**:
- Automatic discovery of connected services (OAuth integrations, API connections)
- Classification of shared data categories (PII, financial, health, behavioral, location)
- Permission scope analysis (read-only vs read-write, data retention periods)
- Sensitive data detector (SSNs, credit card patterns, authentication tokens)
- Data sharing visualization (who has what, for how long, with what access level)

**Key Metrics**:
- `exposure_score` (0-100): Overall data exposure across ecosystem (weighted by sensitivity)
- `data_categories_exposed`: Count and categories of data types shared
- `permission_breadth`: Number of services with access vs user comfort threshold
- `dormant_permissions`: Granted access not used in 90+ days

**Example Output**:
```json
{
  "exposure_score": 42,
  "data_inventory": [
    {
      "service": "SpendSense",
      "permissions": ["financial_transactions", "budget_data", "investment_history"],
      "shared_on": "2025-06-15",
      "retention_period": "indefinite",
      "access_level": "read-write",
      "risk_level": "medium"
    },
    {
      "service": "HealthGuard",
      "permissions": ["health_records", "medication_list", "vital_signs"],
      "shared_on": "2025-08-20",
      "retention_period": "3 years",
      "access_level": "read-only",
      "risk_level": "high"
    }
  ],
  "dormant_permissions": [
    {
      "service": "OldPhotoApp",
      "last_accessed": "2024-11-03",
      "permissions": ["photo_library", "location_history"],
      "recommendation": "revoke"
    }
  ]
}
```

### 2. Breach Detection & Intelligence Engine

**Purpose**: Real-time monitoring for data breaches affecting user accounts and proactive breach risk assessment.

**Capabilities**:
- Integration with breach databases (Have I Been Pwned, breach aggregators)
- Continuous credential monitoring across compromised databases
- Service vulnerability tracking (CVE monitoring for known services)
- Breach impact simulation (which of my accounts could be affected by this breach)
- Historical breach timeline (showing user's exposure history)
- Risk propagation modeling (if Service A was breached, what other accounts are at risk)

**Key Metrics**:
- `accounts_at_risk`: Count of accounts with credentials in known breaches
- `exposed_account_severity`: Severity score based on data sensitivity
- `vulnerability_surface`: Count of known CVEs in connected services
- `breach_response_time`: Hours since breach disclosure to user action
- `credential_reuse_factor`: % of passwords reused across accounts

**Example Output**:
```json
{
  "accounts_at_risk": 2,
  "risk_alert": "high",
  "affected_accounts": [
    {
      "service": "OldPhotoApp",
      "breach_date": "2024-09-15",
      "credentials_exposed": ["email", "password_hash"],
      "data_exposed": ["profile_info", "photos", "metadata"],
      "affected_count": "42M users",
      "breach_source": "SQL injection",
      "risk_to_user": "high",
      "action_required": "change_password",
      "related_accounts": ["OldPhotoApp", "SharedPhotoService"]
    }
  ],
  "proactive_risks": [
    {
      "service": "ExpressPayments",
      "vulnerability": "CVE-2025-8847",
      "severity": "critical",
      "affected_versions": ["2.1.0-2.3.2"],
      "user_version": "2.2.1",
      "patch_available": true,
      "action": "notify_provider"
    }
  ]
}
```

### 3. Permission Intelligence Engine

**Purpose**: Granular permission management with intelligent recommendations for access control.

**Capabilities**:
- Scope-level permission analysis (what can each service actually do)
- Permission justification engine (why does this service need this access)
- Least-privilege recommendation (reduce permissions safely)
- Consent tracking (when permissions were granted, by whom, under what circumstances)
- Permission consequence simulation (what breaks if I revoke this)
- Dormant permission detection and safe revocation recommendations

**Key Metrics**:
- `permission_drift`: How much actual access exceeds what's needed
- `privilege_surface`: Sum of all permission scopes across services
- `least_privilege_gap`: How far current permissions are from minimum necessary
- `consent_freshness`: How recent are permission grants (stale consent)

**Example Output**:
```json
{
  "services": [
    {
      "service": "HealthGuard",
      "permissions": [
        {
          "scope": "health_records:read",
          "justification": "Display vital signs dashboard",
          "granted": "2025-08-20",
          "necessity": "critical",
          "actual_usage": "daily"
        },
        {
          "scope": "location:continuous",
          "justification": "Detect sedentary patterns",
          "granted": "2025-08-20",
          "necessity": "optional",
          "actual_usage": "weekly",
          "recommendation": "reduce_to_on_demand"
        },
        {
          "scope": "contacts:read",
          "justification": "Emergency contacts",
          "granted": "2025-08-20",
          "necessity": "high",
          "actual_usage": "never",
          "recommendation": "revoke_safely",
          "impact": "loses emergency contact auto-fill"
        }
      ],
      "privilege_score": 68,
      "optimization_potential": 22
    }
  ]
}
```

### 4. Password Health Scoring Engine

**Purpose**: Comprehensive password security assessment and strength tracking.

**Capabilities**:
- Password strength analysis (entropy, patterns, dictionary words, common substitutions)
- Reuse detection (identifying same password across multiple accounts)
- Age tracking (when was each password last changed)
- Compromise detection (checking against known breached passwords)
- Multi-factor authentication (MFA) status tracking
- Recovery method validation (email/phone up-to-date and verified)
- Passwordless authentication readiness assessment

**Key Metrics**:
- `password_health_score` (0-100): Overall password security
- `compromised_passwords`: Count of passwords found in breaches
- `reused_passwords`: Count of duplicate passwords across accounts
- `average_password_age`: Days since last change
- `mfa_coverage`: % of accounts with MFA enabled
- `recovery_method_completeness`: Validity and freshness of recovery options

**Example Output**:
```json
{
  "password_health_score": 64,
  "risk_flags": [
    {
      "account": "shopping.example.com",
      "issue": "compromised",
      "risk": "critical",
      "last_breach": "2024-06-15",
      "password_age": 287,
      "action": "change_immediately",
      "mfa_enabled": false,
      "recovery_methods": ["email"]
    },
    {
      "account": "github.com",
      "issue": "reused",
      "risk": "high",
      "reused_with": ["gitlab.com", "bitbucket.org"],
      "password_age": 180,
      "action": "make_unique",
      "mfa_enabled": true,
      "recovery_methods": ["email", "sms"]
    }
  ],
  "mfa_coverage": 45,
  "mfa_recommendations": {
    "add_to": ["shopping.example.com", "mybank.example.com", "mail.example.com"],
    "upgrade_to": ["totp", "security_key"]
  }
}
```

### 5. Privacy Policy Analysis Engine

**Purpose**: Automated analysis of privacy policies and terms of service to extract key data practices and risks.

**Capabilities**:
- Automated privacy policy extraction and summarization
- Key clause identification (data retention, selling/sharing practices, user rights)
- Risk assessment from policy language (dark patterns, aggressive practices)
- Policy change detection (monitoring for unfavorable updates)
- Industry practice comparison (is this normal for this industry)
- User rights extraction (right to deletion, portability, opt-out mechanisms)
- Plain-language translation of legal language

**Key Metrics**:
- `policy_risk_score` (0-100): Overall privacy risk from terms
- `dark_pattern_count`: Detected deceptive practices
- `data_practices_score`: How aggressively service collects/uses data
- `user_rights_completeness`: Availability of opt-out, deletion, portability rights
- `policy_freshness`: When was policy last updated

**Example Output**:
```json
{
  "service": "HealthGuard",
  "policy_risk_score": 28,
  "policy_review_date": "2025-11-15",
  "key_findings": {
    "data_retention": {
      "summary": "Deletes health records 7 years after account closure",
      "risk_level": "low"
    },
    "data_sharing": {
      "summary": "Only shares with healthcare providers you authorize",
      "exceptions": ["Legal compliance", "Court orders"],
      "risk_level": "low"
    },
    "dark_patterns": [],
    "user_rights": {
      "deletion": "Full account deletion within 30 days",
      "portability": "Export all data in standard format",
      "opt_out": "Disable marketing emails, analytics tracking",
      "completeness_score": 95
    }
  },
  "policy_changes": {
    "last_updated": "2025-06-01",
    "changes_since_review": [
      {
        "date": "2025-09-15",
        "change": "Added use of AI for pattern detection",
        "risk_level": "medium",
        "notification": "User not notified"
      }
    ]
  }
}
```

### 6. Security Posture Hardening Engine

**Purpose**: Proactive recommendations for improving overall security posture across all accounts and platforms.

**Capabilities**:
- Security best practice recommendations (grouped by priority and effort)
- Account recovery setup validation (are all accounts properly recoverable)
- Device security assessment (connected devices, security patches)
- Session management review (active sessions, suspicious locations)
- Two-factor authentication readiness analysis
- Phishing risk assessment based on user behavior
- Security awareness scoring and training recommendations

**Key Metrics**:
- `security_posture_score` (0-100): Overall security readiness
- `critical_actions_pending`: Count of high-priority security improvements needed
- `average_implementation_time`: Estimated time to implement all recommendations
- `phishing_vulnerability_score`: Likelihood of successful phishing given user behavior
- `incident_preparedness`: Readiness to respond to security incidents

**Example Output**:
```json
{
  "security_posture_score": 72,
  "implementation_summary": {
    "quick_wins": ["Enable MFA on Email", "Update phone number"],
    "estimated_hours": 3,
    "critical_actions": 2,
    "recommended_actions": 8
  },
  "action_priorities": [
    {
      "priority": 1,
      "action": "Enable MFA on Email",
      "importance": "critical",
      "risk_if_skipped": "Account takeover could compromise all services",
      "implementation_time": "5 minutes",
      "resources": ["step-by-step guide", "recovery code storage"]
    },
    {
      "priority": 2,
      "action": "Update phone recovery method",
      "importance": "critical",
      "risk_if_skipped": "Cannot recover account if email compromised",
      "implementation_time": "2 minutes",
      "resources": ["verify phone"]
    },
    {
      "priority": 3,
      "action": "Review active sessions",
      "importance": "high",
      "risk_if_skipped": "Compromised device has ongoing access",
      "implementation_time": "10 minutes",
      "resources": ["session review tool"]
    }
  ],
  "phishing_analysis": {
    "user_vulnerability": "medium",
    "recent_suspicious_emails": 3,
    "training_recommendations": ["Phishing identification", "Social engineering tactics"]
  }
}
```

## Data Models

### PrivacyProfile
```python
class PrivacyProfile:
    user_id: str
    exposure_score: int  # 0-100
    password_health_score: int  # 0-100
    security_posture_score: int  # 0-100
    overall_privacy_confidence: int  # 0-100
    last_assessment: datetime
    
    # Core inventories
    connected_services: List[ConnectedService]
    compromised_accounts: List[CompromisedAccount]
    permission_inventory: List[PermissionScope]
    password_assessments: List[PasswordAssessment]
    
    def get_risk_summary(self) -> RiskSummary:
        """Compute overall privacy risk summary"""
    
    def get_critical_actions(self) -> List[SecurityAction]:
        """Get high-priority security improvements"""
```

### DataExposure
```python
class DataExposure:
    exposure_id: str
    user_id: str
    service_name: str
    data_category: str  # PII, financial, health, behavioral, location
    shared_date: datetime
    retention_period: Optional[str]
    access_level: str  # read-only, read-write, delete
    sensitivity_score: int  # 0-100
    
    def get_risk_factors(self) -> List[RiskFactor]:
        """Identify risk factors for this exposure"""
    
    def get_breach_impact(self, breach: BreachEvent) -> BreachImpact:
        """Calculate impact of a breach on this exposure"""
```

### BreachEvent
```python
class BreachEvent:
    breach_id: str
    service_name: str
    breach_date: datetime
    disclosure_date: datetime
    credentials_exposed: List[str]  # password_hash, email, ssn, etc
    affected_count: int
    breach_source: str  # SQL injection, phishing, insider, etc
    confirmed: bool
    
    def affects_user(self, user_profile: PrivacyProfile) -> bool:
        """Check if user's accounts are affected"""
    
    def get_affected_accounts(self, user_id: str) -> List[AffectedAccount]:
        """Get specific user accounts affected"""
```

### PermissionScope
```python
class PermissionScope:
    permission_id: str
    user_id: str
    service_name: str
    scope: str  # calendar:read, location:continuous, contacts:read
    granted_date: datetime
    justification: str
    necessity_level: str  # critical, high, medium, optional, unnecessary
    actual_usage_frequency: str  # never, rarely, occasionally, frequently, daily
    
    def get_optimization(self) -> PermissionOptimization:
        """Get recommendation to reduce privilege"""
    
    def simulate_revocation(self) -> RevocationImpact:
        """What breaks if this permission is revoked"""
```

### PasswordAssessment
```python
class PasswordAssessment:
    assessment_id: str
    user_id: str
    service_name: str
    password_strength: int  # 0-100
    entropy_bits: float
    compromise_status: str  # safe, compromised, weak, reused
    last_changed: datetime
    age_days: int
    mfa_enabled: bool
    recovery_methods: List[str]  # email, sms, security_key
    
    def get_improvement_plan(self) -> PasswordImprovementPlan:
        """Get specific steps to improve password security"""
```

## Integration Map

Guardian integrates with all ecosystem services to provide comprehensive data protection:

```
Guardian (Privacy & Security Intelligence)
├─ ▶ SpendSense (Financial Intelligence)
│  ├─ Monitors: Financial data exposure, transaction history access
│  ├─ Protects: Investment accounts, bank connections
│  └─ Alerts: Unusual financial access patterns
│
├─ ▶ HealthGuard (Health Intelligence)
│  ├─ Monitors: Health records exposure, medication data access
│  ├─ Protects: Medical records, genetic data, mental health info
│  └─ Alerts: Unauthorized health data sharing
│
├─ ▶ FamilyHub (Family Coordination)
│  ├─ Monitors: Family data exposure, child location tracking
│  ├─ Protects: Family member privacy, parental controls
│  └─ Alerts: Unauthorized family data sharing
│
├─ ▶ CareerPath (Career Development)
│  ├─ Monitors: LinkedIn exposure, resume distribution
│  ├─ Protects: Professional identity, salary information
│  └─ Alerts: Unexpected professional data sharing
│
├─ ▶ HomeBase (Home Intelligence)
│  ├─ Monitors: Home automation data, security system access
│  ├─ Protects: Smart home credentials, security camera feeds
│  └─ Alerts: Unauthorized home access
│
├─ ▶ SkillForge (Learning Platform)
│  ├─ Monitors: Learning history, skill assessments
│  ├─ Protects: Educational records, learning preferences
│  └─ Alerts: Unexpected skill data collection
│
└─ ▶ MindBridge (Mental Wellness)
   ├─ Monitors: Therapy notes, mood data
   ├─ Protects: Mental health confidentiality
   └─ Alerts: Unauthorized mental health data access

External Integrations:
├─ Have I Been Pwned (Breach monitoring)
├─ CVE Databases (Vulnerability tracking)
├─ SSL Labs (Certificate validation)
└─ Policy Archive Services (Privacy policy monitoring)
```

## User Coaching Examples

### Example 1: Breach Response Workflow

```
SCENARIO: User discovers they were in a LinkedIn data breach

COACHING:

Step 1 - Assess Your Exposure
Guardian alerts: "Your LinkedIn credentials are in a known breach (Aug 2024, 750M users)
⚠️ Your password has been found in breach databases
⚠️ This password is reused on 3 other accounts (GitLab, GitHub, Bitbucket)
✓ Your email was in the breach, but LinkedIn uses bcrypt (harder to crack)

Exposure Assessment:
- LinkedIn data at risk: Email, password hash, profile name
- Reuse factor: 3 accounts vulnerable if password cracked
- Breach age: 178 days (older breaches less likely to be actively exploited)

Step 2 - Prioritize Actions
Priority 1 (Do immediately - 5 minutes):
- Change LinkedIn password
- Change passwords on 3 services that reuse it (GitHub, GitLab, Bitbucket)
- Check if any unusual login activity

Priority 2 (Do today - 10 minutes):
- Enable MFA on all 4 accounts (if not already)
- Add recovery phone to LinkedIn (currently only has email)

Priority 3 (Do this week - 20 minutes):
- Implement password manager to prevent reuse in future
- Update any API tokens that use these services

Step 3 - Execute Changes
[Show step-by-step for changing password on LinkedIn]
[Show step-by-step for enabling MFA with authenticator app]
[Offer password generator for new unique passwords]

Step 4 - Verification
✓ LinkedIn password changed
✓ GitHub password changed and unique
✓ GitLab password changed and unique
✓ Bitbucket password changed and unique
✓ MFA enabled on all 4 accounts
✓ Recovery phone verified

Final Status:
- Your password reuse risk dropped from HIGH to LOW
- Your GitHub/GitLab accounts are now no longer at risk from LinkedIn breach
- You've reduced your overall security vulnerability by 40%
```

### Example 2: Permission Optimization

```
SCENARIO: User wants to understand and reduce data sharing with health app

COACHING:

Current State:
HealthGuard has 8 permission scopes:
1. ✓ health_records:read (CRITICAL) - Used daily for vital signs dashboard
2. ✓ medications:read (CRITICAL) - Used daily for medication reminders
3. ✓ doctors:read (HIGH) - Used weekly for doctor contact list
4. ✗ location:continuous (OPTIONAL) - Used weekly for sedentary detection
5. ✗ calendar:read (MEDIUM) - Used monthly for appointment mapping
6. ✗ contacts:read (HIGH) - Used never (was for emergency contacts, but now in phone)
7. ✗ photos:read (LOW) - Used never (was for health journal photos)
8. ✗ device:full_control (UNNECESSARY) - Used never (old permission, service doesn't use)

Safety Analysis:
Guardian simulates what breaks if you reduce permissions:

Remove location:continuous
↓ (Impact: Medium)
- Sedentary pattern detection disabled
- Activity reminders may not work
- Everything else continues to work

Remove contacts:read
↓ (Impact: Minimal)
- Emergency contact auto-fill disabled
- But: Emergency contacts are already in native phone contacts
- Workaround: Manual entry (30 seconds in emergency)

Remove photos:read & device:full_control
↓ (Impact: None detected)
- These scopes are not used at all
- Removing has zero impact

Optimization Plan:
Step 1: Reduce location to on-demand
- Service still has location access when user explicitly grants it
- But not continuous background tracking
- Estimated impact: Maintains 95% functionality, reduces privacy exposure 60%

Step 2: Revoke contacts:read
- Service loses emergency contact auto-fill
- User can manually enter in emergency, or add to native phone contacts
- Estimated impact: Minimal functionality loss, reduces exposure 30%

Step 3: Revoke photos:read & device:full_control
- These are unused, revocation has zero impact
- Reduces exposure 15%

Total Impact:
Before optimization: HealthGuard has 8 permission scopes
After optimization: HealthGuard has 3 permission scopes (critical operations only)
- Privacy exposure reduction: 67%
- Functionality retention: 97%
- Implementation time: 8 minutes
```

### Example 3: Password Health Improvement

```
SCENARIO: User reviews password health dashboard and wants to improve their score

COACHING:

Current Passwords Dashboard:
Score: 64/100 (Needs improvement)

Critical Issues (4):
1. 🔴 Amazon password compromised (in 2024 breach)
   Age: 287 days | MFA: Disabled | Reused: No
   Action: Change immediately (5 min) + Enable MFA (5 min)

2. 🔴 GitHub password reused across 3 accounts
   Age: 180 days | MFA: Enabled | Reused: GitLab, Bitbucket
   Action: Make unique (10 min per account)

3. 🟡 Primary bank password weak (12 characters, common pattern)
   Age: 120 days | MFA: Enabled | Recovery: Email only
   Action: Strengthen (5 min) + Add phone recovery (2 min)

4. 🟡 Email password 347 days old
   Age: 347 days | MFA: Enabled | Recovery: Phone, Email
   Action: Refresh (5 min)

Quick Wins (Complete in order):
1. Change Amazon password [5 min]
   - Guardian generates secure password (24 chars, random)
   - Provides step-by-step login + change process
   - Stores in password manager (if enabled)

2. Enable MFA on Amazon [5 min]
   - Offers choice: Authenticator app (TOTP) vs SMS
   - Recommends: TOTP (more secure)
   - Walks through setup with QR code

3. Unique GitHub password [5 min]
   - Guardian detects reuse
   - Generates unique password
   - Step-by-step change on GitHub
   - Notifies: "Also change on GitLab and Bitbucket"

4. Strengthen BofA password [5 min]
   - Analyze current: "BankAmerica2024!" is weak
   - Why weak: Dictionary words + predictable numbers
   - Generate strong alternative: "k7#mP!xQ@9vZw4Rs2"
   - Step-by-step change process

5. Add phone recovery [2 min]
   - Verify phone number
   - Set as secondary recovery method

Expected Outcome:
After completing all quick wins (22 minutes total):
- Your password health score: 64 → 88/100
- Compromised passwords: 1 → 0
- Reused passwords: 3 → 0
- MFA coverage: 45% → 62%
- Next week: Will reach 92/100 after stale passwords refresh
```

### Example 4: Privacy Policy Deep Dive

```
SCENARIO: User wants to understand what HealthGuard does with their data

COACHING:

HealthGuard Privacy Policy Summary

Overall Risk: LOW (28/100)
Last reviewed: Nov 15, 2025
Recent changes: 2 (September policy update)

What They Collect:
✓ Health records (vital signs, medications, doctor visits)
✓ Usage patterns (how you use the app)
✓ Device info (phone model, OS version)
✓ Location (only with explicit permission)
✓ Analytics (which features you use)

What They Do With It:
✓ Provide health services (your primary use case)
✓ Improve the app (aggregate, anonymized analysis)
✓ Technical support (troubleshooting)
✗ Sell to third parties (explicitly prohibited)
✗ Share with advertisers (no advertising)
✗ Use for profiling (not mentioned)

Your Data Rights:
✓ Delete: Full account deletion within 30 days
✓ Download: Export all data in standard format
✓ Opt-out: Marketing emails (they don't send marketing)
✓ Opt-out: Analytics tracking (you can disable)
✓ Correction: Update inaccurate health data

Recent Policy Changes:
September 15, 2025 - "AI Pattern Detection"
- Added sentence: "We use artificial intelligence to detect health patterns and alert you to anomalies"
- What this means: They're now using ML models on your health data
- Why it matters: Slightly increases data processing, but keeps data on your device
- Your choice: Opt-out in Settings > Privacy > AI Recommendations (you disabled this)

✓ Status: You already opted out, so change has NO impact on you

Risk Assessment:
🟢 Data Retention: 7 years after account deletion (reasonable for healthcare)
🟢 Sharing: Limited to healthcare providers you authorize
🟢 Security: Uses medical-grade encryption
🟡 AI Processing: New, but transparent and optional
🟢 Compliance: HIPAA compliant, GDPR compliant

Compared to Industry:
HealthGuard is BETTER than typical health apps on:
- Clear opt-out controls (many apps don't offer)
- No data selling (industry standard is to sell)
- Fast deletion (7 days faster than average)

Action Items:
None required. Your current settings are optimal for privacy.
Optional: Review AI pattern detection settings annually as feature evolves.
```

## MVP Feature Set

### Phase 1 (Weeks 1-4): Foundation
- [ ] Privacy profile dashboard with exposure score
- [ ] Connected services inventory (auto-detect via OAuth)
- [ ] Basic password strength assessment (local analysis only)
- [ ] Have I Been Pwned integration (account breach detection)
- [ ] Simple permission review (list all permissions)
- [ ] Security posture score (quick assessment)

### Phase 2 (Weeks 5-8): Intelligence
- [ ] Breach impact simulation (which accounts are at risk)
- [ ] Permission optimization engine (reduce to least privilege)
- [ ] Password reuse detection (identify duplicates)
- [ ] MFA readiness assessment
- [ ] Dormant permission detection
- [ ] Privacy policy parsing (automated summary)

### Phase 3 (Weeks 9-12): Automation & Coaching
- [ ] Guided remediation workflows (step-by-step security improvement)
- [ ] Password health coaching (change strategies, strength tips)
- [ ] Permission risk explanation (why each permission matters)
- [ ] Breach response automation (change password assistance)
- [ ] Policy change monitoring and alerting
- [ ] Security posture trend tracking

### Phase 4 (Weeks 13+): Advanced Intelligence
- [ ] Phishing vulnerability assessment (user behavior analysis)
- [ ] Anomalous access detection (unusual login patterns)
- [ ] Account recovery validation (can you recover your accounts)
- [ ] Device security assessment (connected devices, patch status)
- [ ] Predictive breach risk (probability of future exposure)
- [ ] Data deletion verification (confirms data actually deleted)

## Ethical Considerations

### User Privacy First
- All data processing happens locally when possible
- Breach checking uses one-way hashes (Guardian never sees your password)
- Permission analysis doesn't require sharing actual permission details
- Policy analysis can use public policy text, doesn't need to ingest user data

### Transparency Requirements
- Users must understand what Guardian is monitoring
- All alerts must explain WHY something is a risk, not just that it IS
- Users must opt-in to continuous monitoring features
- Clear labeling of what's automatic vs what requires action

### Power Dynamics
- Guardian must never assume authority over user's security decisions
- Risk assessments are recommendations, not requirements
- Users retain full control over their accounts and data
- Guardian supports user choices, even risky ones (with warnings)

### Phishing Resistance
- Guardian never asks for passwords or sensitive credentials
- All security improvements are user-initiated, not auto-executed
- Coaching includes scam awareness (fake security alerts, social engineering)

### Accessibility
- Security doesn't mean inaccessible
- Password recommendations include strength + memorability options
- MFA supports multiple input methods (not just tech-savvy options)
- Plain language for all security explanations

---

**Status**: Ready for integration
**Data Classification**: Highly Sensitive - Full Encryption Required
**Access Control**: User-only, no third-party sharing without explicit consent
**Update Cycle**: Daily (breach monitoring), Weekly (policy review), Monthly (full assessment)
