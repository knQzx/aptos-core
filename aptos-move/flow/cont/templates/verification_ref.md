{% if once(name="verification_ref") %}

{% include "templates/spec_editing_ref.md" %}
{% include "templates/spec_lang_proofs.md" %}

## Verification 

### Verification Tool

Use `{{ tool(name="move_package_verify") }}` to run the Move Prover on a package and
formally verify its specifications:

- Call with `package_path` set to the package directory and `timeout` set to
  {{ args.initial_verification_timeout }}.
- The tool returns "verification succeeded" when all specs hold, or a diagnostic with a
  counterexample when a spec fails.

#### Narrowing scope with filters

Use the `filter` parameter to restrict the verification scope:

- **Single function:** set `filter` to `module_name::function_name`.
- **Single module:** set `filter` to `module_name`.

#### Excluding targets

Use the `exclude` parameter to skip specific functions or modules while
verifying the rest of the scope:

- **Exclude function(s):** set `exclude` to `["module_name::function_name"]`.
- **Exclude module(s):** set `exclude` to `["module_name"]`.

Exclusions take precedence over the `filter` scope — a target that matches both
`filter` and `exclude` is excluded. This is useful in the "Fix logical errors" task to skip timed-out
functions without modifying source files.

#### Setting timeout

Verification can be long-running (10 seconds or more). Always explicitly specify a timeout. 
Start with a low timeout of {{ args.initial_verification_timeout }} to get quick feedback.
Increase the timeout to not more than {{ args.max_verification_timeout }} in the case of 
investigating difficult verification problems. 

### Diagnosing Verification Failures

When the prover reports a counterexample or error:

- **Postcondition failure**: The `ensures` clause doesn't hold for some execution path.
  Check whether an edge case is missing or the condition is too strong.
- **Abort condition failure**: An abort path is not covered by `aborts_if`. Trace which
  operations can abort (arithmetic overflow, missing resource, vector out-of-bounds) and
  add the missing condition.
- **Wrong `old()` usage**: Using `old()` in `aborts_if` or `requires` causes a compilation
  error. Remove it — those clauses are already evaluated in the pre-state.
- **Loop-related failures**: Missing or too-weak loop invariants cause havoced variables.
  Strengthen the invariant to constrain all loop-modified variables.
- **Timeout ("out of resources")**:

  > Do not delete, comment out, or weaken any `aborts_if` or `ensures`
  > condition to resolve a timeout. This includes adding
  > `pragma aborts_if_is_partial;`, which silently suppresses uncovered abort
  > paths. Every condition is assumed semantically correct; removing one hides
  > real properties and makes the specification unsound. If verification is
  > slow, rewrite the condition in a semantically equivalent form or add proofs.

  **Timeouts are almost always solvable by decomposing the proof.** The SMT
  solver times out when it cannot find the proof path on its own. Your job is
  to break the proof into smaller steps it can handle. Do not give up after
  one or two attempts — aggressively try different decompositions.

  Timeout resolution strategies (all preserve existing conditions), **in order
  of priority**:

  1. **Introduce spec helper functions** that capture intermediate properties.
     Factor complex `ensures` into compositions of simpler helpers. Each
     helper should express one logical step the solver can verify independently.
     Try multiple decomposition strategies — if one doesn't help, try a
     different factoring.

  2. **Add lemmas with proofs** to connect the helpers and guide the solver
     through multi-step reasoning. A lemma proves a property about a spec
     helper (e.g. monotonicity, commutativity, induction step) that the solver
     cannot discover on its own. Apply lemmas in `proof { ... }` blocks
     attached to the function spec.
     Do not introduce axioms since they are unproven, but lemmas come
     with a proof.

  3. **Add `proof { ... }` blocks** ([Proofs and Lemmas]) to functions to
     explicitly guide the solver with `assert`, `apply`, and `calc` steps.

  4. **Restructure expressions** while preserving their meaning (e.g. factor
     out common sub-expressions into `let` bindings, reorder conjuncts).

  When you use universal lemma application, always add triggers, as
  in `forall x: u64 {f(x)} apply lemma_for_f(x)`.

  **Iterate aggressively.** If the first set of helpers and lemmas doesn't
  resolve the timeout, try a different decomposition. Break helpers into
  finer-grained steps, add intermediate lemmas, or restructure the proof
  from a different angle. Exhaust multiple approaches before resorting to
  `pragma verify_duration_estimate`.

  **Avoid non-linear arithmetic in spec helpers.** SMT solvers handle linear
  arithmetic well but struggle with multiplication, division, or modulo between
  two non-constant expressions. When defining helper functions or lemmas, prefer
  additive recurrences over closed-form formulas that involve products of
  variables. For example, use `sum_up_to(n) == sum_up_to(n - 1) + n` (linear)
  rather than the closed form `n * (n + 1) / 2` (non-linear). If a non-linear
  closed form is needed for the final specification, connect it to the recursive
  helper via a separate lemma so the solver can reason about each step
  linearly.

  **Do not redefine built-in operations as spec helpers.** The SMT solver
  already understands arithmetic operators (`*`, `/`, `%`), comparisons, and
  bitwise operations natively. Wrapping them in a recursive spec function
  (e.g. `spec fun mul(a: u64, b: u64): u64 { if (b == 0) { 0 } else { a + mul(a, b - 1) } }`)
  adds an unnecessary unfolding layer that makes solving harder, not easier.
  Only introduce a spec helper when it encodes logic the solver does not have
  built in — such as a loop accumulation pattern or a recursive
  data-structure traversal.

  **Document every function and lemma.** When introducing a spec helper function
  or lemma, add a `///` doc comment explaining what property it captures and
  why it is needed (e.g. which loop or timeout it supports). Place new spec
  helper functions below the Move function and spec block that introduce them.
  Place lemmas for a helper function directly beneath that helper's
  declaration.

{% endif %}
