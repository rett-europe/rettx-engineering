# Admin variant snapshot contract

**Status**: Accepted with spec 060 by Pedro, 2026-12-07
**Spec**: [spec.md](../spec.md)

Cross-repository review contract between the snapshot service and admin
surface, not an inventory of existing endpoints. Routes, capability
declarations and implementation belong to the owning repositories and
their authorisation conventions.

## Reviewable draft

The owner sees snapshot identity, draft version, state, data cut-off,
assumptions version (including the threshold applied) and the exact
proposed entries: verified names per transcript, positions and domains,
with additions and removals relative to the served snapshot. No counts or
person references are shown, even to the owner.

States distinguish awaiting review, approved, rejected, superseded,
withdrawn, expired and preparation failure. Failed or partial preparations
cannot be approved.

## Operations and decisions

| Operation | Required outcome |
|---|---|
| Prepare | Authorised manual or monthly preparation applies the threshold and withholdings and creates a draft, never public approval |
| Review | Fetch the current draft and its exact version and assumptions |
| Approve | Authorised owner approves only the reviewed version; stale approval is refused; one recheck refuses approval if any variant no longer has at least 2 qualifying records |
| Reject | Record the decision without changing the served snapshot |
| Withhold / return | Exclude a variant from later snapshots until the owner approves its return |
| Withdraw | Immediately stop serving the current snapshot |
| Notifications | Show preparation, failure, approval, rejection, withdrawal and expiry in admin without patient details |

Approval, rejection, withholding and withdrawal are audited with actor,
item, time and outcome. Concurrent decisions must not overwrite newer
state. Errors must not echo submitted values and must not be success-shaped.

Decided by the DPO: eligibility uses `validated-record-v1` (at least 2
distinct non-duplicate records per variant, counting records rather than
verified people), and the maximum snapshot age is 720 hours (30 days).
Current draft rule: after a participant
withdrawal is manually reflected in rettX, the variant remains in the
current release until the next owner-approved snapshot. Owner snapshot
withdrawal is always immediate. Participant withdrawal timing is a
non-blocking follow-up; the rule stays in place until Pedro decides.
Email is deferred beyond the MVP.
