# Basic Stage - Mini Project: Number Guessing Game

Build a simple number guessing game.

## Requirements
1. Generate a random number between 1 and 100.
2. Ask the user to guess the number.
3. Tell the user if their guess is too high or too low.
4. Count the number of attempts.
5. Display a congratulatory message when they guess correctly.

## Starter Code
```python
import random
secret = random.randint(1, 100)
attempts = 0
while True:
    guess = int(input('Guess the number (1-100): '))
    attempts += 1
    # TODO: add your logic here
```
