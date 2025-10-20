# AbstractDuration
```python
from temporals.interfaces.period_duration import AbstractDuration
```

The `AbstractDuration` interface defines what the different duration implementing classes must provide.

# Properties

### `seconds`
The number of seconds in this duration

### `minutes`
The number of minutes in this duration

### `hours`
The number of hours in this duration

### `days`
The number of days in this duration

### `months`
The number of months in this duration

### `years`
The number of years in this duration

# Methods
## `isoformat`
```python
def isoformat(self, fold: bool) -> str:
        """ Implementing methods must return a string value that conforms to the ISO-8601 standard:
        https://en.wikipedia.org/wiki/ISO_8601#Durations

        Additionally, the `fold` parameter may be predefined/provided, when True, zero values should be omitted
        """
```

## `format`
```python
def format(self, pattern):
        """ A helper method that allows the user to provide a specific pattern for the output """
```