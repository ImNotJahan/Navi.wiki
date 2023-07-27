Adds functions relating to strings

## substr
Returns a substring of str starting from start

`(substr <string str> <int start>)`

```
> (substr "hello" 3)
lo
```

## +ctos
Appends a character to a string

`(+ctos <string> <char>)`

```
> (+ctos "this is a string" #!)
this is a string!
```

## +string
Concatenates two strings

`(+string <string> <string>)`

```
> (+string "hello " "there")
hello there
```

## ctoi
Turns a character into an integer

`(ctoi <character>)`

```
> (ctoi #9)
9
```