Adds functions relating to strings

## substr
Returns a substring of str starting from start

`(substr <string str> <int start>)`

## =string
Compares strings a and b

`(=string <string a> <string b>)`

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