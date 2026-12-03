---
spec_id: "060"
slug: "mecp2-public-variant-finder"
title: "A rettX-powered MECP2 variant finder on rettx.eu"
status: draft   # draft | ready | accepted | superseded
authored: "2026-11-22"
author: "perocha"
source_issue: ""
relates_to: "specs/053-gene-confirmed-variant-unspecified/; specs/030-mecp2-distribution/ (admin-only, not reused publicly); docs/adr/0017-rettx-powered-mecp2-catalogue.md; docs/adr/0002-cross-cutting-gap-analysis-pipeline.md"
fanout:
  - repo: rettxapi
    summary: |
      Own the public finder contract and aggregate snapshot lifecycle.
      Interpret MECP2 notation into a protein-map position using only the
      notation and fixed reference data, independently of rettX membership.
      Prepare aggregate snapshot drafts with contiguous ranges of at least
      five counted records, rounded shares and recorded assumptions; serve
      only owner-approved snapshots and support immediate owner withdrawal.
      Return no variant-level entries, counts, membership or case details.
      Keep superseded variant-level public responses unavailable and retire
      them without disrupting internal consumers.
  - repo: rettxadmin
    summary: |
      Let the accountable owner review snapshot ranges, rounded shares,
      not-mapped share, assumptions and data cut-off, and approve, reject or
      withdraw snapshots. Show in-app snapshot notifications without variant
      or patient details.
  - repo: rettxinfra
    summary: |
      Keep snapshot and curation state in the private admin data store,
      never the patient data store, with access limited to authorised
      preparation and admin operations. Store no person references or exact
      counts. No public variant-level search index is needed.
  - repo: wordpress
    summary: |
      Build the English RettX finder at rettx.eu/variants/ as a
      direct-URL-only pilot: noindex, no sitemap entry or navigation links.
      Show the interpreted position against the approved protein-map
      histogram, reviewed domain labels, a plain-language disclaimer,
      friendly guidance and a feedback route. Show no variant match,
      catalogue, counts or type-of-change breakdown. Meet accessibility
      and search-input privacy requirements; do not reuse registry statistics.
  - repo: rettxweb
    summary: |
      Keep the legacy public search from returning variant-level results.
      Retire its surface and redirect only after replacement launch checks
      pass and the pilot is ended by decision. Forward no search terms,
      query parameters or fragments; update links to the retired surface.
---

# Feature Specification: A rettX-powered MECP2 variant finder on rettx.eu

**Status**: Draft (revised for review)
**Created**: 2026-11-22
**Revised**: 2026-12-03

## Context and direction

The finder places a visitor's MECP2 notation on a protein map against an
owner-approved aggregate distribution of rettX validated records. It must
never reveal whether that exact variant is in rettX. This replaces the
earlier variant-level catalogue, its per-variant five-person threshold,
exact-match result groups and public variant index. ClinVar is out of scope.
See [ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

Interpretation uses only the submitted notation and fixed reference data.
It is useful whether or not rettX holds the variant. The histogram is a
versioned snapshot, not a live registry view: contiguous position ranges
with at least five counted records per range, rounded shares and a rounded
not-mapped share. The minimum applies to ranges, not individual variants.
No actual registry figures, range boundaries or analysis results are
approved for publication by this draft.

The initial page is a low-visibility pilot at `rettx.eu/variants/`, available
to anyone with the URL but absent from navigation and the sitemap and
marked noindex. Discoverability controls are not access controls. The
finder gives orientation, not a diagnosis, clinical interpretation or
individual medical advice.

This draft authorises no fan-out, data publication, production deployment,
live-site change, issue-state change or legacy cutover. Routing and access
for `rett-europe/wordpress` must be verified before readiness. Website
publication follows that repository's separate approval process.

## Delivery responsibilities

| Area | Owner |
|---|---|
| Public contract, interpretation, snapshot preparation and serving | `rettxapi` |
| Owner review, approval, rejection, withdrawal and notifications | `rettxadmin` |
| Private admin-owned storage and resource permissions | `rettxinfra` |
| Public pilot, histogram, labels, feedback and accessibility | `rett-europe/wordpress` |
| Legacy entry-point retirement and clean redirect | `rettxweb` |

Reuse `rettxmutation` capabilities where appropriate; a library change is
not assumed. Each repository owns its implementation and technical choices.
The [public contract](contracts/public-variant-search.md) and
[admin contract](contracts/admin-variant-catalogue.md) describe the shared
outcomes, not an inventory of downstream code.

## User scenarios and acceptance

### 1. Place a notation on the map (P1)

A family member enters notation from a report and sees its position on the
MECP2 e2 map, the reference used, any conversion and the containing range's
rounded share when an approved snapshot is available.

- Recognised protein and transcript-qualified coding changes are placed
  using reviewed reference rules, without reading registry data.
- e1 notation is converted only where a reviewed e2 equivalent exists;
  e1-only positions are explained as not placeable on this map.
- A coding change without a transcript reports the assumed reference and
  lets the visitor select the alternative.
- Intronic, UTR, whole-gene and other changes without a single protein
  position receive a not-placeable explanation, not a clinical conclusion.
- Malformed, unrecognised or non-MECP2 input gets friendly accepted examples
  without an input echo or guessed correction.
- Synthetic inputs at the same interpreted position yield the same result
  regardless of whether either exists in fixture registry data.

### 2. Understand the aggregate (P1)

A visitor sees contiguous histogram ranges across the protein, rounded
shares, a separately rounded not-mapped share, reviewed domain labels,
snapshot identity and approval date, and versioned calculation assumptions.

- Every published range has at least five counted records; smaller ranges
  are merged before review. No exact or banded counts are shown.
- There are no variant lists, membership badges or types-of-change panels.
- The page explains that position does not establish whether a change
  causes a condition and refers questions to the visitor's clinical team.
- Without an approved usable snapshot, the histogram is unavailable;
  reference-only position interpretation remains available.

### 3. Use the finder privately (P1)

A visitor needs no account or patient submission. Inspection of responses,
page state, URLs, storage, logs and telemetry finds no retained search terms
or case details. Interpretation performs no registry or external-service
lookup, and membership cannot affect response content or timing.

### 4. Control publication (P1)

The owner reviews a prepared draft before approval. Until then the previous
approved snapshot, or none, is served. A changed draft invalidates the
reviewed version. Failed, partial or incoherent preparation cannot replace
the served snapshot. Owner withdrawal immediately hides the histogram.

### 5. Validate the pilot and migrate safely (P2)

The pilot is reachable directly, noindex and absent from navigation and the
sitemap. An existing feedback route warns against personal or medical
details. The legacy search returns no variant-level results while reachable;
its clean redirect is enabled only after launch checks and an explicit
decision to end the pilot.

## Requirements

Identifiers are retained from the earlier design for traceability. Removed
requirements do not authorise variant-level public output.

### Scope, privacy and publication

- **FR-001**: Interpretation and snapshot preparation MUST be MECP2-only,
  enforced beyond the page.
- **FR-002**: Snapshots MUST use validated MECP2 records under an explicitly
  documented counting policy. A person-based policy counts a verified
  distinct person once per variant and excludes unresolved duplicates. The
  record-based policy counts an active validated record once per variant,
  excluding open, superseded or duplicate-confirming reviews; reviews
  resolved as not duplicate or insufficient evidence do not exclude it.
  Transcript spellings MUST NOT multiply a record's contribution. There is
  no per-variant inclusion threshold. Consent and withdrawal criteria
  require privacy/legal approval before launch.
- **FR-003**: Registry-derived public output MUST contain only position
  ranges, rounded shares, a rounded not-mapped share, calculation
  assumptions and snapshot identity and date. It MUST NOT expose variant
  names or lists, membership, exact or banded counts, prevalence, case
  dates, locations, demographics, phenotype, documents or identifiers.
- **FR-004**: A draft MAY be prepared monthly or on request, but every
  served snapshot MUST have owner approval. Preparation MUST NOT publish.
  Publication timing MUST NOT reveal individual additions. Owner snapshot
  withdrawal MUST stop serving immediately. Participant consent withdrawal
  is separate: the proposed manual process updates the relevant registry
  record, then prepares and approves a replacement snapshot. Nothing
  automatically propagates a withdrawal recorded outside rettX. Applying
  participant withdrawal at the next approved snapshot rather than
  immediately requires privacy/legal approval; the owner MAY withdraw the
  served snapshot sooner.
- **FR-005**: Results MUST show only the interpreted position, reference,
  conversion or reference assumption, reviewed domain and containing range's
  rounded share when available. Unknown values MUST NOT be guessed.
- **FR-006**: Accepted notation MUST include recognisable one- or
  three-letter protein changes with or without `p.`, predicted
  `p.(Arg306Cys)` notation, shorthand such as `R306C`, transcript-qualified
  coding changes and positions such as `R306` or `306`. No guessed typo
  corrections are allowed. Examples are synthetic, not membership claims.
- **FR-007**: Transcript-free coding input MUST disclose its default
  reference and allow selection of the alternative; transcripts MUST NOT
  be silently combined.
- **FR-008**: Full deletion or complex notation MUST NOT be rewritten into
  an inferred effect, and no pathogenicity, prognosis, phenotype, treatment
  or individual-impact claim may be made.
- **FR-009**: Replaced: there is no "not in rettX" outcome. Equivalent
  interpreted positions MUST give membership-independent content and timing.
- **FR-010**: No ClinVar matching, linking, importing or restatement is
  permitted.
- **FR-011**: Visitor searches MUST NOT trigger external calls or send
  search terms or rettX data to external services.
- **FR-012**: No patient-specific information, clinical interpretation,
  prognosis or treatment guidance may be provided.
- **FR-013**: Terms MUST NOT enter URLs, browser storage, logs, traces,
  analytics or error reports. No account or patient submission is required.
- **FR-014**: Snapshot identity and approval date MUST be public.
- **FR-015**: Removed: the public variant index. Superseded variant-level
  public responses MUST stay unavailable and be retired; an existing public
  variant index MUST NOT be served. Internal search remains unaffected.
- **FR-016**: Every public response MUST use an explicit field allowlist.
- **FR-017**: The reachable legacy search MUST return no variant-level
  result. Redirect only after launch checks and the decision to end the
  pilot; forward no terms, query parameters or fragments.
- **FR-018**: The English page MUST use RettX branding at
  `rettx.eu/variants/` and meet accessibility requirements.
- **FR-019**: Verify website routing, access and the actionable fan-out
  slice before marking this spec `ready`.
- **FR-020**: Unavailability MUST be distinguishable from invalid input;
  failed preparation MUST NOT be reported as success.

### Snapshot safeguards and state

- **FR-021**: Removed: automatic per-variant removal. Replaced by owner
  snapshot withdrawal and maximum age (FR-004, FR-043).
- **FR-022**: Variant withholding remains internal curation and does not
  change the aggregate; aggregate concerns require snapshot rejection or
  withdrawal.
- **FR-023**: An unverifiable snapshot MUST NOT be served. Notify the owner
  without exposing the cause publicly or disrupting internal search.
- **FR-024**: In-app notifications MUST cover preparation, failure,
  approval and withdrawal without variant or patient details. Email is
  deferred beyond the MVP.
- **FR-025**: Replaced by FR-015 and FR-017.
- **FR-026** through **FR-034**: Removed: variant-entry result groups,
  matching, predictions and incomplete-position notes. Replaced by
  reference-only interpretation (FR-044, FR-047).
- **FR-035**: Replaced: show the protein map and histogram with reviewed
  labels and explanatory text. No per-variant explanation or regional
  type-of-change breakdown.
- **FR-036**: Recalculate aggregates transiently from validated records.
  Persist no per-variant or exact range counts, person identifiers,
  pseudonymous references or per-person snapshots outside patient records.
- **FR-037**: Persist only owner decisions and snapshot boundaries,
  rounded shares, rounded not-mapped share, versioned assumptions, data
  cut-off and approval state. Existing internal curation may remain.
- **FR-038**: Failed, partial or incoherent preparation MUST NOT be offered
  for approval or replace the served snapshot.
- **FR-039**: Removed: public variant-index replacement. See FR-015.
- **FR-040**: "Normalised" means checked by VariantValidator through
  rettxmutation; "validated" or "confirmed" means an admin decision.
- **FR-041**: Each preparation MUST record a data cut-off and demonstrate
  that no relevant change, including deletion, occurred during its read.
  Otherwise it is incoherent.
- **FR-042**: Snapshot state changes MUST be serialised. Approval applies
  only to the reviewed draft version; stale decisions MUST be rejected.
- **FR-043**: Stop serving a snapshot older than the maximum age agreed
  with privacy/legal review; FR-023 applies.

### Map, interpretation and pilot

- **FR-044**: Use the MECP2 e2 map (NM_004992 / NP_004983, 486 amino acids).
  Conversion from e1 (NM_001110792 / NP_001104262, 498 amino acids) MUST use
  clinically reviewed correspondence for the shared region; proposed e2 =
  e1 minus 12. e1-only N-terminal positions have no e2 equivalent. Apply the
  same rules to records and visitor input.
- **FR-045**: Ranges MUST be contiguous and non-overlapping across 1-486.
  Every range MUST contain at least five counted records; merge smaller
  ranges into neighbours before review. If the minimum cannot be met,
  preparation fails. Show rounded percentages of mapped records and a
  separately rounded not-mapped share. Proposed rounding: whole percent,
  with "less than 1%" where applicable. Do not prescribe a fixed number of
  ranges independently of the approved data.
- **FR-046**: Publish and link the versioned calculation assumptions used.
- **FR-047**: Interpretation MUST use only notation and fixed reference
  data, never catalogue, registry or variant-level state. Results depend
  only on interpreted position/reference and the served snapshot, never
  membership. No count, match badge or variant list is permitted.
- **FR-048**: Malformed, unrecognised or other-gene input MUST receive
  structured, localisable guidance and accepted examples without echo.
  Recognised changes without a single protein position MUST receive a
  distinct not-placeable outcome.
- **FR-049**: Domain boundaries and terminology MUST have clinical review.
- **FR-050**: State plainly that the map does not establish whether a
  change causes a condition and refer questions to the clinical team.
- **FR-051**: Pilot access MUST work by direct URL, with noindex, no sitemap
  listing and no menus or navigation links. This is not access control and
  weakens none of the privacy requirements; no password is assumed.
- **FR-052**: Use an existing RettX feedback channel, warn against personal
  or medical details, and store no feedback in the finder itself.
- **FR-053**: Public operations SHOULD have rate limits. A limited request
  MUST receive generic retry-later guidance without the query.

## Calculation assumptions requiring review

- Reference: e2, with reviewed e1 correspondence and an explicit default
  for transcript-free coding input (proposed: NM_004992).
- Counting unit: the configured, documented FR-002 policy.
- Predicted protein notation: proposed placement at its stated residue,
  disclosed as including predicted positions, not observed effects.
- Multi-residue deletions, duplications, frameshifts and stops: proposed
  placement at the first affected residue, not an inferred downstream effect.
- Not mapped: intronic, UTR, whole-gene, larger rearrangements, e1-only
  regions and unreadable notation without a single map position.
- Ranges and rounding: FR-045; exact counts remain transient.
- Domain labels, boundaries and disclaimer: clinical review required.

This public draft contains no actual analysis figures or proposed
data-derived range count. Those remain private review inputs until
separately approved for publication.

## Out of scope

Variant membership, per-variant counts or thresholds, catalogue entries,
automatic per-variant removals, public variant indexes, ClinVar, clinical
interpretation, regional type-of-change breakdowns, non-English pages,
pilot access control unless separately decided, and changes to internal
search consumers.

## Success criteria

- **SC-001**: An audit proves every served range has at least five counted
  records, ranges cover 1-486 without gaps or overlaps, and shares are rounded.
- **SC-002**: Snapshot storage, public output and notifications contain no
  person data, counts, variant lists or case details.
- **SC-003**: Synthetic inputs with identical interpreted position and
  reference yield byte-identical results for a fixed snapshot, with no
  measurable membership-dependent timing and no registry or catalogue read.
- **SC-004**: Synthetic terms are absent from URLs, storage and telemetry;
  visitor requests cause no external calls.
- **SC-005**: Fixtures cover accepted forms, transcript defaults, e1
  conversion and e1-only positions, predicted and multi-residue notation,
  not-placeable input, invalid input and missing snapshots.
- **SC-006**: Preparation, stale approval, rejection, withdrawal, expiry,
  concurrent decisions and failure tests enforce FR-004 and FR-038 to
  FR-043, including no exact-count persistence.
- **SC-007**: Pilot discoverability settings and feedback work as specified.
- **SC-008**: Legacy responses reveal no variant entries; redirect tests
  prove no terms, parameters or fragments are forwarded.
- **SC-009**: The English page meets WCAG 2.2 AA and branding requirements;
  labels, conversion and disclaimer have clinical sign-off.

## Decisions and launch gates

**Decided direction**: aggregate-only map and approved snapshots;
membership-independent interpretation; no ClinVar; direct-URL pilot;
manual or monthly preparation without automatic approval; in-app
notifications for MVP. Record-based counting was accepted by the DPO for
counting on 2026-12-02, including the possibility of undetected duplicates;
this is not approval of aggregate publication or withdrawal timing.

**Before `ready`**: confirm privacy/legal and DPO coverage of the counting
unit, range minimum, rounding, snapshot age and both withdrawal timings;
whether snapshot safeguards replace earlier live eligibility gates;
clinical/reference and parser correctness; the default reference and
placement assumptions; accountable owner; feedback channel; rate limits;
interpretation location (browser or service); legacy retirement;
website routing/access and page publication. Password protection remains
an explicit decision if needed, not an assumed safeguard.

## Constitution check

I: orientation without patient submission or extra caregiver burden.
II: aggregate minimisation, membership-independent interpretation,
reviewed lawful basis and operational withdrawal gates; no privacy approval
is inferred. III: public requirements, assumptions and snapshot provenance.
IV: no diagnosis; clinical review of reference and explanatory content.
V: plain English and WCAG 2.2 AA. VI: allowlisted output, authorised owner
decisions and no query telemetry. VII: private implementation inventories
and unapproved analysis stay private. VIII: explicit ownership and bounded
snapshot lifecycle. Principles I-III are not weakened.
