# ratios.navi
Adds various functions for using ratios


## +ratio
Adds two ratios

`(+ratio <ratio> <ratio>)`


## -ratio
Subtracts two ratios

`(-ratio <ratio> <ratio>)`


## *ratio
Multiplies two ratios

`(*ratio <ratio> <ratio>)`


## /ratio
Divides two ratios

`(/ratio <ratio> <ratio>)`


## simplify_ratio
Simplifies ratio, dividing the numerator and denominator by their greatest common denominator

`(simplify_ratio <ratio>)`

```
> (simplify_ratio (ratio 5 100))
1:20
```

## ftor
Converts a float to a ratio

`(ftor <float>)`

```
> (ftor 0.25)
1:4
```

## itor
Converts an integer to a ratio

`(itor <integer>)`

```
> (itor 3)
3:1
```