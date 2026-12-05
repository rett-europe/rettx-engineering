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
      Own the public finder contract and the variant snapshot lifecycle.
      An exact MECP2 notation returns its matching published rettX-confirmed
      variant(s); a position query such as 306 returns the published
      variants at that position. Publish only variants in an owner-approved
      snapshot that met the validated-record-v1 rule (at least 2 distinct
      non-duplicate records) when prepared, and stop serving snapshots that
      are withdrawn or older than 720 hours (30 days). Return no
      counts, case or patient details. Keep superseded public responses
      unavailable and retire them without disrupting internal consumers.
  - repo: rettxadmin
    summary: |
      Let the accountable owner review the exact proposed snapshot (variant
      entries, verified names and positions, data cut-off, assumptions),
      approve or reject it, withhold variants from the next snapshot and
      withdraw the served snapshot immediately. Show in-app notifications
      without patient details.
  - repo: rettxinfra
    summary: |
      Keep snapshot, published-entry and decision state in the private admin
      data store, never the patient data store, with access limited to
      authorised preparation, serving and admin operations. Store no person
      references or counts.
  - repo: wordpress
    summary: |
      Build the English RettX finder at rettx.eu/variants/ as a
      direct-URL-only pilot: noindex, no sitemap entry or navigation links.
      Show matching published variants for exact notation and published
      variants at a queried position, each placed on the MECP2 protein map
      with reviewed domain labels, plus a plain-language disclaimer,
      friendly guidance and a feedback route. Show no counts, case details
      or ClinVar. Meet accessibility and search-input privacy requirements;
      do not reuse registry statistics.
  - repo: rettxweb
    summary: |
      Keep the legacy public search from returning variant-level results
      outside the approved snapshot. Retire its surface and redirect only
      after replacement launch checks pass and the pilot is ended by
      decision. Forward no search terms, query parameters or fragments;
      update links to the retired surface.
---

# Feature Specification: A rettX-powered MECP2 variant finder on rettx.eu

**Status**: Draft (revised for review)
**Created**: 2026-11-22
**Revised**: 2026-12-03 (variant-level search restored)

## Context and direction

A family holding a MECP2 report can search rettX-confirmed variants.
An exact notation returns its matching published variant(s); a position
query such as `306` returns the published variants at that position. Each
result is placed on the MECP2 protein map with reviewed domain labels.
Results never show counts, case or patient details. ClinVar is out of
scope. See [ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

This restores variant-level search after the earlier 2026-12-03 revision
to an aggregate-only histogram, which did not match the intended
behaviour. The rounded-share histogram is not part of this draft; any
future aggregate view needs its own privacy review.

The public catalogue is a versioned snapshot, not a live registry view.
Every served snapshot is approved by the accountable owner. These are the
rules for what gets published and how long a snapshot lasts:

| Rule | Value | Status |
|---|---|---|
| When a variant is shown | At least 2 distinct non-duplicate records (the `validated-record-v1` policy, FR-002) | **Decided by the DPO** (policy approved 2026-12-02, confirmed for the finder 2026-12-04) |
| Maximum snapshot age | 720 hours (30 days) | **Decided by the DPO** (2026-12-04) |
| Participant withdrawal timing | A withdrawal manually reflected in rettX takes effect at the next owner-approved snapshot; the variant stays in the current release until then | Draft proposal, **requires privacy/legal review** |

In plain terms: a variant appears once rettX holds at least two separate,
validated records for it that nobody has flagged as duplicates. This counts
records, not verified people. If one person has two records and nobody has
spotted the duplicate, the variant could appear on the strength of that one
person. The DPO has accepted that trade-off.

Showing a variant still tells the public that rettX holds it for at least
two records. The remaining privacy/legal gates (participant withdrawal
timing and consent criteria) and the clinical gates are still open, so
nothing in this draft approves a release.

The initial page is a low-visibility pilot at `rettx.eu/variants/`,
available to anyone with the URL but absent from navigation and the
sitemap and marked noindex. Discoverability controls are not access
controls. The finder gives orientation, not a diagnosis, clinical
interpretation or individual medical advice.

This draft authorises no fan-out, data publication, production deployment,
live-site change, issue-state change or legacy cutover. Routing and access
for `rett-europe/wordpress` must be verified before readiness. Website
publication follows that repository's separate approval process.

## Delivery responsibilities

| Area | Owner |
|---|---|
| Public contract, search, snapshot preparation and serving | `rettxapi` |
| Owner review, approval, rejection, withholding, withdrawal and notifications | `rettxadmin` |
| Private admin-owned storage and resource permissions | `rettxinfra` |
| Public pilot, results, protein map, labels, feedback and accessibility | `rett-europe/wordpress` |
| Legacy entry-point retirement and clean redirect | `rettxweb` |

Reuse `rettxmutation` capabilities where appropriate; a library change is
not assumed. Each repository owns its implementation and technical choices.
The [public contract](contracts/public-variant-search.md) and
[admin contract](contracts/admin-variant-catalogue.md) describe the shared
outcomes, not an inventory of downstream code.

## User scenarios and acceptance

### 1. Find an exact variant (P1)

A family member enters notation from a report, such as `p.Arg306Cys`,
`R306C` or a transcript-qualified coding change, and sees the matching
published rettX-confirmed variant(s) with their verified names and
position on the protein map.

- Recognised protein and transcript-qualified coding notation matches the
  published entry's verified names, including its verified name on the
  other transcript where available.
- A coding change without a transcript discloses the assumed reference and
  lets the visitor select the alternative; transcripts are never silently
  combined.
- If no published variant matches, the page says only that the variant is
  not in the published rettX finder. It never implies the variant does not
  exist, is clinically insignificant or is unrelated to Rett syndrome, and
  never distinguishes absent, below-threshold or withheld variants.
- A recognised notation with no published match MAY still be placed on the
  protein map from reference data alone; that placement is identical
  whether the variant is absent, below threshold or withheld.
- Malformed, unrecognised or non-MECP2 input gets friendly accepted
  examples without an input echo or guessed correction.

### 2. Browse a position (P1)

A visitor enters a position such as `306` or `R306` and sees the published
variants at that position, highlighted on the protein map.

- A bare number is matched separately against protein and coding-DNA
  positions, each in a clearly labelled group.
- A residue-qualified query matches only where the validated reference
  residue agrees.
- Predicted protein positions are labelled as predicted, never as observed.
- No position result shows counts, frequency, ordering by frequency or case
  details.

### 3. Use the finder privately (P1)

A visitor needs no account or patient submission. Inspection of responses,
page state, URLs, storage, logs and telemetry finds no retained search terms
or case details. Searches read only the served approved snapshot, never
live registry data, and perform no external lookup.

### 4. Control publication (P1)

The owner reviews the exact prepared snapshot before approval. Until then
the previous approved snapshot, or none, is served. A changed draft
invalidates the reviewed version. A failed or partial preparation cannot
replace the served snapshot. At approval, a quick recheck refuses the
snapshot if any variant no longer has two qualifying records. Owner withdrawal immediately stops
serving the snapshot. A snapshot older than the maximum age stops serving.

### 5. Validate the pilot and migrate safely (P2)

The pilot is reachable directly, noindex and absent from navigation and the
sitemap. An existing feedback route warns against personal or medical
details. The legacy search returns no variant-level results outside the
approved snapshot while reachable; its clean redirect is enabled only after
launch checks and an explicit decision to end the pilot.

## Requirements

Identifiers are retained from earlier revisions for traceability.

### Scope, privacy and publication

- **FR-001**: Search and snapshot preparation MUST be MECP2-only, enforced
  beyond the page.
- **FR-002**: The finder MUST use the `validated-record-v1` eligibility
  policy, which the DPO approved on 2026-12-02 and confirmed for the finder
  on 2026-12-04. A variant MAY be published only if, at preparation, it has
  at least 2 distinct non-duplicate records. A record counts only if it is
  active, not deleted, holds a validated MECP2 variant (FR-040), and has no
  active or confirmed duplicate review. Records MUST be counted
  transiently, and different transcript spellings of the same variant
  MUST NOT make one record count twice.
  This policy counts records, not verified people. A person with two
  records that nobody has flagged as duplicates could make a variant
  eligible alone. The DPO has accepted that trade-off. The
  `verified-identity-v1` policy remains supported but is not the launch
  policy. This replaces the earlier "at least 2 distinct people" wording.
  Consent criteria still require privacy/legal approval.
- **FR-003**: Public output MUST contain only published variant entries
  (verified names per transcript, verified and labelled predicted
  positions, reviewed domain), calculation assumptions and snapshot
  identity and date. It MUST NOT expose counts, banded counts, frequency,
  prevalence, case dates, locations, demographics, phenotype, documents
  or identifiers.
- **FR-004**: A draft MAY be prepared monthly or on request, but every
  served snapshot MUST have owner approval of its exact version.
  Preparation MUST NOT publish. Owner snapshot withdrawal MUST stop serving
  immediately. Participant consent withdrawal is separate: the proposed
  manual process updates the relevant rettX record; **draft proposal: the
  affected variant remains in the current release until the next
  owner-approved snapshot. Requires privacy/legal review.** Nothing
  automatically propagates a withdrawal recorded outside rettX. The owner
  MAY withdraw the served snapshot sooner.
- **FR-005**: Each result MUST show only the verified notation and
  transcript information needed to identify the entry, its verified or
  labelled predicted position and reviewed domain. Missing or uncertain
  information MUST be omitted or explicitly labelled, never guessed.
- **FR-006**: Accepted notation MUST include one- or three-letter protein
  changes with or without `p.`, predicted `p.(Arg306Cys)` notation,
  shorthand such as `R306C`, transcript-qualified coding changes, protein
  positions such as `R306` and bare numbers such as `306`. No guessed typo
  corrections or fuzzy suggestions of a different variant are allowed.
  Examples are synthetic, not membership claims.
- **FR-007**: Transcript-free coding input MUST disclose its default
  reference and allow selection of the alternative; ambiguous input MUST be
  identified with its choices. Transcripts MUST NOT be silently combined.
- **FR-008**: Full deletion and complex notation MUST be preserved exactly
  as validated. No pathogenicity, prognosis, phenotype, treatment or
  individual-impact claim may be made.
- **FR-009**: A no-match result MUST say only that the variant is not in the
  published rettX finder, MUST NOT imply anything clinical, and MUST be
  identical for absent, below-threshold and withheld variants.
- **FR-010**: No ClinVar matching, linking, importing or restatement is
  permitted.
- **FR-011**: Visitor searches MUST NOT trigger external calls or send
  search terms or rettX data to external services.
- **FR-012**: No patient-specific information, clinical interpretation,
  prognosis or treatment guidance may be provided.
- **FR-013**: Terms MUST NOT enter URLs, browser storage, logs, traces,
  analytics or error reports. No account or patient submission is required.
- **FR-014**: Snapshot identity and approval date MUST be public.
- **FR-015**: Public search MUST read only the served approved snapshot,
  never live registry data. Superseded public responses outside that
  snapshot MUST stay unavailable and be retired. Internal search remains
  unaffected.
- **FR-016**: Every public response MUST use an explicit field allowlist.
- **FR-017**: The reachable legacy search MUST return no variant-level
  result outside the approved snapshot. Redirect only after launch checks
  and the decision to end the pilot; forward no terms, query parameters or
  fragments.
- **FR-018**: The English page MUST use RettX branding at
  `rettx.eu/variants/` and meet accessibility requirements.
- **FR-019**: Verify website routing, access and the actionable fan-out
  slice before marking this spec `ready`.
- **FR-020**: Unavailability MUST be distinguishable from invalid input and
  from no match; failed preparation MUST NOT be reported as success.

### Snapshot safeguards and state

- **FR-021**: Replaced: there is no automatic between-release removal.
  Changes take effect through owner snapshot withdrawal, the next approved
  snapshot and maximum age (FR-004, FR-043).
- **FR-022**: An owner withholding MUST exclude the variant from every later
  snapshot until the owner approves its return. It takes effect at the next
  approved snapshot; the owner MAY withdraw the served snapshot sooner.
- **FR-023**: An unverifiable snapshot MUST NOT be served. Notify the owner
  without exposing the cause publicly or disrupting internal search.
- **FR-024**: In-app notifications MUST cover preparation, failure,
  approval, rejection, withdrawal and expiry without patient details.
  Email is deferred beyond the MVP.
- **FR-025**: Replaced by FR-015 and FR-017.

### Search behaviour

- **FR-026**: For a complete variant query, exact matches against verified
  published names MUST be returned. A same-position fallback for a
  non-matching exact query is not part of this draft.
- **FR-027**: A bare number MUST be matched separately against protein and
  coding-DNA positions, each in a clearly labelled group. Related notations
  such as `c.306+1` or `c.*306` appear only in a separate related-notation
  group, never as c.306 coordinate matches. Explicitly qualified input MUST
  match only its own position.
- **FR-028**: Coordinate systems, transcripts and start/end pairs MUST stay
  separate. A verified inclusive range matches any position within it.
  Protein positions MUST NOT be inferred by dividing coding-DNA positions.
- **FR-029**: A residue-qualified query such as `R306` MUST match only where
  the validated reference residue agrees.
- **FR-030**: `*` and `X` are genetic notation, not wildcards. There is no
  wildcard search.
- **FR-031**: Results MUST show verified transcript-specific names and
  disclose unresolved ambiguity.
- **FR-032**: Checked predicted protein positions MAY be used for position
  matching, labelled as predicted; unchecked predictions MUST NOT be shown
  or matched.
- **FR-033**: Removed for this draft: predicted-downstream groups for
  upstream stops or frameshifts.
- **FR-034**: A published variant whose coordinate cannot be verified
  remains searchable by its verified name only, is not returned for
  unsupported position matches and is flagged for admin review.
- **FR-035**: Each result and position query MUST be shown on the MECP2
  protein map with reviewed domain labels. The map MAY mark positions of
  published variants by presence only, never by size, colour intensity or
  other cue that encodes counts. No per-variant articles, regional
  type-of-change breakdowns or share histograms.
- **FR-036**: Recalculate eligibility transiently from validated records at
  each preparation. Persist no per-variant counts, person identifiers,
  pseudonymous references or per-person snapshots outside patient records.
- **FR-037**: Persist only snapshot entries (verified variant facts),
  owner decisions and withholdings, versioned assumptions, data cut-off and
  approval state.
- **FR-038**: A failed or partial preparation MUST NOT be offered
  for approval, widen the catalogue or replace the served snapshot.
- **FR-039**: The served public index MUST hold only entries of the current
  approved snapshot and be fully replaced, including deletions, when a new
  snapshot is approved, with no counts.
- **FR-040**: "Normalised" means checked by VariantValidator through
  rettxmutation; "validated" or "confirmed" means an admin decision.
- **FR-041**: Preparing a catalogue is one plain read of the records,
  noting when it was read. When the owner approves, one simple recheck
  confirms that each variant still has at least two qualifying records
  (FR-002); if any does not, approval is refused. Records deleted or
  withdrawn after approval drop out at the next catalogue. No extra
  consistency safeguard is required (owner decision, 2026-12-05).
- **FR-042**: Snapshot state changes MUST be serialised. Approval applies
  only to the reviewed draft version; stale decisions MUST be rejected.
- **FR-043**: Stop serving a snapshot more than 720 hours (30 days) after
  its approval (DPO decision, 2026-12-04). Under the draft withdrawal
  proposal (FR-004), a participant withdrawal reflected in rettX therefore
  leaves the public catalogue no later than the next approved snapshot or
  expiry of the served one. FR-023 applies.

### Map, reference and pilot

- **FR-044**: Use the MECP2 e2 map (NM_004992 / NP_004983, 486 amino acids).
  Conversion from e1 (NM_001110792 / NP_001104262, 498 amino acids) MUST use
  clinically reviewed correspondence for the shared region; proposed e2 =
  e1 minus 12. e1-only N-terminal positions have no e2 equivalent. Apply the
  same rules to published entries and visitor input.
- **FR-045**: Removed: aggregate ranges and rounded shares.
- **FR-046**: Publish and link the versioned calculation assumptions used.
- **FR-047**: Results depend only on the query and the served snapshot.
  Reference-only placement of an unmatched query MUST NOT depend on
  registry data.
- **FR-048**: Malformed, unrecognised or other-gene input MUST receive
  structured, localisable guidance and accepted examples without echo.
  Recognised changes without a single protein position MUST be explained
  as not placeable on the map.
- **FR-049**: Domain boundaries and terminology MUST have clinical review.
- **FR-050**: State plainly that being in rettX or on the map does not
  establish whether a change causes a condition, and refer questions to the
  clinical team.
- **FR-051**: Pilot access MUST work by direct URL, with noindex, no sitemap
  listing and no menus or navigation links. This is not access control and
  weakens none of the privacy requirements; no password is assumed.
- **FR-052**: Use an existing RettX feedback channel, warn against personal
  or medical details, and store no feedback in the finder itself.
- **FR-053**: Public operations SHOULD have rate limits. A limited request
  MUST receive generic retry-later guidance without the query.

## Calculation assumptions requiring review

- Eligibility: `validated-record-v1`, at least 2 distinct non-duplicate
  records, evaluated at preparation (FR-002; DPO decision).
- Counting unit: records, not verified people; the undetected-duplicate
  risk is the DPO's accepted trade-off (FR-002).
- Maximum snapshot age: 720 hours (30 days) from approval (FR-043; DPO
  decision).
- Reference: e2, with reviewed e1 correspondence and an explicit default
  for transcript-free coding input (proposed: NM_004992).
- Predicted protein notation: labelled as predicted, not observed.
- Multi-residue deletions, duplications, frameshifts and stops: proposed
  map placement at the first affected residue, not an inferred effect.
- Not placeable: intronic, UTR, whole-gene, larger rearrangements and
  e1-only positions without a single e2 map position.
- Domain labels, boundaries and disclaimer: clinical review required.

This public draft contains no registry figures or lists of variants.
Those remain private review inputs until separately approved.

## Out of scope

Counts, frequencies or prevalence; case or patient details; variants not
confirmed in rettX or below the approved threshold; ClinVar; clinical
interpretation; per-variant articles; share histograms or regional
type-of-change breakdowns; non-English pages; pilot access control unless
separately decided; and changes to internal search consumers.

## Success criteria

- **SC-001**: An audit of fixtures proves every served entry met the
  approved threshold at preparation and that withheld or below-threshold
  variants are absent.
- **SC-002**: Snapshot storage, public output and notifications contain no
  person data, counts or case details.
- **SC-003**: Synthetic exact queries return their matching published
  entries; position queries return exactly the published entries at that
  position in correctly labelled groups; no-match output is identical for
  absent, below-threshold and withheld fixtures.
- **SC-004**: Synthetic terms are absent from URLs, storage and telemetry;
  visitor requests cause no external calls and no live registry reads.
- **SC-005**: Fixtures cover accepted forms, transcript defaults, e1
  conversion and e1-only positions, predicted and multi-residue notation,
  `*` and `X`, bare numbers, not-placeable input, invalid input and missing
  snapshots.
- **SC-006**: Preparation, the approval recheck, stale approval, rejection,
  withholding, withdrawal, expiry, concurrent decisions and failure tests
  enforce FR-004 and FR-038 to FR-043, including no count persistence.
- **SC-007**: Pilot discoverability settings and feedback work as specified.
- **SC-008**: Legacy responses reveal no entries outside the approved
  snapshot; redirect tests prove no terms, parameters or fragments are
  forwarded.
- **SC-009**: The English page and protein map meet WCAG 2.2 AA and
  branding requirements; labels, conversion and disclaimer have clinical
  sign-off.

## Decisions and launch gates

**Decided direction**: variant-level search of rettX-confirmed variants by
exact notation and by position; protein-map placement with published
positions marked by presence only and no share chart; a non-matching exact
query returns "no match" only, without same-position fallback; no counts
or case details; no ClinVar; owner-approved snapshots without automatic
approval; direct-URL pilot; in-app notifications for MVP (owner decisions,
2026-12-03).

**DPO decisions (2026-12-04)**: eligibility uses `validated-record-v1`
(at least 2 distinct non-duplicate records), which counts records rather
than verified people as an accepted trade-off, replacing the earlier
"distinct people" basis; `verified-identity-v1` remains supported but is
not the launch policy. Maximum snapshot age is 720 hours (30 days).

**Owner decision (2026-12-05)**: the change-tracking consistency safeguard
is removed. Preparing a catalogue is one plain read of the records; one
recheck at approval refuses any variant that no longer has two qualifying
records; records deleted or withdrawn after approval drop out at the next
catalogue (FR-041). No change-feed validation or related configuration
flag is a launch gate.

**Draft proposal, not approved**: a participant withdrawal manually
reflected in rettX takes effect at the next owner-approved snapshot. This
timing is explicitly flagged for privacy/legal review.

**Before `ready`**: privacy/legal review of owner and participant
withdrawal timing and consent criteria; clinical/reference and parser
correctness; default reference and
placement assumptions; domain labels and disclaimer; accountable owner;
feedback channel; rate limits; legacy retirement; website routing/access
and page publication. Password protection remains an explicit decision if
needed, not an assumed safeguard.

## Constitution check

I: orientation without patient submission or extra caregiver burden.
II: snapshot-only serving, no counts or case details, reviewed threshold,
lawful basis and withdrawal gates; no privacy approval is inferred from
earlier reviews. III: public requirements, assumptions and snapshot
provenance. IV: no diagnosis; clinical review of reference and explanatory
content. V: plain English and WCAG 2.2 AA. VI: allowlisted output,
authorised owner decisions and no query telemetry. VII: private
implementation inventories and registry figures stay private. VIII:
explicit ownership and bounded snapshot lifecycle. Principles I-III are not
weakened.
