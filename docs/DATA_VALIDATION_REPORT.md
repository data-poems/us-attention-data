# Attention Data Validation Report

The earlier blanket authenticity claim is withdrawn. Parsing a JSON file, recognizing an API name, or finding plausible timestamps does not authenticate its contents. This report describes structural checks and limits of the local snapshot; it does not certify provenance, accuracy, or redistribution rights.

## Local structural checks

- The 23 JSON files parse: 10 data files, 10 companion metadata files, and 3 collection catalogs.
- Catalog file paths point to files in the repository root. Historical source filenames in embedded metadata are provenance labels and may refer to inputs that are not included.
- `events_unified.json` contains 34 event annotations in `events` and 143 explicitly hypothetical records in `scenarios`. All scenario flags and original source identifiers are retained. Neither collection is certified as observed measurement data.
- `wikipedia_pageviews.json` has 44 country labels mapped to 20 language editions, with 8 requested article titles. It includes 247 recorded article-request errors. Country labels do not identify reader location, and shared editions are not independent audiences.
- `weekly_trends.json` contains 49 curated weekly summaries. Its scores are not documented as raw API measurements.
- `weekly_attention_timeline.json` contains 51 weeks and 6 regions. All 306 Google Trends components are null. The named historical Google Trends input and the normalization code are absent.
- `gdelt_timeline.json` contains 44 country entries: 30 have nonempty weekly timelines, 3 have empty timelines, and 11 contain errors. `gdelt_weekly_events.json` contains 245 article records in 53 weekly buckets, not measured event totals or tone scores.
- Polling summaries cover 17 countries and 15 historical event annotations. Country timelines use `year` and `favorability`, not `date` and `score`. Source institutions are named, but individual studies and permissions are not documented.

Counts can be reproduced with Python's `json` module by measuring the named collections and inspecting flags, errors, and component values. The file inventory, date coverage, and source-permission gaps are described in the [README](../README.md).

## Limits

No API responses were fetched or compared during these checks. No evidence in this repository supports a blanket claim that all records are authentic API observations, an attention-decay half-life, or publication approval. Precise polling citations, collection and transformation code, and source-specific redistribution permissions remain unresolved.
