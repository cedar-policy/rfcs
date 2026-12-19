# Partial Validation

## Related issues and PRs

- Reference Issues: [RFC 116](https://github.com/cedar-policy/rfcs/blob/main/text/0116-entity-validation-schema-fragments.md),
[RFC 118](https://github.com/cedar-policy/rfcs/pull/118)
- Implementation PR(s): (leave this empty)

## Timeline

- Started: 2026-12-14
- Accepted: TBD
- Stabilized: TBD

## Summary

This RFC proposes a stricter policy validation that works on a partial schema and supports type-aware partial evaluation (TPE). Validation in this mode remains sound after schema linking, so a policy that passes validation against a partial schema also passes against every completion of it.

We propose adding the following APIs.

1. `validate_for_req`: takes a partial schema, a policy, and a request type, and returns a validation result. Because the request type is given, this API does not compute the request environments from the schema and does not type check the policy against every request type, so it is faster when the request type is known. It is a simple extension of the existing validation.
2. `partial_validate_for_req`: takes a partial schema, a policy, and a request type, and returns a validation result. If it succeeds, then `validate_for_req` succeeds for the same policy and request type against _every_ completion of this partial schema.
3. `partial_validate`: takes a partial schema and a policy, and returns a validation result. It computes the request environments and runs `partial_validate_for_req` for each request type.

## Basic example

<!-- TODO: Replace this comment with a small, self-contained example. Instructions:
  1. Start from the `Document`/`User` schema in RFC 116, where `User` is declared `external`.
  2. Write a policy that is valid against the partial schema, for example one that only
     compares `resource.owner == principal`. Show the call to `partial_validate_for_req`
     with the request type (`User`, `Action::"view"`, `Document`) and the result (success).
  3. Link a complete definition of `User` and show that `validate_for_req` also succeeds
     for the same policy and request type.
  4. Write a second policy that `partial_validate_for_req` rejects, for example one that
     reads `principal.department`, which is unknown while `User` is external. Show the
     returned error, and explain that a completion of `User` without `department` would
     make the policy invalid.
  5. Keep the example under about 30 lines. Show it in Cedar schema syntax and in
     pseudo-Rust API calls. -->

## Motivation

The high-level goal is to let users update a schema safely, either by linking (RFC 116) or by slicing (RFC 118). Specifically, the results of this new validation, and of TPE that uses it, are preserved after linking and slicing.

This has three practical benefits.

1. Applications with a large schema can validate policies soundly without loading the whole schema.
2. In decentralized applications, validation can be sound and modular, for example on the schema fragments that are local to a principal.
3. Users who want to update their schema can do so with the existing linking feature, and use this validation to confirm that the update is safe.

<!-- TODO: For each of the three benefits above, add a concrete scenario and the sequence of
     API calls that realizes it. Instructions:
  - Benefit 1: describe an application whose schema is too large to load for every
    request (give an approximate size if you have one). Show: load only the fragments
    needed for the request type, call `partial_validate_for_req`, then evaluate.
  - Benefit 2: describe a multi-team or multi-tenant setting where each team owns one
    fragment. Show a team validating its own policies against its fragment plus
    `external` declarations of the other teams' types.
  - Benefit 3: describe a schema change (for example, a new attribute on `User`). Show:
    validate existing policies against the partial schema before linking, link the new
    definition, and explain why no re-validation is needed.
  Aim for 3-6 sentences per scenario. -->

## Detailed design

The main design question is how `partial_validate_for_req` should behave. We require it to satisfy the following three properties.

1. **Soundness**: if a policy is valid for a request environment of a partial schema, then it is valid for that request environment against completions of this partial schema.
2. **Completeness**: if a policy is valid for a request environment in every complete link of a partial schema, then it is valid for that request environment against the partial schema. Equivalently, if a policy is not valid for a request environment of a partial schema, then some completion of the partial schema also makes the policy invalid.
3. **Agreement**: if a complete schema is used, then a policy accepted by `partial_validate_for_req` for a request environment of the schema is also accepted by `validate_for_req`.

<!-- TODO: Confirm that "Agreement" should be an equivalence (both directions). The original
     draft only stated one direction (partial_validate_for_req success implies
     validate_for_req success). Decide which one you intend, and fix the wording above. -->

Below we show examples of how `partial_validate_for_req` differs from `validate_for_req`.

<!-- TODO: Add 3-5 examples, each with a schema, a policy, and the result of both APIs.
     Instructions: cover at least these cases.
  - A policy that both APIs accept (for example, it only compares entity references).
  - A policy that `validate_for_req` accepts on the complete schema but
    `partial_validate_for_req` rejects on the partial schema, because it depends on an
    attribute of an `external` type.
  - A policy involving `in` or `is` on an `external` type, showing how unknown ancestors
    are handled (see the ancestor rules in RFC 116).
  - A policy whose result depends on the type of an attribute that links later, to show
    why completeness holds.
  For each example, state the reason in one sentence. -->

## Drawbacks

<!-- TODO: Expand this section. Instructions: address each question below in 1-3 sentences.
  - Implementation cost: estimate the code size and complexity of the new type-checking mode
    and of the three APIs.
  - Integration: describe how this interacts with RFC 116 (linking), RFC 118 (slicing),
    and RFC 95 (TPE), and with the formal model in cedar-spec.
  - Migration: state whether this is a breaking change. As proposed it adds APIs only, so
    existing applications should be unaffected; confirm this.
-->

- This is yet another, stricter validation, and users must choose between it and the existing one.
- It adds three public APIs that must be maintained.

## Alternatives

<!-- TODO: List the alternatives you considered and why you did not choose them.
     Instructions: include at least these.
  - Do nothing: users must load the complete schema before validating.
  - Re-validate after every link, instead of validating once against the partial schema.
  - A weaker validation that is sound only for a subset of policies (for example, policies
    that do not read attributes of `external` types).
  For each alternative, give its main benefit and the reason it is insufficient. -->
