# Research: MECP2 public variant finder

**Status**: Draft inputs for [spec.md](spec.md)

## Findings that shape the spec

- The finder is rettX-powered: only MECP2 variants confirmed in rettX for at
  least five distinct eligible people are searchable, with multiple records
  and transcript spellings for the same person counted once. Inclusion
  discloses that rettX holds confirmed cases and that the threshold is met;
  counts, dates, locations and other case details must never be disclosed.
  The user confirmed on 2026-11-23 that privacy/legal review approved public
  variant-level disclosure, including safeguards for potentially identifying
  variants. Whether that approval covers the five-person rule, the
  eligibility, consent and withdrawal criteria and the removal safeguards is
  not yet confirmed; this research does not define those criteria.
- Agreed release safeguards: a draft release is prepared monthly and
  published only after owner approval in rettX admin; variants falling below
  the threshold are removed automatically and the owner notified; manual
  withholding persists until approved for return; an unconfirmed removal
  pauses the affected public search while internal search continues.
  Notification emails carry no variant or patient details. The existing
  public search needs the same safeguards before replacement; they are not
  assumed to exist today.
- Terminology: patient mutations are *normalised* by VariantValidator
  through rettxmutation when they are added; *validated* (confirmed) is a
  separate admin decision, and every new mutation starts as pending review.
  The stored patient mutations do not record which normalisation version was
  used, or when.
- Existing counting does not meet the five-person rule. Platform statistics
  count each patient once per variant but compute nothing durable; the
  existing public search counts mutation records rather than people, has no
  minimum, shows prevalence labels, does not exclude test or duplicate
  records, keeps entries until explicitly deleted, and logs search terms.
- Storage decision: eligibility is recalculated in memory from patient
  records, never tracked, so withdrawal, deletion and duplicate merging need
  no reconciliation of stored counts or person references. Only owner
  release decisions, data-gap review outcomes, variant facts and a re-check
  cache are persisted, in a new `variant_catalogue` container in the admin
  database `rettxadmindb` (ADR 0013), not in the patient database `rettxdb`,
  which is reserved for patient data and nearly at its container limit. The
  legacy `mutations` container in `rettxdb` is no longer read or written, is
  not reused, and its retirement is separate cleanup.
- Recalculating eligibility needs a coherent view of patient data. A read
  across many patient records is not, by itself, a point-in-time snapshot, so
  each run records a data cut-off and checks that nothing relevant changed
  during its read; a run that cannot show this may only remove. Runs and
  publications are serialised through a catalogue version and expiring run
  ownership, and removals and withholdings recorded during a publication are
  re-applied before the index switches. A stale-eligibility limit makes the
  design fail closed if runs stop succeeding. Whether the patient data offers
  a change signal that also reveals deletions is still to be validated.
- Few public MECP2-specific lookups exist; RettBASE, previously a reference
  point, is offline.
- ClinVar matching and links were considered and are out of the initial
  release; they remain potential future work. Visitor searches do not call
  ClinVar, VariantValidator or any other external service.
- The MVP is expected to reuse the existing rettxmutation parsing and
  normalisation capabilities; change that library only if validation reveals
  a gap. The version inspected during research is older than the version
  pinned in the API's requirements; the version actually deployed is
  unverified. Parser behaviour, including deletion parsing, is unverified,
  and the inspected version may lose offset and coordinate
  context. Parser correctness, position extraction, start/end correlation and
  safe range and prediction behaviour are validation work, not established
  facts.
- Position search needs care: coordinate systems and transcripts must stay
  separate; protein positions cannot be derived by dividing coding-DNA
  positions by three; `*` is genetic notation (a protein stop, or a coding-DNA
  3′ UTR position), not a wildcard; intronic offsets such as `c.306+1` are
  distinct positions from `c.306`; and a residue such as `R306` must be
  validated rather than assumed from an overlapping range. Downstream effects
  of an upstream frameshift or stop can be shown only from a checked,
  transcript-specific prediction, labelled as predicted.
- A useful initial release can be limited to exact and position-based
  lookup, transcript identification and source provenance, with
  plain-language explanations and simple visuals built from expert-reviewed
  reusable patterns and checked variant facts. Individually written variant
  articles, evidence summaries and trials are explicitly deferred.
- Families, clinicians and researchers need different levels of detail, but
  all audiences can share the same validated result without exposing
  patient data.
- The site owner confirmed that `rettx.eu` is maintained in
  `rett-europe/wordpress` and production deployment is triggered from
  WordPress.com. The repository documentation describes a manually triggered
  WordPress.com deployment after merge. The agreed page is English, at
  `rettx.eu/variants/`.
- The prior website gap check examined a different repository; its findings
  were discarded. A read-only gap analysis of `rett-europe/wordpress` has
  since been completed:
  - The site has no existing search or finder capability. The finder is new
    website work, delivered as a self-contained page component that does not
    alter existing registry-statistics content.
  - Existing registry-statistics components on the site carry patient counts
    and fall back to sample data. They must not be reused as the finder's data
    source; the finder shows no counts and no sample data.
  - Because search input must not appear in URLs, the website needs a
    body-carrying request to a static path, either directly to the API
    (requiring explicit cross-origin permission) or through a same-origin
    relay. Either path must keep submitted terms out of logs, analytics,
    error telemetry, browser history, browser storage and shared caches.
  - New pages remain unpublished drafts, without navigation links, until
    explicitly approved. Repository deployment and page publication are
    separate steps.
  - Rough website effort, once the shared contract is stable: three to five
    engineering days including accessibility and acceptance testing.
- Control-plane changes for the `wordpress` route, fan-out allow-list, triage
  mapping and local delivery accounting were drafted outside this change and
  are not included in it; the route label has been reported as created. The
  owner reports Iris app access has been granted; routing and automated issue
  creation remain unverified.

## Unresolved research

- Confirm that the existing privacy/legal approval covers the five-person
  rule, the eligibility, consent and withdrawal criteria and the removal
  safeguards; confirm the accountable release owner.
- Verify how many variants are eligible under the five-person rule.
- Confirm existing duplicate-record handling is adequate for counting
  distinct people, and measure how quickly a required removal reaches
  public search.
- Complete expert review of the reusable explanation and visual patterns.
- Validate the deployed rettxmutation behaviour, including deletions,
  offsets and coordinate context, position extraction and start/end
  correlation.
- Confirm the page-publication process with the website repository.
- Verify Iris app access and end-to-end fan-out to `wordpress`.
- Decide direct cross-origin API access versus a same-origin website relay,
  and fix request limits, result limits, error shapes and cache rules in the
  shared contract, with acceptance examples for shorthand, transcript
  ambiguity, positions, deletions and complex notation.
- Verify the current Azure Search index generation and trigger, confirm the
  resource and refresh/cutover lifecycle for the dedicated public index, and
  inventory consumers of existing search behavior before changing it.
- Validate the supported shorthand, HGVS forms, positions, transcript
  resolution and complex-variant coverage against the validated catalogue.

The read-only repo gap reports informed these outcomes. Private implementation
inventories, code locations and operational details are intentionally not
reproduced in this public control-plane document.
