# Research: MECP2 public variant finder

**Status**: Draft inputs for [spec.md](spec.md)

## Findings that shape the spec

- The finder is rettX-powered: only MECP2 variants confirmed in rettX are
  searchable. Inclusion discloses that rettX holds at least one confirmed
  case; counts, dates, locations and other case details must never be
  disclosed. The user confirmed on 2026-11-23 that privacy/legal review
  approved public variant-level disclosure, including safeguards for
  potentially identifying variants. Release work must implement the approved
  consent scope, withholding and withdrawal rules.
- Few public MECP2-specific lookups exist; RettBASE, previously a reference
  point, is offline.
- ClinVar assigns variation identifiers with public record pages. Shorthand
  such as `R306C` alone is not enough to establish a match. The agreed
  approach is to match locally against bulk public ClinVar data during
  catalogue preparation, not send individual rettX variants or visitor
  searches for matching. Verify normalised identity and review uncertain
  cases; unmatched variants remain searchable without a link. Bulk-data
  coverage still needs validation. ClinVar's presence does not by itself
  establish pathogenicity.
- The MVP is expected to reuse the existing rettxmutation normalisation
  capabilities; change that library only if validation reveals a gap.
- A useful initial release can be limited to exact variant notation,
  transcript identification and source provenance. Expert-reviewed
  explanations, evidence summaries and trials are explicitly deferred.
- Families, clinicians and researchers need different levels of detail, but
  all audiences can share the same validated result without exposing
  patient data.
- The site owner confirmed that `rettx.eu` is maintained in
  `rett-europe/wordpress` and production deployment is triggered from
  WordPress.com. The repository documentation describes a manually triggered
  WordPress.com deployment after merge.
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
  mapping and local delivery accounting are drafted; the route label has been
  created. The owner reports Iris app access has been granted; automated issue
  creation remains unverified.

## Unresolved research

- Operationalize the approved consent scope, withholding and withdrawal
  rules; confirm the accountable release owner and cadence.
- Validate bulk ClinVar coverage and define verification and re-checking,
  including review of deletions, complex variants and equivalent notations.
- Confirm the canonical route, supported languages and page-publication
  process with the website repository.
- Verify Iris app access and end-to-end fan-out to `wordpress`.
- Decide direct cross-origin API access versus a same-origin website relay,
  and fix request limits, result limits, error shapes and cache rules in the
  shared contract, with acceptance examples for shorthand, transcript
  ambiguity, deletions and complex notation.
- Verify the current Azure Search index generation and trigger, confirm the
  resource and refresh/cutover lifecycle for the dedicated public index, and
  inventory consumers of existing search behavior before changing it.
- Validate the supported shorthand, HGVS forms, transcript resolution and
  complex-variant coverage against the validated catalogue.

The read-only repo gap reports informed these outcomes. Private implementation
inventories, code locations and operational details are intentionally not
reproduced in this public control-plane document.
