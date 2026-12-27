---
license: mit
task_categories:
  - time-series-forecasting
  - feature-extraction
language:
  - en
tags:
  - attention-metrics
  - wikipedia
  - gdelt
  - google-trends
  - united-states
  - media-analysis
  - time-series
pretty_name: US Attention Data
size_categories:
  - 1K<n<10K
---

# US Attention Data

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data Sources](https://img.shields.io/badge/Sources-Wikipedia%20%7C%20GDELT%20%7C%20Google%20Trends-green)](https://en.wikipedia.org/wiki/Special:Statistics)
[![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97-HuggingFace-yellow)](https://huggingface.co/datasets/lukeslp/us-attention-data)

Weekly cross-platform attention metrics for tracking how much the world pays attention to the United States. Combines Wikipedia pageviews, GDELT global event mentions, and Google Trends search interest for 2025.

I built this dataset for the [one-year](https://dr.eamer.dev/datavis/one-year/) visualization project, which maps US global sentiment over time. Part of the [Data Trove](https://dr.eamer.dev/datavis/data_trove/) collection.

---

## Corrected December 27, 2026

Earlier copies described `events_unified.json` as events merged from all three sources. 143 of its 177 events were marked `is_hypothetical` and came from a scenario database, so I removed them. The old text also claimed 2020 to 2025. The attention series cover 2025. If you downloaded an earlier copy, replace it.

## What's Inside

| File | Size | Description |
|------|------|-------------|
| `wikipedia_pageviews.json` | 2.5 MB | Daily pageview counts for US-related Wikipedia articles |
| `wikipedia_event_articles.json` | 214 KB | Event-linked article metadata |
| `wikipedia_trending.json` | 256 KB | Trending article detection |
| `trends_data.json` | 810 KB | Google Trends search interest over time |
| `weekly_trends.json` | 26 KB | Weekly trending topic aggregations |
| `gdelt_timeline.json` | 131 KB | GDELT event mention timelines |
| `gdelt_weekly_events.json` | 158 KB | GDELT weekly aggregated event counts and tone |
| `events_unified.json` | 19 KB | 34 events: 15 dated from 1954 to 2023, 19 with a 2025 week number only |
| `weekly_attention_timeline.json` | 57 KB | Combined weekly attention metrics |
| `unified_data.json` | 27 KB | Published opinion figures on the United States for 17 countries, plus 15 events |
| `attention_metadata.json` | 2 KB | Collection metadata and schema |

**Total: ~4.2 MB**

---

## Quick Start

### Python

```python
import json

with open("wikipedia_pageviews.json") as f:
    pageviews = json.load(f)

# Weekly attention across all sources
with open("weekly_attention_timeline.json") as f:
    timeline = json.load(f)
```

### D3.js

```javascript
const pageviews = await d3.json("wikipedia_pageviews.json");
const gdelt = await d3.json("gdelt_weekly_events.json");
```

---

## Data Sources

| Source | What It Tracks | Coverage |
|--------|---------------|----------|
| [Wikipedia Pageviews API](https://wikimedia.org/api/rest_v1/) | Article view counts | 2025, daily |
| [GDELT Project](https://www.gdeltproject.org/) | Global event mentions and media tone | 2025, weekly |
| [Google Trends](https://trends.google.com/) | Search interest indices | 2025, weekly |

---

## Limits

- **Wikipedia has no country counts.** A country here stands for a language edition, so the US, Canada and the UK have identical figures, and so do the countries that share Spanish or Arabic.
- **58 of the 138 search terms are zero all year.** Read those as missing, not as no interest.
- **GDELT has no data for 14 of the 44 countries.** Requests failed for Germany, Ukraine, Russia, Chile, Israel, Iraq, Yemen, Lebanon, Turkey, Japan and the Philippines. China, South Korea and Palestine came back empty.
- **Event scores are assigned, not measured.** `impact_score`, `impact` and `sentiment` are editorial weights. The file records no method or source for them. Week numbers on the undated events are approximate.
- The combined score uses whatever sources were present that week, so compare regions with care.

---

## Use Cases

- Tracking how global attention to the US shifts over time
- Correlating media events with Wikipedia traffic and search interest
- Identifying seasonal attention patterns (elections, holidays, crises)
- Building composite attention indices from multiple independent signals

---

## Distribution

- **GitHub**: [lukeslp/us-attention-data](https://github.com/lukeslp/us-attention-data)
- **Kaggle**: [lucassteuber/us-attention-data](https://www.kaggle.com/datasets/lucassteuber/us-attention-data)
- **HuggingFace**: [lukeslp/us-attention-data](https://huggingface.co/datasets/lukeslp/us-attention-data)

## Related

- [one-year visualization](https://dr.eamer.dev/datavis/one-year/) -- the viz this data powers
- [Data Trove](https://dr.eamer.dev/datavis/data_trove/) -- full dataset catalog
- [lukesteuber.com](https://lukesteuber.com) -- portfolio

---

## Author

**Luke Steuber** · [lukesteuber.com](https://lukesteuber.com) · [@lukesteuber.com](https://bsky.app/profile/lukesteuber.com)


## License

MIT. See [LICENSE](LICENSE).

Data sourced from Wikipedia (CC BY-SA), GDELT (open), and Google Trends (fair use for research).
