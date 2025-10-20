# AbsolutePeriod API
## Import path
`from temporals.pydatetime import AbsolutePeriod`

---
The AbsolutePeriod class serves the purpose of representing a date and time as it'd be seen on the calendar and clock. This period does account for shifts in time as part of its `Duration` instance, thus a period defined for when the time shifts back or forward will have an extra duration of -1 or +1 hours (more or less) which accounts for the actual real world time that has passed.

# Inheritance

* [AbstractPeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/interfaces/base_period.py#L5)
    * [AbstractAbsolutePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/interface.py#L154)
        * [AbsolutePeriod](https://github.com/dimitarOnGithub/temporals/blob/main/temporals/pydatetime/periods.py#L1451)


# Constructor
```python
class AbsolutePeriod(start: datetime.datetime, end: datetime.datetime)
```
Arguments:
- **start** - a `datetime.datetime` object
- **end** - a `datetime.datetime` object

## Raises

`NonexistentTimeError` - see [NonexistentTimeError](https://github.com/dimitarOnGithub/temporals/wiki/Errors#nonexistenttimeerror)

---

# Properties

- `start` - returns the `datetime.datetime` object which was provided to the constructor
- `end` - returns the `datetime.datetime` object which was provided to the constructor
- `duration` - returns the [`Duration`](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-Duration) instance which was generated for the period

# Methods

## `_time_repeats`
```python
_time_repeats(_t: time | TimePeriod) -> bool
```

Arguments:
- **_t** - an instance of either `datetime.time` or `TimePeriod`

Returns:
- **boolean**

Internal method that checks if the provided `time` or `TimePeriod` will repeat within the duration of this period. This method is invoked by the membership functionality (`__contains__`), `overlaps_with` and `overlapped_by` methods.

- for `datetime.time` objects:
    - In all cases where this period is equal to or longer than 2 days (48h), this method will return True;
    - For 1 day long periods (24h) or shorter, if the time is within the start and end of this period, it will return True;

- for `TimePeriod` objects:
    - In all cases where this period is longer than 2 days (over 72h), it will return True;
    - In cases where the period is 2 days long (up to 72h), it will only return True if the TimePeriod does NOT start AND end before and after, respectively, this period.
    - In cases of 1 day long (up to 48h) periods, it will only return True if the TimePeriod does not either start before this period, or end after it.

It is important to remember that this method only checks FULL repetition, meaning this:
```
           0800               1700           Midnight        0800                   1700
            /========================================================================/ <- This Period
               /======/                                            /======/            <- TimePeriod
             0900    1200                                        0900    1200

         Cases of partially overlapping, but not fully, will return False:
           0800               1700           Midnight        0800                   1700
            /========================================================================/         <- This Period
         /=============================/                   /=============================/     <- TimePeriod
        0700                         2000                0700                           2000
```

---

## `__eq__`
Equality can be determined between this class and any other of the Period classes, since this class contains the most complete information of a period in time:
- For instances of `TimePeriod`, equality will be measured in terms of hours;
- For instances of `DatePeriod`, equality will be measured in terms of dates;
- For instances of this class, equality will be measured for both.

---

## `__contains__`
Membership test can be done with instances of this class, the `DatePeriod` and `TimePeriod` classes, `datetime.datetime`, `datetime.date` and `datetime.time` objects; When membership test is done for a period, it assumes that the request is to check if the tested period exists WITHIN the temporal borders of this period, that is to say, whether the start and end time and/or date of the other period are after and before, respectively, of the same of this period.

Raises:
- `TimeAmbiguityError` - raised if the duration of this period is longer than a day and either a `TimePeriod` is tested, or an instance of `datetime.time` that falls within the start and end of this period. Also see: https://github.com/dimitarOnGithub/temporals/wiki/Misc for more information.

```
       2024-01-01 08:00 Your period: 2024-03-01 08:00
            |==================================|
                    |=============|     <---- The period you are testing
        2024-02-01 08:00   2024-02-15 08:00
```

---

## `is_before`
```python
is_before(other: other: 'DatePeriod' | 'AbsolutePeriod' | date | datetime) -> bool
```

Arguments:
- **other** - an instance of either `DatePeriod`, `AbsolutePeriod`, `datetime.datetime` or `datetime.date`

Returns:
- **boolean**

Test if this period exists at an earlier point in time than the provided object. This check will evaluate as True in the following scenario:
```
2024-01-01 08:00 This period:  2024-01-01 12:00
|===========================================|
                           2024-01-01 12:00 |=============| 2024-01-01 17:00
                                                   ^ The other period
```
⚠️ It is important to note that when the check is performed for `DatePeriod` and `datetime.date` objects, it is assumed that the end of this period is in the previous calendar day. Since dates do not contain time information, it is false to assume that a period ending on the 1st of January at 06:00 AM can be considered as being before the 1st of January. `AbsolutePeriod` and `datetime.datetime` objects are checked with a `<=` operator.

---

## `is_after`
```python
is_after(other: 'DatePeriod' | 'AbsolutePeriod' | date | datetime) -> bool
```

Arguments:
- **other** - an instance of either `DatePeriod`, `AbsolutePeriod`, `datetime.datetime` or `datetime.date`

Returns:
- **boolean**

Test if this period exists at a later point in time than the provided object. This check will evaluate as True in the following scenario:
```
2024-01-01 08:00 Other period:  2024-01-01 12:00
|===========================================|
                           2024-01-01 12:00 |=============| 2024-01-01 17:00
                                                   ^ This period
```
⚠️ It is important to note that when the check is performed for `DatePeriod` and `datetime.date` objects, it is assumed that the start of this period is in the next calendar day. Since dates do not contain time information, it is false to assume that a period starting on the 1st of January at 06:00 AM can be considered as being after the 1st of January. `AbsolutePeriod` and `datetime.datetime` objects are checked with a `<=` operator.

---

## `get_interim`
```python
get_interim(other: 'AbsolutePeriod' | datetime) -> 'AbsolutePeriod' | None:
```

Arguments:
- **other** - an instance of either `AbsolutePeriod` or `datetime.datetime`

Returns:
- `AbsolutePeriod`, if the periods exist in a non-overlapping state
- `None`, in all other cases

Method returns the `AbsolutePeriod` between the start/end of the provided period, if `other` is a `AbsolutePeriod`, or the `AbsolutePeriod` between the point in time and the start/end of this period, depending on whether the same is occurring before the start of this period or after the end of it.
This method is intended to be used when the provided `other` does not exist within and does not overlap (or is
being overlapped) by this period.
```python
# A AbsolutePeriod starting at midnight on 2024/01/01 and ending at 23:59:59 on 2024/01/05
first = AbsolutePeriod(start=datetime.datetime(2024, 1, 1, 0, 0), end=datetime.datetime(2024, 1, 5, 23, 59, 59))
# A AbsolutePeriod starting at midnight on the 2024/01/06
second = AbsolutePeriod(start=datetime.datetime(2024, 1, 6, 0, 0, 0), end=datetime.datetime(2024, 1, 6, 8, 0, 0))
# Get the interim period
interim = first.get_interim(second)
print(interim)
# Output: 2024-01-05T23:59:59/2024-01-06T00:00:00
# As expected, the interim is just one second 
```

---

## `overlaps_with`
```python
overlaps_with(other: 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod') -> bool
```

Arguments:
- **other** - an instance of either `TimePeriod`, `DatePeriod` or `AbsolutePeriod`

Returns:
- **boolean**

Raises:
- `TimeAmbiguityError` - if the provided period is a `TimePeriod` and it either exists twice within this period or its start or end time are ambiguous, see https://github.com/dimitarOnGithub/temporals/wiki/Misc


Test if this period overlaps with another period that has begun before this one. This check will evaluate as True in the following scenario:
```
            2024-02-01 0800  This period:   2024-03-01 1700
                            |==================================|
                     |============================|   <------ The other period
            2024-02-01 0600             2024-02-01 1300
```
The period that has begun first is considered the "main" period, even if it finishes before the end of this period, since it occupies an earlier point in time. Therefore, the current period, which has begun at a later point in time, is considered to be the overlapping one.

---

## `overlapped_by`
```python
overlapped_by(other: 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod') -> bool
```

Arguments:
- **other** - an instance of either `TimePeriod`, `DatePeriod` or `AbsolutePeriod`

Returns:
- **boolean**

Raises:
- `TimeAmbiguityError` - if the provided period is a `TimePeriod` and it either exists twice within this period or its start or end time are ambiguous, see https://github.com/dimitarOnGithub/temporals/wiki/Misc


Test if this period is overlapped by the other period. This check will evaluate True in the following scenario:
```
          2024-01-01 0800   This period:  2024-01-01 1700
                |==================================|
                        |=====================================|   <------ The other period
                2024-01-01 1200                    2024-01-01 2300
```
Since this period has begun first, it is considered the "main" one, and all other periods that begin after this one, are considered to be overlapping it.

---

## `get_overlap`
```python
get_overlap(other: 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod') -> 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod' | None
```

Arguments:
- **other** - an instance of either `TimePeriod`, `DatePeriod` or `AbsolutePeriod`

Returns:
- `TimePeriod` or `DatePeriod` or `AbsolutePeriod` - if the other period is an instance of that class;
- `None` - if there's no overlap between the periods.

Raises:
- `TimeAmbiguityError` - if the provided period is a `TimePeriod` and it either exists twice within this period or its start or end time are ambiguous, see https://github.com/dimitarOnGithub/temporals/wiki/Misc; this method invokes the overlap checks described above and they raise the error.


Method returns the overlapping interval between the two periods as a new period instance. Returned object will be an instance of the class that's being tested.
```
    2024/01/01 0800       This Period         2024/01/01 1200
            |=========================================|
                               |============================|
                              1000       TimePeriod        1300

```
As seen, the two periods overlap between 1000 and 1200, therefore, you can use the `get_overlap` method to obtain the precise length of the overlapping interval. Since the overlap is always the same, regardless of the observer, the opposite action would have the same result.

---

## `get_disconnect`
```python
get_disconnect(other: 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod') -> 'TimePeriod' | 'DatePeriod' | 'AbsolutePeriod' | None
```

Arguments:
- **other** - an instance of either `TimePeriod`, `DatePeriod` or `AbsolutePeriod`

Returns:
- `TimePeriod` or `DatePeriod` or `AbsolutePeriod` - if the other period is an instance of that class;
- `None` - if there's no overlap between the periods.

Raises:
- `TimeAmbiguityError` - if the provided period is a `TimePeriod` and it either exists twice within this period or its start or end time are ambiguous, see https://github.com/dimitarOnGithub/temporals/wiki/Misc; this method invokes the overlap checks described above and they raise the error.


Method returns the disconnect interval from the point of view of the invoking period. This means the date disconnect from the start of this period until the start of the period to which this period is being compared to. Since the span of time is relative to each of the two periods, this method will always return different intervals. On a timeline, the two periods can be illustrated as:
```
    2024/01/01 0800       This Period         2024/01/01 1200
            |=========================================|
                               |============================|
                              1000       TimePeriod        1300

```
From the point of view of this period, the disconnect between the two periods is between 0800 and 1000, however, from the point of view of the TimePeriod, the disconnect between them is between 1200 and 1300.