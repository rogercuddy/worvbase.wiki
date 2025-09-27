[DS: Compare Packages](#ds-version)  
[Q2.5 Compare Packages](#q25max-example)  
[GK Compare Packages](#gk-compare-packages)   
[GK Gather Imports](#gk-gather-imports)




<!-- Content from PackageExample.md -->

## DS version
```python
import sqlite3
from datetime import datetime
from fabric import Connection
from packaging.version import parse as parse_version
from collections import defaultdict

# Configuration
HOSTS = ['host1.example.com', 'host2.example.com']  # Add your hosts here
DB_NAME = 'packages.db'

def create_database():
    conn = sqlite3.connect(DB_NAME)
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS host_packages (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            package_name TEXT NOT NULL,
            version TEXT NOT NULL,
            host_name TEXT NOT NULL,
            execution_run_dtm DATETIME NOT NULL,
            is_latest TEXT NOT NULL CHECK (is_latest IN ('Y', 'N')),
            insert_dtm DATETIME DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()

def collect_packages():
    conn = sqlite3.connect(DB_NAME)
    execution_time = datetime.now()
    
    for host in HOSTS:
        try:
            with Connection(host) as c:
                print(f"Connecting to {host}...")
                result = c.run('pip list --format=freeze', hide=True)
                packages = []
                for line in result.stdout.splitlines():
                    if '==' in line:
                        pkg, ver = line.split('==', 1)
                        packages.append((pkg.strip(), ver.strip()))
                
                # Update database
                cursor = conn.cursor()
                cursor.execute('''
                    UPDATE host_packages
                    SET is_latest = 'N'
                    WHERE host_name = ? AND is_latest = 'Y'
                ''', (host,))
                
                for pkg, ver in packages:
                    cursor.execute('''
                        INSERT INTO host_packages
                        (package_name, version, host_name, execution_run_dtm, is_latest)
                        VALUES (?, ?, ?, ?, 'Y')
                    ''', (pkg, ver, host, execution_time))
                
                conn.commit()
                print(f"Collected {len(packages)} packages from {host}")
                
        except Exception as e:
            print(f"Error processing {host}: {str(e)}")
            conn.rollback()
    
    conn.close()

def generate_reports():
    conn = sqlite3.connect(DB_NAME)
    cursor = conn.cursor()
    
    # Get all latest packages
    cursor.execute('''
        SELECT package_name, version, host_name
        FROM host_packages
        WHERE is_latest = 'Y'
    ''')
    latest_packages = cursor.fetchall()
    
    # Determine maximum versions
    max_versions = {}
    for pkg, ver, host in latest_packages:
        current = parse_version(ver)
        if pkg not in max_versions or current > parse_version(max_versions[pkg]):
            max_versions[pkg] = ver
    
    # Organize packages by host
    host_packages = defaultdict(dict)
    for pkg, ver, host in latest_packages:
        host_packages[host][pkg] = ver
    
    # Generate reports
    print("\n=== Package Synchronization Report ===")
    for host in HOSTS:
        print(f"\nHost: {host}")
        if host not in host_packages:
            print("  No package information available")
            continue
        
        current = host_packages[host]
        missing = []
        outdated = []
        
        for pkg, max_ver in max_versions.items():
            if pkg not in current:
                missing.append(pkg)
            else:
                current_ver = parse_version(current[pkg])
                if current_ver < parse_version(max_ver):
                    outdated.append((pkg, current[pkg], max_ver))
        
        if missing:
            print("  Missing packages:")
            for pkg in missing:
                print(f"    - {pkg}")
        
        if outdated:
            print("  Outdated packages:")
            for pkg, curr, new in outdated:
                print(f"    - {pkg}: {curr} → {new}")
        
        if not missing and not outdated:
            print("  All packages are up to date")
    
    conn.close()

if __name__ == "__main__":
    create_database()
    collect_packages()
    generate_reports()
```

## Q2.5Max Example
```python
import sqlite3
from datetime import datetime
from fabric import Connection

# Define the list of remote hosts
HOSTS = ["host1", "host2", "host3"]

# Database file and table name
DB_FILE = "python_packages.db"
TABLE_NAME = "installed_packages"

def initialize_database():
    """Initialize SQLite database and create table if not exists."""
    conn = sqlite3.connect(DB_FILE)
    cursor = conn.cursor()
    cursor.execute(f"""
        CREATE TABLE IF NOT EXISTS {TABLE_NAME} (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            package_name TEXT NOT NULL,
            version TEXT NOT NULL,
            host_name TEXT NOT NULL,
            is_latest TEXT DEFAULT 'Y',
            insert_dtm TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    """)
    conn.commit()
    conn.close()

def mark_old_records():
    """Mark all existing records as 'N' for is_latest."""
    conn = sqlite3.connect(DB_FILE)
    cursor = conn.cursor()
    cursor.execute(f"UPDATE {TABLE_NAME} SET is_latest = 'N'")
    conn.commit()
    conn.close()

def insert_package_data(packages):
    """Insert package data into the database."""
    conn = sqlite3.connect(DB_FILE)
    cursor = conn.cursor()
    cursor.executemany(f"""
        INSERT INTO {TABLE_NAME} (package_name, version, host_name, is_latest, insert_dtm)
        VALUES (?, ?, ?, 'Y', ?)
    """, packages)
    conn.commit()
    conn.close()

def fetch_remote_packages(host):
    """Fetch installed Python packages from a remote host using pip."""
    with Connection(host) as c:
        result = c.run("pip list --format=freeze", hide=True)
        packages = [line.split("==") for line in result.stdout.splitlines() if "==" in line]
        return [(pkg[0], pkg[1], host, datetime.now()) for pkg in packages]

def analyze_packages():
    """Analyze the database to find common packages, missing packages, and upgrades needed."""
    conn = sqlite3.connect(DB_FILE)
    cursor = conn.cursor()

    # Get the latest execution timestamp
    cursor.execute(f"SELECT MAX(insert_dtm) FROM {TABLE_NAME} WHERE is_latest = 'Y'")
    latest_timestamp = cursor.fetchone()[0]

    # Get all unique package names
    cursor.execute(f"""
        SELECT DISTINCT package_name FROM {TABLE_NAME}
        WHERE insert_dtm = ? AND is_latest = 'Y'
    """, (latest_timestamp,))
    all_packages = {row[0] for row in cursor.fetchall()}

    # Get the highest version for each package across all hosts
    cursor.execute(f"""
        SELECT package_name, MAX(version) AS highest_version
        FROM {TABLE_NAME}
        WHERE insert_dtm = ? AND is_latest = 'Y'
        GROUP BY package_name
    """, (latest_timestamp,))
    highest_versions = {row[0]: row[1] for row in cursor.fetchall()}

    # Analyze each host
    reports = {}
    for host in HOSTS:
        cursor.execute(f"""
            SELECT package_name, version FROM {TABLE_NAME}
            WHERE host_name = ? AND insert_dtm = ? AND is_latest = 'Y'
        """, (host, latest_timestamp))
        host_packages = {row[0]: row[1] for row in cursor.fetchall()}

        missing_packages = all_packages - set(host_packages.keys())
        upgrades_needed = {
            pkg: highest_versions[pkg]
            for pkg in host_packages
            if pkg in highest_versions and host_packages[pkg] != highest_versions[pkg]
        }

        reports[host] = {
            "missing_packages": missing_packages,
            "upgrades_needed": upgrades_needed
        }

    conn.close()
    return reports

def main():
    """Main function to execute the program."""
    initialize_database()
    mark_old_records()

    all_packages = []
    for host in HOSTS:
        print(f"Fetching packages from {host}...")
        packages = fetch_remote_packages(host)
        all_packages.extend(packages)

    insert_package_data(all_packages)
    print("Data inserted into the database.")

    reports = analyze_packages()
    for host, report in reports.items():
        print(f"\nReport for {host}:")
        print("Missing Packages:", report["missing_packages"])
        print("Upgrades Needed:", report["upgrades_needed"])

if __name__ == "__main__":
    main()
```

## Gk Compare Packages
```python
#!/usr/bin/env python3

import os
import sys
import logging
from datetime import datetime
from typing import Dict, List, Set
from pathlib import Path

from fabric import Connection, Config
import paramiko

# Set up logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('package_equalizer.log'),
        logging.StreamHandler()
    ]
)
logger = logging.getLogger(__name__)


class PackageEqualizer:
    def __init__(self, hosts: List[str], output_dir: str = "package_sync"):
        """
        Initialize the PackageEqualizer with list of hosts and output directory.

        Args:
            hosts: List of hostnames or IP addresses
            output_dir: Directory to store output scripts and reports
        """
        self.hosts = hosts
        self.output_dir = Path(output_dir)
        self.package_lists: Dict[str, List[str]] = {}
        self.all_packages: Set[str] = set()
        self.missing_packages: Dict[str, List[str]] = {}

        # Create output directory if it doesn't exist
        self.output_dir.mkdir(parents=True, exist_ok=True)

        # Fabric configuration
        self.config = Config(overrides={
            'sudo': {'password': None},
            'connect_kwargs': {
                'key_filename': [str(Path.home() / '.ssh' / 'id_rsa')]
            }
        })

    def get_host_packages(self, host: str) -> List[str]:
        """
        Connect to remote host and get list of installed Python packages.

        Args:
            host: Hostname or IP address

        Returns:
            List of installed packages
        """
        try:
            logger.info(f"Connecting to {host} to get package list")
            with Connection(host, config=self.config) as conn:
                # Get pip list output (excluding header lines)
                result = conn.run(
                    "python3 -m pip list --format=freeze",
                    hide=True,
                    warn=True
                )

                if result.failed:
                    logger.error(f"Failed to get package list from {host}")
                    return []

                # Parse package list (format: package==version)
                packages = []
                for line in result.stdout.splitlines():
                    line = line.strip()
                    if line and not line.startswith('#'):
                        # Remove version information, keep only package name
                        package_name = line.split('==')[0]
                        packages.append(package_name)

                logger.info(f"Successfully retrieved {len(packages)} packages from {host}")
                return sorted(packages)

        except Exception as e:
            logger.error(f"Error connecting to {host}: {str(e)}")
            return []

    def collect_all_packages(self):
        """Collect package lists from all hosts."""
        for host in self.hosts:
            packages = self.get_host_packages(host)
            if packages:
                self.package_lists[host] = packages
                self.all_packages.update(packages)

        # Save package lists to files
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        for host, packages in self.package_lists.items():
            with open(self.output_dir / f"{host}_packages_{timestamp}.txt", "w") as f:
                f.write("\n".join(packages))

    def analyze_missing_packages(self):
        """Analyze which packages are missing on each host."""
        for host, host_packages in self.package_lists.items():
            host_package_set = set(host_packages)
            missing = self.all_packages - host_package_set
            self.missing_packages[host] = sorted(list(missing))

    def generate_install_scripts(self):
        """Generate install scripts for each host with missing packages."""
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

        for host, missing in self.missing_packages.items():
            if not missing:
                logger.info(f"No packages missing on {host}")
                continue

            script_path = self.output_dir / f"install_packages_{host}_{timestamp}.sh"

            with open(script_path, "w") as f:
                f.write("#!/bin/bash\n\n")
                f.write("# Package installation script for {host}\n")
                f.write(f"# Generated: {datetime.now().isoformat()}\n\n")

                # Add backup of current pip list
                f.write("# Backup current package list\n")
                f.write(f"python3 -m pip list --format=freeze > "
                        f"pip_backup_{host}_{timestamp}.txt\n\n")

                f.write("# Install missing packages\n")
                for package in missing:
                    f.write(f"echo 'Installing {package}...'\n")
                    f.write(f"python3 -m pip install {package} --quiet\n")
                    f.write(f"if [ $? -ne 0 ]; then\n")
                    f.write(f"    echo 'Failed to install {package}'\n")
                    f.write("    exit 1\n")
                    f.write("fi\n\n")

                f.write("echo 'All packages installed successfully'\n")

            # Make script executable
            os.chmod(script_path, 0o755)

            logger.info(f"Generated install script for {host}: {script_path}")

    def generate_report(self):
        """Generate and print a detailed report of package status."""
        report_path = self.output_dir / f"package_report_{datetime.now().strftime('%Y%m%d_%H%M%S')}.txt"

        with open(report_path, "w") as f:
            f.write("Python Package Equalization Report\n")
            f.write("=" * 50 + "\n\n")
            f.write(f"Generated: {datetime.now().isoformat()}\n")
            f.write(f"Total hosts analyzed: {len(self.package_lists)}\n")
            f.write(f"Total unique packages found: {len(self.all_packages)}\n\n")

            f.write("Package Status by Host\n")
            f.write("-" * 50 + "\n")

            for host in self.hosts:
                f.write(f"\nHost: {host}\n")
                if host not in self.package_lists:
                    f.write("Status: Failed to connect or retrieve packages\n")
                    continue

                f.write(f"Total packages installed: {len(self.package_lists[host])}\n")
                missing = self.missing_packages.get(host, [])
                f.write(f"Missing packages: {len(missing)}\n")

                if missing:
                    f.write("Missing packages list:\n")
                    for package in missing:
                        f.write(f"  - {package}\n")

        # Also print to stdout
        with open(report_path, "r") as f:
            print(f.read())

        logger.info(f"Report generated: {report_path}")

    def run(self):
        """Run the complete package equalization process."""
        logger.info("Starting package equalization process")

        self.collect_all_packages()
        if not self.package_lists:
            logger.error("No package lists retrieved. Exiting.")
            return

        self.analyze_missing_packages()
        self.generate_install_scripts()
        self.generate_report()

        logger.info("Package equalization process completed")


def main():
    if len(sys.argv) < 2:
        print("Usage: python package_equalizer.py host1 host2 host3 ...")
        sys.exit(1)

    hosts = sys.argv[1:]
    equalizer = PackageEqualizer(hosts)
    equalizer.run()


if __name__ == "__main__":
    main()

```

## GK Gather Imports
```python
import os
import ast
import sys
from collections import defaultdict
from pathlib import Path
import pkgutil
import stdlib_list

class ImportAnalyzer:
    def __init__(self):
        # Get standard library modules for the current Python version
        self.stdlib_modules = set(stdlib_list.stdlib_list())
        # Add built-in modules
        self.stdlib_modules.update(set(sys.builtin_module_names))
        # Add modules from site-packages that are part of Python distribution
        self.stdlib_modules.update({mod.name for mod in pkgutil.iter_modules() 
                                  if mod.name in self.stdlib_modules})
        
        # Store results (using sets to prevent duplicates)
        self.imports_by_file = defaultdict(set)
        self.imports_by_module = defaultdict(set)
        
    def is_standard_library(self, module_name):
        """Check if a module is part of the standard library."""
        # Handle submodules (e.g., 'os.path' -> check 'os')
        base_module = module_name.split('.')[0]
        return base_module in self.stdlib_modules

    def analyze_file(self, file_path):
        """Analyze a single Python file for imports."""
        try:
            with open(file_path, 'r', encoding='utf-8') as file:
                tree = ast.parse(file.read(), filename=str(file_path))
        except (SyntaxError, UnicodeDecodeError) as e:
            print(f"Error parsing {file_path}: {e}")
            return

        # Track imports in this file to prevent duplicates
        file_imports = set()

        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for name in node.names:
                    if not self.is_standard_library(name.name) and name.name not in file_imports:
                        self.imports_by_file[str(file_path)].add(name.name)
                        self.imports_by_module[name.name].add(str(file_path))
                        file_imports.add(name.name)

            elif isinstance(node, ast.ImportFrom):
                if node.module and not self.is_standard_library(node.module) and node.module not in file_imports:
                    self.imports_by_file[str(file_path)].add(node.module)
                    self.imports_by_module[node.module].add(str(file_path))
                    file_imports.add(node.module)

    def analyze_directory(self, root_dir):
        """Analyze all Python files in the directory and subdirectories."""
        root_path = Path(root_dir)
        python_files = list(root_path.rglob('*.py'))

        print(f"Found {len(python_files)} Python files to analyze...")
        
        for file_path in python_files:
            # Skip files in virtual environments
            if any(part in str(file_path) for part in ['venv', '.venv', 'env', '.env']):
                continue
                
            print(f"Analyzing: {file_path}")
            self.analyze_file(file_path)

    def generate_report(self):
        """Generate and print a detailed report of non-standard imports."""
        print("\n" + "="*80)
        print("Non-Standard Library Imports Analysis Report")
        print("="*80 + "\n")

        # Summary by file
        print("Imports by File:")
        print("-"*40)
        if not self.imports_by_file:
            print("No non-standard imports found.")
        else:
            for file_path, imports in sorted(self.imports_by_file.items()):
                print(f"\nFile: {file_path}")
                # Sort imports for consistent output
                for imp in sorted(imports):
                    print(f"  - {imp}")

        # Summary by module
        print("\n" + "-"*40)
        print("Files Using Each Non-Standard Module:")
        print("-"*40)
        if not self.imports_by_module:
            print("No non-standard imports found.")
        else:
            for module, files in sorted(self.imports_by_module.items()):
                print(f"\nModule: {module}")
                # Sort files for consistent output
                for file_path in sorted(files):
                    print(f"  - {file_path}")

        # Summary statistics
        print("\n" + "-"*40)
        print("Summary Statistics:")
        print("-"*40)
        print(f"Total files with non-standard imports: {len(self.imports_by_file)}")
        print(f"Total unique non-standard modules: {len(self.imports_by_module)}")

def main():
    # Get directory from command line argument or use current directory
    if len(sys.argv) > 1:
        root_dir = sys.argv[1]
    else:
        root_dir = os.getcwd()

    # Verify directory exists
    if not os.path.isdir(root_dir):
        print(f"Error: '{root_dir}' is not a valid directory")
        sys.exit(1)

    # Create and run analyzer
    analyzer = ImportAnalyzer()
    analyzer.analyze_directory(root_dir)
    analyzer.generate_report()

if __name__ == "__main__":
    # Install stdlib-list if not already installed
    try:
        import stdlib_list
    except ImportError:
        print("Installing required package: stdlib-list...")
        import subprocess
        subprocess.check_call([sys.executable, "-m", "pip", "install", "stdlib-list"])
        import stdlib_list

    main()
```


<!-- Content from SpoeExample1.md -->


## Overview

The release system will be driven by a single entry-point shell script that will:

1. **Determine the Environment & Branch:**  
   Use the `ENVIROMENT` environment variable (which will be one of `dev`, `qa`, `uat`, or `prod`) to map to the corresponding Bitbucket branch (e.g., `dev-release`).

2. **Prepare the Dedicated Staging Area:**  
   Use a separate and dedicated staging file system (which is present on every host) that mirrors the live file system layout—with extra areas for release scripts and backup/log storage.

3. **Repository Management:**  
   Clone (or update) the Bitbucket repository into the staging area. The repository has two main areas:
   - **Deployment files:** Files that will be deployed (copied or removed) in the live file system.
   - **Execution files:** Files meant to be executed directly from the staging area but not deployed to the live file system.

4. **Detect Changes via Git:**  
   Compare the current commit ID in the staging repository with the remote commit (or with the previously deployed commit) to determine which files have been added, modified, deleted, or renamed.

5. **File Operations:**  
   For each file change:
   - **Backup:** Before making any changes on the live system, backup the file into a timestamped backup directory under the staging area.
   - **Deploy or Remove:**  
     - **Added/Modified Files:** Copy the new file from staging to the live location.  
     - **Deleted Files:** Remove from the live system (after backing up).  
     - **Renamed Files:** Treat as both a deletion (old name) and an addition (new file).

6. **Post-Deployment Processing:**  
   - **Executable Check:** Scan the live file system for all files that contain a shebang (`#!`) and ensure they have executable permission.
   - **Report Generation:** Generate a detailed report of all actions taken (file operations, backups made, errors, and the commit details).

7. **Error Handling & Rollback:**  
   In the event of a release failure, a separate rollback script (or an integrated rollback routine) will use the backups to restore the live file system to its previous state.

8. **Concurrency Safeguard:**  
   The entry-point shell script checks for an existing instance (via a lock file or PID check) and prevents duplicate releases from running concurrently.

---

## High-Level Flow Diagram

Below is a conceptual flow:

```
[Start Release Script]
        │
        ▼
[Check for running instance]
        │   (exit if one exists)
        ▼
[Determine Environment from ENVIROMENT variable]
        │
        ▼
[Map environment to branch (e.g., prod -> prod-release)]
        │
        ▼
[Prepare staging directories]
        │   - Create timestamped backup and log directories under staging path
        ▼
[Clone/Update repository in staging area]
        │
        ▼
[Checkout the target branch and compare commit IDs]
        │
        ▼
[Determine diff (added, modified, deleted, renamed files)]
        │
        ▼
[Iterate over diff list and perform operations]
        │    ├── Backup existing files to backup directory
        │    ├── Deploy new/modified files to live system
        │    └── Remove deleted files from live system
        ▼
[Execute staging-area files (if they are in the execution area)]
        │
        ▼
[Post-Deployment: Set executable flag on live files with a shebang]
        │
        ▼
[Generate and store release report in log directory]
        │
        ▼
[Release Completed Successfully]
        │
        ▼
[Exit]
```

---

## Detailed Design Steps

### 1. Environment & Branch Determination

- **Read the Environment:**  
  Retrieve the value of the `ENVIROMENT` environment variable.  
- **Map to Branch:**  
  Assuming the branch naming convention is simply `<env>-release`, you can determine the branch like this:

  ```pseudo
  env_tier = getenv("ENVIROMENT")    // e.g., "prod"
  release_branch = env_tier + "-release"  // e.g., "prod-release"
  ```

### 2. Single Entry-Point and Concurrency Check

- **Lock File or PID Check:**  
  The release script should check if an instance is already running.

  ```pseudo
  lock_file = "/staging/releases/lockfile.pid"

  if exists(lock_file):
      exit("Release script already running.")

  write_pid(lock_file, current_process_id())
  ```

- **Cleanup Lock:**  
  At the end of the execution (and on error, after rollback), remove the lock file.

### 3. Prepare Staging Directories

- **Directory Setup:**  
  The staging area should have a similar structure to the live file system plus extra directories for scripts, backups, and logs.

  ```pseudo
  base_staging_path = "/staging/releases"
  repo_path = base_staging_path + "/repo"
  backups_path = base_staging_path + "/backups/" + current_timestamp()
  logs_path = base_staging_path + "/logs/" + current_timestamp()

  create_directory(repo_path)
  create_directory(backups_path)
  create_directory(logs_path)
  ```

### 4. Manage the Git Repository

- **Clone or Update:**

  ```pseudo
  if not exists(repo_path):
      clone_repository(bitbucket_repo_url, repo_path)
  else:
      cd repo_path
      git_fetch_remote()
      checkout_branch(release_branch)
      git_reset_to_remote(release_branch)
  ```

- **Commit Comparison & Diff Calculation:**  
  Maintain a record of the last deployed commit ID in a state file, or query the current state from the repository if needed.

  ```pseudo
  previous_commit = read_previous_commit(repo_path)
  current_commit = get_current_commit_id(repo_path)

  if current_commit == previous_commit:
      log("No changes found. Release complete.", logs_path)
      exit()
  
  diff_files = get_git_diff(previous_commit, current_commit)
  ```

### 5. File Operations Based on Diff

For every file in the diff list, perform these actions:

- **General File Operation Pseudocode:**

  ```pseudo
  for each file in diff_files:
      source_path = repo_path + "/" + file.relative_path
      live_path = "/live_base" + "/" + file.relative_path

      if file.status == "A":  // Added
          if exists(live_path):
              backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Added: " + file.relative_path, logs_path)

      else if file.status == "M":  // Modified
          backup(live_path, backups_path)
          copy_file(source_path, live_path)
          log("Modified: " + file.relative_path, logs_path)

      else if file.status == "D":  // Deleted
          if exists(live_path):
              backup(live_path, backups_path)
              delete_file(live_path)
              log("Deleted: " + file.relative_path, logs_path)

      else if file.status == "R":  // Renamed
          // file.old_path and file.new_path are provided
          old_live_path = "/live_base" + "/" + file.old_path
          new_live_path = "/live_base" + "/" + file.new_path
          if exists(old_live_path):
              backup(old_live_path, backups_path)
              delete_file(old_live_path)
              log("Removed old file: " + file.old_path, logs_path)
          copy_file(repo_path + "/" + file.new_path, new_live_path)
          log("Added renamed file: " + file.new_path, logs_path)
  ```

> **Note:**  
> The deployment part only covers files that are to be deployed to the live file system. Files in the _execution area_ should be handled separately. They are simply executed in the staging environment.

### 6. Execution-Only Files

- **Execution Area:**  
  These files are in a dedicated directory (for example, `/staging/releases/repo/execution`). They are never copied to the live file system. Instead, they are executed directly.

  ```pseudo
  execution_files = list_directory(repo_path + "/execution")
  for each exec_file in execution_files:
      // Optionally, check if the file is valid and/or has a shebang
      execute_file(exec_file)
      log("Executed file: " + exec_file.relative_path, logs_path)
  ```

### 7. Post-Deployment Processing for Executable Permissions

- **Scan and Set Executable Permissions:**  
  Once deployment is complete, traverse the live file system (or at least directories where executable scripts reside) and check for files starting with a shebang.

  ```pseudo
  files_in_live = traverse_directory("/live_base")
  for each file in files_in_live:
      first_line = read_first_line(file)
      if first_line starts with "#!":
          if not is_executable(file):
              set_executable(file)
              log("Set executable: " + file.relative_path, logs_path)
  ```

### 8. Report Generation

- **Compile Report:**  
  The report should include:
  - The previous and current commit IDs.
  - Summary of file operations (number of adds, modifies, deletions, renames).
  - Any errors encountered.
  - List of backup files.
  
  ```pseudo
  report = generate_report(previous_commit, current_commit, diff_files, logs_path)
  write_file(logs_path + "/release_report.txt", report)
  ```

### 9. Error Handling & Rollback

- **Error Detection:**  
  Wrap critical file operations within try-catch blocks.

  ```pseudo
  try:
      perform_file_operations(diff_files)
  catch error:
      log("Error encountered: " + error.message, logs_path)
      execute_rollback(backups_path, live_base)
      log("Rollback completed due to error.", logs_path)
      exit_with_code(1)
  ```

- **Rollback Script:**  
  A dedicated script (or function) reads from the last created backup directory and restores affected live files.

### 10. Cleanup & Exit

- **Cleanup:**  
  Remove the lock file on successful completion or after a rollback.
- **Exit:**  
  Exit the script logging the final status.

---

## Final Considerations

1. **Environment Variable Usage:**  
   Since the `ENVIROMENT` variable is available, it simplifies branch mapping, and you can enforce a naming convention (`${ENVIROMENT}-release`) to determine the target branch.  

2. **Separation of Execution Files:**  
   Ensure that the repository clearly separates execution-only files from deployable files (e.g., a distinct sub-directory). This avoids confusion during copy operations.

3. **Single Point Entry & Locking:**  
   The shell script’s locking mechanism (via a file or PID check) is central to avoiding concurrent executions given that multiple teams may trigger releases.

4. **Testing and Safety:**  
   It might be useful to implement a “dry run” mode where the operations are logged but not executed. This can be particularly helpful when testing the rollback procedure.

---

This design should meet your requirements for isolating the staging and live file systems, handling file differences based on git diff, managing backup and rollback, executing specific files directly from the staging area, and ensuring that executable scripts in the live area have proper permissions after deployment.

Let me know if you’d like additional details on any particular component or further refinement before moving to code implementation.


## 1
#!/bin/bash
#
# lib_logging.sh
#
# This library provides logging functions for recording information,
# warnings, errors, and debug messages.
#
# Functions:
#   log_info  - Logs an informational message.
#   log_warn  - Logs a warning message.
#   log_error - Logs an error message (written to stderr).
#   log_debug - Logs a debug message if DEBUG mode is enabled.
#

# Log an informational message.
function log_info() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [INFO] ${message}" | tee -a "$LOG_FILE"
}

# Log a warning message.
function log_warn() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [WARN] ${message}" | tee -a "$LOG_FILE"
}

# Log an error message to stderr.
function log_error() {
    local message="$1"
    echo "$(date '+%Y-%m-%d %H:%M:%S') [ERROR] ${message}" | tee -a "$LOG_FILE" >&2
}

# Log a debug message if DEBUG is set to "true".
function log_debug() {
    local message="$1"
    if [ "$DEBUG" = "true" ]; then
        echo "$(date '+%Y-%m-%d %H:%M:%S') [DEBUG] ${message}" | tee -a "$LOG_FILE"
    fi
}


<!-- Content from TN_example.md -->



## Hooking into a Function
Assume this is the program you want to hook into, but you cannot modify it:

```python
Copy
# second_program.py
def target_function():
    print("Target function is executing...")
First Program (Hooking Program)
This program will dynamically hook into target_function from the second program:
```

Hooking into the program
```python
import inspect
import types

# Load the target program's source code
with open("second_program.py", "r") as f:
    target_source = f.read()

# Execute the target program's source code in a new namespace
target_namespace = {}
exec(target_source, target_namespace)

# Get the target function from the namespace
target_function = target_namespace["target_function"]

# Create a wrapper to hook into the target function
def hook_function(wrapped):
    def wrapper(*args, **kwargs):
        # Operation before the target function executes
        print("Before target function execution")

        # Execute the target function
        result = wrapped(*args, **kwargs)

        # Operation after the target function executes
        print("After target function execution")

        return result
    return wrapper

# Replace the target function with the hooked version
target_namespace["target_function"] = hook_function(target_function)

# Call the hooked function
target_namespace["target_function"]()
```

Call the hooked function
```text
output
Before Target function is executing
Target function is executioning...
After target function execution
```

Explanation:
1. Load the Target Program:
- The first program reads the source code of the second program (second_program.py) using open and read.

2. Execute the Target Program
- The exec function is used to execute the target program's source code in a new namespace (target_namespace). This allows access to the target program's functions and variables.

3. Hook into the Target Function:
- A wrapper function (hook_function) is created to inject behavior before and after the target function executes.
- The target function is replaced with the hooked version in the namespace.

- 4. Call the Hooked Function:
- The hooked function is called, and the injected behavior is executed before and after the original function.

---

* Abstraction is primarily learned through experience with complex systems, but modern frameworks and tools often hide complexity behind layers of abstraction. While this makes development more accessible, it can limit opportunities to develop abstraction skills organically.
* The rise of bootcamps and accelerated learning programs, while valuable, often focus on practical skills and immediate employability rather than deeper computer science concepts and system design principles.
* The prevalence of microservices architecture means many developers work on smaller, more isolated components rather than large monolithic systems that require careful abstraction.
* Modern development practices emphasize rapid iteration and delivery, which can prioritize immediate solutions over thoughtful abstraction.
* The availability of high-level libraries and components has created a "plug-and-play" mentality where developers may not need to think deeply about abstraction.
