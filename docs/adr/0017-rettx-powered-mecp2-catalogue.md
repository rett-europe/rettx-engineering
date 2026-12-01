# ADR 0017 — A rettX-powered public MECP2 catalogue, linked to ClinVar

- **Status**: Proposed
- **Date**: 2026-11-22
- **Decision-makers**: RettX maintainers
- **Relates to**: [spec 060](../../specs/060-mecp2-public-variant-finder/spec.md),
  [program constitution](../../.specify/memory/constitution.md) principles
  II (privacy by design), III (transparency), IV (clinical accuracy and
  accountability), and V (accessibility and inclusion)

## Context

A public MECP2 variant finder should help people match a report's notation to
validated, transcript-specific nomenclature. Its catalogue is based on
variants confirmed in rettX.

Listing a variant publicly reveals that rettX holds at least one confirmed
case of it. Even without counts, case dates, places, demographics or documents,
a rare variant could identify a person when combined with other information.
The user confirmed on 2026-11-23 that privacy/legal review approved
variant-level disclosure with safeguards for potentially identifying
variants. Each release must follow that review's consent scope, withholding
and withdrawal rules.

Clinicians and researchers also need a route to external evidence. ClinVar,
the public NCBI archive, assigns each variant a stable variation identifier
that can be linked.

## Proposed Decision

1. The public catalogue contains only MECP2 variants confirmed in rettX and
   validated by rettX curation. Variants not in rettX are not included.
2. Inclusion is the only registry-derived fact disclosed. Entries carry
   variant-level notation and transcripts, with permitted provenance and
   verified ClinVar links: no counts, case dates, locations, demographics,
   phenotype or source documents.
3. The catalogue is published as curated, versioned releases approved by an
   accountable owner, not as a live mirror. Publication requires privacy
   review, including consent and lawful basis, re-identification risk,
   withholding and withdrawal handling. Curation can withhold a variant
   whose publication could identify a person.
4. Public lookup uses a separate Azure AI Search index containing only the
   current release. Public search returns an explicit field allowlist.
5. During catalogue preparation, rettxapi matches variants locally against
   bulk public ClinVar data, before publishing the release to the search
   index. An entry links to ClinVar only when its record is verified as the
   same variant, using normalised identity rather than shorthand alone. The
   verified variation identifier is stored and re-checked each release. No
   link is shown otherwise; the entry remains searchable. Neither individual
   rettX variants nor visitor searches are sent externally for matching.
6. The initial release does not import ClinVar classifications or add
   explanations. Reviewed content requires a later, separately reviewed
   change.
7. Existing internal search data and behavior are not narrowed as a side
   effect. Search terms are not kept in URLs, browser storage, logs, analytics
   or error reports.
8. The MVP reuses existing rettxmutation normalisation capabilities; no
   library change is planned unless validation identifies a gap.

This decision remains **proposed** until the release owner and cadence,
ClinVar verification, Iris's website-repository access, the exact withholding
and withdrawal procedures, and the public index lifecycle are confirmed in
spec 060.

## Consequences

### Positive

- The finder is uniquely useful: every result is a confirmed Rett case
  variant, not a generic aggregation.
- Clinicians and researchers reach external evidence in one step, without
  RettX restating it.
- Case details stay private; the public boundary is a small, auditable
  allowlist.

### Trade-offs

- Inclusion itself discloses that rettX holds a case and may create an
  identification risk. Its approval is limited to the reviewed scope and
  depends on applying the withholding and withdrawal safeguards in every
  release.
- Curation, release approval and ClinVar re-verification are ongoing work.
- Deletions and complex variants may not have a clean ClinVar match and need
  manual review.
- Visitors who open a ClinVar link leave rettX and disclose the selected
  record to that external service.

## Alternatives Considered

### Publish an external catalogue, independent of rettX

Rejected. It would include variants never confirmed in rettX and lose the
finder's purpose. It is also not what the programme intends to offer.

### Live index mirroring registry records

Rejected. Timing of additions and removals would leak when cases join or
leave, and there would be no review before publication.

### Show ClinVar classifications alongside each entry

Deferred. Restating classifications needs review, attribution and refresh
discipline beyond the initial release. A verified link gives access without
that burden.

### Link to ClinVar by searching on shorthand

Rejected. Shorthand such as `R306C` can be ambiguous across transcripts and
records; only a verified variation identifier is reliable.
