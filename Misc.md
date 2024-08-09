## resize
```sql
DECLARE
   v_count NUMBER;
BEGIN
   SELECT COUNT(*)
   INTO v_count
   FROM all_tables
   WHERE table_name = UPPER('your_table_name') AND owner = UPPER('your_schema_name');

   IF v_count = 1 THEN
      EXECUTE IMMEDIATE 'ALTER TABLE your_table_name MODIFY (your_column_name VARCHAR2(new_size))';
      DBMS_OUTPUT.PUT_LINE('Column resized successfully');
   ELSE
      DBMS_OUTPUT.PUT_LINE('Table does not exist');
   END IF;
EXCEPTION
   WHEN OTHERS THEN
      DBMS_OUTPUT.PUT_LINE('An error occurred: ' || SQLERRM);
END;
/
```
