# Atomic types
All basic types are atoms. Atoms can't be split into smaller types.

## NULL
Null is a type to represent nothing.

## INTEGER
Stores a number without any decimals. See [here](https://en.wikipedia.org/wiki/Integer) for more info.

```
> 1234
1234
> (+ 1234 100)
1334
```

## SYMBOL
A word, typically representing another value. Placing a quote before it will have it return itself instead of the value it represents.

```
> (set a 10)
A
> a
10
> 'a
A

> 'something
SOMETHING
> something
Unbound error - No symbol SOMETHING
```

## CHARACTER
Stores a single character. There are certain escape characters that are written out using multiple characters but represent a single character.

* `\n` is newline
* `\t` is tab
* `\b` is backspace
* `\f` is form feed (new page)
* `\r` is [carriage return](https://en.wikipedia.org/wiki/Carriage_return)
* `\v` is vertical whitespace
* `\s` is space
* `\"` is double quote
* `\p` is backslash

Characters are created by placing a # before a character

```
> #a
a

> #\"
"
```

## BOOLEAN
A true or false value.

# Non-atomic types

## PAIR
A value storing a head atom and tail atom.

Created using `(pair <atom> <atom>)`

Pairs with tails that are more tails are called lists. Proper lists end with null to show that the list has ended.

```
> (pair 1 0)
(1 . 0)

> (pair 1 (pair 2 (pair 3 null)))
(1 2 3)
```

## STRING
A string contains a list of characters.

## BIGNUM
A bignum is a list of integers, used for storing integers larger than 2^31 or floats longer than 7 digits.

## RATIO
Contains a numerator integer and denominator integer

## FUNCTION

## CLOSURE

## EXPAND

# Collective types
Throughout this wiki there are types listed that aren't actual types, but refer to a number of acceptable types.

## Atom
While not all types are atoms, this normally refers to all types

## Number
Refers to integer and float