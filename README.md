This repository contains the Jupyter Notebook (python assignment 3.ipynb) for Python Assignment 3, demonstrating the use of while loops, control flow statements (break, continue, else), for loops, and user-defined functions.

Overview of Tasks
1. Number Guessing Game (while Loop & Control Statements)

Objective: Generate a random integer between 1 and 10 and give the user 3 valid attempts to guess it.

Key Concepts:

Uses the random module (random.randint(1, 10)) to select the secret number.

Validates input range (1 to 10), using continue so out-of-range guesses do not deduct from the 3 attempts.

Provides directional feedback (too high or too low) and uses break upon a correct guess.

Uses a while-else block to display a losing message if all 3 attempts are exhausted.

2. Multiplication Table Generator (for Loop)

Objective: Prompt the user for an integer and print its multiplication table from 1 to 10.

Key Concepts:

Iterates from 1 through 10 using range(1, 11).

Formats each line cleanly (number x i = result) using Python f-strings.


3. BMI Calculator (Functions)Objective: Calculate and display the user's Body Mass Index (BMI) rounded to two decimal places.Key Concepts:Defines a reusable function calculate_bmi(weight, height) implementing:
$$\text{BMI} = \frac{\text{weight (kg)}}{[\text{height (m)}]^2}$$Handles decimal user inputs with float() and formats the output using :.2f.
