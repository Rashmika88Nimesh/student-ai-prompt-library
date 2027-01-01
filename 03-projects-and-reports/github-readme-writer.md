# GitHub README Writer

- **Goal:** Turn rough project notes into a clean, recruiter-ready GitHub `README.md`.
- **Technique Used:** Role + Template Constraints
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Act as a technical mentor helping a student write a clear, honest GitHub README.
Using the details below, write a clean Markdown README with these sections:
1. Title + 1-line description
2. Problem / Goal
3. Tools & Technologies Used
4. How It Works (bullet steps)
5. Key Results / Screenshots Placeholder
6. What I Learned

Keep it concise, professional, and avoid exaggerated claims.



## Example Input Used for Testing
```text
Student Performance Analyzer. Built in Python and Pandas using a CSV of 120 mock student marks.
Cleans missing values, computes pass/fail status (pass >= 50), average per subject, and generates bar charts with Matplotlib.
Learned how to handle missing data and group rows in Pandas.
```

## Sample Output

```markdown
# Student Performance Analyzer
A beginner Python project that cleans student exam data and summarizes pass rates and subject averages.

## Problem / Goal
Analyze a raw CSV of 120 mock student exam records to quickly spot pass/fail counts and average performance per subject.

## Tools & Technologies Used
- Python
- Pandas
- Matplotlib

## How It Works
- Loads the raw CSV file into a Pandas DataFrame.
- Handles missing values so calculations remain accurate.
- Marks each student as Pass (`>= 50`) or Fail (`< 50`).
- Calculates average scores by subject and saves summary bar charts.

