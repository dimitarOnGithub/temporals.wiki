```python
from temporals import interfaces
```

The general interfaces define what a period should provide as properties and methods but do not define concrete parameters or return types. There are 6 different interfaces in the general category:

- [AbstractPeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractPeriod) - defines the absolute contract that each period must implement
- [AbstractTimePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractTimePeriod) - defines the contract for time periods
- [AbstractDatePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractDatePeriod) - defines the contract for date periods
- [AbstractWallClockPeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-Absolute-&-WallClock) - defines the contract for datetime periods which define a wall clock interval
- [AbstractAbsolutePeriod](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-Absolute-&-WallClock) - defines the contract for datetime periods which define an absolute interval
- [AbstractDuration](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractDuration) - defines the contract for the duration of each period


