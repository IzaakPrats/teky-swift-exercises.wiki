## 1. Max

You are given two numbers `a` and `b` print the largest one.

Example

    let a = 11
    let b = 22
    // Output: 22

## 2. Even or Odd

You are given a `number`. Print even if the number is even or odd otherwise.

Example

    let number = 2
    // Output: Even
 
## 3. Divisibility

You are given two numbers `a` and `b`. Print "divisible" if `a` is divisible by `b` and "not divisible" otherwise.

Example

    let a = 12
    let b = 3
    // Output: divisible

## 4. Two of the Same

You are given three variables `a`, `b` and `c`. Check if at least two variables have the same value. If that is true print `At least two variables have the same value` otherwise print `All the values are different`.

Example

    let a = 1 
    let b = 2  
    let c = 1
    At least two variables have the same value

## 5. Breakfast

You are working on a smart-fridge. The smart-fridge knows how old the eggs and bacon in it are. You know that eggs spoil after 3 weeks (21 days) and bacon after one week (7 days).
Given `baconAge` and `eggsAge`(in days) determine if you can cook bacon and eggs or what ingredients you need to throw out.
If you can cook bacon and eggs print `you can cook bacon and eggs`.
If you need to throw out any ingredients for each one print a line with the text `throw out ingredient` (throw out bacon or throw out eggs) in any order.

Example

    let baconAge = 3
    let eggsAge = 2
    // Output: you can cook bacon and eggs  

## 6. Leap Year

You are given a `year`, determine if it's a `leap year`. A `leap year` is a year containing an extra day. It has `366 days` instead of the normal `365 days`. The extra day is added in February, which has `29 days` instead of the normal `28 days`. Leap years occur every `4 years`. `2012` was a leap year and `2016` will also be a leap year.
The above rule is valid except that every `100 years` special rules apply. Years that are divisible by `100` are not `leap years` if they are not also divisible by `400`. For example `1900` was not a `leap year`, but `2000` was. Print `Leap year!` or `Not a leap year!` depending on the case.

Example

    let year = 1900
    Not a leap year!

## 7. Coin Toss

If you use `arc4random()` it will give you a random number. Generate a random number and use it to simulate a coin toss. Print `heads` or `tails`.

    // This imports the Swift standard library which includes arc4random
    import Foundation
    
    var randomNumber = arc4random()

## 8. Min 4

You are given four variables `a`, `b`, `c` and `d`. Print the value of the smallest one.

Example

    let a = 3 
    let b = 5  
    let c = 4 
    let d = 2 
    // Output: 2

## 9. Testing

Test if `number` is divisible by `3`, `5` and `7`. For example `105` is divisible by `3`, `5` and `7`, but `120` is divisible only by `3` and `5` but not by `7`. If `number` is divisible by `3`, `5` and `7` print `number is divisible by 3, 5 and 7` otherwise print `number is not divisible by 3, 5 and 7`.

Example

    let number = 60
    // Output: number is not divisible by 3, 5 and 7  

## 10. Point

Find out if the point `(x, y)` is inside of the rectangle with the lower-left corner in `(lowX, lowY)` and the upper-right in `(highX, highY)`. Print `inside` or `not inside` depending on the case.

    let x = 1
    let y = 2
    let lowX = 1
    let lowY = 1
    let highX = 3
    let highY = 3
    // Output: "inside"

## 11. Hitpoints

You are working on a videogame where the character has a certain number of hitpoints(HP) ranging from `0` to `100`.
`100` represents full health
`0` represents dead.
You want to add regenerating health to the game using the following rules:

- HP always regenerates up to numbers of the form `X0` (`75` -> `80` , `32` -> `40` ...)
- When HP is below `20` it regenerates up to `20` (`13` -> `20`, `5` -> `20`, ...)
- If the character has `0` HP then he doesn't regenerate life (he's dead)

Given the current hp of the character stored in a variable `hp` print the `hp` the player will have after regenerating life.

Example

    var hp = 26
    // Output: 30