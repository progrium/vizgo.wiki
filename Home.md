# Connection Types

## Flow Connection
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/conn-flow.png" width="300">| `defer s.mu.Lock()` <br> `foobar()` <br> `return ...`|

## Expression Connection
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/conn-expr.png" width="300">| `foobar(req, s && s.listener)`|

# Block Types

## Expressions
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/expressions.png" width="300">| `s.listener` <br> `1+1` <br> `req` <br> `"string"` <br> `foo == true`|

## Calls
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/calls.png" width="300">| `foobar(arg1, arg2, arg3)` <br> `s.mu.Lock()` <br> `handler.ServeHTTP(a, b)`|

## Assignments
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/assign.png" width="300">| `foobar := 1+1`|

## Conditionals
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/conditional.png" width="300">| `if foo == "foo" && true {` <br /> `  handler.ServeHTTP()` <br /> `}` <br /> `foobar()`|

## For loops
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/for.png" width="300">| `for true {` <br /> `  foobar()` <br /> `}` |

## For ranges
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/for-range.png" width="300">| `for idx, val := range items {` <br /> `  foobar(val, ...)` <br /> `}` |

## Operators
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/operators.png" width="300">| `!(myVar == "foo" && true)` |

## Defers
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/defer.png" width="300">| `defer s.mu.Lock()` |

## Sends
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/send.png" width="300">| `ch <- "foo"` |

## Returns
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/return.png" width="300">| `return "foobar", nil` |

## Continues and Breaks
|Visual|Code|
|-|-|
|<img src="https://raw.githubusercontent.com/progrium/constructor/master/docs/images/continue.png" width="300">| `continue` <br /> `break`|

## TODO
* switch
* select
* goto, labels
