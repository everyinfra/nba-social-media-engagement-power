# NBA Players Social Media Engagement, Salaries & Performance Dataset

> Cross-linked NBA player Twitter/X engagement metrics, Wikipedia views, salaries, and on-court stats — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-165,384-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`165,384` total rows, `0.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/nba-social-media-engagement-power/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `nba_2017_player_wikipedia.parquet` | 162,817 | 0.37 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_players_stats_combined.parquet` | 446 | 0.04 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_nba_players_with_salary.parquet` | 342 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_br.parquet` | 486 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_players_with_salary_wiki_twitter.parquet` | 239 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_pie.parquet` | 486 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2016_2017_100.parquet` | 100 | 0.02 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |
| `nba_2017_real_plus_minus.parquet` | 468 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/nba-social-media-engagement-power/release |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `nba_2017_player_wikipedia.parquet` | 162,817 | 0.37 MB | column0, names, pageviews, timestamps, wikipedia_handles |
| `nba_2017_players_stats_combined.parquet` | 446 | 0.04 MB | column00, Rk, PLAYER, POSITION, AGE |
| `nba_2017_nba_players_with_salary.parquet` | 342 | 0.03 MB | column00, Rk, PLAYER, POSITION, AGE |
| `nba_2017_br.parquet` | 486 | 0.03 MB | Rk, Player, Pos, Age, Tm |
| `nba_2017_players_with_salary_wiki_twitter.parquet` | 239 | 0.03 MB | column00, Rk, PLAYER, POSITION, AGE |
| `nba_2017_pie.parquet` | 486 | 0.03 MB | PLAYER, TEAM, AGE, GP, W |
| `nba_2016_2017_100.parquet` | 100 | 0.02 MB | PLAYER_ID, PLAYER_NAME, TEAM_ID, TEAM_ABBREVIATION, AGE |
| `nba_2017_real_plus_minus.parquet` | 468 | 0.01 MB | NAME, TEAM, GP, MPG, ORPM |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/nba-social-media-engagement-power/releases/download/v2026.12/nba_2017_player_wikipedia.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("nba_2017_player_wikipedia.parquet")
```

## Schema Preview (`nba_2017_player_wikipedia.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column0` | `VARCHAR` |
| `names` | `VARCHAR` |
| `pageviews` | `VARCHAR` |
| `timestamps` | `VARCHAR` |
| `wikipedia_handles` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Pull live athlete social follower growth and engagement across X, Instagram, and TikTok via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-nbasoc-a&utm_source=github&utm_medium=dataset&utm_campaign=nba-social-media-engagement-power
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset noahgift/social-power-nba and original public platform records) and enriched with reproducible refresh tooling._
