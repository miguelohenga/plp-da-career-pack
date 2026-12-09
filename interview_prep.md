# Interview Preparation

## Technical Questions

**1. Explain a LEFT JOIN.**
A LEFT JOIN returns all records from the left table, and the matched records from the right table. If there is no match, the result is NULL on the right side. I used this in my Capstone project to ensure I kept all users even if they had zero transactions.

**2. How do you handle missing data?**
I first quantify the missing data. If it's a small percentage, I might drop those rows. If it's larger, I impute the missing values using the mean/median for numerical data, or the mode for categorical data. I also create a flag column to track imputed data, as I did in the PesaPap assignment.

**3. Mean vs. Median.**
The mean is the mathematical average, which is sensitive to extreme outliers. The median is the middle value when data is sorted, which is more robust and better for skewed data (like income or transaction amounts).

**4. What does a p-value mean?**
A p-value measures the probability of obtaining the observed results if the null hypothesis is true. In my Capstone, I ran a T-test and got a p-value < 0.05, which means there is less than a 5% chance the gender gap in mobile money was due to random luck, so we reject the null hypothesis.

**5. How would you investigate a sudden drop in sales?**
I would first verify the data isn't broken (checking for missing dates or pipeline errors). Then I would segment the data by region, product, and channel to isolate where the drop is happening. Finally, I would check external factors (e.g., holidays, website downtime).

## Behavioral Questions (STAR Method)

**1. Tell me about a time you had to meet a tight deadline.**
*   **Situation:** During Week 6, I had to complete a massive Capstone Project (Assignment 6A) in a single day.
*   **Task:** I needed to clean data, build SQL queries, run Python stats, and create a dashboard.
*   **Action:** I broke the project into hourly chunks, prioritized the core deliverables (SQL and Python), and quickly debugged column naming errors by inspecting the database schema.
*   **Result:** I successfully submitted a fully functional repository and dashboard on time, earning the completion of my capstone.

**2. Tell me about a time you solved a complex problem.**
*   **Situation:** In the PesaPap assignment, my SQL queries kept failing with a "no such column" error.
*   **Task:** I needed to figure out why the database didn't recognize my column names.
*   **Action:** Instead of guessing, I wrote a `PRAGMA table_info` query in Python to inspect the actual schema of the SQLite database. I discovered the World Bank used short codes like `fin17a` and `economycode` instead of long names.
*   **Result:** I updated all my SQL and Python code to match the actual schema, and the entire analysis ran perfectly.
