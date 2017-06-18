# GLOBAL-SYMBOL-P
## Description:

tests arg is global-symbol or not.

```lisp
#?(global-symbol-p '*package*)
=> T
```

```lisp
#?(let(local)
    (declare(ignore local))
    (global-symbol-p 'local))
=> NIL
```

```lisp
#?(global-symbol-p 'car)
=> NIL
```

```lisp
#?(global-symbol-p :key)
=> T
```

### syntax
(GLOBAL-SYMBOL-P symbol)
=> result

## Arguments and Values:

symbol := symbol which is global symbol.

result := boolean

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

