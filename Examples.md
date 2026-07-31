# Examples

## Example 1 — Exchange Listing Announcement

### Input

```json
{
  "asset": "ABC",
  "title": "Binance Announces ABC Listing",
  "source": "Binance",
  "publish_time": "2026-08-01T10:00:00Z"
}
```

### Output

```json
{
  "news_score": 96,
  "credibility": 100,
  "market_relevance": 98,
  "duplicate_news": false,
  "already_priced": false,
  "expected_impact": "High",
  "expected_duration": "Short-Term",
  "trade_readiness": "Ready",
  "confidence": 97
}
```

---

# Example 2 — Duplicate News

### Input

```json
{
  "asset": "BTC",
  "title": "Bitcoin ETF News",
  "source": "Crypto Blog",
  "publish_time": "2026-08-01T18:30:00Z"
}
```

### Output

```json
{
  "news_score": 52,
  "credibility": 82,
  "market_relevance": 74,
  "duplicate_news": true,
  "already_priced": true,
  "expected_impact": "Low",
  "expected_duration": "Expired",
  "trade_readiness": "Ignore",
  "confidence": 90
}
```

---

# Example 3 — Rumor From Unknown Source

### Input

```json
{
  "asset": "ETH",
  "title": "Ethereum Partnership Rumor",
  "source": "Unknown Telegram Channel",
  "publish_time": "2026-08-01T13:00:00Z"
}
```

### Output

```json
{
  "news_score": 31,
  "credibility": 24,
  "market_relevance": 58,
  "duplicate_news": false,
  "already_priced": false,
  "expected_impact": "Unknown",
  "expected_duration": "Unknown",
  "trade_readiness": "Reject",
  "confidence": 92
}
```

---

# Example 4 — Major Security Incident

### Input

```json
{
  "asset": "SOL",
  "title": "Major Network Security Vulnerability Confirmed",
  "source": "Official Security Team",
  "publish_time": "2026-08-01T09:15:00Z"
}
```

### Output

```json
{
  "news_score": 94,
  "credibility": 99,
  "market_relevance": 97,
  "duplicate_news": false,
  "already_priced": false,
  "expected_impact": "Very High",
  "expected_duration": "Medium-Term",
  "trade_readiness": "High Priority",
  "confidence": 98
}
```

---

# Example 5 — Low Impact News

### Input

```json
{
  "asset": "ADA",
  "title": "Community Weekly Update",
  "source": "Official Blog",
  "publish_time": "2026-08-01T08:00:00Z"
}
```

### Output

```json
{
  "news_score": 63,
  "credibility": 95,
  "market_relevance": 42,
  "duplicate_news": false,
  "already_priced": false,
  "expected_impact": "Low",
  "expected_duration": "Short-Term",
  "trade_readiness": "Monitor",
  "confidence": 91
}
```
