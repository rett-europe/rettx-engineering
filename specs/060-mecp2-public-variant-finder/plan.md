# Implementation Plan: A MECP2-only variant finder on rettx.eu

**Date**: 2026-11-22
**Spec**: [spec.md](spec.md)

## Summary

Publish a RettX-branded, MECP2-only lookup on `rettx.eu` using a curated,
versioned catalogue of MECP2 variants confirmed in rettX. Only rettX variants
are searchable. The public result provides validated notation and
transcripts, plus a ClinVar link where the match is verified, not an
unreviewed explanation of clinical meaning. During catalogue preparation,
rettxapi matches against bulk public ClinVar data locally; searches do not
call ClinVar. Public lookup uses a dedicated, reconciled Azure AI Search
index populated only from the published release; existing internal consumers
must remain unaffected.

The public website is maintained in `rett-europe/wordpress`, with production
deployment triggered from WordPress.com. Privacy/legal approval for
variant-level disclosure has been confirmed by the user; release ownership,
the implementation of withholding/withdrawal safeguards, ClinVar verification
and public-index lifecycle remain to be resolved. The owner reports Iris has
been granted WordPress access; routing remains to be verified. This draft does
not authorize a live-site change, production deployment or index operation.

## Technical Context

**Language/Version**: Determined by each implementing repository
**Primary Dependencies**: Existing RettX public-site and search capabilities
and bulk public ClinVar data
**Storage**: A versioned public catalogue and a separate Azure AI Search
index for public lookup
**Testing**: Catalogue validation, public contract tests, privacy checks,
refresh/reconciliation tests, UI accessibility and redirect verification
**Target Platform**: WordPress.com-hosted `rettx.eu` and its public search
service
**Project Type**: Cross-repository public information service
**Performance Goals**: Search results are responsive under normal site use;
the precise service target is to be established by the implementing repos
**Constraints**: Only rettX-confirmed MECP2 variants; inclusion requires
privacy review; no PII, counts or case details; no unreviewed clinical
explanation; no search-term retention
**Scale/Scope**: Public lookup of a curated release of rettX MECP2 variants;
not a patient registry view

## Constitution Check

- **I. Patients and caregivers first**: The finder uses plain, bounded
  language and does not ask a family to submit a diagnosis or patient record.
- **II. Privacy by design**: A variant's inclusion itself may create
  re-identification risk and requires a documented privacy review. Search
  terms, patient information, counts, dates, locations and other case details
  are excluded. The user confirmed privacy/legal approval on 2026-11-23;
  release safeguards must implement the approved consent scope and withholding
  rule before publication.
- **III. Transparency**: Each result shows the catalogue release and, where
  verified, its ClinVar record; this public spec records the cross-repository
  outcomes.
- **IV. Clinical accuracy and accountability**: The initial release does not
  interpret a variant. Displayed nomenclature is validated by rettX curation;
  future clinical content requires review.
- **V. Accessibility and inclusion**: The public page follows WCAG 2.2 AA,
  plain-language and established-site localization requirements.
- **VI. Security baseline**: The public response is explicitly allowlisted;
  search content is not retained in logs or analytics.
- **VII. Open by default**: Catalogue and ClinVar-linking decisions are
  recorded without publishing private implementation details.
- **VIII. Sustainability**: Release ownership, ClinVar re-verification,
  reconciliation and failure handling are launch requirements.

**Gate**: No non-negotiable principle is weakened. The spec remains draft
until the approved privacy safeguards are operationalized and website routing
access is verified.

## Architecture and Ownership

| Area | Intended responsibility | Current status |
|---|---|---|
| Public catalogue | Curated, versioned release of rettX-confirmed MECP2 variants, variant-level only | Privacy/legal approval confirmed; release owner and per-release safeguards remain to be operationalized |
| ClinVar links | rettxapi matches locally against bulk public ClinVar data during catalogue preparation; verified identifiers are re-checked each release | Bulk coverage and uncertain-match review need validation |
| Variant normalisation | Reuse existing rettxmutation capabilities | No library changes planned unless validation identifies a gap |
| Public search | Dedicated Azure AI Search index over only the published release; return allowlisted notation, transcript and ClinVar link | API/index contract is provisional |
| Existing internal search | Continue serving its confirmed internal consumers | Do not alter during public cutover |
| Public page | `rett-europe/wordpress`: search experience on `rettx.eu`, RettX look and feel | WordPress.com deployment confirmed; gap analysis done (new work, est. 3–5 days); Iris access reported granted, fan-out changes drafted and routing unverified |
| Legacy entry point | Query-free migration to the canonical public page after launch gates | Cutover not authorized |

The canonical public page is proposed at `rettx.eu/variants/`; its route and
publication must be confirmed before launch. Website code follows the existing
WordPress.com deployment process; page creation and publication are subject to
the website's separate approval rules. The cross-repository API contract belongs
in this spec's
[`contracts/public-variant-search.md`](contracts/public-variant-search.md).
The implementation repositories own their stack-level choices. The public
index is fed only from the approved release, never directly from live
registry records. See
[ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

## Proposed Sequence

1. **Operationalize the approved privacy basis**: Apply the approved consent
   scope, withholding and withdrawal rules to catalogue preparation; confirm
   release owner and cadence. Confirm the site language and publication
   process in `rett-europe/wordpress` (gap analysis complete).
2. **Confirm the public contract and isolation**: Finalize the contract in
   this spec. Verify the current Azure Search index-generation trigger and
   data flow, and inventory consumers before changes. Confirm the resource and
   publication lifecycle for the dedicated public index.
3. **Prepare routing and review**: Control-plane routing and the scoped
   `wordpress` fan-out slice are drafted. Verify the granted Iris app access
   and test the route before readiness. Assess any
   `rettxinfra` slice. Complete repo reviews and other readiness decisions
   before the spec is marked ready and merged.
4. **Build and verify the catalogue lifecycle**: Validate gene identity,
   release approval, additions, updates and removals. Match locally against
   bulk ClinVar data and verify links before indexing. A failed publication
   must not expose a partial or mixed catalogue.
5. **Build the public experience**: Implement exact notation lookup,
   transcript ambiguity handling, not-found and unsupported-scope states,
   ClinVar links, responsive behavior and accessibility. Do not add
   unreviewed explanatory material.
6. **Validate privacy and cut over**: Verify the data boundary, response
   allowlist, query privacy, error behavior, refresh recovery, canonical URL
   and query-free redirect. Keep the existing internal service intact. Publish
   and deploy only through the site's approval process.

## Required Test Evidence

- A catalogue and index audit proves all public entries are MECP2, in the
  approved release and free of case-level or count fields.
- A ClinVar audit proves every displayed link is a verified, current match
  and that unmatched entries show no link. Build and search checks confirm
  individual rettX variants and visitor queries are not sent externally for
  matching.
- Contract tests cover unique, ambiguous, unsupported, malformed, not-found
  and unavailable outcomes.
- Refresh tests prove changed and removed entries reconcile, and failed
  refreshes do not publish partial state.
- Privacy tests verify synthetic query terms do not reach URLs, browser
  storage, analytics, logs or error reports.
- UI checks cover transcript-qualified notation, shorthand, deletions,
  complex variants, keyboard access, screen readers and mobile layouts.
- Redirect tests confirm the old query and fragment are discarded.

## Open Decisions

- What exact withholding and withdrawal procedures implement the approved
  privacy review in each catalogue release?
- Who approves each catalogue release, and at what cadence?
- Does the bulk ClinVar data cover the needed variants, how is a match
  verified, and who reviews deletions, complex variants and equivalent
  notations?
- Has Iris access to `wordpress` and end-to-end routing been verified?
- How is the existing Azure Search index built and triggered, which consumers
  depend on it, and which resource and refresh/cutover lifecycle will serve the
  dedicated public index?
- Which notation variants and transcript mapping rules can be supported from
  the validated catalogue without inference?
- What languages are supported for the new page, and what approvals are
  needed to publish it?
- Which public API consumers, if any, depend on the legacy search behavior?
