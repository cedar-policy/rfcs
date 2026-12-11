# Cedar Compiled Policies

## Related issues and PRs

- Reference Issues: (none)
- Implementation PR(s): (leave this empty)

## Timeline

- Started: 2026-12-11
- Accepted: TBD
- Stabilized: TBD

## Summary

This RFC proposes `cedarc`, a compiler from a validated Cedar schema and policy set to a compiled schema and a compiled policy set, and `cedarx`, a virtual machine that runs the compiled policy set on validated entities and requests. The compiled policy set is custom bytecode, and we propose to write our own runtime for it, instead of compiling to an existing format such as WebAssembly or LLVM. We design the compiler and the VM so that we can prove that compiling and then running returns the response of `isAuthorized` in the Lean specification.

This proposal does not change the Cedar language or the evaluator. It is for users who validate their policies and are willing to compile them offline, and who want faster authorization with less memory, and a small runtime.

## Basic example

Consider this schema, in `schema.cedarschema`:

```
entity User;
entity Photo { owner: User, private: Bool };

action view appliesTo {
  principal: [User],
  resource: [Photo],
  context: { authenticated: Bool }
};
```

and these policies, in `policy.cedar`:

```
// Owners can view their photos.
permit (principal, action == Action::"view", resource)
when { resource.owner == principal };

// Nothing without authentication.
forbid (principal, action, resource)
unless { context.authenticated };
```

### Compilation

`cedarc` compiles the policies and the schema into two files. The first, `policy.cepa`, is the compiled policy set. The second, `schema.cesc`, is the compiled schema. `cedarx` uses it to check entities and requests; the runtime never reads the original Cedar schema or the policies.

```
$ cedarc compile --full --policies policy.cedar --schema schema.cedarschema --emit-schema schema.cesc policy.cepa
```

The compiled policy set is a custom Cedar bytecode that `cedarx` can execute. While this RFC does not aim to propose a particular format, it explicitly proposes to use some custom format (as opposed to WASM) and implement our own runtime, so that we have full control over the semantics and what we can prove.

The program for the policy set above could look like:

```
 0  trybeg 8              ; on a Cedar error, jump to 8
 1  ldvar_ resource
 2  getatr "owner" @0     ; resource.owner
 3  ldvar_ principal
 4  eqcell                ; ==
 5  setres 0              ; slot 0 := 1 if true, 0 if false
 6  tryend
 7  jmpalw 9              ; jump to 9 (hop over error setter)
 8  seterr 0              ; slot 0 := the status of the error just caught
 9  ldvar_ context
10  getatr "authenticated" @0
11  notbol                ; unless - negate the bool on the stack
12  setres 1              ; set slot 1, the forbid policy status
13  haltpg
```

When the program halts, slot `i` holds `1` if policy `i` is satisfied, `0` if it is not, and a code for the error if its evaluation failed. The runtime reads the response off the slots: the decision, and the determining and erroring policies. The `action == Action::"view"` condition of the first policy has no instruction, since `view` is the only action in this schema and the condition holds in every request environment. Because the schema is an input of the compiler, many optimizations can be made at compile time.

### Execution

A Rust program loads the two files with the `cedarx` library and authorizes requests:

```rust
let schema = CompiledSchema::from_bytes(&fs::read("schema.cesc")?)?.into_shared();
let set: PolicySet = PolicySet::from_bytes(&schema, &fs::read("policy.cepa")?)?;
let store = Store::from_json(&schema, &fs::read_to_string("entities.json")?)?;

let request = Request {
    principal: EntityUid::parse_type("User", "alice"),
    action: EntityUid::parse_type("Action", "view"),
    resource: EntityUid::parse_type("Photo", "beach.jpg"),
    context: BTreeMap::from([("authenticated".to_string(), Value::Bool(true))]),
};

let mut session = Session::new(&set, &store);
let response = session.is_authorized(&request)?;
assert_eq!(response.decision, Decision::Allow);
```

Because the validity of the policy set holds only for the schema it was compiled with, `PolicySet::from_bytes` rejects a policy set and a compiled schema that were compiled from different schemas, and then `Store::from_json` and `Session::is_authorized` reject entities and requests that do not conform to that exact schema.

## Motivation

This RFC proposes a compiler and a VM for Cedar users who validate their policies and are willing to compile them offline. The compiler takes a validated schema and policy set and produces a program. The VM runs that program on validated entities and requests. Users who accept the offline step get faster authorization that uses less memory, with outcomes that are proved equivalent to the Lean specification, and a runtime that is small.

**Speed and memory.** A compiler can resolve ahead of time many of the checks and choices that an evaluator makes on every request. With the schema as an input, it can drop conditions that hold in every request environment, remove policies that can never apply, and index the policies by the entities they mention. The evaluator receives policies and entities with no prior information, so these checks and choices are made at each request, while it walks the AST and allocates. On our 74 benchmark cases, `cedar-policy` 4.15 makes a median of 146 allocations per request, 26.9 KB in total. With the decisions made at compile time, our prototype authorizes a request a median of 35.8× faster (from 10.3× to 950×, on one machine), and makes no allocations per request when the caller reuses the response. After loading, the prototype's memory use only grows by at most 1.14 KB, on the first request.

**Proof.** A bug in a compiler that uses the schema to remove checks and policies can change an authorization decision, so we want to prove there is none. For valid inputs, we want to prove that compiling and then running returns the response of `isAuthorized` in the Lean specification. Since we choose the bytecode and the runtime, we can *choose representations* that make this proof tractable, as the detailed design describes.

**A small runtime.** By splitting the policy evaluation work between a compiler and a runtime, we allow the runtime itself to be minimal. Parsing, validating and compiling a policy set needs the parser, the validator and the schema; `cedarc` does this once, offline. It is a large library and depends on `cedar-policy`. At authorization time, a client only needs the `cedarx` kernel (the core verified implementation in Rust). The prototype is `no_std` and has a single dependency (transitively), a 1.4k-line crate that parses the extension types. It can be implemented in about 17k lines, including Verus annotations and proofs of safety.

## Detailed design

`cedarc` runs offline and `cedarx` runs at authorization time. They are connected by two files, the compiled policy set (`.cepa`) and the compiled schema (`.cesc`). This section describes the compiler and its API, the bytecode, the runtime and its API, and then how we design both for the proof and the theorems we want to prove.

### The compiler

`cedarc` takes a schema and a policy set, and compiles in five phases. Each phase reads only the output of the previous phase.

**Typing.** The compiler types every policy against the schema. It checks that the schema is well-formed, and that the policies validate against the schema. The typechecker of the compiler annotates the policies with typing judgments that represent all types the sub-expressions can take in the different request environments (as opposed to a typing judgment per request environment). This allows making local typing judgments and transformations in the following phases.
The compiler accepts every policy set that the Cedar validator accepts.

**Planning.** The compiler produces a plan: which policies are evaluated for a request, in which order and under which conditions. The plan tests the action, the entity types and the entity UIDs of the request first, so that only the policies that can apply to a request are evaluated. The compiler drops the policies that cannot apply in any environment. In the decision-only programs below, the plan also orders the policies so that the program can stop as soon as the decision is known. The result is structured code: conditionals, error handlers and sequences, with Cedar expressions at the leaves.

**Assembling.** The compiler lowers the structured code to instructions. Conditionals become forward jumps, and error handlers become the handler instructions of the bytecode.

**Expressions.** The compiler compiles each Cedar expression at a leaf to the instructions of its operators, one instruction per operator. The types are used here, for example to hint the position of an attribute in a record, and repeated subexpressions are evaluated once and shared.

**Encoding.** The compiler encodes the program with its metadata into the `.cepa` file. It also compiles the schema into the `.cesc` file, which holds what the runtime needs to check entities and requests.

The input policies and schema can be in Cedar text, JSON or protobuf, and `cedarc` takes the format from the file extension. The compiler has three commands:

```
cedarc compile (--full | --decision) --policies <file> --schema <file> [--links <links.json>]
               [--emit-schema <output.cesc>] <output.cepa>
cedarc schema --schema <file> <output.cesc>
cedarc --relink [--remove <id>]... <input.cepa> <schema.cesc> <links.pb> <output.cepa>
```

`--full` compiles a program whose result is Cedar's whole response: the decision, the determining policies and the erroring policies. We can also compile programs that specialize to returning only the decision, with `--decision`, which can skip the evaluation of policies once the decision is known. `cedarc schema` writes the compiled schema alone, and `--emit-schema` writes it along with the policy set. A policy set with templates compiles once, and `--relink` adds or removes the links of the templates in a compiled policy set without compiling the policies again. The same functions are in a Rust library, `cedarc::compile(&policy_set, &schema, Kind::Full)`. The compiler fails with a message if the schema is not well formed, or if a policy does not validate.

### The bytecode

A program is an array of instructions, a table of literals (strings, entity UIDs and IP addresses) and a number of result slots. The instructions run on a stack of Cedar values. We do not fix an instruction set in this RFC, but the format should have the following features.

**One instruction per operator.** Each Cedar operator and each extension function corresponds to one instruction, and its semantics is exactly the function of that operator in the Lean specification. This makes proving equivalence easier, as we can focus on atomic proofs, while still allowing for optimizations. The program does not have policies, types or the schema. It refers to a policy by its position only.

**Termination.** All jumps go forward. An instruction runs at most once in a run, so a program terminates, and runs in a number of steps that is linear in its length. The program loader must check that every jump goes forward to a valid instruction, so a malformed file cannot make the VM loop or crash.

**Error handlers.** The compiler wraps the evaluation of each policy in a handler. When an error occurs, the VM drops the stack to the height of the handler and continues at the handler's target, which records the error. This allows matching Cedar's semantics on errors in policies. The program can only error on missing entities or tags and overflows.

**Result slots.** The slots are bytes, all `0` at the start of a run. In a full program, slot `i` holds the status of policy `i` when the program halts: `0` if it is not satisfied, `1` if it is, and a code for the error if its evaluation failed. The runtime builds the response from the slots and the effect of each policy.

**Metadata for safe execution.** The `.cepa` file starts with a magic number and a format version, so that a runtime can reject incompatible versions. The metadata has a schema id, the hash of the compiled schema. This allows the runtime to reject a policy set and a compiled schema with different ids, so a program cannot run with entity and request checks from another schema. The file also lists the ids and the effects of the policies. We leave room for backwards compatible optimizations by adding non-critical data sections that can be ignored by older runtimes, and critical sections are clearly marked.

### The runtime

`cedarx` loads the compiled schema and the compiled policy set, builds a store of entities, and authorizes requests:

```rust
CompiledSchema::from_bytes(&[u8]) -> Result<CompiledSchema, _>                            // the .cesc file
PolicySet::from_bytes(&CompiledSchema, &[u8]) -> Result<PolicySet, LoadError>             // the .cepa file
Store::from_json(&CompiledSchema, &str) -> Result<Store, SchemaError>                     // also Store::from_protobuf
Session::new(&PolicySet, &Store) -> Session
Session::is_authorized(&mut self, &Request) -> Result<Response, AuthzError>
Session::is_authorized_into(&mut self, &Request, &mut Response) -> Result<(), AuthzError> // no-alloc form
Response::determining_ids(&self, &PolicySet), Response::erroring_ids(&self, &PolicySet)
PolicySet::reload(&mut self, &[u8]) -> Result<(), LoadError>
```

`PolicySet::from_bytes` checks the file before it runs anything. It rejects a program whose jump targets, stack heights or literals are not valid, and a policy set and a compiled schema that were compiled from different schemas. `Store::from_json` checks the entities against the compiled schema, once, and `Session::is_authorized` checks each request against it before it runs the program. These checks are the validation of the inputs on which the theorems depend. The errors are `SchemaError`, when the entities or the request do not conform to the schema, and `AuthzError`, which also holds the failures of the VM. These are `Fault`, an operand of the wrong type, and `OutOfMemory`. The theorems below imply that a conforming input never faults.

`CompiledSchema`, `PolicySet` and `Store` are immutable, and can be shared between threads. Each thread needs its own `Session` with its buffers. `is_authorized_into` writes the response into a reusable buffer, and does not allocate after the first request. A compiled policy set of the decision kind loads as a `PolicySet<kind::DecisionProgram>`, which has `decide` and no `is_authorized`.

### Design for the proof

We design the compiler and the runtime so that each part can be proved on its own. Each phase of the compiler produces a representation that has a semantics, and we prove each phase against the semantics of its output, so that every proof is between two adjacent representations. Control flow only appears in the proof of the assembler, and Cedar's semantics of operators only in the proof of expressions, so a change to one phase does not change the proofs of the others. The meaning of an instruction is the function of a Cedar operator in the specification, and the typing uses the soundness of Cedar's type checker, so that the later phases never deal with ill-typed values.

We write the compiler and the VM twice: as a model in Lean, and as an implementation in Rust. The Lean model is the most readable version of the design, it is executable, and it has the theorems below. The Rust implementation is what users run, and we write its kernel in a subset of Rust that Verus and Aeneas accept. Verus verifies Rust programs, and we use it to show that the kernel has no panics or overflows and that it terminates. Aeneas translates Rust to Lean, and we use it to prove that the kernel is equivalent to the Lean model. The code around the kernel, such as reading input files, is outside the proofs.

### Theorems

We want to prove three theorems. The first two assume that the request and the entities conform to a request environment of the schema, that the sets and maps of the inputs are sorted and without duplicates (as the Cedar specification builds them), and that the ancestors of an entity are transitively closed, which is how Cedar's entity stores are built.

1. `authorization_correct`. Let `ps` be a policy set that the compiler accepts for a schema, in full mode. For every request and entities that satisfy the assumptions, running the program in the Lean VM returns the response of `isAuthorized` of the Lean specification (the decision, the determining policies and the erroring policies), or fails with `OutOfMemory`. `decision_correct` states the same for the decision program, and its result is the decision.
2. `end_to_end`. The same statement for the Rust kernel, when it loads the bytes of the `.cepa` file that the compiler writes.
3. `validated_compiles`. The compiler accepts every policy set that the Cedar validator accepts, with a well-formed schema. Without this theorem, a compiler that rejects every policy set would satisfy the first two.

## Drawbacks

The main drawback is that this proposal adds yet another Cedar authorizer that we need to maintain with a new format, but we should also highlight again the usage restrictions of this authorizer.

**One more authorizer.** Cedar already has the Lean specification, the Rust evaluator and a Go implementation. Every change to the language now also needs a new case in the compiler, and maybe a new instruction with its semantics. A bug in the specification would need to be fixed in one more place, so its blast radius grows. The end-to-end proofs mitigate this: if the semantics in the specification change, the proofs stop building until the compiler and the VM follow, so the implementations cannot drift apart without us noticing. The proofs have a cost too: someone has to repair them after each change, and Lean, Aeneas and Verus have to keep working.

**An offline step.** Users have to compile their policies, and compile again when the schema or the policies change. The compiled policy set and the compiled schema have to match. Policies that do not validate cannot be compiled. The VM rejects entities and requests that do not conform to the schema, and the evaluator accepts them.

**A new format.** The compiled program is a new format. We have to version it, and a runtime has to keep reading older versions.

## Alternatives

### Prove and optimize the evaluator

We could keep the evaluator as the only authorizer, prove it correct with respect to the Lean specification, and make it faster. We think the proof is possible, and that the evaluator can be made faster. We don't think it would reach the speed of a compiled program, for two reasons. First, the evaluator takes policies and entities as they come, so it has no phase in which to use global information from the schema and the policy set. If we add that phase, by rewriting the policies before evaluation, we have written a compiler. Second, the evaluator walks a tree and returns the value of each node to its parent, while a linear program evaluates with a stack whose size is fixed for each program and reused between requests.

The proof is also harder. The evaluator is written in general Rust, and not in the subset that Aeneas translates to Lean, so we would prove a model of it, or rewrite it first. Every cache or index we add to make it faster becomes code that we have to prove. In the compiler, the same optimizations are transformations that we prove once against the semantics of the instructions, and the VM and its proof do not change.

### Compiling to existing formats

We could alternatively only write the compiler and not the runtime if we compiled to an existing executable format. The main drawbacks of those alternatives are trust (lack of proofs) and how lightweight the runtime is.

**WebAssembly.** We could compile policies to WebAssembly and run them with an existing runtime. To prove equivalence with the specification, we would need a formal semantics of WebAssembly and a proof that the chosen runtime implements it. Cedar values are not WebAssembly values either. We would still have to write their representation in linear memory and the functions on them (record lookups, set operations, entity hierarchy queries), which is most of what our VM does.

The runtime is also larger. Compilation is offline in both designs, so we only compare runtimes. The runtime module of `wasmtime` has 122k lines of Rust (without tests, and with no proofs), and `wasmtime` has other crates and external dependencies such as `wasmparser`, `object` and `serde`. The `cedarx` kernel of our prototype has about 17k lines and no dependency outside the repository.

**LLVM.** We built a prototype of an LLVM target. It emits LLVM IR from the programs of the compiler, compiles it with clang to a shared library, and loads the library from a Rust host. On 30 benchmark cases it was a median 2.2× faster than the bytecode VM of the time (from 1.1× to 9×). We don't propose it. The emitter, the host functions that the module calls (unsafe Rust) and LLVM would all need to be trusted, since we don't know of a semantics of LLVM IR in Lean that we could prove against. A shared library is code, so the loader cannot check it as it validates a bytecode program. And clang takes from under 0.1 s to 13 s per policy set.

However, our proposal does not rule out adding targets; what we propose is that the Cedar bytecode and runtime are the proven correct path.

## Unresolved questions

**The format of the bytecode and the compiled files.** This RFC proposes a custom bytecode, but it does not propose an instruction set or the layout of the `.cepa` and `.cesc` files, and the examples above are illustrative. We have to decide the instruction set, the encoding and the rules for versioning the format.

**How a client trusts a compiled file.** A runtime checks that a file is well formed and that it matches the compiled schema. It cannot check that the file comes from the compiler on the right inputs, and a well-formed program can return different decisions. We propose that the client verifies where a file comes from, for example with a signature, since the client controls how the files are built and distributed. What the format should hold to help the client, such as a hash of the compiler's input in the metadata, is open.
