# JSON Practice – Python, Pandas & DuckDB

## Load JSON Data

```python
import pandas as pd
import json

with open(r"C:\Users\VICTUS\Downloads\employees_practice.json") as file:
    data = json.load(file)

df = pd.json_normalize(data["employees"])
df
```

---

## Q1. Display all employee names

```python
df[["name"]]
```

## Q2. Count total number of employees

```python
len(df["name"])
```

## Q3. Display employees belonging to the IT department

```python
df[df["department"] == "IT"]
```

## Q4. Find employees earning more than 80000

```python
df[df["salary"] > 80000]
```

## Q5. Find the employee with the highest salary

```python
df[df["salary"] == df["salary"].max()]
```

## Q6. Display all active employees

```python
df[df["is_active"] == True]
```

## Q7. Display employees from Bengaluru

```python
df[df["city"] == "Bengaluru"]
```

## Q8. Calculate the average salary of employees

```python
df["salary"].mean()
```

## Q9. Count employees department-wise

```python
df.groupby("department")["salary"].count()
```

## Q10. Find the second-highest salary

Register the DataFrame in DuckDB once:

```python
import duckdb

con = duckdb.connect()
con.register("employees", df)
```

Second row in descending salary order:

```python
con.sql("""
    SELECT salary
    FROM employees
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
""").df()
```

Second-highest distinct salary:

```python
con.sql("""
    SELECT DISTINCT salary
    FROM employees
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
""").df()
```

## Q11. Display employees having Python as a skill

Pandas:

```python
df[df["skills"].apply(lambda x: "Python" in x)]
```

DuckDB:

```python
con.sql("""
SELECT emp_id, name, skills
FROM employees
WHERE list_contains(skills, 'Python')
""").df()
```

## Q12. Display employees having more than one skill

Pandas:

```python
df[df["skills"].apply(lambda x: len(x) > 1)]
```

DuckDB:

```python
con.sql("""
SELECT emp_id, name, skills
FROM employees
WHERE len(skills) > 1
""").df()
```

## Q13. Find employees who joined after 2022

```python
df[df["joining_date"] > "2022-12-31"]
```

## Q14. Display employees who are not active

```python
df[df["is_active"] == False]
```

## Q15. Find employees who have no projects

```python
df[df["projects"].apply(lambda x: len(x) == 0)]
```

## Q16. Extract all project names from all employees

```python
s = df["projects"]

for i in s:
    for j in i:
        print(j["project_name"])
```

## Q17. Count employees assigned to each project

```python
project_list = []

for i, row in df.iterrows():
    for j in row["projects"]:
        project_list.append({
            "emp_id": row["emp_id"],
            "emp_name": row["name"],
            "project_name": j["project_name"]
        })

project_df = pd.DataFrame(project_list)

project_df.groupby("project_name")["emp_id"].nunique()
```

## Q18. Find employees working on the Data Lake Migration project

```python
project_df[
    project_df["project_name"] == "Data Lake Migration"
]
```

To display only employee details:

```python
project_df[
    project_df["project_name"] == "Data Lake Migration"
][["emp_id", "emp_name"]]
```

## Q19. Create a list containing only employee ID, name and salary

```python
emp_list = []

for i, row in df.iterrows():
    emp_list.append({
        "emp_id": row["emp_id"],
        "emp_name": row["name"],
        "salary": row["salary"]
    })

print(emp_list)
```

Alternative:

```python
emp_list = df[["emp_id", "name", "salary"]].to_dict("records")
```

## Q20. Export all active employees into a new JSON file

```python
df1 = df[df["is_active"] == True]

df1.to_json(
    "active_employees.json",
    orient="records",
    indent=4
)
```

---

## Important Corrections

| Question | Correction |
|---|---|
| Q9 | Remove the extra dot before `["salary"]` in `groupby()` |
| Q10 | Use `OFFSET 1` for the second row; use `DISTINCT` for the second-highest distinct salary |
| Q18 | Compare `project_name` with `"Data Lake Migration"`, not `"project_name"` |
| Q20 | Call `to_json()` after filtering to export the active employees |

## Concepts Practised

- Reading JSON with `json.load()`
- Flattening nested JSON with `pd.json_normalize()`
- Pandas filtering and Boolean conditions
- Aggregation with `groupby()`, `count()` and `mean()`
- Working with nested lists and dictionaries
- DuckDB SQL and `list_contains()`
- Converting DataFrames into lists of dictionaries
- Exporting DataFrames to JSON with `to_json()`
