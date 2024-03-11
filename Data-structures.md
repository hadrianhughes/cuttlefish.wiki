## Set

A set is an unordered collection of elements.

Example:
```
vehicles :: { String }
vehicles = { "Car", "Bus", "Plane" }
```

## Struct

A struct is a data structure consisting of fields each with a specific value.

Example:
```
person :: { name: String, age: int }
person = { name: "Joe Bloggs", age: 50 }
```

### Accessing structs

Structs are accessed using the access operator `.`. For example, given the struct `person` of type `Person` as defined above, the name "Joe Bloggs" could be accessed with `person.name`.

The access operator is an infix function, meaning either `person` or `name` could be omitted to partially apply the function. For example, we might define a function which takes a person and returns their name:

```
getName :: Person -> String
getName = .name
```

## List

A list is an ordered collection of elements.

Example:
```
naturals :: [int]
naturals = [1,2,3,4,5,6,7,8,9,10]
```

## Tuple

A tuple is an ordered grouping of values. Tuples differs from lists in that they have a pre-defined number of elements, and the values within a tuple can be heterogeneous. They are intended to be used for associating a small number of values.

Example:
```
person :: (String, int)
person = ("Joe Bloggs", 50)
```
