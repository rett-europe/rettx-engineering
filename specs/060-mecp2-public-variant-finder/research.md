# Research: rettX-powered MECP2 variant finder

**Status**: Review inputs, revised 2026-12-03 (variant-level search restored)
**Spec**: [spec.md](spec.md)

## Direction and superseded assumptions

The finder answers whether rettX holds a confirmed variant matching exact
notation, and which published variants sit at a queried position, over an
owner-approved snapshot. The aggregate-only histogram direction of the
previous revision is superseded; its range minimum and rounded shares no
longer apply. The protein map remains for orientation.

## Assumptions to validate

- Threshold: draft proposal of at least 2 distinct people per published
  variant. Publication reveals that at least two participants share it;
  privacy/legal review must consider inference by people who know another
  carrier and linkage across successive snapshots.
- Counting unit: distinct people (owner decision 2026-12-03), replacing
  the record-based basis the DPO accepted on 2026-12-02. Flagged for DPO
  review: with a threshold of 2 an undetected duplicate record could let
  one person qualify; review must decide
  whether that is acceptable or person-level deduplication is required.
- Snapshot age: draft proposal of 30 days from approval.
- Participant withdrawal: draft proposal that a withdrawal manually
  reflected in rettX takes effect at the next owner-approved snapshot,
  bounded by expiry. Requires privacy/legal review.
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

The English pilot at `rettx.eu/variants/` needs clinical review, WCAG 2.2 AA,
noindex, no sitemap or navigation links, and an existing feedback route
that warns against personal or medical details.

Downstream implementation inventories and registry figures stay in their
originating repositories. No claim about deployed behaviour is made here.
