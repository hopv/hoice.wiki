# Language

The script language `hoice` supports is a drastically simplified version of [the SMT-LIB 2 standard's language](http://smtlib.cs.uiowa.edu/language.shtml). It relies heavily on S-expressions.

The language provides **commands** to *declare* predicates (`declare-pred`) that `hoice` will (try to) infer, and *define* horn clauses (`clause`) that the predicates must verify.

The single **query** of the language is `infer`, which tells `hoice` that all predicates have been declared and all horn clauses defined, and that it must now solve the problem.

The semicolon character `;` starts a single line comment and can appear anywhere. There is no multi-line comment.


## Input

Types and expressions are defined as follows.

```ebnf
type    = "Bool" | "Int" ;

expr    = "(", op, expr*, ")" ;   (* Operator application *)
        | "(", id, expr*, ")" ;   (* Predicate application *)
        | cst | id
id      = ?[a-zA-Z][a-zA-Z0-9_]*? (* Unquoted ident *)
        | ?|[^|]*|? ;             (* Quoted ident *)
cst     = "true" | "false" | "0" | ?[1-9][0-9]*? ;
op      = "=" | "and" | "or" | "not"
        | "<=" | "<" | ">=" | ">"
        | "+" | "*" | "-" | "/" | "mod" ;
```

The two commands are

```ebnf
command       = declare_pred | horn_clause ;

declare_pred  = "(", "declare-pred", id,
                  "(", { "(", type, ")" }, ")",     (* Signature *)
                ")" ;

horn_clause   = "(", "clause", id,
                  "(", { "(", id, type, ")" }, ")", (* Free variables  *)
                  "(", { expr }, ")"                (* Left-hand side  *)
                  expr                              (* Right-hand side *)
                ")" ;
```
The semantics of the body of the `clause` command with left-hand side `( e_1 ... e_n )` and right-hand side `rhs` is

```clojure
(=> (and e_1 ... e_n) rhs)
```

The only query is

```ebnf
infer = "(", "infer", ")" ;
```

A script is thus defined as

```ebnf
script = { command }, infer ;
```


## Output

When running in verbose mode, `hoice` will output information as comments, *i.e.* lines starting with the character `;`.

An error has form

```ebnf
error = "(", "error", ?"[^"]*"?, ")" ;
```
Notice in particular that error messages (between the double quotes) may include new lines.

If `hoice` manages to infer predicates verifying all the clauses, it will output a *safe* result as defined by

```ebnf
safe      = "(", "safe", { pred_def }, ")" ;
pred_def  = "(", "define-pred", id,
              "(", { "(", id, type, ")" } ")" (* Arguments *)
              expr                            (* Body *)
            ")" ;
```

> **NB**: `hoice` can, currently, only output *safe* results. Hence, if no predicates satisfying the horn clauses exist, it will eventually return an error saying that it gave up.


## Example

Here is an example of a script in `hoice`'s language:

```clojure
( declare-pred pi_1 (Int    ) )
( declare-pred pi_2 (Int Int) )

(clause ( (n Int) (r Int) )
  ( (pi_1 n) (> n 100) (= r (- n 10)) )
  (pi_2 n r)
)
(clause ( (n Int) )
  ( (pi_1 n) (<= n 100) )
  (pi_1 (+ n 11))
)
(clause ( (n Int) (tmp Int) )
  ( (pi_1 n) (<= n 100) (pi_2 (+ n 11) tmp) )
  (pi_1 tmp)
)
(clause ( (n Int) (tmp Int) (r Int) )
  ( (pi_1 n) (<= n 100) (pi_2 (+ n 11) tmp) (pi_2 tmp r) )
  (pi_2 n r)
)
(clause ( (m Int) )
  ()
  (pi_1 m)
)
(clause ( (m Int) (res Int) )
  ( (<= m 101) (pi_2 m res) )
  (= res 91)
)

(infer)
```

On this example, and at the time of writing, `hoice` replies with

```clojure
(safe
  (define-pred pi_1
    ( (v_0 Int) )
    true
  )
  (define-pred pi_2
    ( (v_0 Int) (v_1 Int) )
    (or (= v_1 91) (and (not (= v_1 91)) (not (<= v_0 101)) (= (- v_0 v_1) 10)))
  )
)
```