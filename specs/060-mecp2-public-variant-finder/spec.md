<!--
  Draft only. This spec does not fan out while status is `draft`.
  The rettx.eu website is maintained in rett-europe/wordpress. Its gap
  analysis is complete and its fan-out slice is configured below. The owner
  reports Iris access has been granted; verify routing before this spec is
  marked ready.

  The RettX control plane is public. This document states cross-repository
  outcomes only; private implementation inventories and operational details
  remain in their originating repositories.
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
      the public catalogue: curated, rettX-confirmed MECP2 variants published
      as variant-level entries only. Match against bulk public ClinVar data
      during catalogue preparation; publish a link only when verified.
      Public search returns only published entries, their validated notation
      and transcripts, and any verified ClinVar link. Never return patient,
      count, case-date, location or other case-level fields. Keep internal
      consumers and their data needs intact.
  - repo: wordpress
    summary: |
      Build the RettX-branded MECP2 finder on the public rettx.eu website.
      Integrate with the shared public search contract, show only validated
      variant-level notation and verified ClinVar links, and meet the agreed
      accessibility, localization and search-input privacy requirements.
      Do not reuse registry-statistics data or publish the page until the
      site's approval process is complete.
  - repo: rettxweb
    summary: |
      Retire the existing caregiver-app public search surface only after the
      replacement is live. Ensure the legacy address redirects without
      forwarding search terms, and remove links that still direct users to the
      retired search.
---

# Feature Specification: A rettX-powered MECP2 variant finder on rettx.eu

**Status**: Draft
**Created**: 2026-11-22
**Input**: User direction to replace the public search at `app.rettx.eu/search`
with a RettX-branded MECP2 variant finder at the proposed `rettx.eu/variants/`
address, backed by an Azure AI Search index, for families, clinicians and
researchers, while excluding all personally identifiable information. The
finder is rettX-powered: only variants confirmed in rettX are searchable, and
each may link to its ClinVar record.

## Context

People may need help matching a MECP2 variant written on a genetic report to
consistent transcript-specific notation. The finder should make that lookup
clear without implying that RettX diagnoses, interprets a person's result or
provides clinical advice.

The initial release is a precise lookup, not an evidence portal. Its
catalogue is **rettX-powered**: every entry is a MECP2 variant confirmed in
rettX and validated by rettX curation. Variants that are not in rettX are not
included, even when public sources describe them.

Publishing a variant reveals that at least one confirmed case of it exists in
rettX. In combination with other information, a rare variant could identify
a person even if no direct identifiers are published. The user confirmed on
2026-11-23 that privacy/legal review approved public variant-level disclosure,
including safeguards for variants that could identify someone. Each release
must follow that review's consent scope, withholding and withdrawal rules.
Publication is a curated, reviewed release rather than a live mirror of
registry records. See [ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

Each published variant may link to its record in ClinVar, the public NCBI
archive of variant interpretations, so that clinicians and researchers can go
straight to external evidence. The link is a pointer, not content: the
initial release does not import or restate ClinVar classifications.
Links are matched during catalogue preparation against bulk public ClinVar
data, before the approved release is indexed. Visitor searches do not trigger
ClinVar matching.

The `rettx.eu` website is maintained in `rett-europe/wordpress`; production
deployment is triggered from WordPress.com. A read-only gap review of that
repository found no existing finder capability; the finder is new website
work and must not reuse the site's registry statistics components. Website
fan-out support is prepared in the control plane. The owner reports Iris app
access has been granted; access and routing must be verified before marking
this spec `ready`.

## Delivery Responsibilities

- **`rett-europe/wordpress`** owns the public finder experience on
  `rettx.eu`, including presentation, accessibility, translations and
  integration with the public search contract. Its site publication and
  deployment follow the website's existing approval process.
- **`rettxapi`** owns the public search contract, catalogue curation and
  release lifecycle, and build-time ClinVar link verification.
- **`rettxmutation`** remains unchanged for the MVP unless validation shows
  that its existing variant-normalisation capabilities are insufficient.
- **`rettxweb`** owns retirement of the legacy public search entry point once
  the replacement is ready.

The `wordpress` slice is included in this draft and in the proposed control
plane fan-out configuration. Automated delivery also requires Iris app access,
`ready` or `accepted` status and a merged spec PR. This draft does not
authorize a live-site change or production deployment.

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
that the result is exact, ambiguity is explicit, and no clinical interpretation
or case information appears.

**Acceptance Scenarios**:

1. **Given** a notation that uniquely matches a published catalogue entry,
   **When** a user searches for it, **Then** the finder shows the validated
   notation and transcript, and the catalogue release.
2. **Given** a notation that maps to more than one transcript-specific entry,
   **When** a user searches without choosing a transcript, **Then** the finder
   presents the alternatives and does not silently choose one.
3. **Given** a published deletion or complex change, **When** a user searches
   for its full notation, **Then** the complete notation is preserved and
   displayed without truncation or inferred effect.
4. **Given** no matching published entry, **When** a user searches, **Then**
   the finder says the variant is not in the published rettX catalogue and
   does not imply that it does not exist, is harmless, or is unrelated to Rett
   syndrome.

### User Story 2 - Check a notation and go to ClinVar (Priority: P1)

A clinician or researcher can identify the exact transcript of a result and,
where one is verified, open the variant's ClinVar record.

**Why this priority**: Precise identifiers and a trustworthy external link
make the lookup useful to professionals without RettX restating evidence it
has not reviewed.

**Independent Test**: For every published entry, verify that each displayed
notation matches the rettX-validated record. For every entry with a ClinVar
link, verify that the linked ClinVar record describes the same variant.
Verify that entries without a verified match show no link and are still
searchable.

**Acceptance Scenarios**:

1. **Given** a result, **When** a user inspects it, **Then** the gene,
   transcript accession and version, and validated notation are visible.
2. **Given** a result with a verified ClinVar match, **When** a user selects
   the ClinVar link, **Then** it opens that variant's ClinVar record.
3. **Given** a result with no verified ClinVar match, or a match pending
   review, **When** the result is rendered, **Then** no ClinVar link appears
   and the result is otherwise unchanged.
4. **Given** a notation or protein consequence that was not validated,
   **When** a result is rendered, **Then** it is not calculated or presented
   as a fact.

### User Story 3 - Search without exposing personal or case data (Priority: P1)

A visitor can use the finder without creating an account or submitting a
patient record. Results exclude personal and case details, while recognising
that a published variant's presence in rettX is itself a disclosure that
requires privacy review.

**Why this priority**: Privacy is a launch condition, not an enhancement.

**Independent Test**: Inspect the catalogue, index, response contract,
browser state, URLs, telemetry and logs using synthetic search terms. Confirm
that no patient identifiers, case counts, case dates, locations or
demographics are exposed, and that search terms are not retained.

**Acceptance Scenarios**:

1. **Given** a public result, **When** the response and page are inspected,
   **Then** they contain no patient-level data, case counts, prevalence,
   case dates, countries, ages or other case details.
2. **Given** a search term, **When** the user submits it, **Then** it is not
   placed in the page URL, browser storage, analytics, application logs or
   error reports.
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
   the legacy search address, **Then** they reach the canonical RettX finder
   address with no old query or fragment.
2. **Given** the replacement is unavailable or has not passed launch checks,
   **When** a cutover is proposed, **Then** the legacy route is not retired.

## Requirements

### Functional Requirements

- **FR-001**: The public finder MUST accept and return only MECP2 variant
  entries. This boundary MUST be enforced by the catalogue publication and
  search-response path, not only by the page.
- **FR-002**: Every catalogue entry MUST be a MECP2 variant confirmed in
  rettX and validated by rettX curation. Variants not confirmed in rettX MUST
  NOT be included, even if they appear in public sources.
- **FR-003**: Each published entry MUST be variant-level only. The catalogue
  MUST NOT expose personal identifiers, case counts, dates of diagnosis or
  registration, country, age, sex, phenotype or the documents behind
  confirmation. Publication MUST be assessed for indirect identification,
  including linkage to other available information.
- **FR-004**: Publication MUST be a curated, versioned release approved by an
  accountable owner, not a live mirror of registry records. Publication MUST
  NOT proceed without a documented privacy review of consent, lawful basis,
  re-identification risk and safeguards. Release timing MUST NOT reveal when
  an individual case was added. Curation MUST be able to withhold a variant
  whose publication could identify a person, and the release process MUST
  define how removal requests and participant withdrawals are handled.
- **FR-005**: Each result MUST show only the validated variant notation and
  transcript information needed to identify the entry, alongside permitted
  provenance and any verified ClinVar link. Missing or uncertain information
  MUST be omitted or explicitly labelled; it MUST NOT be guessed.
- **FR-006**: The finder MUST support the notation forms present in the
  published catalogue, including common shorthand such as `R306C`, and
  transcript-qualified HGVS notations. A mapping MUST be returned only when
  supported by the catalogue or an approved deterministic mapping.
- **FR-007**: Ambiguous input MUST be identified as ambiguous, with the
  relevant transcript choices presented where available. The finder MUST NOT
  silently select a transcript or suggest a different MECP2 variant as a
  fuzzy match.
- **FR-008**: Full deletion and complex-variant notation MUST be preserved
  exactly as validated. The initial release MUST NOT add unreviewed
  functional, pathogenicity, prognosis, treatment or phenotype
  interpretations.
- **FR-009**: A no-match result MUST say only that the variant is not in the
  published rettX catalogue. It MUST NOT imply that the variant does not
  exist, is clinically insignificant, or is unrelated to Rett syndrome.
- **FR-010**: A catalogue entry MAY link to ClinVar only when its ClinVar
  record has been verified as the same variant. Verification MUST compare
  normalised variant identity, including assembly and alleles where available,
  and not rely on shorthand or similar names alone. It MUST record the ClinVar
  variation identifier and when it was checked. An unverified, ambiguous or
  missing match MUST produce no link and MUST NOT exclude the entry from the
  catalogue.
- **FR-011**: During catalogue preparation, ClinVar matching MUST use bulk
  public ClinVar data locally, before the release is indexed. No individual
  rettX variant, visitor search term, patient or case data may be sent to
  ClinVar or another external service for matching. Each release MUST re-check
  existing links; links whose records are merged, replaced or withdrawn MUST
  be updated or removed.
- **FR-012**: The initial release MUST NOT import, restate or summarise
  ClinVar classifications or submissions. The link MUST be labelled as an
  external resource, with NCBI attribution. Visitors MUST be told that opening
  it takes them to an external site.
- **FR-013**: Search terms MUST NOT be written to URLs, browser storage,
  analytics, application logs or error reports. Search MUST NOT require an
  account or a patient-record submission.
- **FR-014**: The catalogue release identifier and publication date MUST be
  available to visitors.
- **FR-015**: Public lookup MUST use a dedicated Azure AI Search index
  populated only from the published catalogue release. The index MUST
  contain only published MECP2 entries. A refresh MUST reconcile removals and
  changed entries, reject records whose gene identity cannot be verified, and
  avoid exposing a partially validated refresh. The existing internal search
  use MUST NOT be narrowed or disrupted as a side effect.
- **FR-016**: Public search MUST use an explicit response allowlist. Internal
  metadata, case-level values and unapproved fields MUST never be returned.
- **FR-017**: The legacy public search MUST remain available until the new
  finder, privacy controls, accessibility and redirect have passed their
  launch checks. The old search term MUST NOT be forwarded during migration.
- **FR-018**: The canonical public page MUST be hosted on `rettx.eu`, use
  RettX brand and accessibility conventions, and support the site's
  established languages. The proposed path is `/variants/`; the final path
  must be confirmed before launch.
- **FR-019**: Before this spec is marked `ready`, the website work MUST have
  a gap review in `rett-europe/wordpress`, an actionable fan-out slice, and
  verified Iris app access and routing to that repository.
- **FR-020**: Search and catalogue failures MUST be distinguishable from a
  successful no-match result. A failed or incomplete refresh MUST NOT be
  reported as a successful publication.

### Out of Scope for the Initial Release

- Expert-reviewed explanations of what a specific variant may do.
- Variants not confirmed in rettX.
- ClinVar classifications, submission summaries or any other imported
  external evidence; only the verified link is in scope.
- Variant diagrams, predicted effects, pathogenicity classifications,
  phenotype or prognosis.
- Research, evidence and clinical-trial aggregation.
- Any case-level or registry-derived data beyond a variant's inclusion,
  including counts, even in aggregate.
- Changes to internal search consumers unless separately justified and
  specified.

### Edge Cases

- The input is another gene, has no usable variant notation, or is malformed.
- The same shorthand maps to multiple transcripts or catalogue entries.
- A transcript version has changed since the variant was validated.
- A deletion or complex change has no ClinVar record, or ClinVar describes it
  with different but equivalent notation.
- A ClinVar record is merged, replaced or withdrawn between releases.
- A variant is confirmed in rettX for only one person and publishing it could
  identify that person; or a participant withdraws.
- A refresh fails, has unclassified gene identity, or would leave stale
  entries visible.
- The old search address includes `q`, `limit`, other query parameters or a
  fragment.
- A visitor uses a language not yet supported by the site.

### Key Entities

- **Catalogue entry**: A rettX-confirmed MECP2 variant with its validated
  transcript-specific notation and, optionally, a verified ClinVar link. It
  carries no case information.
- **Catalogue release**: A versioned, reviewed publication of the approved
  entries.
- **ClinVar link**: A verified ClinVar variation identifier, the date it was
  checked, and the resulting public URL.
- **Search result**: A match, ambiguity, no-match, unsupported-scope or
  unavailable response with no case-level or unapproved fields.

## Success Criteria

- **SC-001**: Before launch, an audit confirms that 100% of public index
  entries are MECP2, belong to the approved catalogue release and correspond
  to a rettX-confirmed variant; zero entries have unknown or conflicting gene
  identity.
- **SC-002**: Automated and manual privacy checks find zero patient
  identifiers, case counts, case dates, locations, demographics or prevalence
  in the catalogue, index, public responses and page.
- **SC-003**: Synthetic search terms are absent from page URLs, browser
  storage, analytics, application logs and error reports across successful,
  ambiguous, no-match and failed searches.
- **SC-004**: Curated tests cover shorthand, transcript-qualified notation,
  ambiguous transcript mappings, a deletion, a complex variant, non-MECP2
  input, malformed input, no match and service failure.
- **SC-005**: Every displayed ClinVar link points to a record verified as the
  same variant at the current release; no unverified link is shown.
  Build and search checks confirm no individual rettX variant or visitor
  query is sent externally for matching.
- **SC-006**: The legacy address reaches the new canonical page without
  forwarding query parameters or fragments, and the legacy search is not
  retired before all launch checks pass.
- **SC-007**: The new page meets WCAG 2.2 AA and the confirmed RettX site
  language and brand requirements.

## Assumptions and Decisions Required Before `ready`

- Privacy/legal approval for public variant-level disclosure, including
  safeguards for potentially identifying variants, was confirmed by the user
  on 2026-11-23. The release process must implement the approved consent,
  withholding and withdrawal rules.
- Define the per-release steps and accountable owner for applying the
  approved withholding, withdrawal and removal rules.
- Confirm who owns curation and approves each release, and the release
  cadence.
- Validate coverage of the bulk public ClinVar data and confirm how equivalent
  notations and complex variants are verified, who reviews uncertain matches,
  and the NCBI attribution wording.
- The existing internal search may serve consumers beyond this public
  surface; its current data and behavior are preserved until those consumers
  are confirmed.
- Confirm the site's supported languages and page-publication process against
  its deployment reality; new pages stay unpublished until approved.
- Confirm the Azure AI Search resource and publication lifecycle for the
  dedicated public index, while preserving internal consumers of the existing
  search service.
- Confirm API and external consumers before changing or retiring any existing
  search contract.
- Before `ready`, complete control-plane routing for `wordpress`, verify the
  required app access and route, and confirm its scoped frontmatter entry.
  Assess whether the index also requires a `rettxinfra` slice for new or
  changed infrastructure.
