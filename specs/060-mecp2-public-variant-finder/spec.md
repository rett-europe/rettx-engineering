<!--
  Draft only. This spec does not fan out while status is `draft`.
  The rettx.eu website is maintained in rett-europe/wordpress. Its gap
  analysis is complete and its fan-out slice is declared below, but control
  plane routing for that repository is not part of this change and is
  unverified. The owner reports Iris access has been granted; verify that
  access and routing before this spec is marked ready.

  The RettX control plane is public. This document states cross-repository
  outcomes only; private implementation inventories and operational details
  remain in their originating repositories. All examples are synthetic
  notation examples; none states that a variant is in the rettX catalogue.
-->
---
spec_id: "060"
slug: "mecp2-public-variant-finder"
title: "A rettX-powered MECP2 variant finder on rettx.eu"
status: draft   # draft | ready | accepted | superseded
authored: "2026-11-22"
author: "perocha"
source_issue: ""
relates_to: "specs/053-gene-confirmed-variant-unspecified/ (distinguishes known gene from known variant); docs/adr/0017-rettx-powered-mecp2-catalogue.md; docs/adr/0002-cross-cutting-gap-analysis-pipeline.md"
fanout:
  - repo: rettxapi
    summary: |
      Own the public variant-search contract and the publication lifecycle of
      the public catalogue: curated, rettX-confirmed MECP2 variants that meet
      the five-person eligibility threshold, published as variant-level
      entries only after owner approval. Prepare a draft release monthly,
      remove a variant automatically when it falls below the threshold,
      honour manual withholding, and pause public search if a required
      removal cannot be confirmed. Public search returns only published
      entries, their validated notation and transcripts, verified positions
      and labelled predictions, in clearly separated result groups. Never
      return patient, count, case-date, location or other case-level fields.
      Apply the same safeguards to the existing public search before
      replacement, and keep internal consumers and their data needs intact.
  - repo: rettxadmin
    summary: |
      Let the accountable owner review and approve each prepared catalogue
      release, see and release manual privacy withholdings, review flagged
      data gaps, and receive in-app notifications of automatic removals and
      search pauses. Notifications must not reveal variant or patient details
      outside the authenticated admin view.
  - repo: rettxinfra
    summary: |
      Provide the private, admin-owned storage for durable catalogue state
      (owner release decisions, manual withholdings, data-gap review
      outcomes, checked variant facts and catalogue control state) in the
      admin data store, never the patient data store, with access limited to
      the catalogue release job and rettX admin. Provide a separate public
      search index that holds approved entries only. Store no patient
      references or counts.
  - repo: wordpress
    summary: |
      Build the RettX-branded, English MECP2 finder at rettx.eu/variants/.
      Integrate with the shared public search contract, show only validated
      variant-level notation, verified positions, labelled predictions and
      reviewed explanations and visuals, and keep result groups visibly
      separate. Meet the agreed accessibility and search-input privacy
      requirements. Do not reuse registry-statistics data or publish the page
      until the site's approval process is complete.
  - repo: rettxweb
    summary: |
      Retire the existing caregiver-app public search surface only after the
      replacement has passed its launch checks. Ensure the legacy address
      redirects without forwarding search terms, query parameters or
      fragments, and remove links that still direct users to the retired
      search.
---

# Feature Specification: A rettX-powered MECP2 variant finder on rettx.eu

**Status**: Draft
**Created**: 2026-11-22
**Revised**: 2026-12-01
**Input**: User direction to replace the public search at `app.rettx.eu/search`
with a RettX-branded MECP2 variant finder at `rettx.eu/variants/`, backed by
an Azure AI Search index, for families, clinicians and researchers, while
excluding all personally identifiable information. The finder is
rettX-powered: only variants confirmed in rettX for at least five eligible
people are searchable. ClinVar matching and links are potential future work,
not part of the initial release.

## Context

People may need help matching a MECP2 variant written on a genetic report to
consistent transcript-specific notation, or finding which variants affect a
given position. The finder should make that lookup clear without implying
that RettX diagnoses, interprets a person's result or provides clinical
advice.

The initial release is a precise lookup with plain-language orientation, not
an evidence portal. Its catalogue is **rettX-powered**: every entry is a
MECP2 variant confirmed in rettX, validated by rettX curation and confirmed
in at least **five distinct eligible people**. Variants that are not in
rettX, or that fall below the threshold, are not included, even when public
sources describe them.

Publishing a variant reveals that confirmed cases of it exist in rettX.
Because of the five-person threshold, inclusion itself also discloses that
the threshold is met; the finder discloses nothing more about those cases.
In combination with other information, a rare variant could identify a
person even if no direct identifiers are published. The user confirmed on
2026-11-23 that privacy/legal review approved public variant-level
disclosure, including safeguards for variants that could identify someone.
Whether that approval covers the five-person rule, the eligibility, consent
and withdrawal criteria, and the removal safeguards described here must be
confirmed before launch; this spec does not define those criteria.
Publication is a curated, owner-approved release rather than a live mirror of
registry records. See [ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

ClinVar, the public NCBI archive of variant interpretations, is not part of
the initial release: the finder does not match, link to or restate ClinVar
records. Linking to it is potential future work requiring a separate,
reviewed change. Visitor searches do not trigger live calls to ClinVar,
VariantValidator or any other external service.

The `rettx.eu` website is maintained in `rett-europe/wordpress`; production
deployment is triggered from WordPress.com. A read-only gap review of that
repository found no existing finder capability; the finder is new website
work and must not reuse the site's registry statistics components. Control
plane routing for website fan-out is not part of this change and has not been
verified. The owner reports Iris app access has been granted; access and
routing must be verified before marking this spec `ready`.

## Delivery Responsibilities

- **`rett-europe/wordpress`** owns the public finder experience on
  `rettx.eu`, including presentation, accessibility and integration with the
  public search contract. Its site publication and deployment follow the
  website's existing approval process.
- **`rettxapi`** owns the public search contract, catalogue eligibility,
  curation and release lifecycle, automatic removal and search pause, owner
  notification emails, and the same safeguards for the existing public
  search until it is replaced.
- **`rettxadmin`** owns the owner's release approval, withholding, data-gap
  review and in-app notification experience.
- **`rettxmutation`** remains unchanged for the MVP unless validation shows
  that its existing variant parsing and normalisation capabilities are
  insufficient. Its correctness in the deployed version is not yet
  established (see Assumptions).
- **`rettxweb`** owns retirement of the legacy public search entry point once
  the replacement has passed its launch checks.

The `wordpress` slice is declared in this draft, but the control plane
fan-out configuration does not yet route to that repository and routing is
unverified. Automated delivery requires that routing, verified Iris app
access, `ready` or `accepted` status and a merged spec PR. This draft does
not authorize a live-site change, production deployment or fan-out.

## User Scenarios & Testing

### User Story 1 - Find a variant from a report (Priority: P1)

A family member enters the notation shown on a report and gets a clear match
from the rettX catalogue, including its transcript, or an honest
ambiguous/not-found result.

**Why this priority**: The primary value is helping families orient themselves
to the notation they already have, without adding interpretation.

**Independent Test**: Search curated synthetic fixtures using supported report
notations, including shorthand such as `R306C`, a transcript-qualified HGVS
expression, an ambiguous notation, a deletion and a complex change. Confirm
that exact matches are shown first, other variants at the same position are
separate and labelled as different variants, ambiguity is explicit, and no
clinical interpretation or case information appears.

**Acceptance Scenarios**:

1. **Given** a notation that uniquely matches a published catalogue entry,
   **When** a user searches for it, **Then** the finder shows that entry
   first with its validated notation and transcript, each verified name of
   the same variant on another transcript, and the catalogue release.
2. **Given** a notation that maps to more than one transcript-specific entry,
   **When** a user searches without choosing a transcript, **Then** the finder
   presents the alternatives and does not silently choose one.
3. **Given** a published deletion or complex change, **When** a user searches
   for its full notation, **Then** the complete notation is preserved and
   displayed without truncation or inferred effect.
4. **Given** no matching published entry, **When** a user searches, **Then**
   the finder says the variant is not in the published rettX catalogue and
   does not imply that it does not exist, is harmless, or is unrelated to Rett
   syndrome, and offers no guessed typo correction.
5. **Given** a complete notation with no exact published match, **When** a
   user searches, **Then** any published variants at the same position are
   shown separately and clearly labelled as different variants.

### User Story 2 - Find variants by position (Priority: P1)

A clinician, researcher or family member enters a partial notation such as
`306`, `R306` or `c.306` and sees the published variants at that position,
grouped by coordinate system and by how the match was established.

**Why this priority**: People often know a position or residue rather than a
complete variant, and must not mistake a related result for their variant.

**Independent Test**: Search synthetic fixtures containing a protein
substitution at residue 306, a coding-DNA change at c.306, an inclusive
protein deletion spanning residues 304–307, an intronic `c.306+1` change, a
3′ UTR `c.*306` change, an upstream frameshift with and without a checked
downstream prediction, and an entry with an unverified coordinate. Confirm
each appears only in its correct, labelled group.

**Acceptance Scenarios**:

1. **Given** a bare `306`, **When** a user searches, **Then** protein matches
   at residue 306 and coding-DNA matches at c.306 appear in separately
   labelled groups, and published `c.306+1` or `c.*306` entries, when they
   exist, appear in a separate related-notation group, never as c.306
   matches.
2. **Given** an explicitly qualified input such as `c.306+1` or `c.*306`,
   **When** a user searches, **Then** it matches its own distinct position
   only.
3. **Given** a verified protein deletion spanning residues 304–307, **When**
   a user searches for `306`, **Then** that deletion appears as a protein
   position match, because the verified range includes 306.
4. **Given** `R306`, **When** a user searches, **Then** only entries whose
   validated reference residue at 306 is arginine are returned as `R306`
   matches; an overlapping range does not by itself establish the reference
   residue.
5. **Given** an entry with a checked predicted protein position, **When** a
   user searches for that residue, **Then** it appears as a protein-position
   match clearly labelled as predicted; an unchecked prediction does not
   produce a match.
6. **Given** an upstream stop or frameshift, **When** a user searches a
   downstream position, **Then** it appears in a separate, labelled
   predicted-downstream group when, and only when, a checked,
   transcript-specific prediction supports that residue being changed or
   absent.
7. **Given** a published entry with a coordinate or consequence that could
   not be verified, **When** a user searches by its validated name or other
   verified positions, **Then** it is found; it is not returned for the
   unverified position. The finder shows the same generic note that position
   search may be incomplete for every search, regardless of results.

### User Story 3 - Search without exposing personal or case data (Priority: P1)

A visitor can use the finder without creating an account or submitting a
patient record. Results exclude personal and case details, while recognising
that a published variant's presence in rettX, and therefore that it meets the
five-person threshold, is itself a disclosure that requires privacy review.

**Why this priority**: Privacy is a launch condition, not an enhancement.

**Independent Test**: Inspect the catalogue, index, response contract,
browser state, URLs, telemetry and logs using synthetic search terms. Confirm
that no patient identifiers, exact counts, case dates, locations or
demographics are exposed, and that search terms are not retained.

**Acceptance Scenarios**:

1. **Given** a public result, **When** the response and page are inspected,
   **Then** they contain no patient-level data, exact counts, prevalence,
   case dates, countries, ages or other case details.
2. **Given** a search term, **When** the user submits it, **Then** it is not
   placed in the page URL, browser storage, analytics, application logs or
   error reports, and it triggers no live call to VariantValidator, ClinVar
   or another external service.
3. **Given** a non-MECP2 query, **When** the user searches, **Then** the
   finder states its MECP2-only scope and returns no other-gene results or
   fuzzy substitute.

### User Story 4 - Move from the legacy search to the new finder (Priority: P2)

A visitor using the former `app.rettx.eu/search` address reaches the new
finder without carrying the old search text into the new URL.

**Independent Test**: Exercise the production redirect with query strings and
fragments. Verify that none are forwarded and that the legacy search surface
does not remain available after cutover.

**Acceptance Scenarios**:

1. **Given** the new finder has passed launch checks, **When** a visitor opens
   the legacy search address, **Then** they reach `rettx.eu/variants/` with
   no old search term, query parameter or fragment.
2. **Given** the replacement is unavailable or has not passed launch checks,
   **When** a cutover is proposed, **Then** the legacy route is not retired.
3. **Given** the legacy public search is still live, **When** catalogue
   safeguards apply, **Then** it applies the same eligibility, removal,
   withholding and pause safeguards as the new finder.

### User Story 5 - Keep the catalogue safe between releases (Priority: P1)

The owner approves every release, and the public catalogue stays within its
eligibility rules even between releases.

**Independent Test**: Using synthetic registry fixtures, add eligible people,
reduce a variant below five, add duplicate records and transcript spellings
for the same person, withhold a variant, and simulate a removal that cannot
be confirmed. Verify the draft, removal, withholding, pause and notification
behaviour.

**Acceptance Scenarios**:

1. **Given** the monthly preparation, **When** a draft release is created,
   **Then** additions are not published until the owner approves the release
   in rettX admin.
2. **Given** a published variant whose eligible distinct people fall below
   five, **When** the change is detected by a relevant registry change or by
   periodic reconciliation, **Then** the variant is removed from public
   search without waiting for a release, and the owner is notified.
3. **Given** a manually withheld variant, **When** later releases are
   prepared, **Then** it stays withheld until the owner approves its return.
4. **Given** a required removal that cannot be confirmed, **When** the
   failure is detected, **Then** the affected public search is paused, the
   owner is notified, and internal search continues.
5. **Given** any notification email, **When** it is inspected, **Then** it
   contains no variant or patient details.

### User Story 6 - Understand a result in plain language (Priority: P2)

A visitor sees a short, plain-language explanation of the kind of change and,
where supported, a simple visual of where it sits in MECP2.

**Why this priority**: Notation alone is hard to read; orientation helps
without becoming clinical advice.

**Independent Test**: For each displayed explanation or visual, confirm its
reusable pattern was expert-reviewed, its variant-specific facts match the
validated record, predictions are labelled, and entries with insufficient
data show no invented diagram.

**Acceptance Scenarios**:

1. **Given** a result with sufficient verified data, **When** it is shown,
   **Then** a reviewed explanation pattern and simple visual accompany it,
   using only that entry's checked facts.
2. **Given** a predicted protein consequence, **When** it is shown, **Then**
   it is labelled as predicted and not presented as observed or as an
   established clinical outcome.
3. **Given** insufficient data for a visual, **When** the result is shown,
   **Then** no diagram is drawn.

## Requirements

### Functional Requirements

- **FR-001**: The public finder MUST accept and return only MECP2 variant
  entries. This boundary MUST be enforced by the catalogue publication and
  search-response path, not only by the page.
- **FR-002**: Every catalogue entry MUST be a MECP2 variant confirmed in
  rettX, validated by rettX curation, and confirmed in at least five distinct
  eligible people. Multiple records and transcript-specific spellings for the
  same person MUST be counted once. Variants not meeting this rule MUST NOT
  be included, even if they appear in public sources. Eligibility, consent
  and withdrawal criteria MUST be those covered by the existing privacy/legal
  approval, confirmed before launch; this spec does not define them.
- **FR-003**: Each published entry MUST be variant-level only. The catalogue
  MUST NOT expose personal identifiers, exact or banded case counts,
  prevalence, dates of diagnosis or registration, country, age, sex,
  phenotype or the documents behind confirmation. Public material MUST
  acknowledge that inclusion implies the five-person threshold is met and
  MUST disclose nothing further about the people concerned. Publication MUST
  be assessed for indirect identification, including linkage to other
  available information.
- **FR-004**: Publication MUST be a curated, versioned release, not a live
  mirror of registry records. A draft release MUST be prepared automatically
  each month, and every release MUST be approved by the accountable owner in
  rettX admin before publication; additions MUST NOT be published
  automatically. Publication MUST follow the documented privacy review of
  consent, lawful basis, re-identification risk and safeguards. Release
  timing MUST NOT reveal when an individual case was added. Curation MUST be
  able to withhold a variant whose publication could identify a person, and
  removal requests and participant withdrawals MUST be handled as the
  confirmed approval requires (FR-021 to FR-025).
- **FR-005**: Each result MUST show only the validated variant notation and
  transcript information needed to identify the entry, alongside permitted
  provenance, verified positions, labelled predictions and reviewed
  explanations. Missing or uncertain information MUST be omitted or
  explicitly labelled; it MUST NOT be guessed.
- **FR-006**: The finder MUST support intuitive complete and partial
  notation present in the published catalogue, including common shorthand
  such as `R306C`, transcript-qualified HGVS notations, protein positions
  such as `R306`, coding-DNA positions such as `c.306` and a bare number such
  as `306`. A mapping MUST be returned only when supported by the catalogue
  or an approved deterministic mapping; there are no guessed typo
  suggestions.
- **FR-007**: Ambiguous input MUST be identified as ambiguous, with the
  relevant transcript or coordinate choices presented where available. The
  finder MUST NOT silently select a transcript or suggest a different MECP2
  variant as a fuzzy match.
- **FR-008**: Full deletion and complex-variant notation MUST be preserved
  exactly as validated. The initial release MUST NOT add unreviewed
  functional interpretations, or any pathogenicity, prognosis, treatment,
  phenotype or individual medical impact claims.
- **FR-009**: A no-match result MUST say only that the variant is not in the
  published rettX catalogue. It MUST NOT imply that the variant does not
  exist, is clinically insignificant, or is unrelated to Rett syndrome.
- **FR-010**: The initial release MUST NOT match catalogue entries to
  ClinVar, link to ClinVar, or import, restate or summarise ClinVar
  classifications or submissions. ClinVar linking is potential future work
  requiring a separate, reviewed change.
- **FR-011**: Visitor searches MUST NOT trigger live calls to
  VariantValidator, ClinVar or any other external service. No visitor search
  term, individual rettX variant, patient or case data may be sent to an
  external service for matching.
- **FR-012**: The finder MUST NOT provide patient-specific information,
  clinical interpretation, prognosis, phenotype or treatment guidance.
- **FR-013**: Search terms MUST NOT be written to URLs, browser storage,
  analytics, application logs or error reports. Search MUST NOT require an
  account or a patient-record submission.
- **FR-014**: The catalogue release identifier and publication date MUST be
  available to visitors.
- **FR-015**: Public lookup MUST use a dedicated Azure AI Search index
  populated only from the published catalogue release and subsequent
  automatic removals. The index MUST contain only published MECP2 entries. A
  refresh MUST reconcile removals and changed entries, reject records whose
  gene identity cannot be verified, and avoid exposing a partially validated
  refresh. The existing internal search use MUST NOT be narrowed or disrupted
  as a side effect.
- **FR-016**: Public search MUST use an explicit response allowlist. Internal
  metadata, case-level values, admin data-gap flags and unapproved fields
  MUST never be returned.
- **FR-017**: The legacy public search MUST remain available until the new
  finder, privacy controls, accessibility and redirect have passed their
  launch checks. The redirect MUST NOT forward search terms, query
  parameters or fragments.
- **FR-018**: The canonical public page MUST be in English, hosted at
  `rettx.eu/variants/`, and use RettX brand and accessibility conventions.
- **FR-019**: Before this spec is marked `ready`, the website work MUST have
  a gap review in `rett-europe/wordpress`, an actionable fan-out slice, and
  verified Iris app access and routing to that repository.
- **FR-020**: Search and catalogue failures, including a safeguard pause,
  MUST be distinguishable from a successful no-match result. A failed or
  incomplete refresh MUST NOT be reported as a successful publication.

#### Catalogue safeguards

- **FR-021**: When a published variant no longer meets the eligibility rule,
  it MUST be removed from public search automatically as soon as this is
  detected, without waiting for a release, and the owner MUST be notified.
  Detection MUST react to relevant registry changes and MUST also run as a
  periodic reconciliation.
- **FR-022**: A manual privacy withholding MUST persist across releases until
  the owner approves the variant's return.
- **FR-023**: If a required removal cannot be confirmed, the affected public
  search MUST be paused and the owner notified. The pause MUST NOT disclose
  its cause to visitors and MUST NOT disrupt internal search.
- **FR-024**: Owner notifications MUST be sent by email and shown in rettX
  admin. Emails MUST NOT contain variant or patient details; details are
  shown only inside the authenticated admin view.
- **FR-025**: Before the new finder replaces it, the existing public search
  MUST apply the same eligibility, release, removal, withholding and pause
  safeguards. This spec does not assume that they already exist.

#### Position search and result groups

- **FR-026**: For a complete variant query, exact matches MUST be shown
  first. If none exists, other published variants at the same position MUST
  be shown when any exist, in a separate group clearly labelled as different
  variants.
  Full-variant exact matches MUST never be conflated with related or
  predicted results.
- **FR-027**: A bare number MUST be matched separately against protein
  positions and coding-DNA positions, each in a clearly labelled group.
  Published variants with notations such as `c.306+1` and `c.*306` MUST be
  returned for a bare `306` when they exist, only in a separate
  related-notation group and never as c.306 coordinate matches.
  Explicitly qualified input MUST match only its own distinct position.
- **FR-028**: Coordinate systems, transcript identity and each correlated
  start/end pair MUST be kept separate. A verified inclusive range MUST match
  any position within it. Protein positions MUST NOT be inferred by dividing
  coding-DNA positions by three or by similar arithmetic.
- **FR-029**: A residue-qualified query such as `R306` MUST match only where
  the reference amino acid at that position is validated. An overlapping
  range MUST NOT be assumed to establish the reference residue.
- **FR-030**: `*` MUST be treated as genetic notation with its distinct
  protein and coding-DNA meanings, not as a wildcard. The initial release has
  no wildcard search.
- **FR-031**: Results MUST show the verified transcript-specific names,
  including each verified name of the same variant on another transcript
  where supported, and MUST disclose any unresolved ambiguity.
- **FR-032**: Where a checked predicted protein-position annotation exists,
  it MUST be shown and used for protein-position matching, with a clear
  predicted label. It MUST NOT be presented as observed or as an established
  clinical outcome. Unchecked predictions MUST NOT be shown or matched.
- **FR-033**: For an upstream stop or frameshift, a position search MUST
  return it in a separate predicted-downstream group when, and only when, a
  checked, transcript-specific prediction supports the queried residue being
  changed or absent in the predicted protein. The start of an upstream
  frameshift alone MUST NOT be used to assert that a downstream residue
  changed, and no unsupported deletion or clinical consequence may be
  inferred.
- **FR-034**: If an eligible variant has a validated name but a coordinate or
  consequence cannot be verified, it MUST remain searchable by its validated
  name and other verified positions, MUST NOT be returned for unsupported
  position matches, and MUST be flagged for admin review. The page MUST show
  a generic, non-case-specific note that position search may be incomplete.
  The note MUST be identical for every query, result and catalogue release,
  and its presence, wording or placement MUST NOT depend on whether any
  entry has a data gap.

#### Explanations and visuals

- **FR-035**: Where an expert-reviewed pattern applies and the variant's
  checked data supports it, results in the first release MUST include a
  plain-language explanation and a simple visual. Reusable explanation and
  visual patterns MUST be expert-reviewed, and each
  variant's displayed facts MUST be checked against its validated record.
  Predictions MUST be labelled. A diagram MUST NOT be drawn when data is
  insufficient. Individually written articles per variant are not required.

#### Catalogue state and storage

- **FR-036**: Eligibility MUST be recalculated, not tracked. Each run MUST
  read the patient records, apply the eligibility rule and count distinct
  people per variant transiently. A run MUST happen when the monthly draft
  is prepared, after relevant patient-data changes, and periodically as a
  reconciliation. Changes that arrive while a run is pending or in progress
  MAY be combined into the next run rather than each starting a separate
  full read. Per-variant counts, patient identifiers, pseudonymous person
  references and snapshots of per-person data MUST NOT be persisted outside
  the patient records.
- **FR-037**: Only state that cannot be recomputed MUST be persisted: the
  owner's release decisions per variant (approved, withheld or awaiting
  review, with who decided and when) and admin data-gap review outcomes.
  Alongside them, each variant MUST keep its variant-level facts and a
  re-check cache (normalised names, positions and predictions per
  transcript, the normalisation tool version, and the time and result of
  the last check), so that an unavailable external normalisation service
  does not block a release or a removal. The only eligibility value kept
  MUST be whether the variant met the threshold at the last coherent run
  (FR-041), and that run's data cut-off; never a count.
- **FR-038**: Removals MUST NOT depend on external normalisation. A run that
  fails, completes only partially or is not coherent (FR-041) MUST NOT add
  entries to, mark a variant as eligible in, or otherwise widen the
  published catalogue; if it leaves a required removal unconfirmed, FR-023
  applies. A manual withholding MUST NOT be overwritten by a rebuild of
  variant facts.
- **FR-039**: The public search index MUST hold only approved, currently
  eligible entries and MUST be fully replaced at each release, including
  deletions, with no counts or prevalence. Automatic removals between
  releases MUST also be applied to it.
- **FR-040**: "Normalised" MUST mean checked by VariantValidator through
  rettxmutation; "validated" or "confirmed" MUST mean an admin decision.
- **FR-041**: Every eligibility run MUST record a data cut-off, the point in
  the patient data its result describes, and MUST be able to show that no
  relevant patient change, including a deletion, occurred between that
  cut-off and the end of its read. A run that cannot show this is not
  coherent: it MAY apply the removals it found, because removal is the safe
  direction, but it MUST NOT record any variant as eligible or contribute to
  a draft or publication, and another run MUST follow.
- **FR-042**: Catalogue state changes MUST be serialised. At most one
  eligibility run MAY commit at a time, and a run that has lost that
  exclusivity, for example because it stalled, MUST NOT commit. Every commit,
  owner decision and publication MUST be conditional on the catalogue state
  it was based on; a result based on state that has since changed MUST be
  rejected and redone, never merged over newer state. Immediately before the
  public index is replaced, the publication MUST re-apply every removal and
  withholding recorded since its draft was prepared, and the replacement
  MUST NOT proceed if another was recorded after that re-application. An
  owner's approval covers only the draft it was given for; it MUST NOT
  publish entries a later coherent run found ineligible.
- **FR-043**: An entry MUST stay public only while its eligibility was
  confirmed by a coherent run within a maximum age, to be set with the
  privacy/legal review. If no coherent run commits within that age, FR-023
  applies to the affected public search.

### Out of Scope for the Initial Release

- Individually written articles for each variant; reusable, expert-reviewed
  explanation and visual patterns are in scope (FR-035).
- Variants not confirmed in rettX, or below the five-person threshold.
- ClinVar matching, links, classifications, submission summaries or any
  other imported external evidence. These are potential future work
  requiring a separate, reviewed change.
- Pathogenicity classifications, phenotype, prognosis, treatment guidance,
  individual clinical impact claims, and predictions presented as observed
  effects.
- Wildcard search and guessed typo suggestions.
- Research, evidence and clinical-trial aggregation.
- Any case-level or registry-derived data beyond a variant's inclusion,
  including counts, even in aggregate.
- Languages other than English.
- Changes to internal search consumers unless separately justified and
  specified.

### Edge Cases

- The input is another gene, has no usable variant notation, or is malformed.
- The same shorthand or position maps to multiple transcripts, coordinate
  systems or catalogue entries.
- A bare number matches protein and coding-DNA positions, or only related
  notations such as an intronic or 3′ UTR offset.
- A query contains `*`.
- A residue-qualified query overlaps a verified range whose reference residue
  at that position is not validated.
- An upstream frameshift or stop has no checked downstream prediction.
- A transcript version has changed since the variant was validated.
- A variant's name is validated but a coordinate or consequence is not.
- The same person appears in several records or under transcript-specific
  spellings.
- A published variant falls below five eligible people, a participant
  withdraws, or a required removal cannot be confirmed.
- A refresh fails, has unclassified gene identity, or would leave stale
  entries visible.
- An eligibility run fails part-way, or the external normalisation service
  is unavailable when a release or a removal is due.
- Patient data changes while an eligibility run is reading it; two runs, or
  a run and a publication, overlap; a run stalls and resumes after losing
  exclusivity.
- A removal or withholding is recorded while a new public index is being
  built, or after the owner approved the draft it was built from.
- No coherent run completes within the eligibility freshness limit.
- The same person has separate patient records that are not yet marked as
  duplicates.
- The old search address includes `q`, `limit`, other query parameters or a
  fragment.
- A visitor expects a language other than English.

### Key Entities

- **Catalogue entry**: A rettX-confirmed MECP2 variant meeting the
  five-person rule, with its validated transcript-specific notation,
  verified positions and checked labelled predictions per coordinate system
  and transcript (coding-DNA positions including region and intronic
  offset), and a reviewed explanation and visual where supported. It carries no
  case information.
- **Catalogue release**: A monthly-prepared, owner-approved, versioned
  publication of the eligible entries, excluding withheld variants.
- **Withholding**: An owner decision to keep a variant out of public search
  until its return is approved.
- **Variant catalogue record**: The private, admin-only state for one
  variant: release decision, data-gap review outcome, variant-level facts,
  re-check cache, and whether it met the threshold at the last coherent
  run, with that run's data cut-off. It holds no counts or person references.
- **Data-gap flag**: An admin-only marker that a coordinate or consequence
  could not be verified.
- **Search result**: A match, ambiguity, no-match, unsupported-scope or
  unavailable response, organised into clearly separated groups, with no
  case-level or unapproved fields.

## Success Criteria

- **SC-001**: Before launch, an audit confirms that 100% of public index
  entries are MECP2, belong to the approved catalogue release, correspond
  to a rettX-confirmed variant and meet the five-person rule after
  deduplication; zero entries have unknown or conflicting gene identity.
- **SC-002**: Automated and manual privacy checks find zero patient
  identifiers, exact counts, case dates, locations, demographics or
  prevalence in the catalogue, index, public responses, page and
  notification emails.
- **SC-003**: Synthetic search terms are absent from page URLs, browser
  storage, analytics, application logs and error reports across successful,
  ambiguous, no-match and failed searches, and trigger no external
  VariantValidator, ClinVar or other matching calls.
- **SC-004**: Curated tests cover shorthand, transcript-qualified notation,
  ambiguous transcript mappings, bare and residue-qualified positions,
  inclusive ranges, `*` notation, intronic and UTR offsets,
  predicted-downstream results with and without a checked prediction,
  unverified coordinates, a deletion, a complex variant, non-MECP2 input,
  malformed input, no match and service failure.
- **SC-005**: Safeguard tests show additions await owner approval, a variant
  below threshold is removed and the owner notified, withholdings persist,
  and an unconfirmed removal pauses public search while internal search
  continues. Storage tests show no counts or person references persist
  outside patient records, a failed or partial run leaves the published
  catalogue unchanged, and removals succeed while external normalisation is
  unavailable. Concurrency tests show a run whose input changed during its
  read adds nothing, an older or stalled run cannot overwrite newer state, a
  removal or withholding recorded during publication is not lost, and an
  expired freshness limit pauses public search.
- **SC-006**: The legacy address reaches the new canonical page without
  forwarding search terms, query parameters or fragments, and the legacy
  search is not retired before all launch checks pass.
- **SC-007**: The new page meets WCAG 2.2 AA and the RettX brand
  requirements, in English.
- **SC-008**: Every displayed explanation and visual uses an expert-reviewed
  pattern and checked variant facts, and every prediction is labelled.

## Assumptions and Decisions Required Before `ready`

This spec stays `draft`. Each item below must be confirmed before the spec is
marked `ready` or the finder launches.

- Privacy/legal approval for public variant-level disclosure, including
  safeguards for potentially identifying variants, was confirmed by the user
  on 2026-11-23. Confirm that it covers the five-person rule, the
  eligibility, consent and withdrawal criteria, and the automatic removal,
  withholding and pause safeguards. Do not invent criteria.
- Confirm the accountable owner who approves each monthly release in rettX
  admin.
- Counting distinct people per variant removes repeats within one patient
  record. It does not merge separate records for the same person; those
  depend on existing duplicate handling. Confirm that handling is adequate
  for the five-person rule before launch.
- The reconciliation interval, the eligibility freshness limit and removal
  latency are design targets to set with the privacy/legal review, not
  verified guarantees. Confirm the patient data offers a dependable change
  signal, covering deletions, for the coherence check in FR-041; how quickly
  a required removal reaches public search; and that a failed, incoherent
  or lapsed run reliably triggers the pause.
- Complete expert review of the reusable explanation and visual patterns and
  of how predictions are labelled.
- Verify how many variants are eligible under the five-person rule, and that
  their names and positions are verified, before launch.
- The rettxmutation version inspected during research differs from the
  API's dependency pin. Which version is deployed, and its behaviour, are
  unverified, including deletion parsing; the inspected version may lose
  offset and coordinate context. Parser correctness, position extraction, start/end
  correlation, and safe range and prediction behaviour are validation work,
  not established facts.
- The existing internal search may serve consumers beyond this public
  surface; its current data and behavior are preserved until those consumers
  are confirmed.
- Confirm the site's page-publication process against its deployment
  reality; new pages stay unpublished until approved.
- Confirm the Azure AI Search resource and publication lifecycle for the
  dedicated public index, while preserving internal consumers of the existing
  search service.
- Confirm API and external consumers before changing or retiring any existing
  search contract.
- Before `ready`, complete control-plane routing for `wordpress`, verify the
  reported Iris app access and route, and confirm its scoped frontmatter
  entry. Assess whether the index also requires a `rettxinfra` slice for new
  or changed infrastructure.
