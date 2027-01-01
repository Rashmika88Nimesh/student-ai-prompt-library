# Chart Selection Guide

- **Goal:** Pick the right Power BI or Excel visual instead of guessing.
- **Technique Used:** Decision Justification + Anti-Pattern Check
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
I have a dataset with these columns: [LIST COLUMNS, e.g., Date, District, Product Category, Sales LKR].
I want to answer this question: [YOUR BUSINESS QUESTION, e.g., which district grew fastest this year?]

Recommend:
1. The single best chart type (and why)
2. Which field goes on X-axis, Y-axis, and Legend
3. One chart type to AVOID for this question (and why)
```

## Example Input Used for Testing
- Columns: `Month, District, Product Category, Sales LKR`
- Question: `Which district had the highest total sales this year?`

## Sample Output

### 1. Best Chart Type
**Horizontal Bar Chart** — ideal for ranking categories (like districts) from highest to lowest and keeping district names easy to read without tilting text.

### 2. Field Mapping
- **Y-axis (Category):** `District`
- **X-axis (Value):** `SUM of Sales LKR`
- **Legend:** Leave blank for a clean ranking (or add a slicer for `Product Category` instead of cluttering the bars).

### 3. Chart Type to Avoid
**Pie Chart** — if you have more than 4–5 districts, slice sizes look almost identical and become impossible to compare accurately.
