# Admin aggregate snapshot contract

**Status**: Draft, revised 2026-12-03
**Spec**: [spec.md](../spec.md)

This is the cross-repository review contract between the snapshot service
and admin surface, not an inventory of existing endpoints. Route names,
capability declarations and implementation belong to the owning
repositories and their established authorisation conventions.

## Reviewable draft

The owner sees snapshot identity, draft version, state, data cut-off,
assumptions version and the same ranges, rounded shares, rounded
not-mapped share and reviewed domains proposed for public serving.
No exact counts, person references or variant lists are included, even
in this aggregate review view.

States distinguish awaiting review, approved, rejected, superseded,
withdrawn and preparation failure. Failed, partial or incoherent
preparations, or aggregates unable to meet the five-record range minimum,
cannot be approved.

## Operations and decisions

| Operation | Required outcome |
|---|---|
| Prepare | Authorised manual or monthly preparation creates a draft, never public approval |
| Review | Fetch the current draft and its exact version and assumptions |
| Approve | Authorised owner approves only the reviewed version; stale approval is refused |
| Reject | Record the owner decision without changing the previously served snapshot |
| Withdraw | Immediately stop serving the current snapshot and notify the owner |
| Notifications | Show preparation, failure, approval and withdrawal in admin without case or variant details |

Approval, rejection and withdrawal are audited with actor, item, time and
outcome. Concurrent decisions must not overwrite newer state. Invalid
requests and errors must not echo submitted values; conflicts and failures
must be explicit rather than success-shaped.

Owner snapshot withdrawal is distinct from participant consent withdrawal.
The proposed participant process is an admin update to the registry record
followed by preparation and approval of a replacement. Its timing remains
a privacy/legal launch gate, not a promise of automatic propagation.

Existing variant-level curation may remain private, but its decisions do
not publish variant entries or change the aggregate. Aggregate concerns
are handled by rejecting or withdrawing the snapshot. Email is deferred
beyond the MVP.
