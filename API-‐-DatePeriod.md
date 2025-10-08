# DatePeriod API
The DatePeriod class is responsible for date periods

## Inheritance

* [AbstractPeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/interfaces/base_period.py#L5)
    * [AbstractDatePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/interfaces/date_period.py#L6)
        * [PyDatePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/interface.py#L52)
            * [DatePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/periods.py#L418)

## Constructor
```python
class DatePeriod(start: datetime.date, end: datetime.date)
```
Arguments:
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

Arguments:
- **other** - an instance of either `DatePeriod`, `DatetimePeriod`, `datetime.datetime` or `datetime.date`

Returns:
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

Arguments:
- **other** - an instance of either `DatePeriod`, `DatetimePeriod`, `datetime.datetime` or `datetime.date`

Returns:
- **boolean**

Test if this period exists at a later point in time than the provided object. This check will evaluate as True in the following scenario:
```
2024-01-01 Other period:  2024-01-10
|=============================|
                     2024-01-11 |=============| 2024-01-30
                                      ^ This period
```
⚠️ It is important to note that contrary to the `TimePeriod` implementation, the check here only succeeds if the day when this period starts is after the day when the other period ends (or after the day of the provided `datetime.date` and `datetime.datetime` objects). From a technical point of view, periods that share the same end-start day are overlapping as dates do not contain specific time information.


## `get_interim`
```python
get_interim(other: Union['DatePeriod', date]) -> Union['DatePeriod', None]
```

Arguments:
- **other** - an instance of either `DatePeriod` or `datetime.date`

Returns:
- `DatePeriod`, if the periods exist in a non-overlapping point in time;
- `None`, in all other cases

Method returns the DatePeriod between the start/end of the provided period, if `other` is a DatePeriod, or the DatePeriod between the point in time and the start/end of this period, depending on whether the same is occurring before the start of this period or after the end of it.
This method is intended to be used when the provided `other` does not exist within and does not overlap (or is being overlapped) by this period.

⚠️ It is important to note that the generation of the returned `DatePeriod` relies on the mentioned above `is_before` and `is_after` methods. As such, it is expected that the provided as parameter `DatePeriod` does not share a start/end date with this one.
```python
2024-01-01    DatePeriod     2024-01-05
|==================================|
                                       | 2024-01-10
                                 Point in time
```
The returned interim period is from 2024-01-05 to 2024-01-10.


## `overlaps_with`
```python
overlaps_with(other: Union['DatePeriod', 'DatetimePeriod']) -> bool
```

Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

Returns:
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

Arguments:
- **other** - an instance of either `DatePeriod` or `DatetimePeriod`

Returns:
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


## `to_wallclock`
```python
to_wallclock(specific_time: Union['interface.PyTimePeriod', time]) -> 'interface.PyWallClockPeriod'
```

Arguments:
- **specific_time** - an instance of either `TimePeriod` or `datetime.time`

Returns:
- `WallClockPeriod` - the period that has been generated by combing the start and end of this period and the provided object

Method allows you to combine the `DatePeriod` with either a `datetime.time` or a `TimePeriod` object and create a `WallClockPeriod` where the start and end match the start and end of this period. In the cases where the provided parameter is an instance of `datetime.time`, the returned period is within the same day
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
to_absolute(specific_time: Union['interface.PyTimePeriod', time], timezone: ZoneInfo) -> 'interface.PyAbsolutePeriod'
```

Arguments:
- **specific_time** - an instance of either `TimePeriod` or `datetime.time`
- **timezone** - an instance of ZoneInfo to which the `start` and `end` arguments of the generated `AbsolutePeriod` will be set

Returns:
- `AbsolutePeriod` - the period that has been generated by combing the start and end of this period and the provided object

Method allows you to combine the `DatePeriod` with either a `datetime.time` or a `TimePeriod` object and create a `AbsolutePeriod` where the start and end match the start and end of this period. In the cases where the provided parameter is an instance of `datetime.time`, the returned period is within the same day.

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


## `as_datetime`
```python
as_datetime() -> 'DatetimePeriod'
```

Returns this `DatePeriod` as an instance of `DatetimePeriod` with the start and end hours set to midnight.
```python
# A DatePeriod starting on 2024/01/01 and ending on 2024/01/05
date_period = DatePeriod(start=datetime.date(2024, 1, 1), end=datetime.date(2024, 1, 5))
dt_period = date_period.as_datetime()
print(dt_period)
# Output: 2024-01-01T00:00:00/2024-01-05T23:59:59
```