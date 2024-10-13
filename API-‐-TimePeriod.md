# TimePeriod API
The TimePeriod class is responsible for time periods within a 24-hour day


## Constructor
```python
class TimePeriod(start: datetime.time, end: datetime.time)
```
### Arguments:
- **start** - a `datetime.time` object
- **end** - a `datetime.time` object


## `__eq__`
Equality can only be determined between instances of this class, as well as the `DatetimePeriod` class, since only these two classes contain information about the actual time in a day. In both cases, the instances will be tested for exactly equal start and end times.


## `__contains__`
Membership test can be done with instances of this class, the `DatetimePeriod` class, `datetime.datetime` and `datetime.time` objects; When membership test is done for a period, it assumes that the request is to check if the tested period exists WITHIN the temporal borders of this period, that is to say, whether the start and end times of the other period are after and before, respectively, of the same of this period.

```
        0800       Your period:          1700
        |==================================|
             1200 |=============| 1300
                         ^ The period you are testing
```


## `is_before`
```python
is_before(other: Union['TimePeriod', time]) -> bool
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `datetime.time`

### Returns:
- **boolean**

Test if this period exists at an earlier point in time than the provided object. This check will evaluate as True in the following scenario:
```
0800 This period: 1200
|===================|
               1200 |=============| 1500
                         ^ The other period
```


## `is_after`
```python
is_after(other: Union['TimePeriod', time]) -> bool
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `datetime.time`

### Returns:
- **boolean**

Test if this period exists at a later point in time than the provided object. This check will evaluate as True in the following scenario:
```
                1200  This period: 1500
                 |===================|
0800 |===========| 1200
           ^ The other period
```


## `overlaps_with`
```python
overlaps_with(other: Union['TimePeriod', 'DatetimePeriod']) -> bool
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

### Returns:
- **boolean**

Test if this period overlaps with another period that has begun before this one. This check will evaluate as True in the following scenario:
```
                        1000       This period:          1700
                        |==================================|
             0800 |=============| 1300
                         ^ The other period
```
The period that has begun first is considered the "main" period, even if it finishes before the end of this period, since it occupies an earlier point in time. Therefore, the current period, which has begun at a later point in time, is considered to be the overlapping one.


## `overlapped_by`
```python
overlapped_by(other: Union['TimePeriod', 'DatetimePeriod']) -> bool
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

### Returns:
- **boolean**

Test if this period is overlapped by the other period. This check will evaluate True in the following scenario:
```
           1000       This period:          1700
            |==================================|
                                1500 |=============| 1800
                                            ^ The other period
```
Since this period has begun first, it is considered the "main" one, and all other periods that begin after this one, are considered to be overlapping it.


## `get_overlap`
```python
get_overlap(other: Union['TimePeriod', 'DatetimePeriod']) -> Union['TimePeriod', None]
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

### Returns:
- `TimePeriod` - if there's an overlap between the two periods
- `None` - if the two periods do not overlap

Method returns the overlapping interval between the two periods as a new TimePeriod instance. On a timeline, the two periods can be illustrated as:
```
           0800              Period 1                1200
            |=========================================|
                               |============================|
                              1000       Period 2          1300
```
As seen, the two periods overlap in the time between 1000 and 1200, Therefore, you can use the `get_overlap` method to obtain the precise length of the overlapping interval. Since the overlap is always the same, regardless of the observer, the opposite action would have the same result.


## `get_disconnect`
```python
get_disconnect(other: Union['TimePeriod', 'DatetimePeriod']) -> Union['TimePeriod', None]:
```

### Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

### Returns:
- `TimePeriod` - the difference in time between the start of this period and the start of the other period
- `None` - if the two periods do not overlap

Method returns the disconnect interval from the point of view of the invoking period. This means the time disconnect from the start of this period until the start of the period to which this period is being compared to. Since the span of time is relative to each of the two periods, this method will always return different intervals. On a timeline, the two periods can be illustrated as:
```
           0800              Period 1                1200
            |=========================================|
                               |============================|
                              1000       Period 2          1300
```
From the point of view of Period 1, the disconnect between the two periods is between the time 0800 and 1000, however, from the point of view of Period 2, the disconnect between them is between the time 1200 and 1300.