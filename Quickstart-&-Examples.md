# Quickstart

You can either import the classes themselves, if you know which one of the three you need, or use the `PeriodFactory` and let it provide you with the most suitable period for your needs.

# Period Factory

The `PeriodFactory` class allows you to automatically receive a Period object based on the start and end objects you've provided: 
- `time` objects will return an instance of the `TimePeriod` class
```python
>>> from datetime import time
>>> from temporals import PeriodFactory
>>> a
datetime.time(10, 0)
>>> b
datetime.time(12, 0)
>>> c = PeriodFactory(a, b)
>>> c
TimePeriod(start=datetime.time(10, 0), end=datetime.time(12, 0))
```

- `date` of `DatePeriod`
```python
>>> from datetime import date
>>> from temporals import PeriodFactory
>>> a
datetime.date(2024, 1, 1)
>>> b
datetime.date(2024, 2, 1)
>>> c = PeriodFactory(a, b)
>>> c
DatePeriod(start=datetime.date(2024, 1, 1), end=datetime.date(2024, 2, 1))
```

- `datetime` of `DatetimePeriod`
```python
>>> from datetime import datetime
>>> from temporals import PeriodFactory
>>> a = datetime(2024, 1, 1, 10, 0)
>>> b = datetime(2024, 1, 2, 14, 0)
>>> a
datetime.datetime(2024, 1, 1, 10, 0)
>>> b
datetime.datetime(2024, 1, 2, 14, 0)
>>> c = PeriodFactory(a, b)
>>> c
DatetimePeriod(start=datetime.datetime(2024, 1, 1, 10, 0), end=datetime.datetime(2024, 1, 2, 14, 0))
```


Additionally, you can set the `force_datetime` argument to `True`, to enforce the creation of a `DatetimePeriod`, regardless of the type of the values provided.

```python
>>> from datetime import time
>>> from temporals import PeriodFactory
>>> a
datetime.time(10, 0)
>>> b
datetime.time(12, 0)
>>> c = PeriodFactory(a, b, force_datetime=True)
>>> c
DatetimePeriod(start=datetime.datetime(1900, 1, 1, 10, 0), end=datetime.datetime(1900, 1, 1, 12, 0))
```

#### See <add url to PeriodFactory docs> for more information

# Manual Period Definition 

If you're aware of what exact type of a `datetime` object you have and the specific period you need, you can manually create the objects yourself

## TimePeriod

The `TimePeriod` class is specific to the `datetime.time` objects.

⚠️ This period works only for time within a 24h day that does not overflow into the next day, for such scenarios, use `DatetimePeriod`

```python
from datetime import time
from temporals import TimePeriod

workday = TimePeriod(start=time(8, 0), end=time(18, 0))
```

## DatePeriod

The `DatePeriod` class is specific to the `datetime.date` objects.

```python
from datetime import date
from temporals import DatePeriod

time_off = DatePeriod(start=date(2024, 8, 1), end=date(2024, 8, 14))
```

## DatetimePeriod

The `DatetimePeriod`, as you probably guessed, is created out of `datetime.datetime` objects.

```python
from datetime import datetime
from temporals import DatetimePeriod

takeoff = datetime(2024, 8, 2, 22, 11, 34)  # 22:11:34, 2nd of Aug 2024
landing = datetime(2024, 8, 3, 4, 55, 3)  # 04:55:03, 3rd of Aug 2024

flight = DatetimePeriod(start=takeoff, end=landing)
```

## Duration

Upon creation, each period creates a `Duration` object that is accessible via the `duration` attribute. This class does the calculation of the length of the defined period. Since the calculation is performed based on the `datetime.timedelta` of each period's start to end, it automatically accounts for leap years as well.

You can either create a Period and then access its `duration` attribute:
```python
from datetime import date
from temporals import DatePeriod

italy_visit = DatePeriod(start=date(2024, 8, 3), end=date(2024, 8, 10))
print(italy_visit.duration)
# P0Y0M1W0DT0H0M0S
# Or, in order to display only the non-nil values:
print(italy_visit.duration.isoformat(fold=True))
# 'P1W' 
```

Or create it directly by providing one of the `datetime` objects:

⚠️ You must pass the start and end `datetime` object via the `start=` and `end=` keywords.
```python
from datetime import time, date, datetime
from temporals import Duration

# Time Duration
a_time = time(10, 0)
b_time = time(12, 0)
time_dur = Duration(start=a_time, end=b_time)
print(time_dur.isoformat())
# PT2H

# Date Duration
a_date = date(2024, 8, 3)
b_date = date(2024, 8, 4)
date_dur = Duration(start=a_date, end=b_date)
print(date_dur.isoformat())
# P1D

# Datetime Duration
a_dt = datetime(2024, 8, 3, 10, 0, 0)
b_dt = datetime(2024, 8, 4, 12, 0, 0)
dt_dur = Duration(start=a_dt, end=b_dt)
print(dt_dur.isoformat())
# P1DT2H
```