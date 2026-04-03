{# Shared spec inference rules: pitfalls, dedup, scope, loop invariants #}
{% if once(name="spec_inf_rules") %}

### Common Pitfalls in AI Generated Spec Expressions

Respect the `old()` usage rules and expression restrictions from the spec
language reference above — violating them causes compilation errors. Additionally:

- **Do not forget space after property.** Write `aborts_if [inferred] !exists p` 
  with spaces separating the `[..]` property.

### Avoiding Duplicate Conditions

Before adding any condition (ensures, aborts_if, loop invariant, etc.), check
whether an equivalent condition already exists in the same spec block. Do not
add a condition that is semantically identical to one already present — even if
the WP tool produced it again.

### Respecting Filter Scope

When a `filter` restricts inference to a specific function or module, only modify
spec blocks for functions within that scope. Do not touch, add, or alter specs
of any function outside the filter. Leave all other code and spec blocks exactly
as they are.

### Marking Inferred Conditions

Every condition you write during inference — whether during loop invariant
synthesis or simplification — must carry the `[inferred]` property.
Conditions without
`[inferred]` are treated as user-written and will not be cleaned up on re-runs.

```
ensures [inferred] result == x + 1;
aborts_if [inferred] x + y > MAX_U64;
invariant [inferred] acc == sum_up_to(i);
```

Never write a bare `ensures`, `aborts_if`, or `invariant` during inference.

### Synthesizing Loop Invariants

Add loop invariants for every loop in the target code which doesn't yet have one.
Remove all existing `[inferred]` and `[inferred = *]`
conditions.

Loop invariants often need **recursive spec helper functions** to express
properties about values built up across iterations (e.g. partial sums,
accumulated vectors, running products). When no existing spec function captures
the relationship, define a new `spec fun` in the same module. Typical pattern:

```
spec fun sum_up_to(n: u64): u64 {
    if (n == 0) { 0 } else { n + sum_up_to(n - 1) }
}
```

Then reference the helper in the loop invariant:

```
invariant [inferred] acc == sum_up_to(i);
```

Create as many helpers as needed to make invariants precise and verifiable.
Add a `///` doc comment to every new spec helper explaining the property it
captures. Place new spec helper functions below the Move function and spec
block that introduce them. Place lemmas for a helper directly beneath that
helper's declaration.

{% endif %}
