# Delivery checklist: rettX-powered MECP2 variant finder

**Status**: Proposed outcomes, not a record of downstream delivery
**Spec**: [spec.md](spec.md)

- [x] DPO decisions (2026-12-04): eligibility uses `validated-record-v1`
      (at least 2 distinct non-duplicate records, counting records rather
      than verified people); maximum snapshot age 720 hours (30 days).
- [ ] Privacy/legal review of consent criteria and owner/participant
      withdrawal timing (draft: next owner-approved snapshot).
- [ ] Confirm clinical reference conversion, transcript default,
      predicted/multi-residue placement, domains and disclaimer.
- [ ] Confirm owner, website routing/access, contracts, feedback channel,
      rate limits and page-publication process.
- [ ] Keep legacy public output outside the approved snapshot unavailable
      and agree retirement without affecting internal consumers.
- [ ] Prepare snapshot drafts with one plain read, transient threshold
      evaluation and owner withholdings; persist only approved categories
      of state.
- [ ] At approval, recheck that each variant still has at least 2
      qualifying records and refuse approval if not.
- [ ] Deliver exact-version review, approval, rejection, withholding,
      immediate withdrawal, expiry and in-app notifications.
- [ ] Deliver exact and position search over the served snapshot only.
- [ ] Deliver the accessible English direct-URL pilot with protein map,
      noindex, no sitemap/navigation links and feedback privacy guidance.
- [ ] Demonstrate SC-001 through SC-009 with synthetic fixtures and obtain
      the required privacy, clinical and publication approvals.
- [ ] After launch checks and a decision to end the pilot, retire the
      legacy surface and verify redirects forward no search material.

This checklist does not authorise fan-out, production changes, publication,
issue-state updates or merge.
