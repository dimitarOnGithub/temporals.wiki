# About

The `temporals` package aim is to provide a utility layer on top of the Python's built-in `datetime` module and allow the user to define time, date and datetime periods (intervals).

Users have a choice between a couple of flavours of different periods:

- `TimePeriod` - useful for an interval of time within a 24h day (starting at midnight and ending at 23:59:59 on the same day)
- `DatePeriod` - useful for an interval of time within a calendar date (2024-01-01 to 2024-01-30)
- `WallClockPeriod` - useful for an interval of time with a specific time and date information; this period does not account for timezone shifts in time and represents a period of time as seen on a wall clock
- `AbsolutePeriod` - useful for an interval of time with a specific time and date information, however this period will account for any time shifts that have occurred in the space of time between its start and end and represent the absolute amount of time that has passed irrelevant to what a wall clock would show.

Each of the periods above also provides the user with an instance of the `Duration` class which represents the elapsed time as per the type of period that was instantiated.

For a quick start and a simple breakdown of how each period operates, check out the [Quickstart & Examples](https://github.com/dimitarOnGithub/temporals/wiki/Quickstart-&-Examples) page.

You'd be able to find an in-depth dive into the API of each period via the links below.

# Installation

You can install the package from the PIP:
```
pip install temporals
```

# Documentation

### [Quickstart & Examples](https://github.com/dimitarOnGithub/temporals/wiki/Quickstart-&-Examples)
### [Interfaces](https://github.com/dimitarOnGithub/temporals/wiki/Interfaces-%E2%80%90-Home)
### API
#### [Time Period](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-TimePeriod)
#### [Date Period](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-DatePeriod)
#### [Wall Clock Period](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-WallClockPeriod)
#### [Absolute Period](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-AbsolutePeriod)
#### [Duration](https://github.com/dimitarOnGithub/temporals/wiki/API-%E2%80%90-Duration)
### [Errors](https://github.com/dimitarOnGithub/temporals/wiki/Errors)