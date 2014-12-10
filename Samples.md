## Hello world

```
def main()
  print 'Hello world'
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
    yield begin
    begin += step
```