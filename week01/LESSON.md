# Week 1: Your first Python program

Python, Git and VS Code are already installed on your computer, so you can start right away.

## Part A: Watch (about 2 hours)
CS50P **Lecture 0: Functions, Variables** at https://cs50.harvard.edu/python/weeks/0/

## Part B: Try it (10 minutes)
1. Open this folder in VS Code (File → Open Folder → `Medical AI Engineer`).
2. Create a file called `week01/hello.py` and type the line below yourself. Don't copy and paste it.
   ```python
   name = input("What's your name? ")
   print(f"Hello, Dr. {name}!")
   ```
3. Run it in the terminal:
   ```
   python week01/hello.py
   ```

## Part C: Your first clinical tool (about 2 hours)
Write `week01/bmi.py`, which:
1. Asks for weight in **kg**
2. Asks for height in **cm** (remember to convert to metres)
3. Calculates BMI = weight / height²
4. Prints the BMI rounded to 1 decimal place
5. **Bonus:** prints the WHO category (Underweight < 18.5, Normal 18.5–24.9, Overweight 25–29.9, Obese ≥ 30)

Hints: `input()` always gives you text, so use `float()` to turn it into a number. The `round()` function rounds numbers.
For the bonus, look up `if` / `elif` / `else`.

Example run:
```
Weight (kg): 70
Height (cm): 175
BMI: 22.9 (Normal)
```

## Part D: Check-in
When you finish, tell Claude **"review my week 1"**. I'll review your code and quiz you on 3 concepts.
Fill in Week 1 of the progress log in `ROADMAP.md`.
