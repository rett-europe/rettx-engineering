# ADR 0017 - An aggregate-only MECP2 protein-map finder

- **Status**: Proposed
- **Date**: 2026-11-22 (revised 2026-12-03)
- **Decision-makers**: RettX maintainers
- **Relates to**: [spec 060](../../specs/060-mecp2-public-variant-finder/spec.md),
  [engineering constitution](../../.specify/memory/constitution.md)
  principles II (privacy), III (transparency), IV (clinical accountability)
  and V (accessibility), and
  [ADR 0013](0013-admin-data-dedicated-cosmos-database.md)

## Context

A family holding a MECP2 report needs orientation without RettX diagnosing
or interpreting an individual medical result. The earlier proposed
catalogue answered whether a variant was in rettX, revealing membership
even without counts or case details, and could not help with variants
outside that catalogue.

The 2026-12-03 direction replaces variant membership lookup with a
reference-only protein-map position shown against an owner-approved
aggregate histogram. The earlier per-variant threshold, automatic removal,
result groups and public variant index are superseded. Prior privacy
approval for variant-level disclosure is not treated as approval of this
aggregate, its calculation assumptions or withdrawal timing.

## Proposed decision

1. Interpret MECP2 notation using only the input and fixed reference data.
   No registry, catalogue, variant-index or external lookup participates.
   Response content and timing must not reveal membership.
2. Show the position on the e2 protein map against contiguous ranges of an
   approved snapshot. Each range contains at least five counted records;
   merge smaller ranges before review and fail preparation if the minimum
   is impossible. The minimum is per range, not per variant. Publish only
   rounded shares and a separately rounded not-mapped share, never exact or
   banded counts, variant lists or case details.
3. Apply the documented counting policy to validated MECP2 records.
   Counted unit, duplicate handling, consent and withdrawal scope require
   the review recorded in spec 060. No analysis figures or particular
   range count are approved for publication by this ADR.
4. Prepare drafts manually or monthly, never automatically approve them.
   Each served snapshot needs accountable owner approval of its exact
   reviewed version. Persist snapshot boundaries, rounded shares,
   assumptions version, cut-off and owner decisions in the private admin
   data store, not the patient data store. Exact counts and person
   references remain transient; no second person-level store is created.
5. Follow the same lifecycle as the [plan](../../specs/060-mecp2-public-variant-finder/plan.md):
   prepare; check coherence including deletions; aggregate and merge;
   review the exact version; serve only an approved verified snapshot;
   withdraw or expire. Failed, partial or incoherent preparation is never
   reviewable and never replaces served data. Serialise state changes and
   reject stale decisions.
6. Owner withdrawal immediately stops histogram serving. A maximum age,
   set with privacy/legal review, also stops serving; unverifiable snapshots
   fail closed. Notify the owner in admin without case or variant details.
   Reference-only interpretation remains possible without a snapshot.
7. Participant consent withdrawal is distinct. The proposed manual process
   updates the relevant rettX record and prepares and approves a replacement.
   Withdrawal recorded outside rettX is not detected automatically. Its
   effect at the next approved snapshot rather than immediately needs
   privacy/legal sign-off; the owner may withdraw the served snapshot sooner.
8. Keep superseded variant-level public responses unavailable and retire
   them; do not serve a public variant index. Existing internal search and
   private curation remain unaffected. Variant-level withholding does not
   change the aggregate; reject or withdraw the snapshot for aggregate
   privacy concerns.
9. Show reviewed domain labels, a plain-language non-diagnostic disclaimer,
   friendly input guidance and a feedback route. Review reference
   conversion, predicted notation and multi-residue placement clinically.
   No ClinVar, per-variant explanations or regional types-of-change panels.
10. Launch only as an approved English direct-URL pilot at
    `rettx.eu/variants/`: noindex, no sitemap entry or navigation links.
    These are discoverability controls, not access controls. Keep search
    terms out of URLs, storage and telemetry. Retire the legacy page and
    redirect without query material only after launch checks and the
    explicit decision to end the pilot.

This ADR remains **proposed**. The aggregate privacy/legal scope, withdrawal
timings, counting and rounding assumptions, maximum age, clinical review,
accountable owner, parser/reference validation and website routing and
publication gates remain those of spec 060. Neither this amendment nor the
draft spec authorises deployment, publication, fan-out or cutover.

## Consequences

### Positive

- Orientation works independently of whether a variant exists in rettX.
- Public output is bounded to approved aggregate context; no membership
  lookup or public variant index is needed.
- Snapshot approval, withdrawal and provenance provide an auditable public
  boundary while internal consumers retain their own behaviour.

### Trade-offs

- Aggregation and rounding are safeguards, not proof against inference.
  Privacy review must consider published boundaries, successive snapshots
  and linkage to other available information.
- Snapshots intentionally lag registry changes; participant withdrawal
  timing needs explicit approval and an operational manual process.
- Counting, reference conversion, rounding and clinical language need
  review. Owner approval, expiry and withdrawal are ongoing obligations.
- A low-visibility pilot remains publicly accessible and needs the full
  privacy and accessibility controls.

## Alternatives considered

### Publish a variant-level catalogue above a per-variant threshold

Superseded. It discloses membership and gives no catalogue answer for
variants outside rettX.

### Mirror live registry data

Rejected. It couples public updates to individual changes and bypasses
snapshot review.

### Keep exact counts or person references in snapshot state

Rejected. Transient calculation avoids another person-linked data store;
rounded aggregate state is sufficient for review and serving.

### Reuse a public variant index or registry-statistics feed

Rejected. Neither is the approved aggregate-only snapshot boundary.

### Treat noindex or a hidden link as access control

Rejected. Anyone with the URL can use the pilot; all privacy rules apply.

### Add ClinVar or individual clinical interpretation

Out of scope. The finder provides reviewed orientation, not an evidence
portal or medical advice.
