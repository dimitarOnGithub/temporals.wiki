# Quickstart

## TimePeriod

The `TimePeriod` class is specific to the `datetime.time` objects.

⚠️ This period works only for time within a 24h day that does not overflow into the next day, for such scenarios, see the two datetime  periods (wall clock and absolute) below.

```python
from datetime import time
from temporals.pydatetime import TimePeriod

workday = TimePeriod(start=time(8, 0), end=time(18, 0))

# Display as a time interval
str(workday)
# Output is '08:00:00/18:00:00'

# Get a total length of the duration of that period
workday.duration.isoformat()
# Output is 'PT10H'
```

## DatePeriod

The `DatePeriod` class is specific to the `datetime.date` objects.

```python
from datetime import date
from temporals.pydatetime import DatePeriod

time_off = DatePeriod(start=date(2024, 8, 1), end=date(2024, 8, 14))

# Since all periods have a `duration` property, we can view the very same information for this period as for the TimePeriod above
str(time_off)
# '2024-08-01/2024-08-14'

# If you prefer, you can pass `fold=False` to the .isoformat() method of the `duration` property to get a full representation
# of the period's duration
# with fold
time_off.duration.isoformat()
# 'P13D'

# without fold
time_off.duration.isoformat(fold=False)
# 'P0Y0M13DT0H0M0S'
```

## WallClockPeriod

The `WallClockPeriod`, as you probably guessed, is created out of `datetime.datetime` objects. It represent an interval of time as tracked by as clock on the wall, this means that it is affected by time shifts (daylight savings) but does not account for their total duration (shifting the time back or forth will not respectively decrease or increase the period's duration.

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

Upon creation, each period creates a `Duration` object that is accessible via the `duration` attribute. Since instances of this class are created by the different periods mentioned above, the class itself does not calculation, or input verification, whatsoever on its length and provided values. There's currently no additional constructors that allow you to create an instance of this class from a specific value (number of seconds, minutes, hours or days, etc.).

You can either create a Period and then access its `duration` attribute:
```python
from datetime import date
from temporals import DatePeriod

italy_visit = DatePeriod(total_seconds=604800, years=0, months=0, days=7, hours=0, minutes=0, seconds=0)
print(italy_visit.duration)
# P0Y0M7DT0H0M0S

# Or, in order to display only the non-nil values:
print(italy_visit.duration.isoformat(fold=True))
# 'P7D' 

# You can also provide a format following the standard Python datetime's strftime:
italy_visit.duration.format("We'll be in Italy for %d days")
# "We'll be in Italy for 7 days"
```