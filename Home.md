## General idea

A programming language that is as ‘correct’ and rigorous as Haskell or Rust, but as practical and usable as Go.

## Features

- Garbage-collected
  * The language should be focused on practicality; some performance can be sacrificed to avoid having to manually handle memory.
- [Explicit handling of effects](Effects)
- [Lazy evaluation](Lazy-evaluation)
- Tail call optimisation
  * Necessary because recursion will be encouraged but lazy evaluation won't be universal
- Algebraic type system

## Design

- [Types](Types)
- [Data structures](Data-structures)
