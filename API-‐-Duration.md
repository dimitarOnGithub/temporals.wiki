# Duration API
The Duration class is always initialized upon the creation of a Period object. Additionally, you can create instances of this class by providing a start and end time via the constructor keywords.

It's important to note that the `Duration` class only provides precision down to the second, milli and macro seconds are discarded.

---

## Constructor
```python
class Duration(*, period: Period = None, start: time | date | datetime = None, end: time | date | datetime = None)
```
### Arguments:
⚠️ All non-keyword arguments are ignored.

- **period** - an instance of one of the periods provided by this library. If a period is provided to the constructor, the `start` and `end` parameters will be ignored, even if provided
- **start** - a `time`, `date` or `datetime` object from the `datetime` library
- **end** - a `time`, `date` or `datetime` object from the `datetime` library

### Raises:

- `ValueError` - if the provided parameters are not a Period or an instance of the objects outlined above.


Upon creation, the constructor will create a `datetime.timedelta` object by subtracting the start time/date/datetime (provided directly or of the period) from the end time/date/datetime (provided directly or of the period).

Afterwards, based on the total seconds of that timedelta object, the constructor will calculate the duration of the period with the biggest designator being a year and the smallest being a second.

---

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
