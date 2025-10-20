# PyDatePeriod
```python
from temporals.pydatetime.interfaces import PyDatePeriod
```

The `PyDatePeriod` further narrows down the accepted and return types of the parameters provided to its methods, or their returns, to specific objects that are either part of the core Python `datetime` library or work specifically with it.

The interface inherits from the [`AbstractDatePeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractDatePeriod) interface, which in turn inherits from the main [`AbstractPeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractPeriod) interface.

# Properties

### `start`
```python
def start(self) -> date:
        ...
```

### `end`
```python
def end(self) -> date:
        ...
```

### `is_before`
```python
def is_before(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod' | datetime | date) -> bool:
        ...
```

### `is_after`
```python
def is_after(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod' | datetime | date) -> bool:
        ...
```

### `get_interim`
```python
def get_interim(self, other: 'PyDatePeriod' | date) -> 'PyDatePeriod' | None:
        ...
```

### `overlaps_with`
```python
def overlaps_with(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `overlapped_by`
```python
def overlapped_by(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `get_overlap`
```python
def get_overlap(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> 'PyDatePeriod' | None:
        ...
```

### `get_disconnect`
```python
def get_disconnect(self, other: 'PyDatePeriod' | 'PyWallClockPeriod' | 'PyAbsolutePeriod') -> 'PyDatePeriod' | None:
        ...
```

### `to_wallclock`
```python
def to_wallclock(self, other: 'PyTimePeriod' | time) -> 'PyWallClockPeriod':
        ...
```

### `to_absolute`
```python
def to_absolute(self, other: PyTimePeriod' | time, timezone: ZoneInfo) -> 'PyAbsolutePeriod':
        ...
```