## Hallo world

```
def main()
  print 'Hallo world'
  return 0
```

## Prime checking function

```
def is_prime(int x)
  let i = 2
  while i * i < x
    if i % 2 == 0
      return false
  return true
```
## Range function implementation

```
def range(int begin, int end, int step = 1)
  while begin < end
    yield begin
    begin += step
```