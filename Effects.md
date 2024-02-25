## Handling logging with referential transparency

Logging is a side effect, including temporary logs added for debugging.

So if you have a function with the signature `fn :: Int -> Int` and you want to add a debug statement, you’d have to change the signature to `fn :: Int -> IO Int` which will in turn have consequences on code calling `fn` — a total pain in the arse just to add a debug statement.

### Rust's approach

Rust implements a `Result` type for handling effects. It has 2 possible states: `Ok(x)` where `x` is the resultant value, and `Err(e)` where `e` is an error. This does mean that the possibility of the effect failing must be handled, adding a safety guarantee, but it still means that functions can derive return values from something other than their inputs, violating referential transparency.

### Separating functions from effects

One option might be to separate functions from effects. If we define a function as a deterministic mapping from some input to an output, then effects don't fit the definition. Instead, a language could include functions, which are pure and deterministic, and then effects as a separate part of the semantics. Interaction between functions and effects could be mediated by a "dependency" system. A function `f` that calls some effect `E` could be said to be dependent on `E`, and further, a function `g` that calls `f` would also be dependent on `E`.

### Functions on the outside world

On the other hand, effects could still be seen as deterministic functions, but functions which map one state of the world outside of the program to another. Of course, the caller of such a function would not have access to this "world" to be able to pass it as an argument, meaning although the function is deterministic, its behaviour is unknown by the rest of the program. Such a function would have to be in some way marked as an unknown so that it can be safely composed with truly deterministic functions.

This is essentially how Haskell handles effects; the `IO` type essentially marks a function as an unknown. In order to ensure that effects are encoded into the type of the function, the compiler would have to search through the body of a function for statements that use an impure function.
