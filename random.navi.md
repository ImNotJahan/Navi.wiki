Adds functions for creating random numbers.

Imported with `(load "navi/random.navi")`

## random
Generates a random number between 0 and 2<sup>31</sup>.

`(random)`

## random_range
Generates a random number between min and max

`(random_range <int min> <int max>)`

```
> (random_range 1 10)
4
```

## set_random_seed
Sets the seed of the random algorithm. By default the random seed is the unix timestamp at the time of random_builtin's load.

`(set_random_seed <int>)`

## get_random_seed
Returns the seed being used by the random algorithm.

`(get_random_seed)`

## random_float
Generates a random float between 1 and 0

`(random_float)`

## pick_random
Picks a random atom from a list

`(pick_random <pair list>)` or

`(pick_random <pair list> <int list_length>)`

```
> (pick_random '(1 10 100 1000))
100
```

## random_letter
Returns a random letter, upper or lowercase

`(random_letter)`

```
> (random_letter)
k
```

## random_uppercase_letter
Returns a random uppercase letter

`(random_uppercase_letter)`

## random_lowercase_letter
Returns a random lowercase letter

`(random_lowercase_letter)`