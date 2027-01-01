# Error Message Fixer

- **Goal:** Understand and fix a coding error without blindly copying code.
- **Technique Used:** Step-by-Step Debugging + Constraints
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Act as a friendly coding mentor teaching a beginner.
I'm getting an error in [LANGUAGE, e.g., Python / SQL].

1. Explain what this error means in plain English (2 sentences max).
2. Identify the exact line causing it.
3. Show the fixed code.
4. Give 1 tip so I don't make this mistake again.

My Code:
[PASTE CODE]

Error Message:
[PASTE ERROR]
```

## Example Input Used for Testing
```python
marks = input("Enter your exam mark: ")
if marks >= 50:
    print("Pass")
else:
    print("Fail")
```
**Error:** `TypeError: '>=' not supported between instances of 'str' and 'int'`

## Sample Output

### 1. Plain-English Meaning
Python is trying to compare text (`str`) with a number (`int`). Because `input()` always stores what the user types as text, Python doesn't know how to check if `"75"` is greater than or equal to `50`.

### 2. Line Causing the Error
`if marks >= 50:` (because `marks` was never converted to an integer on line 1).

### 3. Fixed Code
```python
marks = int(input("Enter your exam mark: "))
if marks >= 50:
    print("Pass")
else:
    print("Fail")
```

### 4. Tip to Remember
Whenever you use `input()` for math or number comparisons, wrap it in `int()` or `float()` right away.
