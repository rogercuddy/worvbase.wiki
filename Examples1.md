[Comp Dcomp File](#compdcompfile)  
[CompDcomp](#compdcomp-)  
[Wrap Long Strings](#wraplongstrings)  
[Redis Test Example](#redis-test-examples)  
[Another Example](#another-example)  
[Long Strings Inclusion](#long-strings-inclusion)  
[Another Example Test](#another-example-test)  
[App Example](#app-example)  
[Example Function Docstring](#transform-bytes-to-strings)  
[Transform Unit Tests](#transform-unit-tests)  
[Example Str or Path](#strorpath-example)  
[Example dictionary of functions](#example-dictionary-of-functions)  
[Create Dated Workdir](#create-dated-workdir)  



## CompDcompFile
```python
#!/usr/bin/env python3
import sys
import gzip
import base64
import os

def compress_string(s: str) -> str:
    compressed = gzip.compress(s.encode('utf-8'))
    return base64.b64encode(compressed).decode('utf-8')

def decompress_string(compressed_str: str) -> str:
    decompressed = gzip.decompress(base64.b64decode(compressed_str))
    return decompressed.decode('utf-8')

def read_file(filepath: str) -> str:
    if not os.path.exists(filepath):
        raise FileNotFoundError(f"File not found: {filepath}")
    with open(filepath, 'r') as f:
        return f.read()

def print_usage():
    print("Usage: compress.py [comp|decomp] (-s string_to_process | -f input_file)")
    print("Examples:")
    print("  compress.py comp -s 'hello world'")
    print("  compress.py comp -f input.txt")
    print("  compress.py decomp -s H4sIAAAAAAAAA/NIzcnJVyjPL8pJUQQALYVF9wwAAAA=")
    sys.exit(1)

if __name__ == "__main__":
    if len(sys.argv) != 4:
        print_usage()
    
    command = sys.argv[1].lower()
    input_type = sys.argv[2]
    input_value = sys.argv[3]
    
    try:
        # Get input string
        if input_type == '-s':
            input_string = input_value
        elif input_type == '-f':
            input_string = read_file(input_value)
        else:
            print_usage()
            
        # Process the string
        if command == 'comp':
            result = compress_string(input_string)
            print(result)
        elif command == 'decomp':
            result = decompress_string(input_string)
            print(result)
        else:
            print_usage()
    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(1)

```

## CompDcomp 
```python
#!/usr/bin/env python3
import sys
import gzip
import base64

def compress_string(s: str) -> str:
    compressed = gzip.compress(s.encode('utf-8'))
    return base64.b64encode(compressed).decode('utf-8')

def decompress_string(compressed_str: str) -> str:
    decompressed = gzip.decompress(base64.b64decode(compressed_str))
    return decompressed.decode('utf-8')

def print_usage():
    print("Usage: compress.py [comp|decomp] string_to_process")
    print("Example: compress.py comp 'hello world'")
    sys.exit(1)

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print_usage()
    
    command = sys.argv[1].lower()
    input_string = sys.argv[2]
    
    try:
        if command == 'comp':
            result = compress_string(input_string)
            print(result)
        elif command == 'decomp':
            result = decompress_string(input_string)
            print(result)
        else:
            print_usage()
    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(1)
        
```
```python
def extract_text_between_underscores(s, pos1=-2, pos2=-1):
    # Find the positions of all underscores in the string
    underscores = [pos for pos, char in enumerate(s) if char == '_']
    
    # Ensure there are enough underscores
    if len(underscores) <= max(abs(pos1), abs(pos2)):
        return None
    
    # Get the positions of the specified underscores
    underscore1 = underscores[pos1]
    underscore2 = underscores[pos2]
    
    # Extract the text between the specified underscores
    text_between = s[underscore1 + 1:underscore2]
    
    return text_between

# Example usage
string = "example_next_to_last_middle_last_example"
result = extract_text_between_underscores(string, -3, -2)
print(result)  # Output: "last_middle"


def extract_text_between_underscores(s, pos1=-2, pos2=-1):
    """
    Extract the text between the specified instances of underscores in a string.

    Args:
        s (str): The input string containing underscores.
        pos1 (int, optional): The position of the first underscore. Defaults to -2 (next-to-last).
        pos2 (int, optional): The position of the second underscore. Defaults to -1 (last).

    Returns:
        str: The text between the specified underscores, or None if there are not enough underscores.

    Example:
        >>> string = "example_next_to_last_middle_last_example"
        >>> extract_text_between_underscores(string, -3, -2)
        'last_middle'
    """
    # Find the positions of all underscores in the string
    underscores = [pos for pos, char in enumerate(s) if char == '_']
    
    # Ensure there are enough underscores
    if len(underscores) <= max(abs(pos1), abs(pos2)):
        return None
    
    # Get the positions of the specified underscores
    underscore1 = underscores[pos1]
    underscore2 = underscores[pos2]
    
    # Extract the text between the specified underscores
    text_between = s[underscore1 + 1:underscore2]
    
    return text_between

# Example usage
string = "example_next_to_last_middle_last_example"
result = extract_text_between_underscores(string, -3, -2)
print(result)  # Output: "last_middle"

```

## WrapLongStrings
```python
def wrap_string_for_source(s: str, max_length: int = 80) -> str:
    """Wraps a string to be pasted into Python source code, preserving formatting.
    Uses parentheses for clean line continuation."""
    if not s:
        return '""'
    
    # Split string into lines, preserving original line breaks
    lines = s.split('\n')
    wrapped_parts = []
    
    # Handle each line
    for i, line in enumerate(lines):
        if not line and i < len(lines) - 1:
            # Empty line (not the last line)
            wrapped_parts.append('""')
            continue
            
        current_length = 0
        current_part = []
        
        while line:
            # Calculate space left on current line
            # Account for quotes only since we're using parentheses
            space_left = max_length - current_length - 2  # -2 for quotes
            
            if current_length == 0:
                space_left = max_length - 1  # -1 for opening quote only
            
            if space_left <= 0:
                # Start new line
                wrapped_parts.append('"' + ''.join(current_part) + '"')
                current_length = 0
                current_part = []
                continue
            
            # Take next chunk
            chunk = line[:space_left]
            line = line[space_left:]
            
            # Escape quotes
            chunk = chunk.replace('"', '\\"')
            current_part.append(chunk)
            current_length += len(chunk)
        
        # Add final part of line
        if current_part:
            wrapped_parts.append('"' + ''.join(current_part) + '"')
    
    # Join all parts with newlines, wrapped in parentheses
    return '(\n    ' + '\n    '.join(wrapped_parts) + '\n)'

# Example usage
if __name__ == "__main__":
    test_string = '''This is a very long string that needs to be wrapped. It has some extra text to demonstrate
the wrapping behavior. Notice how it handles multiple lines and preserves formatting.
    This line has leading whitespace that should be preserved.
And here's a line with "quoted text" that needs to be escaped properly.'''
    
    print("# Example output:")
    print("my_string = ", end='')
    print(wrap_string_for_source(test_string))
    
    print("\n# When used in code, it would look like:")
    print("my_string = (")
    print('    "This is a very long string that needs to be wrapped. It has some extra text to"')
    print('    "demonstrate the wrapping behavior. Notice how it handles multiple lines and"')
    print('    "preserves formatting."')
    print('    "    This line has leading whitespace that should be preserved."')
    print('    "And here\'s a line with \\"quoted text\\" that needs to be escaped properly."')
    print(")")

```

## Redis Test Examples
```python
import redis
from typing import Dict, Any


class RedisInterface:
    """Interface for interacting with a Redis database."""

    def __init__(self, host: str = "localhost", port: int = 6379, db: int = 0):
        """
        Initializes the Redis interface.

        Args:
            host (str): Redis server host.
            port (int): Redis server port.
            db (int): Redis database index.
        """
        self.host = host
        self.port = port
        self.db = db
        self.connection = None

    def connect(self) -> None:
        """Connects to the Redis server."""
        self.connection = redis.StrictRedis(host=self.host, port=self.port, db=self.db)

    def push_hash(self, name: str, data: Dict[str, Any]) -> None:
        """
        Pushes a hash to Redis.

        Args:
            name (str): Name of the hash.
            data (Dict[str, Any]): Key-value pairs to store in the hash.
        """
        if not self.connection:
            raise ValueError("Redis connection is not established.")
        self.connection.hmset(name, data)

    def pull_hash(self, name: str) -> Dict[str, str]:
        """
        Pulls a hash from Redis.

        Args:
            name (str): Name of the hash.

        Returns:
            Dict[str, str]: Key-value pairs from the hash.
        """
        if not self.connection:
            raise ValueError("Redis connection is not established.")
        return self.connection.hgetall(name)

```

```python
import pytest
import fakeredis
from redis.exceptions import ConnectionError
from redis_interface import RedisInterface  # Assuming the above implementation is in redis_interface.py


@pytest.fixture
def fake_redis():
    """Fixture for a fake Redis instance."""
    return fakeredis.FakeStrictRedis()


@pytest.fixture
def redis_interface(fake_redis):
    """Fixture for a Redis interface using the fake Redis instance."""
    interface = RedisInterface()
    interface.connection = fake_redis
    return interface


class TestRedisInterface:
    """Test cases for the RedisInterface class."""

    def test_push_and_pull_hash(self, redis_interface):
        """
        Test pushing and pulling a hash from Redis.
        """
        test_hash = {"key1": "value1", "key2": "value2"}
        redis_interface.push_hash("test_hash", test_hash)
        result = redis_interface.pull_hash("test_hash")
        assert result == {b"key1": b"value1", b"key2": b"value2"}

    def test_pull_nonexistent_hash(self, redis_interface):
        """
        Test pulling a nonexistent hash returns an empty dictionary.
        """
        result = redis_interface.pull_hash("nonexistent_hash")
        assert result == {}

    def test_push_hash_no_connection(self):
        """
        Test pushing a hash without a connection raises an error.
        """
        interface = RedisInterface()
        with pytest.raises(ValueError, match="Redis connection is not established."):
            interface.push_hash("test_hash", {"key1": "value1"})

    def test_pull_hash_no_connection(self):
        """
        Test pulling a hash without a connection raises an error.
        """
        interface = RedisInterface()
        with pytest.raises(ValueError, match="Redis connection is not established."):
            interface.pull_hash("test_hash")

    def test_fake_redis_does_not_persist(self, redis_interface):
        """
        Test that the fake Redis database does not persist across test cases.
        """
        redis_interface.push_hash("temp_hash", {"key": "value"})
        assert redis_interface.pull_hash("temp_hash") == {b"key": b"value"}
        # Simulate a new connection with a fresh fake Redis instance
        fresh_fake_redis = fakeredis.FakeStrictRedis()
        redis_interface.connection = fresh_fake_redis
        assert redis_interface.pull_hash("temp_hash") == {}

```

## Another Example
```python
# redis_handler.py
from typing import Dict, Optional
import redis

class RedisHandler:
    def __init__(self, host: str = 'localhost', port: int = 6379, db: int = 0):
        self.redis_client = redis.Redis(host=host, port=port, db=db, decode_responses=True)
    
    def get_user_data(self, user_id: str) -> Optional[Dict]:
        """Retrieve user data stored as a hash in Redis."""
        user_data = self.redis_client.hgetall(f"user:{user_id}")
        return user_data if user_data else None
    
    def save_user_data(self, user_id: str, user_data: Dict) -> bool:
        """Save user data as a hash in Redis."""
        try:
            self.redis_client.hmset(f"user:{user_id}", user_data)
            return True
        except redis.RedisError:
            return False
    
    def update_user_field(self, user_id: str, field: str, value: str) -> bool:
        """Update a single field in user's hash."""
        try:
            self.redis_client.hset(f"user:{user_id}", field, value)
            return True
        except redis.RedisError:
            return False
    
    def increment_login_count(self, user_id: str) -> Optional[int]:
        """Increment the login count for a user."""
        try:
            return self.redis_client.hincrby(f"user:{user_id}", "login_count", 1)
        except redis.RedisError:
            return None

# test_redis_handler.py
import pytest
from unittest.mock import Mock, patch
from redis_handler import RedisHandler
from redis.exceptions import RedisError

@pytest.fixture
def mock_redis():
    with patch('redis.Redis') as mock_redis:
        yield mock_redis

@pytest.fixture
def redis_handler(mock_redis):
    handler = RedisHandler()
    handler.redis_client = mock_redis.return_value
    return handler

def test_get_user_data_success(redis_handler):
    # Arrange
    expected_data = {"name": "John Doe", "email": "john@example.com", "login_count": "5"}
    redis_handler.redis_client.hgetall.return_value = expected_data
    
    # Act
    result = redis_handler.get_user_data("user123")
    
    # Assert
    assert result == expected_data
    redis_handler.redis_client.hgetall.assert_called_once_with("user:user123")

def test_get_user_data_not_found(redis_handler):
    # Arrange
    redis_handler.redis_client.hgetall.return_value = {}
    
    # Act
    result = redis_handler.get_user_data("nonexistent")
    
    # Assert
    assert result is None
    redis_handler.redis_client.hgetall.assert_called_once_with("user:nonexistent")

def test_save_user_data_success(redis_handler):
    # Arrange
    user_data = {"name": "Jane Doe", "email": "jane@example.com"}
    redis_handler.redis_client.hmset.return_value = True
    
    # Act
    result = redis_handler.save_user_data("user456", user_data)
    
    # Assert
    assert result is True
    redis_handler.redis_client.hmset.assert_called_once_with("user:user456", user_data)

def test_save_user_data_failure(redis_handler):
    # Arrange
    user_data = {"name": "Jane Doe", "email": "jane@example.com"}
    redis_handler.redis_client.hmset.side_effect = RedisError()
    
    # Act
    result = redis_handler.save_user_data("user456", user_data)
    
    # Assert
    assert result is False
    redis_handler.redis_client.hmset.assert_called_once_with("user:user456", user_data)

def test_update_user_field_success(redis_handler):
    # Arrange
    redis_handler.redis_client.hset.return_value = 1
    
    # Act
    result = redis_handler.update_user_field("user789", "email", "newemail@example.com")
    
    # Assert
    assert result is True
    redis_handler.redis_client.hset.assert_called_once_with(
        "user:user789", "email", "newemail@example.com"
    )

def test_increment_login_count_success(redis_handler):
    # Arrange
    redis_handler.redis_client.hincrby.return_value = 6
    
    # Act
    result = redis_handler.increment_login_count("user123")
    
    # Assert
    assert result == 6
    redis_handler.redis_client.hincrby.assert_called_once_with(
        "user:user123", "login_count", 1
    )

def test_increment_login_count_failure(redis_handler):
    # Arrange
    redis_handler.redis_client.hincrby.side_effect = RedisError()
    
    # Act
    result = redis_handler.increment_login_count("user123")
    
    # Assert
    assert result is None
    redis_handler.redis_client.hincrby.assert_called_once_with(
        "user:user123", "login_count", 1
    )

# Example of how to run the tests:
"""
# Install required packages:
pip install pytest redis pytest-mock

# Run the tests:
pytest test_redis_handler.py -v
"""
```
## Long Strings Inclusion
```python
def wrap_string_for_source(s: str, max_length: int = 80) -> str:
    """Wraps a string to be pasted into Python source code, preserving formatting.
    Uses parentheses for clean line continuation."""
    if not s:
        return '""'
    
    # Split string into lines, preserving original line breaks
    lines = s.split('\n')
    wrapped_parts = []
    
    # Handle each line
    for i, line in enumerate(lines):
        if not line and i < len(lines) - 1:
            # Empty line (not the last line)
            wrapped_parts.append('""')
            continue
            
        current_length = 0
        current_part = []
        
        while line:
            # Calculate space left on current line
            # Account for quotes only since we're using parentheses
            space_left = max_length - current_length - 2  # -2 for quotes
            
            if current_length == 0:
                space_left = max_length - 1  # -1 for opening quote only
            
            if space_left <= 0:
                # Start new line
                wrapped_parts.append('"' + ''.join(current_part) + '"')
                current_length = 0
                current_part = []
                continue
            
            # Take next chunk
            chunk = line[:space_left]
            line = line[space_left:]
            
            # Escape quotes
            chunk = chunk.replace('"', '\\"')
            current_part.append(chunk)
            current_length += len(chunk)
        
        # Add final part of line
        if current_part:
            wrapped_parts.append('"' + ''.join(current_part) + '"')
    
    # Join all parts with newlines, wrapped in parentheses
    return '(\n    ' + '\n    '.join(wrapped_parts) + '\n)'

# Example usage
if __name__ == "__main__":
    test_string = '''This is a very long string that needs to be wrapped. It has some extra text to demonstrate
the wrapping behavior. Notice how it handles multiple lines and preserves formatting.
    This line has leading whitespace that should be preserved.
And here's a line with "quoted text" that needs to be escaped properly.'''
    
    print("# Example output:")
    print("my_string = ", end='')
    print(wrap_string_for_source(test_string))
    
    print("\n# When used in code, it would look like:")
    print("my_string = (")
    print('    "This is a very long string that needs to be wrapped. It has some extra text to"')
    print('    "demonstrate the wrapping behavior. Notice how it handles multiple lines and"')
    print('    "preserves formatting."')
    print('    "    This line has leading whitespace that should be preserved."')
    print('    "And here\'s a line with \\"quoted text\\" that needs to be escaped properly."')
    print(")")

```
## Another Example Test
```python
import pytest
import fakeredis
from lib.redis_interface import RedisInterface
from lib.bootstrap_config import BootstrapConfig
from lib.varini_utils import VariniData


# Fixture to provide a fake Redis client
@pytest.fixture
def fake_redis():
    return fakeredis.FakeStrictRedis()


# Fixture to provide a RedisInterface instance with a fake Redis client
@pytest.fixture
def redis_interface(fake_redis):
    # Mock the BootstrapConfig to return a fake host
    config = BootstrapConfig()
    config.this_host_name = 'test_host'
    config.this_host = {'redis_server': 'test_host', 'aliases': ['test_host']}
    config.this_host_lane = 'dev'
    config.get_cluster_hosts = lambda cluster, filter_node: ['test_host']
    config.get_simple_cred = lambda cred_name: 'test_password'

    # Mock the RedisInterface to use the fake Redis client
    redis_interface = RedisInterface()
    redis_interface.redis = fake_redis
    redis_interface.redis_host = 'test_host'
    redis_interface.hash_name = 'dev-config'
    return redis_interface


# Test class for RedisInterface
class TestRedisInterface:

    def test_update_var_dict(self, redis_interface):
        var_dict = {'key1': 'value1', 'key2': 'value2'}
        redis_interface.update_var_dict(var_dict)
        assert redis_interface.redis.hgetall('dev-config') == var_dict

    def test_load_var_dict_from_file(self, redis_interface, mocker):
        # Mock the VariniData to return a fake dictionary
        mocker.patch('lib.varini_utils.VariniData.get_lane_dict', return_value={'key1': 'value1', 'key2': 'value2'})
        redis_interface.load_var_dict_from_file()
        assert redis_interface.redis.hgetall('dev-config') == {'key1': 'value1', 'key2': 'value2'}

    def test_get_var_dict(self, redis_interface):
        var_dict = {'key1': 'value1', 'key2': 'value2'}
        redis_interface.redis.hset('dev-config', mapping=var_dict)
        assert redis_interface.get_var_dict() == var_dict

    def test_set_config_var(self, redis_interface):
        redis_interface.set_config_var('key1', 'value1')
        assert redis_interface.redis.hget('dev-config', 'key1') == b'value1'

    def test_get_config_var(self, redis_interface):
        redis_interface.redis.hset('dev-config', 'key1', 'value1')
        assert redis_interface.get_config_var('key1') == b'value1'

    def test_set_var(self, redis_interface):
        redis_interface.set_var('key1', 'value1')
        assert redis_interface.redis.get('key1') == b'value1'

    def test_get_var(self, redis_interface):
        redis_interface.redis.set('key1', 'value1')
        assert redis_interface.get_var('key1') == b'value1'

    def test_log_debug_info(self, redis_interface, caplog):
        redis_interface.log_debug_info()
        assert 'Redis Interface on test_host' in caplog.text
        assert 'Running for lane: dev' in caplog.text
        assert 'Redis host: test_host' in caplog.text
        assert 'Ping was successful' in caplog.text
        assert 'Other Hosts in cluster: []' in caplog.text


# Parameterized test for different lanes
@pytest.mark.parametrize("lane, hash_name", [
    ("dev", "dev-config"),
    ("ga", "ga-config"),
    ("uat", "uat-config"),
    ("prod", "prod-config")
])
def test_lane_hash_name(lane, hash_name, fake_redis):
    # Mock the BootstrapConfig to return the specified lane
    config = BootstrapConfig()
    config.this_host_lane = lane

    # Mock the RedisInterface to use the fake Redis client
    redis_interface = RedisInterface()
    redis_interface.redis = fake_redis
    redis_interface.lane = lane
    redis_interface.hash_name = hash_name

    assert redis_interface.hash_name == hash_name


# Test class for RedisInterface with different lanes
class TestRedisInterfaceWithLanes:

    @pytest.mark.parametrize("lane", ["dev", "ga", "uat", "prod"])
    def test_update_var_dict_with_lanes(self, lane, fake_redis):
        # Mock the BootstrapConfig to return the specified lane
        config = BootstrapConfig()
        config.this_host_lane = lane

        # Mock the RedisInterface to use the fake Redis client
        redis_interface = RedisInterface()
        redis_interface.redis = fake_redis
        redis_interface.lane = lane
        redis_interface.hash_name = f"{lane}-config"

        var_dict = {'key1': 'value1', 'key2': 'value2'}
        redis_interface.update_var_dict(var_dict)
        assert redis_interface.redis.hgetall(f"{lane}-config") == var_dict

    @pytest.mark.parametrize("lane", ["dev", "ga", "uat", "prod"])
    def test_load_var_dict_from_file_with_lanes(self, lane, fake_redis, mocker):
        # Mock the BootstrapConfig to return the specified lane
        config = BootstrapConfig()
        config.this_host_lane = lane

        # Mock the RedisInterface to use the fake Redis client
        redis_interface = RedisInterface()
        redis_interface.redis = fake_redis
        redis_interface.lane = lane
        redis_interface.hash_name = f"{lane}-config"

        # Mock the VariniData to return a fake dictionary
        mocker.patch('lib.varini_utils.VariniData.get_lane_dict', return_value={'key1': 'value1', 'key2': 'value2'})
        redis_interface.load_var_dict_from_file()
        assert redis_interface.redis.hgetall(f"{lane}-config") == {'key1': 'value1', 'key2': 'value2'}

```

## App Example
```html
# templates/index.html
<!DOCTYPE html>
<html>
<head>
    <title>Redis Manager</title>
    <link rel="stylesheet" type="text/css" href="https://www.jeasyui.com/easyui/themes/default/easyui.css">
    <link rel="stylesheet" type="text/css" href="https://www.jeasyui.com/easyui/themes/icon.css">
    <script type="text/javascript" src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script type="text/javascript" src="https://www.jeasyui.com/easyui/jquery.easyui.min.js"></script>
    
    <style>
        html, body {
            margin: 0;
            padding: 0;
            height: 100%;
            width: 100%;
        }
        .status-container {
            display: flex;
            align-items: center;
            justify-content: flex-end;
            padding: 10px;
            background-color: #f5f5f5;
            border-bottom: 1px solid #ddd;
        }
        .status-group {
            display: flex;
            align-items: center;
            margin-left: 20px;
            padding: 5px 10px;
            border-radius: 4px;
            background-color: white;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        .status-group span {
            font-weight: bold;
            margin-right: 8px;
            color: #666;
        }
        .status-dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            display: inline-block;
        }
        .status-dot.online {
            background-color: #4CAF50;
            box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.2);
        }
        .status-dot.offline {
            background-color: #f44336;
            box-shadow: 0 0 0 2px rgba(244, 67, 54, 0.2);
        }
        .status-dot.warning {
            background-color: #ff9800;
            box-shadow: 0 0 0 2px rgba(255, 152, 0, 0.2);
        }
    </style>
</head>
<body class="easyui-layout">
    <!-- North region (10% height) -->
    <div data-options="region:'north',split:true" style="height:10%;">
        <div style="display: flex; justify-content: space-between; align-items: center; height: 100%; padding: 0 10px; background-color: #f5f5f5; border-bottom: 1px solid #ddd;">
            <!-- Server/User Info -->
            <div class="server-info" style="display: flex; align-items: center;">
                <div id="serverName" style="font-size: 16px; font-weight: bold; margin-right: 10px;"></div>
                <div id="userName" style="font-size: 14px; color: #666;"></div>
            </div>
            
            <!-- Status Indicators -->
            <div class="status-container">
                <div class="status-group">
                    <span>DEV</span>
                    <div id="dev-status">
                        <div class="status-dot offline"></div>
                    </div>
                </div>
                <div class="status-group">
                    <span>QA</span>
                    <div id="qa-status">
                        <div class="status-dot offline"></div>
                    </div>
                </div>
                <div class="status-group">
                    <span>UAT</span>
                    <div id="uat-status">
                        <div class="status-dot offline"></div>
                    </div>
                </div>
                <div class="status-group">
                    <span>PROD</span>
                    <div id="prod-status">
                        <div class="status-dot offline"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <!-- West region (20% width) -->
    <div data-options="region:'west',title:'Controls',split:true" style="width:20%;">
        <div style="padding: 10px;">
            <div style="margin-bottom: 20px;">
                <h3>Redis Instance</h3>
                <select id="redisInstance" class="easyui-combobox" 
                        style="width:100%"
                        data-options="
                            panelHeight:'auto',
                            editable:false,
                            value:'dev',
                            onChange: function(newValue) {
                                loadRedisData();
                            }">
                    <option value="dev">DEV</option>
                    <option value="qa">QA</option>
                    <option value="uat">UAT</option>
                    <option value="prod">PROD</option>
                </select>
            </div>
            
            <div style="margin-bottom: 20px;">
                <h3>Pattern Filter</h3>
                <input id="keyPattern" class="easyui-textbox" 
                       style="width:100%"
                       data-options="
                           prompt:'Key pattern...',
                           onChange: function(newValue) {
                               loadRedisData();
                           }">
            </div>
            
            <div style="margin-bottom: 20px;">
                <a href="javascript:void(0)" class="easyui-linkbutton" 
                   iconCls="icon-search" 
                   onclick="loadRedisData()" 
                   style="width:100%">
                    Refresh Data
                </a>
            </div>

            <div class="encryption-panel" style="margin-top: 30px; border-top: 1px solid #ddd; padding-top: 20px;">
                <h3>Encryption Tools</h3>
                <div style="margin-bottom: 15px;">
                    <div style="margin-bottom: 5px;">Input Text:</div>
                    <input id="encryptInput" class="easyui-textbox" 
                           data-options="multiline:true"
                           style="width:100%;height:60px">
                </div>
                
                <div style="margin-bottom: 15px;">
                    <div style="margin-bottom: 5px;">Result:</div>
                    <input id="encryptResult" class="easyui-textbox" 
                           data-options="multiline:true,readonly:true"
                           style="width:100%;height:60px">
                </div>
                
                <div style="display: flex; gap: 5px;">
                    <a href="javascript:void(0)" class="easyui-linkbutton" 
                       onclick="encryptValue()" style="width:50%">
                        Encrypt
                    </a>
                    <a href="javascript:void(0)" class="easyui-linkbutton" 
                       onclick="decryptValue()" style="width:50%">
                        Decrypt
                    </a>
                </div>
            </div>
        </div>
    </div>
    
    <!-- Center region -->
    <div data-options="region:'center',title:'Redis Data'">
        <div id="toolbar">
            <a href="javascript:void(0)" class="easyui-linkbutton" iconCls="icon-add" plain="true" onclick="newKey()">New</a>
            <a href="javascript:void(0)" class="easyui-linkbutton" iconCls="icon-edit" plain="true" onclick="editKey()">Edit</a>
            <a href="javascript:void(0)" class="easyui-linkbutton" iconCls="icon-remove" plain="true" onclick="deleteKey()">Delete</a>
            <a href="javascript:void(0)" class="easyui-linkbutton" iconCls="icon-save" plain="true" onclick="saveKey()" id="saveBtn" style="display:none">Save</a>
            <a href="javascript:void(0)" class="easyui-linkbutton" iconCls="icon-cancel" plain="true" onclick="cancelEdit()" id="cancelBtn" style="display:none">Cancel</a>
        </div>
        
        <table id="redisDataGrid" class="easyui-datagrid" 
               data-options="
                    singleSelect:true,
                    fitColumns:true,
                    toolbar:'#toolbar',
                    onDblClickCell: onDblClickCell">
            <thead>
                <tr>
                    <th data-options="field:'key',width:200,editor:'textbox'">Key</th>
                    <th data-options="field:'type',width:100,
                        formatter:function(value,row,index){
                            return value || 'string';
                        },
                        editor:{
                            type:'combobox',
                            options:{
                                valueField:'value',
                                textField:'text',
                                data:[
                                    {value:'string',text:'string'},
                                    {value:'hash',text:'hash'},
                                    {value:'list',text:'list'}
                                ],
                                required:true
                            }
                        }">Type</th>
                    <th data-options="field:'value',width:400,editor:'textbox'">Value</th>
                    <th data-options="field:'ttl',width:100,align:'right',editor:'numberbox'">TTL</th>
                </tr>
            </thead>
        </table>
    </div>

    <script type="text/javascript">
        var editIndex = undefined;
        var editMode = false;
        
        function endEditing(){
            if (editIndex == undefined) return true;
            if ($('#redisDataGrid').datagrid('validateRow', editIndex)){
                $('#redisDataGrid').datagrid('endEdit', editIndex);
                editIndex = undefined;
                return true;
            } else {
                return false;
            }
        }
        
        function onDblClickCell(index, field){
            if (editMode && editIndex != index){
                if (endEditing()){
                    $('#redisDataGrid').datagrid('selectRow', index)
                            .datagrid('beginEdit', index);
                    var ed = $('#redisDataGrid').datagrid('getEditor', {index:index,field:field});
                    if (ed){
                        ($(ed.target).data('textbox') ? $(ed.target).textbox('textbox') : $(ed.target)).focus();
                    }
                    editIndex = index;
                }
            }
        }

        function updateStatus(environment, status) {
            const statusDot = $(`#${environment}-status .status-dot`);
            statusDot.removeClass('online offline warning');
            statusDot.addClass(status);
        }

        function pollRedisStatus() {
            $.ajax({
                url: '/api/redis-status',
                method: 'GET',
                success: function(data) {
                    Object.entries(data).forEach(([env, status]) => {
                        updateStatus(env, status);
                    });
                },
                error: function() {
                    ['dev', 'qa', 'uat', 'prod'].forEach(env => {
                        updateStatus(env, 'warning');
                    });
                },
                complete: function() {
                    setTimeout(pollRedisStatus, 30000);
                }
            });
        }

        function loadRedisData() {
            var instance = $('#redisInstance').combobox('getValue');
            var pattern = $('#keyPattern').textbox('getValue') || '*';
            
            $('#redisDataGrid').datagrid('loading');
            
            $.ajax({
                url: '/api/redis-data',
                method: 'GET',
                data: {
                    instance: instance,
                    pattern: pattern
                },
                success: function(data) {
                    $('#redisDataGrid').datagrid('loadData', data);
                },
                error: function(xhr, status, error) {
                    $.messager.alert('Error', 'Failed to load Redis data: ' + error);
                },
                complete: function() {
                    $('#redisDataGrid').datagrid('loaded');
                }
            });
        }

        function newKey() {
            if (endEditing()) {
                $('#redisDataGrid').datagrid('appendRow', {
                    key: '',
                    type: 'string',
                    value: '',
                    ttl: -1
                });
                editIndex = $('#redisDataGrid').datagrid('getRows').length - 1;
                $('#redisDataGrid').datagrid('selectRow', editIndex)
                        .datagrid('beginEdit', editIndex);
                editMode = true;
                $('#saveBtn,#cancelBtn').show();
            }
        }

        function editKey() {
            var row = $('#redisDataGrid').datagrid('getSelected');
            if (row) {
                var index = $('#redisDataGrid').datagrid('getRowIndex', row);
                $('#redisDataGrid').datagrid('beginEdit', index);
                editIndex = index;
                editMode = true;
                $('#saveBtn,#cancelBtn').show();
            } else {
                $.messager.alert('Warning', 'Please select a key to edit');
            }
        }

        function saveKey() {
            if (endEditing()) {
                var row = $('#redisDataGrid').datagrid('getSelected');
                var instance = $('#redisInstance').combobox('getValue');
                
                $.ajax({
                    url: '/api/redis-save',
                    method: 'POST',
                    data: {
                        instance: instance,
                        key: row.key,
                        type: row.type,
                        value: row.value,
                        ttl: row.ttl
                    },
                    success: function(response) {
                        if (response.success) {
                            editMode = false;
                            $('#saveBtn,#cancelBtn').hide();
                            loadRedisData();
                        } else {
                            $.messager.alert('Error', response.message || 'Failed to save key');
                        }
                    },
                    error: function(xhr, status, error) {
                        $.messager.alert('Error', 'Failed to save key: ' + error);
                    }
                });
            }
        }

        function deleteKey() {
            var row = $('#redisDataGrid').datagrid('getSelected');
            if (row) {
                $.messager.confirm('Confirm', 'Are you sure you want to delete this key?', function(r){
                    if (r) {
                        var instance = $('#redisInstance').combobox('getValue');
                        $.ajax({
                            url: '/api/redis-delete',
                            method: 'POST',
                            data: {
                                instance: instance,
                                key: row.key
                            },
                            success: function(response) {
                                if (response.success) {
                                    loadRedisData();
                                } else {
                                    $.messager.alert('Error', response.message || 'Failed to delete key');
                                }
                            },
                            error: function(xhr, status, error) {
                                $.messager.alert('Error', 'Failed to delete key: ' + error);
                            }
                        });
                    }
                });
            } else {
                $.messager.alert('Warning', 'Please select a key to delete');
            }
        }

        function cancelEdit() {
            editMode = false;
            $('#saveBtn,#cancelBtn').hide();
            $('#redisDataGrid').datagrid('rejectChanges');
            editIndex = undefined;
        }

        $(document).ready(function() {
            // Start status polling
            pollRedisStatus();
            
            // Load initial data
            loadRedisData();
            
            // Handle pattern filter enter key
            $('#keyPattern').textbox({
                onChange: function(value) {
                    loadRedisData();
                }
            });
        });
    </script>
</body>
</html>
```

```python
# app.py
from flask import Flask, render_template, jsonify, request
import redis
from redis.exceptions import ConnectionError, TimeoutError, RedisError
import os
import json
import base64
import socket

app = Flask(__name__)

# Get server hostname
SERVER_NAME = socket.gethostname()

# Redis configuration
REDIS_CONFIGS = {
    'dev': {'host': os.getenv('DEV_REDIS_HOST', 'localhost'), 'port': 6379},
    'qa': {'host': os.getenv('QA_REDIS_HOST', 'localhost'), 'port': 6379},
    'uat': {'host': os.getenv('UAT_REDIS_HOST', 'localhost'), 'port': 6379},
    'prod': {'host': os.getenv('PROD_REDIS_HOST', 'localhost'), 'port': 6379}
}

def encode_value(value):
    """Encode a string value using base64"""
    try:
        # Convert string to bytes, encode, and convert back to string
        return base64.b64encode(value.encode('utf-8')).decode('utf-8')
    except Exception as e:
        raise ValueError(f"Encoding error: {str(e)}")

def decode_value(value):
    """Decode a base64 encoded string"""
    try:
        # Decode base64 string back to original
        return base64.b64decode(value.encode('utf-8')).decode('utf-8')
    except Exception as e:
        raise ValueError(f"Decoding error: {str(e)}")

@app.route('/api/encrypt', methods=['POST'])
def encrypt_value():
    """Encrypt (base64 encode) a value"""
    try:
        value = request.form.get('value', '')
        if not value:
            return jsonify({
                'success': False,
                'message': 'No value provided'
            }), 400
            
        encrypted = encode_value(value)
        return jsonify({
            'success': True,
            'result': encrypted
        })
    except Exception as e:
        return jsonify({
            'success': False,
            'message': str(e)
        }), 500

@app.route('/api/decrypt', methods=['POST'])
def decrypt_value():
    """Decrypt (base64 decode) a value"""
    try:
        value = request.form.get('value', '')
        if not value:
            return jsonify({
                'success': False,
                'message': 'No value provided'
            }), 400
            
        decrypted = decode_value(value)
        return jsonify({
            'success': True,
            'result': decrypted
        })
    except Exception as e:
        return jsonify({
            'success': False,
            'message': str(e)
        }), 500

# Redis configuration
REDIS_CONFIGS = {
    'dev': {'host': os.getenv('DEV_REDIS_HOST', 'localhost'), 'port': 6379},
    'qa': {'host': os.getenv('QA_REDIS_HOST', 'localhost'), 'port': 6379},
    'uat': {'host': os.getenv('UAT_REDIS_HOST', 'localhost'), 'port': 6379},
    'prod': {'host': os.getenv('PROD_REDIS_HOST', 'localhost'), 'port': 6379}
}

def get_redis_connection(instance):
    config = REDIS_CONFIGS.get(instance)
    if not config:
        raise ValueError(f"Invalid Redis instance: {instance}")
    return redis.Redis(host=config['host'], port=config['port'], 
                      socket_timeout=2, decode_responses=True)

def check_redis_status(config):
    try:
        r = redis.Redis(host=config['host'], port=config['port'], 
                       socket_timeout=2, decode_responses=True)
        r.ping()
        return 'online'
    except (ConnectionError, TimeoutError):
        return 'offline'
    except Exception as e:
        print(f"Warning - Redis check error: {str(e)}")
        return 'warning'
    finally:
        try:
            r.close()
        except:
            pass

def get_key_type_and_value(r, key):
    try:
        key_type = r.type(key)
        if key_type == 'string':
            value = r.get(key)
        elif key_type == 'hash':
            value = json.dumps(r.hgetall(key))
        elif key_type == 'list':
            value = json.dumps(r.lrange(key, 0, -1))
        elif key_type == 'set':
            value = json.dumps(list(r.smembers(key)))
        elif key_type == 'zset':
            value = json.dumps(dict(r.zrange(key, 0, -1, withscores=True)))
        else:
            value = f"Unsupported type: {key_type}"
        return key_type, value
    except Exception as e:
        return 'unknown', str(e)

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/api/server-info')
def get_server_info():
    """Get server name and user information"""
    user = request.headers.get('Remote-User', '')
    return jsonify({
        'server_name': SERVER_NAME,
        'user_name': user
    })

@app.route('/api/redis-status')
def get_redis_status():
    statuses = {}
    for env, config in REDIS_CONFIGS.items():
        statuses[env] = check_redis_status(config)
    return jsonify(statuses)

@app.route('/api/redis-data')
def get_redis_data():
    instance = request.args.get('instance', 'dev')
    pattern = request.args.get('pattern', '*')
    
    try:
        r = get_redis_connection(instance)
        keys = r.keys(pattern)
        data = []
        
        for key in keys:
            key_type, value = get_key_type_and_value(r, key)
            ttl = r.ttl(key)
            data.append({
                'key': key,
                'type': key_type,
                'value': value,
                'ttl': ttl
            })
        
        return jsonify(data)
    except Exception as e:
        return jsonify({'error': str(e)}), 500
    finally:
        try:
            r.close()
        except:
            pass

@app.route('/api/redis-save', methods=['POST'])
def save_redis_data():
    instance = request.form.get('instance')
    key = request.form.get('key')
    value = request.form.get('value')
    key_type = request.form.get('type', 'string')
    ttl = int(request.form.get('ttl', -1))
    
    try:
        r = get_redis_connection(instance)
        
        # Handle different data types
        if key_type == 'string':
            r.set(key, value)
        elif key_type == 'hash':
            try:
                hash_data = json.loads(value)
                if isinstance(hash_data, dict):
                    r.delete(key)
                    r.hset(key, mapping=hash_data)
            except json.JSONDecodeError:
                return jsonify({
                    'success': False,
                    'message': 'Invalid JSON for hash value'
                }), 400
        elif key_type == 'list':
            try:
                list_data = json.loads(value)
                if isinstance(list_data, list):
                    r.delete(key)
                    if list_data:  # Only call rpush if list is not empty
                        r.rpush(key, *list_data)
            except json.JSONDecodeError:
                return jsonify({
                    'success': False,
                    'message': 'Invalid JSON for list value'
                }), 400
                
        # Set TTL if specified
        if ttl >= 0:
            r.expire(key, ttl)
            
        return jsonify({'success': True})
    except Exception as e:
        return jsonify({
            'success': False,
            'message': str(e)
        }), 500
    finally:
        try:
            r.close()
        except:
            pass

@app.route('/api/redis-delete', methods=['POST'])
def delete_redis_key():
    instance = request.form.get('instance')
    key = request.form.get('key')
    
    try:
        r = get_redis_connection(instance)
        r.delete(key)
        return jsonify({'success': True})
    except Exception as e:
        return jsonify({
            'success': False,
            'message': str(e)
        }), 500
    finally:
        try:
            r.close()
        except:
            pass

if __name__ == '__main__':
    app.run(debug=True)

```

## Transform Bytes to Strings
```python
def transform_bytes_to_strings(obj, errors='strict'):
    """
    Recursively convert bytes to strings in various container types (dict, list, tuple, set).
    
    Args:
        obj: Input object which could be a container (dict, list, tuple, set) or a single value
        errors (str): How to handle decoding errors. Options: 'strict', 'ignore', 'replace'
                     Default is 'strict' which raises UnicodeDecodeError
    
    Returns:
        Same type as input with all bytes converted to strings
        
    Raises:
        UnicodeDecodeError: If bytes cannot be decoded and errors='strict'
    """
    if isinstance(obj, bytes):
        try:
            return obj.decode(errors=errors)
        except UnicodeDecodeError as e:
            if errors == 'strict':
                raise UnicodeDecodeError(
                    f"Failed to decode bytes: {obj!r}. Error: {str(e)}"
                )
            return obj.decode(errors=errors)
            
    elif isinstance(obj, dict):
        return {
            transform_bytes_to_strings(key, errors): transform_bytes_to_strings(value, errors)
            for key, value in obj.items()
        }
        
    elif isinstance(obj, (list, tuple, set)):
        transformed = [transform_bytes_to_strings(item, errors) for item in obj]
        # Return same type as input
        if isinstance(obj, tuple):
            return tuple(transformed)
        elif isinstance(obj, set):
            return set(transformed)
        return transformed
        
    return obj

```

## Transform Unit Tests
```python
import pytest
from typing import Any, Dict, List, Set, Tuple
from your_module import transform_bytes_to_strings  # adjust import as needed

class TestTransformBytesStrings:
    """
    Test suite for transform_bytes_to_strings function.
    
    Tests cover:
    - Different container types (dict, list, tuple, set)
    - Nested structures
    - Error handling
    - Edge cases
    - Type preservation
    """
    
    @pytest.fixture
    def sample_nested_dict(self) -> Dict:
        """
        Fixture providing a nested dictionary with bytes.
        """
        return {
            b'key1': b'value1',
            'normal': 42,
            b'nested': {
                b'inner': b'value2',
                'num': 3.14
            }
        }
    
    @pytest.fixture
    def sample_containers(self) -> Tuple[List, Tuple, Set]:
        """
        Fixture providing different container types with bytes.
        """
        test_list = [b'hello', 42, b'world']
        test_tuple = (b'item1', 'normal', b'item2')
        test_set = {b'set1', b'set2', 'normal'}
        return test_list, test_tuple, test_set

    def test_simple_bytes_conversion(self):
        """Test conversion of a single bytes object."""
        result = transform_bytes_to_strings(b'hello')
        assert result == 'hello'

    def test_dict_conversion(self, sample_nested_dict):
        """Test conversion of a nested dictionary."""
        result = transform_bytes_to_strings(sample_nested_dict)
        assert result == {
            'key1': 'value1',
            'normal': 42,
            'nested': {
                'inner': 'value2',
                'num': 3.14
            }
        }

    @pytest.mark.parametrize("container_type,expected", [
        ([b'hello', 42, b'world'], ['hello', 42, 'world']),
        ((b'item1', 'normal', b'item2'), ('item1', 'normal', 'item2')),
        ({b'set1', b'set2', 'normal'}, {'set1', 'set2', 'normal'})
    ])
    def test_container_types(self, container_type: Any, expected: Any):
        """
        Test conversion of different container types.
        
        Args:
            container_type: Input container (list, tuple, or set)
            expected: Expected output after conversion
        """
        result = transform_bytes_to_strings(container_type)
        assert result == expected
        # Verify type preservation
        assert type(result) == type(expected)

    def test_nested_containers(self):
        """Test conversion of nested containers."""
        nested_input = {
            b'key': [b'item1', (b'item2', b'item3')],
            b'set': {b'set1', b'set2'}
        }
        expected = {
            'key': ['item1', ('item2', 'item3')],
            'set': {'set1', 'set2'}
        }
        result = transform_bytes_to_strings(nested_input)
        assert result == expected

    def test_invalid_bytes_strict(self):
        """Test handling of invalid bytes with strict error handling."""
        invalid_input = [b'hello', b'\xff\xfe invalid']
        with pytest.raises(UnicodeDecodeError):
            transform_bytes_to_strings(invalid_input)

    @pytest.mark.parametrize("error_mode,expected_behavior", [
        ('ignore', ''),
        ('replace', '\ufffd\ufffd')
    ])
    def test_invalid_bytes_handling(self, error_mode: str, expected_behavior: str):
        """
        Test different error handling modes for invalid bytes.
        
        Args:
            error_mode: The error handling mode ('ignore' or 'replace')
            expected_behavior: Expected string result after conversion
        """
        invalid_input = [b'\xff\xfe']
        result = transform_bytes_to_strings(invalid_input, errors=error_mode)
        assert result == [expected_behavior]

    def test_non_container_non_bytes(self):
        """Test handling of non-container, non-bytes input."""
        inputs = [42, 3.14, "already string", None, True]
        for input_val in inputs:
            result = transform_bytes_to_strings(input_val)
            assert result == input_val

    def test_empty_containers(self):
        """Test handling of empty containers."""
        assert transform_bytes_to_strings({}) == {}
        assert transform_bytes_to_strings([]) == []
        assert transform_bytes_to_strings(()) == ()
        assert transform_bytes_to_strings(set()) == set()

```

## Example Function Docstring
```python
def process_data(data, threshold=0.5, scale_factor=1.0):
    """Process a dataset to filter and scale values.

    This function filters the input data based on a threshold and scales 
    the remaining values by a specified scale factor. It returns both the 
    filtered data and the average of the scaled values.

    Args:
        data (list of float): The input dataset to process.
        threshold (float, optional): The threshold for filtering values. 
            Defaults to 0.5.
        scale_factor (float, optional): The factor by which to scale the 
            filtered values. Defaults to 1.0.

    Returns:
        tuple: A tuple containing:
            - filtered_data (list of float): The values from the input data 
              that are above the threshold.
            - average_scaled (float): The average of the scaled values, or 
              None if no values pass the threshold.
    
    Raises:
        ValueError: If the input data is empty or not a list.
    
    Examples:
        >>> data = [0.1, 0.6, 0.4, 0.8]
        >>> process_data(data, threshold=0.5, scale_factor=2.0)
        ([0.6, 0.8], 1.2)
    """
    if not isinstance(data, list) or not data:
        raise ValueError("Input data must be a non-empty list.")

    filtered_data = [value for value in data if value > threshold]
    scaled_data = [value * scale_factor for value in filtered_data]

    average_scaled = sum(scaled_data) / len(scaled_data) if scaled_data else None

    return filtered_data, average_scaled

```

## StrOrPath Example
```python
import pathlib

def read_file(path):
    """
    Read a file and return its contents as a list of lines.

    Args:
        path (str or pathlib.Path): Path to the file.

    Returns:
        list: List of lines in the file.

    Raises:
        FileNotFoundError: If the file does not exist.
        OSError: If there is an error reading the file.
    """
    if isinstance(path, str):
        path = pathlib.Path(path)

    try:
        with path.open('r') as file:
            return file.readlines()
    except FileNotFoundError as e:
        print(f"File '{path}' not found.")
        raise e
    except OSError as e:
        print(f"Error reading file '{path}': {e}")
        raise e

# Example usage:
file_path = "example.txt"
lines = read_file(file_path)
print(lines)

# Using pathlib.Path object
file_path = pathlib.Path("example.txt")
lines = read_file(file_path)
print(lines)
```

## 3.3 version
```python
import pathlib

def read_file(path: str | pathlib.Path) -> list[str]:
    """
    Read a file and return its contents as a list of lines.

    Args:
        path (str or pathlib.Path): Path to the file.

    Returns:
        list: List of lines in the file.

    Raises:
        FileNotFoundError: If the file does not exist.
        OSError: If there is an error reading the file.
    """
    if isinstance(path, str):
        path = pathlib.Path(path)

    try:
        with path.open('r', encoding='utf-8', errors='ignore') as file:
            return [line.strip() for line in file.readlines()]
    except FileNotFoundError as e:
        print(f"Error: File '{path}' not found. {e}")
        raise e
    except OSError as e:
        print(f"Error: Failed to read file '{path}'. {e}")
        raise e

# Example usage:
file_path = "example.txt"
lines = read_file(file_path)
print(lines)

# Using pathlib.Path object
file_path = pathlib.Path("example.txt")
lines = read_file(file_path)
print(lines)

```

## Example dictionary of functions
```python
def add(x, y):
    return x + y

def subtract(x, y):
    return x - y

def multiply(x, y):
    return x * y

def divide(x, y):
    if y != 0:
        return x / y
    return "Cannot divide by zero"

# Dictionary with integer keys mapping to function names
operations = {
    1: add,
    2: subtract,
    3: multiply,
    4: divide
}

# Example usage
x, y = 10, 5

# Call functions through dictionary lookup
result1 = operations[1](x, y)  # Calls add(10, 5)
result2 = operations[2](x, y)  # Calls subtract(10, 5) 
result3 = operations[3](x, y)  # Calls multiply(10, 5)
result4 = operations[4](x, y)  # Calls divide(10, 5)

print(result1)  # 15
print(result2)  # 5
print(result3)  # 50
print(result4)  # 2.0
```

## Create Dated Workdir
```python
from pathlib import Path
from datetime import datetime
import os
from typing import Optional

def create_dated_workdir(allow_numeric_suffix: bool = False) -> Path:
    """Creates a dated work directory under user's home directory.
    
    Creates a directory structure: ~/work/YYYY-MM-DD
    If allow_numeric_suffix is True and the dated directory exists,
    it will append incrementing numbers (e.g. YYYY-MM-DD-1) until
    finding an available name.
    
    Args:
        allow_numeric_suffix: If True, appends numbers to find unique name.
            Defaults to False.
            
    Returns:
        Path: Full path to the created directory.
        
    Raises:
        FileExistsError: If target directory exists and allow_numeric_suffix is False.
        OSError: If directory creation fails due to permissions or other OS issues.
    """
    # Get home directory and create base work directory if needed
    home_dir = Path.home()
    work_dir = home_dir / 'work'
    work_dir.mkdir(exist_ok=True)
    
    # Get current date in YYYY-MM-DD format
    today = datetime.now().strftime('%Y-%m-%d')
    target_dir = work_dir / today
    
    # If directory exists and we're not allowed to append numbers
    if target_dir.exists() and not allow_numeric_suffix:
        raise FileExistsError(f"Directory {target_dir} already exists")
        
    # If directory doesn't exist, create and return it
    if not target_dir.exists():
        target_dir.mkdir()
        return target_dir
        
    # Handle numeric suffix case
    if allow_numeric_suffix:
        counter = 1
        while True:
            numbered_dir = work_dir / f"{today}-{counter}"
            if not numbered_dir.exists():
                numbered_dir.mkdir()
                return numbered_dir
            counter += 1
            
    # This shouldn't be reachable but satisfies type checking
    return target_dir
```

## Workdir unit tests
```python
import pytest
from pathlib import Path
from datetime import datetime
from unittest.mock import patch, MagicMock
from work_directory import create_dated_workdir  # Assuming the function is in work_directory.py

class TestCreateDatedWorkdir:
    """Test suite for create_dated_workdir function.
    
    Tests directory creation functionality including path handling,
    numeric suffixes, and error conditions.
    """
    
    @pytest.fixture
    def mock_home(self) -> Path:
        """Fixture providing a mock home directory path.
        
        Returns:
            Path: Mocked home directory path
        """
        return Path('/mock/home/user')
        
    @pytest.fixture
    def mock_date(self) -> str:
        """Fixture providing a consistent test date.
        
        Returns:
            str: Date string in YYYY-MM-DD format
        """
        return '2024-01-08'
        
    @pytest.fixture
    def expected_base_path(self, mock_home: Path, mock_date: str) -> Path:
        """Fixture providing expected base path for work directory.
        
        Args:
            mock_home: Mock home directory path
            mock_date: Mock date string
            
        Returns:
            Path: Expected work directory path
        """
        return mock_home / 'work' / mock_date
    
    @pytest.fixture
    def patched_env(self, mock_home: Path, mock_date: str):
        """Fixture that patches necessary environment functions.
        
        Args:
            mock_home: Mock home directory path
            mock_date: Mock date string
            
        Yields:
            dict: Dictionary containing patch objects
        """
        with patch('pathlib.Path.home', return_value=mock_home), \
             patch('datetime.datetime') as mock_datetime:
            
            # Configure mock datetime
            mock_datetime.now.return_value = datetime.strptime(mock_date, '%Y-%m-%d')
            yield {
                'home': mock_home,
                'datetime': mock_datetime
            }
            
    def test_creates_new_directory(self, patched_env: dict, 
                                 expected_base_path: Path) -> None:
        """Test creation of new work directory when it doesn't exist.
        
        Args:
            patched_env: Patch environment fixture
            expected_base_path: Expected directory path
        """
        with patch('pathlib.Path.exists', return_value=False), \
             patch('pathlib.Path.mkdir') as mock_mkdir:
            
            result = create_dated_workdir()
            
            assert result == expected_base_path
            # Verify mkdir was called for both work and dated directories
            assert mock_mkdir.call_count == 2
            
    def test_existing_directory_no_suffix(self, patched_env: dict, 
                                        expected_base_path: Path) -> None:
        """Test behavior when directory exists and numeric suffix not allowed.
        
        Args:
            patched_env: Patch environment fixture
            expected_base_path: Expected directory path
        """
        with patch('pathlib.Path.exists', return_value=True), \
             patch('pathlib.Path.mkdir') as mock_mkdir:
            
            with pytest.raises(FileExistsError) as exc_info:
                create_dated_workdir(allow_numeric_suffix=False)
                
            assert str(expected_base_path) in str(exc_info.value)
            # Only work directory mkdir should be called
            assert mock_mkdir.call_count == 1
            
    @pytest.mark.parametrize("existing_dirs,expected_suffix", [
        ([0], 1),  # Base dir exists, should create -1
        ([0, 1], 2),  # Base and -1 exist, should create -2
        ([0, 1, 2], 3),  # Multiple exists, should create -3
    ])
    def test_numeric_suffix(self, patched_env: dict, expected_base_path: Path,
                          existing_dirs: list, expected_suffix: int) -> None:
        """Test numeric suffix generation with various existing directories.
        
        Args:
            patched_env: Patch environment fixture
            expected_base_path: Expected base directory path
            existing_dirs: List of existing directory suffixes (0 = base dir)
            expected_suffix: Expected suffix for new directory
        """
        def mock_exists(path: Path) -> bool:
            if str(path) == str(expected_base_path):
                return 0 in existing_dirs
            suffix = int(str(path).split('-')[-1])
            return suffix in existing_dirs
            
        with patch('pathlib.Path.exists', side_effect=mock_exists), \
             patch('pathlib.Path.mkdir') as mock_mkdir:
            
            result = create_dated_workdir(allow_numeric_suffix=True)
            
            expected_path = expected_base_path.parent / f"{expected_base_path.name}-{expected_suffix}"
            assert result == expected_path
            assert mock_mkdir.call_count >= 1
            
    def test_permission_error(self, patched_env: dict) -> None:
        """Test handling of permission error during directory creation.
        
        Args:
            patched_env: Patch environment fixture
        """
        with patch('pathlib.Path.exists', return_value=False), \
             patch('pathlib.Path.mkdir', side_effect=PermissionError("Access denied")):
            
            with pytest.raises(OSError) as exc_info:
                create_dated_workdir()
                
            assert "Access denied" in str(exc_info.value)
            
    def test_work_dir_creation(self, patched_env: dict) -> None:
        """Test creation of work directory if it doesn't exist.
        
        Args:
            patched_env: Patch environment fixture
        """
        mock_exists_calls = [False, False]  # work dir doesn't exist, dated dir doesn't exist
        with patch('pathlib.Path.exists', side_effect=mock_exists_calls), \
             patch('pathlib.Path.mkdir') as mock_mkdir:
            
            create_dated_workdir()
            
            assert mock_mkdir.call_count == 2
            # Verify first mkdir was called with exist_ok=True
            assert mock_mkdir.call_args_list[0].kwargs.get('exist_ok', False)
```

## Remove Files
```python
from pathlib import Path
from typing import Union, List, Optional
import logging
from datetime import datetime

def remove_files(
    pattern: str, 
    directory: Union[str, Path], 
    recursive: bool = False, 
    dry_run: bool = False,
    backup: bool = False,
    older_than: Optional[datetime] = None
) -> List[Path]:
    """Remove files matching a pattern in the specified directory.
    
    Removes files matching the given pattern in the specified directory.
    Provides options for recursive removal, dry run mode, backing up files,
    and filtering by age.
    
    Args:
        pattern: Glob pattern for matching files (e.g., "*.txt", "test*.*")
        directory: Directory path as string or Path object
        recursive: If True, search directories recursively. Defaults to False.
        dry_run: If True, only list files that would be removed. Defaults to False.
        backup: If True, create .bak files before removal. Defaults to False.
        older_than: If provided, only remove files older than this datetime.
            Defaults to None.
            
    Returns:
        List[Path]: List of paths that were removed (or would be removed in dry_run mode)
        
    Raises:
        FileNotFoundError: If the specified directory doesn't exist
        PermissionError: If lacking permissions to access directory or remove files
        OSError: For other operating system related errors
        
    Examples:
        >>> remove_files("*.tmp", "/tmp")  # Remove all .tmp files
        >>> remove_files("*.log", "/var/log", recursive=True)  # Recursive removal
        >>> remove_files("*.txt", "docs", dry_run=True)  # Preview files to remove
    """
    try:
        # Convert to Path object and verify directory exists
        path = Path(directory)
        if not path.exists():
            raise FileNotFoundError(f"Directory not found: {directory}")
        if not path.is_dir():
            raise NotADirectoryError(f"Not a directory: {directory}")
            
        # Configure logging
        logging.basicConfig(level=logging.INFO)
        logger = logging.getLogger(__name__)
        
        # Track removed files
        removed_files: List[Path] = []
        
        # Use rglob for recursive or glob for non-recursive
        glob_func = path.rglob if recursive else path.glob
        
        # Process matching files
        for file in glob_func(pattern):
            if not file.is_file():
                continue
                
            # Check file age if specified
            if older_than and file.stat().st_mtime > older_than.timestamp():
                continue
                
            try:
                # Create backup if requested
                if backup and not dry_run:
                    backup_path = file.with_suffix(file.suffix + '.bak')
                    file.rename(backup_path)
                    logger.info(f'Created backup: {backup_path}')
                
                # Remove file or simulate removal
                if dry_run:
                    logger.info(f'Would remove: {file}')
                else:
                    file.unlink()
                    logger.info(f'Removed: {file}')
                    
                removed_files.append(file)
                
            except PermissionError:
                logger.error(f'Permission denied: {file}')
                raise
            except OSError as e:
                logger.error(f'Error processing {file}: {e}')
                raise
                
        return removed_files
        
    except Exception as e:
        logger.error(f'Error in remove_files: {str(e)}')
        raise

```
## winscp
```text
WinSCP has demonstrated compatibility with various versions of OpenSSH over time. For instance, WinSCP 5.19.4 was reported to work seamlessly with OpenSSH 8.1, with no known incompatibilities. 
WINSCP - FREE SFTP AND FTP CLIENT

However, with the release of OpenSSH 8.8, certain changes affected authentication methods, notably the disabling of the ssh-rsa algorithm by default. This led to authentication issues with some clients, including earlier versions of WinSCP. To address this, WinSCP introduced support for rsa-sha2-256 and rsa-sha2-512 SSH public key algorithms starting from version 5.20. 
WINSCP - FREE SFTP AND FTP CLIENT

As of January 2025, the latest version of WinSCP is 6.4.2, released on January 16, 2025. This version includes several enhancements and bug fixes, such as synchronization actions that can be pushed to the background queue and an upgraded SSH core to a pre-release snapshot of PuTTY 0.83. 
WINSCP - FREE SFTP AND FTP CLIENT

```

## CheckAlgos
```python
import paramiko
import socket

def check_ssh_host_key_algorithms(hostname, port=22, username=None):
    """
    Check SSH host key algorithms supported by a remote host
    
    :param hostname: SSH server hostname or IP
    :param port: SSH port (default 22)
    :param username: Optional username (can use 'git' or 'root')
    """
    try:
        # Create SSH client
        ssh = paramiko.SSHClient()
        
        # Automatically add unknown hosts
        ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        
        # Perform key exchange to get server algorithms
        transport = paramiko.Transport((hostname, port))
        
        try:
            # List of key exchange methods to try
            kex_algorithms = [
                'diffie-hellman-group-exchange-sha256',
                'diffie-hellman-group-exchange-sha1',
                'diffie-hellman-group14-sha256',
                'diffie-hellman-group14-sha1',
                'diffie-hellman-group1-sha1'
            ]
            
            # List of host key algorithms
            host_key_algorithms = [
                'ssh-rsa',
                'ssh-dss',
                'ssh-ed25519',
                'ecdsa-sha2-nistp256',
                'ecdsa-sha2-nistp384',
                'ecdsa-sha2-nistp521'
            ]
            
            # Connect with specific parameters
            transport.connect(
                username=username,
                hostkey_type='ssh-rsa',
                disabled_algorithms={
                    'kex': [alg for alg in kex_algorithms if alg != kex_algorithms[0]],
                    'key': [alg for alg in host_key_algorithms if alg != host_key_algorithms[0]]
                }
            )
            
            # Get server key information
            server_keys = transport.get_remote_server_key()
            
            # Collect and print algorithm details
            print(f"SSH Host Key Information for {hostname}:")
            print("-" * 50)
            
            print("Server Host Keys:")
            print(f"  Key Type: {server_keys.get_name()}")
            print(f"  Key Bits: {server_keys.get_bits()}")
            
            print("\nSupported Key Exchange Algorithms:")
            for alg in transport.get_security_options().kex:
                print(f"  - {alg}")
            
            print("\nSupported Host Key Algorithms:")
            for alg in transport.get_security_options().key:
                print(f"  - {alg}")
            
            print("\nSupported Encryption Algorithms:")
            print("  Client to Server:")
            for alg in transport.get_security_options().ciphers:
                print(f"  - {alg}")
            
            print("\nSupported MAC Algorithms:")
            for alg in transport.get_security_options().mac:
                print(f"  - {alg}")
            
            return transport.get_security_options()
        
        except Exception as connect_error:
            print(f"Connection Error: {connect_error}")
        
        finally:
            # Close the transport
            transport.close()
    
    except socket.gaierror:
        print(f"Could not resolve hostname: {hostname}")
    except socket.error as sock_error:
        print(f"Socket error: {sock_error}")
    except Exception as e:
        print(f"Unexpected error: {e}")

# Alternative method using OpenSSH
def check_ssh_host_key_openssh(hostname, port=22):
    """
    Use OpenSSH command to list key algorithms
    """
    import subprocess
    
    try:
        # Run SSH key scan
        result = subprocess.run(
            ['ssh-keyscan', '-t', 'rsa,dsa,ecdsa,ed25519', '-p', str(port), hostname], 
            capture_output=True, 
            text=True
        )
        
        print("SSH Host Keys:")
        print(result.stdout)
        
        # Verbose key details
        verbose_result = subprocess.run(
            ['ssh-keygen', '-l', '-f', '/dev/stdin'], 
            input=result.stdout, 
            capture_output=True, 
            text=True
        )
        
        print("\nKey Fingerprints:")
        print(verbose_result.stdout)
        
    except subprocess.CalledProcessError as e:
        print(f"Error running ssh-keyscan: {e}")
    except FileNotFoundError:
        print("ssh-keyscan or ssh-keygen not installed")

def main():
    # Example usage
    hostname = 'github.com'  # Or any SSH server
    
    # Method 1: Using Paramiko
    print("Paramiko Method:")
    check_ssh_host_key_algorithms(hostname)
    
    print("\n" + "="*60 + "\n")
    
    # Method 2: Using OpenSSH tools
    print("OpenSSH Method:")
    check_ssh_host_key_openssh(hostname)

if __name__ == '__main__':
    main()

```

## two
```python
import paramiko
import socket

def check_ssh_host_key_algorithms(hostname, port=22, username=None):
    """
    Check SSH host key algorithms supported by a remote host
    
    :param hostname: SSH server hostname or IP
    :param port: SSH port (default 22)
    :param username: Optional username
    """
    try:
        # Create transport directly
        transport = paramiko.Transport((hostname, port))
        
        try:
            # Connect without specifying key type
            transport.connect()
            
            print(f"SSH Host Key Information for {hostname}:")
            print("-" * 50)
            
            # Get server key information
            server_key = transport.get_remote_server_key()
            if server_key:
                print("Server Host Key:")
                print(f"  Key Type: {server_key.get_name()}")
                try:
                    print(f"  Key Bits: {server_key.get_bits()}")
                except Exception:
                    print("  Key Bits: Unable to determine")
            
            # Get security options
            sec_options = transport.get_security_options()
            
            # Print supported algorithms
            algorithm_types = [
                ('Key Exchange Algorithms', sec_options.kex),
                ('Host Key Algorithms', sec_options.key),
                ('Client to Server Encryption', sec_options.ciphers),
                ('MAC Algorithms', sec_options.mac),
                ('Client to Server Compression', sec_options.compression)
            ]
            
            for algo_name, algorithms in algorithm_types:
                print(f"\n{algo_name}:")
                for alg in algorithms:
                    print(f"  - {alg}")
            
            return sec_options
        
        except paramiko.SSHException as ssh_err:
            print(f"SSH Error: {ssh_err}")
        except Exception as connect_error:
            print(f"Connection Error: {connect_error}")
        
        finally:
            # Always close the transport
            transport.close()
    
    except socket.gaierror:
        print(f"Could not resolve hostname: {hostname}")
    except socket.error as sock_error:
        print(f"Socket error: {sock_error}")
    except Exception as e:
        print(f"Unexpected error: {e}")

def check_ssh_host_key_socket(hostname, port=22):
    """
    Alternative method using socket to check SSH server
    """
    import socket
    import ssl
    
    try:
        # Create socket connection
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(10)  # 10-second timeout
        
        # Connect to SSH port
        sock.connect((hostname, port))
        
        # Get server banner
        banner = sock.recv(1024).decode('utf-8', errors='ignore')
        print("SSH Server Banner:")
        print(banner.strip())
        
        sock.close()
    
    except Exception as e:
        print(f"Error connecting to SSH server: {e}")

def check_ssh_host_key_openssl(hostname, port=22):
    """
    Use OpenSSL to check SSL/TLS certificate and connection details
    """
    import subprocess
    
    try:
        # Use OpenSSL to get server certificate
        cmd = [
            'openssl', 's_client', 
            '-connect', f'{hostname}:{port}',
            '-showcerts',
            '-starttls', 'ssh'
        ]
        
        result = subprocess.run(
            cmd, 
            capture_output=True, 
            text=True, 
            timeout=10
        )
        
        print("Server Certificate Details:")
        print(result.stdout)
    
    except subprocess.CalledProcessError as e:
        print(f"OpenSSL error: {e}")
    except FileNotFoundError:
        print("OpenSSL not installed")
    except Exception as e:
        print(f"Unexpected error: {e}")

def main():
    # List of hosts to check
    hosts = [
        'github.com',
        'gitlab.com',
        'bitbucket.org'
    ]
    
    for host in hosts:
        print(f"\n{'='*60}")
        print(f"Checking host: {host}")
        print(f"{'='*60}")
        
        # Method 1: Paramiko detailed check
        print("\n1. Paramiko Detailed Check:")
        check_ssh_host_key_algorithms(host)
        
        # Method 2: Socket banner check
        print("\n2. Socket Banner Check:")
        check_ssh_host_key_socket(host)
        
        # Method 3: OpenSSL certificate check
        print("\n3. OpenSSL Certificate Check:")
        check_ssh_host_key_openssl(host)

if __name__ == '__main__':
    main()

```