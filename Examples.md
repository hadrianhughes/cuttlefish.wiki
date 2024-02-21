## Add two numbers

```
main :: IO ()
main {
  println "Enter a number:"
  let a <- getInput

  println "Enter another number:"
  let b <- getInput

  let sum = a + b
  println "The sum is {sum}"
}
```

## Guess the number

```
main :: IO ()
main {
  let r <- (floor . (* 100)) <$> random

  println "Guess the number..."

  for i in [1..7] {
    let guess <- getInput

    if guess == target {
      println "Correct! The number was {target}."
      return ()
    }
  }

  println "Better luck next time!"
}
```
