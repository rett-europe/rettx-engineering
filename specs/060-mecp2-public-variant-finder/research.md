# Research: rettX-powered MECP2 variant finder

**Status**: Review history; pilot accepted as complete by Pedro, 2026-12-07
**Spec**: [spec.md](spec.md)

## Direction and superseded assumptions

The finder answers whether rettX holds a confirmed variant matching exact
notation, and which published variants sit at a queried position, over an
owner-approved snapshot. The aggregate-only histogram direction of the
previous revision is superseded; its range minimum and rounded shares no
longer apply. The protein map remains for orientation.

## Assumptions and review history

- Eligibility (DPO decision): `validated-record-v1`, at least 2 distinct
  non-duplicate records per published variant. Publication reveals that
  rettX holds at least two such records; review of successive snapshots
  should still consider inference by people who know another carrier.
- Counting unit: records, not verified people. With a threshold of 2 an
  undetected duplicate record could let one person qualify a variant; the
  DPO accepted this trade-off. `verified-identity-v1` remains supported
  but is not the launch policy.
- Snapshot age (DPO decision): 720 hours (30 days) from approval.
- Participant withdrawal: draft proposal that a withdrawal manually
  reflected in rettX takes effect at the next owner-approved snapshot,
  bounded by expiry. This rule stays in place until Pedro decides;
  timing is a non-blocking follow-up.
- Reference: e2 map with clinically reviewed correspondence from e1;
  e1-only positions have no e2 equivalent. Transcript-free coding input
  discloses its default.
- Predicted protein positions are labelled, not observed findings.

## Shared public constraints

No ClinVar or live external calls; no live registry reads from public
search; no retained visitor terms; no counts, case details or regional
type-of-change breakdown. No-match output does not distinguish absent,
below-threshold and withheld variants. Internal search is not narrowed.
The site must not reuse registry-statistics data as finder output.

The English pilot at https://rettx.eu/variants/ (with
https://rettx.eu/variants/about/) is live. Its requirements include
WCAG 2.2 AA, noindex, no sitemap or navigation links, and an existing
feedback route that warns against personal or medical details.
Clinical feedback from advisors testing the pilot is a non-blocking follow-up.

Downstream implementation inventories and registry figures stay in their
originating repositories.
