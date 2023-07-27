## HEAD
Returns the first pointer of a pair

`(head <pair>)`

```
> (head '(1 2 3 4))
1
```

## TAIL
Returns the second pointer of a pair

`(tail <pair>)`

```
> (pair '(1 2 3 4))
(2 3 4)
```

## PAIR
Returns a pair made from two atoms

`(pair <atom head> <atom tail>)`

```
> (pair 1 (cons 2 null))
(1 2)
```

## +
Adds two numbers

`(+ <number> <number>)`

## -
Subtracts two numbers

`(- <number> <number>)`

## *
Multiplies two numbers

`(* <number> <number>)`

## /
Divides two numbers. If both numbers are integers and the result would have a remainder, ex. 1/3, the result is returned as a ratio.

`(/ <number> <number>)`

## TYPE_OF
Returns the type of an atom as a symbol, or returns null if atom is null.

`(type_of <atom>)`

```
> (type_of 3.2)
FLOAT

> (type_of (type null))
NULL
```

The possible symbols it can return are `CHARACTER`, `INTEGER`, `FLOAT`, `FUNCTION`, `SYMBOL`, `PAIR`, `CLOSURE`, `BOOLEAN`, `EXPANSION`, `STRING`, `RATIO`, and `BIGNUM`.

## =
Returns if two atoms of the same type are equal.

`(= <atom> <atom>)`

Only supports integers, floats, null, symbols, characters, and booleans. It can also compare integers and floats despite being different types.

## <
Returns if the first number is less than the second number

`(< <number> <number>)`

## AND
Returns if two booleans are true

`(and <bool> <bool>)`

## OR
Returns if at least one boolean is true

`(or <bool> <bool>)`

## SAY
Writes an atom to the REPL. Calls the [say_expr](https://github.com/ImNotJahan/Navi/blob/master/src/print.cpp#L5) function internally.

`(say <atom>)`

Useful for writing something to the REPL from a file, but otherwise not very useful since `print_expr` is already called for every expression.

```
> (say "hi")
hi
hi

> (say +)
BUILTIN_FUNCTION
BUILTIN_FUNCTION
```

## LISTEN
Listens for input and returns it as a string

`(listen)`

```
> (set input (listen))
type anything
INPUT
> input
type anything
```

## INT
Converts a number to an int

`(int <number>)`

## FLOAT
Converts a number to a float

`(float <number>)`

## RATIO
Creates a ratio from a numerator and denominator

`(ratio <integer numerator> <integer denominator>)`

See [ratios.navi](https://github.com/ImNotJahan/Navi/wiki/ratios.navi) for more functions related to ratios.

```
> (ratio 3 4)
3:4
```

## NUMERATOR
Gets the numerator of a ratio

`(numerator <ratio>)`

## DENOMINATOR
Gets the denominator of a ratio

`(denominator <ratio>)`

## ERROR
Throws an error

`(error <string type> [string details] [string called_from])`

The acceptable strings for the type parameter are `"SYNTAX"`, `"OK"`, `"ARGS"`, `"UNBOUND"`, `"TYPE"`, and `"EMPTY"`.

```
> (error "SYNTAX" "Life is meaningless")
Syntax error - Life is meaningless

> (error "ARGS" "Something happened" "example_function")
Argument error - example_function - Something happened
```

## APPLY
Applies a function to arguments

`(apply <closure or function> <pair args>)`

```
> (apply + '(1 2))
3
```

## STRING
Turns a pair into a string

`(string <pair>)`

```
> (string '(#h #e #l #l #o))
hello
```

## BIGNUM
Turns pair into bignum

`(bignum <pair>)`

## REMAINDER
Returns the remainder of a divided by b.

`(remainder <number a> <number b>)`