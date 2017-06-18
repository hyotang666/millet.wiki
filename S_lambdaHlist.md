# LAMBDA-LIST
## Description:

accept function, return its lambda-list

```lisp
#?(lambda-list #'lambda-list)
=> (MILLET::ARG)
,:test equal
```

### syntax
(LAMBDA-LIST arg)
=> result

## Arguments and Values:

arg := function designator, otherwise error

```lisp
#?(lambda-list :not-function-designator)
:signals error
```

result := lambda-list

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

