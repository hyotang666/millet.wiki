# FUNCTION-NAME
## Description:

accept function, return its name.

```lisp
#?(function-name #'car)
=> CAR
```

### syntax
(FUNCTION-NAME function)
=> result

## Arguments and Values:

function := function, otherwise error.

```lisp
#?(function-name 'car)
:signals error
```

result := symbol

## Affected By:

none

## Side-Effects:

none

## Notes:

When lambda function comes, nil is returned.

```lisp
#?(function-name #'(lambda()(print :hoge)))
=> NIL
```

## Exceptional-Situations:

