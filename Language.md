Hoice currently supports a subset of the [SMT-LIB 2.6](http://smtlib.cs.uiowa.edu/) Horn clause format used by the [SV-COMP](https://github.com/sosy-lab/sv-benchmarks/tree/master/clauses).

The only sorts supported are `Bool`, `Int`, `Real` and `Array`. Note that internally, reasoning about `Array` is in a very early stage. Should you use `Array`s, expect a lot of `unknown`.

Hoice supports `define-fun`s and let-bindings.

The following describes a legal SMT-LIB 2.6 Horn clause script for hoice.

The script optionally opens with a `(set-logic HORN)` command. The rest of the script is composed of [predicate declarations](#predicate-declarations), assertions, `check-sat`s and `get-model`s in any order.


All assertions must be of the form

```
(assert
  ( forall ( <vars> ) (=> <body> <head>) )
)
```

or

```
(assert
  (not ( exists ( <vars> ) (and <body>) ) )
)
```

The `body` of the clause must be equivalent (potentially after simplification) to a conjunction

Take a look at [our benchmarks](https://github.com/hopv/benchmarks/tree/master/clauses/lia) for a better feel of the restrictions.