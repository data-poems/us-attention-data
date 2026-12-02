---
language:
  - en
tags:
  - attention-metrics
  - metadata
  - united-states
pretty_name: US Attention Data
---

# US Attention Data

Schema and provenance metadata for a collection of attention metrics, polling summaries, and event annotations. **No data snapshots are included in this checkout:** source-specific redistribution permissions are not documented in the repository.

I built the collection for the [one-year](https://dr.eamer.dev/datavis/one-year/) visualization project, which maps US global sentiment over time. Part of the [Data Trove](https://dr.eamer.dev/datavis/data_trove/) collection.

## What's inside

The 10 companion metadata files retain source attributions, field descriptions, and historical counts for the omitted snapshots. Their `record_count` is zero; `historical_record_count` describes the former snapshot, and `availability.data_file` is null. Historical field paths describe a schema, not data available for loading.

| Metadata file | Omitted material and limits |
|---------------|-----------------------------|
| `wikipedia_pageviews_metadata.json` | Pageview timelines using 44 country labels mapped to 20 language editions. These are language-edition proxies, not measurements of readers in those countries. |
| `wikipedia_event_articles_metadata.json` | Daily pageviews for 10 event-linked articles, formerly covering 2025-10-20 to 2026-01-18. |
| `wikipedia_trending_metadata.json` | 500 article summaries with dated entries from 2025-12-20 to 2026-01-18. |
| `trends_data_metadata.json` | Search-interest timelines for 138 terms in the US; recorded dates differed from the stated collection window. |
| `weekly_trends_metadata.json` | 49 curated weekly topic summaries and intensity scores, not documented raw API rankings. |
| `gdelt_timeline_metadata.json` | Media-coverage timelines with gaps and request errors across 44 country entries. |
| `gdelt_weekly_events_metadata.json` | 245 selected article titles and URLs across 53 weekly buckets, not measured event totals or tone scores. |
| `events_unified_metadata.json` | 34 event annotations and 143 separately labeled hypothetical scenarios. Neither collection was certified as observed measurements. |
| `weekly_attention_timeline_metadata.json` | 51 weeks across 6 regions. All 306 Google Trends components were null; normalization code was absent. |
| `unified_data_metadata.json` | Polling summaries for 17 countries, 15 historical event annotations, and regional aggregates without individual study citations. |

The three collection catalogs are `attention_metadata.json`, `dataset_index.json`, and `dataset-metadata.json`. They list zero available datasets. No fetcher, collection pipeline, application build, or automated refresh command is included. The earlier blanket authenticity claim is withdrawn; structural checks do not authenticate API provenance or establish rights to redistribute data.

## Reading the metadata

Run Python from the repository root. This example uses only the standard library and checks the metadata inventory and availability flags:

```python
import json
from pathlib import Path

catalog = json.loads(Path("dataset_index.json").read_text(encoding="utf-8"))
assert catalog["metadata"]["total_datasets"] == 0
for filename in catalog["metadata_files"]:
    metadata = json.loads(Path(filename).read_text(encoding="utf-8"))
    assert metadata["record_count"] == 0
    assert metadata["availability"]["status"] == "not_distributed"
    print(filename, metadata["dataset_name"])
```

### Notebooks

With Jupyter already available, open either notebook from the repository root:

```sh
jupyter notebook demo_notebook.ipynb
jupyter notebook exploration.ipynb
```

The notebooks inspect the retained metadata using Python's standard library. The demo examines the event-linked article schema; the exploration notebook lists the metadata inventory and historical schema descriptions. Neither loads or plots third-party records. No dependency manifest or environment lockfile is included.

## Distribution

- **GitHub**: [data-poems/us-attention-data](https://github.com/data-poems/us-attention-data)
- **Kaggle**: [lucassteuber/us-attention-data](https://www.kaggle.com/datasets/lucassteuber/us-attention-data)
- **HuggingFace**: [lukeslp/us-attention-data](https://huggingface.co/datasets/lukeslp/us-attention-data)

These are documented distribution locations. Mirror contents and earlier Git revisions may still contain the excluded snapshots; they are not covered by this checkout's metadata-only inventory or an established redistribution permission.

## Related

- [one-year visualization](https://dr.eamer.dev/datavis/one-year/)
- [Data Trove](https://dr.eamer.dev/datavis/data_trove/)
- [Trends 2025](https://dr.eamer.dev/datavis/trends-2025/)
- [Wikipedia Attention Analytics](https://dr.eamer.dev/datavis/wiki-attention/)

## Citation

```bibtex
@misc{steuber2026attention,
  title={US Attention Data: Schema and Provenance Metadata},
  author={Steuber, Luke},
  year={2026},
  publisher={GitHub},
  url={https://github.com/data-poems/us-attention-data}
}
```

## License and provenance

[MIT](LICENSE) applies to my original code and documentation, including the schema metadata. It does not grant rights to third-party material. The following source material and its derived snapshots are excluded because the repository does not establish applicable redistribution permissions. Source names and links below identify recorded provenance, not verified permissions.

| Excluded material | Recorded source | Missing documentation |
|-------------------|-----------------|-----------------------|
| Wikipedia pageview snapshots | [Wikimedia Pageviews API](https://wikimedia.org/api/rest_v1/) | Applicable terms for these metric snapshots. Article-content licensing does not establish a license for pageview metrics; the earlier CC0 and CC BY-SA labels were inconsistent. |
| Google Trends snapshots and curated weekly summaries | [Google Trends](https://trends.google.com/) via pytrends; Wikipedia events and news research | Exact source requests, citations for curated material, and applicable redistribution permissions. A library license, generic terms link, or fair-use assertion does not establish permission for these snapshots. |
| GDELT timelines and selected publisher article records | [GDELT Doc API](https://api.gdeltproject.org/api/v2/doc/doc) | Precise applicable redistribution terms, including rights for publisher titles and other source material. |
| Polling summaries and related annotations | Pew Research Center, Gallup, Morning Consult, and unspecified academic sources | Individual study/report citations, fieldwork dates, methodology, and redistribution permissions. Institution names alone do not substantiate individual values. |
| Event annotations, hypothetical scenarios, and regional composites | Consolidated source files named in the companion metadata; some inputs were never included | Source-level citations, ownership or permissions for each input, and reproducible derivations for computed values. Hypothetical flags do not establish ownership or describe observations. |

Restoring a snapshot requires source-level citations and documented permissions covering its records and any derived material. Earlier snapshots remain in Git history for review; reverting their removal would restore material with the same unresolved permissions. I have not verified external mirror contents or source terms offline.
