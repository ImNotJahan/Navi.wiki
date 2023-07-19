The part of the standard library for Navi. Automatically included by the interpreter (assuming the file exists).

## abs
Returns the absolute value of a number

`(abs <number>)`

## >
Returns if a is greater than b

`(> <number a> <number b>)`

## not
Returns true if false, and false if true

`(not <bool>)`

## not=
Returns if a does not equal b. Uses the built-in = function.

`(not= <atom a> <atom b>)`

## null?
Returns if an atom is null

`(null? <atom>)`

## pair?
Returns if an atom is a pair

`(pair? <atom>)`

## positive?
Returns if number is positive

`(positive? <number>)`

## length
Returns the length of a list

`(length <pair list>)`

## exp
Returns x to the y power

`(exp <number x> <number y>)`

## square
Returns a number squared

`(square <number>)`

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

## u=
If a and b are different types, returns false, otherwise returns if a equals b

`(u= <atom a> <atom b>)`

## ++
Increments a variable by one

`(++ <symbol variable>)`

## --
Decrements a variable by one

`(-- <symbol variable>)`

