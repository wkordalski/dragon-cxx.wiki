## Comments

```
# line comment
/* multi
   line
   comment */
/# nested comment
  /# like this #/
  still comment #/
```

## Naming and visibility

| Identifier | Description                      |
|:----------:|----------------------------------|
| `name`     | is defaultly public              |
| `_name`    | is defaultly protected internal  |
| `__name`   | is defaultly private internal    |

There are keywords: `public`, `protected` and `private` to specify visibility.

## Atributtes

Every small unit (node in AST) can have an atributte.

It can be applied to definitions.
```
@NoReturn
def loop_forever()
  loop_forever()
```

And to statements.
```
@OpenMP.Parallel(4)
for i in 0..n
  do_sth_with(i)
```

And to expressions. (How? And in what case?)

## Global definitions

### Imports

```
import foo
import bar.baz
```

### Aliases

```
use foo = bar.baz
```

### Name spaces
```
namespace foo
  pass
  
namespace foo.bar
  pass
```

Default use of selected namespace is done by ` use foo.bar`

### Classes
```
class Foo (Bar, IBaz)
  # fields
  var a = 7
  var b : int
  var c : int = 9

  # special functions (ctors, dtors, operators, casts)
  cue init (b : int)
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

### Mixins
```
mixin SomeMixin (SomeBaseClass, IBar, OtherMixin)
  var some : T
  var definitions = 3
  def f(x : double) = definitions * x + something
  
  # shadowed from class that the mixin will be applied
  shadow
  var something : int
```

### Concepts
```
concept SomeConcept (OtherConcept, ConceptToBeFullfiled)
  # requirements in some form...
```

### Enumerations
```
enum Foo
  opt1 = val1
  opt2 = val2
```

You can also specify base type.
```
enum Foo (int)
  opt1 = 1
```

You can miss values. Compiler will use compiletime prefix incrementation operator to generate next value.
Adding `@Flags` attributte converts enum to flag, (2**k) are used for values.

### Variables

```
var a = 7
var b : int
var c : int = 9
```

You can declare variable typed with some constant type:
```
var pi : const double = 3.1415

# or shorter:
const e = 2.7182

# attn:
const golden_ratio : double = 1.6180
# it is still constant! and golden_ratio has type const double &
```

### Functions

```
def foo(bar : int, baz : int)
  print bar
  return baz

def foo2(bar : int, baz : int) = bar + baz

def foo3(bar : int, baz : int) -> int
  return bar + baz
```

If function use  `yield` keyword to return result, it becomes a generator.
Generators return an instance of type `Unique[T]`, where fullfiled is `Generator[T, U]` and `U` is type returning by generator.

```
def range(a : int, b : int)
  let i = a
  while i < b
    yield i
    i++
```

For pure abstract generators, the generator must return `Unique[IGenerator[U]]`
It is a non-copyable pointer.

### Properties

```
pro foo : int
  get return bar
  set bar = value

pro foo2 from bar
get foo3 from bar  # getter only
set foo4 : int     # setter only
  bar = value
```

### Events

Variables declared with `event` has blocked call operator from public.

```
event onMouseMove : (int,int)->()
```

You can write your own delegation types.

### Templates

Most of declarations (all except namespaces) can be in template form.

```
def square[T : type where Arithmetic(T)] (T a) = a * a

class Stack[T with T : type]
  var _els = LinkedList[T]()

  get empty = (_els.length == 0)

  def push(T a)
    _els.push_front(a)

  def top()
    if empty then raise SomeException()
    else return _els.front

  def pop()
    if empty then raise SomeException()
    else _els.pop_front()
```

Template parameter looks like this: `[matches with declarations where conditions]`

Declaration is: `Name : Type` where `Type` is `type` keyword or value type with optional template args.

```
class Stack[T, C with T : type, C : type[type]]
  var _els = C[T]
  def empty = (_els.length == 0)
  # TODO

# We can pass template as template parameter
var s : Stack[int, ArrayList]
```

## Local definitions

### Variables

```
let a : int = 7
let b : int
let c = 9
```

### Functions

```
let f(x : int, y : int) -> int
  print x
  return y

let g(x : int, y : int) = x + y
```

Functions can use symbols from parent functions.

```
def a(x : int)
  # default action is to put reference (address) into local function
  # but then we must remember about bad things that may happen
  # after returning such function
  let b(y : int) = (x < y)
  b(3)   # if 3 is greater then x
  # but we can implicitly make copy of external variables
  let c(y : int)[x] = (x < y)
  # of course c is easily and safely returnable
  return c
```

### Properties

Works like global properties with assumptions of local functions.

```
let foo
  get, return a
  set, a = value

let foo2 from a, get set

# this is not a property, but variable! - remember
let foo3 = a
```

### Classes and interfaces

Defined like usual classes and interfaces.

Classes methods can reference parent function symbols.

```
def a(x : int)
  class K
    var _p : int
    cue init(), this._p = x
    def prnt(), print this._p
  let c = K()
  # prints the value of x
  c.prnt()
```

### Enums

Enums are defined as in global scope.

### Templates

Should I allow local template definitions?  
If so, where should be specializations of template concertized? Just after template definition or on demand?

## Statements

Local definition is a statement  
`use` expression is a statement  
Exressions are statements

### If-then-else statement

```
if condition
  statements
elif condition
  statements
else
  statements

if condition then statement
elif condition then statement
else statement
```

### For-loop statement

```
for int variable in iterable
  statements

for int variable in iterable then statements

for variable in iterable
  statements

for variable in iterable then statements
```

You can add `else` statement after `for` statement. It will run if `for` statement wasn't stopped with `break`.

```
for i in [1, 3, 5]
  if (i%2) == 0, break
else print "All numbers are odd"
```

You can also filter for with a condition.

```
print 'These numbers are even:'
for i in [1, 2, 3, 4] where (i%2) == 0
  print i
```

### `with` keyword

It is used to declare local variables in some cases.

```
if k > 0 with k = getSomeInt()
  print k
```

```
while k > 0 with k = getSomeInt()
  print k
  k--
```

```
for i in T with T = [1,2,3]
  print i
```

### Exception statements

The exceptions are raised with `raise` keyword

```
raise ExceptionName()
```

Exception is catched with `try` statement

```
try
  statements
except Reference[Exception1]
  statements
finally
  # statements that are executed even if try fail
  # or even if the exception wasn't caught
```

### Debugging statements

Asserts - stopping program on condition to debug

```
assert condition
```

Trace - showing infromation about variables
Gives info about variables value, place in file and logical place in code.

```
trace var1, var2
```

This code:

```
def main()
  var a = 5
  trace a
  return 0
```

will give output: `trace: a = 5 in file.drg in main`


## Expressions

### Operators:
* `not`
* `and or`
* `,`
* `as`
* `= += -= *= /= %= &= |= ^= ~= <<= >>= >>>= <<<= &&= ||= ^^= **=`
* `->`
* `== != is (not is) !is < <= > >= !<>= !<> <> <>= !> !>= !< !<= in (not in) !in`
* `..`
* `<< >> <<< >>>`
* `+ - ~`
* `* / %`
* prefix: `- + ! ~`
* `**`
* prefix: `& ++ -- *`
* postfix: `. ++ -- () []`

Left part of `->` operator gets a special construction (not expression)

### Literals

```
'string literal'
"other string literal"
c'x'  # char literal
# number literals as in C++
# with ' as digit separator
('tuple', 'literal', 7)
['array', 'literal', 'seven']
# range literal [1, 5)
1..5
# bool literal
true, false
# void literals
none
# pointer literal
null
```

`()` is `none`  
`(x)` is `x`

### Lambda
```
id -> expr
(a, b, c) -> a + b * c
```

`a -> b -> a + b` is equal to `a -> (b -> a + b)`

### Other
```
# if conditional
let a = if condition then value else value

# for expression
let c = [expression for i in source]
let c = [expression for i in source for j in i where j > 0]

# try expression
let d = try risky_operation except Exception then 0 except Exception2 then 1
```

## Values and types

Built-in types:
* `UInt[N]` - integral type (unsigned)
* `Int[N]` - integral type (signed)
* `Float[N]` - floating point number
* `Vector[T, N]` - vector of values (for SIMD operations)
* `Array[T, N...]` - array of values
* `Tuple[T...]` - tuple of values
* `Bool` - has two values: true, false
* `Void` - has one value: none
* `Code[R, A...]` - pointer to code (function getting A... and returning R)
* `Range[T]` - represents a range (used in for loops and in array slicing)
* `Pointer[T]` - represents a pointer
* `Reference[T]` - represents a reference (it is const by default)

Some shortcuts:
 
| Expression  | Meaning            |
|:-----------:|:------------------:|
| `int`       | `Int[32]`          |
| `uint`      | `UInt[32]`         |
| `byte`      | `UInt[8]`          |
| `float`     | `Float[32]`        |
| `double`    | `Float[64]`        |
| `T[N...]`   | `Array[T,N...]`    |
| `(T, U, V)` | `Tuple[T, U, V]`   |
| `bool`      | `Bool`             |
| `void`      | `Void`             |
| `T*`        | `Pointer[T]`       |
| `T const *` | `const Pointer[T]` |
| `T&`        | `Reference[T]`     |

Function type: `(T, U, V) -> W` or simply `T -> U` is a function type - `Function[W, T, U, V]`.
It accepts also functors, etc.

`Int[N]` is equal to `IntN` for some specific N (8, 16, 32, 64, 128, 256)
Same for `UInt[N]` and `Float[N]` type.

There should be also some character types implemented (TODO).

`Tuple[]` is `Void`  
`Tuple[T]` is implicitly convertible to `T`  
`()` is `Void`  
`(T)` is `T`

## Pointers

```
var a : int   = 3
var b : int * = &a   # ampersand returns address of variable
var c : int * = b
var d : int * = b
d <- new int(1)      # set pointer to point specific address
d = 3
c == d               # true, because 3 == 3
c === d              # false, because c and d points to different memory
b === c              # true, because they point to a
b <=> c              # false, because b and c are in different memory
(*b) <=> (*c)        # true, because a <=> a
var e : int = *b     # asterisk returns value of pointed memory
# creates managed integer object
var f = new managed int(4)
delete d             # deletes allocated object
```

### Tuples

Casting: `(A,B,C)` is convertible to `(D,E,F)` only when `A` is convertible to `D`, `B` to `E` and `C` to `F`.

### Typing

```
var pi : const double = 3.1415
var a = 3
var pt : int * = &a

def f(x : double) -> double
  return 2 * x

def g(x : double &)
  x *= 2
```

* `pi` has type `const double &`
* `3.1415` has type `const double`
* `a` has type `int &`
* `3` has type `const int`
* `&a` has type `int *`
* `pt` has type `int * &`
* `x` inside `f` function has type `double &`
* `f(3)` has type `double`
* `x` inside `g` function has type `double & &`

### Type casting

Implicit casting table:

| From              | To                      |
|:-----------------:|:-----------------------:|
| `A`               | `const A`               |
| `const A`         |                         |
| `A&`              | `A`, `const A&`         |
| `const A&`        | `const A`               |
| `A*`              | `const A*`, `A const *` |
| `const A*`        | `const A const *`       |
| `A const *`       | `const A const *`, `A&` |
| `const A const *` | `const A&`              |

## Testing and debugging
