# PyAbsolutePeriod
```python
from temporals.pydatetime.interfaces import PyAbsolutePeriod
```

The `PyAbsolutePeriod` further narrows down the accepted and return types of the parameters provided to its methods, or their returns, to specific objects that are either part of the core Python `datetime` library or work specifically with it.

The interface inherits from the [`AbstractAbsolutePeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-Absolute-&-WallClock) interface, which in turn inherits from the main [`AbstractPeriod`](https://github.com/dimitarOnGithub/temporals/wiki/Interface-%E2%80%90-AbstractPeriod) interface.

# Properties

### `start`
```python
def start(self) -> datetime:
        ...
```

### `end`
```python
def end(self) -> datetime:
        ...
```

### `is_before`
```python
def is_before(self, other: 'PyDatePeriod' | 'PyAbsolutePeriod' | date | datetime) -> bool:
        ...
```

### `is_after`
```python
def is_after(self, other: PyDatePeriod' | 'PyAbsolutePeriod' | date | datetime) -> bool:
        ...
```

### `get_interim`
```python
def get_interim(self, other: 'PyAbsolutePeriod' | datetime) -> 'PyAbsolutePeriod' | None:
        ...
```

### `overlaps_with`
```python
def overlaps_with(self, other: 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `overlapped_by`
```python
def overlapped_by(self, other: 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod') -> bool:
        ...
```

### `get_overlap`
```python
def get_overlap(self, other: 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod'
                    ) -> 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod' | None:
        ...
```

### `get_disconnect`
```python
def get_disconnect(self, other: 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod'
                       ) -> 'PyTimePeriod' | 'PyDatePeriod' | 'PyAbsolutePeriod' | None:
        ...
```