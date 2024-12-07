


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