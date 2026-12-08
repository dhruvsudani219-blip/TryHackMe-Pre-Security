# Room 04 – JavaScript: Simple Demo

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Software Basics  
**Room Status:** Completed

## 1. Introduction

This room introduced JavaScript programming through a simple **Guess the Number** game.

The game demonstrates how a program stores values, accepts user input, makes decisions, and repeats actions until the correct number is guessed.

By following the example code, I explored the basic concepts of JavaScript programming.

## 2. Variables

### What are Variables?

Variables are used to store values that a program can access and use.

JavaScript provides different ways to declare variables.

| Keyword | Purpose                                         |
|---------|-------------------------------------------------|
| `let`   | Declares a variable whose value can be changed. |
| `const` | Declares a variable that cannot be reassigned.  |

**Example variables used in the game:**
- Secret number
- User's guess
- Number of attempts (`tries`)

### console.log()

`console.log()` displays information in the JavaScript console.

It is useful for checking values and understanding program execution.

## 3. User Input and Conversion

The game uses the Readline interface to collect input from the user.

### Important Concepts

- **Readline:** Collects a line of input from the user.
- **`parseInt(text, 10)`:** Converts numeric text into an integer using Base-10.

User input is initially received as text. Therefore, it must be converted into a number before performing numerical comparisons.

**Example:**

```javascript
parseInt("15", 10);
```

Output:

```text
15
```

## 4. Conditional Statements

Conditional statements allow a program to make decisions based on specific conditions.

### Important Concepts

| Keyword / Function | Purpose                                                                    |
|--------------------|----------------------------------------------------------------------------|
| `if`               | Executes code when a condition is true.                                    |
| `else`             | Executes alternative code when the condition is false.                     |
| `Math.random()`    | Generates a random decimal number between 0 (inclusive) and 1 (exclusive). |
| `Math.floor()`     | Rounds a number down to the nearest integer.                               |

### Generating a Random Number

The game combines `Math.random()` and `Math.floor()` to generate a random whole number within the range of 1–20.

The program then compares the user's guess with the secret number.

Possible results include:
- Guess is too high.
- Guess is too low.
- Guess is outside the permitted range.
- Correct guess.

## 5. Loops

### What is a While Loop?

A `while` loop repeatedly executes a block of code as long as its condition remains true.

It allows the game to request multiple guesses without repeating the same instructions manually.

### Important Operators and Functions

| Operator / Function | Purpose                                                                |
|---------------------|------------------------------------------------------------------------|
| `while`             | Repeats instructions while a condition is true.                        |
| `!==`               | Checks whether two values are strictly not equal.                      |
| `||`                | Logical OR operator; returns true when at least one condition is true. |
| `rl.close()`        | Closes the Readline interface.                                         |

### Practical Experience

- Explored how the loop requests repeated guesses.
- Observed how the program provides feedback after each guess.
- Followed how the `tries` variable tracks the number of attempts.
- Understood how the loop ends when the correct number is entered.
- Explored how `rl.close()` finishes the input interaction.

## 6. Key Learning Outcomes

After completing this room, I learned:

- Basic JavaScript programming concepts.
- How to declare variables using `let` and `const`.
- How `console.log()` displays information.
- How to collect user input using Readline.
- How to convert text into integers using `parseInt()`.
- How conditional statements control program execution.
- How `Math.random()` and `Math.floor()` generate random numbers.
- How `while` loops repeat instructions.
- How comparison and logical operators work.

## 7. Python vs JavaScript

This room also provided an opportunity to compare JavaScript with the previous Python: Simple Demo room.

Both languages use common programming concepts, including:

- Variables
- User input
- Conditional statements
- Loops

However, their syntax and language features differ.

Understanding these similarities and differences helps build a stronger programming foundation.

## Conclusion

This room strengthened my understanding of JavaScript through a simple interactive number-guessing game.

It introduced important programming concepts such as variables, user input, type conversion, conditional statements, and loops.

These fundamentals provide a useful starting point for learning JavaScript and understanding how interactive programs work.

**Status: Room Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
