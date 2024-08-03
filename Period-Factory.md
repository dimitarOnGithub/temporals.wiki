The `PeriodFactory` provides you with a way to generate the most appropriate Period based not only on the `datetime` object provided, but also via a string via the `datetime.strptime` function.

# Basic Usage

## Direct Reflection Periods

The most basic way to use the Period Factory is to provide a `time`, `date` or `datetime` object from the `datetime` library and let the factory create the Period for you.

`time`
```python
from datetime import time
from temporals import PeriodFactory

a = time(10, 0)
b = time(12, 0)
c = PeriodFactory(a, b)  # TimePeriod(start=datetime.time(10, 0), end=datetime.time(12, 0))
```
`date`
```python
from datetime import date
from temporals import PeriodFactory

a = date(2024, 1, 1)
b = date(2024, 2, 1)
c = PeriodFactory(a, b)  # DatePeriod(start=datetime.date(2024, 1, 1), end=datetime.date(2024, 2, 1))
```
`datetime`
```python
from datetime import datetime
from temporals import PeriodFactory

a = datetime(2024, 1, 1, 10, 0)
b = datetime(2024, 1, 2, 14, 0)
c = PeriodFactory(a, b)  # DatetimePeriod(start=datetime.datetime(2024, 1, 1, 10, 0), end=datetime.datetime(2024, 1, 2, 14, 0))
```

## Forcing DatetimePeriod Creation

Additionally, you can set the `force_datetime` argument to `True` to ensure that the Period Factory always returns a `DatetimePeriod`.

⚠️ It's important to note that the returned DatetimePeriod imitates the Python's `datetime.strptime()` functionality, thus if you provide `time` object, the returned `datetime` will have its date set to 01/01/1900, and if you provide a `date` object, the time will be set to midnight (00:00)

```python
from datetime import time
from temporals import PeriodFactory

a = time(10, 0)
b = time(12, 0)
c = PeriodFactory(a, b, force_datetime=True)  # DatetimePeriod(start=datetime.datetime(1900, 1, 1, 10, 0), end=datetime.datetime(1900, 1, 1, 12, 0))
```

And vice versa with date

```python
from datetime import date
from temporals import PeriodFactory

a = date(2024, 1, 1)
b = date(2024, 2, 1)
c = PeriodFactory(a, b, force_datetime=True)  # DatetimePeriod(start=datetime.datetime(2024, 1, 1, 0, 0), end=datetime.datetime(2024, 2, 1, 0, 0))
```

## Automatic Discovery

Outside of an already defined `datetime` object, the Period Factory also accepts strings which in turn are being manipulated in an attempt to initialize them as `datetime`. The `get_datetime` function in the `utils` module performs a few iterations, both by referring to built-in `datetime` functions, as well as brute-forcing, over the string.

### Built-in

Each string is tested via the following methods:

- for time, `utils._test_time` which in turn invokes the `time.fromisoformat`;
- for date, `utils._test_date` which in turn invokes the `date.fromisoformat`, as well as `date.fromordinal`;
- for datetime, `utils._test_datetime`, which just like with date, invokes `datetime.fromisoformat` and `datetime.fromordinal`.

### Pattern Brute Forcing

The `utils` module also contains the following `list` variables:

- TIME_PATTERNS
- DATE_PATTERNS
- DATETIME_PATTERNS

Each variable holds various strings, each defined in a format as per the Python's `strptime`/`strftime` - https://docs.python.org/3/library/datetime.html#strftime-strptime-behavior

If the `get_datetime` function fails to create a datetime object from the built-it methods, it will iterate over all collected patterns from these 3 lists and attempt to create an object via `datetime.strptime`.

#### Overwriting Default Patterns

You can directly overwrite the pre-defined patterns by referring to the variable and setting the new list of patterns. It's important that the variable remains a list, otherwise the `get_datetime` function might throw a TypeError.

Here's an example:
```python
from temporals import utils, PeriodFactory

# Try to create an object from a string that surely won't match
period = PeriodFactory('13-30-00', '15-11-41')
# Error is raised -> ValueError: Failed to obtain a datetime object from provided string '13-30-00'

# Overwrite the TIME_PATTERNS list
utils.TIME_PATTERNS = ["%H-%M-%S"]

# Try again
period = PeriodFactory('13-30-00', '15-11-41')  # TimePeriod(start=datetime.time(13, 30), end=datetime.time(15, 11, 41))
```