# Public MECP2 finder contract

**Status**: Draft, revised 2026-12-03 (variant-level search restored)
**Spec**: [spec.md](../spec.md)

Public search over the served, owner-approved variant snapshot. Route
names, transport and implementation remain decisions for the owners. No
existing deployment is described.

## Search request

Notation and optional transcript travel only in a request body, never a
URL. Supported forms are FR-006, FR-007 and FR-026 to FR-032.

## Outcomes

| Outcome | Response |
|---|---|
| Exact match | Matching published entries: verified names per transcript, verified or labelled predicted position, reviewed domain, protein-map placement, snapshot identity |
| Position | Published entries at the queried position, in labelled protein, coding-DNA and related-notation groups, with map placement and snapshot identity |
| Not in finder | Fixed wording that the variant is not in the published rettX finder; optional reference-only map placement; identical for absent, below-threshold and withheld variants |
| Not placeable | Localisable reason for a recognised MECP2 change without a single map position |
| Guidance | Localisable accepted-input guidance for malformed, unrecognised or other-gene notation |
| Unavailable | Generic outcome when no approved, verified, unexpired snapshot is served |
| Rate limited | Generic retry-later outcome, never the submitted query |

No outcome echoes the input or a guessed correction. `*` and `X` are
notation, not wildcards.

## Snapshot metadata

| Field | Meaning |
|---|---|
| `snapshot_id`, `approved_at` | Served snapshot identity and approval date |
| `reference` | e2 reference accessions and map length |
| `domains` | Clinically reviewed boundaries and localisable labels |
| `assumptions_version` | Published threshold, reference and placement rules |

The protein map MAY mark published positions by presence only. Nothing
encodes counts.

## Invariants

- Search reads only the served approved snapshot: no live registry,
  external service or ClinVar.
- Only entries that met the approved distinct-person threshold (draft
  proposal: 2, under privacy/legal review) and are not withheld appear.
- All responses are allowlisted: no counts, frequency, prevalence, case
  dates, demographics, phenotype, documents, identifiers, clinical
  interpretation or internal state.
- Terms never enter URLs, browser storage, analytics, logs, traces, error
  reports or shared caches.
- Owner withdrawal and maximum-age expiry (draft proposal: 30 days) stop
  serving, including from caches.
- Legacy public responses outside the approved snapshot remain unavailable
  until retired. Internal consumers remain unaffected.

## Open decisions

Routes and transport; input limits; transcript defaults; clinical
placement and conversion; error codes; rate-limit placement and values;
withdrawal-safe cache behaviour. These must be agreed across owners before
readiness without weakening the outcomes above.
