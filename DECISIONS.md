# Decisions

## Why this package exists
The public-contract differ was extracted from the API service so two consumers —
the service's own CI and the release orchestrator — share one definition of what
counts as a breaking change. A differ that lived in only one of them would let the
two disagree, which is the drift this package prevents.

## Pure, no service imports
Everything here is stdlib-only and imports nothing from the originating service.
The one function that needed the live app to build a spec stayed behind in the
service; this package operates on spec dicts that are passed in.

## Public repo
This package is consumed by public SDK CI, so the repo is public. It carries no
internal hostnames, no tracker IDs, and no internal service names in shipped
source. The OpenAPI extension key `x-internal` appears only because the
public-subset filter reads it; it is a published OpenAPI convention, not an
internal reference.

## A union gaining its first member is a widening, but only where the caller writes
`_only_widens` compared `anyOf` against `anyOf` only, so a field that had never been
a union was outside it: `string` -> `string | object` scored `type_changed` and
breaking, while `A | B` -> `A | B | C` scored additive. Both accept strictly more
than before, and the first shape is how a scalar field is relaxed in practice.

The direction decides. On a field a caller WRITES, an added member refuses nothing
that worked before. On a field it READS, the new member arrives at runtime in an SDK
typed for the old shape — the break the gate exists to catch. So the rule applies
only to schemas reachable from a `requestBody` and never from a response, computed
per spec and intersected across both specs: a schema that is request-only today but
was read before still has readers deployed. A schema used in both directions is
treated as read.

The first version of this change had no direction test and called a response-side
widening additive. The baseline it was written against carries 170 bare `string`
fields on 104 response-only schemas, every one of which would have been free to
widen without a breaking verdict.

## Gaining `null` is not an ordinary added member
It makes a generated field `Optional[T]`, which is a source change for a caller that
reads it and for one that writes it. So it is excluded from both widening paths, not
just the new one — otherwise `string` -> `string | object` (additive) followed by
`-> | null` (additive under the `anyOf` -> `anyOf` branch) lands a nullable field on
SDK consumers with no breaking verdict raised at any step.

The test is for GAINING null, not for having it: a union that was already nullable
still widens normally. Detection covers `type: "null"`, `type: [..., "null"]`,
`enum: [null]`, `const: null`, a nested union, the empty schema, and a `$ref`
resolving to any of those, with the ref cycle guarded. A spelling it misses is a way
around the rule, which is why it is not just a `type == "null"` check.

## What the differ still cannot see
Direction is derived from reachability in the spec being compared, so a schema that
no operation references at all is neither request nor response and gets the strict
verdict by default. That is the safe side, and it is why a schema used only in a
`components` example does not silently qualify for the relaxed rule.
