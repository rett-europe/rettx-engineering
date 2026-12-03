# Plan: Aggregate MECP2 protein-map finder

**Status**: Draft for review, revised 2026-12-03
**Spec**: [spec.md](spec.md)

## Summary

Replace variant membership lookup with reference-only notation
interpretation against an owner-approved aggregate histogram. The public
page shows rounded shares for contiguous protein ranges, never a variant
catalogue, counts or membership. The five-record minimum applies to each
range, not each variant. No public variant index is needed.

This is a cross-repository outcome plan. Downstream implementation history,
code locations, configuration and outstanding private reviews remain in
their owning repositories. No delivery or deployment is claimed here.

## Ownership and boundary

| Area | Owner and outcome |
|---|---|
| Interpretation | `rettxapi`: notation plus fixed reference data only; no registry, catalogue or external lookup |
| Snapshot | `rettxapi`: transient aggregate calculation, coherent preparation, approved-only serving, withdrawal and expiry |
| Review | `rettxadmin`: draft/version review, approve, reject, withdraw and in-app notification |
| Storage | `rettxinfra`: private admin-owned snapshot state; no persisted exact counts or person references |
| Pilot | `rett-europe/wordpress`: map, histogram, reviewed labels, disclaimer, feedback, accessibility and low visibility |
| Legacy | `rettxweb` and `rettxapi`: no variant-level public responses; later retirement without query forwarding |

Internal search and internal curation remain separate and unaffected.
Interpretation location and proposed public routes remain review decisions.
See the [public contract](contracts/public-variant-search.md) and
[admin snapshot contract](contracts/admin-variant-catalogue.md).

## Snapshot lifecycle

1. **Prepare** manually or monthly, without publication. Read validated
   records under the approved counting policy and map them transiently to
   the reviewed e2 reference.
2. **Check** the data cut-off and absence of relevant changes during the
   read, including deletions. Failed, partial or incoherent preparation
   cannot become reviewable.
3. **Aggregate** into contiguous ranges covering 1-486, merging every range
   below five counted records. Fail preparation if that minimum is
   impossible. Retain only boundaries, rounded shares, rounded not-mapped
   share, assumptions version, cut-off and decision state.
4. **Review** the exact draft version in admin. The owner approves or
   rejects it; stale decisions are refused.
5. **Serve** only an approved, verified snapshot within its reviewed maximum
   age. A newer draft does not change the served snapshot.
6. **Withdraw or expire** by immediately stopping histogram serving and
   notifying the owner in admin. Interpretation remains reference-only and
   available without a histogram.

These are also the lifecycle in [ADR 0017](../../docs/adr/0017-rettx-powered-mecp2-catalogue.md).
Participant consent withdrawal is distinct from owner snapshot withdrawal:
the proposed manual record update followed by a newly approved snapshot,
and its timing, require privacy/legal sign-off. Earlier snapshot approval
does not grant that sign-off.

## Delivery sequence

1. Confirm privacy/legal scope, counting and withdrawal policy, snapshot
   age, clinical reference rules, rounding and accountable owner.
2. Agree shared contracts, website routing/access and page approval rules.
3. Keep variant-level public responses unavailable; agree their retirement
   without disrupting internal consumers.
4. Implement and verify coherent snapshot preparation and exact-version
   review, serving, rejection, withdrawal and expiry in owning repositories.
5. Implement membership-independent interpretation and the English,
   accessible direct-URL pilot with reviewed labels and feedback.
6. Verify all success criteria with synthetic fixtures. Publishing data,
   deploying the pilot and ending the pilot each require their own approval.
   Redirect the legacy entry point only after launch checks and the
   decision to end the pilot.

## Verification and constitution

Required evidence is SC-001 through SC-009: range minima and coverage,
rounding and data minimisation, membership-independent results and timing,
no query retention or external calls, reference correctness, concurrency
and failure handling, pilot settings, clean redirect and clinical and
accessibility sign-off.

The [spec's constitution check](spec.md#constitution-check) applies.
Principles I-III remain unchanged. The spec stays `draft` until the
documented privacy, clinical, operational and routing gates are resolved.
