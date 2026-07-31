# Trade News Intelligence

Trade News Intelligence is an AI Trading Skill that transforms raw cryptocurrency news into structured, decision-ready trading intelligence.

Instead of simply measuring sentiment, this Skill evaluates whether a news event is credible, relevant, actionable, and still capable of influencing the market.

The goal is to help AI Agents filter information before making trading decisions, reducing reactions to misleading, duplicated, or already-priced news.

---

# Problem

Cryptocurrency markets generate thousands of news articles, announcements, and social updates every day.

Most AI systems treat every news event equally, resulting in:

- Trading based on already-priced news.
- Reacting to duplicated reports.
- Following low-quality sources.
- Overestimating weak events.
- Ignoring market relevance.

Trade News Intelligence solves this problem by validating news before it becomes part of the trading process.

---

# Features

- News credibility evaluation.
- Source quality assessment.
- Duplicate news detection.
- Already-priced event detection.
- Market relevance scoring.
- Expected impact estimation.
- Expected impact duration.
- Structured AI-ready JSON output.
- Explainable decision logic.

---

# Input

The Skill accepts structured news information such as:

- Asset Symbol
- News Title
- News Content
- News Source
- Publish Time
- Optional Market Data
- Optional Historical News

---

# Output

Example:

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

# Use Cases

- AI Trading Agents
- Spot Trading
- Market Monitoring
- Event Validation
- Portfolio Management
- News-Based Strategies
- Risk Filtering

---

# Benefits

- Reduces false trading signals.
- Prevents reactions to duplicated news.
- Filters low-quality information.
- Improves AI decision quality.
- Produces explainable outputs.
- Reusable across multiple AI trading workflows.

---

# Design Principles

- Explainable AI
- Structured Output
- Reusable Module
- Market Independent
- Easy Integration
- Practical Deployment

---

# Repository Structure

```
README.md
SKILL.md
examples.md
LICENSE
```

---

# License

MIT License
