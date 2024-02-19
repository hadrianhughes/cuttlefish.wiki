Haskell is completely lazily evaluated. The program you write is essentially a set of instructions for the runtime, but _when_ each instruction is evaluated is up to the runtime. Lazy evaluation enables better efficiency because you only compute what you actually need, when you need it.

However it is only possible in Haskell because side effects are **always** explicitly marked by an `IO` monad in the function signature. In most other languages, side effects might happen anywhere, so the runtime must assume that _every_ function includes a time-sensitive side effect, and therefore run **strictly** rather than lazily.

In my language, side effects (or just effects as I’m calling them) will not _always_ be represented by the function’s signature. A function might have a `Result` return type—representing a piece of data that is returned from an effect—but there might be a function that returns a pure type but still does include a side effect, in cases where data is not returned from the effect. For this reason, we have to assume that every function contains an effect and therefore evaluate them strictly.

## Infinite data structures

Beyond improved efficiency, lazy evaluation enables infinite data structures. For example, in Haskell the Fibonacci sequence can be defined in one line as an infinite sequence:

```haskell
fibs = 0 : 1 : zipWith (+) fibs (tail fibs)
```

To enable this in my language, lazy evaluation could be opt-in. Crucially:

- lazily evaluated functions cannot call strict functions; while
- strictly evaluated functions can call lazy functions.

It will also be important that **lazy functions do not include effects**. This could be achieved by asserting that no statements in a lazy function return a member of the `EffectResult` type class.

## Disallowing lazy functions with effects

Using an opt-in approach, if a function is marked as lazy but that function (or a function called from within that function) performs an effect, then the function will exhibit unexpected behaviour. For that reason, it will be important to figure out whether a function performs an effect, whether indirectly or via one of the functions it calls.

This could be done by searching a function for any statements that return an `EffectResult`, and throwing a compilation error if one is found in a function marked as lazy. The same check would have to be performed recursively in any functions called from within the function in question.

Alternatively to the opt-in strategy, the same sort of check could be performed on each function during compilation and if no `EffectResult` is found, that function will be marked as lazy automatically.
