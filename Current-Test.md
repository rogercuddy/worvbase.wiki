
```python
import cx_Oracle

def copy_table(source_username: str, source_password: str, destination_username: str, 
               destination_password: str, table_name: str) -> None:
    """
    This function copies a table and its data from one Oracle database instance to another.

    Args:
    source_username (str): Username for source database.
    source_password (str): Password for source database.
    destination_username (str): Username for destination database.
    destination_password (str): Password for destination database.
    table_name (str): Name of the table to copy.

    Returns:
    None
    """

    # Create connection string for source and destination database
    source_dsn = cx_Oracle.makedsn('TESTP', '1521', service_name='TESTP')
    destination_dsn = cx_Oracle.makedsn('TESTU', '1521', service_name='TESTU')

    # Connect to source database
    source_conn = cx_Oracle.connect(user=source_username, password=source_password, dsn=source_dsn)
    source_cursor = source_conn.cursor()

    # Query column names and types
    source_cursor.execute(f"SELECT COLUMN_NAME, DATA_TYPE FROM USER_TAB_COLUMNS WHERE TABLE_NAME = '{table_name}'")
    columns = source_cursor.fetchall()

    # Query entire table
    source_cursor.execute(f"SELECT * FROM {table_name}")
    rows = source_cursor.fetchall()

    # Connect to destination database
    destination_conn = cx_Oracle.connect(user=destination_username, password=destination_password, dsn=destination_dsn)
    destination_cursor = destination_conn.cursor()

    # Drop table in destination database if it exists
    destination_cursor.execute(f"BEGIN EXECUTE IMMEDIATE 'DROP TABLE {table_name}'; EXCEPTION WHEN OTHERS THEN IF SQLCODE != -942 THEN RAISE; END IF; END;")

    # Recreate table schema in destination database
    destination_cursor.execute(f"CREATE TABLE {table_name} ({', '.join([f'{name} {type}' for name, type in columns])})")

    # Insert data into new table
    for row in rows:
        # Create insertion query
        query = f"INSERT INTO {table_name} VALUES ({', '.join([':' + str(i + 1) for i in range(len(row))])})"
        destination_cursor.execute(query, row)

    # Grant select privileges to 'TEAMU'
    destination_cursor.execute(f"GRANT SELECT ON {table_name} TO TEAMU")

    # Commit changes and close connections
    destination_conn.commit()
    source_conn.close()
    destination_conn.close()

# Call the function
copy_table('source_username', 'source_password', 'destination_username', 'destination_password', 'table_name')
```