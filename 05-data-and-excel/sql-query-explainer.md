# SQL Query Explainer

- **Goal:** Understand a SQL query and spot ways to make it clearer.
- **Technique Used:** Step-by-Step Breakdown
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Explain this SQL query to a beginner step by step in the order SQL actually processes it (FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY).
Show one sample row of what the output table looks like, and mention if there's a simpler way to write it.

SQL Query:
[PASTE QUERY HERE]
```

## Example Input Used for Testing
```sql
SELECT category, SUM(amount_lkr) AS total_sales
FROM sales
WHERE sale_date >= '2026-01-01'
GROUP BY category
HAVING SUM(amount_lkr) > 100000
ORDER BY total_sales DESC;
```

## Sample Output

### Execution Order Breakdown
1. **`FROM sales`:** Starts with the `sales` table.
2. **`WHERE sale_date >= '2026-01-01'`:** Keeps only sales made in 2026 or later (filters individual rows).
3. **`GROUP BY category`:** Bundles matching product categories together.
4. **`HAVING SUM(amount_lkr) > 100000`:** Keeps only categories whose total sales exceed LKR 100,000 (filters groups).
5. **`SELECT category, SUM(amount_lkr) AS total_sales`:** Chooses the two columns to show and renames the sum to `total_sales`.
6. **`ORDER BY total_sales DESC`:** Sorts from highest total sales to lowest.

### Sample Output Row
| category | total_sales |
| --- | --- |
| Electronics | 450000 |

### Simplification Tip
The query is already clean and readable—just make sure your `sale_date` column is stored as a proper `DATE` type so the filter works reliably.
