# Code Explainer

- **Goal:** Read and understand unfamiliar code step by step.
- **Technique Used:** Structured Walkthrough + Beginner Framing
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Explain the following [LANGUAGE] code to a beginner step by step.
- Start with a 1-sentence summary of what the whole script does.
- Then walk through each section (input → logic → output) using simple bullets.
- Highlight any built-in functions or syntax a beginner should remember.

Code:
[PASTE CODE HERE]
```

## Example Input Used for Testing
```python
import pandas as pd

df = pd.read_csv("students.csv")
passed = df[df["marks"] >= 50]
print(passed["name"].count())
```

## Sample Output

### Summary
This script reads a CSV file of student data, filters for students who scored 50 or more, and prints how many passed.

### Step-by-Step Breakdown
- **Import (`import pandas as pd`):** Loads the Pandas library and gives it the short nickname `pd`.
- **Input (`pd.read_csv("students.csv")`):** Opens `students.csv` and stores it as a table (called a DataFrame) inside the variable `df`.
- **Logic (`df[df["marks"] >= 50]`):** Checks every row in the `marks` column and keeps only the rows where the value is 50 or higher, saving them into `passed`.
- **Output (`print(passed["name"].count())`):** Counts the non-empty values in the `name` column of `passed` and prints the total.

### Key Syntax to Remember
- `pd.read_csv()` — loads a CSV file into a table.
- `df[df["col"] >= value]` — basic row filtering in Pandas.
- `.count()` — counts non-empty entries in a column.
