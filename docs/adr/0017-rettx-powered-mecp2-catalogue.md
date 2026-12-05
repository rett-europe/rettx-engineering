# ADR 0017 - A rettX-powered MECP2 variant finder

- **Status**: Proposed
- **Date**: 2026-11-22 (revised 2026-12-03, variant-level search restored)
- **Decision-makers**: RettX maintainers
- **Relates to**: [spec 060](../../specs/060-mecp2-public-variant-finder/spec.md),
  [engineering constitution](../../.specify/memory/constitution.md)
  principles II (privacy), III (transparency), IV (clinical accountability)
  and V (accessibility), and
  [ADR 0013](0013-admin-data-dedicated-cosmos-database.md)

## Context

A family holding a MECP2 report wants to know whether rettX holds the same
variant, and which variants rettX holds at a given protein position,
without RettX diagnosing or interpreting an individual result.

An earlier 2026-12-03 revision replaced variant search with an
aggregate-only histogram that never revealed membership. That did not
match the intended behaviour and is superseded. This revision restores
variant-level search over an owner-approved snapshot, keeps the protein
map for orientation and drops the rounded-share histogram.

## Proposed decision

1. An exact MECP2 notation returns its matching published rettX-confirmed
   variant(s). A position query such as `306` or `R306` returns the
   published variants at that position, with protein and coding-DNA
   positions in separately labelled groups. Results show verified names,
   positions and reviewed domains only: no counts, frequencies, case or
   patient details.
2. A no-match result says only that the variant is not in the published
   rettX finder and is identical for absent, below-threshold and withheld
   variants. A recognised notation may still be placed on the protein map
   from reference data alone.
3. Publish only rettX-confirmed variants that meet the `validated-record-v1`
   eligibility policy at preparation: at least 2 distinct non-duplicate
   records, each active, not deleted, holding a validated MECP2 variant and
   with no active or confirmed duplicate review. This counts records, not
   verified people, so a person with two unflagged duplicate records could
   make a variant eligible alone; the DPO has accepted that trade-off (policy
   approved 2026-12-02, confirmed for the finder 2026-12-04).
   `verified-identity-v1` remains supported but is not the launch policy.
   Counting is transient; no counts or person references are persisted.
4. Search reads only the served snapshot, never live registry data, and
   makes no external call. Prepare drafts manually or monthly; never
   approve automatically. Each served snapshot needs owner approval of its
   exact reviewed version. Persist entries, owner decisions, withholdings,
   assumptions version, cut-off and state in the private admin data store,
   not the patient data store.
5. Lifecycle: prepare with one plain read of the records; apply the
   threshold and withholdings; review the exact version; at approval,
   recheck that each variant still has at least 2 qualifying records and
   refuse approval if not; serve only an approved verified snapshot within
   its maximum age; withdraw or expire. Records deleted or withdrawn after
   approval drop out at the next catalogue; no change-tracking consistency
   safeguard is required. Failed or partial preparation is never
   reviewable and never replaces served data. Serialise state changes and
   reject stale decisions.
6. Owner withdrawal of the served snapshot is immediate. A snapshot stops
   serving 720 hours (30 days) after approval (DPO decision, 2026-12-04).
   Unverifiable snapshots fail closed. Owner
   withholding of a variant applies from the next approved snapshot.
7. Participant consent withdrawal is distinct. It is manually reflected in
   the rettX record; **draft proposal: the affected variant remains in the
   current release until the next owner-approved snapshot, requiring
   privacy/legal review.** Withdrawal recorded outside rettX is not
   detected automatically. The owner may withdraw the served snapshot
   sooner.
8. Show results on the e2 protein map with reviewed domain labels. The map
   may mark published positions by presence only, never encoding counts.
   No ClinVar, per-variant articles, share histograms or regional
   type-of-change panels. Include a plain-language non-diagnostic
   disclaimer, friendly input guidance and a feedback route.
9. Launch only as an approved English direct-URL pilot at
   `rettx.eu/variants/`: noindex, no sitemap entry or navigation links.
   These are discoverability controls, not access controls. Keep search
   terms out of URLs, storage and telemetry. Keep legacy public responses
   outside the approved snapshot unavailable; retire and redirect without
   query material only after launch checks and the decision to end the
   pilot.

This ADR remains **proposed**. The eligibility policy and maximum snapshot
age are DPO decisions; withdrawal timings, consent criteria, clinical
review, accountable owner,
parser/reference validation and website routing and publication gates
remain those of spec 060. Neither this revision nor the draft spec
authorises release, deployment, publication, fan-out or cutover.

## Consequences

### Positive

- Families get a direct answer for their exact variant and see which
  confirmed variants rettX holds at a position.
- Snapshot approval, withdrawal, expiry and provenance give an auditable
  public boundary; internal consumers keep their own behaviour.
- The protein map keeps positional orientation, including for unmatched
  notation.

### Trade-offs

- Publication discloses that rettX holds at least two non-duplicate
  records for each listed variant. A threshold this low raises
  re-identification and inference risk, for example by people who know of
  another carrier; the DPO accepted it together with the record-based
  counting trade-off.
- Snapshots lag registry changes; under the draft withdrawal proposal a
  withdrawn participant's variant can stay public until the next approved
  snapshot, bounded by the 720-hour (30-day) maximum age.
- Successive snapshots can reveal additions and removals over time; review
  must consider this linkage.
- A low-visibility pilot remains publicly accessible and needs the full
  privacy and accessibility controls.

## Alternatives considered

### Aggregate-only protein-map histogram

Superseded. It never answers whether rettX holds a variant, which is the
intended behaviour.

### Five-person threshold with automatic between-release removal

Superseded as the current proposal; the threshold value and removal timing
are now draft proposals under privacy/legal review rather than settled.

### Mirror live registry data

Rejected. It couples public results to individual changes and bypasses
owner review.

### Keep counts or person references in snapshot state

Rejected. Transient counting avoids another person-linked data store.

### Treat noindex or a hidden link as access control

Rejected. Anyone with the URL can use the pilot; all privacy rules apply.

### Add ClinVar or individual clinical interpretation

Out of scope. The finder provides reviewed orientation, not an evidence
portal or medical advice.
