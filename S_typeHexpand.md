# TYPE-EXPAND
## Description:

expand user defined type specifier.

```lisp
#?(deftype function-name()
    '(or function symbol))
=> FUNCTION-NAME
```

```lisp
#?(type-expand 'function-name)
=> (OR FUNCTION SYMBOL)
,:test equal
```

### syntax
(TYPE-EXPAND type)
=> result

## Arguments and Values:

type := type-specifier, otherwise return arg itself.

```lisp
#?(type-expand "not type specifier")
=> "not type specifier"
,:test string=
```

result := 2 values

1. type specifier which may expanded.

2. boolean which represents type specifier is expanded or not.

```lisp
#?(type-expand 'function-name)
:values ((OR FUNCTION SYMBOL)
	 T)
```

```lisp
#?(type-expand 'symbol)
:values (SYMBOL
	 NIL)
```

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

