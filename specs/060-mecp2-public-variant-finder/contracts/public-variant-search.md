# Public Variant Search Contract (Draft)

This contract serves only the public MECP2 finder. It reads the published
rettX catalogue release, as reduced by any later automatic removals, never
live registry records, and returns variant-level fields only. All values
below are synthetic placeholders.

## Request

The client submits a complete or partial variant notation in the request
body. It may include an optional versioned transcript accession when the user
has one. The notation must not be carried in a URL.

```json
{
  "notation": "<notation or position copied from a report>",
  "transcript": "<optional versioned transcript accession>"
}
```

The service MUST treat the submitted notation as transient search input. It
MUST NOT store or log it, include it in telemetry or error reports, return it
as a separate raw-query field, or send it to VariantValidator, ClinVar or any
other external service. A catalogue notation in a match may coincidentally be
identical to the input.

Accepted input includes complete HGVS or shorthand notation (for example
`R306C` or a transcript-qualified coding change), residue-qualified protein
positions (`R306`), coding-DNA positions (`c.306`, `c.306+1`, `c.*306`) and a
bare number (`306`). `*` is genetic notation, never a wildcard.

## Response

Every successful response identifies its outcome, how the input was
interpreted and the catalogue release used. Results are returned in separate,
labelled groups.

```json
{
  "status": "match",
  "query_kind": "complete_variant",
  "catalogue_release": "<release identifier>",
  "published_at": "<release publication date>",
  "groups": [
    {
      "kind": "exact",
      "entries": [
        {
          "gene": "MECP2",
          "names": [
            {
              "transcript": "<versioned transcript accession>",
              "notations": [
                {
                  "kind": "coding",
                  "value": "<validated HGVS notation>"
                }
              ]
            }
          ],
          "positions": [
            {
              "system": "protein",
              "transcript": "<versioned transcript accession>",
              "start": { "residue": 304 },
              "end": { "residue": 307 },
              "basis": "verified"
            },
            {
              "system": "coding",
              "transcript": "<versioned transcript accession>",
              "start": { "region": "cds", "position": 910, "offset": 0 },
              "end": { "region": "cds", "position": 921, "offset": 0 },
              "basis": "verified"
            }
          ],
          "ambiguity": null,
          "explanation": {
            "pattern_id": "<expert-reviewed pattern identifier>",
            "text": "<plain-language text built from checked facts>",
            "visual": "<optional simple visual reference>",
            "contains_prediction": false
          }
        }
      ]
    }
  ]
}
```

`notations` may contain coding, genomic or protein notation only when that
notation was validated by rettX curation. `names` lists every verified
transcript-specific name of the same variant. Each position carries its
coordinate system, transcript and a correlated `start`/`end` pair; each
bound is a complete coordinate, never a bare number. A protein bound is a
`residue` number. A coding-DNA bound carries `region` (`cds` for `c.N`,
`utr5` for `c.-N`, `utr3` for `c.*N`), `position` and an intronic `offset`
(`0` when exonic; `+1` in `c.306+1`). So `c.306` is
`{cds, 306, 0}`, `c.306+1` is `{cds, 306, 1}` and `c.*306` is
`{utr3, 306, 0}`; these never compare equal. Each pair belongs to one
transcript and coordinate system and is never recombined with another.
Protein positions are never derived arithmetically from coding-DNA positions.
`basis` is `verified` or `predicted`. `predicted` is used only for checked,
transcript-specific predictions; it is shown with a predicted label and never
presented as observed or as a clinical outcome. Unchecked predictions and
unverified coordinates are omitted, not guessed. `ambiguity` describes any
unresolved transcript or coordinate ambiguity. `explanation` is present when
a reviewed pattern applies and sufficient checked data exists; otherwise no
diagram is drawn. The response carries no ClinVar identifier, link or
classification and does not imply clinical effect.

The note that position search may be incomplete is static page content. It
is not carried in the response and does not vary with the query, the
results or the catalogue release.

### Groups

- `exact`: entries matching a complete variant query. Always listed first and
  never mixed with other groups.
- `same_position_other_variant`: for a complete variant query with no exact
  match, all published variants at the same position, labelled as different
  variants. Returned whenever such variants exist.
- `protein_position`: entries whose verified or checked predicted protein
  position or inclusive range contains the queried residue. Predicted
  positions are labelled as predicted. For a residue-qualified query, only
  entries whose reference residue at that position is validated.
- `coding_position`: entries whose verified coding-DNA position or inclusive
  range contains the queried position, compared on region, position and
  offset together.
- `related_notation`: for a bare number only, entries at distinct positions
  such as `c.306+1` or `c.*306`, labelled as not being c.306 matches.
  Returned whenever such entries exist.
- `predicted_downstream`: upstream stops or frameshifts, returned when, and
  only when, a checked, transcript-specific prediction supports the queried
  residue being changed or absent in the predicted protein. Labelled as
  predicted.

## Outcomes

- `match`: one or more groups contain entries.
- `ambiguous`: the input maps to multiple transcript-specific entries or
  coordinate systems that cannot be separated into labelled groups; the
  client asks the user to select or provide a transcript.
- `not_found`: no entry in the published rettX catalogue matches. This does
  not assert that the variant is unknown, harmless or unrelated to Rett
  syndrome. No guessed typo suggestion is returned.
- `unsupported_scope`: the request identifies a gene other than MECP2. No
  other-gene result or fuzzy MECP2 substitute is returned.
- `unavailable`: the catalogue or search service cannot produce a verified
  result, including while public search is paused by a safeguard. This MUST
  NOT be returned as `not_found`, and MUST NOT reveal the pause's cause.

Malformed input is rejected explicitly. Exact HTTP status codes and field
validation details are finalized by the API owner before this contract is
marked ready.

## Prohibited Response Data

The response MUST NOT include patient identifiers, exact or banded case
counts, prevalence, dates of diagnosis or registration, countries, ages, sex,
phenotype, diagnosis documents, clinical interpretation, unlabelled or
unchecked variant consequences, ClinVar identifiers, links or
classifications, admin data-gap flags, withholding state, internal ranking
metadata or unapproved fields.

## Catalogue and Search Invariants

- Every returned entry is MECP2, rettX-confirmed in at least five distinct
  eligible people, and part of the approved catalogue release; withheld and
  automatically removed variants are never returned.
- Public lookup reads only the published release; it does not query live
  registry records.
- The public response uses an explicit allowlist of fields.
- A visitor's search does not call VariantValidator, ClinVar or another
  external service; no visitor query or individual rettX variant is sent
  externally.
- Exact matches are never conflated with same-position, related-notation or
  predicted results.
- No response field, value, ordering or timing distinguishes entries that
  have an admin data-gap flag from entries that do not. The
  incomplete-position note is the same for every query, result and release.
- Coding-DNA coordinates are compared on transcript, region, position and
  offset together; `c.306`, `c.306+1` and `c.*306` are never equal.
- Ambiguity and service failure remain distinguishable from a unique match
  and from a no-match result.
- Releases reconcile changed and removed entries. An unvalidated or failed
  refresh is not published as a successful release.
- The public index holds only approved, currently eligible entries and is
  fully replaced at each release, deletions included; automatic removals
  apply between releases. It never holds counts, prevalence or person
  references.
- Each publication reflects one coherent eligibility run plus every later
  removal and withholding; an older result never replaces newer state. If
  eligibility has not been confirmed within the freshness limit, public
  search is paused rather than serving stale entries.

## Open Decisions

This contract stays provisional until the implementing repositories agree:

- Request route and schema, maximum input length and accepted character set.
- Accepted shorthand and partial forms, and how ambiguous input is reported.
- How transcript selection works and how multiple transcripts are shown.
- Supported deletion and complex notation, and how unsupported input is
  reported. Deployed parser behaviour for deletions, offsets and coordinate
  context is unverified and must be validated.
- Exact result fields, group labels, and when canonical notation differs
  from the input.
- Result limits, ordering within groups and whether pagination is needed.
- Response shapes for no match, ambiguous, invalid, rate-limited, paused and
  unavailable outcomes.
- Direct cross-origin access versus a same-origin website relay.
- Cache headers, and a verifiable rule that submitted terms are not logged or
  sent to analytics.
- Acceptance examples for shorthand (`R306C`), transcript ambiguity
  (`c.916C>T`), a deletion (`NM_004992.4:c.1332_1340del`), a complex
  variant, a bare position (`306`), a residue (`R306`), offsets (`c.306+1`,
  `c.*306`) and an upstream frameshift. Fixtures must be synthetic or drawn
  from the approved release.
