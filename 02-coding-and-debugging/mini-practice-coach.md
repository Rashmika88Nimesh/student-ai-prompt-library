# Mini Practice Coach

- **Goal:** Practice coding with small, manageable exercises instead of overwhelming projects.
- **Technique Used:** Scaffolding + Interactive Hinting
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Give me 3 small, beginner-friendly coding exercises to practice [CONCEPT, e.g., Python loops / Pandas filtering / SQL GROUP BY].
For each exercise, give:
- Problem statement (2 sentences)
- Sample input and expected output
- One small hint

Do NOT give me the solutions yet. Wait for me to paste my attempt first, then review it.
```

## Example Input Used for Testing
`[CONCEPT]` = `Python lists and for loops`

## Sample Output

### Exercise 1: Print Passing Marks
- **Problem:** Given a list of student marks, print only the marks that are 50 or above. Each passing mark should appear on its own line.
- **Input:** `[42, 78, 50, 31, 90]` → **Expected Output:** `78`, `50`, `90`
- **Hint:** Use a `for` loop with an `if` statement inside it.

### Exercise 2: Count Total Students
- **Problem:** Given a list of names, print how many names are in the list in the format `Total students: X`.
- **Input:** `["Nimal", "Kasun", "Dilini", "Amaya"]` → **Expected Output:** `Total students: 4`
- **Hint:** Python has a built-in function to check list length—or count with a loop variable starting at `0`.

### Exercise 3: Calculate the Average
- **Problem:** Given a list of 4 quiz scores, calculate and print the average score.
- **Input:** `[10, 15, 20, 15]` → **Expected Output:** `15.0`
- **Hint:** Divide the total sum by the number of scores in the list.

