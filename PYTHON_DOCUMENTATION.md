# Python documentation from basic to advanced

## Getting started

Python is a readable, general-purpose language used for web apps, data work, automation and AI. Install the latest Python 3 from [python.org](https://www.python.org/downloads/).

```bash
python --version        # use python3 on macOS and Linux
python                  # interactive shell (REPL); exit() to quit
python hello.py         # run a script
```

Give each project its own virtual environment so its packages stay separate:

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
python -m pip install requests
```

Your first program:

```python
# hello.py
name = input("What is your name? ")
print(f"Hello, {name}!")
```

Python marks blocks by indentation, not braces. Use 4 spaces. Comments start with `#`.

## Basics

### Variables and types

A variable is a name bound to an object. You do not declare its type.

```python
age = 25              # int
price = 9.99          # float
name = "Asha"         # str
active = True         # bool
nothing = None        # NoneType

print(type(age))      # <class 'int'>
print(int("42") + 1)  # 43, explicit conversion
```

### Operators

| Kind | Operators | Example |
| --- | --- | --- |
| Arithmetic | `+ - * / // % **` | `7 // 2` gives `3` |
| Comparison | `== != < > <= >=` | `1 < x < 10` |
| Logical | `and or not` | `a and not b` |
| Membership | `in`, `not in` | `"a" in "cat"` |
| Identity | `is`, `is not` | `x is None` |

### Strings

```python
s = "  Hello, World  "
print(s.strip().lower())      # hello, world
print(s.split(","))           # ['  Hello', ' World  ']
print("-".join(["a", "b"]))   # a-b
print("Python"[0:3])          # Pyt
print("Python"[::-1])         # nohtyP
print(f"{3.14159:.2f}")       # 3.14
```

### Control flow

```python
score = 72
if score >= 80:
    grade = "A"
elif score >= 60:
    grade = "B"
else:
    grade = "C"

for i in range(3):            # 0, 1, 2
    print(i)

n = 3
while n > 0:
    n -= 1

for i, color in enumerate(["red", "green"], start=1):
    print(i, color)
```

`break` leaves a loop, `continue` skips to the next pass, and `pass` does nothing. Empty values such as `0`, `""`, `[]` and `None` count as false.

## Data structures

Pick the container by whether you need order, changes, unique items or lookup by key.

| Type | Ordered | Mutable | Duplicates | Use it for |
| --- | --- | --- | --- | --- |
| `list` `[1, 2]` | Yes | Yes | Yes | A sequence that changes |
| `tuple` `(1, 2)` | Yes | No | Yes | A fixed record |
| `set` `{1, 2}` | No | Yes | No | Uniqueness, fast membership |
| `dict` `{"a": 1}` | By insertion | Yes | Keys unique | Lookup by key |

```python
nums = [3, 1, 2]
nums.append(4)
nums.sort()                  # [1, 2, 3, 4]

point = (10, 20)
x, y = point                 # unpacking
first, *rest = nums          # 1, [2, 3, 4]

a, b = {1, 2, 3}, {3, 4}
print(a | b, a & b, a - b)   # union, intersection, difference

user = {"name": "Asha", "age": 25}
print(user.get("city", "unknown"))
for key, value in user.items():
    print(key, value)
```

### Comprehensions

A comprehension builds a container from a loop in one expression.

```python
squares = [n * n for n in range(10)]
evens = [n for n in range(10) if n % 2 == 0]
lengths = {w: len(w) for w in ["hi", "python"]}
initials = {w[0] for w in ["apple", "avocado", "banana"]}
```

Assignment does not copy. After `b = a`, both names refer to the same list. Use `a.copy()` or `copy.deepcopy(a)` for nested data.

## Functions, modules, files and errors

### Functions

```python
def greet(name, greeting="Hello"):
    """Return a greeting for name."""
    return f"{greeting}, {name}"

greet("Ravi")
greet("Ravi", greeting="Namaste")

def report(*args, **kwargs):     # any number of arguments
    print(args, kwargs)

by_length = sorted(["ccc", "a", "bb"], key=lambda w: len(w))
```

Names are looked up in this order: local, enclosing, global, built-in. Never use a mutable default such as `items=[]`, because it is shared between calls. Use `None` and create the list inside.

### Modules and packages

A module is a `.py` file, and a package is a folder of modules.

```python
# mathutils.py
def double(x):
    return x * 2

if __name__ == "__main__":   # runs only when executed directly
    print(double(5))
```

```python
# main.py
import mathutils
from mathutils import double
```

### Files

`with` closes the file for you, even if an error occurs.

```python
import json
from pathlib import Path

with open("notes.txt", "w", encoding="utf-8") as f:
    f.write("first line\n")

with open("notes.txt", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip())

path = Path("data") / "user.json"
path.parent.mkdir(exist_ok=True)
path.write_text(json.dumps({"name": "Asha"}), encoding="utf-8")
```

### Exceptions

```python
class InsufficientFunds(Exception):
    pass

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFunds(f"balance is only {balance}")
    return balance - amount

try:
    withdraw(100, 500)
except InsufficientFunds as err:
    print("Failed:", err)
else:
    print("Done")          # no exception
finally:
    print("Always runs")
```

Catch specific exceptions. A bare `except:` hides bugs and even blocks Ctrl+C.

## Object-oriented programming

A class bundles data (attributes) with behavior (methods). `self` is the instance the method was called on.

```python
class Account:
    bank = "Everest Bank"              # class attribute, shared

    def __init__(self, owner, balance=0):
        self.owner = owner             # instance attributes
        self._balance = balance        # _ means internal by convention

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("amount must be positive")
        self._balance += amount

    @classmethod
    def empty(cls, owner):
        return cls(owner)

    @staticmethod
    def is_valid(amount):
        return amount > 0

    def __repr__(self):
        return f"{type(self).__name__}({self.owner!r}, {self._balance})"
```

### Inheritance

```python
class Savings(Account):
    def __init__(self, owner, balance=0, rate=0.05):
        super().__init__(owner, balance)
        self.rate = rate

    def add_interest(self):
        self.deposit(self.balance * self.rate)

s = Savings("Mina", 1000)
s.add_interest()
print(s)                  # Savings('Mina', 1050.0)
```

Prefer composition (an object holding another) when the relationship is not truly “is a”.

### Special methods and dataclasses

Special methods let your objects work with built-in syntax: `__str__`, `__len__`, `__eq__`, `__lt__`, `__add__`, `__iter__`. For classes that mainly hold data, `dataclass` writes the boilerplate.

```python
from dataclasses import dataclass, field

@dataclass(order=True)
class Student:
    name: str
    score: int = 0
    tags: list[str] = field(default_factory=list)
```

For a shared interface, use `abc.ABC` with `@abstractmethod`, or `typing.Protocol` to match by shape without inheriting.

## Advanced features

### Iterators and generators

A generator produces values one at a time with `yield`, so large data never sits in memory all at once.

```python
def read_large(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip()

total = sum(n * n for n in range(1_000_000))   # generator expression

it = iter([1, 2])
print(next(it), next(it))                      # 1 2
```

### Decorators

A decorator wraps a function to add behavior. A closure is what lets the wrapper remember the original.

```python
import time
from functools import wraps

def timed(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {time.perf_counter() - start:.4f}s")
    return wrapper

@timed
def work():
    return sum(range(100_000))
```

### Context managers

```python
from contextlib import contextmanager

@contextmanager
def section(title):
    print("start", title)
    try:
        yield
    finally:
        print("end", title)

with section("load"):
    pass
```

### Type hints

Hints document intent and are checked by tools such as mypy or pyright. Python does not enforce them at run time. The `[T]` syntax needs Python 3.12 or later.

```python
def first[T](items: list[T]) -> T | None:
    return items[0] if items else None
```

### Pattern matching (3.10+)

```python
def handle(command):
    match command.split():
        case ["go", direction]:
            return f"moving {direction}"
        case ["take", *items] if items:
            return f"taking {', '.join(items)}"
        case ["quit" | "exit"]:
            return "bye"
        case _:
            return "unknown"
```

### Under the hood

- Everything is an object, including functions and classes.
- Descriptors (`__get__`, `__set__`) power properties and methods.
- `__slots__` fixes an object’s attributes and saves memory.
- Metaclasses control how classes are created. `__init_subclass__` or a class decorator is usually simpler.

## Concurrency and async

Choose the model by what your program waits on.

| Workload | Tool | Why |
| --- | --- | --- |
| Many network or disk waits | `asyncio` | One thread switches between thousands of tasks |
| Blocking libraries that wait | `ThreadPoolExecutor` | Threads wait in parallel |
| Heavy computation | `ProcessPoolExecutor` | Separate processes use several CPU cores |

In the standard CPython build, the global interpreter lock (GIL) lets only one thread run Python code at a time. Recent versions also offer an optional free-threaded build without it.

```python
import asyncio

async def fetch(name, delay):
    await asyncio.sleep(delay)          # stands in for a network call
    return f"{name} done"

async def main():
    async with asyncio.TaskGroup() as tg:     # Python 3.11+
        a = tg.create_task(fetch("a", 1))
        b = tg.create_task(fetch("b", 1))
    print(a.result(), b.result())       # about 1 second, not 2

asyncio.run(main())
```

```python
from concurrent.futures import ProcessPoolExecutor

def square(n):
    return n * n

if __name__ == "__main__":              # required on Windows and macOS
    with ProcessPoolExecutor() as pool:
        print(list(pool.map(square, range(10))))
```

Protect data shared between threads with `threading.Lock`, or pass it through a `queue.Queue`. Never call `time.sleep` inside async code, because it freezes every task.

## Professional Python

### Standard library

| Module | Purpose |
| --- | --- |
| `pathlib`, `shutil` | Paths and file operations |
| `datetime`, `zoneinfo` | Dates and time zones |
| `collections` | `Counter`, `defaultdict`, `deque` |
| `itertools`, `functools` | Iteration tools, caching |
| `json`, `csv`, `sqlite3` | Data storage and exchange |
| `re` | Regular expressions |
| `logging`, `argparse` | Logs and command-line programs |
| `subprocess` | Running other programs |

### Testing

Install [pytest](https://docs.pytest.org/) with `pip install pytest`, save this as `test_math.py`, then run `pytest`.

```python
import pytest

def divide(a, b):
    return a / b

def test_divide():
    assert divide(6, 3) == 2

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

### Packaging

Describe a project in `pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"

[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["requests"]
```

Put code in `src/myapp/`, install it for development with `pip install -e .`, and build with `python -m build` after `pip install build`.

### Performance and quality

- Measure before optimizing: `python -m cProfile app.py` or `timeit`.
- Choose better data structures first. Set lookup is far faster than list search on large data.
- Cache repeated work with `functools.cache`.
- Use NumPy for heavy numeric work.
- Follow [PEP 8](https://peps.python.org/pep-0008/) and automate it with a tool such as Ruff.
- Keep secrets out of code, and never `eval` or unpickle untrusted input.

### Practice projects and next steps

| Level | Project |
| --- | --- |
| Beginner | Calculator, to-do list in a text file |
| Intermediate | Expense tracker with SQLite and tests |
| Advanced | Async web scraper, or a REST API with FastAPI |

The [official Python documentation](https://docs.python.org/3/) is the full reference for the language and library.
