---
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

A static collection of Wikipedia pageviews, Google Trends search-interest snapshots, GDELT media-coverage records, polling summaries, and event annotations. Coverage and provenance vary by file; the collection includes curated summaries and hypothetical scenarios.

I built this dataset for the [one-year](https://dr.eamer.dev/datavis/one-year/) visualization project, which maps US global sentiment over time. Part of the [Data Trove](https://dr.eamer.dev/datavis/data_trove/) collection.

## Limits

- **Wikipedia country labels are language-edition proxies, not measurements of readers in those countries.** Several labels share the same edition. Do not sum them as independent country audiences. Failed article requests are recorded in `errors`.
- **Weekly trends are curated.** `weekly_trends.json` contains narrative selections and intensity scores; it does not establish the top searches measured by an API.
- **All 306 Google Trends components in `weekly_attention_timeline.json` are null.** The file contains Wikipedia and GDELT components plus derived regional scores. Its historical source list names `google_trends_interest.json`, which is absent here; `trends_data.json` is not documented as a replacement. Normalization code is not included.
- **Hypothetical scenarios are separate from event annotations.** In `events_unified.json`, `events` contains 34 annotations and `scenarios` contains 143 explicitly hypothetical records. The schema is version 3.1. Consumers that previously read all 177 records from `events` must read `scenarios` separately if needed. The other 34 annotations are not independently verified observations.
- Polling values and event impact scores lack precise source citations and a reproducible derivation. They are summaries and annotations, not certified measurements. These snapshots do not establish an attention-decay rate or a cross-source correlation.
- This repository contains static JSON snapshots and example notebooks. It does not include a fetcher, collection pipeline, application build, or automated refresh command.

## What's inside

| File | Contents | Coverage and limits |
|------|----------|---------------------|
| `wikipedia_pageviews.json` | 44 country labels, 20 language editions, 8 requested article titles | Daily records: 2025-01-01 to 2025-12-19; week starts: 2024-12-30 to 2025-12-15. Coverage varies by article and edition; errors are retained. |
| `wikipedia_event_articles.json` | 10 articles, 91 daily records each | 2025-10-20 to 2026-01-18. |
| `wikipedia_trending.json` | 500 articles | Dated entries: 2025-12-20 to 2026-01-18; not every article appears every day. |
| `trends_data.json` | 138 search terms, US region | Dated entries: 2025-01-05 to 2025-12-14. The embedded collection window says 2025-01-06 to 2025-12-18. |
| `weekly_trends.json` | 49 curated weekly summaries | 2025-01-06 to 2025-12-14. Topics and intensity scores are curated, not raw API rankings. |
| `gdelt_timeline.json` | 44 country entries; 30 have nonempty weekly data | Week starts: 2024-12-30 to 2025-12-15. Eleven entries have errors and three have empty timelines. |
| `gdelt_weekly_events.json` | 245 article records across 53 weekly buckets | 2025-01-01 to 2025-12-31. These are selected article titles and URLs, not total event counts or tone scores. |
| `events_unified.json` | 34 event annotations and 143 separate hypothetical scenarios | Dated annotations: 1954-06-18 to 2023-10-07; 19 other annotations have only week numbers. Scenarios: 2025-01-01 to 2025-12-24. |
| `weekly_attention_timeline.json` | 51 weekly entries across 6 regions | Week starts: 2024-12-30 to 2025-12-15. All 306 Google Trends component values are null. |
| `unified_data.json` | 17 countries, 15 historical event annotations, 2 metric groups, 4 regions | Country timeline years vary from 2003 to 2025; event dates run from 1954-06-18 to 2023-10-07. Polling citations are incomplete. |

Each of the 10 data files has a companion `*_metadata.json` file. The three collection catalogs are `attention_metadata.json`, `dataset_index.json`, and `dataset-metadata.json`.

## Loading the data

Run Python from the repository root. JSON loading uses only the standard library:

```python
import json

with open("wikipedia_pageviews.json", encoding="utf-8") as f:
    pageviews = json.load(f)

with open("events_unified.json", encoding="utf-8") as f:
    event_data = json.load(f)
annotations = event_data["events"]
hypothetical_scenarios = event_data["scenarios"]
```

The files are nested JSON, not uniform tables. For example, pageview timelines live under `countries[code]["articles"][title]`, and search-interest timelines under `terms[term]["data"]`.

### Notebooks

With Jupyter already available, open either notebook from the repository root:

```sh
jupyter notebook demo_notebook.ipynb
jupyter notebook exploration.ipynb
```

Both notebooks require Python, pandas, and Matplotlib. The demo also imports seaborn, and the exploration notebook imports NumPy. The demo explores the 10 event-linked Wikipedia articles. The exploration notebook plots curated weekly scores, event annotations, and polling summaries with the limits described above. No dependency manifest or environment lockfile is included.

### D3.js

In an existing D3 page served alongside the JSON files:

```javascript
const pageviews = await d3.json("wikipedia_pageviews.json");
const gdelt = await d3.json("gdelt_weekly_events.json");
```

## Distribution

- **GitHub**: [data-poems/us-attention-data](https://github.com/data-poems/us-attention-data)
- **Kaggle**: [lucassteuber/us-attention-data](https://www.kaggle.com/datasets/lucassteuber/us-attention-data)
- **HuggingFace**: [lukeslp/us-attention-data](https://huggingface.co/datasets/lukeslp/us-attention-data)

These are documented distribution locations; mirror contents may differ from this snapshot.

## Related

- [one-year visualization](https://dr.eamer.dev/datavis/one-year/)
- [Data Trove](https://dr.eamer.dev/datavis/data_trove/)
- [Trends 2025](https://dr.eamer.dev/datavis/trends-2025/)
- [Wikipedia Attention Analytics](https://dr.eamer.dev/datavis/wiki-attention/)

## Citation

```bibtex
@dataset{steuber2026attention,
  title={US Attention Data},
  author={Steuber, Luke},
  year={2026},
  publisher={GitHub},
  url={https://github.com/data-poems/us-attention-data}
}
```

## License and provenance

[MIT](LICENSE) applies to my original code and documentation. It does not grant rights to third-party data. I have not established a single redistribution license for the full collection.

| Material | Recorded provenance | Permission documentation in this repository |
|----------|---------------------|---------------------------------------------|
| Wikipedia pageview files | [Wikimedia Pageviews API](https://wikimedia.org/api/rest_v1/); project, article, and date fields | API attribution is recorded, but applicable terms for these metric snapshots are not included. Article-content licensing does not establish the license of pageview metrics. Earlier CC0 and CC BY-SA labels were inconsistent and are not treated as verified permissions. |
| Google Trends files | [Google Trends](https://trends.google.com/) via pytrends; term, region, and date fields; weekly summaries also cite news research | Exact requests and redistribution permissions are not documented. A library license, generic terms link, or fair-use assertion does not establish permission for these snapshots. |
| GDELT files | [GDELT Doc API](https://api.gdeltproject.org/api/v2/doc/doc); query and timestamps; weekly records include article URLs | Source attribution is retained. A copy or precise citation of applicable redistribution terms is absent; article titles and other publisher material may have separate rights. |
| Polling summaries in `unified_data.json` and related event annotations | Pew Research Center, Gallup, Morning Consult, and unspecified academic sources | Study/report citations, fieldwork dates, methodology, and redistribution permissions are missing. Institution names alone do not substantiate individual values. |
| Curated event annotations and hypothetical scenarios | Source identifiers and hypothetical flags in `events_unified.json` | Source-level citations and rights documentation are incomplete. Hypothetical records are not API observations. |

Source-specific citations and permissions need review before further redistribution. Existing third-party records and source attributions are retained pending that review.
