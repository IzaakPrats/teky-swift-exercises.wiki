## 1. Average

You are given 2 Doubles `a` and `b`. Print their average.

Example

    let a = 2.0
    let b = 5.0
    // Output: 3.5

## 3.2 Weighted Average

You are given 3 grades stored in 3 variables of type `Double` `finalsGrade`, `midtermGrade`, `projectGrade`. These grades are used to compute the grade for a class. `finalsGrade` represents 50% of the grade. `midtermGrade` represents 20% of the grade. `projectGrade` represents 30% of the final grade.

Print the grade for the class.

Example

    let finalsGrade = 2.0
    let midtermGrade = 5.0
    let projectGrade = 3.0
    // Output: 2.7

## 3.3 Tipping

You have the cost of a meal at a restaurant stored in a variable `mealCost` of type `Double`.
You would like to leave a tip of a certain percentage. The percentage is stored in a variable `tip` of type `Int`.
Print the total cost of the meal.

Example

    let mealCost = 3.5
    let tip = 25
    // Output: 4.2

## 3.4 Rounding

You are given a variable `number` of type `Double`. Create a new variable called `roundedNumber` that has at most `1` digit after the decimal dot.

Example

    let number = 5.1517
    // Expected: roundedNumber = 5.1

## 3.5 Above Average

You are given the following: 
  - Three grades obtained by 3 students in a class stored in variables `grade1`, `grade2`, `grade3` of type `Double`. 
  - Your grade in the class stored in a variable `yourGrade` of type `Double`.

Print `above average` if your grade is greater than the class average or `below average` otherwise.

Note: The average of the class includes your grade.

Example

    let grade1 = 7.0
    let grade2 = 9.0
    let grade3 = 5.0
    let yourGrade = 8.0
    // Output: "above average"

## 6. Fields

A farmer is harvesting wheat from a number of wheat fields, given in a variable `numberOfFields` of type `Int`.
Each field produces the same quantity of wheat given in a variable `wheatYield` of type `Double`.
Sometimes the harvest is increased by `50%` due to favorable weather conditions. You are given this information in a variable `weatherWasGood` of type `Bool`.

Print the total amount of wheat that the farmer will harvest.

Example

    let numberOfFields:Int = 5
    let wheatYield:Double = 7.5
    let weatherWasGood:Bool = true
    // Output: 56.25
