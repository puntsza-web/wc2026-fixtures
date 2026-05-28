# Methodology — Edges WC2026 Open Fixtures (v1.0)

## Scope

72 group-stage matches of the FIFA World Cup 2026:
- 12 groups (A–L) × 6 matches per group = 72 fixtures
- Knockout stages (R32, R16, QF, SF, Final) are intentionally **excluded**
  from v1.0 because the bracket depends on group-stage outcomes that
  haven't happened yet. Knockouts will be added in v2.0 after group
  results resolve, with kickoff metadata derived from the FIFA-published
  per-fixture schedule.

## Source

Group composition: the December 2025 FIFA draw. Team-to-group mapping
lives at `markets/edges/site/src/lib/data/teams.ts` in the Edges
codebase ([github.com/puntsza-web/wc2026-fixtures](https://github.com/puntsza-web/wc2026-fixtures)).

Venue assignments: each of the 12 groups is pinned to one of the 16
official WC2026 host stadia (the same 16 announced by FIFA in 2024).
This is a placeholder pattern; FIFA's per-fixture venue schedule will
replace it when published. Sources for venue list:
- FIFA-published WC2026 host city + stadium list (2024)

Kickoff times: distributed across a realistic SA-evening cycle of 19:00,
20:00, 21:00, 22:00, 23:00 SAST and one 03:00 SAST late slot. The
opening fixture (Mexico vs South Africa, Group A) is pinned to **20:00
SAST on 11 June 2026** — the official tournament-opening kickoff at
Estadio Banorte (Azteca) in Mexico City.

## Derivation logic

Round-robin pairings within each 4-team group follow the standard FIFA
pattern across 3 matchdays:

```
Matchday 1: T1 v T2,  T3 v T4
Matchday 2: T1 v T3,  T2 v T4
Matchday 3: T1 v T4,  T2 v T3
```

Where `T1..T4` are the seeded order of teams in each group per the FIFA
draw.

Time zones: UTC is the authoritative timestamp. SAST is derived as
UTC + 02:00 (South African Standard Time, no DST observed).

## What's deterministic vs placeholder

| field | deterministic? | replacement source for v2 |
|---|---|---|
| `home_team`, `away_team` | yes (FIFA draw) | n/a |
| `home_iso`, `away_iso` | yes (ISO 3166-1) | n/a |
| `group`, `competition` | yes (FIFA draw) | n/a |
| `kickoff_utc`, `kickoff_sast` | **placeholder** | FIFA per-fixture schedule |
| `venue` | **placeholder** | FIFA per-fixture schedule |
| `fixture_slug` | derived from teams + date | will be updated when kickoff dates resolve |

## What's excluded

- Picks, predictions, "best price" data, sample odds, bookmaker comparisons
- Live odds, opening odds, closing lines
- Match results (no results until matches happen — added post-tournament)
- Team rankings, FIFA points, recent form
- Commercial / affiliate URLs

Pick + odds data on the Edges site (https://www.edges.co.za) is editorial
content and is **not** part of this dataset. Anyone re-using this dataset
to build a betting product takes responsibility for sourcing odds
independently and complying with local regulations.

## Update cadence

- **v1.0 (2026-05-28):** Initial publication. 72 fixtures with placeholder
  kickoffs + venues. Group composition from the December 2025 FIFA draw.
- **v1.x:** Minor corrections (typo fixes, ISO code fixes) as discovered.
  Patch releases.
- **v2.0:** First full release after FIFA publishes the per-fixture
  official schedule. Replaces placeholder kickoffs + venues with the
  official data. Adds knockout bracket structure.
- **v3.0:** Post-tournament release. Adds match results, finalises
  knockout fixtures with actual matchups.

Every release is tagged on GitHub, mirrored to jsDelivr, and (for v2.0+)
issued a fresh Zenodo DOI alongside the prior versions.

## License

Creative Commons Attribution 4.0 International (CC-BY-4.0).
You may use, share, and adapt this dataset for any purpose, including
commercially, provided you give appropriate credit. See `LICENSE`.

## Citation

Preferred citation:

> Edges Media (Pty) Ltd (2026). *Edges WC2026 Open Fixtures (v1.0)*
> [Dataset]. https://www.edges.co.za/data/wc2026-fixtures/

`CITATION.cff` provides the machine-readable form.

## Compliance + responsible-gambling notice

This dataset is published for research and education. Gambling is
restricted to adults (18+) under South African law. Gambling can be
addictive; if you or someone you know needs help, the South African
**National Responsible Gambling Programme (NRGP)** offers free help
on **0800 006 008**.

This dataset does NOT contain betting odds, predictions, or
recommendations. It is a factual reference of the tournament structure.

## Contact

Issues or corrections: open a GitHub issue at
[github.com/puntsza-web/wc2026-fixtures](https://github.com/puntsza-web/wc2026-fixtures)
or email editor@edges.co.za.

Edges Media (Pty) Ltd, Cape Town, South Africa.
