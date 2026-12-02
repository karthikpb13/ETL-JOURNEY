
# SCD Type Datatypes

- Number
- String
- Date
- TIMESTAMP_LTZ
- TIMESTAMP_NTZ

## Validating between Oracle and Databricks

### Oracle
```sql
SELECT id, TO_CHAR(dt_col, 'YYYY-MM-DD HH24:MI:SS') AS dt_str
FROM src_table;
```

### Databricks
```sql
SELECT id, date_format(dt_col, 'yyyy-MM-dd HH:mm:ss') AS dt_str
FROM tgt_table;
```

## Snowflake and Databricks

### Snowflake
```sql
SELECT id, TO_CHAR(dt_col, 'YYYY-MM-DD HH24:MI:SS') AS dt_str
FROM src_table;
```

### Databricks
```sql
SELECT id, date_format(dt_col, 'yyyy-MM-dd HH:mm:ss') AS dt_str
FROM tgt_table;
```

## Oracle and Snowflake

### Oracle
```sql
SELECT id, TO_CHAR(dt_col, 'YYYY-MM-DD HH24:MI:SS') AS dt_str
FROM src_table;
```

### Snowflake
```sql
SELECT id, TO_CHAR(dt_col, 'YYYY-MM-DD HH24:MI:SS') AS dt_str
FROM tgt_table;
```

## Date and Timestamp Data Type Comparison

| Meaning | Oracle | Snowflake | Databricks |
|---|---|---|---|
| Date only | DATE (always has a time part, 00:00:00 if unused) | DATE | DATE |
| Time only | None | TIME(n) | None |
| Date and time, no time zone | DATE (to seconds), TIMESTAMP(n) | TIMESTAMP_NTZ(n) (also DATETIME, or TIMESTAMP by default) | TIMESTAMP_NTZ |
| Time zone aware, shown in session time zone | TIMESTAMP(n) WITH LOCAL TIME ZONE | TIMESTAMP_LTZ(n) | TIMESTAMP |
| Offset kept with the value | TIMESTAMP(n) WITH TIME ZONE | TIMESTAMP_TZ(n) | Not available |
| Interval (year to month) | INTERVAL YEAR(p) TO MONTH | None | INTERVAL YEAR TO MONTH |
| Interval (day to second) | INTERVAL DAY(p) TO SECOND(n) | None | INTERVAL DAY TO SECOND |
| Fractional seconds precision | 0 to 9 (default 6) | 0 to 9 (default 9) | 6 only (microseconds) |
| Range | 4712 BC to 9999 AD | 0001 to 9999 | 0001 to 9999 |
| Default date display | DD-MON-YY | YYYY-MM-DD | yyyy-MM-dd |
| Default timestamp display | DD-MON-YY HH.MI.SSXFF AM | YYYY-MM-DD HH24:MI:SS.FF3 | yyyy-MM-dd HH:mm:ss[.SSSSSS] |
| Convert to text | TO_CHAR(dt,'YYYY-MM-DD HH24:MI:SS') | TO_CHAR(dt,'YYYY-MM-DD HH24:MI:SS') | date_format(dt,'yyyy-MM-dd HH:mm:ss') |

## Scale and Precision

Precision (p) is the total number of digits a number can hold.

Scale (s) is how many of those digits come after the decimal point.

- In Oracle it is (38,127)
- In Snowflake it is (38,37)
- In Databricks it is (38,38)

## Validation Approach

In Databricks, the source data (Oracle on-prem) is available through Lakehouse Federation, and the target data (parquet files in ADLS) is available through an external table. We run our validation queries on both inside Databricks and compare the results.

In SQL Editor.
