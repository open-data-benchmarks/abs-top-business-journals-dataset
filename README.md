# ABS/AJG 4 & 4* Top Business & Economics Journals Bibliography (691K+ Papers)

> Deduplicated Crossref bibliography of 691,933 articles across 139 top ABS 4 and 4* business, finance, and economics journals — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,383,650-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,383,650` total rows, `59.2 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/abs-top-business-journals-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `abs_top_business_journals_dataset.parquet` | 1,383,650 | 59.18 MB | [Download Parquet](https://github.com/open-data-benchmarks/abs-top-business-journals-datas |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `abs_top_business_journals_dataset.parquet` | 1,383,650 | 59.18 MB | 领域, 文章数, 文件夹, publication_date, publication_year |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/abs-top-business-journals-dataset/releases/download/v2026.12/abs_top_business_journals_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("abs_top_business_journals_dataset.parquet")
```

## Schema Preview (`abs_top_business_journals_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `领域` | `VARCHAR` |
| `文章数` | `VARCHAR` |
| `文件夹` | `VARCHAR` |
| `publication_date` | `VARCHAR` |
| `publication_year` | `VARCHAR` |
| `journal` | `VARCHAR` |
| `publisher` | `VARCHAR` |
| `field_zh` | `VARCHAR` |
| `stars` | `VARCHAR` |
| `ajg_2024` | `VARCHAR` |
| `title` | `VARCHAR` |
| `authors` | `VARCHAR` |
| `author_count` | `VARCHAR` |
| `doi` | `VARCHAR` |
| `article_url` | `VARCHAR` |
| `volume` | `VARCHAR` |
| `issue` | `VARCHAR` |
| `pages` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-absj-d&utm_source=github&utm_medium=dataset&utm_campaign=abs-top-business-journals-dataset) for structured `scholar` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/abs-journals and original public open records) and enriched with reproducible refresh tooling._
