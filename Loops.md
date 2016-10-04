## 1. Chalkboard

Write a program that writes "I will not skip the fundamentals!" `n` times.

Example

    let n = 3
    
    // Output:
    // I will not skip the fundamentals!
    // I will not skip the fundamentals!
    // I will not skip the fundamentals!

## 2. Squares

Print the first `n` square numbers. A square number, also called perfect square, is an integer that is obtained by squaring some other integer; in other words, it is the product of some integer with itself (ex. 1, 4 = 2 * 2, 9 = 3 * 3 ...).

Example

    let n = 5

    // Output: 
    // 1
    // 4
    // 9
    // 16
    // 25

## 3. Powers of 2

Print the powers of 2 that are less than or equal to `n`.

Example

    let n = 100
    // Output: 
    // 2
    // 4
    // 8
    // 16
    // 32
    // 64

## 4. Alternative Counting

Write all the numbers from `1` to `n` in alternative order, one number from the left side (starting with one) and one number from the right side (starting from `n` down to 1).

Example

    let n = 9

    // Output: 
    // 1
    // 9
    // 2
    // 8
    // 3
    // 7
    // 4
    // 6
    // 5

## 5. Square

Given an integer `n` draw a square of `n` x `n` asterisks. 

Examples

    let n = 1
    *
    
    let n = 2
    **
    **
    
    let n = 3
    ***
    ***
    ***

## 6. Rectangle

Given two integers `n` and `m` draw a rectangle of `n` x `m` asterisks.

Examples

    let n = 1 
    let m = 3
    ***
    
    let n = 2 
    let m = 2
    **
    **
    
    let n = 3 
    let m = 7
    *******
    *******
    *******

## 7. Triangle

Given an integer `n` draw a triangle of asterisks. The triangle should have `n` lines, the i-th line should have `i` asterisks on it.

Examples

    let n = 1
    *
    
    let n = 3
    *
    **
    ***

    let n = 4
    *
    **
    ***
    ****

## 8. Pyramid

Given an integer `n` draw a pyramid of asterisks. The pyramid should have `n` lines. On the i-th line there should be `N-i` spaces followed by `i*2-1` asterisks.

Examples

    let n = 1
    *
    
    let n = 2
     *
    ***
    
    let n = 3
      *
     ***
    *****

## 9. Rhombus

Given an integer `n` draw a rhombus of asterisks.

Examples

    let n = 1
    *

    let n = 2
     *
    ***  
     *

    let n = 3
      *
     ***
    *****
     ***
      *

## 10. Aztec Pyramid

Given an integer `n` draw a Aztec pyramid of asterisks.

Examples

    let n = 1
    **
    **
    
    let n = 2
      **
      **
    ******
    ******
    
    let n = 3
        **
        **
      ******
      ******
    **********
    **********

## 11. Chess Board

Given an integer `n` draw a chess board of size `N x N`. Each line of the chess board should have spaces and number signs `#` alternating. A space represents a white cell and the number sign a black one. The chess board should be bordered using `+`, `-` and `|`.

Examples

    var n = 1
    +-+
    |#|
    +-+
    
    var n = 3
    +---+
    |# #|
    | # |
    |# #|
    +---+
    
    var n = 5
    +-----+
    |# # #|
    | # # |
    |# # #|
    | # # |
    |# # #|
    +-----+

## 12. Fibonacci

Write a program that prints the first `n` Fibonacci numbers. The first two Fibonacci numbers are `1`, the rest of the elements are the sum of the previous two. The first seven numbers are 1, 1, 2, 3, 5, 8 and 13.

    let n = 3

## 13. Leap Years

Write a program that prints the next `n` leap years starting with `leapYear`. A leap year is a year containing an extra day. It has 366 days instead of the normal 365 days. The extra day is added in February, which has 29 days instead of the normal 28 days. Leap years occur every 4 years, 2012 was a leap year and 2016 will be a leap year.
Except that every 100 years special rules apply. Years that are divisible by 100 are not leap years if they are not divisible by 400. For example 1900 was not a leap year, but 2000 was.

    let n = 3
    
    // the current leap year
    let leapYear = 2016

## 14. Reverse

You are given a number. Print the number with the digits in reversed order.

    let number = 1234

## 15. GCD

You are given two numbers `a` and `b`. Find and print the greatest common divisor of `a` and `b`.
The greatest common divisor of `a` and `b` is the largest number that divides both `a` and `b`.

    let a = 24
    let b = 18

## 16. Prime Numbers

You are given a number. Print `"prime"` if the number is a prime and `"not prime"` otherwise.
A number is a prime if it has exactly 2 distinct divisors (1 and itself).

    let number = 17
