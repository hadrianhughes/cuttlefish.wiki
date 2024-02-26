The language will fully support functions and algorithms as modes of computation.

A function for adding 2 to an integer would be written:

```
addTwo : Int -> Int
addTwo x = x + 2
```

An algorithm which does the same thing would be written:

```
addTwo : Algo Int Int
addTwo = {
    x <- getState()
    x + 2
}
```

There is also syntactic sugar to allow using an algorithm as the implementation for a function:

```
addTwo : Int -> Int
addTwo x {
    x + 2
}
```

## Algorithms as values

An algorithm is a block of statements inside curly braces. This allows a construct like a loop to be a function, accepting an algorithm as its argument. A loop function would have the type

```
loop : Algo a b
```

meaning its argument is an algorithm starting with a state `a` and yielding a result `b`. The nice thing about this type signature is that the loop can return a value, meaning the result of a loop can be assigned to a variable like so

```
let sum = loop {
    ...summing logic...
    return sum
}
```

The same applies for conditionals like if-statements.

```
if : Bool -> Algo a b

let oneOrTwo = if pred
    { return 1 }
    { return 2 }
```
