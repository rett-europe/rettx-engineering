# Research: Aggregate MECP2 finder

**Status**: Review inputs, revised 2026-12-03
**Spec**: [spec.md](spec.md)

## Direction and superseded assumptions

The revised design gives reference-only protein-map orientation for
recognisable MECP2 input, including variants absent from rettX, against
an approved aggregate snapshot. It does not answer whether a variant is
in rettX. Earlier research about per-variant eligibility, catalogue result
groups, live automatic removal and a public variant index is superseded.

The minimum of five counted records now applies to each published position
range. Rounded shares are not counts or prevalence. Neither aggregation,
rounding nor a direct-URL pilot independently establishes privacy approval.
Actual analysis figures and data-derived range proposals are private review
inputs, not publication-approved evidence for this public document.

## Assumptions to validate

- Reference: e2 map with clinically reviewed correspondence from e1;
  e1-only positions cannot be assumed to have an e2 equivalent.
- Interpretation depends only on notation and fixed reference data.
  Coding input without a transcript must disclose the default used.
- Predicted protein notation and first-affected-residue placement for
  multi-residue changes remain review assumptions, not clinical findings.
- Counted records use the documented policy; duplicate handling and the
  counting unit must be considered separately from public aggregation.
- Aggregate preparation must demonstrate coherence across its read,
  including deletions, without retaining person-level snapshots.
- Owner withdrawal immediately stops serving. Participant withdrawal
  requires a record update and replacement approval under the proposed
  manual process; its delayed aggregate effect needs privacy/legal review.
- A maximum approved snapshot age and withdrawal-aware serving rules are
  required before launch.

## Shared public constraints

No ClinVar or live external calls; no retained visitor terms; no membership
signal in content or timing; no counts, case details, variant lists or
regional types-of-change breakdown. Internal search is not narrowed.
The site must not reuse registry-statistics data or sample figures as
finder output.

The English pilot at `rettx.eu/variants/` needs clinical review, WCAG 2.2 AA,
noindex, no sitemap or navigation links, and an existing feedback route
that warns against personal or medical details. Website routing and page
publication need explicit verification and approval.

Downstream implementation inventories, operational details and gap reports
stay in their originating repositories. No claim about deployed behaviour
or completion is made by this research.
