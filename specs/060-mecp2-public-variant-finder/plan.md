# Implementation Plan: A MECP2-only variant finder on rettx.eu

**Date**: 2026-11-22
**Spec**: [spec.md](spec.md)

## Summary

Publish a RettX-branded, English, MECP2-only lookup at `rettx.eu/variants/`
using a curated, versioned catalogue of MECP2 variants confirmed in rettX for
at least five distinct eligible people. Only rettX variants are searchable.
The public result provides validated notation and transcripts, verified
positions in clearly separated result groups, labelled predictions and
reviewed plain-language explanations and simple visuals where supported, not
an unreviewed explanation of clinical meaning. ClinVar matching and links are
out of the initial release and remain potential future work; searches call no
external service. A draft release is prepared monthly and published only
after owner approval in rettX admin; variants falling below the threshold are
removed automatically. Public lookup uses a dedicated, reconciled Azure AI
Search index populated only from the published release; existing internal
consumers must remain unaffected.

The public website is maintained in `rett-europe/wordpress`, with production
deployment triggered from WordPress.com. Privacy/legal approval for
variant-level disclosure has been confirmed by the user; whether it covers
the five-person rule and removal safeguards, the accountable release owner,
expert review, eligible catalogue coverage, parser validation and the
public-index lifecycle remain to be resolved. The owner reports Iris has
been granted WordPress access; control-plane routing to that repository is not
part of this change and remains unverified. This draft does
not authorize a live-site change, production deployment, index operation or
fan-out.

## Technical Context

**Language/Version**: Determined by each implementing repository
**Primary Dependencies**: Existing RettX public-site, admin and search
capabilities, and existing rettxmutation parsing and normalisation (deployed
behaviour to be validated)
**Storage**: Eligibility is recalculated in memory from patient records; no
counts or person references are stored. A new private `variant_catalogue`
container in the existing admin database `rettxadmindb` holds per-variant
release decisions, data-gap review outcomes, variant facts and the re-check
cache, plus one control record for the catalogue version and run ownership,
partitioned by canonical variant key and accessible only to the release
job and rettX admin. The separate public Azure AI Search index holds approved
entries only and is fully replaced at each release. The legacy `mutations`
container in `rettxdb` is not reused.
**Testing**: Catalogue eligibility and validation, release and safeguard
tests, public contract tests, position-search tests, privacy checks,
refresh/reconciliation tests, UI accessibility and redirect verification
**Target Platform**: WordPress.com-hosted `rettx.eu`, rettX admin and the
public search service
**Project Type**: Cross-repository public information service
**Performance Goals**: Search results are responsive under normal site use;
the precise service target is to be established by the implementing repos
**Constraints**: Only rettX-confirmed MECP2 variants meeting the five-person
rule; owner-approved releases; no PII, counts or case details; no ClinVar in
the MVP; no live external calls from searches; no unreviewed clinical
explanation; no search-term retention
**Scale/Scope**: Public lookup of a curated release of rettX MECP2 variants;
not a patient registry view, and not a set of individually written variant
articles

## Constitution Check

- **I. Patients and caregivers first**: The finder uses plain, bounded
  language and does not ask a family to submit a diagnosis or patient record.
- **II. Privacy by design**: A variant's inclusion itself may create
  re-identification risk and, under the five-person rule, discloses that the
  threshold is met. Search terms, patient information, counts, dates,
  locations and other case details are excluded. The user confirmed
  privacy/legal approval on 2026-11-23; whether it covers the five-person
  rule, the eligibility, consent and withdrawal criteria and the removal
  safeguards must be confirmed before launch. Automatic removal, persistent
  withholding and the search pause apply to the existing public search too.
- **III. Transparency**: Each result shows the catalogue release and labels
  predictions and data gaps; this public spec records the cross-repository
  outcomes.
- **IV. Clinical accuracy and accountability**: The initial release does not
  interpret a variant. Displayed nomenclature and positions are validated by
  rettX curation; explanation and visual patterns are expert-reviewed, and
  predictions are labelled.
- **V. Accessibility and inclusion**: The English public page follows WCAG
  2.2 AA and plain-language requirements.
- **VI. Security baseline**: The public response is explicitly allowlisted;
  search content is not retained in logs or analytics; notification emails
  carry no variant or patient details.
- **VII. Open by default**: Catalogue and safeguard decisions are recorded
  without publishing private implementation details.
- **VIII. Sustainability**: Release ownership, monthly preparation,
  reconciliation and failure handling are launch requirements.

**Gate**: No non-negotiable principle is weakened. The spec remains draft
until the privacy/legal coverage is confirmed, the safeguards are
operationalized and website routing access is verified.

## Architecture and Ownership

| Area | Intended responsibility | Current status |
|---|---|---|
| Public catalogue | Curated, versioned release of rettX-confirmed MECP2 variants meeting the five-person rule, variant-level only; draft prepared monthly, owner-approved | Privacy/legal coverage of the five-person rule and safeguards to confirm; release owner to confirm |
| Catalogue safeguards | Automatic removal below threshold, persistent withholding, search pause and owner notification by email and in admin; also applied to the existing public search | To be built and verified; not assumed to exist |
| Admin | `rettxadmin`: release approval, withholding, data-gap review and notifications | Proposed fan-out slice |
| Catalogue state | Release job recalculates eligibility from patient records without storing counts or person references, following the catalogue lifecycle below; durable per-variant state and one control record (catalogue version, run ownership) in a new `variant_catalogue` container in `rettxadmindb` | Decided in this draft; not built. `rettxdb` is patient data and nearly at its container limit |
| Legacy `mutations` container | Not reused; retirement is separate cleanup, after the API's remaining connection to it is removed | Not part of this change |
| ClinVar | Out of the initial release; potential future work | Not built |
| Variant normalisation | Reuse existing rettxmutation capabilities | Deployed parser behaviour, deletion parsing and offset handling unverified; no library changes planned unless validation identifies a gap |
| Public search | Dedicated Azure AI Search index over only the published release; return allowlisted notation, transcript, verified positions and labelled predictions in separate result groups | API/index contract is provisional |
| Existing internal search | Continue serving its confirmed internal consumers | Do not alter during public cutover |
| Public page | `rett-europe/wordpress`: English search experience at `rettx.eu/variants/`, RettX look and feel, reviewed explanations and visuals | WordPress.com deployment confirmed; gap analysis done (new work, est. 3–5 days); Iris access reported granted; control-plane routing not in this change and unverified |
| Legacy entry point | Migration to the canonical public page after launch gates, without search terms, query parameters or fragments | Cutover not authorized |

The canonical public page is `rettx.eu/variants/`; its publication must be
approved before launch. Website code follows the existing
WordPress.com deployment process; page creation and publication are subject to
the website's separate approval rules. The cross-repository API contract belongs
in this spec's
[`contracts/public-variant-search.md`](contracts/public-variant-search.md).
The implementation repositories own their stack-level choices. The public
index is fed only from the approved release, never directly from live
registry records. See
[ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).

### Catalogue Lifecycle

Stated identically in ADR 0017 (decision 9) and required by FR-036 to FR-043:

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
7. **Publication**: a complete new index is built from the approved draft;
   every removal and withholding recorded since the draft is re-applied
   just before the switch, and the switch is abandoned and retried if
   another arrives after that. On failure the previous index stays.
8. **Freshness**: if no coherent run commits within the freshness limit set
   with the privacy/legal review, public search pauses.

Run ownership must expire, so a crashed run cannot block reconciliation, and
a run whose ownership has expired must not commit. The patient-data change
signal used for the coherence check, and whether it reveals deletions, must be
validated before launch. The reconciliation interval, freshness limit and
removal latency are targets, not verified guarantees.

## Proposed Sequence

1. **Confirm the privacy basis and operationalize safeguards**: Confirm the
   existing privacy/legal approval covers the five-person rule, the
   eligibility, consent and withdrawal criteria and the removal safeguards.
   Confirm the release owner. Apply the same safeguards to the existing
   public search before replacement. Confirm the publication process in
   `rett-europe/wordpress` (gap analysis complete).
2. **Confirm the public contract and isolation**: Finalize the contract in
   this spec. Verify the current Azure Search index-generation trigger and
   data flow, and inventory consumers before changes. Confirm the resource and
   publication lifecycle for the dedicated public index.
3. **Prepare routing and review**: Add control-plane routing for the scoped
   `wordpress` fan-out slice, which this change does not include. Verify the
   granted Iris app access
   and test the route before readiness. Assess any
   `rettxinfra` slice. Complete repo reviews and other readiness decisions
   before the spec is marked ready and merged.
4. **Validate parsing and positions**: Validate the deployed rettxmutation
   behaviour, including deletions, offsets and coordinate context; position
   extraction; start/end correlation; residue validation; and safe range and
   prediction behaviour. Flag unverifiable coordinates for admin review.
5. **Build and verify the catalogue lifecycle**: Validate gene identity,
   five-person eligibility with deduplication, monthly draft preparation,
   owner approval, automatic removal, withholding, pause and notifications.
   A failed publication must not expose a partial or mixed catalogue. A
   failed, partial or incoherent eligibility run must not widen the
   published catalogue, overlapping runs and publications must follow the
   catalogue lifecycle, and removals must not wait for external
   normalisation.
6. **Build the public experience**: Implement complete and partial notation
   lookup, separated result groups, transcript ambiguity handling, not-found,
   unsupported-scope and paused states, reviewed explanations and visuals,
   responsive behavior and accessibility. Do not add unreviewed explanatory
   material.
7. **Validate privacy and cut over**: Verify the data boundary, response
   allowlist, query privacy, absence of external calls, error behavior,
   refresh recovery, canonical URL and the redirect without search terms,
   query parameters or fragments. Keep the existing internal service intact.
   Publish and deploy only through the site's approval process.

## Required Test Evidence

- A catalogue and index audit proves all public entries are MECP2, in the
  approved release, meet the five-person rule after deduplication and are
  free of case-level or count fields.
- Safeguard tests prove additions await approval, below-threshold variants
  are removed with owner notification, withholdings persist, an unconfirmed
  removal pauses public search while internal search continues, and emails
  carry no variant or patient details.
- Search checks confirm visitor queries trigger no VariantValidator, ClinVar
  or other external calls, and that no ClinVar data or link is returned.
- Contract tests cover unique, ambiguous, unsupported, malformed, not-found,
  paused and unavailable outcomes.
- Position tests cover bare numbers, residue-qualified input, inclusive
  ranges, `*` notation, intronic and UTR offsets, predicted-downstream
  results with and without a checked prediction, and unverified coordinates.
- Refresh tests prove changed and removed entries reconcile, and failed
  refreshes do not publish partial state.
- Concurrency tests prove a run whose input changed during its read adds
  nothing, a stalled or older run cannot commit over newer state, a removal
  or withholding recorded during publication survives the index switch,
  approval of a superseded draft cannot publish a later-ineligible entry,
  and an expired freshness limit pauses public search.
- Storage tests prove no counts, patient identifiers or pseudonymous
  references persist in catalogue state, withholdings survive a rebuild of
  variant facts, and removals proceed while external normalisation is
  unavailable.
- Privacy tests verify synthetic query terms do not reach URLs, browser
  storage, analytics, logs or error reports.
- UI checks cover transcript-qualified notation, shorthand, deletions,
  complex variants, separated result groups, predicted labels, keyboard
  access, screen readers and mobile layouts.
- Redirect tests confirm the old search term, query parameters and fragment
  are discarded.

## Open Decisions

- Does the existing privacy/legal approval cover the five-person rule, the
  eligibility, consent and withdrawal criteria, and the removal safeguards?
- Who is the accountable owner approving each monthly release?
- Is existing duplicate-record handling adequate for counting distinct
  people, and how quickly does a required removal reach public search?
- How many variants are eligible, and are their names and positions verified?
- Has expert review of the explanation and visual patterns been completed?
- Which rettxmutation version is deployed, and does it parse deletions and
  preserve offsets and coordinate context correctly?
- Has Iris access to `wordpress` and end-to-end routing been verified?
- How is the existing Azure Search index built and triggered, which consumers
  depend on it, and which resource and refresh/cutover lifecycle will serve the
  dedicated public index?
- Which notation variants and transcript mapping rules can be supported from
  the validated catalogue without inference?
- What approvals are needed to publish the new page?
- Which public API consumers, if any, depend on the legacy search behavior?
