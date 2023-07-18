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

## CONS
Returns a pair made from two atoms

`(cons <atom head> <atom tail>)`

```
> (cons 1 (cons 2 null))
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
Divides two numbers

`(/ <number> <number>)`

## TYPE
Returns the type of an atom as a symbol, or returns null if atom is null.

`(type <atom>)`

```
> (type 3.2)
FLOAT

> (type (type null))
NULL
```

The possible symbols it can return are `CHARACTER`, `INTEGER`, `FLOAT`, `FUNCTION`, `SYMBOL`, `PAIR`, `CLOSURE`, `BOOLEAN`, `MACRO`, `STRING`, `RATIO`, and `BIGNUM`.