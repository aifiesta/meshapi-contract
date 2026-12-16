# meshapi-contract

Classifies breaking changes between two snapshots of a public OpenAPI contract.
Pure Python, standard library only, no runtime dependencies.

## What it does

- `public_subset(spec)` projects a full OpenAPI document down to the public surface:
  `/v1/` paths, without operations flagged internal, with only the schemas those
  operations can reach. Prose keys (descriptions, examples, summaries) are dropped so
  snapshots diff on contract changes alone.
- `classify_changes(before, after)` returns every difference as a `Change(kind, detail,
  breaking)`. Removals, type changes, newly required inputs, tightened constraints and
  changed defaults are breaking. Additions and relaxations are not. A type that only
  gained a union member is a relaxation — see the widening rule below.
- `published_a_new_version(before, after)` reports whether `after` introduces a dated
  API version that `before` did not, which is the usual reason to accept a breaking change.
- `render(spec)` produces the canonical JSON text for a committed baseline file.
- `operations(spec)` indexes a document's operations by `(METHOD, path)`.

## Usage

```python
import json
from meshapi_contract import classify_changes, public_subset, render

with open("baseline.json") as f:
    before = json.load(f)
with open("generated.json") as f:
    after = public_subset(json.load(f))

for change in classify_changes(before, after):
    print(change)
```

## Contract gate

SDK CI runs one shared check against a published `openapi.json` and the SDK's
actual-surface JSON:

```sh
python -m meshapi_contract.gate --spec openapi.json --actual surface.json \
    --spec-version "$(cat .meshapi-spec-version)"
```

Optionally pass `--baseline baseline.json` (`{"allow": ["missing field: Model.field", ...]}`,
rows exactly as the gate prints them) to tolerate known gaps: only rows outside the
allowlist fail, and entries that are no longer missing are listed on stderr as stale so
the baseline can be shrunk. Stale entries never change the exit code; a malformed
baseline exits 4.

| Exit | Meaning |
| --- | --- |
| 0 | SDK covers every spec field and parameter |
| 1 | Drift: missing members are listed |
| 2 | Usage error (argparse) |
| 3 | Surface file built against a different spec or surface schema version |
| 4 | Operational error: unreadable or malformed input, empty spec surface, or no `schema_version` in the surface file |

## Development

```sh
uv sync --extra dev
uv run pytest -q
```

## Design notes

- Schema `$ref`s are compared by name and not resolved. A field removed from a shared
  schema is reported once, not once per operation that uses it.
- Ambiguous changes are reported as breaking so a reviewer decides.
- A widened type is the one exception. `A | B` -> `A | B | C` accepts everything it did
  before, and so does `A` -> `A | B`, so both report `union_member_added` rather than
  `type_changed`. The second form applies only to a schema reachable from a
  `requestBody` and never from a response: a caller WRITES those, while a new member on
  a field it reads arrives at runtime in an SDK typed for the old shape. A schema used
  in both directions is treated as read.
- Gaining `null` is never a widening, in either form. It makes a generated field
  `Optional[T]`, which is a source change whichever way the field travels. Every
  spelling counts — `type: "null"`, `type: [..., "null"]`, `enum: [null]`, `const: null`,
  a nested union, an empty schema, and a `$ref` to any of those.
