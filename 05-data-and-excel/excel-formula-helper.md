# Excel Formula Helper

- **Goal:** Get the exact Excel formula for a task plus a simple explanation of how it works.
- **Technique Used:** Direct Answer + Breakdown
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
I'm using Microsoft Excel. Give me the exact formula for this task:
[DESCRIBE WHAT YOU WANT, e.g., look up a student's grade from another sheet using Student ID]

My columns are:
[LIST COLUMN LETTERS & HEADERS, e.g., Column A: Student ID, Column B: Name, Sheet2 A:D]

Include:
1. The exact formula to copy-paste
2. A 2-sentence plain-English explanation of how it works
3. One common error to watch out for (e.g., #N/A or #VALUE!)
```

## Example Input Used for Testing
- Task: Look up a student's final grade from `Grades` sheet using `Student ID`.
- Columns: `Sheet1` Column A (`Student ID`), `Grades` Column A (`Student ID`), Column C (`Grade`).

## Sample Output

### 1. Exact Formula
```excel
=XLOOKUP(A2, Grades!A:A, Grades!C:C, "Not Found")
```

### 2. How It Works
Excel looks for the `Student ID` in cell `A2` inside Column A of the `Grades` sheet. When it finds an exact match, it returns the matching grade from Column C—or displays `"Not Found"` if the ID isn't there.

### 3. Common Error to Watch Out For
- `#NAME?` happens on older Excel versions that don't support `XLOOKUP`. Use `=IFERROR(VLOOKUP(A2, Grades!A:C, 3, FALSE), "Not Found")` as a fallback.
