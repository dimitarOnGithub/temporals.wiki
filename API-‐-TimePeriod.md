# TimePeriod API
## Import path
`from temporals.pydatetime import TimePeriod`

---
The TimePeriod class is responsible for time periods within a 24-hour day. Overflowing periods should instead use the [`WallClockPeriod`](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-WallClockPeriod) or the [`AbsolutePeriod`](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-AbsolutePeriod)

## Inheritance

* [AbstractPeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/interfaces/base_period.py#L5)
    * [AbstractTimePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/interfaces/time_period.py#L5)
        * [PyTimePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/interface.py#L7)
            * [TimePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/periods.py#L11)


## Constructor
```python
class TimePeriod(start: datetime.time, end: datetime.time)
```
Arguments:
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

Arguments:
- **other** - an instance of either `TimePeriod` or `datetime.time`

Returns:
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

Arguments:
- **other** - an instance of either `TimePeriod` or `datetime.time`

Returns:
- **boolean**

Test if this period exists at a later point in time than the provided object. This check will evaluate as True in the following scenario:
```
                1200  This period: 1500
                 |===================|
0800 |===========| 1200
           ^ The other period
```


## `get_interim`
```python
get_interim(other: Union['TimePeriod', time]) -> Union['TimePeriod', None]
```

Arguments:
- **other** - an instance of either `TimePeriod` or `datetime.time`

Returns:
- `TimePeriod`, if the periods exist in a non-overlapping point in time;
- `None`, in all other cases

Method returns the TimePeriod between the start/end of the provided period, if `other` is a TimePeriod, or the TimePeriod between the point in time and the start/end of this period, depending on whether the same is occurring before the start of this period or after the end of it.
This method is intended to be used when the provided `other` does not exist within and does not overlap (or is
being overlapped) by this period.
```
1000       A TimePeriod          1700
|==================================|
                                       | 2000
                                 Point in time
```
In this case, since the _Point in Time_ exists after the defined TimePeriod, the returned interim period will be from 1700 to 2000, as that is the interim period of time between the two.


## `overlaps_with`
```python
overlaps_with(other: Union['TimePeriod', 'DatetimePeriod']) -> bool
```

Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `TimePeriod` or `DatetimePeriod`

Returns:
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


## `to_wallclock`
```python
to_wallclock(specific_date: Union['interface.PyDatePeriod', date]) -> 'interface.PyWallClockPeriod':
```

Arguments:
- **specific_date** - an instance of either `DatePeriod` or `datetime.date`

Returns:
- `WallClockPeriod` - a wall clock period that has been generated by combing the start and end of this period and the provided object

Method allows you to combine the `TimePeriod` with either a `datetime.date` or a `DatePeriod` object and create an `WallClockPeriod` where the start and end match the start and end of this period. In the cases where the provided parameter is an instance of `datetime.date`, the returned period is within the same day
```python
# A TimePeriod starting at 0800 and ending at 1200
time_period = TimePeriod(start=datetime.time(8, 0), end=datetime.time(12, 0))
# A DatePeriod starting at 2024-01-01 and ending at 2024-01-05
date_period = DatePeriod(start=datetime.date(2024, 1, 1), end=datetime.date(2024, 1, 5))
# The combined period starts at 0800 on the 2024-01-01 and ends at 1200 on the 2024-01-05
dt_period = time_period.to_wallclock(date_period)
print(dt_period)
# Output: 2024-01-01T08:00:00/2024-01-05T12:00:00
```


## `to_absolute`
```python
to_absolute(specific_date: Union['interface.PyDatePeriod', date], timezone: ZoneInfo) -> 'interface.PyAbsolutePeriod':
```

Arguments:
- **specific_date** - an instance of either `DatePeriod` or `datetime.date`
- **timezone** - an instance of ZoneInfo to which the `start` and `end` arguments of the generated `AbsolutePeriod` will be set

Returns:
- `AbsolutePeriod` - an absolute period that has been generated by combing the start and end of this period and the provided object

Method allows you to combine the `TimePeriod` with either a `datetime.date` or a `DatePeriod` object and create an `AbsolutePeriod` where the start and end match the start and end of this period. In the cases where the provided parameter is an instance of `datetime.date`, the returned period is within the same day.

By supplying the additional `timezone` parameter, the period's `Duration` will account for any timezone changes throughout the duration of the period.
```python
# A TimePeriod starting at 0800 and ending at 1200
time_period = TimePeriod(start=datetime.time(8, 0), end=datetime.time(12, 0))
# A DatePeriod starting at 2024-01-01 and ending at 2024-01-05
date_period = DatePeriod(start=datetime.date(2024, 1, 1), end=datetime.date(2024, 1, 5))
# Define the timezone to use
tz = ZoneInfo("Europe/Paris")
# The combined period starts at 0800 on the 2024-01-01 and ends at 1200 on the 2024-01-05
dt_period = time_period.to_absolute(date_period, tz)
print(dt_period)
# Output: 2024-01-01T08:00:00/2024-01-05T12:00:00
```