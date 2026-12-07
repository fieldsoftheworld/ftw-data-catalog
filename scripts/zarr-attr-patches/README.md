# Zarr `zarr.json` attribute patches — STAGED, NOT APPLIED

Part of the Zarr spec-compliance work (`docs/zarr-spec-compliance-audit.md`,
PORTO-ZARR-002). These are store-side attribute edits, not STAC edits — they
patch the root `zarr.json` of a live Zarr v3 store on Source Cooperative.

**Nothing in this directory has been written to the live store.** Every file
here is a local, minimally-edited copy of a `zarr.json` fetched live over
plain HTTPS. Applying a patch requires `aws s3 cp` with write credentials for
the FTW account (`tge-labs`), which this audit/branch did not have and did
not attempt to use — the live store was only ever read, never written.

## predictions-zarr.json

Patches the root `zarr.json` of
`https://data.source.coop/ftw/global-data/predictions/zarr/alpha/global.zarr`.

Fetched live on 2026-12-07, then edited with exactly one change: appended the
`multiscales` zarr-convention entry to `attributes.zarr_conventions`:

```json
{
  "uuid": "d35379db-88df-4056-af3a-620245f8e347",
  "name": "multiscales",
  "description": "Multiscale layout of zarr datasets",
  "spec_url": "https://github.com/zarr-conventions/multiscales/blob/v0.1/README.md",
  "schema_url": "https://raw.githubusercontent.com/zarr-conventions/multiscales/refs/tags/v0.1/schema.json"
}
```

The UUID, `spec_url`, and `schema_url` are copied verbatim from the
`zarr_conventions` example block in the convention's own README
(`zarr-conventions/multiscales`, `main` branch, confirmed live — current
tagged release is `v0.1`; the convention's own doc says `v1` is anticipated
before end of 2026 but is not tagged yet, so `v0.1` is the correct current
URL). This store's root attributes already carry a `multiscales` attribute
key (the 14-level overview pyramid) and already declare `proj:`/`spatial:`
conventions by UUID — this patch adds the missing third UUID so
`zarr_conventions` matches what the store actually contains. It does **not**
touch the `multiscales` attribute's *content* (the `datasets`-keyed pyramid
declaration) — rewriting that to the convention's required `layout` form is
a separate, higher-risk job the audit deferred to the pyramid/reprocessing
work (B.1 note, B.2 item 6/7), not done here.

Everything else in the file is byte-for-byte what the live store returned;
diffing the patched file against a fresh `curl` of the live `zarr.json`
should show only the one appended object.

### No patch for `features`

`features`' root `zarr.json` has no `multiscales` attribute at all yet (no
pyramid exists — PORTO-ZARR-011 FAIL, deferred to the data-reprocessing job
in the audit, B.2 item 6). Declaring the `multiscales` convention UUID on a
store with no multiscales content would be false metadata, so no patch file
is staged for it here. Once a pyramid is built for `features`, it should get
both the convention UUID and a conformant `layout`-form `multiscales`
attribute in the same pass — not as a METADATA-ONLY patch after the fact.

## Apply command (NOT RUN — needs FTW-account write credentials)

The object lives in the FTW write bucket (`catalog.publish.yaml`:
`write_prefix: s3://us-west-2.opendata.source.coop/tge-labs/ftw-global-data`,
`region: us-west-2` — a plain AWS S3 bucket, not the Source Cooperative
`data.source.coop` gateway; no `--endpoint-url` needed). Whoever holds
write credentials for the FTW/`tge-labs` AWS account can apply it with:

```sh
aws s3 cp scripts/zarr-attr-patches/predictions-zarr.json \
  s3://us-west-2.opendata.source.coop/tge-labs/ftw-global-data/predictions/zarr/alpha/global.zarr/zarr.json \
  --region us-west-2 \
  --content-type application/json
```

Before running, re-fetch the live `zarr.json` and diff it against this file
to confirm nothing else has changed upstream since 2026-12-07 (this is a
whole-object PUT, not a merge — an upload here replaces the entire root
attributes document).

This command was **not run** as part of this branch. No AWS profile with
write access to the FTW/`tge-labs` account was used or available; only
unauthenticated HTTPS reads were performed.
