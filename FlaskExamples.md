[DB Connections](#db-connections)  
[Change Log](#change-log)  

## Change Log
```html
<body class="easyui-layout">
    <!-- Center Layout (DataGrid) -->
    <div data-options="region:'center'">
        <table id="dg" class="easyui-datagrid" style="width:100%;height:100%"
               data-options="
                   url: 'data.json',
                   method: 'get',
                   columns: [[
                       {field:'id',title:'ID'},
                       {field:'name',title:'Name',editor:'text'},
                       {field:'price',title:'Price',editor:'numberbox'}
                   ]],
                   toolbar: [{
                       text: 'Add',
                       iconCls: 'icon-add',
                       handler: addRow  // Updated add handler
                   }],
                   onAfterEdit: logEdit,
                   onBeforeDelete: logDelete
               ">
        </table>
    </div>

    <!-- East Layout (Change Log) -->
    <div data-options="region:'east', split:true" title="Change Log" style="width:250px;padding:10px;">
        <div id="changeLog" style="overflow-y:auto;height:100%"></div>
    </div>
</body>

<script>
// Modified logChange function to handle additions
function logChange(type, row) {
    const timestamp = new Date().toLocaleTimeString();
    const rowData = JSON.stringify(row, null, 2);
    
    const entry = $('<div>')
        .addClass(`${type}-entry`)
        .html(`
            <strong>[${timestamp}] ${type.toUpperCase()}:</strong>
            <pre>${rowData}</pre>
            <hr>
        `);
    
    $('#changeLog').prepend(entry);
}

// New add row function with new row marker
function addRow() {
    $('#dg').datagrid('appendRow', { 
        __isNew__: true  // Flag to identify new rows
    });
    const index = $('#dg').datagrid('getRows').length - 1;
    $('#dg').datagrid('beginEdit', index);
}

// Modified edit handler to detect new rows
function logEdit(index, row) {
    if (row.__isNew__) {
        delete row.__isNew__;  // Remove temporary marker
        logChange('added', row);
    } else {
        logChange('edited', row);
    }
}

// Existing delete handler remains the same
function logDelete(index, row) {
    logChange('removed', row);
    return true;
}

$(document).ready(function() {
    // Initialize DataGrid with save/cancel buttons
    $('#dg').datagrid({
        toolbar: [{
            text: 'Save',
            iconCls: 'icon-save',
            handler: function() {
                $('#dg').datagrid('endEdit');
            }
        }, {
            text: 'Cancel',
            iconCls: 'icon-undo',
            handler: function() {
                $('#dg').datagrid('cancelEdit');
            }
        }]
    });
});
</script>

<style>
/* Added style for new entries */
.removed-entry { color: #ff4444; padding: 5px; }
.edited-entry  { color: #44aaff; padding: 5px; }
.added-entry   { color: #44aa44; padding: 5px; }
#changeLog pre { 
    background: #f5f5f5; 
    padding: 5px;
    margin: 5px 0;
}
</style>
```

## DB Connections
```python
from typing import Optional, Dict, Any
import sqlite3
import cx_Oracle
from flask import Flask, g, current_app
from contextlib import contextmanager
import logging
from dataclasses import dataclass
from functools import wraps

@dataclass
class DBConfig:
    """Configuration for database connections.
    
    Attributes:
        sqlite_path: Path to SQLite database file
        oracle_dsn: Oracle connection string (user/pass@host:port/service)
        min_connections: Minimum connections in Oracle pool
        max_connections: Maximum connections in Oracle pool
        increment: How many connections to add when pool needs to grow
    """
    sqlite_path: str
    oracle_dsn: str
    min_connections: int = 1
    max_connections: int = 5
    increment: int = 1

class DatabaseManager:
    """Manages database connections for both SQLite and Oracle.
    
    This class handles connection pooling, connection lifecycle management,
    and provides convenient access to database connections.
    
    Attributes:
        config: Database configuration settings
        oracle_pool: Connection pool for Oracle database
        _logger: Logger instance for this class
    """
    
    def __init__(self, config: DBConfig) -> None:
        """Initialize the database manager.
        
        Args:
            config: Configuration for database connections
        """
        self.config = config
        self._logger = logging.getLogger(__name__)
        
        # Initialize Oracle connection pool
        try:
            self.oracle_pool = cx_Oracle.SessionPool(
                user=config.oracle_dsn.split('/')[0],
                password=config.oracle_dsn.split('/')[1].split('@')[0],
                dsn=config.oracle_dsn.split('@')[1],
                min=config.min_connections,
                max=config.max_connections,
                increment=config.increment
            )
        except cx_Oracle.Error as e:
            self._logger.error(f"Failed to create Oracle connection pool: {e}")
            raise
            
    def get_sqlite_connection(self) -> sqlite3.Connection:
        """Get a SQLite connection, creating it if necessary.
        
        Returns:
            SQLite database connection
            
        Raises:
            sqlite3.Error: If connection fails
        """
        try:
            if not hasattr(g, 'sqlite_conn'):
                g.sqlite_conn = sqlite3.connect(self.config.sqlite_path)
                g.sqlite_conn.row_factory = sqlite3.Row
            return g.sqlite_conn
        except sqlite3.Error as e:
            self._logger.error(f"Failed to connect to SQLite database: {e}")
            raise
            
    @contextmanager
    def get_oracle_connection(self) -> cx_Oracle.Connection:
        """Get a connection from the Oracle pool.
        
        Yields:
            Oracle database connection from the pool
            
        Raises:
            cx_Oracle.Error: If acquiring connection fails
        """
        try:
            connection = self.oracle_pool.acquire()
            yield connection
        except cx_Oracle.Error as e:
            self._logger.error(f"Failed to acquire Oracle connection: {e}")
            raise
        finally:
            try:
                if 'connection' in locals():
                    self.oracle_pool.release(connection)
            except cx_Oracle.Error as e:
                self._logger.error(f"Failed to release Oracle connection: {e}")

def init_db(app: Flask, config: DBConfig) -> None:
    """Initialize database connections for the Flask application.
    
    Args:
        app: Flask application instance
        config: Database configuration
        
    Raises:
        RuntimeError: If database initialization fails
    """
    try:
        db_manager = DatabaseManager(config)
        app.db_manager = db_manager
        
        @app.teardown_appcontext
        def close_connections(exception: Optional[Exception] = None) -> None:
            """Close database connections when the request ends."""
            if hasattr(g, 'sqlite_conn'):
                g.sqlite_conn.close()
                
    except Exception as e:
        raise RuntimeError(f"Failed to initialize databases: {e}")

def require_db(f):
    """Decorator to ensure database connections are available.
    
    Args:
        f: Function to wrap
        
    Returns:
        Wrapped function with database connections guaranteed
    """
    @wraps(f)
    def decorated_function(*args: Any, **kwargs: Any) -> Any:
        if not hasattr(current_app, 'db_manager'):
            raise RuntimeError("Database connections not initialized")
        return f(*args, **kwargs)
    return decorated_function

# Example usage in a Flask application
app = Flask(__name__)

# Initialize databases
config = DBConfig(
    sqlite_path='app.db',
    oracle_dsn='user/pass@localhost:1521/ORCLPDB1'
)
init_db(app, config)

@app.route('/example')
@require_db
def example_route():
    """Example route demonstrating database access."""
    # Get SQLite connection
    sqlite_conn = current_app.db_manager.get_sqlite_connection()
    
    # Use Oracle connection from pool
    with current_app.db_manager.get_oracle_connection() as oracle_conn:
        # Use connections...
        pass
        
    return "Success"

if __name__ == '__main__':
    app.run(debug=True)
```


