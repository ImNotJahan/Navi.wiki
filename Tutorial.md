Functions in navi are ran in the format (function_name arguments). Knowing that, the classic hello world world be written:

`(say "Hello world!")`

The say function outputs a string to the console. Anything surrounded in \" is a string.


Mathematical operators are considered functions in navi, and therefore math is done in what's called [Polish notation](https://en.wikipedia.org/wiki/Polish_notation), where the operator is placed before the numbers instead of inbetween. For example:

```
> (+ 10 5)
15
```

Functions can also be passed as parameters

```
> (+ 10 (- 5 (* 7 (/ 10 2))))
-20
```

This is the same as 10 + 5 - 7 * 10 / 2

To create a variable or function, you use the `set` function in the format `(set name value)` or `(set name sugar value)`. For example:

```
> (set x 5)
X
> (* x 2)
10
```

or

```
> (set something to 10)
SOMETHING
> something
10
```

"Sugar" can be any word you want, as it's ignored by the interpreter. The reason it's there is so that you can write more human readable code. Both the sugar and the name are called "symbols", which can be any word without spaces.

The value of a variable can be anything, including a function:

```
> (set x (+ 10 3))
X
> (+ x 7)
20
```

In this case the function was evaluated and the result of `(+ 10 3)` is what x was set to. If you want to create a function, you create a lambda expression:

```
> (set plus1 (lambda (x) (+ 1 x)))
X
> (plus1 10)
11
```

Which is a lot to unpack, but there is a simpler way of writing this:

```
> (set (plus1 x) (+ 1 x))
X
> (plus1 10)
11
```

Where in this case, set is written `(set (function_name arguments) function)`. Here, `(+ 1 x)` is evaluated once the function is ran, using the parameter x in the expression.