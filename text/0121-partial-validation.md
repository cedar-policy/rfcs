# Open-World Validation

## Related issues and PRs

- Reference Issues: [RFC 116](https://github.com/cedar-policy/rfcs/blob/main/text/0116-entity-validation-schema-fragments.md),
[RFC 118](https://github.com/cedar-policy/rfcs/pull/118), [RFC 95](https://github.com/cedar-policy/rfcs/blob/main/text/0095-type-aware-partial-evaluation.md)
- Formal model: [cedar-spec#1121](https://github.com/cedar-policy/cedar-spec/pull/1121) (`validate_for_req`), ...
- Implementation PR(s): (leave this empty)

## Timeline

- Started: 2026-12-14
- Accepted: TBD
- Stabilized: TBD

## Summary

This RFC proposes validating policies against a partial schema, a schema that may contain `external` declarations ([RFC 116](https://github.com/cedar-policy/rfcs/blob/main/text/0116-entity-validation-schema-fragments.md)). 
This RFC also proposes adding a validation API for any fixed request type.
A policy passes against a partial schema for a request environment (a principal type, an action and a resource type) exactly when it passes for that request environment against every complete schema that the partial schema links into. An application can therefore validate policies with only the schema fragments it has loaded, and the result holds whatever the other fragments define.

We propose three APIs:

1. `validate_for_req` validates policies for one request environment of a complete schema. It is today's validation, restricted to that request environment.
2. `partial_validate_for_req` validates policies for one request environment of a partial schema, with the guarantee above.
3. `partial_validate` runs `partial_validate_for_req` for every request environment of a partial schema.

The guarantee needs one sound relaxation of the existing validation to match exactly with the type system from the Cedar paper: every expression of type `False` gets arbitrary capability. With this change, the existing validation becomes strictly stricter than the new validation policy. 

## Basic example

The schema of RFC 116, with an action added, declares `User` external:

```cedarschema
external entity User;
entity Document { owner: User };
action view appliesTo { principal: User, resource: Document };
```

This policy passes against the partial schema for the request environment (`User`, `Action::"view"`, `Document`):

```cedar
permit (principal, action == Action::"view", resource)
when { resource.owner == principal };
```

So it also passes against every complete schema that links the partial schema with a definition of `User`, such as `entity User { department: String };`:

```rust
let env = RequestEnv::new(user, view, document);
Validator::new(partial.clone()).partial_validate_for_req(&policies, &env); // passes
let complete = Schema::schema_link([partial, user_definition])?;
Validator::new(complete).validate_for_req(&policies, &env);                // passes
```

This policy fails against the partial schema, because `User` may not have a `department` attribute:

```cedar
permit (principal, action == Action::"view", resource)
when { principal.department == "Sales" };
```

It passes against the complete schema above, but it fails against the complete schema that links the definition `entity User;` instead. Checking `principal has department` first does not help. A definition of `User` can give `department` the type `Long`, and comparing a `Long` with a string is a type error.

## Motivation

RFC 116 validates requests and entities against a partial schema, but not policies. It leaves policy validation as a possible extension and notes that the soundness of such validation is not obvious. So an application must still load its complete schema to validate a policy. This RFC removes that need, and keeps validation sound: a policy that passes against a partial schema passes against every schema that the partial schema links into. Three situations need this.

**Large schemas.** Some schemas are too large to parse for every request. RFC 118 measures 340 ms to parse a 353 KB schema with 2,022 actions and extract its action entities. It cuts such a schema down to the closure of one action: a partial schema with the action, its ancestor actions, and declarations of the entity types they mention, `external` unless enumerated. Linking a closure with the rest of the schema gives back the full schema. So an application can load only the closure of a request's action, check its policies with `partial_validate_for_req`, and then authorize the request as RFC 118 describes. Policies that pass also pass against the full schema, which the application doesn't parse at request time.

**Separately owned schemas.** When teams own different schema fragments, each team can validate its policies against its own fragment, with `external` declarations of the types that other teams own. The documents team, for example, defines `Document` and `view` and declares `User` external. Its policies that pass keep passing with every definition of `User` that the identity team links in. Neither team needs the other's fragment to validate its policies.

**Schema changes.** Currently, an application needs to revalidate its policies whenever its schema changes, because validation holds only for the schema it ran against. 
This new validation allows application validate its old complete schema update to new schmema by linking and then be assured that the new schema validates existing policies without rerunning the validation.

## Detailed design

A *completion* of a partial schema `P` is a complete schema that RFC 116 linking produces from `P` and other schemas. The request environments of a schema come from the `appliesTo` of its defined actions. An external action has none, because the partial schema doesn't know what it applies to.

### API

```rust
impl Validator {
    /// Validate `policies` for `env`, a request environment of this
    /// validator's schema. The schema must be complete.
    pub fn validate_for_req(&self, policies: &PolicySet, env: &RequestEnv) -> ValidationResult;

    /// Validate `policies` for `env`, a request environment of this
    /// validator's schema, which may be partial.
    pub fn partial_validate_for_req(&self, policies: &PolicySet, env: &RequestEnv) -> ValidationResult;

    /// Run `partial_validate_for_req` for every request environment of this
    /// validator's schema.
    pub fn partial_validate(&self, policies: &PolicySet) -> ValidationResult;
}
```

All first uses existing validation, and the other two APIs validate in strict mode. `validate_for_req` reports an error if the schema is partial, and both `_for_req` functions report one if `env` is not a request environment of the schema. Unlike `validate`, none of them reports a policy that is `False` in every request environment. The `_for_req` functions see only one request environment, and a link can give the schema of `partial_validate` new request environments in which the policy can be true. For the same reason, the result of `partial_validate` covers only the request environments of the partial schema, and a completion can have more.

### Properties

`partial_validate_for_req` has three major properties for well-formed schemas:

1. **Soundness.** If a policy passes `partial_validate_for_req` for a request environment of `P`, it passes for that request environment against every schema that `P` links into. 
2. **Completeness.** If a policy passes `validate_for_req` for a request environment against every completion of `P`, it passes `partial_validate_for_req` against `P`. Equivalently, if `partial_validate_for_req` rejects a policy, some completion of `P` makes it invalid.
3. **Agreement.** If `partial_validate_for_req` accepts a policy for a request environment of a complete schema, `validate_for_req` accepts it too.

Agreement holds in only one direction. A complete schema can still be linked, for example with new actions, and `partial_validate_for_req` takes such links into account. Take this complete schema:

```cedarschema
entity User;
entity Document;
action view appliesTo { principal: User, resource: Document, context: { via: Action } };
namespace Admin { action all; }
```

`validate_for_req` accepts a policy with the condition `context.via in Admin::Action::"all" && resource.secret`. No `Action` is in `Admin::Action::"all"`, so the `in` has type `False`, and `&&` doesn't typecheck `resource.secret`. `partial_validate_for_req` rejects the policy, because linking a schema with `action edit in [Admin::Action::"all"];` gives a completion against which `validate_for_req` rejects it. By soundness and completeness, `partial_validate_for_req` on a complete schema accepts exactly the policies that `validate_for_req` accepts against every completion.

### Typing against a partial schema

`partial_validate_for_req` typechecks a policy as `validate_for_req` does, with three changes. They are the places where a completion can change the result of a typing rule. In each, the new rule concludes exactly what every completion agrees on.

**Attributes and tags of external types.** A completion can give an external entity type `E` any attributes, of any types, and any tags. So partial validation treats every attribute `f` of `E` as optional, with a type ⟨E.f⟩ that only a completion determines. As for any optional attribute, `e has f` is never `False`, and reading `e.f` requires a preceding `e has f`. Where two types must agree, as for `==`, `.contains`, the elements of a set and the branches of an `if`, ⟨E.f⟩ agrees only with itself. An operation that needs a particular type, such as arithmetic or reading an attribute, rejects a value of type ⟨E.f⟩, because some completion gives ⟨E.f⟩ a different type. Tags work the same way, with a type ⟨E.tags⟩.

**`in` from an external type.** Today `e₁ in e₂` has type `False` when the type `E₂` of `e₂` is neither the type `E₁` of `e₁` nor an ancestor type of it. A completion can give an external `E₁` new ancestors, and then every entity type below `E₁` gets them too. RFC 116 doesn't let linking add ancestors to an entity type that the partial schema defines. So partial validation types the `in` as `False` exactly when `E₂` is an action type, or some entity type that `P` defines has `E₁` but not `E₂` among its ancestors. The same holds when `e₂` is a set of entities of type `E₂`.

**`in` between action types.** A link can add an action of type `E₁` inside an action of any other action type `E₂`. So partial validation types `e₁ in e₂` as `Bool` whenever `E₁` and `E₂` are different action types, unless both sides are action literals. Today's validation types it `False` unless some action of type `E₁` is already in an action of type `E₂`. An action literal `in` an action literal, or in a set of them, is typed as today: linking keeps every action's ancestors, so the action hierarchy still decides the result.

Every other rule is today's. The table shows the results of `partial_validate_for_req` against this partial schema:

```cedarschema
external entity Team;
external entity User;
entity Document { owner: User };
action view appliesTo { principal: User, resource: Document };
```

Each row is the condition of `permit (principal, action == Action::"view", resource) when { ... };`.

| Condition | Result | Reason |
|---|---|---|
| `resource.owner == principal` | passes | `owner` belongs to the defined type `Document`, so every completion types it as the partial schema does |
| `principal has name && principal.name == principal.name` | passes | Both sides have type ⟨User.name⟩, so every completion gives them the same type |
| `principal has name && principal.name == "x"` | fails | A completion with `entity User { name: Long };` makes the comparison a type error |
| `principal in Team::"admins" && resource.secret` | fails | A completion with `entity User in [Team];` gives the `in` type `Bool`, so `resource.secret` is typechecked, and `Document` has no `secret` |
| The same, with `entity Folder in [User];` added to the schema | passes | No completion puts `User` in `Team`, because that would add `Team` to the ancestors of the defined `Folder`. So the `in` has type `False`, and `&&` doesn't typecheck `resource.secret` |

### Change to today's validation: `False` has every capability

The capabilities of a boolean expression are the attributes and tags that are safe to read when the expression is true. For example, `resource has owner` has the capability `resource.owner`. Today the literal `false`, like most expressions of type `False`, has no capabilities. An `if` whose guard has type `Bool` keeps only the capabilities that both branches have, so a `False` branch makes it lose the other branch's capabilities. With `Document { owner?: User }` and a boolean context attribute `flag`, today's validation rejects this condition, although it cannot cause an error:

```cedar
(if context.flag then false else resource has owner) && resource.owner == principal
```

An expression of type `False` is never true, so every capability is safe whenever it is true. We propose that every expression of type `False` has every capability. The `if` above then keeps the capability `resource.owner` of its `else` branch, and the condition passes. `||` already treats a `False` operand this way: `false || e` keeps the capabilities of `e`.

Partial validation needs this change to be sound. Without it, a completion that gives an expression type `False` instead of `Bool` can lose capabilities. With `User` external, partial validation accepts this condition, because `principal has f` has type `Bool`:

```cedar
(if context.flag then principal has f && resource has owner else resource has owner)
  && resource.owner == principal
```

In the completion with `entity User;`, `principal has f` has type `False`. Without the change, the `if` loses `resource.owner`, and validation rejects the condition.

The change only adds capabilities, and more capabilities never make a policy fail. So validation still accepts every policy that it accepts today.

### Formal model

The Lean model specifies `validate_for_req` ([cedar-spec#1121](https://github.com/cedar-policy/cedar-spec/pull/1121)) and `partial_validate_for_req`, and proves soundness, completeness and agreement. The partial typechecker is today's typechecker with the three changes above. The Lean model and proofs for partial validation and for the change to `False` will be submitted to cedar-spec with the implementation.

## Drawbacks

- **Another validation.** On a complete schema, `partial_validate_for_req` rejects some policies that `validate_for_req` accepts. An application must choose which guarantee it needs: validity against one complete schema, or against every schema that a partial schema links into.
- **Cost.** In the Lean model, the partial typechecker is a 474-line variant of today's 450-line typechecker, and the proofs of its properties have about 6,900 lines. The Rust validator needs the same variant of its typechecker, the three APIs and the change to `False`, and they must be maintained.
- **Integration.** Partial validation builds on RFC 116 linking, and its `in` rule relies on RFC 116 not letting linking add ancestors to a defined entity type. A closure schema of RFC 118 is a partial schema, so partial validation applies to it. Against a closure, partial validation rejects a policy that names an action outside the closure, because some completion of the closure does not declare that action. Type-aware partial evaluation (RFC 95) and symbolic analysis still need a complete schema. A policy that passes `partial_validate_for_req` typechecks against every completion, so they can use any completion.

## Alternatives

- **Do nothing.** Applications load their complete schema before validating policies. This needs no new code, but large schemas must be parsed in full, each team needs every other team's fragment, and every schema change requires revalidation.
- **Revalidate after linking.** Applications validate only complete schemas, and revalidate each time linking produces one. This needs no new typechecking, but it gives no result until the schema is complete, and the result holds only for that completion.
- **Simpler rules.** Partial validation could reject every read of an attribute or tag of an external type, and type every `in` from an external type as `Bool`. These rules are sound and simpler, but not complete: they reject the second and the fifth policies in the table above, which every completion accepts. Without completeness, a rejection doesn't mean that some completion rejects the policy, so users can't tell a policy error from an imprecise check.
- **Extend `ValidationMode::Partial`.** Cedar's experimental `ValidationMode::Partial` accepts an incomplete schema, but it gives no formal guarantees: policies that pass it may contain type errors. Making it sound would change its behavior for its current users. Separate APIs keep the two apart.

## Unresolved questions

- **Names.** `partial_validate` and `partial_validate_for_req` are easy to confuse with the experimental `ValidationMode::Partial`. Should the new APIs have other names, or replace that mode?
