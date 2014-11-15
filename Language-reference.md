## Comments

```
# line comment
/* multi
   line
   comment */
```

## Naming and visibility

| Identifier | Description
|:----------:|----------------------------------|
| `name`     | is defaultly public              |
| `_name`    | is defaultly protected internal  |
| `__name`   | is defaultly private internal    |

## Global definitions

### Name spaces
```
namespace foo
  pass
  
namespace foo.bar
  pass
```
  
### Classes
```
class Foo (Bar, IBaz)
  # fields
  var a = 7
  var b -> int
  var c -> int = 9

  # special functions (ctors, dtors, operators, casts)
  cue init (int b)
    this.b = b
  
  cue finalize()
    pass
  
  # other definitions like the globals one
  # except that they have access to 'this' pointer
```

### Interfaces
```
interface IFoo (IBar)
  # contains only declarations (so no bodies and fields)
  pass
```

### Functions

```
def foo(int bar, int baz)
  print bar
  return baz

def foo2(int bar, int baz) = bar + baz

def foo3(int bar, int baz) -> int
  return bar + baz
```

If function use  `yield` keyword to return result, it becomes a generator.
Generators return an instance of type `UniquePointer[T]`, where fullfiled is `Generator[T, U]` and `U` is type returning by generator.

```
def range(int a, int b)
  let i = a
  while i < b
    yield i
    i++
```

For pure abstract generators, the generator must return `UniquePointer[IGenerator[U]]`

## Properties

```
def foo -> int
  get, return bar
  set, bar = value

def foo2 from bar, get set

# getter only
def foo3 = bar
```

## Events

There's no standart event mechanism. Simply use variables.

To block calling `operator ()` from public, mark this variable with `@Event` atributte.

### Templates

Most of declarations (all except namespaces) can be in template form.

```
def square[type T where Arithmetic(T)] (T a) = a * a

class Stack[T : type T]
  var _els = LinkedList[T]()
  def empty = (_els.length == 0)
  def push(T a), _els.push_front(a)
  def top()
    if this.empty, raise SomeException()
    else return _els.front
  def pop()
    if this.empty, raise SomeException()
    else _els.pop_front()
```

Template parameter looks like this: `[matches : declarations where conditions]`