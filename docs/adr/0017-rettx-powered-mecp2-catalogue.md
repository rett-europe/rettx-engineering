# ADR 0017 — A rettX-powered public MECP2 catalogue

- **Status**: Proposed
- **Date**: 2026-11-22 (revised 2026-12-01)
- **Decision-makers**: RettX maintainers
- **Relates to**: [spec 060](../../specs/060-mecp2-public-variant-finder/spec.md),
  [program constitution](../../.specify/memory/constitution.md) principles
  II (privacy by design), III (transparency), IV (clinical accuracy and
  accountability), and V (accessibility and inclusion)

## Context

A public MECP2 variant finder should help people match a report's notation to
validated, transcript-specific nomenclature. Its catalogue is based on
variants confirmed in rettX.

Listing a variant publicly reveals that rettX holds confirmed cases of it.
Even without counts, case dates, places, demographics or documents, a rare
variant could identify a person when combined with other information.
The user confirmed on 2026-11-23 that privacy/legal review approved
variant-level disclosure with safeguards for potentially identifying
variants. Whether that approval covers the five-person rule, the eligibility,
consent and withdrawal criteria, and the removal safeguards below has not yet
been confirmed.

ClinVar, the public NCBI archive, assigns each variant a stable variation
identifier that could be linked. Linking was considered for the initial
release and deferred to potential future work.

## Proposed Decision

1. The public catalogue contains only MECP2 variants confirmed in rettX,
   validated by rettX curation and confirmed in at least five distinct
   eligible people, with multiple records and transcript spellings for the
   same person counted once. Variants not meeting this rule are not
   included. Eligibility, consent and withdrawal criteria are those of the
   confirmed privacy/legal approval; this ADR does not define them.
2. Inclusion is the only registry-derived fact disclosed, and it implies the
   five-person threshold is met. Entries carry variant-level notation,
   transcripts and verified positions, with permitted provenance, labelled
   predictions and reviewed explanations: no counts, case dates, locations,
   demographics, phenotype or source documents.
3. The catalogue is published as curated, versioned releases, not as a live
   mirror. A draft is prepared automatically each month and every release is
   approved by the accountable owner in rettX admin; additions are never
   published automatically. Curation can withhold a variant whose
   publication could identify a person, and a withholding persists until
   the owner approves its return.
4. A published variant that falls below the threshold is removed from public
   search automatically when detected, by reacting to relevant changes and by
   periodic reconciliation, and the owner is notified. If a required removal
   cannot be confirmed, the affected public search is paused and the owner
   notified, while internal search continues. Notifications go by email and
   in rettX admin; emails carry no variant or patient details. The existing
   public search applies the same safeguards before it is replaced.
5. Public lookup uses a separate Azure AI Search index containing only the
   current release, less any automatic removals. Public search returns an
   explicit field allowlist, with exact, same-position, related-notation and
   predicted results kept in separate, labelled groups. Positions keep
   coordinate systems, transcripts and start/end pairs separate and are never
   inferred arithmetically.
6. The initial release does not match, link to or import ClinVar records and
   makes no clinical interpretation. Plain-language explanations and simple
   visuals are built from expert-reviewed reusable patterns and checked
   variant facts; predictions are labelled. Any ClinVar linking requires a
   later, separately reviewed change.
7. Existing internal search data and behavior are not narrowed as a side
   effect. Search terms are not kept in URLs, browser storage, logs, analytics
   or error reports, and visitor searches trigger no live VariantValidator,
   ClinVar or other external calls.
8. The MVP reuses existing rettxmutation parsing and normalisation
   capabilities; no library change is planned unless validation identifies a
   gap. The deployed version's behaviour, including deletion parsing and
   preservation of offsets and coordinate context, is unverified and must be
   validated.
9. Eligibility is recalculated, not tracked. A release job reads patient
   records, applies eligibility and counts distinct people per variant in
   memory. No counts, patient identifiers, pseudonymous references or
   per-person snapshots are stored. The catalogue follows one lifecycle,
   stated identically in the spec 060 plan:
   1. **Trigger**: monthly draft preparation, relevant patient-data changes
      (combined while a run is pending or running), and periodic
      reconciliation.
   2. **Run**: take exclusive run ownership and note the current catalogue
      version; record the data cut-off; read patient records and count
      distinct people transiently.
   3. **Coherence**: if relevant patient data, including deletions, changed
      during the read, the run is not coherent. It may apply removals only,
      and another run follows.
   4. **Commit**: a coherent run commits its eligibility results as a new
      catalogue version only if it still owns the run and the version is
      unchanged; otherwise its result is discarded and redone.
   5. **Removal**: removals are applied to public search at once, without
      waiting for a release or external normalisation; if one cannot be
      confirmed, the affected public search pauses.
   6. **Draft and approval**: the monthly draft is built from a committed
      version, and the owner approves that draft only.
   7. **Publication**: a complete new index is built from the approved
      draft; every removal and withholding recorded since the draft is
      re-applied just before the switch, and the switch is abandoned and
      retried if another arrives after that. On failure the previous index
      stays.
   8. **Freshness**: if no coherent run commits within the freshness limit
      set with the privacy/legal review, public search pauses.
10. Only state that cannot be recomputed is persisted: owner release
    decisions (approved, withheld or awaiting review, with who and when)
    and data-gap review outcomes, together with variant-level facts and a
    re-check cache (normalised names, positions and predictions per
    transcript, tool version, check time and result). Each record keeps only
    whether the variant met the threshold at the last coherent run and that
    run's data cut-off, never a count. A single control record holds the
    catalogue version and run ownership. Removals use the stored canonical
    key and do not wait for external normalisation; a failed, partial or
    incoherent run never widens what is public.
11. This state lives in one new container, `variant_catalogue`, in the
    existing admin database `rettxadmindb` ([ADR 0013](0013-admin-data-dedicated-cosmos-database.md)),
    partitioned by canonical variant key and accessible only to the release
    job and rettX admin. It is not placed in `rettxdb`, which holds patient
    data and is nearly at its container limit. The legacy `mutations`
    container is not reused; its retirement is separate cleanup.
12. "Normalised" means checked by VariantValidator through rettxmutation;
    "validated" or "confirmed" means an admin decision.

This decision remains **proposed** until the privacy/legal coverage of the
five-person rule and removal safeguards, the release owner, expert review,
eligible catalogue coverage, parser validation, Iris's website-repository
access and routing, and the public index lifecycle are confirmed in spec 060.

## Consequences

### Positive

- The finder is uniquely useful: every result is a confirmed Rett case
  variant, not a generic aggregation.
- People can find variants from a partial notation or position without
  confusing related results with their own variant.
- Case details stay private; the public boundary is a small, auditable
  allowlist, and the five-person rule with automatic removal reduces
  re-identification risk.

### Trade-offs

- Inclusion itself discloses that rettX holds cases and that the threshold is
  met, and may still create an identification risk. Its approval depends on
  confirming the reviewed scope and applying the safeguards continuously.
- Rare variants below the threshold are not findable.
- Curation, monthly release approval, reconciliation and expert review are
  ongoing work.
- Without ClinVar links, clinicians and researchers must look up external
  evidence themselves.
- Some variants may have unverifiable coordinates, so position search may be
  incomplete; this is disclosed generically.
- Each eligibility run reads patient records, which costs throughput but
  keeps person-linked data in one place. Distinct-person counting relies on
  existing duplicate-record handling for separate records of one person.
- Retiring the legacy `mutations` container is left as separate cleanup.

## Alternatives Considered

### Publish an external catalogue, independent of rettX

Rejected. It would include variants never confirmed in rettX and lose the
finder's purpose. It is also not what the programme intends to offer.

### Live index mirroring registry records

Rejected. Timing of additions and removals would leak when cases join or
leave, and there would be no review before publication.

### Publish variants confirmed in fewer than five people

Rejected. Variants held by very few people carry a higher re-identification
risk.

### Store counts or person references for each variant

Rejected. Stored counts or pseudonymous references would need reconciling on
every withdrawal, deletion and duplicate merge, could drift above the true
number, and would create a second store of person-linked data. Recalculating
from patient records avoids both.

### Store catalogue state in `rettxdb` or reuse the legacy `mutations` container

Rejected. `rettxdb` is reserved for patient data and is nearly at its
container limit; the legacy container holds older report-linked records of a
different kind. The admin database already exists for admin-owned state.

### Link to ClinVar in the initial release

Deferred. Verified matching, re-checking and attribution add work and review
beyond the initial release.

### Show ClinVar classifications alongside each entry

Deferred. Restating classifications needs review, attribution and refresh
discipline beyond the initial release.

### Link to ClinVar by searching on shorthand

Rejected. Shorthand such as `R306C` can be ambiguous across transcripts and
records; only a verified variation identifier is reliable, should linking be
added later.
