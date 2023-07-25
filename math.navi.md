Adds math related functions

## exp
Returns x to the y power

`(exp <number x> <number y>)`

## square
Returns a number squared

`(square <number>)`

## abs
Returns the absolute value of a number

`(abs <number>)`

## gcd
Returns the greatest common denominator of numbers

`(gcd <number>...)`

```
> (gcd 75 10 1000 95)
5
```

## remove_decimal
Multiplies a float by 10 until it no longer has a decimal portion, then returns it

`(remove_decimal <float>)`

```
> (remove_decimal 3.153)
3153
```

## remainder
Returns the remainder of a divided by b.

`(remainder <number a> <number b>)`

## divisible
Returns if a is divisible by b

`(divisible <number a> <number b>)`

## factorial
Gets the nth factorial

`(factorial <number nth>)`

## even?
Returns if a number is even

`(even? <number>)`

## odd?
Returns if a number is odd

`(odd? <number>)`