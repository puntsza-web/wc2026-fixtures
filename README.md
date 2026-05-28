# Edges WC2026 Open Fixtures

Free open dataset: all 72 group-stage matches of the FIFA World Cup 2026,
with kickoff times in both UTC and **SAST (South African Standard Time, UTC+2)**.

**License:** [Creative Commons Attribution 4.0 International (CC-BY-4.0)](./LICENSE)

**Citation:** see [CITATION.cff](./CITATION.cff)

**Methodology:** see [methodology.md](./methodology.md)

**Live mirror:** https://www.edges.co.za/data/wc2026-fixtures/

---

## What's in the dataset

| file | format | description |
|---|---|---|
| `fixtures.csv` | CSV | 72 group-stage matches, one row per fixture |
| `fixtures.json` | JSON | Same data as JSON array |
| `methodology.md` | Markdown | How it was compiled, sources, limits |
| `LICENSE` | Text | CC-BY-4.0 |
| `CITATION.cff` | YAML | Recommended citation format |

## Fields

| field | type | example | notes |
|---|---|---|---|
| `fixture_slug` | string | `france-vs-senegal-2026-06-11` | URL-safe match identifier |
| `competition` | string | `Group Stage, Group I` | Tournament stage + group |
| `group` | string | `I` | A through L (12 groups) |
| `home_team` | string | `France` | Home team name (English) |
| `home_iso` | string | `fr` | ISO 3166-1 alpha-2 country code |
| `away_team` | string | `Senegal` | Away team name (English) |
| `away_iso` | string | `sn` | ISO 3166-1 alpha-2 |
| `kickoff_utc` | ISO 8601 | `2026-06-11T01:00:00Z` | UTC kickoff |
| `kickoff_sast` | ISO 8601 | `2026-06-11T03:00:00+02:00` | South African Standard Time kickoff |
| `venue` | string | `MetLife Stadium, New Jersey` | Stadium + city |

## What's NOT in the dataset

The Edges site uses this data for editorial picks, sample odds comparisons,
and a slate UI. **None of that lives in this dataset.** Specifically excluded:

- Match picks, predictions, or recommended bets
- Live or sample betting odds
- Bookmaker comparisons
- Any "best price" or "value pick" data
- Any commercial / affiliate URLs

This is a **research dataset**, not a betting product.

## Quick start

```bash
# Direct download from jsDelivr CDN (auto-mirrored from this repo's release tag):
curl -O https://cdn.jsdelivr.net/gh/puntsza-web/wc2026-fixtures@v1.0/fixtures.csv

# Or pandas:
python -c "import pandas as pd; df = pd.read_csv('https://cdn.jsdelivr.net/gh/puntsza-web/wc2026-fixtures@v1.0/fixtures.csv'); print(df.head())"
```

## What this dataset is for

- Research and education on the FIFA WC2026 tournament structure
- South African time-zone convenience for SA-based commentary and academic work
- Citation source for downstream analyses (combine with team rankings, weather,
  or attendance data from your own sources)
- Open-data benchmarking and DOI citations (Zenodo / Kaggle / Figshare / OSF
  mirrors of this same dataset are available)

## What it is NOT for

- Predicting outcomes
- Improving betting odds
- Recommending deposits
- Guaranteeing wagering returns
- Replacing the official FIFA schedule (when the per-fixture official
  schedule is released, replace `KICKOFF_HOURS_SAST` / `VENUES_BY_GROUP`
  in the source extractor)

## Provenance

This dataset is generated from the Edges site's single source of fixture
truth at `markets/edges/site/src/lib/data/fixtures.ts`. The extractor is
[`scripts/extract-wc2026-csv.ts`](https://github.com/puntsza-web/wc2026-fixtures/blob/main/scripts/extract-wc2026-csv.ts).

Group composition is drawn from the December 2025 FIFA draw. Venue
assignments are placeholder-pinned to one of the 16 official WC2026 host
stadia per group; the per-fixture official schedule will replace those
when FIFA publishes it. Kickoff times use a realistic SA-evening
distribution; replace with the official kickoffs when published.

When the per-fixture official schedule lands, this dataset will be updated
and a `v2` release tag will be cut. The DOI and Kaggle versions will be
versioned alongside.

## Compiled by

**Edges Media (Pty) Ltd**, Cape Town, South Africa.
Edges is a free, independent SA-focused football publication for the
FIFA WC2026. We earn commission only when readers sign up at our partner
sportsbooks through our site links. **None of those links appear in this
dataset.**

Contact: editor@edges.co.za

## 18+ only

Gambling research is for adults. This dataset is published for educational
and research use. Gambling can be addictive. Help is free in South Africa:
**NRGP Toll-Free 0800 006 008.**
