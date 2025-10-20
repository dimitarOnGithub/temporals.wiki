# Duration API
## Import path
`from temporals.duration import Duration`

---
The Duration class is always initialized upon the creation of a Period object. Additionally, you can create instances of this class by providing the specific values via the constructor keywords.

:warning: Please note that the constructor performs **no** validation of the input values, they are set as-is. There are plans to offer different constructors down the line which will allow you to create instances of the this class based on a value (number of hours, days, etc.), however currently that does not exist.

It's also important to note that the `Duration` class only provides precision down to the second, milli and macro seconds are discarded.

---

## Constructor
```python
class Duration(total_seconds: int, years: int, months: int, days: int, hours: int, minutes: int, seconds: int)
```
### Arguments:

- **total_seconds** - total number of seconds in the duration, this value is a the final sum of adding up all the seconds, minutes, hours, days, months and years
- **years** - total number of years (where a year is 365 days)
- **months** - total number of months (this is an arbitrary number, the datetime periods make up a month by calculating the number of days + leap days that might exist, thus a month may be 28 days or it may be 31 days, value is absolute only in the context of a period)
- **days** - total number of days (this is an arbitrary number, the datetime periods make up the number of days by calculating the number of days + leap days that might exist and then reducing the number of days to fill up a month, value is absolute only in the context of a period)
- **hours** - total number of hours where 24h make a day
- **minutes** - total number of minutes where 60m make an hour
- **seconds** - total number of seconds where 60s make a minute

## `isoformat`
```python
isoformat(fold: bool = True) -> bool
```

### Arguments:
- **fold** - a boolean parameter, set to `True` by default

### Returns:
- **str** - the duration of the period 

Method to represent the duration in the ISO-8601 (https://en.wikipedia.org/wiki/ISO_8601#Durations) standard. By default, the `fold` parameter is set to True, so any nil values will not be pasted in the string

---

## `format`
```python
format(pattern: str) -> str
```

### Arguments:
- **pattern** - a string pattern similar to Python's datetime strp & strftime methods

### Returns:
- **str** - provided pattern with all matches replaced.

This method allows you to parse the string representation of the Duration instance any way you like. Imitating the `datetime.strftime` function, this method allows you to provide any pattern, or string, that contains one or more of the special format symbols.

Providing any of the following format codes will in turn replace the same:
| Directive | Meaning |
|---|---|
| %Y | Years |
| %m | Months |
| %W | Weeks |
| %d | Days |
| %H | Hours |
| %M | Minutes |
| %S | Seconds |
