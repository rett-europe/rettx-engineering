# Delivery checklist: rettX-powered MECP2 variant finder

**Status**: Accepted as complete by Pedro (accountable owner), 2026-12-07
**Spec**: [spec.md](spec.md)

The feature is delivered and live as a direct-link pilot at
https://rettx.eu/variants/ and https://rettx.eu/variants/about/.
The checklist below records delivery history, not outstanding launch gates.

## Follow-ups (not blocking)

- Participant withdrawal timing: the current draft rule (next
  owner-approved snapshot) stays in place until Pedro decides.
- Clinical feedback from advisors testing the pilot.

## Delivery checklist (historical)

- [x] DPO decisions (2026-12-04): eligibility uses `validated-record-v1`
      (at least 2 distinct non-duplicate records, counting records rather
      than verified people); maximum snapshot age 720 hours (30 days).
- Clinical reference conversion, transcript default, predicted/multi-residue
  placement, domains and disclaimer remain recorded as review requirements;
  advisor feedback on the pilot is non-blocking.
- [x] Prepare snapshot drafts with one plain read, transient threshold
      evaluation and owner withholdings; persist only approved categories
      of state.
- [x] At approval, recheck that each variant still has at least 2
      qualifying records and refuse approval if not.
- [x] Deliver exact-version review, approval, rejection, withholding,
      immediate withdrawal, expiry and in-app notifications.
- [x] Deliver exact and position search over the served snapshot only.
- [x] Deliver the accessible English direct-URL pilot with protein map,
      noindex, no sitemap/navigation links and feedback privacy guidance.
