# Room 03 – Python: Simple Demo

**Platform:** TryHackMe  
**Learning Path:** Pre Security  
**Module:** Software Basics  
**Room Status:** Completed

## 1. Introduction

This room introduced the basics of Python programming by building a simple **Guess the Number** game.

In this game:
- The computer selects a random number between 1 and 20.
- The player tries to guess the number.
- The program provides feedback such as "Too High" or "Too Low".
- The game ends when the player guesses correctly.

### What is Python?

Python is a high-level, general-purpose programming language used for developing different types of applications, including automation tools and web applications.

## 2. Running the Initial Draft – `guess_v1.py`

The first task involved running an incomplete version of the Guess the Number game.

### Concepts Learned

- **Variables:** Store values that a program can use.
- **`input()`:** Accepts information entered by the user.
- **`print()`:** Displays messages and output on the screen.

### Practical Experience

- Ran the initial Python script.
- Observed its input prompt and output.
- Entered a number to interact with the program.
- Understood how user input is received and displayed.

## 3. Testing Conditional Statements – `guess_v2.py`

The second version introduced conditional statements to control the game's behaviour.

### Concepts Learned

Python uses conditional statements to make decisions based on specific conditions.

| Statement / Operator | Purpose                                                      |
|----------------------|--------------------------------------------------------------|
| `if`                 | Executes code when a condition is true.                      |
| `elif`               | Checks another condition if the previous condition is false. |
| `else`               | Executes code when none of the previous conditions are true. |
| `!=`                 | Checks whether two values are not equal.                     |

### Practical Experience

Tested different guesses:

- Numbers outside the 1–20 range.
- Guesses lower than the secret number.
- Guesses higher than the secret number.
- The correct guess.

The program displayed different messages depending on the entered number.

## 4. Running the Completed Game – `guess_v3.py`

The final version introduced a loop to allow repeated guesses until the player finds the correct number.

### Concepts Learned

**While Loop:**

A `while` loop repeatedly executes instructions as long as its condition remains true.

**Attempt Counter:**

The program can count the number of guesses made by the player and display the total when the correct number is found.

### Practical Experience

- Ran the completed Guess the Number game.
- Entered multiple guesses.
- Observed how the loop requested another guess after an incorrect answer.
- Successfully completed the game.
- Observed the total number of attempts.

## 5. Key Python Concepts Summary

| Concept   | Purpose                                        |
|-----------|------------------------------------------------|
| Variables | Store data.                                    |
| `input()` | Accept user input.                             |
| `print()` | Display output.                                |
| `if`      | Check a condition.                             |
| `elif`    | Check an additional condition.                 |
| `else`    | Handle other conditions.                       |
| `!=`      | Check whether values are different.            |
| `while`   | Repeat instructions while a condition is true. |

## 6. Key Learning Outcomes

After completing this room, I learned:

- Basic introduction to Python programming.
- How variables store information.
- How to accept user input and display output.
- How conditional statements control program execution.
- How to use `if`, `elif`, and `else`.
- How the `while` loop repeats instructions.
- How variables, conditions, and loops work together in an interactive program.

## Conclusion

This room provided a practical introduction to Python through a simple Guess the Number game.

It helped me understand the fundamentals of programming, including variables, user input, conditional statements, and loops.

These concepts provide a foundation for learning Python scripting, automation, and cybersecurity-related programming.

**Status: Room Completed**

---

*Documented as part of my TryHackMe Pre Security learning journey.*
