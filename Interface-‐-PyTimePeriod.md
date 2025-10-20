# PyTimePeriod
```python
from temporals.pydatetime.interfaces import PyTimePeriod
```

The `PyTimePeriod` further narrows down the accepted and return types of the parameters provided to its methods, or their returns, to specific objects that are either part of the core Python `datetime` library or work specifically with it.

The interface inherits from the [`AbstractTimePeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractTimePeriod) interface, which in turn inherits from the main [`AbstractPeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractPeriod) interface.

# Properties

### `start`
```python
def start(self) -> time:
        ...
```

### `end`
```python
def end(self) -> time:
        ...
```

### `is_before`
```python
def is_before(self, other: 'PyTimePeriod' | time) -> bool:
        ...
```

### `is_after`
```python
def is_after(self, other: 'PyTimePeriod' | time) -> bool:
        ...
```

### `get_interim`
```python
def get_interim(self, other: 'PyTimePeriod' | time) -> 'PyTimePeriod' | None:
        ...
```

### `overlaps_with`
```python
def overlaps_with(self, other: 'PyTimePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `overlapped_by`
```python
def overlapped_by(self, other: 'PyTimePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `get_overlap`
```python
def get_overlap(self, other: 'PyTimePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> 'PyTimePeriod' | None:
        ...
```

### `get_disconnect`
```python
def get_disconnect(self, other: 'PyTimePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> 'PyTimePeriod' | None:
        ...
```

### `to_wallclock`
```python
def to_wallclock(self, other: 'PyDatePeriod' | date) -> 'PyWallClockPeriod':
        ...
```

### `to_absolute`
```python
def to_absolute(self, other: 'PyDatePeriod' | date | timezone: ZoneInfo) -> 'PyAbsolutePeriod':
        ...
```