As of [v1.7], hoice has a notion of unsat proof. In practice, it is more a notion of *witness* than proof.

# Entry Points

If some Horn clauses are unsatisfiable, then it means there is a trace of arguments for (some of) the predicates which is *i)* has all its steps corresponding to a Horn clause and *ii)* forces a predicate to be both true and false for some arguments.

Consider this program for instance:

```rust
fn minus_5(n: usize) -> usize {
    if n <= 5 { 0 } else { 1 + minus_5(n - 1) }
}
fn main(n: usize) {
    assert_eq! { minus_5, 0 }
}
```

and its corresponding (numbered) Horn clauses:

```smt
(declare-fun minus_5 (Int Int) Bool)
; Clause (1)
(assert (forall ( (n Int) )
    (=> (<= n 5) (minus_5 n 0))
))
; Clause (2)
(assert (forall ( (n Int) (res Int) )
    (=>
        (and (>  n 5) (minus_5 (- n 1) res))
        (minus_5 n (+ res 1))
    )
))
; Clause (3)
(assert (forall ( (n Int) (res Int) )
    (=> (minus_5 n res) (= res 0) )
))
```

Then an example of a trace is

| arguments           | from clause |
|--------------------:|:------------|
| `(minus_5 5 0)`     | (1)         |
| `(minus_5 6 1)`     | (2)         |
| `not (minus_5 6 1)` | (3)         |

Unfortunately, getting such a trace on arbitrary problems is difficult due mostly to the heavy preprocessing techniques that run before the actual solving begins. Instead, hoice can yield *entry points*. Entry points are arguments for predicates appearing in positive clauses, clauses that have no predicate applications in their body. If the clauses encode a program verification problem, then entry points provide *input values* for the program that lead to a contradiction. In the example above, there is only one entry point: `(minus_5 5 0)`.

# Retrieving Entry Points

Hoice needs to be warned that it will be asked for entry points because tracking the necessary information has a cost which users do not want to pay in general. So, as is the case with most solvers, one needs a `set-option` at the beginning of the script to activate entry point tracking:

```smt
(set-option :produce-proofs true)
```

Then, after a `check-sat` that returned `unsat`, one can issue the `get-proof` command to retrieve the entry points. Full example below.

```smt
(set-option :produce-proofs true)

(declare-fun minus_5 (Int Int) Bool)
; Clause (1)
(assert (forall ( (n Int) )
    (=> (<= n 5) (minus_5 n 0))
))
; Clause (2)
(assert (forall ( (n Int) (res Int) )
    (=>
        (and (>  n 5) (minus_5 (- n 1) res))
        (minus_5 n (+ res 1))
    )
))
; Clause (3)
(assert (forall ( (n Int) (res Int) )
    (=> (minus_5 n res) (= res 0) )
))

(check-sat)
; unsat
(get-proof)
; (
;   (minus_5 5 0)
; )
```

# Partial Entry Points

Sometimes, not all values in the arguments of an entry proof are necessary. When a value does not matter to reach the contradiction, hoice will print this value as `_`.

> This is not legal SMT-LIB 2 and will probably change in the future.

If we inject a useless input for `minus_5` from the previous example, hoice's proof will reflect that the value for this input is irrelevant:

```smt
(set-option :produce-proofs true)

(declare-fun minus_5 (Int Int Int) Bool)
; Clause (1)
(assert (forall ( (n Int) (m Int) )
    (=> (<= n 5) (minus_5 n m 0))
))
; Clause (2)
(assert (forall ( (n Int) (m Int) (res Int) )
    (=>
        (and (>  n 5) (minus_5 (- n 1) m res))
        (minus_5 n m (+ res 1))
    )
))
; Clause (3)
(assert (forall ( (n Int) (m Int) (res Int) )
    (=> (minus_5 n m res) (= res 0) )
))

(check-sat)
; unsat
(get-proof)
; (
;   (minus_5 5 _ 0)
; )
```

[v1.7]: https://github.com/hopv/hoice/releases/tag/1.7 (hoice v1.7)