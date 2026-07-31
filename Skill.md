# Trade News Intelligence

## Skill Name
Trade News Intelligence

## Strategy Type
News Validation & Information Intelligence

## Applicable Market
Cryptocurrency Spot Market

---

# Purpose

Trade News Intelligence validates cryptocurrency news before it is used in trading decisions.

Instead of generating Buy or Sell signals, the Skill determines whether a news event is trustworthy, relevant, actionable, and suitable for AI-driven trading.

---

# Core Logic

The Skill evaluates every news event using multiple validation layers:

1. Source Credibility
- Verify source reliability.
- Detect unofficial or suspicious sources.

2. News Freshness
- Determine whether the event is still recent.
- Reduce the value of outdated information.

3. Duplicate Detection
- Detect repeated or recycled news.
- Avoid multiple reactions to the same event.

4. Market Relevance
- Measure how strongly the news relates to the selected cryptocurrency.

5. Already Priced Detection
- Estimate whether the market has already reacted to the event.

6. Expected Market Impact
- Estimate potential influence on market behavior.

7. Impact Duration
- Classify expected impact as:
  - Immediate
  - Short-Term
  - Medium-Term
  - Long-Term

8. Trade Readiness
- Decide whether the news should participate in AI trading decisions.

---

# Inputs

- Asset Symbol
- News Title
- News Content
- News Source
- Publish Time
- Optional Market Data
- Optional Historical News

---

# Outputs

```json
{
  "news_score": 91,
  "credibility": 95,
  "market_relevance": 89,
  "duplicate_news": false,
  "already_priced": false,
  "expected_impact": "High",
  "expected_duration": "Short-Term",
  "trade_readiness": "Ready",
  "confidence": 93
}
```

---

# AI Agent Workflow

```
Receive News

↓

Validate Source

↓

Analyze Content

↓

Detect Duplicates

↓

Evaluate Market Relevance

↓

Estimate Pricing Status

↓

Estimate Impact

↓

Generate Structured Output

↓

Send Result to Trading Agent
```

---

# Advantages

- Prevents trading on false information.
- Detects duplicated news.
- Filters low-quality events.
- Improves AI trading quality.
- Produces explainable decisions.
- Reusable across different AI trading systems.

---

# Risk Notice

This Skill validates news quality and trading relevance only.

It does not predict future prices and should be combined with additional trading analysis and risk management.
