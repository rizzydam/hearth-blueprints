> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: spendsense-dev
description: "SpendSense development conventions, patterns, and codebase navigation. MANDATORY TRIGGERS: Any code changes to SpendSense, adding features, fixing bugs, creating components, modifying API endpoints, editing models, working on the frontend or backend of the finance app. Trigger whenever someone mentions SpendSense, spendsense, transactions, dashboard components, intelligence engines, spending personality, or any work in the spendsense/ directory. Also trigger for questions about how the codebase works or where things are."
---

# SpendSense Development Skill

This skill encodes the conventions, architecture, and patterns of the SpendSense codebase so that every session starts with full context instead of rediscovering the project structure.

## Project Structure

```
spendsense/
├── backend/                    # Python FastAPI
│   ├── app/
│   │   ├── ai/                 # AI providers, prompts, routing
│   │   │   ├── provider.py     # Abstract AIProvider + Claude/OpenAI/Ollama implementations
│   │   │   ├── router.py       # Task-based provider routing with fallback chains
│   │   │   └── prompts.py      # Personality-aware prompt templates
│   │   ├── api/                # FastAPI route handlers (25 endpoints)
│   │   │   ├── transactions.py # CRUD + import + search
│   │   │   ├── chat.py         # SenseChat with conversation history
│   │   │   ├── settings.py     # System status + goals CRUD
│   │   │   ├── insights.py     # Daily/weekly AI summaries
│   │   │   ├── partners.py     # Partner finance (9 endpoints, in-memory)
│   │   │   ├── plaid.py        # Bank connection (4 stubs, 501)
│   │   │   └── health.py       # Health check
│   │   ├── core/               # Auth, config, database, caching, repository
│   │   ├── models/             # SQLAlchemy ORM + Pydantic request/response
│   │   ├── pipelines/          # CSV ingestion, enrichment, rule-based classification
│   │   └── services/           # Orchestrator, context service, Plaid service
│   ├── migrations/             # Alembic (001_initial_schema.py)
│   ├── tests/                  # pytest (test_architecture.py)
│   ├── Dockerfile              # Multi-stage Python 3.12-slim
│   ├── railway.json            # Railway deploy config
│   └── requirements.txt        # Pinned dependencies
├── frontend/                   # Next.js 15 + TypeScript
│   ├── src/
│   │   ├── app/                # Next.js pages (layout, sign-in, sign-up)
│   │   ├── components/         # Organized by view
│   │   │   ├── dashboard/      # 11 cards (HealthScore, Forecast, SpendingBreakdown, etc.)
│   │   │   ├── chat/           # ChatView, ChatInput, MessageBubble, SuggestedQuestions
│   │   │   ├── transactions/   # TransactionsView, TransactionRow, Filters, SearchBar
│   │   │   ├── settings/       # SettingsView (AI status, goals, usage, toggles)
│   │   │   ├── onboarding/     # OnboardingFlow
│   │   │   ├── layout/         # AppShell, Sidebar
│   │   │   └── shared/         # ErrorBoundary, Skeleton, Toast, ImportModal
│   │   └── lib/                # Core libraries
│   │       ├── api.ts          # Backend API client (typed, with Clerk auth)
│   │       ├── intelligence.ts # 12 intelligence engines (1,762 lines)
│   │       ├── data-provider.tsx # Hybrid: tries backend, falls back to demo
│   │       ├── demo-provider.tsx # Client-side demo data
│   │       ├── demo-data.ts    # Sample transaction data
│   │       └── auth.ts         # Auth utilities
│   ├── public/                 # PWA manifest, service worker, icons
│   └── vercel.json             # Vercel deploy config
├── docker-compose.yml          # Local dev (Postgres 16, Redis 7, backend, frontend)
└── Makefile                    # Common commands
```

## Conventions

### Backend Conventions

- **Environment variables**: All prefixed with `SPENDSENSE_` (e.g., `SPENDSENSE_DATABASE_URL`, `SPENDSENSE_ANTHROPIC_API_KEY`). Defined in `core/config.py` as a Pydantic Settings class.
- **Repository pattern**: Data access goes through repository classes (TransactionRepository, ContextRepository, etc.), not raw SQL or direct ORM queries in route handlers.
- **Pydantic models**: Every request body and response uses Pydantic models defined in `models/`. These mirror the TypeScript types in the frontend exactly.
- **Auth**: Clerk JWT verification in `core/auth.py`. Endpoints use `get_current_user` dependency. Falls back to a dev user when Clerk isn't configured.
- **AI routing**: New AI features go through `ai/router.py` which selects the best provider per task. Add prompts to `ai/prompts.py`. Track usage via AIUsageRepository.
- **Error handling**: Return proper HTTP status codes. Use FastAPI's HTTPException. Don't swallow errors silently.

### Frontend Conventions

- **Component organization**: Components live in `components/{view-name}/`. Shared components in `components/shared/`.
- **Data flow**: All data flows through the DataProvider context (`lib/data-provider.tsx`). Components consume via `useData()` hook. Never fetch directly in components.
- **TypeScript strict mode**: All types defined in `types/index.ts` or inline. No `any` types without explicit justification.
- **Error boundaries**: Each view is wrapped in its own ErrorBoundary in AppShell. A crash in Settings doesn't take down the Dashboard.
- **Styling**: Tailwind CSS. The design system uses indigo (#6366f1) as the primary accent, off-white (#faf9f7) backgrounds, and a warm gradient sidebar.
- **Loading states**: Use Skeleton components from `shared/Skeleton.tsx` during data fetching. Never show a blank screen.

### Design Principles (From Jordan's Ideology)

- **Replicable architecture**: Every pattern should work in multiple contexts. A component, hook, or utility should be designed so it could be extracted into a different project.
- **Modular features**: Build features as self-contained modules. Partner finance is a module. Plaid is a module. Each can be enabled/disabled independently.
- **Works without external services**: Every provider has a fallback. No Clerk? Dev user. No Claude? OpenAI. No AI at all? Rule-based classification. No backend? Demo data.
- **Value analysis on every decision**: When choosing between approaches, include the trade-off analysis — cost, complexity, maintainability, reusability.

## The 12 Intelligence Engines

These run client-side in `intelligence.ts` with backend equivalents:

1. **Spending Personality Classifier** — 5 archetypes (Planner, Optimizer, Spontaneous, Creature of Habit, Feast or Famine)
2. **Proactive Insights Generator** — Pattern detection, anomaly surfacing
3. **Semantic Search Engine** — Fuzzy matching, category synonyms, amount filters
4. **Spending Forecast** — 3-month weighted moving average per category
5. **Financial Health Score** — 6-component weighted composite
6. **Time Pattern Analysis** — Impulse windows, payday effects, day-of-week patterns
7. **Lifestyle Inference** — Spending-based lifestyle profile
8. **Spending Velocity** — Daily/weekly rate with trend detection
9. **Anomaly Detection** — Statistical outlier identification
10. **What-If Scenarios** — Budget change impact modeling
11. **Goal Tracking** — Progress toward financial goals
12. **Recurring Transaction Detection** — Subscription and bill identification

## Adding a New Feature (Checklist)

1. **Backend model**: Add Pydantic models in `models/`. Mirror them in TypeScript `types/index.ts`.
2. **Backend endpoint**: Add route handler in `api/`. Follow the pattern of existing endpoints (auth dependency, proper status codes, typed responses).
3. **Repository**: If it touches the database, add a repository method. Don't put SQL in route handlers.
4. **Frontend API client**: Add typed functions in `lib/api.ts`.
5. **Frontend component**: Create in the appropriate `components/{view}/` directory.
6. **Data provider**: If data is consumed by multiple components, add it to the DataProvider context.
7. **Error boundary**: The view-level boundary already covers new components within a view.
8. **Loading state**: Add a Skeleton variant if the component has a meaningful loading state.
9. **Fallback**: Ensure the feature works (or degrades gracefully) when the backend is unavailable.
