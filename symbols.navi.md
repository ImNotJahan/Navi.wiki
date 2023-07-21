Adds a bunch of math symbols that can be used in place of the normal keywords in the standard library. Note that the interpreter can't read UTF-8 symbols from the console, so they can only be used in files.

## ¬
Returns the opposite of predicate

`(¬ <bool> predicate)`

## ∧
Returns if a and b are true

`(∧ <bool a> <bool b>)`

## ∨
Returns if true if a or b are true

`(∨ <bool a> <bool b>)`

## T
Same as true

## ⊥
Same as false

## →
Returns true unless a is true and b is false

`(→ <bool a> <bool b>)`

## ≡
Returns if a and b are equivalent

`(≡ <atom a> <atom b>)`

## ⊕
Returns true if a or b is true, but not if both are

`(⊕ <bool a> <bool b>)`

## x
Multiplies two numbers

`(x <number> <number>)`

## ^
Raises a to the power of b

`(^ <number a> <number b>)`

## :
Creates a ratio

`(: <number numerator> <number denominator>)`

## ÷
Divides two numbers

`(÷ <number> <number>)`

## ≠
Returns true if two atoms are not equivalent

`(≠ <atom> <atom>)`

## ≤
Returns if a is less than or equal to b

`(≤ <number a> <number b>)`

## ≥
Returns if a is greater than or equal to b

`(≥ <number a> <number b>)`

## ∈
Returns if x is part of list

`(∈ <atom x> <pair list>)`

## ∉
Returns if x is not part of list

`(∉ <atom x> <pair list>)`

## ∋
Returns if list contains x

`(∋ <pair list> <atom x>)`

## :=
Equivalent to [set](https://github.com/ImNotJahan/Navi/wiki/Built%E2%80%90in-non%E2%80%90function-operations#set)

## λ
Equivalent to [lambda](https://github.com/ImNotJahan/Navi/wiki/Built%E2%80%90in-non%E2%80%90function-operations#lambda)

## ∅
Same as null

## l
Returns if a is divisible by b

`(l <number a> <number b>)`

## ł
Returns if a is not divisible by b

`(ł <number a> <number b>)`

## ∴
Equivalent to [if](https://github.com/ImNotJahan/Navi/wiki/Built%E2%80%90in-non%E2%80%90function-operations#if)