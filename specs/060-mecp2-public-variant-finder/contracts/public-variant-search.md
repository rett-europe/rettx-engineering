# Public MECP2 finder contract

**Status**: Draft, revised 2026-12-03
**Spec**: [spec.md](../spec.md)

This replaces the variant-entry search contract. Two independent operations
provide an approved aggregate snapshot and reference-only interpretation.
Route names and whether interpretation runs in the browser or a service
remain decisions for the owners. No existing deployment is described.

## Aggregate snapshot

The public snapshot contains only:

| Field | Meaning |
|---|---|
| `snapshot_id`, `approved_at` | Served snapshot identity and approval date |
| `reference` | e2 reference accessions and map length |
| `ranges` | Contiguous start/end pairs across 1-486 and rounded shares |
| `not_mapped` | Separately rounded share with no single map position |
| `domains` | Clinically reviewed boundaries and localisable labels |
| `assumptions_version` | Published mapping, counting and rounding rules |

Each range must meet the five-record minimum before approval. No fixed
range count is prescribed. Proposed rounding is whole percentages, with
a distinct "less than 1%" value; mapped-range shares use mapped records as
their denominator, and not-mapped share uses all counted records.
Rounding and denominators must be approved and stated in the assumptions.

No draft, withdrawn, expired or unverifiable snapshot may be returned as
current. An unavailable snapshot is a generic unavailable outcome, without
the internal cause. It does not prevent reference-only interpretation.

## Interpretation

If submitted to a service, notation and optional transcript travel only in
a request body, never a URL. Supported forms and review gates are FR-006,
FR-007 and FR-044 through FR-049.

| Outcome | Response |
|---|---|
| Placed | e2 position, reference used, conversion/reference assumption, reviewed domain, containing range's rounded share and served snapshot identity when available |
| Not placeable | Localisable reason for a recognised MECP2 change without a single map position |
| Guidance | Localisable accepted-input guidance for malformed, unrecognised or other-gene notation |
| Unavailable | Generic service failure, distinct from guidance |
| Rate limited | Generic retry-later outcome, never the submitted query |

When no snapshot is served, a placed result retains its reference position
but has no range share or snapshot identity. No outcome echoes the input,
a normalised variant name or a guessed clinical effect. `*` and `X` are
notation, not wildcard instructions.

## Invariants

- Interpretation reads only notation and fixed reference data: no registry,
  catalogue, variant index or external service.
- For a fixed snapshot and interpreted position/reference, results are
  identical and timing is independent of registry membership.
- All responses are allowlisted. No variant lists or names from rettX,
  membership, counts, prevalence, case dates, demographics, phenotype,
  documents, identifiers, ClinVar, clinical interpretation or internal
  state.
- Terms never enter URLs, browser storage, analytics, logs, traces, error
  reports or shared caches. Invalid request handling must not echo them.
- Owner withdrawal and expiry must also stop cached snapshot serving;
  caching must not defeat immediate withdrawal.
- Superseded variant-level public responses remain unavailable until
  retired. Internal consumers remain unaffected.

## Open decisions

Operation location and routes; input limits; transcript defaults; clinical
placement and conversion; rounding; transport/error-code details;
rate-limit placement and values; withdrawal-safe cache behaviour. These
must be agreed across owners before readiness without weakening the
outcomes above.
