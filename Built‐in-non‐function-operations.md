## QUOTE
Stops evaluation on atom

`(quote <atom>)`

Can also be written just as `'<atom>`

```
> (quote (1 2 3 4))
(1 2 3 4)

> 'hello
HELLO
```

## SET
Sets a symbol to an atom in current environment

`(set <symbol variable_name> <atom value>)` or

`(set <symbol variable_name> to <atom value>)` or

`(set (<symbol function_name> <symbol parameter1>...) <closure body>)`

```
> (set x to 10)
X
> x
10

> (set (+1= x y) (= (+ x 1) y))
+1=
> (+1= 2 3)
TRUE
```

## CHANGE
Changes a symbols value.

`(change <symbol> <atom value>)` or

`(change <symbol> to <atom value>)`

The difference between using `change` and `set` to change the value of a variable, is that with set you can only change a variable in the current environment. With change, you can also modify the value of a variable in a parent environment.

```
> (set a 100)
A
> (do (set a 3))
A
> a
100
> (do (change a 3))
A
> a
3
```

## IF
Returns the first atom if condition is true, returns second atom otherwise

`(if <bool condition> <atom> <atom>)` or

`(if <bool condition> then <atom> otherwise <atom>)`

```
> (if (= 1 2) then "1 equals 2" otherwise "1 does not equal 2")
"1 does not equal 2"

> (set (absolute_value x) (if (< x 0) (* x -1) x))
ABSOLUTE_VALUE
> (absolute_value -3)
3
```

## LOAD
Loads and evaluates file into current environment

`(load <string path_to_file> [string functions_to_load])`

If functions_to_load isn't specify, all functions in the file will be loaded. functions_to_load should be formatted as "symbol1 symbol2 ..."

```
> (load "navi/ratios.navi")
> (ftor 0.6)
3:5

> (load "navi/math.navi" "exp square")
> (square 123456789)
15241578750190521
> (abs -1)
Unbound error - No symbol ABS
```

## EXPAND
Creates a macro, which is evaluated before the rest of the expression it is in.

`(expand (<symbol name> <symbol parameter>...) <closure body>)`

```
> (expand (++ var) `(set ,var (+ ,var 1)))
++
> (set x 0)
X
> (++ x)
X
> x
1
```

## LAMBDA
Creates a lambda function

`(lambda (<symbol parameter>...) <closure body>)`

Note that `(set <symbol> <lambda>)` can be written as `(set (<symbol function_name> <symbol parameter1>...) <closure body>)`

```
> ((lambda (x) (+ 1 x)) 1)
2

> (set plus1 (lambda (x) (+ 1 x)))
PLUS1
> (plus1 1)
2

> (set (plus1 x) (+ 1 x))
PLUS1
> (plus1 1)
2
```

## REFLECT
Evaluates a string

`(reflect <string>)`

```
> (reflect "(+ 10 5)")
15
```