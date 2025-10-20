# `TimeAmbiguityError`

## Import path
`from temporals.exceptions import TimeAmbiguityError`

---

Basically all of the methods in the `DatetimePeriod` class raise a `TimeAmbiguityError` under certain circumstances. If you're seeing that, it means that you have attempted to use a `time` or a `TimePeriod` in one way or another with the `DatetimePeriod` class.

`TimeAmbiguityError` occurs in a few different scenarios:

## Membership tests

The provided `time` or `TimePeriod` exists more than once in your `DatetimePeriod`. If we illustrate the two periods like this:
```
           0800               1700           Midnight        0800                   1700
            /========================================================================/ <- DatetimePeriod
               /======/                                            /======/            <- TimePeriod
             0900    1200                                        0900    1200
```
you can see how the TimePeriod occurs twice within the duration of the DateTimePeriod. While technically the membership operation succeeds, because the TimePeriod is *IN* the DatetimePeriod, it exists more than once so for the sake of consistency with how membership works for other periods, I decided it'd be best to raise an error.

If the time repetition doesn't concern you, you can easily handle the error and let your program continue with the flow.
```python
from datetime import time, datetime
from temporals import TimePeriod, DatetimePeriod
from temporals.exceptions import TimeAmbiguityError

dt_period = DatetimePeriod(start=datetime(2024, 1, 1, 8, 0),
                           end=datetime(2024, 1, 3, 12, 0)
                           )
time_period = TimePeriod(start=time(9, 0),
                         end=time(11, 0)
                         )

try:
    if time_period in dt_period:
        print("woohoo!")
except TimeAmbiguityError:
    print("not fatal")
```

## Overlaps

Apart from what has been said above about the `time` or `TimePeriod` repeating within the `DatetimePeriod`, there's also another situation in which you might see an error raised - if provided `TimePeriod` is ambiguous due to its start or end time.

This can occur when you're attempting to check if the `DatetimePeriod` is overlapped by or overlaps the `TimePeriod` and the latter could be in a state where it exists fully within the period but also overlaps it or is being overlapped by it at the same time. This is due to the fact that the `TimePeriod` only exists within a 24h day from and to midnight, while `DatetimePeriod` objects have a temporal awareness of the passage of time since they also contain a date.

For example, if you have a `DatetimePeriod` that starts on the 1st of January, 2024 at 0800 and ends on the 2nd of January, 2024 at 1200
```
2024-01-01 0800                                         2024-01-02 1200
    /==========================================================/
```
And then a `TimePeriod` that starts at 1000 and ends at 1400, the two periods would look like this on a timeline:
```
2024-01-01 0800                                         2024-01-02 1200
    /==========================================================/
       /=========/                                        /=========/
    1000       1400                                      1000      1400
```
This causes a time ambiguity because the `TimePeriod` both exists (on the 1st) and overlaps (on the 2nd) the `DatetimePeriod`

Another situation of the same would be an overnight period:
```
                2024-01-01 1000              Midnight                   2024-01-02 0800
                    /==========================================================/
                /=======/                                                   /======/
              0700    1200                                                0700    1200
```
In this case, the `TimePeriod` is both overlapped (on the 1st) and overlaps (on the 2nd).

And finally, here's another example of the same:
```
                2024-01-01 0600                Midnight               2024-01-02 1000
                    /==========================================================/
                        /=========/                                        /=========/
                      1000       1400                                    1000      1400
```

# `NonexistentTimeError`
## Import path
`from temporals.exceptions import NonexistentTimeError`

---

A `NonexistentTimeError` is raised when the `datetime.datetime` object provided as a start or an end to either of the datetime periods (`WallClockPeriod` and `AbsolutePeriod`) does not actually exist. Such a situation occurs when the clock is shifted forward, for example from 2 AM to 3 AM; in this case, all the possible time combinations between 02:00:00 and 02:59:59 do not actually exist since a second after 01:59:59, the actual time becomes 03:00:00.

