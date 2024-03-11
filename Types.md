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

### Generics

Type variables can be introduced to create generic types. For example, to define a function that takes one generic type and returns another:

```
a -> b
```

When calling this function, the types `a` and `b` will be inferred from its usage.

When defining a new type, generic type variables can be introduced as type arguments which must be defined when using the type. For example, the custom type

```
type Foo a = (a, int)
```

expects a type argument to be given when referencing `Foo`. The expression `Foo bool` would be evaluated to `(bool, int)`.

### Classes

Generic types can be constrained to one or may classes. A class is defined as the set of functions it implements; all members of a class must implement its behaviours.

For example, the `Eq` class must implement the `==` function.

```
class Eq a {
    (==) :: a -> a -> bool
}
```

Any type which implements this function is a member of the `Eq` class. For example, given the type `Foo` which consists of 2 values, we might implement the `==` function:

```
member Foo of Eq {
    (Foo a b) == (Foo c d)  =  a == c && b == d
}
```

Actual types are constrained to classes using the `=>` operator. For example, in the following function type, `a` can be any type which is a member of the `Eq` class.

```
Eq a => a -> (a, int)
```
