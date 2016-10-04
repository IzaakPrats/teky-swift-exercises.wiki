## 1. Fibonacci

Implement a recursive function named `fibonacci` that takes a number `N` and returns the `N`-th fibonacci number. The first two fibonacci numbers are `1` and the rest are the sum of the previous two.

Examples:

    fibonacci(3) returns 2
    fibonacci(4) returns 3
    fibonacci(5) returns 5
    fibonacci(6) returns 8

## 2. Factorial

The factorial of a non-negative integer `N`, denoted `N!`, is the product of all the positive integer less than or equal to `N`. The value of `0!` is defined as `1`.

    1! = 1
    2! = 1 * 2 = 2
    3! = 1 * 2 * 3 = 6
    ...
    7! = 1 * 2 ... * 7 = 5040

Write a recursive function named `factorial` that takes an integer `N` and returns its factorial.

Examples:

    factorial(3) returns 6
    factorial(5) returns 120
    factorial(10) returns 3628800

## 3. Digits

Implement a recursive function named `digits` that takes a positive integer `number` and return an array containing it's digits in order.

Examples:

    digits(123) returns [1, 2, 3]
    digits(0) returns [0]
    digits(54321) returns [5, 4, 3, 2, 1]

## 4. Power

Write a recursive function `pow` that takes two numbers `x` and `y` as input and returns `x` to the power `y`.

Examples:

    pow(2, 10) returns 1024
    pow(3, 3) returns 27
    pow(100, 1) returns 100
    pow(10, 0) returns 1

## 5. Euclid

Implement the [Euclidian algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm) for getting the greatest common divisor of two numbers by using repeated subtractions. The algorithm starts with two numbers and subtracts the smallest one from the other one until one of them becomes zero, the other one is the greatest common divisor of the original number. The `gcd` function takes two numbers as input and returns their greatest common divisor. Implement the algorithm as a recursive function.

Algorithm example:

     10 2
     8 2
     6 2
     4 2
     2 2
     2 0 // 2 is the greatest common divisor of 10 and 2
 
     9 6
     3 6
     3 3
     3 0 // 3 is the greatest common divisor of 9 and 6

    35 49
    35 14
    21 14
    7  14
    7  7
    7  0 // 7 is the greatest common divisor of 35 and 49

Examples:

    gcd(2, 10) returns 2
    gcd(9, 6) returns 3
    gcd(30, 75) returns 15

## 6 Binary Search

Searching a sorted collection is a common task. For example finding a word in a dictionary, or a number in a phone book.

[Binary search](https://en.wikipedia.org/wiki/Binary_search_algorithm) is one of the fundamental algorithms in computer science. In its most basic form, binary search finds the position of an element, known as the search key, in a sorted array. It does this by repeatedly halving the search interval. Initially the search interval ranges from the first index of the array to the last index. In each step the algorithm compares the middle value from the search interval with the search key. If the middle value is less than the key, then all the value from the first half of the array are lower than the key, that means that the search key cannot be located in the first half, the search will continue in the second half of the array. The same logic will apply if the middle element is greater than the key. If the middle value is equal to the search key then the key has been found.

Let's take a few examples to understand the algorithm, `left` if the first index of the search interval and `right` is the last one:

    numbers = [1, 2, 4, 5, 7, 8, 9, 12] // 8 elements

    ---------------------------------------------------------------------
    key = 4

    // Step 1 (left = 0, right = 7)
    // the middle element is 5 which is greater than 4
    // the search will continue in the first half of the search interval

    // Step 2 (left = 0, right = 3)
    // the middle element is 2 which is less than 4
    // the search will continue in the second half of the search interval

    // Step 3 (left = 2, right = 3)
    // the middle element is 4 - we found the key!
    
    ---------------------------------------------------------------------
    key =  12

    // Step 1 (left = 0, right = 7)
    // the middle element is 5 which is less than 12
    // the search will continue in the second half of the search interval

    // Step 2 (left = 4, right = 7)
    // the middle element is 8 which is less than 12
    // the search will continue in the second half of the search interval

    // Step 3 (left = 6, right = 7)
    // the middle element is 9 which is less than 12
    // the search will continue in the second half of the search interval

    // Step 4 (left = 7, right = 7)
    // the search interval has only one element which is equal to the key

    ---------------------------------------------------------------------
    key = 3

    // Step 1 (left = 0, right = 7)
    // the middle element is 5 which is greater than 3
    // the search will continue in the first half of the search interval

    // Step 2 (left = 0, right = 3)
    // the middle element is 2 which is less than 3
    // the search will continue in the second half of the search interval

    // Step 3 (left = 2, right = 3)
    // the middle element is 4 which is greater than 3
    // the search will continue in the first half of the search interval

    // Step 4 (left = 2, right = 2)
    // the search interval has only one element which is not equal to the key
    // the key could not be found in the array

Implement the binary search function using recursion

    func binarySearch(key: Int, 
                      _ numbers: [Int], 
                      left: Int = 0, 
                      var right: Int = -1) -> Bool {
        if right == -1 {
            right = numbers.count - 1
        }
        // your code here
           return false
    }
