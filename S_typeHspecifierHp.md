# TYPE-SPECIFIER-P
## Description:

Tests arg is type-specifier or not.

```lisp
#?(type-specifier-p 'function-name)
=> T
```

```lisp
#?(type-specifier-p :not-type-specifier)
=> NIL
```

```lisp
#?(type-specifier-p '(unsigned-byte 8))
=> T
```

```lisp
#?(type-specifier-p '(mod 4))
=> T
```

```lisp
#?(type-specifier-p '(not symbol))
=> T
```

```lisp
#?(type-specifier-p '(integer 4 9))
=> T
```

```lisp
#?(type-specifier-p '(or symbol string))
=> T
```

```lisp
#?(type-specifier-p '(eql 4))
=> T
```

```lisp
#?(type-specifier-p '(satisfies listp))
=> T
```

```lisp
#?(type-specifier-p '(and list (not null)))
=> T
```

### syntax
(TYPE-SPECIFIER-P type)
=> result

## Arguments and Values:

type := any lisp object.

result := boolean

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

