## Resources 

  - [Gosh Darn Closure Syntax](http://goshdarnclosuresyntax.com/)

## 1. K Times

Write a function `applyKTimes` that takes an integer `K` and a closure and calls the closure `K` times. The closure will not take an parameters and will not have a return value.

Example

    applyKTimes(2) { 
        print("Tic")
        print("Tac")
    }
    
    // Output:
    // Tic
    // Tac
    // Tic
    // Tac

## 2. Div3

Use `filter` to create an array called `multiples` that contains all the multiples of 3 from `numbers`.

Example

    let numbers = [1, 2, 3, 4, 5, 7, 6, 1, 2, 4, 11]
    
    // Output: [3, 6]

## 3. Max

Find the largest number from `numbers` using `reduce`.

Example

    let numbers = [4, 7, 1, 9, 6, 5, 6, 9]
    // Output: 9

## 4. Join

Join all the strings from `strings` into one using `reduce`. Add spaces in between strings.

Example

    let strings = ["Join", "all", "the", "strings"]
    // Output: "Join all the strings"

## 5. Sorting

Sort an array of numbers in ascending order by the number of divisors. If two numbers have the same number of divisors the order in which they appear in the sorted array does not matter.

Example

    let numbers = [1, 2, 3, 4, 5, 6]
    // 1 has one divisor
    // 2, 3 and 5 have 2 divisors
    // 4 has 3 divisors
    // 6 has 4 divisors

## 6. Chains

Find the sum of the squares of all the odd numbers from an array of numbers and then print it. Use `map`, `filter`, and `reduce` to solve this problem.

Example
 
    let numbers = [1, 2, 3, 4, 5, 6]
    // 1 + (3 * 3) + (5 * 5) = 35
    // Output: 35

## 7. For Each

Implement a function forEach(array: [Int], _ closure: Int -> ()) that takes an array of integers and a closure and runs the closure for each element of the array.

Example

    var array = [1,2,3,4]
    forEach(array) {
        print($0 + 1)
    }
    
    // Output:
    // 2
    // 3
    // 4
    // 5

## 8. Combine Arrays

Implement a function `combineArrays` that takes 2 arrays and a closure that combines 2 `Ints` into a single `Int`. The function combines the two arrays into a single array using the provided closure.
Assume that the 2 arrays have equal length.

Examples

    let array1 = [1,2,3,4]
    let array2 = [5,5,5,3]
    combineArrays(array1,array2) {
        $0 * $1
    }

    // Output: [5,10,15,12]