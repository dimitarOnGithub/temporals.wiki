# Quickstart

## TimePeriod

The `TimePeriod` class is specific to the `datetime.time` objects.

⚠️ This period works only for time within a 24h day that does not overflow into the next day, for such scenarios, see the Datetime periods below.

```python
from datetime import time
from temporals.pydatetime import TimePeriod

workday = TimePeriod(start=time(8, 0), end=time(18, 0))
```

## DatePeriod

The `DatePeriod` class is specific to the `datetime.date` objects.

```python
from datetime import date
from temporals.pydatetime import DatePeriod

time_off = DatePeriod(start=date(2024, 8, 1), end=date(2024, 8, 14))
```

## DatetimePeriod

The `DatetimePeriod`, as you probably guessed, is created out of `datetime.datetime` objects; it's important to note that this period serves as a parent to the `WallClockPeriod` and `AbsolutePeriod`, both of which inherit from it and are used to differentiate between wall clock and absolute periods.

You can still manually define a period using this class by updating the `account_dst` boolean flag (`False` for wall clock periods, `True` for absolute periods), however you'll be losing on the clarity what sort of a period you're working with 

```python
from datetime import datetime
from temporals.pydatetime import DatetimePeriod

takeoff = datetime(2024, 8, 2, 22, 11, 34)  # 22:11:34, 2nd of Aug 2024
landing = datetime(2024, 8, 3, 4, 55, 3)  # 04:55:03, 3rd of Aug 2024

flight = DatetimePeriod(start=takeoff, end=landing)
```

## WallClockPeriod

A wall clock period is one based on how we perceive time as per the actual clock - shifts in time back and forth (Daylight Savings) will not affect the generated duration of the period, for example:
```python
from datetime import datetime
from zoneinfo import ZoneInfo
from temporals.pydatetime import WallClockPeriod

# DST kicked in France in the morning of the 30th of March
paris_dst = WallClockPeriod(start=datetime(2025, 3, 30, 1, 0, tzinfo=ZoneInfo(key='Europe/Paris')),
                                 end=datetime(2025, 3, 30, 4, 0, tzinfo=ZoneInfo(key='Europe/Paris')))
print(paris_dst.duration)
# Output is - P0Y0M0DT3H0M0S
```

To instead create a period that accounts for said shift, use the:

## AbsolutePeriod

The absolute period accounts for shifts in time when DST occurs (adding an hour), however it will not raise an error when the opposite happens in the cases of repeating time ([Arie Bovenberg](https://dev.arie.bovenberg.net/) has a fantastic article on that on their website -> https://dev.arie.bovenberg.net/blog/python-datetime-pitfalls/#5-guessing-in-the-face-of-ambiguity), so it's up to you to define that upon the creation of your `datetime.datetime` objects.
```python
from datetime import datetime
from zoneinfo import ZoneInfo
from temporals.pydatetime import AbsolutePeriod

# At 2 AM, the clock shifts to 3 AM, so we might say that 3 hours have passed between 1 and 4, however it's actually just 2
period = AbsolutePeriod(start=datetime(2025, 3, 30, 1, 0, tzinfo=ZoneInfo(key='Europe/Paris')),
                                end=datetime(2025, 3, 30, 4, 0, tzinfo=ZoneInfo(key='Europe/Paris')))
print(period.duration)
# Output is - P0Y0M0DT2H0M0S
```

## Duration

Upon creation, each period creates a `Duration` object that is accessible via the `duration` attribute.

You can either create a Period and then access its `duration` attribute:
```python
from datetime import date
from temporals import DatePeriod

italy_visit = DatePeriod(start=date(2024, 8, 3), end=date(2024, 8, 10))
print(italy_visit.duration)
# P0Y0M7DT0H0M0S

# Or, in order to display only the non-nil values:
print(italy_visit.duration.isoformat(fold=True))
# 'P7D' 

# You can also provide a format following the standard Python datetime's strftime:
italy_visit.duration.format("We'll be in Italy for %d days")
# "We'll be in Italy for 7 days"
```