# XML Practice – Pandas Solutions

## Load XML Data

```python
import pandas as pd

df = pd.read_xml("employees_practice.xml", xpath=".//employee")
```

## Q1. Display all employee names

```python
df[["name"]]
```

## Q2. Count total number of employees

```python
len(df)
# Alternative: df.shape[0]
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
df["department"].value_counts()
# Alternative: df.groupby("department").size()
```

## Q10. Find the second-highest salary

```python
df[df["salary"] == df["salary"].nlargest(2).iloc[-1]]
```

For the second-highest distinct salary:

```python
df[df["salary"] == df["salary"].drop_duplicates().nlargest(2).iloc[-1]]
```

## Q11. Find employees who joined after 2022

```python
df[df["joining_date"] > "2022-12-31"]
```

## Q12. Display employees who are not active

```python
df[df["is_active"] == False]
```

## Q13. Find employees older than 30 years

```python
df[df["age"] > 30]
```

## Q14. Find employees having salary between 60000 and 90000

```python
df[(df["salary"] >= 60000) & (df["salary"] <= 90000)]
# Alternative: df[df["salary"].between(60000, 90000)]
```

## Q15. Sort employees by salary in descending order

```python
df.sort_values("salary", ascending=False)
```

## Q16. Find the minimum salary in each department

```python
df.groupby("department")["salary"].min()
```

## Q17. Display the top 3 highest-paid employees

```python
df.nlargest(3, "salary")
```

## Q18. Find employees whose names contain 'A'

```python
df[df["name"].str.contains("A", case=False, na=False)]
```

To find names starting with A:

```python
df[df["name"].str.startswith("A", na=False)]
```

## Q19. Calculate total salary department-wise

```python
df.groupby("department")["salary"].sum()
```

## Q20. Export all active employees into active_employees.json

```python
df1 = df[df["is_active"] == True]

df1.to_json("active_employees.json", orient="records", indent=4)
```

---

## Important Corrections

| Question | Issue | Correction |
|---|---|---|
| Q2 | `len[df]` uses square brackets | Use `len(df)` |
| Q6 | Only created a Boolean Series | Filter with `df[...]` |
| Q7 | Only created a Boolean Series | Filter with `df[...]` |
| Q11 | Date condition was after 2021 | Use `2022-12-31` to find dates after 2022 |
| Q14 | Missing parentheses around conditions | Put parentheses around each condition |
| Q15 | Sorted ascending | Use `ascending=False` for descending |
| Q18 | `startswith()` checks only the beginning | Use `str.contains()` to search anywhere |
| Q20 | `df1` was a Boolean Series, not a DataFrame | Filter rows first, then call `to_json()` |

## Concepts Practised

- Reading XML using `pd.read_xml()`
- Selecting columns and filtering rows
- Boolean conditions and comparison operators
- Counting records with `len()` and `shape`
- Aggregation with `mean()`, `min()`, `sum()` and `value_counts()`
- Grouping with `groupby()`
- Sorting with `sort_values()`
- Top-N selection with `nlargest()`
- String matching with `str.contains()` and `str.startswith()`
- Exporting filtered DataFrames to JSON with `to_json()`
