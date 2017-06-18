# SPECIAL-SYMBOL-P
## Description:

Tests arg is special symbol or not.

### syntax
(SPECIAL-SYMBOL-P symbol)
=> result

```lisp
#?(special-symbol-p '*package*)
=> T
```

```lisp
#?(special-symbol-p 'car)
=> NIL
```

```lisp
#?(special-symbol-p :keyword)
=> NIL
```

## Arguments and Values:

symbol := symbol, otherwise error.

```lisp
#?(special-symbol-p "not symbol")
:signals error
```

result := boolean

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

