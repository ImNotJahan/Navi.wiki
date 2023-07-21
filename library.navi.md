The part of the standard library for Navi. It's automatically included by the interpreter (assuming the file exists).

# Math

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

# Comparisons

## u=
If a and b are different types, returns false, otherwise returns if a equals b

`(u= <atom a> <atom b>)`

## >
Returns if a is greater than b

`(> <number a> <number b>)`

## >=
Returns if a is greater than or equal to b

`(>= <number a> <number b>)`

## <=
Returns if a is smaller than or equal to b

`(<= <number a> <number b>)`

## not
Returns true if false, and false if true

`(not <bool>)`

## not=
Returns if a does not equal b. Uses the built-in = function.

`(not= <atom a> <atom b>)`

## null?
Returns if an atom is null

`(null? <atom>)`

## non_null?
Returns if an atom is not null

`(non_null? <atom>)`

## pair?
Returns if an atom is a pair

`(pair? <atom>)`

## positive?
Returns if number is positive

`(positive? <number>)`

## even?
Returns if a number is even

`(even? <number>)`

## odd?
Returns if a number is odd

`(odd? <number>)`

# Lists

## length
Returns the length of a list

`(length <pair list>)`

## fold_left
See [wikipedia](https://en.wikipedia.org/wiki/Fold_(higher-order_function))

`(fold_left <function procedure> <atom init> <pair list>)` 

## fold_right
Also see [wikipedia](https://en.wikipedia.org/wiki/Fold_(higher-order_function))

`(fold_left <function procedure> <atom init> <pair list>)` 

## list
Returns a list of items

`(list <atom>...)`

## reverse
Reverses a list

`(reverse <pair>)`

## hhead
Gets the first pointer of the first pointer of a pair

`(hhead <pair>)`

## hail
Gets the first pointer of the second pointer of a pair

`(hail <pair>)`

## get
Gets the nth item in a list

`(get <pair list> <int nth>)`

## in
Returns if x is in list

`(in <atom x> <pair list>)`

## unary-map
Applies an operation to every element in a list

`(unary-map <function> <pair list>)`

```
> (unary-map square '(1 2 3))
(1 4 9)
```

## map
Applies an operation requiring two arguments between two elements in the provided lists.

`(map <function> <pair> <pair>)`

```
> (map + '(1 2 3) '(9 1 4))
(10 3 7)
```

# Variables

## ++
Increments a variable by one

`(++ <symbol variable>)`

## --
Decrements a variable by one

`(-- <symbol variable>)`

## +=
Increments var by value

`(+= <symbol var> <number value>)

## -=
Decrements var by value

`(-= <symbol var> <number value>)

## *=
Sets the value of var to var * value

`(*= <symbol var> <number value>)`

## /=
Sets the value of var to var / value

`(/= <symbol var> <number value>)`

## let
Creates variables that can be accessed from inside of it.

`(let (<(symbol variable_name atom variable_value)>...) <closure body>)`

```
> (let ((x 0)) (+ x 1))
1
> x
Unbound error - No symbol X
```

# Other

## count
Counts up to n inefficiently. Used for stress testing.

`(count <int n>)`

## break
Breaks out of evaluation

`(break)`

## when
When predicate is true, does body, otherwise returns null

`(when <bool predicate> <closure body>...)`

## do
Does body

`(do <closure body>...)`

```
> (do (set a 0) (++ a) a)
1
```