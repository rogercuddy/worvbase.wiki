[COR Idea](#cor-idea)  
[GenScript](#genscript)  


## COR idea
```python
import time
import json
import os
import threading
from abc import ABC, abstractmethod
from typing import Any, Dict, Optional, Tuple


class Handler(ABC):
    """
    Abstract Handler base class for the Chain of Responsibility pattern.

    Attributes:
        next_handler (Optional[Handler]): The next handler in the chain.
    """
    def __init__(self):
        self.next_handler: Optional['Handler'] = None

    def set_next(self, handler: 'Handler') -> 'Handler':
        """
        Set the next handler in the chain.

        Args:
            handler (Handler): The next handler to be added to the chain.

        Returns:
            Handler: The handler that was set as next, allowing chaining.
        """
        self.next_handler = handler
        return handler

    @abstractmethod
    def handle_get(self, key: str) -> Any:
        """
        Handle a get request for a key.

        Args:
            key (str): The key to retrieve.

        Returns:
            Any: The value associated with the key, if found.
        """
        pass

    @abstractmethod
    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        """
        Handle a set request for a key.

        Args:
            key (str): The key to set.
            value (Any): The value to set for the key.
            ttl (Optional[int]): Time-to-live in seconds for the key.
        """
        pass


class MemoryCacheHandler(Handler):
    """
    Handler that manages an in-memory cache with TTL support.

    Attributes:
        cache (Dict[str, Tuple[Any, float]]): In-memory storage for key-value pairs with expiry times.
        default_ttl (int): Default TTL for cached items.
        propagate_set (bool): Whether to propagate set requests to the next handler.
        lock (threading.Lock): A lock to ensure thread safety.
    """
    def __init__(self, default_ttl: int = 300, propagate_set: bool = True):
        super().__init__()
        self.cache: Dict[str, Tuple[Any, float]] = {}
        self.default_ttl = default_ttl
        self.propagate_set = propagate_set
        self.lock = threading.Lock()

    def handle_get(self, key: str) -> Any:
        """
        Retrieve a value from the in-memory cache.

        Args:
            key (str): The key to retrieve.

        Returns:
            Any: The value if found and not expired, otherwise None.
        """
        with self.lock:
            current_time = time.time()
            if key in self.cache:
                value, expiry = self.cache[key]
                if expiry > current_time:
                    print(f"MemoryCache: Found key '{key}' in cache.")
                    return value
                else:
                    print(f"MemoryCache: Key '{key}' expired.")
                    del self.cache[key]
        # If not found or expired, pass to next handler
        if self.next_handler:
            value = self.next_handler.handle_get(key)
            if value is not None:
                with self.lock:
                    self.cache[key] = (value, current_time + self.default_ttl)
            return value
        return None

    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        """
        Set a value in the in-memory cache with an optional TTL.

        Args:
            key (str): The key to set.
            value (Any): The value to set for the key.
            ttl (Optional[int]): Time-to-live in seconds for the key.
        """
        expiry = time.time() + (ttl if ttl is not None else self.default_ttl)
        with self.lock:
            self.cache[key] = (value, expiry)
            print(f"MemoryCache: Set key '{key}' in cache with TTL={ttl if ttl else self.default_ttl}.")
        if self.propagate_set and self.next_handler:
            self.next_handler.handle_set(key, value, ttl)


class RedisHandler(Handler):
    """
    Handler that manages interaction with a Redis store.

    Attributes:
        redis_client (Any): Stubbed Redis client instance.
    """
    def __init__(self):
        super().__init__()
        self.redis_client = self._get_redis_client()

    def _get_redis_client(self):
        # Stubbed Redis client, replace with actual Redis client initialization
        return None

    def handle_get(self, key: str) -> Any:
        """
        Retrieve a value from Redis.

        Args:
            key (str): The key to retrieve.

        Returns:
            Any: The value if found in Redis, otherwise None.
        """
        print(f"RedisHandler: Attempting to retrieve key '{key}' from Redis.")
        try:
            value = self._redis_get(key)
            if value is not None:
                print(f"RedisHandler: Found key '{key}' in Redis.")
                return value
        except Exception as e:
            print(f"RedisHandler: Error retrieving key '{key}' from Redis: {e}")
        # If not found or Redis is down, pass to next handler
        if self.next_handler:
            return self.next_handler.handle_get(key)
        return None

    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        """
        Set a value in Redis with an optional TTL.

        Args:
            key (str): The key to set.
            value (Any): The value to set for the key.
            ttl (Optional[int]): Time-to-live in seconds for the key.
        """
        try:
            self._redis_set(key, value, ttl)
            print(f"RedisHandler: Set key '{key}' in Redis with TTL={ttl}.")
        except Exception as e:
            print(f"RedisHandler: Error setting key '{key}' in Redis: {e}")

    def _redis_get(self, key: str) -> Any:
        # Stub: Replace with actual Redis GET logic
        return None

    def _redis_set(self, key: str, value: Any, ttl: Optional[int] = None):
        # Stub: Replace with actual Redis SET logic
        pass


class DiskConfigHandler(Handler):
    """
    Handler that reads configuration data from a disk file.

    Attributes:
        file_path (str): Path to the configuration file.
        config_data (Dict[str, Any]): Dictionary storing configuration data.
        loaded (bool): Flag indicating whether the configuration has been loaded.
    """
    def __init__(self, file_path: str):
        super().__init__()
        self.file_path = file_path
        self.config_data: Dict[str, Any] = {}
        self.loaded = False

    def handle_get(self, key: str) -> Any:
        """
        Retrieve a value from the disk configuration file.

        Args:
            key (str): The key to retrieve.

        Returns:
            Any: The value if found in the configuration, otherwise None.
        """
        if not self.loaded:
            self.load_config()
        value = self.config_data.get(key)
        if value is not None:
            print(f"DiskConfigHandler: Retrieved key '{key}' from disk.")
            return value
        # Pass to next handler if exists
        if self.next_handler:
            return self.next_handler.handle_get(key)
        return None

    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        """
        DiskConfigHandler does not support setting variables.

        Args:
            key (str): The key to set.
            value (Any): The value to set for the key.
            ttl (Optional[int]): Time-to-live in seconds for the key.
        """
        print(f"DiskConfigHandler: Set operation ignored for key '{key}'. Disk is read-only.")

    def load_config(self):
        """
        Load configuration data from the disk file.
        """
        print(f"DiskConfigHandler: Loading configuration from '{self.file_path}'.")
        if not os.path.exists(self.file_path):
            print(f"DiskConfigHandler: Configuration file '{self.file_path}' does not exist.")
            self.config_data = {}
            self.loaded = True
            return
        try:
            with open(self.file_path, 'r') as f:
                self.config_data = json.load(f)
            self.loaded = True
            print("DiskConfigHandler: Configuration loaded successfully.")
        except Exception as e:
            print(f"DiskConfigHandler: Failed to load configuration - {e}")
            self.config_data = {}
            self.loaded = True


class ConfigurationManager:
    """
    Manages the chain of handlers for configuration retrieval and storage.

    Attributes:
        memory_cache (MemoryCacheHandler): The in-memory cache handler.
        redis_handler (RedisHandler): The Redis handler.
        disk_handler (DiskConfigHandler): The disk configuration handler.
    """
    def __init__(self, config_file_path: str, default_ttl: int = 300, propagate_set_to_redis: bool = True):
        # Initialize handlers
        self.memory_cache = MemoryCacheHandler(default_ttl=default_ttl, propagate_set=propagate_set_to_redis)
        self.redis_handler = RedisHandler()
        self.disk_handler = DiskConfigHandler(config_file_path)

        # Set up the chain: Memory -> Redis -> Disk
        self.memory_cache.set_next(self.redis_handler).set_next(self.disk_handler)

    def get_config(self, key: str) -> Any:
        """
        Retrieve a configuration value.

        Args:
            key (str): The key to retrieve.

        Returns:
            Any: The value if found, otherwise None.
        """
        value = self.memory_cache.handle_get(key)
        if value is not None:
            return value
        print(f"ConfigurationManager: Key '{key}' not found in any handler.")
        return None

    def set_config(self, key: str, value: Any, ttl: Optional[int] = None):
        """
        Set a configuration value.

        Args:
            key (str): The key to set.
            value (Any): The value to set for the key.
            ttl (Optional[int]): Time-to-live in seconds for the key.
        """
        self.memory_cache.handle_set(key, value, ttl)


# Example Usage
def main():
    config_file = 'config.json'  # Path to your configuration file
    config_manager = ConfigurationManager(
        config_file_path=config_file,
        default_ttl=600,
        propagate_set_to_redis=True  # Set to False if you don't want to propagate to Redis
    )

    # Retrieve a configuration value
    db_host = config_manager.get_config('database_host')
    print(f"Database Host: {db_host}")

    # Set a configuration value
    config_manager.set_config('feature_flag', True, ttl=1200)

    # Retrieve the newly set value
    feature_flag = config_manager.get_config('feature_flag')
    print(f"Feature Flag: {feature_flag}")


if __name__ == "__main__":
    main()

```


## Tests
```python

```

## GenScript
```python
from typing import List, Tuple, Optional
import oracledb
from dataclasses import dataclass
import textwrap
import logging
from datetime import datetime
import os

@dataclass
class ConfigEntry:
    """
    Represents a row from the ADHOC_STG.STG_INT_DYNAMICSTG_CONFIG table.
    
    Attributes:
        source_system_key: The source system key identifier
        data_source_id: The data source identifier
        exec_order: The execution order of the command
        command: The actual command to be executed
        command_desc: Description of the command
        command_type: Type of the command
        event_name: Name of the event
        insert_dtm: Insert datetime
        is_active: Active status flag
        is_ignore: Ignore flag
    """
    source_system_key: int
    data_source_id: str
    exec_order: int
    command: str
    command_desc: str
    command_type: str
    event_name: str
    insert_dtm: str
    is_active: str
    is_ignore: str

class SQLScriptGenerator:
    """
    Generates SQL loading scripts for the ADHOC_STG.STG_INT_DYNAMICSTG_CONFIG table.
    
    This class queries the source table and generates a SQL script that can recreate
    the entries for a given source system key and data source ID combination.
    """
    
    def __init__(self, conn_str: str):
        """
        Initialize the generator with database connection string.
        
        Args:
            conn_str: Oracle database connection string
        """
        self.conn_str = conn_str
        self.logger = self._setup_logger()
        
    def _setup_logger(self) -> logging.Logger:
        """
        Set up logging configuration.
        
        Returns:
            Configured logger instance
        """
        # Create logs directory if it doesn't exist
        os.makedirs('logs', exist_ok=True)
        
        # Create logger
        logger = logging.getLogger('SQLScriptGenerator')
        logger.setLevel(logging.DEBUG)
        
        # Create handlers
        timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
        file_handler = logging.FileHandler(f'logs/sql_generator_{timestamp}.log')
        console_handler = logging.StreamHandler()
        
        # Create formatters and add it to handlers
        log_format = '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        file_formatter = logging.Formatter(log_format)
        console_formatter = logging.Formatter('%(levelname)s - %(message)s')
        
        file_handler.setFormatter(file_formatter)
        console_handler.setFormatter(console_formatter)
        
        # Set levels for handlers
        file_handler.setLevel(logging.DEBUG)
        console_handler.setLevel(logging.INFO)
        
        # Add handlers to the logger
        logger.addHandler(file_handler)
        logger.addHandler(console_handler)
        
        return logger
        
    def fetch_config_entries(self, ssk: int, data_source_id: str) -> List[ConfigEntry]:
        """
        Fetch configuration entries from the database.
        
        Args:
            ssk: Source system key
            data_source_id: Data source identifier
            
        Returns:
            List of ConfigEntry objects ordered by exec_order
            
        Raises:
            oracledb.Error: If database operation fails
            ValueError: If no entries found for the given combination
        """
        self.logger.info(f"Fetching config entries for SSK={ssk} and Data_source_id={data_source_id}")
        
        query = """
        SELECT source_system_key, data_source_id, exec_order, 
               command, command_desc, command_type, event_name,
               insert_dtm, is_active, is_ignore
        FROM ADHOC_STG.STG_INT_DYNAMICSTG_CONFIG
        WHERE source_system_key = :ssk
        AND data_source_id = :data_source_id
        ORDER BY exec_order
        """
        
        try:
            with oracledb.connect(self.conn_str) as connection:
                self.logger.debug("Database connection established")
                with connection.cursor() as cursor:
                    cursor.execute(query, ssk=ssk, data_source_id=data_source_id)
                    rows = cursor.fetchall()
                    
                    if not rows:
                        self.logger.error(f"No entries found for SSK={ssk} and Data_source_id={data_source_id}")
                        raise ValueError(f"No entries found for SSK={ssk} and Data_source_id={data_source_id}")
                    
                    self.logger.info(f"Found {len(rows)} entries")
                    self.logger.debug(f"First row exec_order: {rows[0][2]}, Last row exec_order: {rows[-1][2]}")
                    return [ConfigEntry(*row) for row in rows]
                    
        except oracledb.Error as e:
            self.logger.error(f"Database error occurred: {str(e)}")
            raise

    def generate_script(self, ssk: int, data_source_id: str) -> str:
        """
        Generate SQL script for loading configuration entries.
        
        Args:
            ssk: Source system key
            data_source_id: Data source identifier
            
        Returns:
            Generated SQL script as string
            
        Raises:
            ValueError: If no entries found for the given combination
        """
        self.logger.info(f"Starting script generation for SSK={ssk} and Data_source_id={data_source_id}")
        entries = self.fetch_config_entries(ssk, data_source_id)
        
        # Start building the script
        script_parts = []
        
        # Variable declarations
        self.logger.debug("Generating variable declarations")
        script_parts.append(textwrap.dedent(f"""
        SET DEFINE OFF;
        
        DECLARE
            v_SSK NUMBER(38);
            v_DATA_SOURCE_ID VARCHAR2(64);
        BEGIN
            v_SSK := {ssk};
            v_DATA_SOURCE_ID := '{data_source_id}';
        """))
        
        # Delete existing entries
        self.logger.debug("Adding delete statement")
        script_parts.append(textwrap.dedent("""
            DELETE FROM ADHOC_STG.STG_INT_DYNAMICSTG_CONFIG 
            WHERE SOURCE_SYSTEM_KEY = v_SSK 
            AND DATA_SOURCE_ID = v_DATA_SOURCE_ID;
        """))
        
        # Generate insert statements
        self.logger.debug(f"Generating {len(entries)} insert statements")
        for entry in entries:
            self.logger.debug(f"Processing entry with exec_order={entry.exec_order}")
            insert_stmt = f"""
            INSERT INTO ADHOC_STG.STG_INT_DYNAMICSTG_CONFIG 
            (SOURCE_SYSTEM_KEY,DATA_SOURCE_ID,EXEC_ORDER,COMMAND,COMMAND_DESC,
            COMMAND_TYPE,EVENT_NAME,INSERT_DTM,IS_ACTIVE,IS_IGNORE)
            SELECT v_SSK, v_DATA_SOURCE_ID, {entry.exec_order},
            '{entry.command}', '{entry.command_desc}', '{entry.command_type}',
            '{entry.event_name}', SYSDATE, '{entry.is_active}', '{entry.is_ignore}'
            FROM DUAL;
            """
            script_parts.append(textwrap.dedent(insert_stmt))
        
        # End the script
        self.logger.debug("Adding commit and end statements")
        script_parts.append(textwrap.dedent("""
        COMMIT;
        END;
        /
        """))
        
        self.logger.info("Script generation completed successfully")
        return "\n".join(script_parts)

def main(conn_str: str, ssk: int, data_source_id: str) -> None:
    """
    Main function to generate and save SQL script.
    
    Args:
        conn_str: Oracle database connection string
        ssk: Source system key
        data_source_id: Data source identifier
    """
    generator = SQLScriptGenerator(conn_str)
    try:
        script = generator.generate_script(ssk, data_source_id)
        output_file = f"load_config_{ssk}_{data_source_id}.sql"
        with open(output_file, 'w') as f:
            f.write(script)
        generator.logger.info(f"Script generated successfully: {output_file}")
    except (oracledb.Error, ValueError) as e:
        generator.logger.error(f"Error generating script: {str(e)}")

if __name__ == "__main__":
    # Example usage
    CONN_STR = "your_connection_string_here"
    SSK = 38  # Example SSK
    DATA_SOURCE_ID = "IBM_CCE_MONTHLY"  # Example data source ID
    main(CONN_STR, SSK, DATA_SOURCE_ID)

```

## Escape SQL
```python
from typing import Optional

def escape_sql_string(value: Optional[str]) -> str:
    """
    Escapes single quotes in a string for use in SQL statements.
    
    Handles None values and ensures proper escaping of single quotes
    for SQL string literals. The function doubles any single quotes
    in the input string as per SQL standard.
    
    Args:
        value: Input string to escape, can be None
        
    Returns:
        Escaped string safe for SQL statements. Returns empty string if input is None.
        
    Examples:
        >>> escape_sql_string("O'Brien")
        "O''Brien"
        >>> escape_sql_string("No quotes")
        "No quotes"
        >>> escape_sql_string("Multiple 'single' quotes")
        "Multiple ''single'' quotes"
        >>> escape_sql_string(None)
        ""
        >>> escape_sql_string("'Quote at start")
        "''Quote at start"
        >>> escape_sql_string("Quote at end'")
        "Quote at end''"
    """
    if value is None:
        return ""
    
    # Replace each single quote with two single quotes
    return value.replace("'", "''")


if __name__ == "__main__":
    # Example usage and testing
    test_strings = [
        "O'Brien",
        "No quotes here",
        "Multiple 'single' quotes",
        "'Quote at start",
        "Quote at end'",
        None,
        "It's a 'complex' string with 'multiple' quotes",
        "'",
        "''",
        "''"
    ]
    
    for test_str in test_strings:
        escaped = escape_sql_string(test_str)
        print(f"Original: {test_str!r}")
        print(f"Escaped:  {escaped!r}")
        print("-" * 50)

```

## StringWrap Tests
```python
import pytest
from typing import Optional
from sql_escape import escape_sql_string

class TestSQLStringEscape:
    """
    Test suite for SQL string escaping utility.
    
    Tests various scenarios for escaping SQL strings, including edge cases,
    different quote positions, and special cases.
    """
    
    @pytest.mark.parametrize("input_str, expected", [
        ("O'Brien", "O''Brien"),
        ("No quotes", "No quotes"),
        ("Multiple 'single' quotes", "Multiple ''single'' quotes"),
        ("'Quote at start", "''Quote at start"),
        ("Quote at end'", "Quote at end''"),
        ("It's a 'complex' string", "It''s a ''complex'' string"),
        ("", ""),
        ("'", "''"),
        ("''", "''''"),
        ("'''", "''''''"),
    ])
    def test_quote_escaping(self, input_str: str, expected: str) -> None:
        """
        Test escaping of single quotes in various positions.
        
        Args:
            input_str: Input string to test
            expected: Expected escaped output
        """
        assert escape_sql_string(input_str) == expected
        
    def test_none_input(self) -> None:
        """Test handling of None input value."""
        assert escape_sql_string(None) == ""
        
    def test_special_characters(self) -> None:
        """Test preservation of special characters."""
        input_str = "Test\nNew'Line\tTab"
        expected = "Test\nNew''Line\tTab"
        assert escape_sql_string(input_str) == expected
        
    def test_unicode_strings(self) -> None:
        """Test handling of Unicode strings with quotes."""
        input_str = "Unicode'测试'string"
        expected = "Unicode''测试''string"
        assert escape_sql_string(input_str) == expected
        
    def test_multiple_consecutive_quotes(self) -> None:
        """Test handling of multiple consecutive quotes."""
        assert escape_sql_string("a''''b") == "a''''''''b"
        
    @pytest.mark.parametrize("input_str", [
        "Normal string",
        "'Quoted string'",
        "String with 'quotes'",
        "Multiple 'single' 'quotes' here",
        "'Start' and 'end'"
    ])
    def test_idempotency(self, input_str: str) -> None:
        """
        Test that escaping an already escaped string doesn't corrupt it.
        
        Args:
            input_str: Input string to test
        """
        once_escaped = escape_sql_string(input_str)
        twice_escaped = escape_sql_string(once_escaped)
        # Escaping twice should produce different results
        assert twice_escaped != once_escaped
        
    def test_whitespace_preservation(self) -> None:
        """Test preservation of various whitespace characters."""
        input_str = "  Spaces  'and'\ttabs\nand\rnewlines  "
        expected = "  Spaces  ''and''\ttabs\nand\rnewlines  "
        assert escape_sql_string(input_str) == expected
        
    @pytest.mark.parametrize("input_str", [
        "'",
        "'''",
        "'''''",
        "'test'",
        "test'test'test",
    ])
    def test_quote_count(self, input_str: str) -> None:
        """
        Test that the number of quotes in output is exactly double the input.
        
        Args:
            input_str: Input string to test
        """
        result = escape_sql_string(input_str)
        input_quote_count = input_str.count("'")
        result_quote_count = result.count("'")
        assert result_quote_count == input_quote_count * 2
        
    def test_empty_string(self) -> None:
        """Test handling of empty string."""
        assert escape_sql_string("") == ""

    @pytest.fixture
    def complex_sql_string(self) -> str:
        """
        Fixture providing a complex SQL string with various quote scenarios.
        
        Returns:
            Complex test string
        """
        return """
        SELECT 'O''Brien''s', 'McDonald''s'
        FROM dual
        WHERE name = 'John's Place'
        AND description = 'It''s complicated'
        """

    def test_complex_sql_string(self, complex_sql_string: str) -> None:
        """
        Test escaping of a complex SQL string with multiple quote scenarios.
        
        Args:
            complex_sql_string: Complex SQL string fixture
        """
        escaped = escape_sql_string(complex_sql_string)
        # Verify all single quotes are properly doubled
        assert escaped.count("'") == complex_sql_string.count("'") * 2
        # Verify no single quotes remain
        assert "'" not in escaped.replace("''", "")

if __name__ == "__main__":
    pytest.main([__file__])

```

