


```python
# Mapping Oracle database data types to SQLite3 data types
oracle_to_sqlite3_types = {
    "VARCHAR2": "TEXT",        # Oracle VARCHAR2 to SQLite TEXT
    "NVARCHAR2": "TEXT",       # Oracle NVARCHAR2 to SQLite TEXT
    "NUMBER": "REAL",          # Oracle NUMBER to SQLite REAL
    "FLOAT": "REAL",           # Oracle FLOAT to SQLite REAL
    "LONG": "TEXT",            # Oracle LONG to SQLite TEXT
    "DATE": "TEXT",            # Oracle DATE to SQLite TEXT
    "TIMESTAMP": "TEXT",       # Oracle TIMESTAMP to SQLite TEXT
    "RAW": "BLOB",             # Oracle RAW to SQLite BLOB
    "LONG RAW": "BLOB",        # Oracle LONG RAW to SQLite BLOB
    "BLOB": "BLOB",            # Oracle BLOB to SQLite BLOB
    "CLOB": "TEXT",            # Oracle CLOB to SQLite TEXT
    "NCLOB": "TEXT",           # Oracle NCLOB to SQLite TEXT
    "CHAR": "TEXT",            # Oracle CHAR to SQLite TEXT
    "NCHAR": "TEXT",           # Oracle NCHAR to SQLite TEXT
    "BFILE": "BLOB",           # Oracle BFILE to SQLite BLOB (Limited support)
    "ROWID": "TEXT",           # Oracle ROWID to SQLite TEXT
    "UROWID": "TEXT",          # Oracle UROWID to SQLite TEXT
    "INTERVAL YEAR TO MONTH": "TEXT", # Oracle INTERVAL to SQLite TEXT
    "INTERVAL DAY TO SECOND": "TEXT"  # Oracle INTERVAL to SQLite TEXT
}
```