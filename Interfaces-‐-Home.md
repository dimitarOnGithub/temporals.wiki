The philosophy of the library is that there's a default set of interfaces that do not define concrete parameters or return types and then each implementation for a different datetime library (whether it's the core Python one or any of the OSS ones out there) will implement its own set of interfaces with more concrete parameter and return types.

As a quick example, take the `start` property from the `AbstractPeriod` interface which is the parent to all interfaces and implementations:
```python
@property
@abstractmethod
def start(self):
    """ Ensure instance remains read-only. Implementing a setter must return a new object """
```
As you can see, the property does not provide any information as to what type of data it'd return. This is intended in order to keep the interface as generic as possible. On the other hand, if you look at the core Python interface `PyTimePeriod`, you'll see that the `start` property in there indicates a return type of `datetime.time`:
```python
from datetime import time, date, datetime

@property
@abstractmethod
def start(self) -> time:
    ...
```

# General Interfaces

```python
from temporals import interfaces
```

The general interfaces define what a period should provide as properties and methods but do not define any types for accepted parameters nor return parameters. There are 6 different interfaces in the general category:

- [AbstractPeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractPeriod) - defines the absolute contract that each period must implement
- [AbstractTimePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractTimePeriod) - defines the contract for time periods
- [AbstractDatePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractDatePeriod) - defines the contract for date periods
- [AbstractWallClockPeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-Absolute-&-WallClock) - defines the contract for datetime periods which define a wall clock interval
- [AbstractAbsolutePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-Absolute-&-WallClock) - defines the contract for datetime periods which define an absolute interval
- [AbstractDuration](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractDuration) - defines the contract for the duration of each period

# Core Python `datetime` interfaces

```python
from temporals.pydatetime import interfaces
```

The interfaces part of the `pydatetime` package are focused on the core Python `datetime` library. The different interfaces available there are:

- [PyTimePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-PyTimePeriod)
- [PyDatePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-PyDatePeriod)
- [PyWallClockPeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-PyWallClockPeriod)
- [PyAbsolutePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-PyAbsolutePeriod)