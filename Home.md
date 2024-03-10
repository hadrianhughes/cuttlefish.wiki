## General idea

A programming language that is as ‘correct’ and rigorous as Haskell or Rust, but as practical and usable as Go.

## Features

- Garbage-collected
  * The language should be focused on practicality; some performance can be sacrificed to avoid having to manually handle memory.
- [Explicit handling of effects](Effects)
- [Lazy evaluation](Lazy-evaluation)
- Tail call optimisation
  * Necessary because recursion will be encouraged but lazy evaluation won't be universal

## Data types

- `i8`, `i16`, `i32`, `i64`, `u8`, `u16`, `u32`, `u64` (+ `int` which is an alias for `i32`)
- `bool` (== `true | false`)
- `unit`
- `f32`, `f64`
- `char`
- `String` (== `char[]`)

Fundamental types are lower case, custom defined types always start with an upper case letter. Hence `String` instead of `string`.
