> Archived from Home skill system. Intelligence patterns extracted to hearth-intelligence. Engineering details are historical.

---

---
name: pricehawk-dev
description: "PriceHawk development — price tracking, deal scoring, hardware comparison, purchase timing, and value analysis tools. MANDATORY TRIGGERS: Working on the price tracker app, building deal-finding features, creating price alert systems, hardware comparison tools, purchase planning features, or any tool that helps users make informed buying decisions. Also trigger for 'price tracker', 'deal finder', 'price alert', 'should I buy now or wait', or building any purchase intelligence feature."
---

# PriceHawk Development Skill

PriceHawk monitors prices, scores deals, and tells users when to buy. It bridges the gap between "I want this" and "I got the best deal." Every purchase decision should be informed, not impulsive.

## Core Intelligence Engines

### 1. Price History Engine
Tracks price movement over time for watched items.

**Data points per item:**
- Current price, 30/60/90/180/365-day price history
- All-time high, all-time low, average price
- Price volatility (how much it swings)
- Trend direction (dropping, rising, stable)

**Coaching:** "This GPU has dropped 15% over 60 days. Based on the pattern, it may drop another 5-8% before stabilizing. But Black Friday is 3 months away — historically these drop 20-30% then."

### 2. Deal Scoring Engine
Rates every deal on a 1-100 scale based on multiple factors.

```python
def calculate_deal_score(item):
    price_vs_average = score_price_position(item.current_price, item.avg_price)     # 0-30
    price_vs_low = score_vs_all_time_low(item.current_price, item.all_time_low)     # 0-20
    trend_bonus = score_trend(item.trend)                                            # 0-15
    timing_score = score_timing(item.category)                                       # 0-15
    value_ratio = score_value_for_money(item.specs, item.price, item.alternatives)   # 0-20
    return price_vs_average + price_vs_low + trend_bonus + timing_score + value_ratio

# Score ranges:
# 90-100: "Exceptional — buy now"
# 75-89:  "Great deal — strong buy"
# 60-74:  "Good price — buy if you need it"
# 40-59:  "Average — wait if you can"
# 0-39:   "Overpriced — definitely wait"
```

**Coaching:** Don't just say "score: 72." Say: "This is a good price — 12% below the 90-day average. But it's not exceptional because the all-time low was $50 less during Prime Day. If you need it now, buy. If you can wait 2 months, there's likely a better deal coming."

### 3. Comparison Matrix Engine
Side-by-side comparison with weighted scoring.

**For hardware specifically:**
```
| Factor          | Weight | 5070 Ti  | 5080     | 9070 XT  |
|-----------------|--------|----------|----------|----------|
| Price           | 25%    | $800     | $1,250   | $689     |
| Performance     | 25%    | 85/100   | 93/100   | 82/100   |
| VRAM            | 15%    | 16GB     | 16GB     | 16GB     |
| Power draw      | 10%    | 285W     | 360W     | 300W     |
| Ray tracing     | 10%    | Good     | Excellent| Average  |
| AI/DLSS         | 10%    | DLSS 4   | DLSS 4   | FSR 4    |
| Availability    | 5%     | In stock | Limited  | In stock |
|                 |        |          |          |          |
| Weighted Score  |        | 81       | 86       | 75       |
| Value Score     |        | 0.101/$ | 0.069/$  | 0.109/$  |
```

**Coaching:** "The 5080 wins on raw performance, but the 5070 Ti gives you 91% of the performance for 64% of the price. The 9070 XT is the best value-per-dollar but falls behind in ray tracing and AI features. For your use case (1440p gaming + occasional AI inference): the 5070 Ti is the sweet spot."

### 4. Purchase Timing Engine
Predicts optimal buy windows.

**Factors:**
- Historical seasonal pricing (Black Friday, Prime Day, back to school)
- Product lifecycle (new generation launching → old gen price drops)
- Supply/demand signals (stock levels, wait times)
- User urgency (how badly do they need it?)

**Output:**
```
BUY NOW confidence: 65%
WAIT confidence: 35%

Reasoning:
- Current price is 8% above 90-day average (suggests waiting)
- BUT: new stock shipment landed, usually means prices dip for 1-2 weeks
- Next major sale event: Amazon Prime Day (estimated July)
- Your urgency: Medium (current GPU still works, just want upgrade)

RECOMMENDATION: Set an alert for $749 (10% below current). If it hits
within 2 weeks, buy. If not, reassess after GPU restock in April.
```

### 5. Budget Impact Engine
Connects purchases to financial reality (SpendSense integration).

```
Purchase: RTX 5070 Ti — $800

Budget Impact:
├── Source: $500 from savings + $300 from April discretionary
├── Monthly budget effect: -$300 in April (one-time)
├── Savings goal delay: 0.5 months (emergency fund)
├── Opportunity cost: Equivalent to 4 months of hosting costs
└── 5-year cost of ownership: $800 / 60 months = $13.33/month

Verdict: Affordable without derailing goals. Best purchased after
April 1 payday to keep March clean.
```

### 6. Alert System
User-defined price targets with smart notifications.

**Alert types:**
- **Price drop**: "Alert me when GPU X drops below $750"
- **Deal score**: "Alert me when any GPU on my list scores 80+"
- **New competitor**: "Alert me when a new GPU in this tier launches"
- **Price trend**: "Alert me if the price trend reverses (starts going up)"

## AI Provider Routing

| Task | Provider | Why |
|------|----------|-----|
| Price analysis | Rule engine | Deterministic, no AI cost |
| Deal scoring | Rule engine + OpenAI | Rules for math, AI for context |
| Comparison narrative | Claude | Nuanced trade-off explanation |
| Purchase timing | Claude | Requires reasoning about multiple factors |
| Alert generation | Rule engine | Simple threshold checks |

## SpendSense Integration Points

PriceHawk is a natural SpendSense plugin:

1. **Budget-aware recommendations**: "Your tech budget has $200 remaining this month — that GPU will need to come from savings"
2. **Purchase history**: SpendSense transaction data shows what you've bought and when — PriceHawk can say "You bought your last GPU 4 years ago, upgrade cycle suggests this is due"
3. **Goal impact**: "Buying this delays your vacation fund by 1 month"
4. **Recurring cost detection**: "This printer has $50/month in ink costs that SpendSense would track"

## Data Model

```
WatchlistItem
├── id, name, category, url, image_url
├── target_price, current_price
├── price_history[] → PricePoint (date, price, source)
├── deal_score, deal_score_breakdown
├── alerts[] → Alert (type, threshold, active)
└── comparison_group_id → ComparisonGroup

ComparisonGroup
├── id, name, category
├── items[] → WatchlistItem
├── weights → { price: 25, performance: 25, ... }
└── winner_id, value_winner_id

PurchaseDecision
├── id, item_id, decided_at
├── buy_now_confidence, wait_confidence
├── reasoning, budget_impact
└── outcome (bought, waited, abandoned)
```
