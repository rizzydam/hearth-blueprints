> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: spendsense-ai
description: "SpendSense AI features — provider routing, prompt engineering, intelligence engines, and cost optimization. MANDATORY TRIGGERS: Adding or modifying AI features in SpendSense, changing prompts, working with Claude/OpenAI/Ollama providers, tuning intelligence engines, modifying the enrichment pipeline, working on SenseChat, classification, embeddings, anomaly detection, or any AI/ML work within the finance app. Also trigger for questions about AI costs, token usage, or provider selection."
---

# SpendSense AI Development Skill

This skill covers the AI architecture — how providers are routed, how prompts are structured, how intelligence engines work, and how to add new AI capabilities without breaking the fallback chain.

## Provider Architecture

```
                    ┌─────────────────┐
                    │   AI Router     │
                    │ (ai/router.py)  │
                    └────────┬────────┘
                             │ Routes by task type
              ┌──────────────┼──────────────────┐
              ▼              ▼                   ▼
     ┌─────────────┐ ┌─────────────┐   ┌──────────────┐
     │   Claude    │ │   OpenAI    │   │    Ollama     │
     │  (Primary)  │ │ (Secondary) │   │   (Local)     │
     │ Chat/Analyze│ │ Classify/   │   │  Privacy/     │
     │             │ │ Embed       │   │  Fallback     │
     └─────────────┘ └─────────────┘   └──────────────┘
              │              │                   │
              └──────────────┼───────────────────┘
                             │ All fail?
                    ┌────────▼────────┐
                    │  Rule Engine    │
                    │ (rules.py)     │
                    │ 15+ patterns   │
                    │ Deterministic  │
                    └─────────────────┘
```

### Task → Provider Routing

| Task | Primary | Fallback 1 | Fallback 2 | Last Resort |
|------|---------|------------|------------|-------------|
| Chat / Analysis | Claude | OpenAI | Ollama | Canned responses |
| Classification | OpenAI | Claude | Ollama | Rule engine (15+ patterns) |
| Embeddings | OpenAI | Ollama | — | TF-IDF fallback |
| Summarization | Claude | OpenAI | Ollama | Template-based |

### Adding a New Provider

1. Create a class in `ai/provider.py` extending `AIProvider`
2. Implement: `chat()`, `classify()`, `embed()`, `summarize()`
3. Register in `ai/router.py`'s provider map
4. Add config vars to `core/config.py` (prefix: `SPENDSENSE_`)

## Prompt Engineering

All prompts live in `ai/prompts.py`. The prompt library is personality-aware — the system prompt changes based on the user's spending personality.

### Prompt Design Principles

- **Context injection**: Every prompt receives the user's financial context (income type, spending patterns, personality, goals) from the context service. This makes responses specific rather than generic.
- **Personality adaptation**: A "Planner" gets data-driven analysis with numbers. A "Spontaneous" spender gets gentle nudges without judgment.
- **Batch efficiency**: Classification prompts process 10 transactions per API call, not individually. This cuts costs by ~10x.
- **Token awareness**: Keep system prompts under 500 tokens. Use structured output formats (JSON) to minimize response tokens.

### Adding a New Prompt

```python
# In ai/prompts.py

def get_new_feature_prompt(context: UserContext, specific_data: dict) -> str:
    personality_framing = {
        "planner": "Based on your systematic approach to finances...",
        "optimizer": "Looking at the efficiency of your spending...",
        "spontaneous": "Here's something interesting about your spending...",
    }

    return f"""You are SpendSense, an AI financial assistant.

User context: {context.summary}
Personality: {context.personality_type}

{personality_framing.get(context.personality_type, "Looking at your finances...")}

{specific_data}

Respond in JSON format: {{"analysis": "...", "suggestions": [...]}}"""
```

## Intelligence Engines

The 12 engines run client-side in `intelligence.ts` (1,762 lines) and have backend equivalents. When modifying an engine:

1. **Update both sides**: Client-side logic in `intelligence.ts` AND backend logic (usually in `services/orchestrator.py` or `pipelines/enrichment.py`)
2. **Maintain type parity**: The TypeScript types in `types/index.ts` must match the Pydantic models in `models/`
3. **Test with demo data**: The demo provider uses the client-side engines — test there first before wiring to backend

### Engine Integration Points

- **Dashboard cards** consume engine outputs via the DataProvider
- **SenseChat** uses engine outputs as context for Claude conversations
- **The enrichment pipeline** runs engines on new transactions during import
- **Proactive insights** use engine outputs to surface patterns

## Enrichment Pipeline

When transactions are imported:

```
CSV Upload → Parse (multi-bank) → Deduplicate (SHA256)
    → AI Classify (batch of 10) → Anomaly Detection
    → Sentiment Analysis → Embedding Generation
    → Store to Database
```

### Cost Optimization

- **Batch classification**: 10 transactions per API call (~$0.003 per batch vs $0.03 individually)
- **Embedding caching**: Redis TTL of 7 days on user context, 24h on daily summaries
- **Rule engine first**: Try deterministic classification before calling AI. The rule engine handles ~60% of common merchants (Amazon, Walmart, Starbucks, etc.) with zero cost
- **Token tracking**: Every AI call is logged via AIUsageRepository with provider, model, tokens, and estimated cost

### Adding a New AI Feature

1. Define the task type in `ai/router.py`
2. Add the prompt to `ai/prompts.py`
3. Add the routing preference (which provider handles this task first)
4. Implement the feature in the appropriate service
5. Add cost tracking (the router does this automatically if you go through it)
6. Add a rule-based fallback for when no AI is available
7. Wire the frontend to call the endpoint and handle the "no AI" fallback gracefully

## The Context Service

The context service (`services/context_service.py`) builds a living financial profile:

- Income type detection (salary, freelance, mixed)
- Spending pattern analysis (categories, velocity, trends)
- Personality inference (from spending patterns)
- Goal progress tracking
- Recent transaction summary

This context is injected into every AI interaction, making responses specific to the user rather than generic financial advice.
