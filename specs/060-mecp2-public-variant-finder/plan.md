# Plan: rettX-powered MECP2 variant finder

**Status**: Accepted as complete by Pedro, 2026-12-07
**Spec**: [spec.md](spec.md)

## Summary

Restore variant-level search over an owner-approved snapshot of
rettX-confirmed MECP2 variants. An exact notation returns its matching
published variant(s); a position query such as `306` returns published
variants at that position. Results sit on the protein map with reviewed
domain labels and never show counts or case details. The aggregate
share histogram of the previous revision is dropped.

Eligibility uses the DPO-approved `validated-record-v1` policy: at least 2
distinct non-duplicate records per published variant, counting records
rather than verified people. The maximum snapshot age is 720 hours
(30 days), confirmed by the DPO. Still a draft proposal: participant
withdrawal manually reflected in rettX takes effect at the next
owner-approved snapshot. This rule stays in place until Pedro decides;
it is a non-blocking follow-up.

This cross-repository outcome plan is delivered as a direct-link pilot at
https://rettx.eu/variants/ and https://rettx.eu/variants/about/.

## Ownership and boundary

| Area | Owner and outcome |
|---|---|
| Search | `rettxapi`: exact and position search over the served snapshot only |
| Snapshot | `rettxapi`: transient threshold evaluation, plain-read preparation, approval recheck, approved-only serving, withdrawal and expiry |
| Review | `rettxadmin`: exact-version review, approve, reject, withhold, withdraw and in-app notification |
| Storage | `rettxinfra`: private admin-owned snapshot and decision state; no counts or person references |
| Pilot | `rett-europe/wordpress`: results, protein map, reviewed labels, disclaimer, feedback, accessibility and low visibility |
| Legacy | `rettxweb` and `rettxapi`: nothing outside the approved snapshot; later retirement without query forwarding |

See the [public contract](contracts/public-variant-search.md) and
[admin snapshot contract](contracts/admin-variant-catalogue.md).

## Snapshot lifecycle

1. **Prepare** manually or monthly, without publication. Read validated
   records, count distinct non-duplicate records per variant transiently
   (`validated-record-v1`) and keep variants with at least 2, minus owner
   withholdings.
   This is one plain read of the records. A failed or partial preparation
   cannot become reviewable.
2. **Review** the exact draft version in admin, including additions and
   removals. The owner approves or rejects it; stale decisions are refused.
3. **Recheck at approval** that each variant still has at least 2
   qualifying records; if any does not, approval is refused. Records
   deleted or withdrawn after approval drop out at the next catalogue.
4. **Serve** only an approved, verified snapshot within its maximum age
   (720 hours, 30 days). A newer draft does not change the served snapshot.
5. **Withdraw or expire** by immediately stopping serving and notifying
   the owner in admin.

Participant consent withdrawal is manually reflected in rettX and, under
the draft proposal, takes effect at the next approved snapshot. This
timing remains a non-blocking follow-up for Pedro.

## Delivery sequence (historical)

The sequence below records the delivery plan, not outstanding launch gates.
Pedro accepted the delivered pilot as complete on 2026-12-07.

1. Privacy/legal review of the threshold, counting unit, snapshot age,
   withdrawal timings and consent criteria; clinical reference rules;
   accountable owner.
2. Agree shared contracts, website routing/access and page approval rules.
3. Keep legacy public responses outside the approved snapshot unavailable;
   agree retirement without disrupting internal consumers.
4. Implement and verify snapshot preparation, exact-version review,
   serving, withholding, rejection, withdrawal and expiry.
5. Implement exact and position search and the English, accessible
   direct-URL pilot with protein map, reviewed labels and feedback.
6. Verify all success criteria with synthetic fixtures. Publishing data,
   deploying the pilot and ending the pilot each require their own
   approval. Redirect the legacy entry point only after launch checks and
   the decision to end the pilot.

## Verification and constitution

Required evidence is SC-001 through SC-009. The
[spec's constitution check](spec.md#constitution-check) applies.
Principles I-III remain unchanged. The spec is `accepted`; participant
withdrawal timing and clinical feedback from advisors testing the pilot
are non-blocking follow-ups.
