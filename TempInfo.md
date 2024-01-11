
```sql
-- Script: query_dba_tab_privs_made.sql
SET PAGESIZE 1000  -- Set the number of lines per page
SET LINESIZE 120   -- Set the number of characters per line

-- Set the column formats for better readability
COLUMN grantor FORMAT A15 TRUNCATE
COLUMN grantee FORMAT A15 TRUNCATE
COLUMN table_name FORMAT A30 TRUNCATE
COLUMN privilege FORMAT A15 TRUNCATE
COLUMN grantable FORMAT A10 TRUNCATE

-- Execute the query
SELECT 
    Grantor, 
    Grantee, 
    Table_Name, 
    Privilege, 
    Grantable 
FROM 
    DBA_TAB_PRIVS_MADE
ORDER BY 
    Grantor, Grantee, Table_Name;
```
