## Hello world

```
import Core  # Core is a library
use Core     # Core is a namespace

def main()
  # Console is in Core namespace
  Console.write('Hello world')
  return 0
```

## Prime checking function

```
def is_prime(x: int) -> bool
  let i = 2
  while i * i < x
    if x % i == 0
      return false
    i += 1
  return true
```
## Range function implementation

```
def range(begin: int, end: int, step: int = 1)
  while begin < end
    yield begin     # yield is like return but only pauses execution
    begin += step
```