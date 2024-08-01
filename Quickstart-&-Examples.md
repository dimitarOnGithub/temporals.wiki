# Quickstart

You can either import the classes themselves, if you know which one of the three you need, or use the `PeriodFactory` and let it provide you with the most suitable period for your needs.

## Period Factory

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

## Manual Period Definition 


 