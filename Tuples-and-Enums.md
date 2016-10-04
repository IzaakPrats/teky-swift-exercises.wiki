## 1. Game

You are working on a game in which your character is exploring a grid-like map. You get the original `location` of the character and the `steps` they will take.

A step `.Up` will increase the x coordinate by 1. A step `.Down` will decrease the x coordinate by 1. A step `.Right` will increase the y coordinate by 1. A step `.Left` will decrease the y coordinate by 1.

Print the final location of the character after all the steps have been taken.

    enum Direction {
        case Up
        case Down
        case Left
        case Right
    }

Example

    var location = (x: 0, y: 0)

    let steps = [.Up, .Up, .Left, .Down, .Left]
    // Output: (-2, 1)

## 2. MinMax

Write a function `minMax` that takes two integers and returns both the minimum and maximum values inside a tuple.

Example

    minmax(5, 1)
    // Output: (1, 5)

## 3. Rock, Paper, Scissors

1. Define an enumeration named HandShape with three members: .Rock, .Paper, .Scissors.
2. Define an enumeration named MatchResult with three members: .Win, .Draw, .Lose.
3. write a function called match that takes two hand shapes and returns a match result. It should return the outcome for the first player (the one with the first hand shape).

Example

    match(.Rock, .Scissors) 
    // Output: .Win

## 4. Fractions

You are given 2 tuples `a`, `b` of type `(Int, Int)` representing fractions. The first value in the tuple represents the numerator, the second value represents the denominator. Create a new tuple `sum` of type `(Int, Int)` that holds the sum of the fractions.

Example

    let a = (5,8)
    let b = (17,9)
    let sum = ?

    // Expected: sum = (181, 72)

## 5. Money

You are given the `CoinType` enumeration which describes different coin values and `moneyArray` which has tuples of `(amount, coinType)`. Print the total value of the coins in the array.

    enum CoinType: Int {
        case Penny = 1
        case Nickel = 5
        case Dime = 10
        case Quarter = 25
    }
    
    
    var moneyArray = [
        (10, .Penny),
        (15, .Nickel),                          
        (3, .Quarter),
        (20, .Penny),
        (3, .Dime),
        (7, .Quarter)
    ]

Example

    var moneyArray = [
        (2, .Penny),
        (3, .Quarter)
    ]
    // Output: 77

## 6. Counting Strings

You are given an array of strings stored in a variable `strings`. Create a new array named `countedStrings` containing values of type `(String,Int)`. Each tuple contains a string from `strings` followed by an integer indicating how many times it appears in `strings`. Each string should only appear once in the `countedStrings` array.

Example

    let strings = ["tuples", "are", "awesome", "tuples", "are", "cool", 
        "tuples", "tuples", "tuples", "shades"]
    
    countedStrings = [
        "tuples" : 5,
        "are" : 2,
        "awesome" : 1,
        "cool" : 1,
        "shades" : 1
    ]