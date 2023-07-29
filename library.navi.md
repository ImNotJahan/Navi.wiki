The part of the standard library for Navi. It's automatically included by the interpreter (assuming the file exists).

# Comparisons

## AND
Returns if both values are true

`(and <bool> <bool>)`

## OR
Returns if at least one value is true

`(or <bool> <bool>)`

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

## type?
Returns if atom is type

`(type? <atom> <symbol type>)`

```
> (type? '(1 2 3) 'pair)
TRUE
> (type? "hello" 'integer)
FALSE
```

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

## range
Returns a list containing numbers in range start to end.

`(range <int start> <int end>)`

```
> (range 1 10)
(1 2 3 4 5 6 7 8 9 10)

> (range 2 -4)
(2 1 0 -1 -2 -3 -4)
```

## push
Adds a value to the start of a list

`(push <atom value> to <pair list>)`

## pop
Removes the top value in a list

`(pop <pair list>)`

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

## //
Returns a divided by b as an integer

`(// <number a> <number b>)`

## count
Counts up to n inefficiently. Used for stress testing.

`(count <int n>)`

## break
Breaks out of evaluation

`(break)`

## when
When predicate is true, does body, otherwise returns null

`(when <bool predicate> do <closure body>...)`

## unless
Unless predicate is true, does body, otherwise returns null

`(when <bool predicate> do <closure body>...)`

## do
Does body

`(do <closure body>...)`

```
> (do (set a 0) (++ a) a)
1
```

## sayline
Says something and adds a new line after it

`(sayline <atom>)`

```
> (repeat 3 (sayline 'hello))
hello
hello
hello
```

## newline
Prints a newline to the console

`(newline)`

## check_type
Throws a type error if variable is not of type
If type is a pair, it will check if the type of variable is in type

Returns null if variable is of type

`(check_type <atom variable> <symbol type> <string from>)`

```
> (check_type 10 'integer "someplace")
NULL

> (check_type "hello" 'ratio "hi")
Type error - hi - Expected RATIO but got STRING

> (check_type 12.4 '(integer float bignum) "some_number_function")
NULL
```

## assert_that
If statement is false, throws an error.

`(assert_that <bool statement>)`

# Loops

## repeat
Does body n times

`(repeat <integer n> times <closure body...>)`

```
> (repeat 3 times (sayline "again and"))
again and
again and
again and
```

## while
Does body while predicate is true

`(while <boolean predicate> do <closure body...>)`

```
> (set a to 1)
A
> (while (< a 100) do (*= a 2) (sayline a))
2
4
8
16
32
64
128
NULL
```

## until
Does body until predicate is true

`(until <boolean predicate> do <closure body...>)`

## for
For looping through body a number of times.

`(for <closure init> <boolean predicate> <closure each> do <closure body...>)`

A for loop first performs init, then while predicate is true does body and each

```
> (for (set i 0) (< i 5) do (++ i) (sayline i))
0
1
2
3
4
NULL
```

Can also be written `(for <symbol item> in <pair items>)` which is equivalent to a for_each statement

## for_each
Loops through each item in list items and sets the variable of name item to the item. Evaluates body each iteration.

`(for_each <symbol item> <pair items> do <closure body...>)`

```
> (for_each n (list 1 2 3 4 5) do (say n))
12345
```