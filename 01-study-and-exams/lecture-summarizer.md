# Lecture Notes Summarizer

- **Goal:** Turn messy lecture notes into clear exam revision notes.
- **Technique Used:** Role + Output Format + Constraints
- **Works best with:** ChatGPT / Gemini / Claude

## Prompt Template
```text
Act as a patient university tutor helping a BICT undergraduate revise for exams.
Summarize the lecture notes below into:
1. A 3-sentence overview
2. Key definitions (bullet list, simple language)
3. 5 likely exam questions with short answers



## Example Input Used for Testing
```text
Database Basics - Lecture Notes
- Database = organized collection of structured data stored electronically.
- DBMS (Database Management System) = software used to create, manage, and query databases (e.g., MySQL, PostgreSQL).
- Relational database stores data in tables (rows = records, columns = fields/attributes).
- Primary Key = unique identifier for each row in a table (cannot be NULL, cannot repeat). Example: Student_ID.
- Foreign Key = column in one table that links to the Primary Key of another table to create a relationship.
- Normalization = organizing tables to reduce duplicate data (redundancy) and avoid update errors.
```

## Sample Output

### 1. Overview
A database stores structured data electronically, and a DBMS such as MySQL or PostgreSQL is the software used to manage and query it. Relational databases organize data into tables made of rows and columns, connected using primary and foreign keys. Normalization keeps those tables well-organized by reducing duplicate data and preventing update errors.

### 2. Key Definitions
- **Database:** An organized collection of structured data stored electronically.
- **DBMS:** Software used to create, manage, and query databases (examples: MySQL, PostgreSQL).
- **Table:** Stores data in rows (records) and columns (fields or attributes) inside a relational database.
- **Primary Key:** A unique identifier for each row in a table; it cannot be empty (NULL) or duplicated (example: `Student_ID`).
- **Foreign Key:** A column in one table that links to the Primary Key of another table to create a relationship.
- **Normalization:** Organizing tables to reduce duplicate data (redundancy) and prevent update errors.

### 3. Likely Exam Questions & Short Answers
1. **What is the difference between a database and a DBMS?**
   A database is the organized collection of data, while a DBMS is the software used to create, manage, and query that data.
2. **In a relational table, what do rows and columns represent?**
   Rows represent individual records, and columns represent fields (attributes).
3. **Give two rules that a Primary Key must follow.**
   It cannot be `NULL` (empty) and it cannot repeat (every row must be unique).
4. **How are two tables linked together in a relational database?**
   By using a Foreign Key in one table that references the Primary Key of another table.
5. **Why is normalization used when designing databases?**
   To reduce duplicate data (redundancy) and avoid update errors.
