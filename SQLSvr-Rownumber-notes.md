the ROW_NUMBER() function is often used in SQL Server to implement pagination. Here’s an example of how you can do it:

SQL

```sql
DECLARE @PageSize INT = 10, @PageNumber INT = 1;

WITH Results_RowNumber AS (
    SELECT ROW_NUMBER() OVER (ORDER BY [column name]) AS RowNum, *
    FROM [table name]
)
SELECT *
FROM Results_RowNumber
WHERE RowNum >= ((@PageNumber - 1) * @PageSize + 1) 
AND RowNum < (@PageNumber * @PageSize + 1)

```

@PageSize is the number of records per page, and @PageNumber is the current page number.
The WITH Results_RowNumber AS (...) clause creates a temporary result set where each record has a row number.
The SELECT * FROM Results_RowNumber WHERE RowNum >= ((@PageNumber - 1) * @PageSize + 1) AND RowNum < (@PageNumber * @PageSize + 1) statement selects only the records for the current page.
Please replace [column name] with the name of the column you want to sort by, and [table name] with the name of your table.

This query will return the records for the first page. To get the records for a different page, you can change the value of @PageNumber.