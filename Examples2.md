[Git assume unchanged](#git-assume-unchanged-note)  
[Rsync recursive transfer over SSH](#rsync-recursive-transfer-over-ssh)
[COR](#cor)  
[PyEqualizer](#pyequalizer)  
[Simple pip compare](#simple-pip-compare)  
[Get Logger Details](#get-logger-details)  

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
