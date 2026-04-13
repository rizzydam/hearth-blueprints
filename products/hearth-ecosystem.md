> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: hearth-ecosystem
description: "Master architectural blueprint for the Hearth ecosystem. MANDATORY TRIGGERS: Understanding app relationships, designing new apps, integration patterns, architectural consistency, tier assignments, shared service contracts, cross-app naming, when to build vs plugin vs module"
---

# The Hearth Ecosystem Architecture

The Hearth ecosystem is a layered, modular system of 26 interconnected apps across 4 tiers, unified by shared intelligence infrastructure. This skill documents the complete blueprint for architectural consistency.

## Tier 0: Infrastructure (Invisible Shared Services)

These are not user-facing apps — they're foundation services consumed by all other tiers.

### InferNet — AI Inference Network
Distributes AI workload across home infrastructure (server, desktop, laptop). Routes inference requests based on model capability, hardware capacity, and cost.

**Contract:**
```typescript
// Service interface
interface InferenceRequest {
  modelId: string;
  input: string;
  priority: 'realtime' | 'batch';
  fallbackProvider?: 'claude' | 'openai' | 'ollama';
}

interface InferenceResponse {
  output: string;
  model: string;
  executionLocation: 'local-gpu' | 'local-cpu' | 'cloud';
  costMicrousd: number;
  latencyMs: number;
}

// Every app posts to InferNet:
POST /api/infer
{
  modelId: "gpt-4-turbo",
  input: "Analyze this spending pattern...",
  priority: "realtime",
  fallbackProvider: "claude"
}
```

**Node Management:**
```typescript
// Track hardware availability
interface InferenceNode {
  nodeId: string;
  hostname: string;
  type: 'server' | 'desktop' | 'laptop';
  gpuAvailable: boolean;
  gpuVram?: number;
  cpuCores: number;
  availableMemoryGb: number;
  loadPercent: number;
  activeModels: string[];
  lastHealthcheck: ISO8601;
}

// Every node registers itself
POST /api/nodes/register
{
  nodeId: "home-server-01",
  hostname: "server.local",
  type: "server",
  gpuAvailable: true,
  gpuVram: 24,
  cpuCores: 16,
  availableMemoryGb: 64
}
```

**Cost Tracking:**
```typescript
// Track inference costs across all nodes
interface InferenceCost {
  nodeId: string;
  date: Date;
  localInferences: number;
  cloudInferences: number;
  costLocalGpu: number;  // ~$0 but count electricity
  costLocalCpu: number;  // marginal electricity
  costCloud: number;     // actual API spend
  costTotal: number;
}

// Daily roll-up posted to NexusHub
POST /nexushub/api/events/inference-costs
```

### DocuSense — Universal Document Intelligence Service

Central document ingestion, classification, and OCR. All document-heavy apps (PolicyPilot, HealthGuard, TranscribeIQ) consume this.

**Contract:**
```typescript
interface DocumentIngestionRequest {
  appId: string;
  documentType: 'receipt' | 'invoice' | 'policy' | 'prescription' | 'transcript' | 'contract';
  documentUrl?: string;
  documentBase64?: string;
  metadata?: {
    source: string;
    uploadedAt: ISO8601;
    userId: string;
  };
}

interface DocumentExtractionResponse {
  documentId: string;
  classification: {
    type: string;
    confidence: number;
    category: string;
  };
  extractedText: string;
  entities: {
    dates: string[];
    amounts: number[];
    names: string[];
    organizations: string[];
  };
  rawOcr: string;
  processingTimeMs: number;
}

// Example: HealthGuard uploads a prescription
POST /docusense/api/ingest
{
  appId: "healthguard",
  documentType: "prescription",
  documentBase64: "...",
  metadata: { source: "insurance-email" }
}

// Response routed back to HealthGuard
RECEIVE /api/documents/classify →
  calls DocuSense ingest →
  receives classification + entities →
  stores in HealthGuard DB
```

### TranscribeIQ — Transcription Service Layer

Central transcription, audio processing, and podcast indexing. Consumed by MindBridge (therapy sessions), FamilyHub (meeting notes), TranscribeIQ (user-facing).

**Contract:**
```typescript
interface TranscriptionRequest {
  appId: string;
  audioUrl?: string;
  audioBase64?: string;
  language?: string;
  metadata?: {
    duration: number;
    source: 'upload' | 'recording' | 'podcast' | 'meeting';
  };
}

interface TranscriptionResponse {
  transcriptionId: string;
  text: string;
  confidence: number;
  wordTimings: Array<{ word: string; start: number; end: number }>;
  themes: string[];
  entities: {
    people: string[];
    dates: string[];
    topics: string[];
  };
  processingTimeMs: number;
}

// MindBridge sends therapy session
POST /transcribeiq/api/transcribe
{
  appId: "mindbridge",
  audioBase64: "...",
  metadata: { source: "recording", duration: 3600 }
}

// Response includes themes for stress detection
```

---

## Tier 1: Core Apps (Daily Use, Standalone)

These are primary apps that users open daily. They are complete, independent experiences with embedded modules.

### SpendSense — Personal Finance Hub

**Status:** Production (deploying)
**Module Embedding:** None (base tier 1)
**Intelligence Engines:** 12
**Primary User Flows:** Expense tracking, budget alerts, subscription analysis, spending insights

**App Contract:**
```typescript
interface TransactionData {
  id: string;
  userId: string;
  amount: number;
  currency: string;
  category: string;
  description: string;
  merchant: string;
  date: ISO8601;
  tags: string[];
  source: 'manual' | 'csv' | 'api';
  metadata: {
    receiptUrl?: string;
    aiClassification?: boolean;
    sentiment?: 'neutral' | 'stress-buy' | 'investment';
  };
}

// SpendSense publishes transaction events
PUBLISH /events/spendsense/transaction-logged
{
  transactionId: "tx-123",
  userId: "user-456",
  amount: 45.23,
  category: "groceries",
  timestamp: "2026-03-28T14:32:00Z"
}

// LedgerAI subscribes and creates journal entry
// PriceHawk compares merchant prices
// NexusHub aggregates for life dashboard
// StressMap detects comfort spending
```

### MindBridge — AI Therapy + Integrated StressMap

**Status:** Alpha
**Module Embedding:** StressMap (stress intelligence, 6 engines)
**Primary Intelligence:** Between-session support, crisis detection, mood aggregation, therapy efficacy
**Cross-App Publishing:** Stress signals → NexusHub, therapy session themes → TranscribeIQ

**Embedded StressMap Module:**
```typescript
interface StressSignal {
  sourceApp: 'mindbridge' | 'spendsense' | 'healthguard' | 'familyhub' | 'careerpath';
  signalType: 'behavioral' | 'financial' | 'health' | 'calendar' | 'communication';
  severity: 1 | 2 | 3 | 4 | 5;
  evidence: {
    description: string;
    dataPoint: any;
    confidence: number;
  };
  timestamp: ISO8601;
}

// MindBridge session creates mood signal
PUBLISH /events/mindbridge/mood-logged
{
  sessionId: "sess-123",
  moodScore: 3,
  themes: ["work-pressure", "family-conflict"],
  timestamp: "2026-03-28T19:00:00Z"
}

// StressMap (embedded) correlates with:
// - Spending spikes (SpendSense)
// - Missed appointments (HealthGuard)
// - Calendar conflicts (FamilyHub)
// - Job search activity (CareerPath)
```

### FamilyHub — Family Coordination + Integrated CommunityForge

**Status:** Beta
**Module Embedding:** CommunityForge (shared resource management, shared decisions)
**Primary Flows:** Family calendar, chore management, meal planning coordination, budget collaboration
**Publishes:** Family events, calendar conflicts, shared goal updates

**Embedded CommunityForge Module:**
```typescript
interface SharedResource {
  resourceId: string;
  type: 'budget' | 'calendar' | 'goal' | 'task' | 'inventory';
  ownerId: string;
  contributorIds: string[];
  sharingRules: {
    canView: string[];
    canEdit: string[];
    canDelete: string[];
  };
  syncStrategy: 'real-time' | 'eventual';
}

// Family meal plan shared
PUBLISH /events/familyhub/shared-resource-updated
{
  resourceId: "meal-plan-march",
  type: "calendar",
  contributorCount: 4,
  lastModified: "2026-03-28T18:30:00Z"
}

// MealMap subscribes and generates shopping list
// NexusHub rolls up family stress patterns
```

### NexusHub — Life Dashboard + Integrated Guardian Privacy Module

**Status:** Alpha
**Module Embedding:** Guardian (data privacy, breach detection, permission tracking)
**Purpose:** Compound intelligence aggregator. Collects insights from all 25+ apps.
**Intelligence Engines:** 6 major (market intelligence, health patterns, financial stress, relationship dynamics, learning velocity, career trajectory)

**Guardian Privacy Module:**
```typescript
interface DataSharingAudit {
  userId: string;
  appId: string;
  dataCategories: string[];
  sharingStarted: ISO8601;
  lastAccessed: ISO8601;
  permissionLevel: 'read' | 'write' | 'delete';
  dataRetention: 'realtime' | '30days' | '90days' | 'permanent';
  breach?: {
    detectedAt: ISO8601;
    affectedData: string[];
    source: string;
  };
}

// All apps report data access to Guardian
POST /guardian/api/audit
{
  appId: "spendsense",
  dataCategories: ["transactions", "budget"],
  permissionLevel: "write"
}

// Guardian publishes breach alerts
PUBLISH /events/guardian/breach-detected
{
  userId: "user-123",
  affectedDataType: "email-addresses",
  source: "third-party-breach",
  responseAction: "password-reset-required"
}

// NexusHub dashboard shows:
// - What data has been shared where
// - Recent data access across all apps
// - Privacy health score
// - Breach history and remediation
```

---

## Tier 2: Domain Apps (Regular Use, Standalone)

Specialized apps for specific life domains. All consume Tier 0 services. Most publish to NexusHub. No module embedding (kept lightweight).

### Health Domain
- **HealthGuard** — Insurance analysis, benefits maximization, appointment planning
- **MealMap** — Meal planning, nutrition tracking, grocery optimization

### Financial Domain
- **PriceHawk** — Deal scoring, price tracking, purchase timing intelligence
- **AutoFlow** — Car maintenance, insurance, fuel cost optimization

### Home Domain
- **HomeBase** — Home inventory, maintenance scheduling, repair estimates, budget tracking

### Career Domain
- **SkillForge** — Skill tracking, learning paths, portfolio management
- **CareerPath** — Job search, interview prep, salary negotiation, network tracking

### Specialized/Creative
- **BuildCalc** — Construction estimation, material calculations, labor costing
- **PolicyPilot** — Insurance policy analysis, contract explanation in plain language
- **StoryForge** — Story writing, storyboarding, narrative generation

**Generic Tier 2 Contract:**
```typescript
// Every Tier 2 app publishes domain intelligence
PUBLISH /events/{appId}/insight-generated
{
  insightId: string;
  userId: string;
  domain: string;
  category: string;
  confidence: number;
  actionable: boolean;
  recommendation?: string;
  timestamp: ISO8601;
}

// Example: HealthGuard detects missed appointment
PUBLISH /events/healthguard/alert-generated
{
  alertType: "missed-appointment",
  date: "2026-03-28",
  doctor: "Dr. Smith",
  severity: 2,
  actionable: true,
  recommendation: "Schedule rescheduling call"
}

// Example: PriceHawk finds price drop
PUBLISH /events/pricehawk/price-change
{
  productId: "ps5-console",
  oldPrice: 499,
  newPrice: 449,
  percentChange: -10,
  deal_score: 8.2,
  confidence: 0.95
}
```

---

## Tier 3: Business Apps (B2B + B2C Commerce)

Vertical integrations and team/agency tools. All route financial data through LedgerAI for accounting.

### BizPulse — Small Business Intelligence
Personal business (freelance, side hustle). Revenue tracking, expense analysis, client profitability, growth metrics, tax planning.

### BizPulse Pro — Agency/Consultancy Operations
Multi-client, multi-project, team capacity, resource allocation, client portal.

### LedgerAI — Automated Accounting
Double-entry bookkeeping, journal entries, chart of accounts, reconciliation, tax planning, financial statements. **Central hub** — all financial transactions from SpendSense, BizPulse, and BizPulse Pro route here.

### SpendSense Business — B2B Team Expense Management
Multi-user, approval workflows, team budgets, department spending, policy enforcement, expense reporting.

**Tier 3 Financial Contract:**
```typescript
interface JournalEntry {
  entryId: string;
  date: ISO8601;
  sourceApp: 'spendsense' | 'bizpulse' | 'bizpulse-pro' | 'spendsense-biz';
  debitAccount: string;
  creditAccount: string;
  amount: number;
  currency: string;
  description: string;
  tags: string[];
}

// All financial events flow through LedgerAI
POST /ledgerai/api/journal/create
{
  sourceApp: "spendsense",
  date: "2026-03-28",
  debitAccount: "1000-groceries",
  creditAccount: "2000-checking",
  amount: 45.23,
  description: "Whole Foods transaction"
}

// LedgerAI publishes consolidated financial state
PUBLISH /events/ledgerai/balance-updated
{
  account: "2000-checking",
  newBalance: 5432.10,
  currency: "USD",
  timestamp: "2026-03-28T14:32:00Z"
}

// All accounting queries point to LedgerAI
GET /ledgerai/api/reports/income-statement?period=2026-Q1
GET /ledgerai/api/reports/tax-summary?year=2026
GET /ledgerai/api/reports/cash-flow?month=2026-03
```

---

## Complete App Registry (26 Apps)

| Tier | Name | Status | Type | Intelligence | Module | Tech |
|------|------|--------|------|---|---|---|
| **T0** | InferNet | Alpha | Service | - | - | Python/FastAPI |
| **T0** | DocuSense | Alpha | Service | - | - | Python/FastAPI + Tesseract |
| **T0** | TranscribeIQ | Alpha | Service | - | - | Python/OpenAI Whisper |
| **T1** | SpendSense | Production | Web | 12 engines | - | Next.js + FastAPI |
| **T1** | MindBridge | Alpha | Web | 6 engines | StressMap | Next.js + FastAPI |
| **T1** | FamilyHub | Beta | Web | 4 engines | CommunityForge | Next.js + FastAPI |
| **T1** | NexusHub | Alpha | Web | 6 engines | Guardian | Next.js + FastAPI |
| **T2** | HealthGuard | Planning | Web | 5 engines | - | Next.js + FastAPI |
| **T2** | PriceHawk | Planning | Web | 4 engines | - | Next.js + FastAPI |
| **T2** | MealMap | Planning | Web | 3 engines | - | Next.js + FastAPI |
| **T2** | AutoFlow | Planning | Web | 4 engines | - | Next.js + FastAPI |
| **T2** | HomeBase | Planning | Web | 3 engines | - | Next.js + FastAPI |
| **T2** | SkillForge | Planning | Web | 3 engines | - | Next.js + FastAPI |
| **T2** | CareerPath | Planning | Web | 4 engines | - | Next.js + FastAPI |
| **T2** | BuildCalc | Planning | Web | 2 engines | - | Next.js + FastAPI |
| **T2** | PolicyPilot | Planning | Web | 2 engines | - | Next.js + FastAPI |
| **T2** | StoryForge | Planning | Web | 3 engines | - | Next.js + FastAPI |
| **T3** | BizPulse | Planning | Web | 6 engines | - | Next.js + FastAPI |
| **T3** | BizPulse Pro | Planning | Web | 8 engines | - | Next.js + FastAPI |
| **T3** | LedgerAI | Alpha | Web | 4 engines | - | Next.js + FastAPI |
| **T3** | SpendSense Biz | Planning | Web | 5 engines | - | Next.js + FastAPI |
| **Module (in T1)** | StressMap | Built | Module | 6 engines | in MindBridge | TS |
| **Module (in T1)** | CommunityForge | Built | Module | 2 engines | in FamilyHub | TS |
| **Module (in T1)** | Guardian | Built | Module | 3 engines | in NexusHub | TS |
| **Dev Tool** | DesignForge | Planning | Skill | - | - | TS |

---

## Integration Patterns

### 1. Event Publishing (Async, Fire-and-Forget)
Any app can publish domain events. NexusHub and related apps subscribe and aggregate.

```typescript
// Transaction logged in SpendSense
PUBLISH spendsense:transaction-logged
{
  transactionId, userId, amount, category,
  description, merchant, date, tags, sentiment
}

// Consumed by:
// - LedgerAI (journal entry)
// - PriceHawk (merchant comparison)
// - NexusHub (financial dashboard)
// - StressMap (stress indicator)
// - Guardian (spending history audit)
```

### 2. Synchronous API Consumption
When an app needs immediate data from another, use REST.

```typescript
// HealthGuard needs medication history for appointment planning
GET /spendsense/api/health-expenses?category=pharmacy
GET /nexushub/api/events/health-insights

// PriceHawk needs spending history for repeat purchases
GET /spendsense/api/categories/recent-merchants?limit=50
```

### 3. Compound Intelligence Aggregation
NexusHub pulls insights from all domains, then publishes meta-insights.

```typescript
// NexusHub polls every app for latest insights
GET /spendsense/api/insights → spending stress
GET /mindbridge/api/insights → mental stress
GET /healthguard/api/insights → health risk
GET /careerpath/api/insights → job search intensity
GET /familyhub/api/insights → relationship stress

// Correlates and publishes compound signal
PUBLISH /events/nexushub/stress-index-updated
{
  overallStress: 7.2,
  stressFactors: [
    { domain: 'financial', weight: 0.35 },
    { domain: 'mental', weight: 0.25 },
    { domain: 'health', weight: 0.15 },
    { domain: 'career', weight: 0.15 },
    { domain: 'family', weight: 0.10 }
  ],
  timestamp: ISO8601
}
```

---

## Naming Conventions

**Apps:** Lowercase with capital second word (spendSense → SpendSense, priceHawk → PriceHawk)

**Events:** `{appId}:{event-type}` (spendsense:transaction-logged, healthguard:appointment-missed)

**Database Tables:** Plural snake_case (transactions, appointments, budget_categories)

**Frontend Components:** PascalCase (TransactionForm, BudgetChart, StressIndicator)

**Intelligence Engines:** Descriptive compound (SpendingStressDetection, MedicationAdherenceTracking, JobSearchIntensityScoring)

**Services:** {AppName}Service (TransactionService, UserProfileService)

**API Routes:** Kebab-case resource groups (/api/health-expenses, /api/mood-logs, /api/price-changes)

---

## When to Build vs Plugin vs Module

**Build a New Tier 2 App:**
- Dedicated domain area (health, career, home, finance)
- 10+ hours of user time per month
- Unique intelligence engines
- Standalone value (works without ecosystem)
- Example: HealthGuard (medical domain, appointment scheduling, benefits analysis)

**Build a Module (Embed in Tier 1):**
- Enhancement to existing daily workflow
- Shared data model with parent app
- <5 new screens
- Compound intelligence (uses other apps' data)
- Examples: StressMap in MindBridge, Guardian in NexusHub, CommunityForge in FamilyHub

**Build a Plugin:**
- Extends existing app with optional feature
- Installed/activated per-user
- Uses plugin-architecture contract (hooks, permissions, data isolation)
- Can be uninstalled without breaking app
- Example: "Merchant categorization rules" plugin for SpendSense

**Route Through Tier 0 Service:**
- Infrastructure need (AI, documents, audio)
- Consumed by 3+ apps
- Requires specialized hardware/cost
- Example: InferNet for inference routing, DocuSense for document OCR

---

## Shared Service Contracts

### Data Export Format (All Apps)
```typescript
// Every app exports data in this schema
interface ExportBundle {
  appId: string;
  version: string;
  exportedAt: ISO8601;
  userId: string;
  dataTypes: {
    [category: string]: {
      recordCount: number;
      schema: object;
      sample: any[];
    };
  };
}

// User can export full data from any app
GET /api/export?format=json → returns ExportBundle
```

### Health Check Endpoint (All Apps)
```typescript
// Every backend reports health
GET /api/health
{
  status: 'ok' | 'degraded' | 'down',
  version: string,
  timestamp: ISO8601,
  dependencies: {
    database: 'ok' | 'down',
    cache: 'ok' | 'down' | 'not-configured',
    auth: 'ok' | 'down',
    thirdPartyApis: {
      [serviceName]: 'ok' | 'down'
    }
  },
  metrics: {
    uptime: number,
    avgResponseTime: number,
    errorRate: number
  }
}
```

### User Context Propagation
```typescript
// Every request includes user context
interface UserContext {
  userId: string;
  email: string;
  subscription: 'free' | 'pro' | 'business';
  permissions: string[];
  timezone: string;
  locale: string;
}

// Passed via:
// - Authorization bearer token (decoded JWT)
// - X-User-Context header (for service-to-service)
// - Request.user in auth middleware
```

---

## Cost Architecture (Target: $10-20/mo)

### Free Tier Usage
- **Vercel:** Frontend hosting (free tier: 100GB bandwidth/mo)
- **Railway:** Backend + DB + Redis (~$10-12/mo minimal)
- **Clerk:** Auth (free up to 10k MAU)
- **Supabase:** Postgres + Auth (free: 500MB storage, 2 concurrent connections)

### AI Cost Optimization
- **Local Inference (InferNet):** Use Ollama on home server for repeated/batch queries
- **Cloud APIs:** Claude for analysis, OpenAI for embeddings, used sparingly
- **Budget:** <$5/mo via API throttling

### Database Optimization
- Connection pooling (PgBouncer on Railway)
- Query optimization (N+1 prevention)
- Archive old data to S3-compatible storage
- Indexes on high-cardinality fields

### Monitoring
- **Sentry:** Error tracking (free tier)
- **Datadog:** APM (expensive, use Railway's built-in)
- **Custom:** Write costs to events stream → NexusHub dashboard

---

## Cross-App Scenarios

### Scenario 1: User Gets Stressed (5-App Coordination)
1. **MindBridge** detects low mood (mood log: 3/10)
2. **PUBLISH** mindbridge:mood-logged → NexusHub
3. **NexusHub** correlates with SpendSense (high comfort spending spike)
4. **PUBLISH** nexushub:stress-spike-detected → All apps
5. **StressMap** embedded in MindBridge escalates wellness check
6. **HealthGuard** reminds about stress-management appointment
7. **FamilyHub** flags family conflicts from shared calendar

### Scenario 2: User Saves Money (4-App Flow)
1. **SpendSense** logs $45 transaction (groceries)
2. **PUBLISH** spendsense:transaction-logged
3. **LedgerAI** receives → creates journal entry (debit groceries, credit checking)
4. **PriceHawk** logs price (for future deals)
5. **NexusHub** updates budget progress bar
6. **StressMap** detects no stress-buying pattern → low-risk spending

### Scenario 3: New Job Offer (3-App Coordination)
1. **CareerPath** user logs new job offer (salary $120k)
2. **PUBLISH** careerpath:job-offer-received
3. **SpendSense** shows budget headroom with new income
4. **LedgerAI** recalculates tax liability
5. **NexusHub** updates financial health score

---

## How to Add a New App

1. **Assign Tier:** Use app registry. Is it infrastructure (T0), daily use (T1), domain (T2), or business (T3)?
2. **Create Manifest:**
   ```json
   {
     "appId": "new-app",
     "name": "New App Name",
     "tier": 2,
     "category": "domain",
     "description": "...",
     "intelligence_engines": 4,
     "dependencies": ["spendsense"],
     "publishes_events": ["new-app:event-type"],
     "subscribes_to_events": ["spendsense:transaction-logged"],
     "api_version": "v1"
   }
   ```
3. **Implement Contract:**
   - Health check endpoint
   - Event publishing (if domain intelligence)
   - Data export endpoint
4. **Wire to NexusHub:**
   - Add event subscriptions
   - Implement insight export
   - Add to dashboard
5. **Deploy:**
   - Backend: Railway (same PostgreSQL)
   - Frontend: Vercel
   - Register with InferNet if using AI
