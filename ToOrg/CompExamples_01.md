[Print Repo Info](#print-repo-info)  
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
[Unused Oracle Tables](#unused-oracle-tables)  
[Git assume unchanged](#git-assume-unchanged-note)  
[Rsync recursive transfer over SSH](#rsync-recursive-transfer-over-ssh)
[COR](#cor)  
[PyEqualizer](#pyequalizer)  
[Simple pip compare](#simple-pip-compare)  
[Get Logger Details](#get-logger-details)  
[COR Idea](#cor-idea)  
[GenScript](#genscript)  
[Fabric get multiple](#fabric-get-multi)
[Some redis stuff](#main-and-network)
[Simple Line Processor](#simpler-line-processor)  
[Line Processor with history](#line-processor-with-history-navigation)  
[Remote Utils deprecated](#remote_utils)  
[Is file modified after](#is-file-modified-after)  
[Get unique temp path](#get-a-specific-tempdir)  
[Tests for unique temp path](#tests-for-specific-tempdir)  
[CSV Testing](#csv-testing)  
[Argparse Option cmd line or environment](#argparse-option-both-cmd-line-and-environment)  



<!-- Content from Examples1.md -->

## Argparse option both cmd line and environment
With argparse, I'd like to have the option to set some arguments by either command line or by environment variables.
What are some good ways to implement this?

Of course! This is a very common and useful pattern for making applications more flexible, especially in containerized or CI/CD environments. The standard precedence you want to achieve is:

1.  **Command-line argument** (highest priority)
2.  **Environment variable**
3.  **Hardcoded default value** (lowest priority)

Here are three excellent ways to implement this with `argparse`, ranging from the simplest to the most reusable.

---

### Method 1: The Simple & Direct Approach (Using the `default` Parameter)

This is the most straightforward method for a small number of arguments. You can use `os.getenv()` directly as the `default` value for your argument. `argparse` will only use the `default` if the argument is not provided on the command line.

**How it works:**
You pass `os.getenv('YOUR_ENV_VAR', 'your_hardcoded_default')` to the `default` parameter of `add_argument`.

**Example:**

```python
import argparse
import os

# --- Create the parser ---
parser = argparse.ArgumentParser(
    description="A script that can read settings from the command line or environment.",
    # Use RawTextHelpFormatter to preserve formatting in help text
    formatter_class=argparse.RawTextHelpFormatter 
)

# --- Define arguments ---
parser.add_argument(
    '-u', '--user',
    # The default value is fetched from the environment variable 'APP_USER'
    # If 'APP_USER' is not set, it defaults to 'admin'
    default=os.getenv('APP_USER', 'admin'),
    help="Username for the application.\n"
         "Can also be set with the APP_USER environment variable."
)

parser.add_argument(
    '--host',
    default=os.getenv('APP_HOST', 'localhost'),
    help="Hostname to connect to.\n"
         "Can also be set with the APP_HOST environment variable."
)

# A required argument that can be satisfied by an env var
parser.add_argument(
    '--api-key',
    required=os.getenv('API_KEY') is None, # Required only if env var is not set
    default=os.getenv('API_KEY'),
    help="API Key for the service.\n"
         "Can also be set with the API_KEY environment variable."
)


# --- Parse and use the arguments ---
args = parser.parse_args()

print(f"Username: {args.user}")
print(f"Host:     {args.host}")
print(f"API Key:  {args.api_key}")

```

**How to Run:**

1.  **Using defaults:**
    ```bash
    $ python your_script.py
    Username: admin
    Host:     localhost
    usage: your_script.py [-h] [-u USER] [--host HOST] --api-key API_KEY
    your_script.py: error: the following arguments are required: --api-key
    ```
2.  **Using environment variables:**
    ```bash
    $ export APP_USER=env_user
    $ export APP_HOST=192.168.1.100
    $ export API_KEY=env_secret_key
    $ python your_script.py
    Username: env_user
    Host:     192.168.1.100
    API Key:  env_secret_key
    ```
3.  **Using command-line arguments (overrides env vars):**
    ```bash
    $ export APP_USER=env_user
    $ python your_script.py --user cmd_user --api-key cmd_key
    Username: cmd_user
    Host:     localhost
    API Key:  cmd_key
    ```

**Pros:**
*   Extremely simple and requires no extra code.
*   Very clear and readable for individual arguments.

**Cons:**
*   `os.getenv` always returns a string. If you need a different type (like `int` or `bool`), you have to perform the type conversion manually after parsing.
*   Can be repetitive if you have many arguments.
*   The help message doesn't automatically show the environment variable name unless you add it manually (as shown in the example).

---

### Method 2: The Reusable Approach (Subclassing `ArgumentParser`)

If you use this pattern frequently, creating a custom `ArgumentParser` subclass keeps your code DRY (Don't Repeat Yourself) and makes your argument definitions cleaner.

**How it works:**
You create a new class that inherits from `argparse.ArgumentParser`. You override its `add_argument` method to accept a new `env_var` keyword. This new method will automatically check the environment and set the `default`.

**Example:**

```python
import argparse
import os

class EnvVarArgumentParser(argparse.ArgumentParser):
    """
    An ArgumentParser that automatically looks for environment variables.
    """
    def add_argument(self, *args, **kwargs):
        # Check for a custom 'env_var' keyword
        env_var = kwargs.pop('env_var', None)
        
        # If the env_var is specified, get the default from the environment
        if env_var:
            # You can use a single variable or a list of fallbacks
            env_vars = env_var if isinstance(env_var, list) else [env_var]
            for var in env_vars:
                if var in os.environ:
                    # Set the default to the env var value
                    kwargs['default'] = os.environ[var]
                    break
            
            # Enhance the help string to include the env var
            help_text = kwargs.get('help', '')
            env_var_str = ', '.join(env_vars)
            kwargs['help'] = f"{help_text} (env: {env_var_str})".strip()

        # If 'required' is not set and a default exists, it's not required
        if 'default' in kwargs:
            kwargs.setdefault('required', False)
        
        super().add_argument(*args, **kwargs)

# --- Create the parser using our custom class ---
parser = EnvVarArgumentParser(description="A script with a reusable argument parser.")

# --- Define arguments (much cleaner now!) ---
parser.add_argument('-u', '--user', env_var='APP_USER', default='admin', help="Username.")
parser.add_argument('--port', env_var='APP_PORT', type=int, default=8080, help="Port.")
parser.add_argument('--api-key', env_var=['API_KEY', 'SERVICE_KEY'], required=True, help="API Key.")
parser.add_argument('--enable-feature', action='store_true', help="Enable a feature.")

# --- Parse and use the arguments ---
args = parser.parse_args()

print(f"Username: {args.user}")
print(f"Port:     {args.port}")
print(f"API Key:  {args.api_key}")
print(f"Feature Enabled: {args.enable_feature}")
```

**Pros:**
*   Very clean argument definitions (`parser.add_argument('--user', env_var='APP_USER')`).
*   Reusable across all your projects.
*   The logic is centralized in one place.
*   Automatically handles `type` conversion (e.g., `type=int` works correctly).
*   Can automatically update the help text.

**Cons:**
*   Requires more initial setup code (defining the class).
*   Might be overkill for a very simple script.

---

### Method 3: The Manual Post-Processing Approach

This method involves parsing the arguments as usual and then manually checking for `None` values and replacing them with environment variable values if available.

**How it works:**
1. Define your arguments normally in `argparse`.
2. Call `parser.parse_args()`.
3. After parsing, write explicit `if` statements to check if an argument is still at its default and, if so, try to set it from the environment.

**Example:**

```python
import argparse
import os

parser = argparse.ArgumentParser(description="A script with manual post-processing.")

# Define arguments without any env var logic
parser.add_argument('--user', help="Username for the application.")
parser.add_argument('--host', default='localhost', help="Hostname to connect to.")

args = parser.parse_args()

# --- Post-processing logic ---
# If --user was not provided on the command line, args.user will be None.
if args.user is None:
    args.user = os.getenv('APP_USER', 'admin') # Fallback to env var, then hardcoded

# If --host was not provided, it will be 'localhost'. We can still let an env var override it.
if args.host == 'localhost': # Check against the default
    args.host = os.getenv('APP_HOST', args.host) # Fallback to env var


print(f"Username: {args.user}")
print(f"Host:     {args.host}")

```

**Pros:**
*   Very explicit and easy to follow the logic.
*   Gives you maximum flexibility for complex fallback scenarios (e.g., check env var A, then env var B, then a config file, etc.).

**Cons:**
*   Verbose and can lead to a lot of boilerplate `if` statements.
*   The logic is separated from the argument definition, which can make it harder to maintain.

---

### Recommendation

*   **For most cases:** **Method 1** is perfect. It's simple, Pythonic, and gets the job done with minimal fuss.
*   **For larger applications or shared libraries:** **Method 2** is the superior choice. It promotes clean, reusable, and maintainable code.
*   **For complex configuration logic:** **Method 3** gives you the explicit control you might need, but it should be used sparingly.

## Print Repo Info
```python
print(f"Working Directory: {repo.working_tree_dir}")
print(f"Is Bare Repository: {repo.bare}")
print(f"Active Branch: {repo.active_branch}")
print(f"Latest Commit: {repo.head.commit.hexsha}")
print(f"Commit Message: {repo.head.commit.message}")
print(f"Commit Author: {repo.head.commit.author}")
print(f"Commit Date: {repo.head.commit.authored_datetime}")
print(f"Is Repository Dirty: {repo.is_dirty()}")
print(f"Untracked Files: {repo.untracked_files}")
```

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

## Unused Oracle Tables
```oracle
SELECT table_name
FROM dba_tables
WHERE owner = 'YOUR_SCHEMA'
AND table_name NOT IN (
    SELECT DISTINCT o.object_name
    FROM dba_hist_sql_plan p
    JOIN dba_objects o ON p.object_owner = o.owner AND p.object_name = o.object_name
    WHERE o.object_type = 'TABLE'
    AND p.timestamp > ADD_MONTHS(SYSDATE, -6)
);

```


<!-- Content from Examples2.md -->

## Git assume unchanged note
```bash
git update-index --assume-unchanged <directory>/*
```
```bash
git update-index --no-assume-unchanged <directory>/*
```

## Rsync recursive transfer over ssh
```bash
rsync -avz -e ssh /path/to/local/directory/ user@remote_host:/path/to/remote/directory/
```
```bash
rsync -avz -e ssh --delete --exclude '*.tmp' /home/user/documents/ user@remote_server:/home/user/backup/
```

## COR
Key Points:
Get Operations: Attempt to retrieve from memory cache → Redis → Disk (if Redis is unavailable).
Set Operations: Add to memory cache → Optionally add to Redis.
Disk Handler: Only used for retrieval and not for setting or updating data.
1. Handler Interface
We'll extend the handler interface to include both handle_get and handle_set methods.

```python
from abc import ABC, abstractmethod
from typing import Any, Optional

class Handler(ABC):
    def __init__(self):
        self.next_handler: Optional['Handler'] = None

    def set_next(self, handler: 'Handler') -> 'Handler':
        self.next_handler = handler
        return handler

    @abstractmethod
    def handle_get(self, key: str) -> Any:
        pass

    @abstractmethod
    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        pass

```

```python
import time
from typing import Dict, Tuple, Optional

class MemoryCacheHandler(Handler):
    def __init__(self, default_ttl: int = 300, propagate_set: bool = True):
        super().__init__()
        self.cache: Dict[str, Tuple[Any, float]] = {}
        self.default_ttl = default_ttl
        self.propagate_set = propagate_set  # Determines if set should propagate to next handler

    def handle_get(self, key: str) -> Any:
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
                self.cache[key] = (value, current_time + self.default_ttl)
            return value
        return None

    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        expiry = time.time() + (ttl if ttl is not None else self.default_ttl)
        self.cache[key] = (value, expiry)
        print(f"MemoryCache: Set key '{key}' in cache with TTL={ttl if ttl else self.default_ttl}.")
        if self.propagate_set and self.next_handler:
            self.next_handler.handle_set(key, value, ttl)

```

```python
class RedisHandler(Handler):
    def __init__(self):
        super().__init__()
        self.redis_client = self._get_redis_client()

    def _get_redis_client(self):
        # Stubbed Redis client
        # Replace with actual Redis client initialization
        return None

    def handle_get(self, key: str) -> Any:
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
        try:
            self._redis_set(key, value, ttl)
            print(f"RedisHandler: Set key '{key}' in Redis with TTL={ttl}.")
        except Exception as e:
            print(f"RedisHandler: Error setting key '{key}' in Redis: {e}")
            # Depending on requirements, you might propagate the set even if Redis fails
            # For now, we'll pass silently

    def _redis_get(self, key: str) -> Any:
        # Stub: Replace with actual Redis GET logic
        # Example:
        # return self.redis_client.get(key)
        return None

    def _redis_set(self, key: str, value: Any, ttl: Optional[int] = None):
        # Stub: Replace with actual Redis SET logic
        # Example:
        # self.redis_client.set(key, value, ex=ttl)
        pass

```

```python
import json
import os

class DiskConfigHandler(Handler):
    def __init__(self, file_path: str):
        super().__init__()
        self.file_path = file_path
        self.config_data: Dict[str, Any] = {}
        self.loaded = False

    def handle_get(self, key: str) -> Any:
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
        # DiskConfigHandler does not support setting variables
        print(f"DiskConfigHandler: Set operation ignored for key '{key}'. Disk is read-only.")

    def load_config(self):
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

```

3. Configuration Manager
Manages the chain and provides interfaces for retrieving and setting configuration values.

```python
from typing import Optional

class ConfigurationManager:
    def __init__(self, config_file_path: str, default_ttl: int = 300, propagate_set_to_redis: bool = True):
        # Initialize handlers
        self.memory_cache = MemoryCacheHandler(default_ttl=default_ttl, propagate_set=propagate_set_to_redis)
        self.redis_handler = RedisHandler()
        self.disk_handler = DiskConfigHandler(config_file_path)

        # Set up the chain: Memory -> Redis -> Disk
        self.memory_cache.set_next(self.redis_handler).set_next(self.disk_handler)

    def get_config(self, key: str) -> Any:
        value = self.memory_cache.handle_get(key)
        if value is not None:
            return value
        print(f"ConfigurationManager: Key '{key}' not found in any handler.")
        return None

    def set_config(self, key: str, value: Any, ttl: Optional[int] = None):
        self.memory_cache.handle_set(key, value, ttl)

```

Adding a db handler
```python
class DatabaseHandler(Handler):
    def __init__(self):
        super().__init__()
        # Initialize database connection here

    def handle_get(self, key: str) -> Any:
        print(f"DatabaseHandler: Attempting to retrieve key '{key}' from Database.")
        try:
            value = self._db_get(key)
            if value is not None:
                print(f"DatabaseHandler: Found key '{key}' in Database.")
                return value
        except Exception as e:
            print(f"DatabaseHandler: Error retrieving key '{key}' from Database: {e}")
        # Pass to next handler if exists
        if self.next_handler:
            return self.next_handler.handle_get(key)
        return None

    def handle_set(self, key: str, value: Any, ttl: Optional[int] = None):
        try:
            self._db_set(key, value, ttl)
            print(f"DatabaseHandler: Set key '{key}' in Database with TTL={ttl}.")
        except Exception as e:
            print(f"DatabaseHandler: Error setting key '{key}' in Database: {e}")
            # Decide whether to propagate or handle the error

    def _db_get(self, key: str) -> Any:
        # Stub: Replace with actual database retrieval logic
        return None

    def _db_set(self, key: str, value: Any, ttl: Optional[int] = None):
        # Stub: Replace with actual database set logic
        pass

```

Adding Thread Safety to MemoryCacheHandler
```python
import threading

class MemoryCacheHandler(Handler):
    def __init__(self, default_ttl: int = 300, propagate_set: bool = True):
        super().__init__()
        self.cache: Dict[str, Tuple[Any, float]] = {}
        self.default_ttl = default_ttl
        self.propagate_set = propagate_set
        self.lock = threading.Lock()

    def handle_get(self, key: str) -> Any:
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
        expiry = time.time() + (ttl if ttl is not None else self.default_ttl)
        with self.lock:
            self.cache[key] = (value, expiry)
            print(f"MemoryCache: Set key '{key}' in cache with TTL={ttl if ttl else self.default_ttl}.")
        if self.propagate_set and self.next_handler:
            self.next_handler.handle_set(key, value, ttl)
```

Example usage
```python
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

## PyEqualizer
```python
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Set, Tuple
from fabric import Connection
from pathlib import Path
import logging
import json
from packaging import version
import sys

# Configure logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('package_sync.log'),
        logging.StreamHandler(sys.stdout)
    ]
)
logger = logging.getLogger(__name__)

# Configure console handler to only show INFO and above
console_handler = logging.StreamHandler(sys.stdout)
console_handler.setLevel(logging.INFO)
logger.addHandler(console_handler)

@dataclass
class PackageInfo:
    """Represents package information including version and source."""
    name: str
    version: str
    source_host: Optional[str] = None

    def __lt__(self, other: 'PackageInfo') -> bool:
        """Compare package versions."""
        try:
            return version.parse(self.version) < version.parse(other.version)
        except version.InvalidVersion:
            return False

@dataclass
class HostPackages:
    """Represents package information for a specific host."""
    host: str
    packages: Dict[str, PackageInfo]
    connection_error: Optional[str] = None
    install_errors: List[str] = field(default_factory=list)

class HostManager:
    """Manages SSH connections and command execution on remote hosts."""
    
    def __init__(self, user: str, key_path: str):
        """
        Initialize HostManager.
        
        Args:
            user: SSH username
            key_path: Path to SSH private key
        """
        self.user = user
        self.key_path = Path(key_path)
        if not self.key_path.exists():
            raise FileNotFoundError(f"SSH key not found at {key_path}")

    def get_connection(self, host: str) -> Connection:
        """Create a fabric Connection object for the specified host."""
        return Connection(
            host=host,
            user=self.user,
            connect_kwargs={
                "key_filename": str(self.key_path)
            }
        )

    def get_installed_packages(self, host: str) -> HostPackages:
        """
        Get installed packages from a remote host.
        
        Args:
            host: Hostname to connect to
            
        Returns:
            HostPackages object containing package information
        """
        try:
            with self.get_connection(host) as conn:
                # Source profile and get pip list output
                result = conn.run(
                    "source ~/.profile && pip list --format=json",
                    hide=True
                )
                packages = {}
                for pkg in json.loads(result.stdout):
                    packages[pkg['name']] = PackageInfo(
                        name=pkg['name'],
                        version=pkg['version'],
                        source_host=host
                    )
                return HostPackages(host=host, packages=packages)
        except Exception as e:
            logger.error(f"Error connecting to {host}: {str(e)}")
            return HostPackages(host=host, packages={}, connection_error=str(e))

class PackageManager:
    """Manages package operations and version comparisons."""
    
    def __init__(self, dry_run: bool = False):
        """
        Initialize PackageManager.
        
        Args:
            dry_run: If True, don't actually install packages
        """
        self.dry_run = dry_run

    def create_master_list(self, host_packages: List[HostPackages]) -> Dict[str, PackageInfo]:
        """
        Create master list of packages with highest versions.
        
        Args:
            host_packages: List of HostPackages objects
            
        Returns:
            Dictionary of package names to PackageInfo objects
        """
        master_packages: Dict[str, PackageInfo] = {}
        
        for host_pkg in host_packages:
            for pkg_name, pkg_info in host_pkg.packages.items():
                if pkg_name not in master_packages or pkg_info > master_packages[pkg_name]:
                    master_packages[pkg_name] = pkg_info
        
        return master_packages

    def get_package_differences(
        self,
        host_packages: HostPackages,
        master_packages: Dict[str, PackageInfo]
    ) -> Dict[str, str]:
        """
        Get packages that need to be installed or upgraded.
        
        Args:
            host_packages: HostPackages object for a specific host
            master_packages: Master list of packages
            
        Returns:
            Dictionary of package names to versions that need to be installed/upgraded
        """
        differences = {}
        for pkg_name, master_pkg in master_packages.items():
            if pkg_name not in host_packages.packages:
                differences[pkg_name] = master_pkg.version
            elif host_packages.packages[pkg_name] < master_pkg:
                differences[pkg_name] = master_pkg.version
        return differences

class PackageSynchronizer:
    """Main orchestrator for package synchronization."""
    
    def __init__(
        self,
        hosts: List[str],
        user: str,
        key_path: str,
        dry_run: bool = False
    ):
        """
        Initialize PackageSynchronizer.
        
        Args:
            hosts: List of hostnames
            user: SSH username
            key_path: Path to SSH private key
            dry_run: If True, don't actually install packages
        """
        self.hosts = hosts
        self.host_manager = HostManager(user, key_path)
        self.package_manager = PackageManager(dry_run)
        self.dry_run = dry_run

    def collect_package_info(self) -> Tuple[Dict[str, PackageInfo], List[HostPackages]]:
        """
        Collect package information from all hosts.
        
        Returns:
            Tuple of (master package list, list of host package information)
        """
        host_packages = []
        for host in self.hosts:
            logger.info(f"Collecting package information from {host}")
            host_pkg = self.host_manager.get_installed_packages(host)
            host_packages.append(host_pkg)

        master_packages = self.package_manager.create_master_list(host_packages)
        return master_packages, host_packages

    def synchronize_packages(
        self,
        master_packages: Dict[str, PackageInfo],
        host_packages: List[HostPackages]
    ) -> None:
        """
        Synchronize packages across all hosts.
        
        Args:
            master_packages: Master list of packages
            host_packages: List of host package information
        """
        for host_pkg in host_packages:
            if host_pkg.connection_error:
                logger.error(f"Skipping {host_pkg.host} due to connection error")
                continue

            differences = self.package_manager.get_package_differences(
                host_pkg, master_packages
            )
            
            if not differences:
                logger.info(f"{host_pkg.host} is up to date")
                continue

            logger.info(f"Updating {len(differences)} packages on {host_pkg.host}")
            
            try:
                with self.host_manager.get_connection(host_pkg.host) as conn:
                    for pkg_name, pkg_version in differences.items():
                        cmd = f"source ~/.profile && pip install {pkg_name}=={pkg_version}"
                        if self.dry_run:
                            logger.info(f"Would run: {cmd}")
                        else:
                            try:
                                conn.run(cmd, hide=True)
                                logger.info(f"Installed {pkg_name}=={pkg_version}")
                            except Exception as e:
                                error_msg = f"Failed to install {pkg_name}: {str(e)}"
                                logger.error(error_msg)
                                host_pkg.install_errors.append(error_msg)
            except Exception as e:
                logger.error(f"Error connecting to {host_pkg.host}: {str(e)}")

    def print_master_list(self, master_packages: Dict[str, PackageInfo]) -> None:
        """Print master package list in a human-readable format."""
        logger.info("\nMaster Package List:")
        logger.info("-" * 80)
        logger.info(f"{'Package':<30} {'Version':<15} {'Source Host':<20}")
        logger.info("-" * 80)
        
        for pkg_name, pkg_info in sorted(master_packages.items()):
            logger.info(
                f"{pkg_name:<30} {pkg_info.version:<15} {pkg_info.source_host:<20}"
            )

    def print_summary(self, host_packages: List[HostPackages]) -> None:
        """Print summary of errors and status."""
        logger.info("\nExecution Summary:")
        logger.info("-" * 80)
        
        for host_pkg in host_packages:
            if host_pkg.connection_error:
                logger.error(f"{host_pkg.host}: Connection Error - {host_pkg.connection_error}")
            elif host_pkg.install_errors:
                logger.error(f"{host_pkg.host}: {len(host_pkg.install_errors)} installation errors")
                for error in host_pkg.install_errors:
                    logger.error(f"  - {error}")
            else:
                logger.info(f"{host_pkg.host}: Success")

def main():
    """Main entry point for package synchronization."""
    # Configuration
    HOSTS = [
        "host1.example.com",
        "host2.example.com",
        "host3.example.com"
    ]
    SSH_USER = "username"
    SSH_KEY_PATH = "/path/to/private/key"
    
    # Create synchronizer
    synchronizer = PackageSynchronizer(
        hosts=HOSTS,
        user=SSH_USER,
        key_path=SSH_KEY_PATH,
        dry_run=True  # Set to False to actually install packages
    )
    
    # Collect package information
    master_packages, host_packages = synchronizer.collect_package_info()
    
    # Print master list
    synchronizer.print_master_list(master_packages)
    
    # Synchronize packages
    synchronizer.synchronize_packages(master_packages, host_packages)
    
    # Print summary
    synchronizer.print_summary(host_packages)

if __name__ == "__main__":
    main()
    

```

## Simple pip compare
```python
#!/usr/bin/env python3
from typing import Set, Tuple
import subprocess
import argparse
import sys


def parse_requirements(filename: str) -> Set[str]:
    """Parse a pip freeze/list output file and return package names.

    Args:
        filename: Path to the file containing pip package list

    Returns:
        Set of package names from the file

    Raises:
        FileNotFoundError: If the input file doesn't exist
        ValueError: If the file format is invalid
    """
    packages = set()
    try:
        with open(filename, 'r') as f:
            for line in f:
                line = line.strip()
                if not line or line.startswith('#'):
                    continue
                # Handle pip freeze format (package==version)
                if '==' in line:
                    packages.add(line.split('==')[0].lower())
                # Handle pip list format (package    version)
                else:
                    packages.add(line.split()[0].lower())
        return packages
    except FileNotFoundError:
        raise FileNotFoundError(f"Reference file {filename} not found")
    except Exception as e:
        raise ValueError(f"Error parsing reference file: {str(e)}")


def get_installed_packages() -> Set[str]:
    """Get the set of currently installed Python packages.

    Returns:
        Set of installed package names

    Raises:
        RuntimeError: If pip command fails
    """
    try:
        result = subprocess.run(['pip', 'list'], 
                              capture_output=True, 
                              text=True, 
                              check=True)
        packages = set()
        # Skip the header lines from pip list output
        for line in result.stdout.split('\n')[2:]:
            if line.strip():
                packages.add(line.split()[0].lower())
        return packages
    except subprocess.CalledProcessError as e:
        raise RuntimeError(f"Failed to get installed packages: {str(e)}")


def find_missing_packages(reference: Set[str], installed: Set[str]) -> Set[str]:
    """Find packages that are in the reference set but not installed.

    Args:
        reference: Set of package names from reference file
        installed: Set of currently installed package names

    Returns:
        Set of package names that are missing from current installation
    """
    return reference - installed


def main() -> None:
    """Main function to compare package lists and display missing packages."""
    parser = argparse.ArgumentParser(
        description='Compare installed Python packages with a reference list')
    parser.add_argument('reference_file', 
                       help='File containing reference package list')
    parser.add_argument('--quiet', '-q', 
                       action='store_true',
                       help='Only output missing package names')

    args = parser.parse_args()

    try:
        reference_packages = parse_requirements(args.reference_file)
        installed_packages = get_installed_packages()
        missing_packages = find_missing_packages(reference_packages, 
                                               installed_packages)

        if missing_packages:
            if not args.quiet:
                print("The following packages are missing from this host:")
            for package in sorted(missing_packages):
                print(package)
            sys.exit(1)
        else:
            if not args.quiet:
                print("All packages from the reference file are installed")
            sys.exit(0)

    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(2)


if __name__ == '__main__':
    main()
```

## Get Logger Details
```python
import logging

def print_logger_details():
    # Get the root logger
    root_logger = logging.getLogger()
    
    # Print root logger details
    print("Root Logger Details:")
    print_logger_info(root_logger)
    
    # Iterate through all existing loggers
    print("\nAll Existing Loggers:")
    for name in logging.Logger.manager.loggerDict:
        logger = logging.getLogger(name)
        print(f"\nLogger Name: {name}")
        print_logger_info(logger)

def print_logger_info(logger):
    # Check if logger has handlers
    if logger.handlers:
        print("  Handlers:")
        for i, handler in enumerate(logger.handlers, 1):
            print(f"    Handler {i}:")
            print(f"      Level: {logging.getLevelName(handler.level)}")
            
            # Print formatter details if exists
            if handler.formatter:
                print(f"      Formatter: {handler.formatter._fmt}")
            else:
                print("      No formatter set")
    else:
        print("  No handlers configured")
    
    # Print logger's effective level
    print(f"  Effective Level: {logging.getLevelName(logger.level)}")

# Configure some example loggers to demonstrate
logging.basicConfig(level=logging.DEBUG)
logging.getLogger('custom1').setLevel(logging.INFO)
logging.getLogger('custom2').addHandler(logging.StreamHandler())

# Call the function to print logger details
print_logger_details()

```


<!-- Content from Examples3.md -->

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




<!-- Content from Examples4.md -->

## Fabric get multi
```python
from fabric import Connection
from fabric.transfer import Transfer
import os
from pathlib import Path

def download_remote_files(
    host, 
    username, 
    remote_dir, 
    local_dir, 
    key_filename=None, 
    password=None
):
    """
    Download all files from a remote directory to a local directory
    
    :param host: Remote host address
    :param username: SSH username
    :param remote_dir: Path to remote directory
    :param local_dir: Local destination directory
    :param key_filename: Path to SSH private key (optional)
    :param password: SSH password (optional)
    """
    # Ensure local directory exists
    Path(local_dir).mkdir(parents=True, exist_ok=True)
    
    try:
        # Establish SSH connection
        conn = Connection(
            host=host, 
            user=username, 
            connect_kwargs={
                'key_filename': key_filename,
                'password': password
            }
        )
        
        # Create transfer object
        transfer = Transfer(conn)
        
        # List remote files
        result = conn.run(f'ls {remote_dir}', hide=True)
        remote_files = result.stdout.strip().split('\n')
        
        # Download each file
        for remote_file in remote_files:
            remote_path = os.path.join(remote_dir, remote_file)
            local_path = os.path.join(local_dir, remote_file)
            
            try:
                # Download file
                transfer.get(remote_path, local_path)
                print(f"Downloaded: {remote_file}")
            
            except Exception as file_error:
                print(f"Error downloading {remote_file}: {file_error}")
        
        # Close the connection
        conn.close()
    
    except Exception as conn_error:
        print(f"Connection error: {conn_error}")

# Example usage with different connection methods
def main():
    # Method 1: SSH Key Authentication
    download_remote_files(
        host='example.com',
        username='myuser',
        remote_dir='/path/to/remote/directory',
        local_dir='./downloaded_files',
        key_filename='/path/to/private/key'
    )
    
    # Method 2: Password Authentication
    download_remote_files(
        host='another-example.com',
        username='myuser',
        remote_dir='/path/to/remote/directory',
        local_dir='./downloaded_files',
        password='my_ssh_password'
    )

# Alternative approach with more advanced filtering
def download_with_filtering(
    host, 
    username, 
    remote_dir, 
    local_dir, 
    file_filter=None,
    key_filename=None
):
    """
    Download remote files with optional filtering
    
    :param file_filter: Function to filter files (optional)
    """
    conn = Connection(
        host=host, 
        user=username, 
        connect_kwargs={'key_filename': key_filename}
    )
    transfer = Transfer(conn)
    
    # Get list of remote files
    result = conn.run(f'ls {remote_dir}', hide=True)
    remote_files = result.stdout.strip().split('\n')
    
    # Apply optional filtering
    if file_filter:
        remote_files = [f for f in remote_files if file_filter(f)]
    
    # Download filtered files
    for remote_file in remote_files:
        remote_path = os.path.join(remote_dir, remote_file)
        local_path = os.path.join(local_dir, remote_file)
        
        transfer.get(remote_path, local_path)
        print(f"Downloaded: {remote_file}")
    
    conn.close()

# Example with filtering
def example_with_filter():
    # Download only .log files
    download_with_filtering(
        host='example.com',
        username='myuser',
        remote_dir='/var/log',
        local_dir='./log_backup',
        file_filter=lambda f: f.endswith('.log')
    )

if __name__ == '__main__':
    main()
```

## Main and Network
```python
import pytest
from unittest.mock import Mock, patch, call
from pathlib import Path
from redis import Redis, ConnectionError, RedisError

class TestRedisConnections:
    """
    Test suite for Redis connection functionality.
    
    Tests the complete Redis connection strategy including socket connections,
    network connections, and the main connection orchestrator.
    """
    
    @pytest.fixture
    def mock_config(self):
        """
        Fixture providing a mock configuration object with default Redis settings.
        
        Returns:
            Mock: Configured mock object with get method returning predefined values
        """
        config = Mock()
        config.get.side_effect = {
            'redis_uport': '/tmp/redis.sock',
            'redis_port': 6379,
            'redis_default_db': 0,
            'redis_cred': 'password123',
            'redis_server': 'localhost'
        }.get
        config.this_host = Mock()
        config.this_host.get.return_value = 'localhost'
        config.this_host.name = 'localhost'
        return config

    @pytest.fixture
    def mock_logger(self):
        """
        Fixture providing a mock logger instance.
        
        Returns:
            Mock: Logger mock with debug, warning, and error methods
        """
        return Mock(debug=Mock(), warning=Mock(), error=Mock())

    class TestNetworkRedisConnection:
        """Tests for the network-specific Redis connection function."""
        
        @pytest.mark.parametrize('host,port,db,cred', [
            ('localhost', 6379, 0, None),
            ('redis.example.com', 6380, 1, 'secret'),
            ('127.0.0.1', None, None, None),
        ])
        def test_successful_network_connection(self, mock_config, mock_logger, host, port, db, cred):
            """
            Test successful network connections with various parameter combinations.
            
            Args:
                mock_config: Fixture providing mock configuration
                mock_logger: Fixture providing mock logger
                host: Redis host to connect to
                port: Redis port number
                db: Redis database number
                cred: Redis credentials
            """
            with patch('redis.Redis') as mock_redis:
                mock_redis.return_value = Mock(spec=Redis)
                result = _get_network_redis_connection(
                    redis_host_name=host,
                    redis_port=port,
                    redis_db=db,
                    redis_cred=cred,
                    config=mock_config
                )
                
                assert result is not None
                mock_redis.assert_called_once()
                call_args = mock_redis.call_args.kwargs
                assert call_args['host'] == host
                if port:
                    assert call_args['port'] == port
                if db is not None:
                    assert call_args['db'] == db
                if cred:
                    assert call_args['password'] == cred

        def test_network_connection_failure(self, mock_config, mock_logger):
            """Test handling of network connection failures."""
            with patch('redis.Redis') as mock_redis:
                mock_redis.side_effect = ConnectionError("Network error")
                
                with pytest.raises(ConnectionError):
                    _get_network_redis_connection(
                        redis_host_name='localhost',
                        config=mock_config
                    )
                
                assert mock_logger.error.called

    class TestMainRedisConnection:
        """Tests for the main Redis connection orchestrator."""
        
        def test_successful_socket_connection(self, mock_config):
            """Test successful connection via Unix socket."""
            with patch('redis.Redis') as mock_redis:
                mock_redis_instance = Mock(spec=Redis)
                mock_redis.return_value = mock_redis_instance
                
                with patch('pathlib.Path.exists', return_value=True):
                    result = get_redis_connection(config=mock_config)
                    
                    assert result == mock_redis_instance
                    mock_redis.assert_called_once()

        def test_fallback_to_network(self, mock_config):
            """Test fallback to network connection when socket connection fails."""
            with patch('pathlib.Path.exists', return_value=False), \
                 patch('redis.Redis') as mock_redis:
                
                # First call fails (socket), second succeeds (network)
                mock_redis.side_effect = [ConnectionError, Mock(spec=Redis)]
                
                result = get_redis_connection(config=mock_config)
                
                assert result is not None
                assert mock_redis.call_count == 2

        @pytest.mark.parametrize('host_match', [True, False])
        def test_host_name_matching(self, mock_config, host_match):
            """Test behavior when hostname matches or doesn't match config."""
            mock_config.this_host.name = 'localhost' if host_match else 'different'
            
            with patch('redis.Redis') as mock_redis:
                mock_redis.return_value = Mock(spec=Redis)
                
                result = get_redis_connection(
                    redis_host_name='localhost',
                    config=mock_config
                )
                
                if host_match:
                    # Should try socket first
                    assert mock_redis.call_count >= 1
                else:
                    # Should go straight to network
                    mock_redis.assert_called_once()

        def test_complete_connection_failure(self, mock_config):
            """Test behavior when both socket and network connections fail."""
            with patch('redis.Redis') as mock_redis:
                mock_redis.side_effect = ConnectionError("Connection failed")
                
                result = get_redis_connection(config=mock_config)
                assert result is None

        def test_custom_parameters_propagation(self, mock_config):
            """Test that custom parameters are correctly propagated to both connection attempts."""
            custom_params = {
                'redis_host_name': 'custom.host',
                'redis_port': 6380,
                'redis_db': 2,
                'redis_cred': 'secret123',
                'redis_upath': '/custom/redis.sock'
            }
            
            with patch('redis.Redis') as mock_redis:
                mock_redis.side_effect = [ConnectionError, Mock(spec=Redis)]
                
                result = get_redis_connection(config=mock_config, **custom_params)
                
                assert result is not None
                # Verify parameters were passed to network connection
                network_call = mock_redis.call_args_list[-1]
                assert network_call.kwargs['host'] == custom_params['redis_host_name']
                assert network_call.kwargs['port'] == custom_params['redis_port']
                assert network_call.kwargs['db'] == custom_params['redis_db']
                assert network_call.kwargs['password'] == custom_params['redis_cred']
```

## Socket Connection
```python
import pytest
from unittest.mock import Mock, patch, MagicMock
from pathlib import Path
from redis import Redis, ConnectionError, RedisError

class TestRedisSocketConnection:
    """
    Test suite for Redis socket connection functionality.
    
    Tests various scenarios for establishing Redis connections through Unix sockets,
    including success cases, failure cases, and configuration variations.
    """
    
    @pytest.fixture
    def mock_config(self):
        """
        Fixture providing a mock configuration object with default Redis settings.
        
        Returns:
            Mock: Configured mock object with get method returning predefined values
        """
        config = Mock()
        config.get.side_effect = {
            'redis_uport': '/tmp/redis.sock',
            'redis_default_db': 0,
            'redis_cred': 'password123'
        }.get
        return config

    @pytest.fixture
    def mock_logger(self):
        """
        Fixture providing a mock logger instance.
        
        Returns:
            Mock: Logger mock with debug and warning methods
        """
        return Mock(debug=Mock(), warning=Mock())

    @pytest.mark.parametrize('socket_exists', [True, False])
    def test_socket_path_existence(self, mock_config, mock_logger, socket_exists):
        """
        Test behavior when socket path exists or doesn't exist.
        
        Args:
            mock_config: Fixture providing mock configuration
            mock_logger: Fixture providing mock logger
            socket_exists: Parameter indicating if socket should exist
        """
        with patch('pathlib.Path.exists', return_value=socket_exists), \
             patch('redis.Redis') as mock_redis:
            
            if socket_exists:
                mock_redis.return_value = Mock(spec=Redis)
                result = _get_socket_connection(config=mock_config)
                assert result is not None
            else:
                result = _get_socket_connection(config=mock_config)
                assert result is None

    @pytest.mark.parametrize('exception', [ConnectionError, RedisError])
    def test_connection_exceptions(self, mock_config, mock_logger, exception):
        """
        Test handling of various Redis connection exceptions.
        
        Args:
            mock_config: Fixture providing mock configuration
            mock_logger: Fixture providing mock logger
            exception: Parameter specifying which exception to test
        """
        with patch('pathlib.Path.exists', return_value=True), \
             patch('redis.Redis') as mock_redis:
            
            mock_redis.side_effect = exception('Connection failed')
            result = _get_socket_connection(config=mock_config)
            
            assert result is None
            assert mock_logger.warning.called

    def test_custom_connection_parameters(self, mock_config, mock_logger):
        """
        Test connection with custom Redis database and credentials.
        
        Args:
            mock_config: Fixture providing mock configuration
            mock_logger: Fixture providing mock logger
        """
        custom_db = 5
        custom_cred = "custom_password"
        
        with patch('pathlib.Path.exists', return_value=True), \
             patch('redis.Redis') as mock_redis:
            
            mock_redis.return_value = Mock(spec=Redis)
            result = _get_socket_connection(
                config=mock_config,
                redis_db=custom_db,
                redis_cred=custom_cred
            )
            
            mock_redis.assert_called_once()
            call_kwargs = mock_redis.call_args.kwargs
            assert call_kwargs['db'] == custom_db
            assert call_kwargs['password'] == custom_cred
            assert result is not None

    def test_config_override_precedence(self, mock_config, mock_logger):
        """
        Test that explicitly passed parameters override configuration values.
        
        Args:
            mock_config: Fixture providing mock configuration
            mock_logger: Fixture providing mock logger
        """
        explicit_path = '/custom/redis.sock'
        
        with patch('pathlib.Path.exists', return_value=True), \
             patch('redis.Redis') as mock_redis:
            
            _get_socket_connection(
                upath=explicit_path,
                config=mock_config
            )
            
            mock_redis.assert_called_once()
            assert mock_redis.call_args.kwargs['unix_socket'] == explicit_path
```

<!-- Content from Examples6.md -->

## Simpler Line Processor
```python
class LineProcessor:
    def __init__(self, lines):
        self.lines = lines
        self.stack = []

    def process_line(self):
        if self.lines:
            line = self.lines.pop(0)
            self.stack.append(line)
            return line
        else:
            return None

    def go_back(self, num_lines):
        for _ in range(num_lines):
            if self.stack:
                line = self.stack.pop()
                self.lines.insert(0, line)

    def reset(self):
        while self.stack:
            line = self.stack.pop()
            self.lines.insert(0, line)

# Example usage:
lines = ["Line 1", "Line 2", "Line 3", "Line 4", "Line 5"]
processor = LineProcessor(lines)

# Process lines
while True:
    line = processor.process_line()
    if line is None:
        break
    print(line)

    # Go back 2 lines
    if len(processor.stack) == 4:
        processor.go_back(2)
        print("Going back 2 lines...")

    # Reset the processor
    if len(processor.stack) == 2:
        processor.reset()
        print("Resetting the processor...")

```

## Line Processor with history navigation
```python
from typing import List, Optional, Iterator
from collections import deque
from dataclasses import dataclass

@dataclass
class LinePosition:
    """Represents a position in the line processing sequence.
    
    Attributes:
        line_number: The current line number (0-based)
        content: The content of the current line
    """
    line_number: int
    content: str

class LineProcessor:
    """A text line processor with history navigation capabilities.
    
    This processor maintains a history of processed lines and allows backwards
    navigation while processing. This is useful for scenarios where context
    from previous lines is needed, such as log analysis or text parsing where
    multi-line patterns need to be matched.
    
    Attributes:
        _lines: The complete list of lines to process
        _current_pos: Current position in the line sequence (0-based)
        _history: Deque containing the processing history
        _history_size: Maximum size of the history buffer
    """
    
    def __init__(self, lines: List[str], history_size: Optional[int] = None) -> None:
        """Initialize the LineProcessor.
        
        Args:
            lines: List of text lines to process
            history_size: Maximum number of historical lines to maintain.
                If None, will keep all history.
        
        Raises:
            ValueError: If history_size is negative
        """
        if history_size is not None and history_size < 0:
            raise ValueError("History size must be non-negative")
            
        self._lines = lines
        self._current_pos = -1  # Start before first line
        self._history_size = history_size
        self._history: deque[LinePosition] = deque(
            maxlen=history_size if history_size else None
        )

    def current_position(self) -> Optional[LinePosition]:
        """Get the current line position.
        
        Returns:
            LinePosition object if within valid lines, None if at start or end
        """
        if 0 <= self._current_pos < len(self._lines):
            return LinePosition(self._current_pos, self._lines[self._current_pos])
        return None

    def move_back(self, steps: int = 1) -> Optional[LinePosition]:
        """Move backwards in the processing history.
        
        Args:
            steps: Number of steps to move back
            
        Returns:
            New line position after moving back, or None if at start
            
        Raises:
            ValueError: If steps is negative
            ValueError: If attempting to move back more steps than available in history
        """
        if steps < 0:
            raise ValueError("Steps must be non-negative")
            
        if steps > len(self._history):
            raise ValueError(
                f"Cannot move back {steps} steps, only {len(self._history)} "
                "positions in history"
            )
            
        for _ in range(steps):
            if self._history:
                self._current_pos = self._history.pop().line_number - 1
                
        return self.next_line()

    def next_line(self) -> Optional[LinePosition]:
        """Move to and return the next line in the sequence.
        
        Returns:
            LinePosition object for the next line, or None if at end
        """
        self._current_pos += 1
        current = self.current_position()
        
        if current:
            self._history.append(current)
            
        return current

    def __iter__(self) -> Iterator[LinePosition]:
        """Create an iterator over the lines.
        
        Returns:
            Iterator yielding LinePosition objects
        """
        while True:
            current = self.next_line()
            if not current:
                break
            yield current


# Example usage
def process_text() -> None:
    """Example showing how to use the LineProcessor."""
    text = [
        "Line 1: Start of text",
        "Line 2: Some content",
        "Line 3: FLAG - Important",
        "Line 4: Related to flag",
        "Line 5: More content",
    ]
    
    processor = LineProcessor(text, history_size=10)
    
    # Normal iteration
    print("Normal processing:")
    for pos in processor:
        print(f"Processing {pos.line_number}: {pos.content}")
        
        # Example: When we see a flag, go back one line for context
        if "FLAG" in pos.content:
            print("\nFound flag, getting previous line context...")
            prev_pos = processor.move_back(1)
            if prev_pos:
                print(f"Previous line was: {prev_pos.content}")
                
            # Continue processing from the flag line
            print("Continuing from flag line...\n")
            

if __name__ == "__main__":
    process_text()

```

## remote_utils
```python
# file: remote_host_operations.py

import paramiko
from pathlib import Path
import logging
from typing import Union, List

# Configure logging
logging.basicConfig(level=logging.INFO, format="%(asctime)s - %(levelname)s - %(message)s")

class RemoteHostManager:
    def __init__(self, host: str, user: str, key: Union[str, bytes, Path]):
        """
        Initialize the RemoteHostManager with host, user, and key.

        Args:
            host (str): Remote host address.
            user (str): Remote user.
            key (Union[str, bytes, Path]): RSA private key, key file path, or key as bytes.
        """
        self.host = host
        self.user = user
        self.key = self._load_key(key)
        self.ssh_client = None
        self.sftp_client = None

    def _load_key(self, key: Union[str, bytes, Path]) -> paramiko.RSAKey:
        """Load the RSA key from the provided input."""
        try:
            if isinstance(key, bytes):
                return paramiko.RSAKey.from_private_key_file(io.BytesIO(key))
            elif isinstance(key, Path) or (isinstance(key, str) and Path(key).exists()):
                with open(key, 'r') as key_file:
                    return paramiko.RSAKey.from_private_key(key_file)
            elif isinstance(key, str):
                return paramiko.RSAKey.from_private_key(io.StringIO(key))
            else:
                raise ValueError("Invalid key format provided.")
        except Exception as e:
            logging.error(f"Failed to load RSA key: {e}")
            raise

    def connect(self):
        """Establish an SSH connection to the remote host."""
        try:
            self.ssh_client = paramiko.SSHClient()
            self.ssh_client.set_missing_host_key_policy(paramiko.AutoAddPolicy())
            self.ssh_client.connect(
                hostname=self.host,
                username=self.user,
                pkey=self.key
            )
            self.sftp_client = self.ssh_client.open_sftp()
            logging.info(f"Connected to {self.host} as {self.user}")
        except Exception as e:
            logging.error(f"Failed to connect to {self.host}: {e}")
            raise

    def disconnect(self):
        """Close the SSH and SFTP connections."""
        try:
            if self.sftp_client:
                self.sftp_client.close()
            if self.ssh_client:
                self.ssh_client.close()
            logging.info("Disconnected from remote host.")
        except Exception as e:
            logging.error(f"Failed to disconnect: {e}")

    def execute_command(self, command: str) -> str:
        """
        Execute a command on the remote host.

        Args:
            command (str): The command to execute.

        Returns:
            str: Output of the command.
        """
        try:
            stdin, stdout, stderr = self.ssh_client.exec_command(command)
            stdout_result = stdout.read().decode()
            stderr_result = stderr.read().decode()
            if stderr_result:
                logging.error(f"Command error: {stderr_result}")
            logging.info(f"Executed command: {command}")
            return stdout_result
        except Exception as e:
            logging.error(f"Failed to execute command '{command}': {e}")
            raise

    def transfer_file_to_remote(self, local_path: str, remote_path: str):
        """Transfer a file to the remote host."""
        try:
            self.sftp_client.put(local_path, remote_path)
            logging.info(f"Transferred {local_path} to {remote_path}")
        except Exception as e:
            logging.error(f"Failed to transfer file to remote: {e}")
            raise

    def transfer_file_from_remote(self, remote_path: str, local_path: str):
        """Transfer a file from the remote host."""
        try:
            self.sftp_client.get(remote_path, local_path)
            logging.info(f"Transferred {remote_path} to {local_path}")
        except Exception as e:
            logging.error(f"Failed to transfer file from remote: {e}")
            raise

    def batch_transfer_files(self, file_pairs: List[tuple], direction: str = "to_remote"):
        """
        Perform batch file transfers.

        Args:
            file_pairs (List[tuple]): List of tuples containing (local_path, remote_path).
            direction (str): Direction of transfer, either "to_remote" or "from_remote".
        """
        try:
            for local_path, remote_path in file_pairs:
                if direction == "to_remote":
                    self.transfer_file_to_remote(local_path, remote_path)
                elif direction == "from_remote":
                    self.transfer_file_from_remote(remote_path, local_path)
                else:
                    logging.error("Invalid direction specified for batch transfer.")
                    raise ValueError("Invalid direction specified for batch transfer.")
        except Exception as e:
            logging.error(f"Batch file transfer failed: {e}")
            raise

    def batch_execute_commands(self, commands: List[str]) -> List[str]:
        """
        Execute a batch of commands on the remote host.

        Args:
            commands (List[str]): List of commands to execute.

        Returns:
            List[str]: Outputs of the commands.
        """
        results = []
        try:
            for command in commands:
                results.append(self.execute_command(command))
            return results
        except Exception as e:
            logging.error(f"Batch command execution failed: {e}")
            raise

```

## RU Tests
```python
# file: test_remote_host_manager.py

import pytest
from unittest.mock import patch, MagicMock, call
from pathlib import Path
from remote_host_operations import RemoteHostManager
import logging

MOCK_HOST = "example.com"
MOCK_USER = "testuser"
MOCK_KEY = "fake_key_content"

@pytest.fixture
def mock_rsa_key():
    with patch("paramiko.RSAKey") as mock_key:
        yield mock_key

@pytest.fixture
def mock_ssh_client():
    with patch("paramiko.SSHClient") as mock_client:
        yield mock_client

@pytest.fixture
def mock_remote_host_manager(mock_rsa_key, mock_ssh_client):
    manager = RemoteHostManager(MOCK_HOST, MOCK_USER, MOCK_KEY)
    manager.ssh_client = MagicMock()
    manager.sftp_client = MagicMock()
    return manager

@pytest.fixture
def mock_logging():
    with patch("logging.info") as mock_info, patch("logging.error") as mock_error:
        yield mock_info, mock_error

class TestEdgeCases:
    def test_invalid_key_format(self, mock_rsa_key):
        with pytest.raises(ValueError, match="Invalid key format provided."):
            RemoteHostManager(MOCK_HOST, MOCK_USER, key=12345)

    def test_unreachable_host(self, mock_ssh_client, mock_remote_host_manager, mock_logging):
        mock_ssh_client.return_value.connect.side_effect = Exception("Host unreachable")
        with pytest.raises(Exception, match="Host unreachable"):
            mock_remote_host_manager.connect()

        _, mock_error = mock_logging
        mock_error.assert_called_with(f"Failed to connect to {MOCK_HOST}: Host unreachable")

    def test_permission_denied_on_command(self, mock_remote_host_manager, mock_logging):
        command = "restricted_command"
        mock_stdout = MagicMock()
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b"Permission denied"
        mock_remote_host_manager.ssh_client.exec_command.return_value = (None, mock_stdout, mock_stderr)

        result = mock_remote_host_manager.execute_command(command)

        assert result == ""
        _, mock_error = mock_logging
        mock_error.assert_called_with("Command error: Permission denied")

    def test_file_not_found_during_transfer(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.sftp_client.put.side_effect = FileNotFoundError("File not found")
        with pytest.raises(FileNotFoundError, match="File not found"):
            mock_remote_host_manager.transfer_file_to_remote("/nonexistent/local/file", "/remote/file")

        _, mock_error = mock_logging
        mock_error.assert_called_with("Failed to transfer file to remote: File not found")

    def test_batch_transfer_with_invalid_direction(self, mock_remote_host_manager, mock_logging):
        file_pairs = [("/local/file1", "/remote/file1")]
        with pytest.raises(ValueError, match="Invalid direction specified for batch transfer."):
            mock_remote_host_manager.batch_transfer_files(file_pairs, direction="invalid_direction")

        _, mock_error = mock_logging
        mock_error.assert_called_with("Invalid direction specified for batch transfer.")

class TestLogging:
    def test_successful_connection_logging(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.connect()
        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Connected to {MOCK_HOST} as {MOCK_USER}")

    def test_successful_disconnection_logging(self, mock_remote_host_manager, mock_logging):
        mock_remote_host_manager.disconnect()
        mock_info, _ = mock_logging
        mock_info.assert_called_with("Disconnected from remote host.")

    def test_command_execution_logging(self, mock_remote_host_manager, mock_logging):
        command = "ls"
        mock_stdout = MagicMock()
        mock_stdout.read.return_value = b"file1\nfile2\n"
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b""
        mock_remote_host_manager.ssh_client.exec_command.return_value = (None, mock_stdout, mock_stderr)

        mock_remote_host_manager.execute_command(command)

        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Executed command: {command}")

    def test_file_transfer_logging(self, mock_remote_host_manager, mock_logging):
        local_path = "/local/file"
        remote_path = "/remote/file"
        mock_remote_host_manager.transfer_file_to_remote(local_path, remote_path)

        mock_info, _ = mock_logging
        mock_info.assert_called_with(f"Transferred {local_path} to {remote_path}")

    def test_batch_command_execution_logging(self, mock_remote_host_manager, mock_logging):
        commands = ["ls", "pwd"]
        mock_stdout = MagicMock()
        mock_stdout.read.side_effect = [b"file1\nfile2\n", b"/home/testuser\n"]
        mock_stderr = MagicMock()
        mock_stderr.read.return_value = b""

        mock_remote_host_manager.ssh_client.exec_command.side_effect = [
            (None, mock_stdout, mock_stderr),
            (None, mock_stdout, mock_stderr),
        ]

        mock_remote_host_manager.batch_execute_commands(commands)

        mock_info, _ = mock_logging
        calls = [call("Executed command: ls"), call("Executed command: pwd")]
        mock_info.assert_has_calls(calls, any_order=True)

```

## Is file modified after
```python
from pathlib import Path
import datetime
import time

def is_file_modified_after_timestamp(file_path, comparison_timestamp):
    """
    Check if a file's modification time is later than a given timestamp using pathlib.
    
    Args:
    file_path (Path or str): Path to the file
    comparison_timestamp (float or datetime): Timestamp to compare against
    
    Returns:
    bool: True if file is modified after the timestamp, False otherwise
    """
    # Convert to Path object if it's not already one
    path = Path(file_path)
    
    # Get the file's modification time using Path method
    file_mtime = path.stat().st_mtime
    
    # If comparison_timestamp is a datetime, convert it to timestamp
    if isinstance(comparison_timestamp, datetime.datetime):
        comparison_timestamp = comparison_timestamp.timestamp()
    
    # Compare modification time with the timestamp
    return file_mtime > comparison_timestamp
```
## Test is modified after
```python
@pytest.fixture
def temp_file():
    """
    Fixture to create a temporary file for testing
    """
    with tempfile.NamedTemporaryFile(delete=False) as temp:
        temp.write(b"Test content")
        temp.flush()
        yield temp.name
    
    # Cleanup
    try:
        os.unlink(temp.name)
    except:
        pass

@pytest.fixture
def older_timestamp():
    """
    Fixture to provide a timestamp from the past
    """
    return time.time() - 3600  # 1 hour ago

@pytest.fixture
def future_timestamp():
    """
    Fixture to provide a timestamp in the future
    """
    return time.time() + 3600  # 1 hour from now

def test_file_modified_after_past_timestamp(temp_file, older_timestamp):
    """
    Test that the file is considered modified when comparing against an older timestamp
    """
    assert is_file_modified_after_timestamp(temp_file, older_timestamp) == True

def test_file_modified_after_future_timestamp(temp_file, future_timestamp):
    """
    Test that the file is not considered modified when comparing against a future timestamp
    """
    assert is_file_modified_after_timestamp(temp_file, future_timestamp) == False

@pytest.mark.parametrize("timestamp_type", [
    "float",
    "datetime",
])
def test_different_timestamp_types(temp_file, timestamp_type):
    """
    Test the function works with different timestamp input types
    """
    if timestamp_type == "float":
        comparison_timestamp = time.time() - 3600
    else:
        comparison_timestamp = datetime.datetime.now() - datetime.timedelta(hours=1)
    
    assert is_file_modified_after_timestamp(temp_file, comparison_timestamp) == True

def test_modification_after_creating_file(temp_file):
    """
    Test file modification by writing to the file after initial creation
    """
    # Get initial timestamp
    initial_timestamp = time.time() - 1
    
    # Modify the file
    with open(temp_file, 'a') as f:
        f.write("Additional content")
    
    # Check if modification time is updated
    assert is_file_modified_after_timestamp(temp_file, initial_timestamp) == True

def test_nonexistent_file():
    """
    Test behavior when file does not exist
    """
    with pytest.raises(FileNotFoundError):
        is_file_modified_after_timestamp("/path/to/nonexistent/file.txt", time.time())

@pytest.mark.parametrize("comparison_input", [
    time.time(),
    datetime.datetime.now(),
    1704067200,  # Specific timestamp
])
def test_various_comparison_inputs(temp_file, comparison_input):
    """
    Test the function with various types of comparison timestamps
    """
    # Ensure the test passes with different input types
    result = is_file_modified_after_timestamp(temp_file, comparison_input)
    assert isinstance(result, bool)

def test_precise_timestamp_comparison(temp_file):
    """
    Test precise timestamp comparison
    """
    # Create a timestamp just before file creation
    just_before_creation = time.time() - 0.1
    
    # Verify the file modification is detected
    assert is_file_modified_after_timestamp(temp_file, just_before_creation) == True

# Optional: Performance test (can be skipped)
def test_performance(temp_file, benchmark):
    """
    Optional benchmark to check function performance
    Requires pytest-benchmark to be installed
    """
    result = benchmark(is_file_modified_after_timestamp, temp_file, time.time() - 3600)
    assert result is True
```

## Get a specific tempdir
```python
import os
import logging
from pathlib import Path
import tempfile
from typing import Optional, Union

# Configure logging
logging.basicConfig(
    level=logging.INFO, 
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

def get_unique_temp_path(
    name: str, 
    create_dir: bool = False, 
    base_dir: Optional[Union[str, Path]] = None
) -> str:
    """
    Generate a unique temporary path based on the given name.
    
    Args:
        name (str): Base name for the temporary path
        create_dir (bool, optional): Whether to create the directory. Defaults to False.
        base_dir (Optional[Union[str, Path]], optional): Base directory for temp path. 
                  Defaults to system temporary directory.
    
    Returns:
        str: Full path to a unique temporary directory
    
    Raises:
        ValueError: If name is empty or contains invalid path characters
        PermissionError: If there are insufficient permissions to create directory
        OSError: For other OS-related errors
    """
    # Validate input name
    if not name:
        raise ValueError("Name cannot be empty")
    
    # Validate name for path safety
    try:
        Path(name)
    except ValueError as e:
        raise ValueError(f"Invalid name for path: {e}")
    
    # Determine base directory
    try:
        if base_dir is None:
            base_temp_dir = Path(tempfile.gettempdir())
        else:
            base_temp_dir = Path(base_dir).resolve()
        
        # Ensure base directory exists
        if not base_temp_dir.exists():
            raise ValueError(f"Base directory does not exist: {base_temp_dir}")
        
        # Ensure base directory is writable
        if not os.access(base_temp_dir, os.W_OK):
            raise PermissionError(f"No write permission for directory: {base_temp_dir}")
    
    except (TypeError, ValueError) as e:
        logger.error(f"Error processing base directory: {e}")
        raise
    
    # Generate unique path
    counter: int = 0
    while True:
        try:
            # Create path with optional counter
            if counter == 0:
                full_path = base_temp_dir / name
            else:
                full_path = base_temp_dir / f"{name}_{counter}"
            
            # Check if path exists
            if not full_path.exists():
                # Optionally create directory
                if create_dir:
                    try:
                        full_path.mkdir(parents=True, exist_ok=False)
                        logger.info(f"Created directory: {full_path}")
                    except PermissionError:
                        logger.error(f"Permission denied when creating directory: {full_path}")
                        raise
                
                # Return as string
                return str(full_path)
            
            # Increment counter if path exists
            counter += 1
        
        except OSError as e:
            logger.error(f"OS error occurred: {e}")
            raise
        
        # Prevent infinite loop with reasonable limit
        if counter > 10000:
            raise RuntimeError(f"Could not generate unique path after {counter} attempts")

def main() -> None:
    """
    Demonstration of get_unique_temp_path function
    """
    try:
        # Standard system temp directory usage
        print("Standard temp dir path:")
        std_path = get_unique_temp_path("my_project")
        print(std_path)
        
        # Custom base directory
        custom_base_dir = "/tmp/custom_base"
        os.makedirs(custom_base_dir, exist_ok=True)
        
        print("\nCustom base directory path:")
        custom_path = get_unique_temp_path("my_project", base_dir=custom_base_dir)
        print(custom_path)
        
        # Create directory
        print("\nCreate directory:")
        created_path = get_unique_temp_path("my_project", create_dir=True)
        print(created_path)
        
    except Exception as e:
        logger.error(f"An error occurred: {e}", exc_info=True)

if __name__ == "__main__":
    main()

```
## Tests for specific tempdir
```python
import os
import tempfile
import pytest
from pathlib import Path
import logging

# Import the function to test
from your_module import get_unique_temp_path

class TestUniquePathGeneration:
    """
    Test suite for unique temporary path generation
    """
    
    @pytest.fixture
    def temp_base_dir(self, tmp_path):
        """
        Fixture to provide a temporary base directory for testing
        """
        return tmp_path

    def test_basic_path_generation(self, temp_base_dir):
        """
        Test basic path generation without directory creation
        """
        path = get_unique_temp_path("test_dir", base_dir=temp_base_dir)
        assert not Path(path).exists()
        assert Path(path).parent == temp_base_dir

    def test_path_creation_flag(self, temp_base_dir):
        """
        Test directory creation when flag is True
        """
        path = get_unique_temp_path("test_dir", create_dir=True, base_dir=temp_base_dir)
        assert Path(path).exists()
        assert Path(path).is_dir()

    def test_multiple_unique_paths(self, temp_base_dir):
        """
        Verify multiple calls generate unique paths
        """
        paths = [
            get_unique_temp_path("test_dir", base_dir=temp_base_dir) 
            for _ in range(5)
        ]
        
        # Ensure all paths are unique
        assert len(set(paths)) == 5

    @pytest.mark.parametrize("name", [
        "valid_dir",
        "snake_case_dir",
        "camelCaseDir",
        "dir-with-hyphen",
        "dir_with_underscore",
    ])
    def test_valid_directory_names(self, name, temp_base_dir):
        """
        Test various valid directory name formats
        """
        path = get_unique_temp_path(name, base_dir=temp_base_dir)
        assert name in str(path)

class TestErrorHandling:
    """
    Test suite for error handling scenarios
    """
    
    def test_empty_name_raises_error(self):
        """
        Verify empty name raises ValueError
        """
        with pytest.raises(ValueError, match="Name cannot be empty"):
            get_unique_temp_path("")

    @pytest.mark.parametrize("invalid_name", [
        "/absolute/path",
        "../relative/path",
        "path/with/slashes",
        r"windows\path"
    ])
    def test_invalid_path_names(self, invalid_name):
        """
        Test handling of invalid path names
        """
        with pytest.raises(ValueError, match="Invalid name for path"):
            get_unique_temp_path(invalid_name)

    def test_nonexistent_base_dir(self):
        """
        Test handling of nonexistent base directory
        """
        non_existent_dir = "/path/that/definitely/does/not/exist"
        with pytest.raises(ValueError, match="Base directory does not exist"):
            get_unique_temp_path("test_dir", base_dir=non_existent_dir)

class TestPermissionsAndAccessibility:
    """
    Test suite for permissions and directory accessibility
    """
    
    @pytest.fixture
    def readonly_dir(self, tmp_path):
        """
        Create a read-only directory
        """
        ro_dir = tmp_path / "readonly"
        ro_dir.mkdir()
        ro_dir.chmod(0o555)  # Read and execute permissions only
        return ro_dir

    def test_readonly_directory(self, readonly_dir):
        """
        Verify behavior with read-only directory
        """
        with pytest.raises(PermissionError):
            get_unique_temp_path("test_dir", create_dir=True, base_dir=readonly_dir)

class TestLoggingBehavior:
    """
    Test suite for logging behavior
    """
    
    def test_logging_on_directory_creation(self, caplog, temp_base_dir):
        """
        Verify logging occurs when directory is created
        """
        # Set logging level to capture INFO logs
        caplog.set_level(logging.INFO)
        
        path = get_unique_temp_path("test_dir", create_dir=True, base_dir=temp_base_dir)
        
        # Check log messages
        assert any("Created directory" in record.message for record in caplog.records)

class TestPerformanceAndEdgeCases:
    """
    Performance and edge case testing
    """
    
    def test_many_unique_paths(self, temp_base_dir, benchmark):
        """
        Benchmark path generation performance
        """
        def generate_paths():
            return get_unique_temp_path("performance_test", base_dir=temp_base_dir)
        
        result = benchmark(generate_paths)
        assert result is not None

    def test_extremely_long_name(self, temp_base_dir):
        """
        Test handling of very long directory names
        """
        long_name = "a" * 255  # Most filesystems have a max filename length
        path = get_unique_temp_path(long_name, base_dir=temp_base_dir)
        assert len(Path(path).name) <= 255

def test_system_temp_dir_default():
    """
    Test default behavior uses system temp directory
    """
    path = get_unique_temp_path("test_dir")
    system_temp = Path(tempfile.gettempdir())
    assert Path(path).parent == system_temp
```

## CSV Testing
1. Define Scope and Objectives
Primary Goal: Ensure that the loader correctly reads CSV files from diverse sources and reliably maps, converts, and loads the data into the database.
Key Aspects to Test:
File reading (handling different line endings, encodings, and delimiters)
Dynamic mapping generation based on the staging table schema
Data type conversion logic
Error handling and logging
Performance under various file sizes and conditions
2. Identify Test Cases and Variations
Construct a comprehensive test matrix that covers permutations across the following dimensions:

Line Endings:

Unix (LF), Windows (CRLF), and legacy systems (CR)
File Encodings:

UTF-8, ISO-8859-1 (Latin-1), CP1252, and potentially EBCDIC (for mainframe sources)
Delimiters/Separators:

Comma, Tab, Semicolon, and other possible characters
Data Variability:

Correct vs. malformed data (e.g., missing columns, extra columns, empty rows)
Special characters, quotes, and escape sequences
Schema and Mapping Considerations:

Ensure that CSV header names match the expected staging table columns
Verify that type conversion functions (e.g., string to int, string to date) are applied appropriately
3. Unit Testing
Objectives:
Isolate individual functions (parsing, mapping, conversion) and validate their behavior with controlled inputs.

CSV Parsing Function:

Create unit tests for reading files with different encodings, delimiters, and newline styles.
Assert that the parser extracts the correct headers and rows.
Mapping Generation:

Using a mock staging table schema, test that the mapping generator correctly determines the conversion function for each column.
Pseudo-code Example:
```python
def test_mapping_generator():
    # Define a mock staging table schema
    schema = {
        'col1': 'INTEGER',
        'col2': 'VARCHAR',
        'col3': 'DATE'
    }
    csv_header = ['col1', 'col2', 'col3']
    
    # Generate mapping based on the CSV header and schema
    mapping = generate_mapping(csv_header, schema)
    
    # Verify that each column has the correct conversion function
    assert mapping['col1'] == int
    assert mapping['col2'] == str
    assert mapping['col3'] == date_parse_function
```
4. Integration Testing
Objectives:
Test the end-to-end process from file reading to database insertion.

Simulate End-to-End Flow:

Prepare a suite of sample CSV files representing different sources (e.g., mainframe, Linux, Windows).
Execute the entire process (detect encoding, parse, map, convert, load).
After loading, query the database to verify that the data matches expected outcomes.
Database Schema Verification:

Confirm that the dynamically generated mapping aligns with the staging table’s column types.
Validate that the conversion logic has transformed the data correctly.
Pseudo-code Outline:
```python
def load_csv_to_db(file_path, schema):
    # Step 1: Detect file encoding and newline style.
    encoding = detect_encoding(file_path)
    newline = detect_newline(file_path)
    
    # Step 2: Read CSV file with the detected settings.
    csv_data = read_csv(file_path, encoding=encoding, newline=newline)
    
    # Step 3: Generate mapping based on the CSV headers and the staging table schema.
    mapping = generate_mapping(csv_data.headers, schema)
    
    # Step 4: Convert CSV rows using the mapping.
    converted_data = [apply_mapping(row, mapping) for row in csv_data.rows]
    
    # Step 5: Load the converted data into the database.
    load_data_to_database(converted_data)

```

5. Error and Exception Testing
Objectives:
Ensure the system gracefully handles unexpected conditions.

Malformed CSV Data:

Test how the loader deals with incomplete rows, extra delimiters, or rows with incorrect data types.
Conversion Errors:

Simulate cases where the conversion functions encounter invalid formats (e.g., non-numeric strings for an INTEGER column).
Verify that such errors are logged and that the process either skips the faulty row or stops with a clear error message.
Mapping Mismatches:

Create test cases where CSV headers do not match the staging table schema and validate that appropriate warnings or errors are raised.
6. Test Data Management
Sample CSV Files:
Develop a library of CSV files that include a variety of encodings, line endings, delimiters, and edge cases.
Automated Test Data Generation:
Consider creating scripts that can generate CSV files with randomized variations to simulate real-world scenarios.
7. Performance and Load Testing
Large File Processing:
Test the loader with very large CSV files to measure performance, memory usage, and processing time.
Scalability Tests:
Validate that the system can handle high volumes of files concurrently, especially in a production-like environment.
8. Automation and Continuous Integration
Testing Framework:
Use a testing framework such as pytest to automate the unit, integration, and performance tests.
CI Pipeline Integration:
Integrate your tests into your CI/CD pipeline to run them on each commit or build, ensuring ongoing reliability.
Environment Setup:
Automate database setup and teardown to ensure tests run in a controlled, isolated environment.
9. Documentation and Reporting
Test Cases Documentation:

Document each test case, including its objective, input conditions, expected outcomes, and any special setup.
Bug Tracking and Reporting:

Implement a system for tracking any issues found during testing and report them with detailed logs and test data references.
Result Summaries:

Generate reports that summarize test coverage, performance metrics, and error rates for continuous improvement.
