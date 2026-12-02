# Part D Jan 1 formulary monitor

Flags every Medicare Part D formulary change that takes effect on Jan 1, plan by plan and brand by brand, by comparing the CMS plan year 2026 and 2027 formulary files. Output is a single-file dashboard: [`index.html`](index.html).

## What it does
- Compares each continuing plan's 2026 and 2027 formulary for every branded drug: coverage added/dropped, tier moves, prior auth, step therapy and quantity limit changes.
- Weights changes by current plan enrollment and rolls them up by brand, therapy area and plan sponsor.
- Compares the Oct and Nov releases of the 2027 files to catch changes CMS makes before Jan 1.
- Runs data checks before anything is published.
- Brands to track are set in `config/brands.csv`; any brand in the formulary files can be added.

## Data (public, not included in this repo)
Place files under `data/raw/` as listed in `manifest/ingest_log.csv`:
- CMS Monthly Prescription Drug Plan Formulary and Pharmacy Network Information: releases 2026-09-16 (PY2026), 2026-10-08 and 2026-11-18 (PY2027)
- CMS Monthly Contract and Enrollment Summary (CPSC), Nov 2026
- NLM RxNorm full release, Nov 2, 2026
- CMS Medicare Part D Prescribers by Provider and Drug, DY2024 (loaded for the next step, prescriber targeting)

## Run
```
python3 -I scripts/ingest.py .        # fingerprint + extract raw files (rerun-safe)
python3 scripts/run.py .              # SQL layers -> outputs/ (about 7 seconds)
python3 scripts/build_dashboard.py .  # outputs/ -> dashboard/jan1_access_monitor.html
```
Requires Python 3.10+ and `duckdb` (`pip install duckdb`).

## Layout
- `sql/10_clean` load the CMS files; plan year is read from `CONTRACT_YEAR` inside each file
- `sql/20_curated` brand-to-product map (RxNorm), brand position on each formulary, plan-to-formulary map with enrollment
- `sql/30_marts` Jan 1 changes; continuing plans collapse to (2026, 2027) formulary pairs so each change is computed once and joined back to plans
- `sql/90_checks` data checks

## Caveats
- Members are total plan enrollment, not users of a brand.
- A brand counts as covered if any of its products is on the formulary.
- Plans that end in 2027 are excluded; public files don't show where their members move.
- Tiers are compared within the same plan across years; plans can restructure tiers, so a tier move is a flag to check.
- CMS suppresses enrollment counts under 11 (treated as 0).

## Adapting to R
The logic is plain SQL on DuckDB, so it can run from R through `DBI` + `{duckdb}` (or `{dbplyr}`), orchestrated with `{targets}` (`format = "file"` on the raw files so a new release reruns only what depends on it, dynamic branching per brand) and `{pointblank}` for the checks.
