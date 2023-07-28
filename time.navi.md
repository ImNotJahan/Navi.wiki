Adds functions for getting the time. Imported with `(load "navi/time.navi")`

## unix_time
Returns a unix timestamp, aka number of seconds since the epoch (00:00:00 UTC on 1 January 1970).

`(unix_time)`

## time
Returns the number of seconds since the epoch plus an offset (in hours)

`(time <number offset>)`

## military_time
Returns the current time in 24 hour fashion as a string.

`(military_time <number offset>)`

```
> (military_time -7)
21:49
```

## clock_time
Returns the time in 12 hour fashion as a string.

`(clock_time <number offset>)`

```
> (clock_time -7)
9:49 PM
```

## current_second
Returns the current second

`(current_second)`

## current_minute
Returns the current minute

`(current_minute <number offset>)`

## current_hour
Returns the current hour

`(current_hour <number offset>)`

## post_midday
Returns if it's PM.

`(post_midday <number offset>)`