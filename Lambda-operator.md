Lambda operator
===============

Type specification
------------------

```
# functor getting A and returning B
A -> B

# functor getting A, B and C and returning (D, E, F)
(A, B, C) -> (D, E, F)

A -> B -> C
# is
A -> (B -> C)

# producers
()->int

# consumers
int->()
```

Lambda declarations
-------------------

```
import Core
import Core.Collections

use Core

# See in this sample
def main()
  let t : Vector[int] = [9, 1, 8, 3, 7, 2, 8, 9, 1, 2, 8, 3, 7, 4, 6]
  printVector( t )
  sort( t, (x, y)->(x < y) )
  Console.write( toString( accumulate( t, (a, x) -> (a + x) ) ) ~ "\n")
  let c = 4
  Console.write( toString( count( t, x -> (x > c) ) ) ~ "\n")
  let f = generateLambda(3)
  Console.write( toString( f(7) ) ~ "\n")

def printVector(t : Vector[int]) -> ()
  Console.write("[ ")
  # int -> ()
  for_each(t, x->Console.write(toString(x)) )
  Console.write("]\n")

def generateLambda(c : int) -> (int -> int)
  return (x : int)[c, d = c * c] -> x * d + c
```