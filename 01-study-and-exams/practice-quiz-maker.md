# Practice Quiz Maker

- **Goal:** Generate a realistic self-test from any topic or syllabus outline.
- **Technique Used:** Structured Output + Difficulty Scaling
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Create a 6-question practice quiz on [TOPIC / MODULE NAME] for an undergraduate exam.
- 2 easy questions (definitions)
- 2 medium questions (compare or explain how it works)
- 2 scenario questions (apply the concept to a real situation)

List all questions first. Put the answer key and brief 1-sentence explanations at the very end so I can try solving them before peeking.
```

## Example Input Used for Testing
`[TOPIC / MODULE NAME]` = `SQL Basics and JOINs`

## Sample Output

### Questions
1. *(Easy)* What does the `WHERE` clause do in a SQL query?
2. *(Easy)* What is the purpose of `GROUP BY` in SQL?
3. *(Medium)* What is the main difference between `INNER JOIN` and `LEFT JOIN`?
4. *(Medium)* How is `WHERE` different from `HAVING`?
5. *(Scenario)* A store has a `Customers` table and an `Orders` table. You want to list **every customer**, including those who have never placed an order. Which join should you use and why?
6. *(Scenario)* You want to find which product categories made more than LKR 500,000 in total sales. Which clauses do you need to combine?

### Answer Key
1. Filters individual rows **before** any grouping happens.
2. Groups rows that share the same value so aggregate functions like `SUM()`, `COUNT()`, or `AVG()` can be applied to each group.
3. `INNER JOIN` returns only matching rows from both tables, while `LEFT JOIN` returns all rows from the left table plus matching rows from the right (filling `NULL` where there is no match).
4. `WHERE` filters rows before grouping; `HAVING` filters groups **after** `GROUP BY`.
5. `LEFT JOIN` starting from `Customers`, so customers without matching orders still appear with `NULL` order values.
6. `GROUP BY` (to group by product category), `SUM()` (to total sales), and `HAVING` (to keep only categories above 500,000).
