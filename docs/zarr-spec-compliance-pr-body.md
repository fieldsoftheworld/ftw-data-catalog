## Summary

Implements the **METADATA-ONLY** portion of the work plan in
`docs/zarr-spec-compliance-audit.md` (section B.1) against the Portolan incubating
Zarr profile (`portolan-spec/specs/incubating/zarr.md`, `PORTO-ZARR-001..026`), for
both live FTW Zarr v3 stores:

- `catalog/first-edition/predictions/zarr/collection.json`
- `catalog/first-edition/features/zarr/collection.json`

No pixel data moved, nothing was written to either live store, and no AWS profile
with write access was used — every live read was anonymous/unsigned HTTPS or
`aws s3 --no-sign-request`.

## STAC changes (committed, in effect on merge)

**Both collections:**
- Added a `bands[]` array to the `data` asset (fixes **PORTO-ZARR-004** — the STAC
  Zarr Best Practices "every band SHALL correspond to a `bands[]` entry" rule),
  named per the Best Practices "multiple bands per data variable" convention
  (`"variables[band=<value>]"`).
- Added `nodata: "nan"` on every `bands[]` entry (fixes **PORTO-ZARR-018**).
  Verified truthful by fetching each store's live `variables/zarr.json`: both report
  `"fill_value": "NaN"` — nothing invented.
- Added a `statistics {minimum, maximum}` object on every `bands[]` entry
  (contributes to **PORTO-ZARR-017**, see basis below for each store).
- Added a collection-level `renders` entry with `rescale` (also satisfies
  **PORTO-ZARR-017**, the "second path" — a renderable array needs `statistics`
  *or* `rescale`, not both). Added the `render` extension
  (`stac-extensions.github.io/render/v1.0.0`) to `stac_extensions` on both
  collections to support it.
  - **Open spec question this hits directly**: zarr.md's own "Open questions"
    section notes the `render` extension has no field to pin a `renders` entry to
    one variable's band/time selection. Both stores have a `band` (and, for
    predictions, `time`) dimension inside one data variable, so neither
    `renders` entry added here can say *which* band or timestep it describes —
    it only documents a sensible global display stretch. Per zarr.md's own
    stopgap text, this is enough to satisfy 017 as written today, but it does not
    give a renderer enough information to pick, e.g., `field` 2024 vs.
    `field_boundaries` 2025 for an 8-bit tile. Not something this PR can fix —
    it needs an upstream change to the `render` extension or to this profile.
- `predictions` also gains the `cube:variables`-declared band dimension already
  present (unchanged) — only `bands[]`/`renders`/`stac_extensions` were added.

**predictions-specific:**
- 3 `bands[]` entries: `non_field_background`, `field`, `field_boundaries`.
  `statistics: {minimum: 0.0, maximum: 1.0}` on all three.
  **Basis**: these are PRUE softmax outputs — architecturally bounded to `[0, 1]`
  by construction (a softmax over the 3 classes), not just a guess. Verified
  empirically too: fetched and decoded (zstd, `sharding_indexed`) the coarsest
  live overview-level shard (`8192x/variables`, both timesteps, 2026-12-07) and
  measured real per-band min/max — observed min ≈ `1e-7`–`1e-10`, max exactly
  `1.0`, for both 2024 and 2025. Cheap (~450 KB/shard) because the coarsest
  overview level is tiny; no full-resolution data was fetched.
  `renders.field_probability.rescale = [[0, 1]]`.

**features-specific:**
- 10 `bands[]` entries, named and ordered from the live `band` coordinate array
  (fetched and decoded 2026-12-07, `vlen-utf8` + zstd): `s2med_harvest:B02/B03/
  B04/B08/N_VALID_PIXELS`, `s2med_planting:B02/B03/B04/B08/N_VALID_PIXELS`. This
  corrects the audit's earlier guess at these names (it had only partially
  decoded the array).
- Added `cube:dimensions.band` (previously **missing entirely** — only
  `time`/`x`/`y` were declared) with all 10 values, and a `cube:variables`
  entry for `variables` — addresses **spec-gap #3** in the audit ("no rule
  catches band names trapped in a coordinate array when there's one variable")
  by giving `features` the same `cube:dimensions.band`/`bands[]` visibility
  `predictions` already had.
- **Reflectance bands (B02/B03/B04/B08, 8 of the 10 entries)**:
  `statistics: {minimum: 0.0, maximum: 1.0}`. **Basis stated honestly, as
  instructed — not sampled numerically.** This store has no pyramid, so
  there is no cheap low-resolution level to sample (unlike predictions); a
  real sample would mean pulling a multi-hundred-MB shard. Used the documented
  nominal Sentinel-2 L2A surface-reflectance range instead (ESA/Copernicus
  official product range, `0.0`–`1.0`), which is conservative — some bright
  targets/clouds in official L2A products are documented to occasionally
  exceed `1.0` slightly, so this is a reasonable but not hard ceiling. This
  store's own `float32` storage and the catalog's existing `features/2024`
  and `features/2025` COG collections give no additional scale-factor
  documentation (they also just say `data_type: float32` with no stated
  units), so `0.0`–`1.0` fractional reflectance is the best-documented,
  most conservative basis available without reading pixel data.
- **`N_VALID_PIXELS` bands (2 of the 10 entries)**: `statistics: {minimum: 0.0,
  maximum: 20.0}`. Basis: `catalog/first-edition/features/README.md` documents
  "~5–10 quality-masked Sentinel-2 scenes" per tile/season; `20` is a
  deliberately conservative (doubled) ceiling on that project-documented
  figure, not a measured maximum across the whole store — flagged here rather
  than presented as a precise number.
- `renders.visual.rescale = [[0, 0.3]]` — a commonly documented Sentinel-2
  true-color display stretch (e.g., the Sentinel Hub/EO Browser default), not
  derived from this store's actual values. Also hits the band/time-pinning
  open question above (10 bands span 2 seasons, cannot be addressed as "the
  3 visible-light bands of one season" by `renders` alone).

## Store-side attribute patch — STAGED, NOT APPLIED

`scripts/zarr-attr-patches/predictions-zarr.json` + `scripts/zarr-attr-patches/README.md`:
a byte-for-byte copy of the live `predictions` root `zarr.json` (fetched
2026-12-07) with exactly one change — the `multiscales` zarr-convention UUID
(`d35379db-88df-4056-af3a-620245f8e347`, confirmed against the convention's own
`README` on `zarr-conventions/multiscales`) appended to `zarr_conventions`.
Half-fixes **PORTO-ZARR-002** for `predictions` (the store already has `proj:`
and `spatial:` declared by UUID and already has multiscales *content* — just not
the UUID declaration). **Not applied** — this branch has no write access to the
FTW/`tge-labs` AWS account. The README gives the exact `aws s3 cp` command
(plain form, `--region us-west-2`, no custom endpoint — this bucket is a plain
AWS S3 bucket per `catalog.publish.yaml`, not the Source Cooperative gateway) for
whoever holds those credentials to run.

No patch is staged for `features`: it has no `multiscales` attribute at all (no
pyramid exists yet), so declaring the convention UUID there would be false
metadata. That store's multiscales UUID + conformant `layout` declaration should
be added in the same pass that builds its pyramid (see Deferred, below).

## Deferred to the pyramid/data-reprocessing job (NOT attempted here)

Per the audit's own B.2 section and this task's explicit instruction:

- **PORTO-ZARR-011/012/013/014 (predictions)** — the existing `datasets`-keyed
  pyramid declaration is real and live but not in the convention's required
  `layout` form. Rewriting it is metadata-only *in principle* but high-risk/
  fiddly (the `datasets` fields don't map 1:1 onto `layout`'s
  `asset`/`transform.scale`/`transform.translation` shape) — the audit budgets
  ~1 day for a careful rewrite, done once, ideally when `features` gets its new
  pyramid so both land in the correct form together. **Not done in this PR.**
- **PORTO-ZARR-011 (features)** — no pyramid exists; building one is a real
  data-reprocessing job (see sizing below).
- **PORTO-ZARR-022 (both)** — no time-series-chunked twin published; SHOULD,
  not MUST; would mean publishing a second copy of each store with different
  chunking. Out of scope for a metadata-only pass.
- **PORTO-ZARR-023 (both)** — finest-level chunks (2048×2048 predictions,
  4096×4096 features) exceed the 256–1024 SHOULD ceiling; fixing requires a
  full array rewrite (Zarr v3 has no in-place rechunk). The audit recommends
  folding this into the `features` pyramid-build job (write the new pyramid
  directly at a conformant chunk size) rather than rechunking twice.
- **PORTO-ZARR-019 (both, SHOULD)** — no alpha band exists on either store;
  per this task's explicit instruction, no `nodata`/alpha metadata was invented
  to paper over this. Both stores still rely on the (now STAC-declared)
  `nodata: "nan"` for partial coverage. Fixing 019 for real means adding a
  4th alpha band to the data, which is data reprocessing, not metadata.

## Features store sizing (for scoping the pyramid job)

Added to `docs/zarr-spec-compliance-audit.md`, section B.2 item 6. **Measured
exactly, not estimated** — unsigned `aws s3 ls --no-sign-request --region
us-west-2 --recursive --summarize` against the real write bucket succeeds
directly (no credentials needed, no sampling/extrapolation required):

- **`variables` array: 363,992 shard objects, 149,912,718,411,813 bytes ≈
  149.91 TB (≈136.3 TiB).**
- Method: scoped per `(time, band)` pair — `variables/c/<t>/<b>/`, 20
  combinations (2 times × 10 bands) — 20 parallel `aws s3 ls --recursive
  --summarize` calls (~15–20 s each), parsed and summed. Needed because shard
  *counts* are nearly uniform across bands (~43–44% of the dense
  41,856-shards-per-band/time upper bound — much higher occupancy than this
  audit originally guessed) but shard *bytes* are not: the two
  `N_VALID_PIXELS` bands compress to ~1.5–1.6 TB per timestep vs. ~9.0 TB for
  each reflectance band, so no single band's size can be multiplied by 10.
- Coordinate arrays (`band`, `time`, `x`, `y`, `spatial_ref`) add a negligible
  ~39 MB on top.
- **Projected pyramid total ≈ 149.91 TB × 4/3 ≈ 200 TB**, using the same
  "a 14-level power-of-2 pyramid adds ~33%" rule the audit already applied to
  `predictions`, now grounded in a real level-0 size instead of a dense
  upper-bound guess.

## What remains blocked on FTW-account write credentials

- Applying `scripts/zarr-attr-patches/predictions-zarr.json` (the one-line
  `multiscales` UUID addition) — needs `aws s3 cp` write access to
  `s3://us-west-2.opendata.source.coop/tge-labs/ftw-global-data/`.
- Everything in "Deferred to the pyramid/data-reprocessing job" above needs the
  same write access, plus actual compute time, once someone picks up that job.
- `file:size` on both `data` assets (a `core.md` recommendation the audit
  flagged as missing, not a `PORTO-ZARR` MUST) was **not** added in this PR —
  it wasn't in this task's explicit scope, and adding it for only one store
  (we now have a real number for `features`; `predictions`' real size was not
  measured here) would be inconsistent. The real `features` number is now on
  record in the audit doc for whoever backfills `file:size` on both.

## PORTO-ZARR id accounting

| ID | Status this PR |
|---|---|
| 001, 003, 005–010, 015, 016, 020, 021, 024–026 | Unaffected — already PASS/N/A, no action needed |
| 004 | **Fixed** (both stores) — `bands[]` added |
| 017 | **Fixed** (both stores) — `statistics` + `renders.rescale` added |
| 018 | **Fixed** (both stores) — truthful `nodata: "nan"` added |
| 002 | **Half-fixed, staged, not applied** (predictions) — multiscales UUID patch written to `scripts/zarr-attr-patches/`, blocked on write credentials. **Not touched** (features) — no multiscales content exists yet to declare |
| 011, 012, 013, 014 | **Deferred** (predictions: `layout`-form rewrite; features: no pyramid exists) — data-reprocessing job, sized above for features |
| 019, 022, 023 | **Deferred** (both, all SHOULD) — require data reprocessing/rewrites, not metadata |

## Validation

`tests/test_links.py`, `tests/test_git_ext.py`, `tests/test_publish.py`,
`tests/test_scaffolds.py`, `tests/test_stac_valid.py` (stac-check, 629 STAC
objects, schema-valid — the two edited collections show only pre-existing
`self`-link/`title` best-practice warnings, nothing new or schema-breaking),
and `tests/test_portolan_conformance.py` (rashid, Portolan 0.3 conformant) all
pass locally, matching `.github/workflows/ci.yml`.
