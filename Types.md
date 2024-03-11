## Data types
- `int` (specific type inferred by the value)
- `bool` (== `true | false`)
- `unit`
- `float`
- `char`
- `String` (== `char[]`)

Fundamental types are lower case, custom defined types always start with an upper case letter. Hence `String` instead of `string`.

## Algebraic type system

### Possible expressions

| Name             | Syntax                                    | Example                    |
|------------------|-------------------------------------------|----------------------------|
| Function         | `{arg} -> {return}`                       | `int -> String`            |
| Tuple            | `({typ1}, ..., {typn})`                   | `(int, String)`            |
| List             | `[{type}]`                                | `[int]`                    |
| Data constructor | `{name} {arg1} ... {argn}`                | `Foo int float`            |
| Struct           | `{ {key1}: {typ1}, ..., {keyn}: {typn} }` | `{ foo: int, bar: float }` |
