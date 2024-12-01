[Comp Dcomp File](#compdcompfile)  
[CompDcomp](#compdcomp-)  
[Wrap Long Strings](#wraplongstrings) 
[Redis Test Example](#redis-test-examples)  
[Another Example](#another-example)  
[Long Strings Inclusion](#long-strings-inclusion)
[Another Example Test](#another-example-test)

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

## Dict Transform
```python
# test_transform_module.py

import pytest
from transform_module import transform_bytes_to_strings

def test_no_bytes():
    """
    Test that a dictionary with no bytes keys or values remains unchanged.
    """
    input_dict = {'key1': 'value1', 'key2': 'value2'}
    expected = {'key1': 'value1', 'key2': 'value2'}
    assert transform_bytes_to_strings(input_dict) == expected

def test_all_bytes():
    """
    Test that a dictionary with all keys and values as bytes are correctly decoded.
    """
    input_dict = {b'key1': b'value1', b'key2': b'value2'}
    expected = {'key1': 'value1', 'key2': 'value2'}
    assert transform_bytes_to_strings(input_dict) == expected

def test_mixed_keys():
    """
    Test that only byte-type keys are decoded.
    """
    input_dict = {b'key1': 'value1', 'key2': 'value2', b'key3': 'value3'}
    expected = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
    assert transform_bytes_to_strings(input_dict) == expected

def test_mixed_values():
    """
    Test that only byte-type values are decoded.
    """
    input_dict = {'key1': b'value1', 'key2': 'value2', 'key3': b'value3'}
    expected = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
    assert transform_bytes_to_strings(input_dict) == expected

def test_all_mixed():
    """
    Test that a dictionary with a mix of byte and non-byte keys and values are correctly decoded.
    """
    input_dict = {b'key1': b'value1', 'key2': b'value2', b'key3': 'value3', 'key4': 'value4'}
    expected = {'key1': 'value1', 'key2': 'value2', 'key3': 'value3', 'key4': 'value4'}
    assert transform_bytes_to_strings(input_dict) == expected

def test_empty_dict():
    """
    Test that an empty dictionary returns an empty dictionary.
    """
    input_dict = {}
    expected = {}
    assert transform_bytes_to_strings(input_dict) == expected

def test_non_utf8_bytes():
    """
    Test that a dictionary with bytes that cannot be decoded using UTF-8 raises a ValueError.
    """
    # Bytes that are invalid in UTF-8
    invalid_bytes = b'\xff\xfe\xfd'
    input_dict = {b'key1': invalid_bytes}
    
    with pytest.raises(ValueError) as exc_info:
        transform_bytes_to_strings(input_dict)
    
    assert "Unable to decode value for key key1" in str(exc_info.value)

def test_key_non_utf8_bytes():
    """
    Test that a dictionary with a key that cannot be decoded using UTF-8 raises a ValueError.
    """
    invalid_key = b'\xff\xfe\xfd'
    input_dict = {invalid_key: 'value1'}
    
    with pytest.raises(ValueError) as exc_info:
        transform_bytes_to_strings(input_dict)
    
    assert "Unable to decode key" in str(exc_info.value)

def test_nested_dictionary():
    """
    Test that the function does not transform nested dictionaries.
    Only top-level keys and values are transformed.
    """
    input_dict = {
        b'key1': {
            b'nested_key1': b'nested_value1'
        },
        'key2': b'value2'
    }
    expected = {
        'key1': {
            b'nested_key1': b'nested_value1'
        },
        'key2': 'value2'
    }
    assert transform_bytes_to_strings(input_dict) == expected

def test_non_dict_input():
    """
    Test that passing a non-dictionary input raises a TypeError.
    """
    with pytest.raises(TypeError):
        transform_bytes_to_strings(['not', 'a', 'dict'])

@pytest.mark.parametrize("input_dict,expected", [
    # No bytes
    (
        {'a': '1', 'b': '2'},
        {'a': '1', 'b': '2'}
    ),
    # All bytes
    (
        {b'a': b'1', b'b': b'2'},
        {'a': '1', 'b': '2'}
    ),
    # Mixed bytes and strings
    (
        {b'a': '1', 'b': b'2', 'c': '3'},
        {'a': '1', 'b': '2', 'c': '3'}
    ),
    # Empty dict
    (
        {},
        {}
    ),
])
def test_parametrized(input_dict, expected):
    """
    Parametrized test for multiple input scenarios.
    """
    assert transform_bytes_to_strings(input_dict) == expected

```

```python
# transform_module.py

from typing import Any, Dict

def transform_bytes_to_strings(data: Dict[Any, Any]) -> Dict[Any, Any]:
    """
    Transforms any keys or values in the input dictionary that are bytes into strings.

    Args:
        data (Dict[Any, Any]): The input dictionary which may contain keys or values of type `bytes`.

    Returns:
        Dict[Any, Any]: A new dictionary with all keys and values converted from bytes to strings.

    Raises:
        ValueError: If a key or value cannot be decoded from bytes to a string using UTF-8 encoding.
    """
    def decode_bytes(obj: Any) -> Any:
        """
        Decodes a bytes object to a string using UTF-8 encoding.
        If the object is not bytes, it is returned unchanged.

        Args:
            obj (Any): The object to decode if it is of type `bytes`.

        Returns:
            Any: The decoded string if `obj` was bytes, otherwise the original object.

        Raises:
            UnicodeDecodeError: If the bytes object cannot be decoded using UTF-8.
        """
        if isinstance(obj, bytes):
            return obj.decode('utf-8')
        return obj

    transformed_dict = {}
    for key, value in data.items():
        # Decode the key if it is of type bytes
        if isinstance(key, bytes):
            try:
                decoded_key = decode_bytes(key)
            except UnicodeDecodeError as e:
                raise ValueError(f"Unable to decode key {key}: {e}") from e
        else:
            decoded_key = key

        # Decode the value if it is of type bytes
        if isinstance(value, bytes):
            try:
                decoded_value = decode_bytes(value)
            except UnicodeDecodeError as e:
                raise ValueError(f"Unable to decode value for key {decoded_key}: {e}") from e
        else:
            decoded_value = value

        # Assign the decoded key and value to the new dictionary
        transformed_dict[decoded_key] = decoded_value

    return transformed_dict

```