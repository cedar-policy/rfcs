# Attribute-Level Partial Information for TPE

## Related issues and PRs

- Reference Issues: [RFC 95](0095-type-aware-partial-evaluation.md)
- Implementation PR(s): [#2547](https://github.com/cedar-policy/cedar/pull/2547), [#2581](https://github.com/cedar-policy/cedar/pull/2581), [cedar-spec#1015](https://github.com/cedar-policy/cedar-spec/pull/1015)

## Timeline

- Started: 2026-09-25
- Accepted: TBD
- Stabilized: TBD

## Summary

Partial evaluation as described in [RFC 95](0095-type-aware-partial-evaluation.md) makes an entity's attributes, tags, and a request's `context` optional to support evaluating authorization requests without having complete information ahead of time.
However, this design only allows partial knowledge about an authorization request to be expressed at the granularity of a complete entity.
For each entity, either every attribute is known or none are known, with no way to leave an individual attribute unknown while specifying others.

This RFC lets partial entities and requests independently state what is known about each attribute's value.
Four states are representable for each attribute: it has a specific known value, it is known to exist but its value is unknown, it is known not to exist, or nothing is known.

## Basic example

Consider an AI agent making payments on behalf of a user, where each payment is represented by a `Payment` entity type with two attributes. The first attribute, `amount` for example, may be easy to provide in every authorization request since it is known as soon as the agent proposes the payment.
Another attribute like `userConfirmed` might not be immediately available and require pausing the agent to ask the user before it can be provided in an authorization request.

```cedarschema
entity Payment = {
  amount: Long,
  userConfirmed: Bool,
};
```

We might want to authorize a request by providing the `amount` attribute without also asking the user for confirmation.
For example, if there is a policy preventing agents from making payments above a threshold, then we should be able to determine whether this policy is satisfied (and therefore whether confirmation is needed at all) given only the amount of the payment.

```cedar
permit (principal, action == Action::"pay", resource) when { resource.userConfirmed };
forbid (principal, action == Action::"pay", resource) when { resource.amount >= 1000 };
```

Using partial evaluation as specified by RFC 95, this is not possible.
We can provide neither attribute (making it impossible to reach an authorization decision) or we can provide both (interrupting the user for confirmation).

This RFC lets a partial entity encode exactly one attribute's value without ruling out the existence of other attributes.

```json
[
  {
    "uid": { "type": "Payment", "id": "p1" },
    "attrs": {
      "amount": 9000,
      "userConfirmed": { "__extn": { "fn": "partial", "arg": "present" } }
    },
    "parents": []
  }
]
```

Partial evaluation uses the available information to decide that `resource.amount >= 1000` is `true`, so the `forbid` policy applies, meaning the `permit` policy can never grant access regardless of the value of `userConfirmed`.
Had the `amount` been `50` instead, the `forbid` policy would evaluate to `false`, leaving only the `permit` policy reduced to the residual expression `resource.userConfirmed`, telling us that we need the user's approval before allowing the agent to proceed.

## Motivation

Individual attributes may frequently be cheaper or easier to obtain for an authorization request than others.
In the introductory example we showed how we might want to interrupt a human user to ask for approval before allowing an AI agent to act, but the same idea applies whenever some part of a request is more expensive to obtain than the rest, or even is simply unavailable when we need to make an authorization decision.

The extension described here is not strictly required to support this motivating use case, but it is necessary to support it _ergonomically_ and without requiring changes to existing schemas and policies.
As documented in RFC 95, this pattern can already be emulated by adding an extra layer of indirection, replacing `userConfirmed` with an entity reference.
This means editing the schema to include a new definition `entity Confirmation { confirmed: Bool };`, updating the attribute in the resource entity type, and editing all policies referencing the attribute to `resource.userConfirmed.confirmed`.
The workaround is not unreasonable, but adds extra friction whenever the pattern is applied.
Moreover, it would be impossible to decide to provide more fine-grained partial information later if the policies and schema were not written with it in mind.

## Detailed design

### Attribute states

Extending RFC 95's pseudocode, an attribute map becomes a map to partial states instead of values:

```
inductive AttrState where
  | Value  (v : Value)          -- Exists, value fully known
  | Record (r : PartialRecord)  -- Exists, fields individually known or otherwise
  | Present                     -- Exists, value unknown
  | Absent                      -- Known not to exist
  | Unknown                     -- Nothing known

abbrev PartialRecord := Map Attr AttrState
```

Note that this intentionally does not offer any way to provide partial information about the elements of a set.
Sets are unordered in Cedar, so there is no way to uniquely identify an element of a set to request more information about it later.

The attributes and tags of each entity and of the request context are then `Option PartialRecord` so that each may be entirely unknown, or provide partial information according to this description.
Entity `ancestors` are unchanged (either all ancestors are known, or ancestors are unknown).

A key the map does not list is implicitly `Unknown`, though type information from the schema may enable a more precise interpretation.
If an attribute is not declared in the schema, then we can assume that it in fact does not exist.
Similarly, we can assume that a required attribute is at least present even if this is not explicitly stated.
An optional attribute, however, must remain `Unknown` until another state is specified, as we can infer nothing from the schema.

Entity tags, while different from a standard record, follow the same rules.
The schema doesn't declare individual tags by name, instead allowing but not requiring the existence of any tag, i.e., all tags are optional and remain `Unknown` until specified.

### Partial evaluation semantics

For an attribute access `e.a`, the attribute must be known to reduce the expression to a value, otherwise it remains a residual.
A tag access `e.getTag(a)` reduces according to the same rules.

| State of `a` | `e.a` reduces to |
| ------------- | ----------------- |
| `Value v`     | concrete value `v` |
| `Record r`    | concrete value if every field of `r` is concrete; otherwise the residual `e.a` |
| `Unknown`     | residual `e.a` |
| `Present`     | residual `e.a` |
| `Absent`      | error |

The `Absent` case does not influence the partial semantics of a well-typed residual (the typechecker rules out attribute access errors), but it can occur while reducing a branch which is later determined to be irrelevant.

For an attribute membership test `e has a` we only need to know if the attribute exists to reduce to a value. Tag membership tests again behave the same.

| State of `a` | `e has a` reduces to |
| ------------- | --------------------- |
| `Value`       | `true`                |
| `Record`      | `true`                |
| `Present`     | `true`                |
| `Unknown`     | stays residual        |
| `Absent`      | `false`               |

An extended `has` expression (`e has a.b.c`) behaves according to both of the above rules as if written in its expanded form (`e has a && e.a has b && e.a.b has c`), though implemented without the literal expansions for efficiency.

### Validation against the schema

A `PartialRecord` is validated against the schema's declared attributes (or the single declared tag type):

* `Value`: validated exactly as a concrete attribute
* `Record`: validates the contained attributes
* `Present`: valid as long as the attribute may exist
* `Unknown`: claims nothing, so is always valid for a declared key
* `Absent`: valid only if the key is optional

A key present in the record that the schema does not declare is a validation error, whatever its state.
An `Absent` or `Unknown` state for an undeclared key is in fact consistent with every valid concrete entity, so accepting it would be sound, but stating anything about an undeclared key is most likely a mistake, such as a misspelled attribute name, so we report an error.
For tags, this means that any tag key may be stated when the schema declares a tag type, but no tag key may be stated, in any state, when it does not.
Any key absent from the record is not stated, and takes the state described above, so is valid for any declared record type.

### Consistency with a concrete entity

Reauthorization re-runs an authorization request once previously-unknown information becomes concrete, and must confirm the concrete request agrees with the partial information initially provided.
Here we check a concrete value for conformance against a partial value.

| State of `a` | Consistent with concrete attribute `a`? |
| ------------- | ----------------------------------------- |
| `Value v`     | if the concrete value is exactly `v` |
| `Record r`    | if every field of `r` is consistent with the corresponding concrete field |
| `Present`     | if the attribute exists |
| `Absent`      | if the attribute does not exist |
| `Unknown`     | always consistent |

So far this states nothing about whether the concrete and partial entity are valid.
This is handled as a separate precondition for re-authorization (the concrete request must be valid under the same request environment as the partial request).

### JSON entity data

Current concrete and partial entity JSON should parse in the new format, but more importantly any document that does parse must be interpreted soundly.
Its meaning as a partial entity may be less precise than its meaning as concrete data, but it must not define a value incompatible with the original interpretation.

JSON objects encoding partial information then should ideally be built from JSON that is not already valid entity data.
The Cedar entity JSON format is unfortunately quite flexible in what it accepts, but the existing extension escape mechanism provides something close.
Without a schema, a single-key record whose key is `__extn` is always parsed as an extension escape and never as a record, and concrete entity data containing an escape for a function that is not a Cedar extension function is rejected.
This RFC reserves one function name, `partial`, and writes each attribute state as the argument to this function.

| JSON written in place of a value                          | State     |
| --------------------------------------------------------- | --------- |
| `{ "__extn": { "fn": "partial", "arg": "present" } }`     | `Present` |
| `{ "__extn": { "fn": "partial", "arg": "absent" } }`      | `Absent`  |
| `{ "__extn": { "fn": "partial", "arg": "unknown" } }`     | `Unknown` |

Without a schema, no valid concrete entity can contain one of these markers, so reading them as attribute states cannot reinterpret any existing data.
With a schema, there is one exception.
If the declared type is a record with an attribute named `__extn`, schema-based parsing reads the object as a record, so a concrete entity can contain an object with exactly the form of a marker.
A marker at such a position is therefore rejected as ambiguous rather than read as a state, and serializing a partial entity that would produce one is an error.

```json
{
  "uid": { "type": "User", "id": "Alice" },
  "attrs": {
    "name": "Alice",
    "nickname": { "__extn": { "fn": "partial", "arg": "absent" } },
    "meta": {
      "a": 1,
      "b": { "__extn": { "fn": "partial", "arg": "present" } }
    }
  },
  "parents": [],
  "tags": {
    "team": "red",
    "clearance": { "__extn": { "fn": "partial", "arg": "present" } }
  }
}
```

Both `attrs` and `tags` are optional as before.

A request's `context` gets the same treatment, with the same table and the same markers, so no new keys are needed in any request format. For example, in the CLI's request JSON format:

```json
{
  "principal_type": "User",
  "principal_eid": "alice",
  "action": "Action::\"view\"",
  "resource_type": "Document",
  "resource_eid": "plan",
  "context": {
    "level": 5,
    "mfa": { "__extn": { "fn": "partial", "arg": "absent" } }
  }
}
```

The following are errors:

- A `partial` marker whose `arg` is not one of `"present"`, `"absent"`, or `"unknown"`.
- A `partial` marker for a key the schema does not declare at that position.
- A `partial` marker for a key whose declared type is a record with an `__extn` attribute.
- A `partial` marker anywhere other than directly as the value of an attribute, tag, context field, or record field, e.g., as a set element or as the argument to another extension function. Such a marker would be parsed as an ordinary extension escape and rejected because `partial` is not an extension function.

#### Backward compatibility

Since `partial` is not an extension function, existing entity and partial entity JSON documents can be interpreted as a compatible partial entity written in the new JSON format.
The exception is a document containing a value with the form of a marker where the declared type is a record with an `__extn` attribute, which is rejected.
The integration is only "compatible" and not identical because we interpret any optional attribute or tag that isn't explicitly specified as unknown rather than absent.
Required and undeclared attributes are still determined by the schema.
This is a sound interpretation because we assume nothing about the missing information, but it does mean that an optional attribute must be explicitly marked absent to fully evaluate a `has` expression on that attribute to a value.

## Drawbacks

This RFC reserves `partial` as an extension function name, even though it is not an extension function and cannot be called in policies.

Any consumer of partial entity JSON other than the partial entity parser must recognize the markers to avoid mistaking them for extension values.
A consumer that does not recognize them will reject the data rather than silently misinterpret it, since `partial` is not a valid extension function.

## Alternatives

An alternative JSON representation could use a parallel `knowledge` map.
This would leave `attrs` and `tags` as ordinary Cedar values and add a new `knowledge` key alongside them, holding a tree that parallels `attrs` and `tags` and states `"present"` or `"absent"` for individual keys:

```json
{
  "uid": { "type": "User", "id": "Alice" },
  "attrs": { "name": "Alice", "meta": { "a": 1 } },
  "parents": [],
  "knowledge": { "attrs": { "nickname": "absent", "meta": { "b": "present" } } }
}
```

This is also sound, and has the advantage that `attrs` remains a plain Cedar value that tools can read without understanding partial entities.
We prefer markers inside `attrs` for these reasons:

- A single field needs to be described in two places (in `attrs`, and again in `knowledge`), which may be harder to read and write.
- A key can be given both a value in `attrs` and a state in `knowledge`, so we need to detect contradictory or redundant information.
- A consumer that does not understand partial entities may ignore the unrecognized `knowledge` key and treat attributes it marks `"present"` as absent, which is unsound. An unrecognized in-band marker is instead more likely to be rejected.

We could also do nothing and direct users to the [fresh-entity-type workaround](0095-type-aware-partial-evaluation.md#contingent-authorization-with-entity-based-unknown-values).
