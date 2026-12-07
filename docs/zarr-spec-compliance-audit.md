# FTW Zarr stores vs. the Portolan incubating Zarr profile — compliance audit

Date: 2026-12-07
Scope: the two live, public FTW global Zarr v3 stores and their STAC collections in this
repo, audited against `specs/incubating/zarr.md` / `PORTO-ZARR-001..026` in
`portolan-spec` (checked out at `/Users/cholmes/repos/portolan-spec`).

Stores audited (read-only, live):

- **predictions** — `https://data.source.coop/ftw/global-data/predictions/zarr/alpha/global.zarr`
  STAC: `catalog/predictions/zarr/collection.json` (asset `data`)
- **features** — `https://data.source.coop/ftw/global-data/features/zarr/alpha/global.zarr`
  STAC: `catalog/features/zarr/collection.json` (asset `data`)

The live registry (`data.source.coop/.../collection.json`) was diffed against the repo copies.
Only cosmetic differences (link ordering, extra `AGENTS.md`/`README.md`/`related` links) were
found — nothing that changes any verdict below. All verdicts are based on the repo copy.

## A. Rule-by-rule compliance

Legend: **PASS** / **FAIL** / **N/A** (requirement does not apply to this store's shape of data).
"Evidence" is what was actually measured, not inferred.

| ID | Rule (paraphrased) | predictions | features |
|---|---|---|---|
| PORTO-ZARR-001 | Store MUST be Zarr v3 | **PASS** — `zarr_format: 3` at root | **PASS** — `zarr_format: 3` at root |
| PORTO-ZARR-002 | MUST declare `proj:`, `spatial:`, and (when a pyramid is required) `multiscales` in `zarr_conventions`, each by UUID | **FAIL** — root `zarr_conventions` lists only `proj:` (`f17cb550-…`) and `spatial:` (`689b58e2-…`). No `multiscales` UUID (`d35379db-88df-4056-af3a-620245f8e347`) anywhere, despite a `multiscales` attribute key being present and a pyramid being required (see 011) | **FAIL** — same two conventions declared; no pyramid and no multiscales convention at all |
| PORTO-ZARR-003 | MUST be `https` with CORS `Access-Control-Allow-Origin` | **PASS** — `curl -H "Origin: https://example.com"` on `zarr.json` returns `access-control-allow-origin: *` | **PASS** — same, `access-control-allow-origin: *` |
| PORTO-ZARR-004 | STAC asset MUST follow Zarr Best-Practices asset organization (incl. media type, and a `bands[]` entry per band) | **FAIL** — asset `data` has no `bands` array at all, violating "every band SHALL correspond to an entry in the `bands` array" (best-practices §Asset Organization/Bands Representation). Media-type string itself (`application/vnd.zarr; version=3; profile=multiscales`) is correctly formed per the best-practices `profile` recommendation | **FAIL** — no `bands` array either (10 bands exist only as values of the `band` coordinate array, see gap C.3). Media type `application/vnd.zarr; version=3` is correctly formed |
| PORTO-ZARR-005 | `s3://` href MAY be given beside `https` | **N/A** — not provided; MAY, no violation | **N/A** — not provided |
| PORTO-ZARR-006 | Renderable array MUST have affine `spatial:transform` | **PASS** — declared at group (root) level; spatial convention explicitly allows group-level declaration when there is one renderable array per group | **PASS** — same |
| PORTO-ZARR-007 | Spatial axes MUST be last two dims, Y before X | **PASS** — `variables` array `dimension_names: [time, band, y, x]` | **PASS** — same `[time, band, y, x]` |
| PORTO-ZARR-008 | Arrays MUST be C order | **PASS** — no `transpose` codec in the chain; v3 default | **PASS** — same |
| PORTO-ZARR-009 | SHOULD carry `proj:code` | **PASS** — `"proj:code": "EPSG:4326"` | **PASS** — same |
| PORTO-ZARR-010 | SHOULD carry `proj:projjson` if no `proj:code` | **N/A** — `proj:code` present | **N/A** — same |
| PORTO-ZARR-011 | Finest level needing >4 chunks MUST have a pyramid, in the `layout` form | **FAIL** — finest level needs ~41,856–94,080 shards (see below), well over 4. A 14-level pyramid *does* exist (groups `.`, `2x`, `4x`, … `8192x`, all live and real — confirmed by fetching `2x/variables/zarr.json` and `8192x/variables/zarr.json`), but it is declared as a `datasets` list (`{tile_matrix_set, resampling_method, datasets:[{path, factor, crs, spatial:transform, spatial:shape}, …]}`), not the convention's required `layout` key (`{asset, transform:{scale,translation}, derived_from}`). Per the multiscales spec, `layout` is the sole required field; a `datasets`-keyed object is not a conformant declaration, so no standard multiscales-aware Zarr v3 reader can discover this pyramid via the convention | **FAIL** — no `multiscales` attribute at all (confirmed: root attrs omit it; `GET …/global.zarr/2x/zarr.json` → `404`). Finest level: shard is 12288×12288 (y,x); `ceil(4007517/12288)=327 × ceil(1566049/12288)=128 = 41,856` shards to cover one band/timestep — far over 4 |
| PORTO-ZARR-012 | Coarsest level MUST fit in ≤4 chunks | **FAIL** (by association with 011 — no conformant pyramid to certify) — numerically the actual `8192x` level (shape `[2,3,192,490]`, shard `256×512`) *would* fit in 1 shard if the declaration were conformant | **N/A** — no pyramid exists to assess |
| PORTO-ZARR-013 | Each `layout` entry MUST carry `spatial:transform` + `spatial:shape` | **FAIL** — the per-level entries do carry both fields, but under the `datasets` key, not `layout`, so the requirement (which is scoped to `layout` entries) has no conformant entries to satisfy | **N/A** |
| PORTO-ZARR-014 | Levels SHOULD step by factor of 2 | **PASS** (numerically) — factors run `1,2,4,8,16,32,64,128,256,512,1024,2048,4096,8192` | **N/A** |
| PORTO-ZARR-015 | Append MUST target level-0 group, not store root | **N/A** — process rule; not testable by static read, no append observed | **N/A** |
| PORTO-ZARR-016 | Store with >1 data variable MUST declare `cube:variables` | **N/A** — exactly one data variable (`variables`) per store; rule does not trigger. (Predictions' collection.json declares `cube:variables` anyway — harmless extra metadata, not required) | **N/A** — one data variable; features' collection.json has no `cube:variables`, consistent with non-requirement |
| PORTO-ZARR-017 | Renderable array MUST carry `statistics` (on a `bands` entry) or a `renders` `rescale` | **FAIL** — no `bands` array (so no `statistics`), no `renders` entry in collection.json. Not exempt (float32, not 8-bit) | **FAIL** — same: no `bands`, no `renders`, float32 not exempt |
| PORTO-ZARR-018 | Renderable array SHOULD declare `nodata` on `bands` entry | **FAIL** — no `bands` array to carry it. (Zarr-level `fill_value: "NaN"` exists but isn't STAC-declared nodata) | **FAIL** — same; Zarr `fill_value: "NaN"` present but undeclared in STAC |
| PORTO-ZARR-019 | Store with partial coverage SHOULD carry alpha band instead | **FAIL** (SHOULD) — near-global bbox (`-56.9..83.7°` lat) almost certainly has partial (land/valid-pixel) coverage; no `alpha` band exists among the 3 PRUE classes; relies on undeclared NaN fill | **FAIL** (SHOULD) — same reasoning; 10 bands, none named `alpha`, relies on undeclared NaN fill |
| PORTO-ZARR-020 | MUST NOT require reading >8 samples per sample drawn (chunk non-spatial factor) | **PASS** — inner chunk `[time=1, band=1, y=2048, x=2048]` → factor `1×1=1` | **PASS** — inner chunk `[time=1, band=1, y=4096, x=4096]` → factor `1×1=1` |
| PORTO-ZARR-021 | Non-spatial dims SHOULD have chunk length 1 (band exempt) | **PASS** — inner chunk time=1, band=1 (exempt anyway) | **PASS** — same, time=1, band=1 |
| PORTO-ZARR-022 | Time-series-chunked store SHOULD ship a display-chunked twin | **FAIL** (SHOULD) — only one chunk layout published; current layout (large X/Y chunks, length-1 time) is display-oriented, no time-series-chunked copy exists (or vice versa) | **FAIL** (SHOULD) — same, single layout only |
| PORTO-ZARR-023 | Chunks SHOULD be 256–1024 samples on X/Y | **FAIL** — finest-level inner chunk is 2048×2048, 2× over the ceiling. (Overview levels are better: `2x` inner chunk is 512×512, in range) | **FAIL** — only level, inner chunk is 4096×4096, 4× over the ceiling |
| PORTO-ZARR-024 | Shard MAY be larger on X/Y | **N/A** (MAY, exercised) — shard 8192×8192 ⊃ inner chunk 2048×2048 | **N/A** (MAY, exercised) — shard 12288×12288 ⊃ inner chunk 4096×4096 |
| PORTO-ZARR-025 | Shard MUST NOT span non-spatial dims by product >8 | **PASS** — shard `[time=1, band=3, …]` → factor `1×3=3` | **PASS** — shard `[time=1, band=1, …]` → factor `1×1=1` |
| PORTO-ZARR-026 | Every codec in the chain SHOULD have a JS implementation | **PASS** — `variables` array codec chain is `sharding_indexed` → `bytes` → `zstd`, index codecs `bytes`+`crc32c` — all on the explicit allow-list. *Caveat*: the non-renderable `band` coordinate array uses `vlen-utf8` (confirmed by fetching and zstd-decompressing its chunk), which is not on the explicit allow-list, though JS Zarr readers (zarrita.js) generally support it | **PASS** — identical codec chain on `variables`; same `vlen-utf8` caveat on its `band` coordinate array |

### Summary counts

| Store | PASS | FAIL | N/A |
|---|---|---|---|
| predictions | 11 | 10 | 5 |
| features | 10 | 8 | 8 |

**predictions FAIL list:** 002 (multiscales convention undeclared), 004 (no `bands` array), 011 (pyramid not in `layout` form), 012 (unverifiable — same root cause), 013 (unverifiable — same root cause), 017 (no display range), 018 (no nodata declaration), 019 (no alpha band), 022 (no time-series twin), 023 (finest-level chunks 2048 > 1024 ceiling).

**features FAIL list:** 002 (multiscales convention undeclared — moot without a pyramid, but still unfulfilled), 004 (no `bands` array), 011 (no pyramid at all), 017 (no display range), 018 (no nodata declaration), 019 (no alpha band), 022 (no time-series twin), 023 (chunks 4096 > 1024 ceiling).

## B. Implementation work plan

### B.1 — METADATA-ONLY fixes

These change STAC JSON in `ftw-portolan` and/or `zarr.json` attributes on the store; no
pixel data moves.

**STAC collection JSON (`catalog/predictions/zarr/collection.json`, `catalog/features/zarr/collection.json`):**

1. Add a `bands` array to the `data` asset in both collections (fixes 004, unblocks 017/018).
   - predictions: 3 entries, `name` = `variables[band=non_field_background]`,
     `variables[band=field]`, `variables[band=field_boundaries]` (per the STAC Zarr
     Best-Practices "multiple bands per data variable" pattern), each carrying `statistics.minimum/maximum`
     (softmax output, so `[0.0, 1.0]`) and `nodata: NaN`.
   - features: 10 entries, `name` = `variables[band=<value>]` for each value of the `band`
     coordinate array (recovered from the live store: `s2med_harvest:B02`,
     `s2med_harvest:B03`, `s2med_harvest:B04`, `s2med_harvest:B08`, `N_VALID_PIXELS`,
     `s2med_planting:B02`, `s2med_planting:B03`, `s2med_planting:B04`,
     `s2med_planting:B08`, `N_VALID_PIXELS` — confirm the exact 10 via a full chunk fetch
     before publishing, the audit above only decoded a leading run). Each entry needs
     real reflectance/valid-pixel-count `statistics` (needs a one-off scan of the data —
     see B.2 for cost) and `nodata`.
   - Add `cube:dimensions.band` to `catalog/features/zarr/collection.json` (currently
     missing the `band` dimension entirely — only `time`/`x`/`y` are declared).
2. Add a `renders` entry with `rescale` to both collections as the display-range
   alternative/companion to `statistics` (fixes 017 even before per-band statistics exist).
3. Fix the `type` media type's `profile` param on **features** if its pyramid ships (see
   B.2) — add `; profile=multiscales` to match the predictions pattern.
   Effort: **small, ~2–4 hours** total for both collections (metadata authoring + a short
   script to pull real min/max per band from the arrays — one pass over compressed chunk
   headers/statistics if available, or a coarse-level scan using the lowest multiscale
   level once it exists, not the full-resolution array).

**Zarr `zarr.json` attribute edits (both stores, root group):**

4. Add the multiscales convention UUID (`d35379db-88df-4056-af3a-620245f8e347`) to
   `zarr_conventions` on **predictions** (it's needed regardless of B.2's reformatting, and
   can be added today — fixes half of 002).
5. Add an `alpha` band or an explicit STAC `nodata` declaration (see B.1 item 1) to cover
   019/018 — this is really the STAC edit above, listed here for completeness since the
   rule talks about the "array," but the actual conformant fix is the STAC `bands[].nodata`.
   Effort: **trivial, <1 hour** — these are root-group attribute patches (`zarr.json` PUT),
   no array data touched. Blocked only by write access to the store (none exercised in
   this audit — read-only).

Note: fixing predictions' **multiscales declaration form** (002/011/012/013 — moving from
`datasets` to a conformant `layout` list) is *also* metadata-only in principle (the pyramid
data already exists, just mis-described), but it is high-risk/fiddly because `layout`
entries reference assets by relative path with `derived_from` chaining, and the existing
group names (`2x`, `4x`, …) and `factor`/`crs` fields don't map 1:1 onto `layout`'s
`asset`/`transform.scale`/`transform.translation` shape. Budget **~1 day** for a careful
rewrite + validation against the `multiscales` JSON schema, done once (not per-store,
since features will get a *new* pyramid under B.2 and should go straight to the correct
form).

### B.2 — DATA REPROCESSING

6. **Build a pyramid for `features`** (fixes 011 for features, biggest real-world win —
   this is what makes features web-tileable at all; currently z-any-zoom reads hit the
   native 10 m grid, 10–16 s/tile per the Phase 3 measurements).
   - Source array: `[time=2, band=10, y=1,566,049, x=4,007,517]` float32.
   - Dense upper bound if every pixel were populated: `2 × 10 × 1,566,049 × 4,007,517 × 4
     bytes ≈ 502 TB` for level 0 alone. Actual data is almost certainly a small fraction of
     that — Zarr only materializes written chunks/shards, and this is a land-only
     mosaic (oceans/no-data regions cost ~nothing beyond a missing shard-index entry).
     **Measured, not estimated** (2026-12-07, follow-up to this audit): an unsigned
     (`--no-sign-request`) `aws s3 ls --recursive --summarize` against the real write
     bucket (`s3://us-west-2.opendata.source.coop/tge-labs/ftw-global-data/features/zarr/alpha/global.zarr/`,
     `--region us-west-2`, read-only, no credentials) succeeds directly — no sampling or
     extrapolation needed. Scoped per `(time, band)` pair (`variables/c/<t>/<b>/`, 20
     combinations) and summed:

     | time × band | objects | bytes |
     |---|---|---|
     | `t=0,b=0..9` | 18,164 / 18,164 / 18,164 / 18,164 / 18,337 / 18,161 / 18,161 / 18,161 / 18,161 / 18,339 | 9.00 / 9.01 / 9.07 / 9.03 / 1.57 / 8.91 / 8.89 / 8.94 / 8.89 / 1.51 TB |
     | `t=1,b=0..9` | 18,168 / 18,168 / 18,168 / 18,168 / 18,339 / 18,167 / 18,167 / 18,167 / 18,167 / 18,337 | 9.04 / 9.05 / 9.10 / 9.06 / 1.56 / 8.95 / 8.93 / 8.98 / 8.93 / 1.52 TB |

     Shard *counts* are nearly identical across bands within a timestep (~18,160–18,340 of
     the dense-upper-bound 41,856 per band/time → **~43–44% occupancy**, not the "small
     fraction" this audit originally guessed) — the valid-data footprint is consistent
     across bands, as expected for one composite. Shard *bytes* are not uniform: the two
     `N_VALID_PIXELS` bands (indices 4 and 9) compress far better (~1.5–1.6 TB each) than
     the four reflectance bands per timestep (~9.0 TB each) — low-entropy integer counts
     vs. higher-entropy reflectance, so a single band's size cannot be multiplied by 10 to
     get the total; each band had to be summed individually (method, in case it needs
     repeating after the pyramid lands: 20 parallel `aws s3 ls --no-sign-request --region
     us-west-2 --recursive --summarize` calls, one per `(time, band)`, ~15–20 s each,
     parsing `Total Objects`/`Total Size` from the output).
     The `variables` array alone totals **363,992 shard objects, 149,912,718,411,813
     bytes ≈ 149.91 TB (≈136.3 TiB)**. The coordinate arrays (`band`, `time`, `x`, `y`,
     `spatial_ref`) add a negligible ~39.4 MB. **Store total ≈ 149.91 TB, ~364,000
     objects** — this is the number to populate `file:size` with on the `data` asset
     (currently absent, a core.md recommendation this audit flagged as missing). Not
     added to the STAC collection in this pass — out of this task's explicit scope, and
     `predictions`' equivalent real size was not measured here, so adding it for only one
     of the two stores would be inconsistent; the number is recorded here for whoever
     backfills `file:size` on both.
   - A 14-level power-of-2 pyramid (matching predictions) adds ~33% on top of level-0's
     now-measured actual (not dense-upper-bound) size (`1 + 1/4 + 1/16 + … ≈ 4/3`):
     **≈ 149.91 TB × 4/3 ≈ 200 TB** total once the pyramid exists, assuming the overview
     levels hold the same ~43% occupancy and compression ratios as level 0 (a reasonable
     first-order assumption — average-resampling a sparse land mask does not change its
     density much level-to-level — but not verified, since the pyramid doesn't exist yet).
   - Compute: average-resampling 14 levels over 364,000 real level-0 shards (not 837,120
     dense-upper-bound slots), ×10 bands ×2 times. This is the same class of job already
     run once to build the predictions pyramid (same grid, same level count) — reuse that
     pipeline/tooling directly. Rough order of effort: **a few hours to ~1 day of batch
     compute** on the scale of machine already used for predictions, dominated by I/O
     against the store rather than CPU (block-averaging is cheap per pixel) — now grounded
     in a real shard count instead of a dense-upper-bound guess.
7. **Rechunk `features`' finest level** to bring the inner chunk down from 4096×4096 into
   the 256–1024 SHOULD range (fixes 023), and reduce the shard footprint so a 256 px tile
   stops pulling a whole ~58 MB-on-the-wire shard (the Phase 3 measurement this audit was
   asked to factor in). Rechunking is **not in-place** in Zarr v3 — it requires a full
   rewrite of the array under new `chunk_shape`/`sharding_indexed.chunk_shape`. Since this
   touches the same data as item 6, **do both in one pass**: write the new pyramid
   directly with an 256–1024-range inner chunk and a shard sized to bound the real
   bytes-per-tile cost (see gap C.2 below for why shard *byte* size, not just chunk count,
   needs to be the design target) rather than rechunking level 0 twice. Effort folds into
   item 6's estimate; treat 6+7 as one job.
   - **predictions** also has a finest-level chunk-size problem (2048×2048 > 1024) but its
     overview levels are already in range (2x level inner chunk is 512×512) — so most
     real tile reads at typical web zooms already avoid the worst case. Rechunking
     predictions' level 0 is lower priority than building features' pyramid from
     scratch; budget **~1 day** if done, same rewrite mechanics as item 7.

### B.3 — Beyond the spec (what our tile-serving measurements add)

- The two MUST chunking rules (020, 025) are both satisfied by both stores today, yet one
  store (features) costs **10–16 s and ~58 MB per 256 px tile** at every zoom because
  those rules only bound the *non-spatial* (time/band) span of a chunk/shard, not its
  spatial (X/Y) byte size, and because the reference client (zarr-python) cannot do
  partial-shard reads — it reads/decompresses the whole shard to serve one inner chunk's
  worth of pixels, and the whole inner chunk to serve a sub-tile crop of it. A real
  "can this be served as a web tile acceptably" check needs a tile-serving-grounded rule,
  not just the chunk-count/sample-factor rules currently in the profile (expanded in C.2
  and C.4 below).
- Our numbers argue concretely for the **256–1024 chunk-size SHOULD becoming a MUST**, or
  at least for the profile to additionally bound shard *byte* size directly — chunk/shard
  *sample-count* bounds alone let a conformant store still be unusable for tiling.

## C. SPEC GAPS

Candidates confirmed against this real case, each concrete enough to open as a
`portolan-spec` issue:

1. **No way to pin a cube variable's non-spatial selection in a `renders` entry.**
   zarr.md's own "Open questions" section already flags this ("The render extension has
   no field that ties a `renders` entry to one variable of a cube"), and this audit's case
   hits it directly: `predictions`' single `variables` array has `time` (2 values) ×
   `band` (3 classes) — to render, say, `field` probability for 2024 as an 8-bit tile
   needs a `renders` entry that selects *both* `band=field` and `time=2024-01-01`
   distinct from `band=field_boundaries, time=2025-01-01`, and the `render` extension has
   no selector field for either axis. The STAC Zarr Best Practices' `name` convention
   (`"variables[band=field]"`) only solves the *band* half, inside `bands[]`, not inside
   `renders[]`, and says nothing about `time`. Until `render` (or this profile) adds a
   dimension-selector field, any `rescale` in any `renders` entry trivially "counts" per
   the spec's own stopgap — which means 017 can be satisfied by metadata that doesn't
   actually tell a renderer which of 6 (3 band × 2 time) slices it describes.

2. **The chunking MUSTs bound non-spatial span, not shard byte size on X/Y.** Both FTW
   stores pass PORTO-ZARR-020 (factor 1) and PORTO-ZARR-025 (factor ≤3) to the letter,
   while `features`' actual shard is 12,288×12,288 px × 4 bytes ≈ 576 MiB uncompressed
   (measured ~58 MB on the wire after zstd, per the Phase 3 tile benchmark) for a single
   band/timestep — and a reader without partial-shard support must fetch that whole shard
   to render one 256 px tile. PORTO-ZARR-024 explicitly permits an arbitrarily large
   shard on X/Y ("A shard MAY be larger on X and Y"), so this isn't a violation of the
   current rules at all — it's a hole in them. The profile needs either a cap on shard
   *byte* size (not just non-spatial sample count), or a MUST that a conformant store be
   readable at the stated chunk granularity without requiring whole-shard materialization
   for a spatial sub-window — something today's rules don't express.

3. **No rule catches band names trapped in a coordinate array when there's one variable.**
   `features` has exactly one data variable (`variables`) with a `band` dimension; PORTO-
   ZARR-016's `cube:variables` MUST never triggers because that rule only fires "with more
   than one data variable." The descriptive band names (`s2med_harvest:B02`,
   `N_VALID_PIXELS`, …) exist only as string values in the Zarr `band` coordinate array —
   nowhere in STAC (`cube:dimensions.band` on this collection doesn't even list `values`,
   unlike predictions' `band` dimension, which does). PORTO-ZARR-004 (via the Best
   Practices' `bands[]` requirement) is the rule that *should* catch this, and this audit
   did flag it as a FAIL — but the profile text itself never says so explicitly; it's
   several link-hops away in an externally-referenced best-practices doc. Worth an
   explicit line in zarr.md: "a cube variable whose dimensions include a band dimension
   MUST get one `bands[]` entry per value of that dimension" — so a reader of zarr.md
   alone, not just its cross-references, catches this case.

4. **No recommended maximum bytes per tile-serving window.** zarr.md has no rule at all
   bounding how many bytes a client should need to fetch to render one typical web-map
   tile (e.g. 256×256 px) at native resolution. The existing proxies — 4-chunk coverage
   (overviews) and 8-sample chunking factor (non-spatial access) — are both satisfied by
   `features` while it costs ~58 MB and 10–16 s per tile. A concrete, measurable ceiling
   (e.g., "a client SHOULD NOT need to fetch more than N MiB to render one 256×256 tile at
   the nearest available pyramid level, assuming inner-chunk-granular reads") would give
   implementers and the validator something to check that the current rules cannot
   express, and would have caught `features`' problem (and flagged `predictions`' smaller
   but real 9 MB/tile cost) before publication.

## Appendix — key raw measurements

- predictions `variables`: shape `[2,3,1566049,4007517]` float32; shard `[1,3,8192,8192]`;
  inner chunk `[1,1,2048,2048]`; codecs `sharding_indexed→bytes→zstd` (+`bytes`/`crc32c`
  index codecs); 14 multiscale levels `.`,`2x`,…,`8192x` (all live, confirmed by direct
  fetch of `2x/variables/zarr.json` and `8192x/variables/zarr.json`).
- features `variables`: shape `[2,10,1566049,4007517]` float32; shard `[1,1,12288,12288]`;
  inner chunk `[1,1,4096,4096]`; same codec chain; no multiscale levels (`2x/zarr.json` →
  HTTP 404).
- CORS: `curl -H "Origin: https://example.com" …/zarr.json"` → `access-control-allow-origin: *`
  on both stores (Cloudflare-fronted `data.source.coop`).
- `zarr_conventions` on both roots: `proj:` (`f17cb550-5864-4468-aeb7-f3180cfb622f`) and
  `spatial:` (`689b58e2-cf7b-45e0-9fff-9cfc0883d6b4`) only — no `multiscales` UUID on
  either store.
