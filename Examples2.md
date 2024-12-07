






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
