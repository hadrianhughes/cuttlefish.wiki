## Handling logging with referential transparency

Logging is a side effect, including temporary logs added for debugging.

So if you have a function with the signature `fn :: Int -> Int` and you want to add a debug statement, you’d have to change the signature to `fn :: Int -> IO Int` which will in turn have consequences on code calling `fn` — a total pain in the arse just to add a debug statement.

### Using meta-programming

We could use meta-programming to handle this.

- You as the developer have a function with the signature `fn :: Int -> Int`.
- You add a log statement to the function which is a _macro_, not a function call.
- During compilation this macro is evaluated and has the effect of turning the function signature into `fn :: Int -> IO Int` and handling all the downstream effects of that.
- Referential transparency is maintained but the programmer doesn’t have to handle it.

❌ Decided against this way

### Using a specialised IO type

Alternatively, we could assume that the type of every function is implicitly lifted into a specialised IO type that allows certain effectful actions like logging. This way rather than having to lift your function into a higher, impure context, we just lift the entire program into that context so the programmer can ignore it.

A function like `fn :: Int -> Int` is actually, transparently something like `fn :: Impure Int -> Impure Int`. This way the programmer gets to work with a pure algebraic type system, and there is really some impurity (possibility for errors) but it gets pushed out to the edges of the program where it can panic and give a stack trace.

❌ Decided against this way

## Result type

Rust implements a `Result` type which has 2 possible states: `Ok(x)` where `x` is the resultant value, and `Err(e)` where `e` is an error. This should be returned from all effects, as they could error.

In the case of debug/log statements, the return type will be `Result<()>` (no value returned, but there may be an error). In these cases, we don’t want the programmer to have to handle the error (handling an error for every log statement is unnecessary), so the language could use a character like `!` to force evaluation of an effect without error handling. So a log statement would like something like `println('Some message')!`. Omitting the `!` would cause a compilation error stating that `println` might return an error which is not being handled.

If `!` is used, meaning an error will not be handled, and then an error is thrown, it will just panic the program.

### For custom types

Furthermore, it would be useful for the `!` operator to be usable for other types that can be in multiple states—but not all of them. Specifically, this applies to custom types that can be returned from effects. For example, one might declare a custom result type where there are 2 possible error states, meaning 3 total possible states.

```haskell
# example
type CustomResult = T => Ok T | ParseError Error | ApiError Error
```

In this case, the programmer might want to handle one of the error states but not the other, using `!` to force evaluation.

On the other hand, we don’t want this to apply to other non-result types that can be in multiple states, like `Either`.

To achieve this, the language can include something akin to Haskell’s type classes, and we can implement an `EffectResult` type class. Both the `Result` and `CustomResult` types would be members of the `EffectResult` class.
