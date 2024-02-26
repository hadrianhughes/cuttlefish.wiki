## Add two numbers

**Procedural approach:**

```
getIntInput :: Effect Int
getIntInput {
    let input <- getLine
    return (read input)
}

main :: Effect ()
main {
    let a <- getIntInput
    let b <- getIntInput
    print (a + b)
}
```

**Functional approach:**

```
main = fmap print
     | liftA2 (+)
     | fmap read getLine
     | fmap read getLine
```
