# DatePeriod API
The DatePeriod class is responsible for date periods


## Constructor
```python
class DatePeriod(start: datetime.date, end: datetime.date)
```
#### Arguments:
- **start** - a `datetime.date` object
- **end** - a `datetime.date` object


## `__eq__`
Equality can only be determined between instances of this class, as well as the `DatetimePeriod` class, since only these two classes contain information about the actual date. In both cases, the instances will be tested for exactly equal start and end times.


## `__contains__`
Membership test can be done with instances of this class, the `DatetimePeriod` class, `datetime.datetime` and `datetime.date` objects; When membership test is done for a period, it assumes that the request is to check if the tested period exists WITHIN the temporal borders of this period, that is to say, whether the start and end date of the other period are after and before, respectively, of the same of this period.

```
        2024-01-01 Your period:        2024-03-01
        |==================================|
                |=============|     <---- The period you are testing
           2024-02-01     2024-02-10
```


## `is_before`
```python
is_before(other: Union['DatePeriod', 'DatetimePeriod', datetime, date]) -> bool
```

### Arguments:
- **other** - an instance of either `DatePeriod`, `DatetimePeriod`, `datetime.datetime` or `datetime.date`

### Returns:
- **boolean**

Test if this period exists at an earlier point in time than the provided object. This check will evaluate as True in the following scenario:
```
2024-01-01 This period:  2024-01-10
|=============================|
                     2024-01-11 |=============| 2024-01-30
                                      ^ The other period
```
⚠️ It is important to note that contrary to the `TimePeriod` implementation, the check here only succeeds if the day when this period ends is before the day when the other period begins (or before the day of the provided `datetime.date` and `datetime.datetime` objects). From a technical point of view, periods that share the same end-start day are overlapping as dates do not contain specific time information.


## `is_after`
```python
is_after(other: Union['DatePeriod', 'DatetimePeriod', datetime, date]) -> bool
```

### Arguments:
- **other** - an instance of either `DatePeriod`, `DatetimePeriod`, `datetime.datetime` or `datetime.date`

### Returns:
- **boolean**

Test if this period exists at a later point in time than the provided object. This check will evaluate as True in the following scenario:
```
2024-01-01 Other period:  2024-01-10
|=============================|
                     2024-01-11 |=============| 2024-01-30
                                      ^ This period
```
⚠️ It is important to note that contrary to the `TimePeriod` implementation, the check here only succeeds if the day when this period starts is after the day when the other period ends (or after the day of the provided `datetime.date` and `datetime.datetime` objects). From a technical point of view, periods that share the same end-start day are overlapping as dates do not contain specific time information.


## `overlaps_with`
```python
overlaps_with(other: Union['DatePeriod', 'DatetimePeriod']) -> bool
```

### Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

### Returns:
- **boolean**

Test if this period overlaps with another period that has begun before this one. This check will evaluate as True in the following scenario:
```
            2024-02-01      This period:      2024-03-01
                        |==================================|
                 |=============|   <------ The other period
            2024-01-15    2024-02-05
```
The period that has begun first is considered the "main" period, even if it finishes before the end of this period, since it occupies an earlier point in time. Therefore, the current period, which has begun at a later point in time, is considered to be the overlapping one.


## `overlapped_by`
```python
overlapped_by(other: Union['DatePeriod', 'DatetimePeriod']) -> bool
```

### Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

### Returns:
- **boolean**

Test if this period is overlapped by the other period. This check will evaluate True in the following scenario:
```
   2024-01-01      This period:      2024-01-31
                |==================================|
                                            |=============|   <------ The other period
                                        2024-01-20    2024-03-10
```
Since this period has begun first, it is considered the "main" one, and all other periods that begin after this one, are considered to be overlapping it.


## `get_overlap`
```python
get_overlap(other: Union['DatePeriod', 'DatetimePeriod']) -> Union['DatePeriod', None]
```

### Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

### Returns:
- `DatePeriod` - if there's an overlap between the two periods
- `None` - if the two periods do not overlap

Method returns the overlapping interval between the two periods as a new DatePeriod instance. On a timeline, the two periods can be illustrated as:
```
        2024-01-01      Period 1                2024-01-10
            |=========================================|
                               |============================================|
                         2024-01-05             Period 2              2024-01-15
```
As seen, the two periods overlap on the dates between 05/01/2024 and 10/01/2024, Therefore, you can use the `get_overlap` method to obtain the precise length of the overlapping interval. Since the overlap is always the same, regardless of the observer, the opposite action would have the same result.


## `get_disconnect`
```python
get_disconnect(other: Union['DatePeriod', 'DatetimePeriod']) -> Union['DatePeriod', None]
```

### Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

### Returns:
- `DatePeriod` - the difference in time between the start of this period and the start of the other period
- `None` - if the two periods do not overlap

Method returns the disconnect interval from the point of view of the invoking period. This means the date disconnect from the start of this period until the start of the period to which this period is being compared to. Since the span of time is relative to each of the two periods, this method will always return different intervals. On a timeline, the two periods can be illustrated as:
```
        2024-01-01      Period 1                2024-01-10
            |=========================================|
                               |============================================|
                         2024-01-05             Period 2              2024-01-15
```
From the point of view of Period 1, the disconnect between the two periods is between 01/01/2024 and 05/01/2024, however, from the point of view of Period 2, the disconnect between them is between 10/01/2024 and 15/01/2024.