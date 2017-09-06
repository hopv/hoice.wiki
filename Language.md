Hoice supports a subset (for now) of the SMT-LIB 2.0 Horn clause format used by the [SV-COMP](https://github.com/sosy-lab/sv-benchmarks/tree/master/clauses).

Unsupported features include `let` bindings and arbitrary assertions. All assertions must be of the form

```
(assert
  ( forall ( <vars> ) (=> (and <exprs>) <expr>) )
)
```

or

```
(assert
  (not ( exists ( <vars> ) (and <exprs>) ) )
)
```

Both `and` are optional if `<exprs>` is only one expression.

Take a look at [our benchmarks](https://github.com/hopv/benchmarks/tree/master/clauses/lia) for a better feel of the restrictions.