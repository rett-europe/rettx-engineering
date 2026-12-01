# Public Variant Search Contract (Draft)

This contract serves only the public MECP2 finder. It reads the published
rettX catalogue release, never live registry records, and returns
variant-level fields only.

## Request

The client submits a variant notation in the request body. It may include an
optional versioned transcript accession when the user has one. The notation
must not be carried in a URL.

```json
{
  "notation": "<notation copied from a report>",
  "transcript": "<optional versioned transcript accession>"
}
```

The service MUST treat the submitted notation as transient search input. It
MUST NOT store or log it, include it in telemetry or error reports, or return
it as a separate raw-query field. A catalogue notation in a match may
coincidentally be identical to the input.

## Response

Every successful response identifies its outcome and the catalogue release
used.

```json
{
  "status": "match",
  "catalogue_release": "<release identifier>",
  "published_at": "<release publication date>",
  "matches": [
    {
      "gene": "MECP2",
      "transcript": "<versioned transcript accession>",
      "notations": [
        {
          "kind": "coding",
          "value": "<validated HGVS notation>"
        }
      ],
      "clinvar": {
        "variation_id": "<verified ClinVar variation identifier>",
        "url": "https://www.ncbi.nlm.nih.gov/clinvar/variation/<id>/",
        "verified_at": "<date the match was last verified>"
      }
    }
  ]
}
```

`notations` may contain coding, genomic or protein notation only when that
notation was validated by rettX curation. `clinvar` is present only for a
verified match and is omitted otherwise. The response does not imply
biological effect and carries no ClinVar classification.

## Outcomes

- `match`: one unique catalogue entry matches the submitted notation.
- `ambiguous`: multiple transcript-specific entries match; `matches` contains
  the alternatives and the client asks the user to select or provide a
  transcript.
- `not_found`: no entry in the published rettX catalogue matches. This does
  not assert that the variant is unknown, harmless or unrelated to Rett
  syndrome.
- `unsupported_scope`: the request identifies a gene other than MECP2. No
  other-gene result or fuzzy MECP2 substitute is returned.
- `unavailable`: the catalogue or search service cannot produce a verified
  result. This MUST NOT be returned as `not_found`.

Malformed input is rejected explicitly. Exact HTTP status codes and field
validation details are finalized by the API owner before this contract is
marked ready.

## Prohibited Response Data

The response MUST NOT include patient identifiers, case counts, prevalence,
dates of diagnosis or registration, countries, ages, sex, phenotype,
diagnosis documents, clinical interpretation, inferred variant consequences,
ClinVar classifications, internal ranking metadata or unapproved fields.

## Catalogue and Search Invariants

- Every returned entry is MECP2, rettX-confirmed and part of the approved
  catalogue release.
- Public lookup reads only the published release; it does not query live
  registry records.
- The public response uses an explicit allowlist of fields.
- A ClinVar link is returned only for a verified, current match. Matching
  happens during catalogue preparation against bulk public ClinVar data; a
  visitor's search does not call ClinVar or another external matching service.
- Individual rettX variants and visitor queries are not sent externally for
  matching. Selecting a ClinVar link takes the visitor to an external site.
- Ambiguity and service failure remain distinguishable from a unique match
  and from a no-match result.
- Releases reconcile changed and removed entries. An unvalidated or failed
  refresh is not published as a successful release.

## Open Decisions

This contract stays provisional until the implementing repositories agree:

- Request route and schema, maximum input length and accepted character set.
- Accepted shorthand forms and how ambiguous input is reported.
- How transcript selection works and how multiple transcripts are shown.
- Supported deletion and complex notation, and how unsupported input is
  reported.
- Exact result fields, and when canonical notation differs from the input.
- Bulk ClinVar coverage, the verification method and how equivalent or
  unmatched notations are reviewed.
- Result limits, ordering and whether pagination is needed.
- Response shapes for no match, ambiguous, invalid, rate-limited and
  unavailable outcomes.
- Direct cross-origin access versus a same-origin website relay.
- Cache headers, and a verifiable rule that submitted terms are not logged or
  sent to analytics.
- Acceptance examples for shorthand (`R306C`), transcript ambiguity
  (`c.916C>T`), a deletion (`NM_004992.4:c.1332_1340del`) and a complex
  variant. Fixtures must be synthetic or drawn from the approved release.
