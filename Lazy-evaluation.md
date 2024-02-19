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

## Automatically figuring out lazy functions

Alternatively, it might be possible for the compiler to look in the body of each function for statements that resolve to an `EffectResult`; if it doesn’t find one, that function is marked as lazy.
