# Pandas Practice – My Answers

**Dataset:** `pandas_practice_workbook.xlsx`  
**Status:** Work in progress. Code is preserved as submitted and has not been corrected.

```python
import pandas as pd

df = pd.read_excel("pandas_practice_workbook.xlsx")
```

## Basic Operations

### Q1. Display the first 5 rows.
```python
df.head()
```

### Q2. Display the last 5 rows.
```python
df.tail()
```

### Q3. Find the number of rows and columns.
```python
df.shape
```

### Q4. Display all column names and data types.
```python
df.columns
```

### Q5. Generate a statistical summary of numeric columns.
```python
# Not answered yet
```

## Missing Values

### Q6. Count missing values in each column.
```python
# Not answered yet
```

### Q15. Replace missing city values with 'Unknown'.
```python
df.fillna('Unknown')
```

### Q16. Drop rows where city is missing and count remaining rows.
```python
df[df['city']='Unknown'].count()
```

## Column Selection and Filtering

### Q7. Display only name, department and salary columns.
```python
df[['name','department','city']]
```

### Q8. Find employees with salary greater than 60000.
```python
df[df['salary']>60000]
```

### Q9. Find employees working in the IT department.
```python
df[df['department']=='IT']
```

### Q10. Find employees located in Bangalore or Pune.
```python
df[df['city']=='Banglore' or df['city']=='Pune']]
```

### Q11. Find employees with experience between 3 and 6 years.
```python
df[(df['experience']>=3) & (df['experience']<=6)]
```

### Q12. Find employees whose names start with 'A'.
```python
df[df['name'].str.startswith('A')]
```

## Sorting

### Q13. Sort employees by salary in descending order.
```python
df.sort_values('salary',ascending=False)
```

### Q14. Sort by department ascending and salary descending.
```python
df.sort_values(
    by=['department', 'salary'],
    ascending=[True, False]
)
```

## Duplicate Handling

### Q17. Identify duplicate rows based on name and department.
```python
df.duplicated(subset=['name', 'department'])
```

### Q18. Display all employees whose names appear more than once.
```python
df['name'].value_counts() > 1
```

### Q19. Remove duplicates based on name and department, keeping the first occurrence.
```python
# Not answered yet
```

## Calculated Columns

### Q20. Create annual_salary = monthly salary * 12.
```python
df['annual_salary']=df['salary']*12
```

### Q21. Create experience_band: Junior < 3; Mid-level 3–5; Senior > 5.
```python
# Not answered yet
```

## Aggregation and GroupBy

### Q22. Calculate the average salary of all employees.
```python
df['salary'].mean()
```

### Q23. Find minimum, maximum and average salary for each department.
```python
df.groupby("department")["salary"].agg(
    ['min', 'max', 'mean']
)
```

### Q24. Count employees in each department.
```python
df.grouby("department")["name"].count()
```

### Q25. Calculate total salary expenditure for each city, excluding missing cities.
```python
df.groupby("city")["salary"].sum()
```

### Q26. Find the highest-paid employee in each department.
```python
d.query("""

        SELECT emp_id,name,department,salary
        FROM 
        (
        SELECT emp_id,name,department,salary, DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS RN
        FROM df
        )
        WHERE RN =1 
""").df()
```

## Date Operations

### Q27. Convert joining_date to datetime and extract the joining year.
```python
# Not answered yet
```

### Q28. Count employees who joined in each year.
```python
# Not answered yet
```

## Advanced

### Q29. Find the top 3 highest-paid employees in each department.
```python
# Not answered yet
```

## Export

### Q30. Save the cleaned DataFrame with missing cities filled as 'Unknown' into a new CSV file.
```python
# Not answered yet
```
