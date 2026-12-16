# Changelog

All notable changes to `meshapi-contract` are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning is semantic.

## [0.4.0] — 2026-12-16

### Changed
- A bare schema that becomes a union now reports `union_member_added` rather than
  `type_changed`, but only on a schema reachable from a `requestBody` and never from
  a response. `string` -> `string | object` refuses nothing a caller could send, which
  is the reasoning `anyOf` -> `anyOf` already used; previously only the first
  alternative a field gained was treated differently. On a schema a caller reads, and
  on one used in both directions, the verdict is unchanged.
  **This relaxes the gate**: a change that failed on a bare-schema widening in a
  request body now passes, so review a version bump as a gate relaxation.
- Gaining a `null` member is now breaking for an already-union field too, closing a
  two-step path (`string` -> `string | object` -> `| null`) in which each step scored
  additive and the net nullability change was never flagged.

### Fixed
- `null` detection covered only `{"type": "null"}`. It now also recognises
  `type: [..., "null"]`, `enum: [null]`, `const: null`, `nullable: true`, a nested
  `anyOf`/`oneOf`/`allOf`, the empty schema, and a `$ref` resolving to any of those.
- A schema whose own body changed — an alias flipped from `{"type": "object"}` to
  `{"type": "null"}` — produced no `Change` at all, because only properties, required
  and enum were compared. Reported as `schema_type_changed`.
- Each side's `$ref` members now resolve against their own spec. Resolving both
  against the new one read an alias flipped to `null` in the same commit as
  already-nullable, so the gain went unnoticed.
- An operation whose `responses` carry a `$ref` the reachability walk cannot follow
  (a shared `#/components/responses/*`) now makes every schema strict, rather than
  letting a read-reachable schema look write-only.

## [0.3.0] — 2026-10-16

### Added
- `ChangeSet` and `build_changeset`: groups `classify_changes` output into endpoint
  buckets, schema buckets, and parameter buckets (`params_added`, `params_removed`,
  `params_changed`), plus the deprecated operations and schemas in the target spec and
  a `has_breaking` flag.

## [0.2.1] — 2026-10-16

### Added
- `--baseline PATH` allowlist for the gate (`{"allow": [<row>, ...]}`): listed missing
  rows are suppressed, new ones still fail, stale entries are reported on stderr.

### Fixed
- Package version metadata (`pyproject.toml`) now matches the release.

## [0.2.0] — 2026-10-16

### Added
- Typed-surface engine: `Surface`, `expected_surface`, `actual_surface_from_json`,
  `diff_surface`, `load_actual` — projects a public spec to a `{(model, field)} ∪ {param}`
  set and reports members an SDK is missing. Follows nested `$ref`s (properties,
  array items, `additionalProperties`, composition) with a cycle guard.
- Drift-gate entrypoint `python -m meshapi_contract.gate` with distinct exit codes
  (0 clean, 1 drift, 3 version mismatch, 4 operational error).

## [0.1.0] — 2026-10-16

### Added
- Pure public-contract differ: `classify_changes`, `public_subset`,
  `published_a_new_version`, `render`, `operations`, and the `Change` record.
- Public-subset projection (`/v1/*` minus `x-internal`) with unreachable-schema
  pruning, mirroring what the docs pipeline publishes.
- Test suite covering change classification and public-subset pruning.
- CI matrix across supported Python versions (3.10–3.13).
