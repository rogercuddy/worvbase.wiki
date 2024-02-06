```sql
UPDATE your_table
SET your_column = REGEXP_REPLACE(your_column, '[^ -~]', '')
WHERE REGEXP_LIKE(your_column, '[^ -~]');
```
