
## LibParse
```python
import ast
import argparse
from pathlib import Path
from collections import defaultdict

# --- Phase 1: Library Cataloging Components ---

class LibVisitor(ast.NodeVisitor):
    """
    An AST visitor that catalogs top-level class and function definitions.
    """
    def __init__(self):
        self.classes = []
        self.functions = []

    def visit_ClassDef(self, node: ast.ClassDef):
        """Adds the name of a found class to the list."""
        self.classes.append(node.name)
        # We don't want to visit the *inside* of classes, so we stop here.
        # This prevents cataloging nested classes or methods as top-level functions.
        # self.generic_visit(node) # This would continue the traversal.

    def visit_FunctionDef(self, node: ast.FunctionDef):
        """Adds the name of a found function to the list."""
        self.functions.append(node.name)

def _path_to_module_name(path: Path, root: Path) -> str:
    """Converts a file path to a Python module name."""
    relative_path = path.relative_to(root)
    # Remove the .py suffix and replace path separators with dots
    return str(relative_path.with_suffix('')).replace('/', '.').replace('\\', '.')

def catalog_library(lib_files: list[Path], root_path: Path) -> dict:
    """
    Parses all library files and creates a catalog of their classes and functions.

    Args:
        lib_files: A list of Path objects for each file in the library.
        root_path: The root path of the project being analyzed.

    Returns:
        A dictionary representing the library catalog.
        Example: {'lib.utils': {'classes': ['Logger'], 'functions': ['format_date']}}
    """
    lib_catalog = {}
    for lib_file in lib_files:
        try:
            with open(lib_file, 'r', encoding='utf-8') as f:
                content = f.read()
            tree = ast.parse(content)
            visitor = LibVisitor()
            visitor.visit(tree)

            module_name = _path_to_module_name(lib_file, root_path)
            if visitor.classes or visitor.functions:
                lib_catalog[module_name] = {
                    "classes": sorted(visitor.classes),
                    "functions": sorted(visitor.functions)
                }
        except (SyntaxError, UnicodeDecodeError) as e:
            print(f"Warning: Could not parse {lib_file}. Skipping. Error: {e}")
    return lib_catalog

# --- Phase 2: Script Usage Analysis Components ---

class UsageVisitor(ast.NodeVisitor):
    """
    An AST visitor that finds which library symbols are used in a script.
    """
    def __init__(self, lib_modules: set[str]):
        self.lib_modules = lib_modules
        # Maps local names (aliases) to their full import path
        self.imported_symbols = {}
        # A set of the full paths of used symbols (e.g., 'lib.utils.Logger')
        self.used_symbols = set()

    def visit_Import(self, node: ast.Import):
        """Handles `import lib.database` or `import lib.utils as u`."""
        for alias in node.names:
            if alias.name.startswith('lib.'):
                # The local name is either the alias or the full module name
                local_name = alias.asname or alias.name
                self.imported_symbols[local_name] = alias.name
        self.generic_visit(node)

    def visit_ImportFrom(self, node: ast.ImportFrom):
        """Handles `from lib.utils import Logger, format_date`."""
        if node.module and node.module.startswith('lib.'):
            for alias in node.names:
                local_name = alias.asname or alias.name
                full_path = f"{node.module}.{alias.name}"
                self.imported_symbols[local_name] = full_path
        self.generic_visit(node)

    def visit_Call(self, node: ast.Call):
        """Identifies calls to library functions or class instantiations."""
        # This helper function recursively resolves attribute chains (e.g., db.conn.cursor)
        def resolve_attribute_chain(attr_node):
            if isinstance(attr_node, ast.Name):
                return attr_node.id
            if isinstance(attr_node, ast.Attribute):
                base = resolve_attribute_chain(attr_node.value)
                if base:
                    return f"{base}.{attr_node.attr}"
            return None

        full_call_name = resolve_attribute_chain(node.func)
        if not full_call_name:
            self.generic_visit(node)
            return

        # Check if the base of the call matches an imported module
        # e.g., for 'db.connect', check if 'db' is in imported_symbols
        parts = full_call_name.split('.')
        base_name = parts[0]
        if base_name in self.imported_symbols:
            # Reconstruct the full path
            # If base_name maps to 'lib.database', and call is 'db.connect',
            # the full path becomes 'lib.database.connect'
            resolved_base = self.imported_symbols[base_name]
            if len(parts) > 1:
                # This was a call on a module, e.g., db.connect()
                full_path = f"{resolved_base}.{'.'.join(parts[1:])}"
            else:
                # This was a direct call, e.g., Logger()
                full_path = resolved_base
            self.used_symbols.add(full_path)

        self.generic_visit(node)


def analyze_usage(script_files: list[Path], lib_catalog: dict, root_path: Path) -> dict:
    """
    Analyzes script files to find which library components are used.

    Args:
        script_files: A list of Path objects for each script to analyze.
        lib_catalog: The catalog of available library components.
        root_path: The root path of the project.

    Returns:
        A dictionary mapping script paths to a list of used library symbols.
    """
    usage_catalog = defaultdict(list)
    lib_modules = set(lib_catalog.keys())

    for script_file in script_files:
        try:
            with open(script_file, 'r', encoding='utf-8') as f:
                content = f.read()
            tree = ast.parse(content)
            visitor = UsageVisitor(lib_modules)
            visitor.visit(tree)

            if visitor.used_symbols:
                relative_path = script_file.relative_to(root_path)
                usage_catalog[str(relative_path)] = sorted(list(visitor.used_symbols))
        except (SyntaxError, UnicodeDecodeError) as e:
            print(f"Warning: Could not parse {script_file}. Skipping. Error: {e}")

    return dict(usage_catalog)


# --- Phase 3: File Discovery and Reporting ---

def discover_files(root_path: Path) -> tuple[list[Path], list[Path]]:
    """
    Finds all Python files and separates them into library and script files.

    Args:
        root_path: The path to the project's root directory.

    Returns:
        A tuple containing two lists: (lib_files, script_files).
    """
    all_py_files = list(root_path.rglob("*.py"))
    lib_files = [f for f in all_py_files if 'lib' in f.parts]
    script_files = [f for f in all_py_files if 'lib' not in f.parts]
    return lib_files, script_files

def generate_report(lib_catalog: dict, usage_catalog: dict, root_path: Path):
    """
    Prints the final analysis report to the console.

    Args:
        lib_catalog: The catalog of the library's contents.
        usage_catalog: The catalog of library usage in scripts.
        root_path: The root path of the project.
    """
    print("# Python Project Analysis Report")
    print(f"\n**Project Root:** {root_path.resolve()}\n")
    print("---")

    # 1. Print Library Catalog
    print("\n## 1. Library Catalog (`lib/`)\n")
    if not lib_catalog:
        print("No library modules found or parsed.")
    else:
        for module, contents in sorted(lib_catalog.items()):
            print(f"### Module: `{module}`")
            if contents['classes']:
                print("- **Classes:**")
                for cls in contents['classes']:
                    print(f"  - `{cls}`")
            if contents['functions']:
                print("- **Functions:**")
                for func in contents['functions']:
                    print(f"  - `{func}`")
            print() # Spacer

    # 2. Print Script Usage
    print("---\n\n## 2. Script Usage Analysis\n")
    if not usage_catalog:
        print("No usage of library components was found in any scripts.")
    else:
        for script, used_items in sorted(usage_catalog.items()):
            print(f"### Script: `{script}`")
            for item in used_items:
                print(f"- `{item}`")
            print() # Spacer

    # 3. Calculate and Print Unused Items
    print("---\n\n## 3. Unused Library Items\n")
    all_defined_items = set()
    for module, contents in lib_catalog.items():
        for cls in contents['classes']:
            all_defined_items.add(f"{module}.{cls}")
        for func in contents['functions']:
            all_defined_items.add(f"{module}.{func}")

    all_used_items = set()
    for used_list in usage_catalog.values():
        all_used_items.update(used_list)

    unused_items = sorted(list(all_defined_items - all_used_items))

    if not unused_items:
        print("All defined library items appear to be used.")
    else:
        print("The following items were defined in `lib/` but were not found to be used in any script:\n")
        for item in unused_items:
            print(f"- `{item}`")

# --- Main Entrypoint ---

def main():
    """
    The main function to orchestrate the project analysis.
    """
    parser = argparse.ArgumentParser(
        description="Analyze a Python project to catalog a 'lib' directory and find its usage in other scripts."
    )
    parser.add_argument(
        "project_dir",
        type=str,
        help="The root directory of the Python project to analyze."
    )
    args = parser.parse_args()

    root_path = Path(args.project_dir)
    if not root_path.is_dir():
        print(f"Error: Directory not found at '{root_path}'")
        return

    print("Starting analysis...")

    # Phase 1
    lib_files, script_files = discover_files(root_path)
    lib_catalog = catalog_library(lib_files, root_path)

    # Phase 2
    usage_catalog = analyze_usage(script_files, lib_catalog, root_path)

    # Phase 3
    generate_report(lib_catalog, usage_catalog, root_path)

    print("\nAnalysis complete.")


if __name__ == "__main__":
    main()

```


## ProcRec1
### ProcRec1.1
```python
#!/usr/bin/env python3
"""Process resource usage monitoring system.

This module provides comprehensive process resource monitoring for specified
user IDs on Linux systems using /proc filesystem data. Stores collected
data in SQLite database and provides reporting capabilities.
"""

import sqlite3
import time
import threading
import pwd
import os
import logging
import signal
import sys
from dataclasses import dataclass, asdict
from typing import Dict, List, Optional, Set, Tuple, NamedTuple
from pathlib import Path
from datetime import datetime, timedelta
import json
import argparse


class ProcessStats(NamedTuple):
    """Process statistics from /proc/[pid]/stat."""
    pid: int
    comm: str
    state: str
    utime: int  # CPU time in user mode (clock ticks)
    stime: int  # CPU time in kernel mode (clock ticks)
    vsz: int    # Virtual memory size in bytes
    rss: int    # Resident set size in pages


@dataclass
class ProcessSnapshot:
    """Complete process resource snapshot."""
    timestamp: int
    pid: int
    uid: int
    username: str
    command: str
    cpu_percent: float
    memory_rss_kb: int
    memory_vsz_kb: int
    memory_pss_kb: int


@dataclass
class UserSummary:
    """Aggregated user resource summary."""
    timestamp: int
    uid: int
    username: str
    process_count: int
    total_cpu_percent: float
    total_memory_rss_kb: int
    total_memory_vsz_kb: int


class ProcessMonitor:
    """Main process monitoring class."""
    
    def __init__(self, 
                 db_path: str = "process_monitor.db",
                 sample_interval: int = 300,  # 5 minutes
                 retention_days: int = 30):
        """Initialize process monitor.
        
        Args:
            db_path: SQLite database file path
            sample_interval: Sampling interval in seconds
            retention_days: Data retention period in days
        """
        self.db_path = db_path
        self.sample_interval = sample_interval
        self.retention_days = retention_days
        self.target_users: Set[int] = set()
        self.username_cache: Dict[int, str] = {}
        self.previous_stats: Dict[int, ProcessStats] = {}
        self.clock_ticks = os.sysconf(os.sysconf_names['SC_CLK_TCK'])
        self.page_size = os.sysconf(os.sysconf_names['SC_PAGESIZE'])
        self.running = False
        self.monitor_thread: Optional[threading.Thread] = None
        
        # Setup logging
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
        )
        self.logger = logging.getLogger(__name__)
        
        # Initialize database
        self._init_database()
    
    def _init_database(self) -> None:
        """Initialize SQLite database with required tables."""
        with sqlite3.connect(self.db_path) as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS process_snapshots (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    timestamp INTEGER NOT NULL,
                    pid INTEGER NOT NULL,
                    uid INTEGER NOT NULL,
                    username TEXT NOT NULL,
                    command TEXT NOT NULL,
                    cpu_percent REAL NOT NULL,
                    memory_rss_kb INTEGER NOT NULL,
                    memory_vsz_kb INTEGER NOT NULL,
                    memory_pss_kb INTEGER NOT NULL,
                    INDEX idx_timestamp (timestamp),
                    INDEX idx_uid_timestamp (uid, timestamp),
                    INDEX idx_pid_timestamp (pid, timestamp)
                )
            """)
            
            conn.execute("""
                CREATE TABLE IF NOT EXISTS user_summaries (
                    id INTEGER PRIMARY KEY AUTOINCREMENT,
                    timestamp INTEGER NOT NULL,
                    uid INTEGER NOT NULL,
                    username TEXT NOT NULL,
                    process_count INTEGER NOT NULL,
                    total_cpu_percent REAL NOT NULL,
                    total_memory_rss_kb INTEGER NOT NULL,
                    total_memory_vsz_kb INTEGER NOT NULL,
                    INDEX idx_summary_timestamp (timestamp),
                    INDEX idx_summary_uid_timestamp (uid, timestamp)
                )
            """)
            
            conn.commit()
    
    def add_target_users(self, users: List[str]) -> None:
        """Add target users to monitor by username or UID.
        
        Args:
            users: List of usernames or UIDs to monitor
        """
        for user in users:
            try:
                if user.isdigit():
                    uid = int(user)
                    try:
                        username = pwd.getpwuid(uid).pw_name
                    except KeyError:
                        username = f"uid_{uid}"
                else:
                    pwd_entry = pwd.getpwnam(user)
                    uid = pwd_entry.pw_uid
                    username = user
                
                self.target_users.add(uid)
                self.username_cache[uid] = username
                self.logger.info(f"Added target user: {username} (UID: {uid})")
                
            except (KeyError, ValueError) as e:
                self.logger.error(f"Failed to resolve user '{user}': {e}")
    
    def _get_process_stats(self, pid: int) -> Optional[ProcessStats]:
        """Read process statistics from /proc/[pid]/stat.
        
        Args:
            pid: Process ID
            
        Returns:
            ProcessStats object or None if process not accessible
        """
        try:
            with open(f"/proc/{pid}/stat", "r") as f:
                fields = f.read().strip().split()
            
            # Handle process names with spaces (enclosed in parentheses)
            comm_start = fields[1].find('(')
            comm_end = fields[1].rfind(')')
            if comm_start >= 0 and comm_end > comm_start:
                comm = fields[1][comm_start+1:comm_end]
                # Adjust field indices after comm field
                stat_fields = fields[:1] + [comm] + fields[2:]
            else:
                stat_fields = fields
                comm = fields[1]
            
            return ProcessStats(
                pid=int(stat_fields[0]),
                comm=comm,
                state=stat_fields[2],
                utime=int(stat_fields[13]),
                stime=int(stat_fields[14]),
                vsz=int(stat_fields[22]),
                rss=int(stat_fields[23])
            )
            
        except (IOError, OSError, ValueError, IndexError):
            return None
    
    def _get_process_memory_details(self, pid: int) -> Optional[Dict[str, int]]:
        """Read detailed memory information from /proc/[pid]/status.
        
        Args:
            pid: Process ID
            
        Returns:
            Dictionary with memory details in KB or None if not accessible
        """
        try:
            memory_info = {}
            with open(f"/proc/{pid}/status", "r") as f:
                for line in f:
                    if line.startswith(("VmRSS:", "VmSize:", "VmPSS:")):
                        parts = line.strip().split()
                        if len(parts) >= 2:
                            key = parts[0].rstrip(":")
                            value = int(parts[1])  # Already in KB
                            memory_info[key] = value
            
            return memory_info
            
        except (IOError, OSError, ValueError):
            return None
    
    def _get_process_uid(self, pid: int) -> Optional[int]:
        """Get process owner UID from /proc/[pid]/status.
        
        Args:
            pid: Process ID
            
        Returns:
            UID or None if not accessible
        """
        try:
            with open(f"/proc/{pid}/status", "r") as f:
                for line in f:
                    if line.startswith("Uid:"):
                        return int(line.strip().split()[1])  # Real UID
        except (IOError, OSError, ValueError):
            pass
        return None
    
    def _get_process_command(self, pid: int) -> str:
        """Get full command line from /proc/[pid]/cmdline.
        
        Args:
            pid: Process ID
            
        Returns:
            Command line string or process name if cmdline unavailable
        """
        try:
            with open(f"/proc/{pid}/cmdline", "rb") as f:
                cmdline = f.read().decode('utf-8', errors='ignore')
                # Replace null bytes with spaces
                cmdline = cmdline.replace('\x00', ' ').strip()
                return cmdline if cmdline else f"[pid_{pid}]"
        except (IOError, OSError):
            return f"[pid_{pid}]"
    
    def _calculate_cpu_percent(self, 
                              current_stats: ProcessStats, 
                              previous_stats: Optional[ProcessStats],
                              time_delta: float) -> float:
        """Calculate CPU usage percentage.
        
        Args:
            current_stats: Current process statistics
            previous_stats: Previous process statistics
            time_delta: Time elapsed between samples in seconds
            
        Returns:
            CPU usage percentage
        """
        if not previous_stats or time_delta <= 0:
            return 0.0
        
        # Calculate CPU time delta (in clock ticks)
        current_cpu_time = current_stats.utime + current_stats.stime
        previous_cpu_time = previous_stats.utime + previous_stats.stime
        cpu_time_delta = current_cpu_time - previous_cpu_time
        
        # Convert to percentage
        cpu_percent = (cpu_time_delta / self.clock_ticks / time_delta) * 100.0
        
        # Cap at reasonable maximum (should not exceed 100% per CPU core)
        return min(cpu_percent, 800.0)  # Allow up to 8 cores worth
    
    def _collect_process_snapshots(self) -> Tuple[List[ProcessSnapshot], int]:
        """Collect resource snapshots for all target user processes.
        
        Returns:
            Tuple of (process snapshots list, timestamp)
        """
        timestamp = int(time.time())
        snapshots = []
        
        try:
            # Get all PIDs
            proc_pids = [int(d.name) for d in Path("/proc").iterdir() 
                        if d.name.isdigit() and d.is_dir()]
        except (OSError, ValueError):
            self.logger.error("Failed to enumerate /proc PIDs")
            return snapshots, timestamp
        
        current_stats = {}
        time_delta = self.sample_interval  # Use configured interval as approximation
        
        for pid in proc_pids:
            try:
                # Get process UID
                uid = self._get_process_uid(pid)
                if uid is None or uid not in self.target_users:
                    continue
                
                # Get process statistics
                stats = self._get_process_stats(pid)
                if stats is None:
                    continue
                
                current_stats[pid] = stats
                
                # Get memory details
                memory_info = self._get_process_memory_details(pid)
                if memory_info is None:
                    continue
                
                # Calculate CPU percentage
                previous_stats = self.previous_stats.get(pid)
                cpu_percent = self._calculate_cpu_percent(
                    stats, previous_stats, time_delta
                )
                
                # Get command line
                command = self._get_process_command(pid)
                
                # Create snapshot
                snapshot = ProcessSnapshot(
                    timestamp=timestamp,
                    pid=pid,
                    uid=uid,
                    username=self.username_cache.get(uid, f"uid_{uid}"),
                    command=command[:500],  # Limit command length
                    cpu_percent=cpu_percent,
                    memory_rss_kb=memory_info.get("VmRSS", stats.rss * self.page_size // 1024),
                    memory_vsz_kb=memory_info.get("VmSize", stats.vsz // 1024),
                    memory_pss_kb=memory_info.get("VmPSS", 0)
                )
                
                snapshots.append(snapshot)
                
            except Exception as e:
                self.logger.debug(f"Error processing PID {pid}: {e}")
                continue
        
        # Update previous stats for next iteration
        self.previous_stats = current_stats
        
        return snapshots, timestamp
    
    def _aggregate_user_summaries(self, 
                                 snapshots: List[ProcessSnapshot], 
                                 timestamp: int) -> List[UserSummary]:
        """Aggregate process snapshots into user summaries.
        
        Args:
            snapshots: List of process snapshots
            timestamp: Collection timestamp
            
        Returns:
            List of user summaries
        """
        user_data = {}
        
        for snapshot in snapshots:
            if snapshot.uid not in user_data:
                user_data[snapshot.uid] = {
                    'username': snapshot.username,
                    'process_count': 0,
                    'total_cpu_percent': 0.0,
                    'total_memory_rss_kb': 0,
                    'total_memory_vsz_kb': 0
                }
            
            user_stats = user_data[snapshot.uid]
            user_stats['process_count'] += 1
            user_stats['total_cpu_percent'] += snapshot.cpu_percent
            user_stats['total_memory_rss_kb'] += snapshot.memory_rss_kb
            user_stats['total_memory_vsz_kb'] += snapshot.memory_vsz_kb
        
        summaries = []
        for uid, stats in user_data.items():
            summary = UserSummary(
                timestamp=timestamp,
                uid=uid,
                username=stats['username'],
                process_count=stats['process_count'],
                total_cpu_percent=round(stats['total_cpu_percent'], 2),
                total_memory_rss_kb=stats['total_memory_rss_kb'],
                total_memory_vsz_kb=stats['total_memory_vsz_kb']
            )
            summaries.append(summary)
        
        return summaries
    
    def _store_data(self, 
                   snapshots: List[ProcessSnapshot], 
                   summaries: List[UserSummary]) -> None:
        """Store collected data in SQLite database.
        
        Args:
            snapshots: Process snapshots to store
            summaries: User summaries to store
        """
        try:
            with sqlite3.connect(self.db_path) as conn:
                # Store process snapshots
                if snapshots:
                    snapshot_data = [
                        (s.timestamp, s.pid, s.uid, s.username, s.command,
                         s.cpu_percent, s.memory_rss_kb, s.memory_vsz_kb, s.memory_pss_kb)
                        for s in snapshots
                    ]
                    
                    conn.executemany("""
                        INSERT INTO process_snapshots 
                        (timestamp, pid, uid, username, command, cpu_percent, 
                         memory_rss_kb, memory_vsz_kb, memory_pss_kb)
                        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
                    """, snapshot_data)
                
                # Store user summaries
                if summaries:
                    summary_data = [
                        (s.timestamp, s.uid, s.username, s.process_count,
                         s.total_cpu_percent, s.total_memory_rss_kb, s.total_memory_vsz_kb)
                        for s in summaries
                    ]
                    
                    conn.executemany("""
                        INSERT INTO user_summaries 
                        (timestamp, uid, username, process_count, total_cpu_percent,
                         total_memory_rss_kb, total_memory_vsz_kb)
                        VALUES (?, ?, ?, ?, ?, ?, ?)
                    """, summary_data)
                
                conn.commit()
                
        except sqlite3.Error as e:
            self.logger.error(f"Database error: {e}")
    
    def _cleanup_old_data(self) -> None:
        """Remove data older than retention period."""
        try:
            cutoff_time = int(time.time()) - (self.retention_days * 24 * 3600)
            
            with sqlite3.connect(self.db_path) as conn:
                # Clean process snapshots
                cursor = conn.execute(
                    "DELETE FROM process_snapshots WHERE timestamp < ?", 
                    (cutoff_time,)
                )
                deleted_snapshots = cursor.rowcount
                
                # Clean user summaries
                cursor = conn.execute(
                    "DELETE FROM user_summaries WHERE timestamp < ?", 
                    (cutoff_time,)
                )
                deleted_summaries = cursor.rowcount
                
                conn.commit()
                
                if deleted_snapshots > 0 or deleted_summaries > 0:
                    self.logger.info(
                        f"Cleaned up {deleted_snapshots} snapshots and "
                        f"{deleted_summaries} summaries older than {self.retention_days} days"
                    )
                    
        except sqlite3.Error as e:
            self.logger.error(f"Cleanup error: {e}")
    
    def _monitor_loop(self) -> None:
        """Main monitoring loop."""
        self.logger.info("Starting monitoring loop")
        
        while self.running:
            try:
                start_time = time.time()
                
                # Collect data
                snapshots, timestamp = self._collect_process_snapshots()
                summaries = self._aggregate_user_summaries(snapshots, timestamp)
                
                # Store data
                self._store_data(snapshots, summaries)
                
                # Log collection summary
                self.logger.info(
                    f"Collected {len(snapshots)} process snapshots, "
                    f"{len(summaries)} user summaries"
                )
                
                # Periodic cleanup (once per day)
                if timestamp % (24 * 3600) < self.sample_interval:
                    self._cleanup_old_data()
                
                # Sleep until next sample
                elapsed = time.time() - start_time
                sleep_time = max(0, self.sample_interval - elapsed)
                
                if sleep_time > 0:
                    time.sleep(sleep_time)
                else:
                    self.logger.warning(
                        f"Collection took {elapsed:.1f}s, longer than "
                        f"interval {self.sample_interval}s"
                    )
                    
            except Exception as e:
                self.logger.error(f"Error in monitoring loop: {e}")
                time.sleep(min(60, self.sample_interval))
    
    def start(self) -> None:
        """Start the monitoring process."""
        if self.running:
            self.logger.warning("Monitor already running")
            return
        
        if not self.target_users:
            self.logger.error("No target users specified")
            return
        
        self.running = True
        self.monitor_thread = threading.Thread(target=self._monitor_loop, daemon=True)
        self.monitor_thread.start()
        self.logger.info(f"Process monitor started, monitoring {len(self.target_users)} users")
    
    def stop(self) -> None:
        """Stop the monitoring process."""
        if not self.running:
            return
        
        self.logger.info("Stopping process monitor")
        self.running = False
        
        if self.monitor_thread:
            self.monitor_thread.join(timeout=10)
            if self.monitor_thread.is_alive():
                self.logger.warning("Monitor thread did not stop gracefully")


class ProcessReporter:
    """Process monitoring data reporter."""
    
    def __init__(self, db_path: str = "process_monitor.db"):
        """Initialize reporter.
        
        Args:
            db_path: SQLite database file path
        """
        self.db_path = db_path
    
    def get_user_summary_report(self, 
                               hours_back: int = 24,
                               uid: Optional[int] = None) -> List[Dict]:
        """Generate user summary report.
        
        Args:
            hours_back: Number of hours to look back
            uid: Specific user ID to report on (None for all)
            
        Returns:
            List of user summary data
        """
        cutoff_time = int(time.time()) - (hours_back * 3600)
        
        query = """
            SELECT uid, username, 
                   AVG(total_cpu_percent) as avg_cpu,
                   MAX(total_cpu_percent) as max_cpu,
                   AVG(total_memory_rss_kb) as avg_memory_mb,
                   MAX(total_memory_rss_kb) as max_memory_mb,
                   AVG(process_count) as avg_processes,
                   MAX(process_count) as max_processes,
                   COUNT(*) as sample_count
            FROM user_summaries 
            WHERE timestamp >= ?
        """
        
        params = [cutoff_time]
        
        if uid is not None:
            query += " AND uid = ?"
            params.append(uid)
        
        query += " GROUP BY uid, username ORDER BY avg_cpu DESC"
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, params)
            
            results = []
            for row in cursor:
                results.append({
                    'uid': row['uid'],
                    'username': row['username'],
                    'avg_cpu_percent': round(row['avg_cpu'], 2),
                    'max_cpu_percent': round(row['max_cpu'], 2),
                    'avg_memory_mb': round(row['avg_memory_mb'] / 1024, 1),
                    'max_memory_mb': round(row['max_memory_mb'] / 1024, 1),
                    'avg_processes': round(row['avg_processes'], 1),
                    'max_processes': row['max_processes'],
                    'sample_count': row['sample_count']
                })
            
            return results
    
    def get_top_processes_report(self, 
                                hours_back: int = 24,
                                limit: int = 20,
                                sort_by: str = 'cpu') -> List[Dict]:
        """Generate top processes report.
        
        Args:
            hours_back: Number of hours to look back
            limit: Maximum number of processes to return
            sort_by: Sort criterion ('cpu' or 'memory')
            
        Returns:
            List of top process data
        """
        cutoff_time = int(time.time()) - (hours_back * 3600)
        
        sort_column = 'avg_cpu' if sort_by == 'cpu' else 'avg_memory_mb'
        
        query = f"""
            SELECT pid, username, command,
                   AVG(cpu_percent) as avg_cpu,
                   MAX(cpu_percent) as max_cpu,
                   AVG(memory_rss_kb) as avg_memory_mb,
                   MAX(memory_rss_kb) as max_memory_mb,
                   COUNT(*) as sample_count,
                   MIN(timestamp) as first_seen,
                   MAX(timestamp) as last_seen
            FROM process_snapshots 
            WHERE timestamp >= ?
            GROUP BY pid, username, command 
            ORDER BY {sort_column} DESC
            LIMIT ?
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [cutoff_time, limit])
            
            results = []
            for row in cursor:
                results.append({
                    'pid': row['pid'],
                    'username': row['username'],
                    'command': row['command'][:80] + '...' if len(row['command']) > 80 else row['command'],
                    'avg_cpu_percent': round(row['avg_cpu'], 2),
                    'max_cpu_percent': round(row['max_cpu'], 2),
                    'avg_memory_mb': round(row['avg_memory_mb'] / 1024, 1),
                    'max_memory_mb': round(row['max_memory_mb'] / 1024, 1),
                    'sample_count': row['sample_count'],
                    'first_seen': datetime.fromtimestamp(row['first_seen']).strftime('%Y-%m-%d %H:%M'),
                    'last_seen': datetime.fromtimestamp(row['last_seen']).strftime('%Y-%m-%d %H:%M'),
                    'duration_hours': round((row['last_seen'] - row['first_seen']) / 3600, 1)
                })
            
            return results
    
    def get_time_series_data(self, 
                            uid: int,
                            hours_back: int = 24) -> List[Dict]:
        """Get time series data for a specific user.
        
        Args:
            uid: User ID
            hours_back: Number of hours to look back
            
        Returns:
            List of time series data points
        """
        cutoff_time = int(time.time()) - (hours_back * 3600)
        
        query = """
            SELECT timestamp, total_cpu_percent, total_memory_rss_kb, process_count
            FROM user_summaries 
            WHERE uid = ? AND timestamp >= ?
            ORDER BY timestamp
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [uid, cutoff_time])
            
            results = []
            for row in cursor:
                results.append({
                    'timestamp': row['timestamp'],
                    'datetime': datetime.fromtimestamp(row['timestamp']).strftime('%Y-%m-%d %H:%M:%S'),
                    'cpu_percent': row['total_cpu_percent'],
                    'memory_mb': round(row['total_memory_rss_kb'] / 1024, 1),
                    'process_count': row['process_count']
                })
            
            return results
    
    def print_user_summary_report(self, hours_back: int = 24) -> None:
        """Print formatted user summary report.
        
        Args:
            hours_back: Number of hours to look back
        """
        data = self.get_user_summary_report(hours_back)
        
        if not data:
            print("No data available for the specified time period.")
            return
        
        print(f"\n{'='*80}")
        print(f"USER RESOURCE SUMMARY - Last {hours_back} hours")
        print(f"{'='*80}")
        print(f"{'User':<15} {'Avg CPU%':<10} {'Max CPU%':<10} {'Avg Mem MB':<12} "
              f"{'Max Mem MB':<12} {'Avg Procs':<10} {'Samples':<8}")
        print(f"{'-'*80}")
        
        for row in data:
            print(f"{row['username']:<15} {row['avg_cpu_percent']:<10} "
                  f"{row['max_cpu_percent']:<10} {row['avg_memory_mb']:<12} "
                  f"{row['max_memory_mb']:<12} {row['avg_processes']:<10} "
                  f"{row['sample_count']:<8}")
    
    def print_top_processes_report(self, 
                                  hours_back: int = 24,
                                  limit: int = 10,
                                  sort_by: str = 'cpu') -> None:
        """Print formatted top processes report.
        
        Args:
            hours_back: Number of hours to look back
            limit: Maximum number of processes to show
            sort_by: Sort criterion ('cpu' or 'memory')
        """
        data = self.get_top_processes_report(hours_back, limit, sort_by)
        
        if not data:
            print("No process data available for the specified time period.")
            return
        
        sort_desc = "CPU Usage" if sort_by == 'cpu' else "Memory Usage"
        print(f"\n{'='*100}")
        print(f"TOP {limit} PROCESSES BY {sort_desc.upper()} - Last {hours_back} hours")
        print(f"{'='*100}")
        print(f"{'PID':<8} {'User':<12} {'Avg CPU%':<10} {'Max CPU%':<10} "
              f"{'Avg Mem MB':<12} {'Duration':<10} {'Command':<36}")
        print(f"{'-'*100}")
        
        for row in data:
            print(f"{row['pid']:<8} {row['username']:<12} {row['avg_cpu_percent']:<10} "
                  f"{row['max_cpu_percent']:<10} {row['avg_memory_mb']:<12} "
                  f"{row['duration_hours']}h{'':<7} {row['command']:<36}")


def signal_handler(signum, frame):
    """Handle shutdown signals gracefully."""
    print("\nReceived shutdown signal, stopping monitor...")
    global monitor
    if monitor:
        monitor.stop()
    sys.exit(0)


def main():
    """Main entry point."""
    parser = argparse.ArgumentParser(description='Process Resource Monitor')
    parser.add_argument('--users', '-u', required=True, nargs='+',
                       help='Usernames or UIDs to monitor')
    parser.add_argument('--interval', '-i', type=int, default=300,
                       help='Sampling interval in seconds (default: 300)')
    parser.add_argument('--db-path', '-d', default='process_monitor.db',
                       help='SQLite database path (default: process_monitor.db)')
    parser.add_argument('--retention-days', '-r', type=int, default=30,
                       help='Data retention period in days (default: 30)')
    parser.add_argument('--report-only', action='store_true',
                       help='Generate reports only, do not start monitoring')
    parser.add_argument('--report-hours', type=int, default=24,
                       help='Report time period in hours (default: 24)')
    
    args = parser.parse_args()
    
    if args.report_only:
        # Generate reports
        reporter = ProcessReporter(args.db_path)
        reporter.print_user_summary_report(args.report_hours)
        reporter.print_top_processes_report(args.report_hours, limit=15, sort_by='cpu')
        reporter.print_top_processes_report(args.report_hours, limit=15, sort_by='memory')
        return
    
    # Start monitoring
    global monitor
    monitor = ProcessMonitor(
        db_path=args.db_path,
        sample_interval=args.interval,
        retention_days=args.retention_days
    )
    
    # Setup signal handlers
    signal.signal(signal.SIGINT, signal_handler)
    signal.signal(signal.SIGTERM, signal_handler)
    
    # Add target users
    monitor.add_target_users(args.users)
    
    # Start monitoring
    monitor.start()
    
    print(f"Process monitor started. Monitoring users: {', '.join(args.users)}")
    print(f"Sampling interval: {args.interval} seconds")
    print(f"Database: {args.db_path}")
    print("Press Ctrl+C to stop...")
    
    # Keep main thread alive
    try:
        while monitor.running:
            time.sleep(1)
    except KeyboardInterrupt:
        print("\nShutting down...")
        monitor.stop()


if __name__ == "__main__":
    main()
```

### ProcRec1.2
```python
#!/usr/bin/env python3
"""Usage examples and advanced reporting for the Process Monitor system.

This module demonstrates various ways to use the ProcessMonitor and ProcessReporter
classes, including custom reporting, data export, and alerting scenarios.
"""

import sqlite3
import json
import csv
import sys
from datetime import datetime, timedelta
from typing import Dict, List, Optional
from process_monitor import ProcessMonitor, ProcessReporter


class AdvancedReporter(ProcessReporter):
    """Extended reporter with additional analysis capabilities."""
    
    def get_resource_trends(self, 
                           uid: int, 
                           days_back: int = 7) -> Dict[str, List]:
        """Analyze resource usage trends over time.
        
        Args:
            uid: User ID to analyze
            days_back: Number of days to analyze
            
        Returns:
            Dictionary containing trend analysis
        """
        cutoff_time = int((datetime.now() - timedelta(days=days_back)).timestamp())
        
        query = """
            SELECT 
                DATE(datetime(timestamp, 'unixepoch')) as date,
                AVG(total_cpu_percent) as avg_cpu,
                MAX(total_cpu_percent) as max_cpu,
                AVG(total_memory_rss_kb) as avg_memory_kb,
                MAX(total_memory_rss_kb) as max_memory_kb,
                AVG(process_count) as avg_processes
            FROM user_summaries 
            WHERE uid = ? AND timestamp >= ?
            GROUP BY DATE(datetime(timestamp, 'unixepoch'))
            ORDER BY date
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [uid, cutoff_time])
            
            dates = []
            avg_cpu = []
            max_cpu = []
            avg_memory = []
            max_memory = []
            avg_processes = []
            
            for row in cursor:
                dates.append(row['date'])
                avg_cpu.append(round(row['avg_cpu'], 2))
                max_cpu.append(round(row['max_cpu'], 2))
                avg_memory.append(round(row['avg_memory_kb'] / 1024, 1))
                max_memory.append(round(row['max_memory_kb'] / 1024, 1))
                avg_processes.append(round(row['avg_processes'], 1))
            
            return {
                'dates': dates,
                'avg_cpu': avg_cpu,
                'max_cpu': max_cpu,
                'avg_memory_mb': avg_memory,
                'max_memory_mb': max_memory,
                'avg_processes': avg_processes
            }
    
    def find_resource_spikes(self, 
                            hours_back: int = 24,
                            cpu_threshold: float = 80.0,
                            memory_threshold_gb: float = 4.0) -> List[Dict]:
        """Find resource usage spikes above thresholds.
        
        Args:
            hours_back: Number of hours to analyze
            cpu_threshold: CPU percentage threshold
            memory_threshold_gb: Memory threshold in GB
            
        Returns:
            List of spike events
        """
        cutoff_time = int((datetime.now() - timedelta(hours=hours_back)).timestamp())
        memory_threshold_kb = memory_threshold_gb * 1024 * 1024
        
        query = """
            SELECT timestamp, uid, username, total_cpu_percent, 
                   total_memory_rss_kb, process_count,
                   datetime(timestamp, 'unixepoch') as event_time
            FROM user_summaries 
            WHERE timestamp >= ? 
              AND (total_cpu_percent >= ? OR total_memory_rss_kb >= ?)
            ORDER BY timestamp DESC
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [cutoff_time, cpu_threshold, memory_threshold_kb])
            
            spikes = []
            for row in cursor:
                spike_type = []
                if row['total_cpu_percent'] >= cpu_threshold:
                    spike_type.append(f"CPU: {row['total_cpu_percent']:.1f}%")
                if row['total_memory_rss_kb'] >= memory_threshold_kb:
                    spike_type.append(f"Memory: {row['total_memory_rss_kb']/1024/1024:.1f}GB")
                
                spikes.append({
                    'timestamp': row['timestamp'],
                    'event_time': row['event_time'],
                    'uid': row['uid'],
                    'username': row['username'],
                    'spike_type': ', '.join(spike_type),
                    'cpu_percent': row['total_cpu_percent'],
                    'memory_gb': round(row['total_memory_rss_kb'] / 1024 / 1024, 2),
                    'process_count': row['process_count']
                })
            
            return spikes
    
    def get_process_lifecycle_report(self, 
                                   hours_back: int = 24,
                                   min_duration_minutes: int = 30) -> List[Dict]:
        """Analyze process lifecycle patterns.
        
        Args:
            hours_back: Number of hours to analyze
            min_duration_minutes: Minimum process duration to include
            
        Returns:
            List of process lifecycle data
        """
        cutoff_time = int((datetime.now() - timedelta(hours=hours_back)).timestamp())
        min_duration_seconds = min_duration_minutes * 60
        
        query = """
            SELECT pid, username, command,
                   MIN(timestamp) as start_time,
                   MAX(timestamp) as end_time,
                   MAX(timestamp) - MIN(timestamp) as duration_seconds,
                   AVG(cpu_percent) as avg_cpu,
                   MAX(cpu_percent) as max_cpu,
                   AVG(memory_rss_kb) as avg_memory_kb,
                   MAX(memory_rss_kb) as max_memory_kb,
                   COUNT(*) as sample_count
            FROM process_snapshots 
            WHERE timestamp >= ?
            GROUP BY pid, username, command
            HAVING duration_seconds >= ?
            ORDER BY duration_seconds DESC
        """
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [cutoff_time, min_duration_seconds])
            
            processes = []
            for row in cursor:
                processes.append({
                    'pid': row['pid'],
                    'username': row['username'],
                    'command': row['command'][:60] + '...' if len(row['command']) > 60 else row['command'],
                    'start_time': datetime.fromtimestamp(row['start_time']).strftime('%H:%M:%S'),
                    'end_time': datetime.fromtimestamp(row['end_time']).strftime('%H:%M:%S'),
                    'duration_minutes': round(row['duration_seconds'] / 60, 1),
                    'avg_cpu_percent': round(row['avg_cpu'], 2),
                    'max_cpu_percent': round(row['max_cpu'], 2),
                    'avg_memory_mb': round(row['avg_memory_kb'] / 1024, 1),
                    'max_memory_mb': round(row['max_memory_kb'] / 1024, 1),
                    'sample_count': row['sample_count']
                })
            
            return processes
    
    def export_to_csv(self, 
                     filename: str, 
                     table: str = 'user_summaries',
                     hours_back: int = 24) -> None:
        """Export data to CSV file.
        
        Args:
            filename: Output CSV filename
            table: Database table to export ('user_summaries' or 'process_snapshots')
            hours_back: Number of hours to export
        """
        cutoff_time = int((datetime.now() - timedelta(hours=hours_back)).timestamp())
        
        if table == 'user_summaries':
            query = """
                SELECT timestamp, 
                       datetime(timestamp, 'unixepoch') as event_time,
                       uid, username, process_count, total_cpu_percent,
                       total_memory_rss_kb, total_memory_vsz_kb
                FROM user_summaries 
                WHERE timestamp >= ?
                ORDER BY timestamp, uid
            """
        elif table == 'process_snapshots':
            query = """
                SELECT timestamp,
                       datetime(timestamp, 'unixepoch') as event_time,
                       pid, uid, username, command, cpu_percent,
                       memory_rss_kb, memory_vsz_kb, memory_pss_kb
                FROM process_snapshots 
                WHERE timestamp >= ?
                ORDER BY timestamp, pid
            """
        else:
            raise ValueError(f"Unknown table: {table}")
        
        with sqlite3.connect(self.db_path) as conn:
            conn.row_factory = sqlite3.Row
            cursor = conn.execute(query, [cutoff_time])
            
            with open(filename, 'w', newline='') as csvfile:
                # Get column names from first row
                first_row = cursor.fetchone()
                if first_row:
                    fieldnames = list(first_row.keys())
                    writer = csv.DictWriter(csvfile, fieldnames=fieldnames)
                    writer.writeheader()
                    
                    # Write first row
                    writer.writerow(dict(first_row))
                    
                    # Write remaining rows
                    for row in cursor:
                        writer.writerow(dict(row))
        
        print(f"Data exported to {filename}")
    
    def export_to_json(self, 
                      filename: str, 
                      include_trends: bool = True,
                      hours_back: int = 24) -> None:
        """Export comprehensive data to JSON file.
        
        Args:
            filename: Output JSON filename
            include_trends: Whether to include trend analysis
            hours_back: Number of hours to export
        """
        export_data = {
            'export_timestamp': datetime.now().isoformat(),
            'hours_back': hours_back,
            'user_summaries': self.get_user_summary_report(hours_back),
            'top_processes_cpu': self.get_top_processes_report(hours_back, 20, 'cpu'),
            'top_processes_memory': self.get_top_processes_report(hours_back, 20, 'memory'),
            'resource_spikes': self.find_resource_spikes(hours_back)
        }
        
        if include_trends:
            # Add trend data for each user
            user_trends = {}
            for user in export_data['user_summaries']:
                trends = self.get_resource_trends(user['uid'], days_back=7)
                user_trends[user['username']] = trends
            export_data['user_trends'] = user_trends
        
        with open(filename, 'w') as jsonfile:
            json.dump(export_data, jsonfile, indent=2, default=str)
        
        print(f"Data exported to {filename}")
    
    def print_spike_alerts(self, 
                          hours_back: int = 1,
                          cpu_threshold: float = 80.0,
                          memory_threshold_gb: float = 4.0) -> None:
        """Print resource spike alerts.
        
        Args:
            hours_back: Number of hours to check
            cpu_threshold: CPU percentage threshold
            memory_threshold_gb: Memory threshold in GB
        """
        spikes = self.find_resource_spikes(hours_back, cpu_threshold, memory_threshold_gb)
        
        if not spikes:
            print(f"No resource spikes detected in the last {hours_back} hour(s)")
            return
        
        print(f"\n{'='*80}")
        print(f"RESOURCE SPIKE ALERTS - Last {hours_back} hour(s)")
        print(f"Thresholds: CPU >= {cpu_threshold}%, Memory >= {memory_threshold_gb}GB")
        print(f"{'='*80}")
        print(f"{'Time':<10} {'User':<12} {'Spike Type':<25} {'Processes':<10}")
        print(f"{'-'*80}")
        
        for spike in spikes:
            event_time = datetime.fromisoformat(spike['event_time'].replace(' ', 'T'))
            time_str = event_time.strftime('%H:%M:%S')
            
            print(f"{time_str:<10} {spike['username']:<12} {spike['spike_type']:<25} "
                  f"{spike['process_count']:<10}")
    
    def print_process_lifecycle_report(self, hours_back: int = 24) -> None:
        """Print process lifecycle analysis report.
        
        Args:
            hours_back: Number of hours to analyze
        """
        processes = self.get_process_lifecycle_report(hours_back)
        
        if not processes:
            print(f"No long-running processes found in the last {hours_back} hours")
            return
        
        print(f"\n{'='*120}")
        print(f"PROCESS LIFECYCLE REPORT - Last {hours_back} hours")
        print(f"{'='*120}")
        print(f"{'PID':<8} {'User':<12} {'Start':<9} {'End':<9} {'Duration':<10} "
              f"{'Avg CPU%':<10} {'Max Mem MB':<12} {'Command':<36}")
        print(f"{'-'*120}")
        
        for proc in processes[:20]:  # Limit to top 20
            print(f"{proc['pid']:<8} {proc['username']:<12} {proc['start_time']:<9} "
                  f"{proc['end_time']:<9} {proc['duration_minutes']}m{'':<7} "
                  f"{proc['avg_cpu_percent']:<10} {proc['max_memory_mb']:<12} "
                  f"{proc['command']:<36}")


def example_basic_usage():
    """Example: Basic monitoring setup and usage."""
    print("=== Basic Usage Example ===")
    
    # Create monitor instance
    monitor = ProcessMonitor(
        db_path="example_monitor.db",
        sample_interval=60,  # 1 minute for demo
        retention_days=7
    )
    
    # Add users to monitor
    target_users = ["apache", "nginx", "postgres", "1000", "1001"]  # Mix of names and UIDs
    monitor.add_target_users(target_users)
    
    # Start monitoring (in real usage, this would run continuously)
    print("Starting monitoring...")
    monitor.start()
    
    # Let it collect some samples (in real usage, run indefinitely)
    import time
    time.sleep(180)  # Run for 3 minutes for demo
    
    # Stop monitoring
    monitor.stop()
    print("Monitoring stopped")


def example_reporting():
    """Example: Various reporting capabilities."""
    print("\n=== Reporting Examples ===")
    
    reporter = AdvancedReporter("example_monitor.db")
    
    # Basic reports
    print("\n1. User Summary Report:")
    reporter.print_user_summary_report(hours_back=24)
    
    print("\n2. Top CPU Processes:")
    reporter.print_top_processes_report(hours_back=24, limit=10, sort_by='cpu')
    
    print("\n3. Top Memory Processes:")
    reporter.print_top_processes_report(hours_back=24, limit=10, sort_by='memory')
    
    # Advanced reports
    print("\n4. Resource Spike Alerts:")
    reporter.print_spike_alerts(hours_back=24, cpu_threshold=50.0, memory_threshold_gb=2.0)
    
    print("\n5. Process Lifecycle Report:")
    reporter.print_process_lifecycle_report(hours_back=24)
    
    # Data export examples
    print("\n6. Data Export:")
    reporter.export_to_csv("user_summaries.csv", "user_summaries", hours_back=24)
    reporter.export_to_csv("process_snapshots.csv", "process_snapshots", hours_back=24)
    reporter.export_to_json("monitoring_report.json", include_trends=True, hours_back=24)


def example_custom_analysis():
    """Example: Custom data analysis."""
    print("\n=== Custom Analysis Example ===")
    
    reporter = AdvancedReporter("example_monitor.db")
    
    # Get raw data for custom processing
    user_data = reporter.get_user_summary_report(hours_back=24)
    
    if user_data:
        print("Custom Analysis Results:")
        print(f"Total users monitored: {len(user_data)}")
        
        # Find highest resource consumers
        max_cpu_user = max(user_data, key=lambda x: x['max_cpu_percent'])
        max_mem_user = max(user_data, key=lambda x: x['max_memory_mb'])
        
        print(f"Highest CPU user: {max_cpu_user['username']} ({max_cpu_user['max_cpu_percent']}%)")
        print(f"Highest Memory user: {max_mem_user['username']} ({max_mem_user['max_memory_mb']} MB)")
        
        # Calculate totals
        total_avg_cpu = sum(u['avg_cpu_percent'] for u in user_data)
        total_avg_mem = sum(u['avg_memory_mb'] for u in user_data)
        
        print(f"Total average CPU usage: {total_avg_cpu:.2f}%")
        print(f"Total average memory usage: {total_avg_mem:.1f} MB")


def example_alerting_system():
    """Example: Simple alerting system."""
    print("\n=== Alerting System Example ===")
    
    class SimpleAlerter:
        """Simple alerting system for resource monitoring."""
        
        def __init__(self, db_path: str):
            self.reporter = AdvancedReporter(db_path)
        
        def check_alerts(self) -> List[str]:
            """Check for alert conditions and return alert messages."""
            alerts = []
            
            # Check for recent resource spikes
            spikes = self.reporter.find_resource_spikes(
                hours_back=1, 
                cpu_threshold=80.0, 
                memory_threshold_gb=4.0
            )
            
            for spike in spikes:
                alerts.append(
                    f"Resource spike detected for user {spike['username']}: "
                    f"{spike['spike_type']} at {spike['event_time']}"
                )
            
            # Check for users with consistently high usage
            user_data = self.reporter.get_user_summary_report(hours_back=6)
            for user in user_data:
                if user['avg_cpu_percent'] > 50.0:
                    alerts.append(
                        f"High CPU usage alert: {user['username']} averaging "
                        f"{user['avg_cpu_percent']}% over last 6 hours"
                    )
                
                if user['avg_memory_mb'] > 2048:
                    alerts.append(
                        f"High memory usage alert: {user['username']} averaging "
                        f"{user['avg_memory_mb']} MB over last 6 hours"
                    )
            
            return alerts
        
        def run_alert_check(self):
            """Run alert check and display results."""
            alerts = self.check_alerts()
            
            if alerts:
                print("🚨 ALERTS DETECTED:")
                for i, alert in enumerate(alerts, 1):
                    print(f"{i}. {alert}")
            else:
                print("✅ No alerts detected")
    
    # Create and run alerter
    alerter = SimpleAlerter("example_monitor.db")
    alerter.run_alert_check()


def main():
    """Run all examples."""
    print("Process Monitor - Usage Examples")
    print("=" * 50)
    
    # Note: In real usage, you would run these separately
    # example_basic_usage()  # Uncomment to run actual monitoring
    example_reporting()
    example_custom_analysis()
    example_alerting_system()
    
    print("\n" + "=" * 50)
    print("Examples completed. Check generated files:")
    print("- user_summaries.csv")
    print("- process_snapshots.csv") 
    print("- monitoring_report.json")


if __name__ == "__main__":
    main()
    
```
### ProcRec1.3
```python
#!/usr/bin/env python3
"""Test suite for the Process Monitor system.

Comprehensive pytest test suite covering ProcessMonitor, ProcessReporter,
and AdvancedReporter functionality with fixtures and parameterized tests.
"""

import pytest
import sqlite3
import tempfile
import os
import time
import threading
from unittest.mock import mock_open, patch, MagicMock
from pathlib import Path
from datetime import datetime, timedelta

# Import modules under test
from process_monitor import ProcessMonitor, ProcessReporter, ProcessSnapshot, UserSummary, ProcessStats
from usage_examples import AdvancedReporter


class TestProcessMonitor:
    """Test cases for ProcessMonitor class."""
    
    @pytest.fixture
    def temp_db(self):
        """Create temporary database for testing."""
        fd, db_path = tempfile.mkstemp(suffix='.db')
        os.close(fd)
        yield db_path
        try:
            os.unlink(db_path)
        except OSError:
            pass
    
    @pytest.fixture
    def monitor(self, temp_db):
        """Create ProcessMonitor instance for testing."""
        return ProcessMonitor(
            db_path=temp_db,
            sample_interval=1,
            retention_days=1
        )
    
    @pytest.fixture
    def sample_process_stats(self):
        """Generate sample ProcessStats for testing."""
        return ProcessStats(
            pid=1234,
            comm="test_process",
            state="R",
            utime=100,
            stime=50,
            vsz=1024000,
            rss=512
        )
    
    def test_init_creates_database_tables(self, temp_db):
        """Test database initialization creates required tables."""
        monitor = ProcessMonitor(db_path=temp_db)
        
        with sqlite3.connect(temp_db) as conn:
            cursor = conn.execute("SELECT name FROM sqlite_master WHERE type='table'")
            tables = [row[0] for row in cursor.fetchall()]
            
        assert 'process_snapshots' in tables
        assert 'user_summaries' in tables
    
    def test_add_target_users_by_name(self, monitor):
        """Test adding target users by username."""
        with patch('pwd.getpwnam') as mock_getpwnam:
            mock_getpwnam.return_value.pw_uid = 1000
            
            monitor.add_target_users(['testuser'])
            
            assert 1000 in monitor.target_users
            assert monitor.username_cache[1000] == 'testuser'
    
    def test_add_target_users_by_uid(self, monitor):
        """Test adding target users by UID."""
        with patch('pwd.getpwuid') as mock_getpwuid:
            mock_getpwuid.return_value.pw_name = 'testuser'
            
            monitor.add_target_users(['1000'])
            
            assert 1000 in monitor.target_users
            assert monitor.username_cache[1000] == 'testuser'
    
    def test_add_invalid_user_logs_error(self, monitor, caplog):
        """Test adding invalid user logs appropriate error."""
        with patch('pwd.getpwnam', side_effect=KeyError("user not found")):
            monitor.add_target_users(['nonexistent'])
            
        assert "Failed to resolve user 'nonexistent'" in caplog.text
        assert len(monitor.target_users) == 0
    
    @pytest.mark.parametrize("stat_content,expected", [
        ("1234 (test) R 1 1 1 0 0 0 0 0 0 100 50 0 0 0 0 0 0 0 0 0 0 1024000 512", 
         ProcessStats(1234, "test", "R", 100, 50, 1024000, 512)),
        ("5678 (complex name) S 1 1 1 0 0 0 0 0 0 200 100 0 0 0 0 0 0 0 0 0 0 2048000 1024",
         ProcessStats(5678, "complex name", "S", 200, 100, 2048000, 1024))
    ])
    def test_get_process_stats_parsing(self, monitor, stat_content, expected):
        """Test process stat file parsing with various formats."""
        with patch('builtins.open', mock_open(read_data=stat_content)):
            result = monitor._get_process_stats(1234)
            
        assert result == expected
    
    def test_get_process_stats_file_not_found(self, monitor):
        """Test handling of missing process stat file."""
        with patch('builtins.open', side_effect=IOError("File not found")):
            result = monitor._get_process_stats(9999)
            
        assert result is None
    
    def test_get_process_memory_details(self, monitor):
        """Test memory details parsing from status file."""
        status_content = """VmRSS:    1024 kB
VmSize:   2048 kB  
VmPSS:     512 kB
Other:     value"""
        
        with patch('builtins.open', mock_open(read_data=status_content)):
            result = monitor._get_process_memory_details(1234)
            
        expected = {'VmRSS': 1024, 'VmSize': 2048, 'VmPSS': 512}
        assert result == expected
    
    def test_get_process_uid(self, monitor):
        """Test UID extraction from status file."""
        status_content = "Uid:\t1000\t1000\t1000\t1000"
        
        with patch('builtins.open', mock_open(read_data=status_content)):
            result = monitor._get_process_uid(1234)
            
        assert result == 1000
    
    def test_get_process_command(self, monitor):
        """Test command line extraction."""
        cmdline_content = b"/usr/bin/python3\x00script.py\x00--arg\x00"
        
        with patch('builtins.open', mock_open(read_data=cmdline_content)):
            result = monitor._get_process_command(1234)
            
        assert result == "/usr/bin/python3 script.py --arg"
    
    def test_calculate_cpu_percent(self, monitor, sample_process_stats):
        """Test CPU percentage calculation."""
        previous_stats = ProcessStats(
            pid=1234,
            comm="test_process", 
            state="R",
            utime=50,
            stime=25,
            vsz=1024000,
            rss=512
        )
        
        # Mock clock ticks per second
        monitor.clock_ticks = 100
        time_delta = 1.0  # 1 second
        
        result = monitor._calculate_cpu_percent(sample_process_stats, previous_stats, time_delta)
        
        # CPU time delta: (100+50) - (50+25) = 75 ticks
        # Percentage: 75 / 100 / 1.0 * 100 = 75%
        assert result == 75.0
    
    def test_calculate_cpu_percent_no_previous(self, monitor, sample_process_stats):
        """Test CPU percentage calculation with no previous data."""
        result = monitor._calculate_cpu_percent(sample_process_stats, None, 1.0)
        assert result == 0.0
    
    def test_store_data(self, monitor, temp_db):
        """Test data storage in database."""
        snapshots = [
            ProcessSnapshot(
                timestamp=1234567890,
                pid=1000,
                uid=1001,
                username="testuser",
                command="test command",
                cpu_percent=25.5,
                memory_rss_kb=1024,
                memory_vsz_kb=2048,
                memory_pss_kb=512
            )
        ]
        
        summaries = [
            UserSummary(
                timestamp=1234567890,
                uid=1001,
                username="testuser",
                process_count=1,
                total_cpu_percent=25.5,
                total_memory_rss_kb=1024,
                total_memory_vsz_kb=2048
            )
        ]
        
        monitor._store_data(snapshots, summaries)
        
        # Verify data was stored
        with sqlite3.connect(temp_db) as conn:
            # Check process snapshots
            cursor = conn.execute("SELECT COUNT(*) FROM process_snapshots")
            assert cursor.fetchone()[0] == 1
            
            # Check user summaries  
            cursor = conn.execute("SELECT COUNT(*) FROM user_summaries")
            assert cursor.fetchone()[0] == 1
    
    def test_cleanup_old_data(self, monitor, temp_db):
        """Test data cleanup functionality."""
        # Insert old data
        old_timestamp = int(time.time()) - (40 * 24 * 3600)  # 40 days old
        recent_timestamp = int(time.time()) - (10 * 24 * 3600)  # 10 days old
        
        with sqlite3.connect(temp_db) as conn:
            # Insert old and recent data
            conn.execute("""
                INSERT INTO process_snapshots 
                (timestamp, pid, uid, username, command, cpu_percent, 
                 memory_rss_kb, memory_vsz_kb, memory_pss_kb)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (old_timestamp, 1000, 1001, "test", "old_command", 10.0, 100, 200, 50))
            
            conn.execute("""
                INSERT INTO process_snapshots 
                (timestamp, pid, uid, username, command, cpu_percent, 
                 memory_rss_kb, memory_vsz_kb, memory_pss_kb)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (recent_timestamp, 1001, 1001, "test", "recent_command", 20.0, 200, 400, 100))
            
            conn.execute("""
                INSERT INTO user_summaries 
                (timestamp, uid, username, process_count, total_cpu_percent,
                 total_memory_rss_kb, total_memory_vsz_kb)
                VALUES (?, ?, ?, ?, ?, ?, ?)
            """, (old_timestamp, 1001, "test", 1, 10.0, 100, 200))
            
            conn.commit()
        
        # Run cleanup
        monitor._cleanup_old_data()
        
        # Verify old data was removed, recent data remains
        with sqlite3.connect(temp_db) as conn:
            cursor = conn.execute("SELECT COUNT(*) FROM process_snapshots")
            assert cursor.fetchone()[0] == 1
            
            cursor = conn.execute("SELECT COUNT(*) FROM user_summaries")
            assert cursor.fetchone()[0] == 0  # Old summary should be deleted
    
    def test_start_stop_monitor(self, monitor):
        """Test starting and stopping the monitor."""
        monitor.add_target_users(['1000'])
        
        # Start monitor
        monitor.start()
        assert monitor.running is True
        assert monitor.monitor_thread is not None
        
        # Let it run briefly
        time.sleep(0.1)
        
        # Stop monitor
        monitor.stop()
        assert monitor.running is False


class TestProcessReporter:
    """Test cases for ProcessReporter class."""
    
    @pytest.fixture
    def temp_db_with_data(self):
        """Create temporary database with sample data."""
        fd, db_path = tempfile.mkstemp(suffix='.db')
        os.close(fd)
        
        # Initialize database
        monitor = ProcessMonitor(db_path=db_path)
        
        # Insert sample data
        current_time = int(time.time())
        with sqlite3.connect(db_path) as conn:
            # Sample process snapshots
            sample_snapshots = [
                (current_time - 3600, 1000, 1001, "user1", "process1", 25.5, 1024, 2048, 512),
                (current_time - 3600, 1001, 1001, "user1", "process2", 15.0, 512, 1024, 256),
                (current_time - 3600, 1002, 1002, "user2", "process3", 45.2, 2048, 4096, 1024),
                (current_time - 1800, 1000, 1001, "user1", "process1", 30.0, 1100, 2200, 550),
                (current_time - 1800, 1003, 1002, "user2", "process4", 60.1, 3072, 6144, 1536),
            ]
            
            conn.executemany("""
                INSERT INTO process_snapshots 
                (timestamp, pid, uid, username, command, cpu_percent, 
                 memory_rss_kb, memory_vsz_kb, memory_pss_kb)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, sample_snapshots)
            
            # Sample user summaries
            sample_summaries = [
                (current_time - 3600, 1001, "user1", 2, 40.5, 1536, 3072),
                (current_time - 3600, 1002, "user2", 1, 45.2, 2048, 4096),
                (current_time - 1800, 1001, "user1", 1, 30.0, 1100, 2200),
                (current_time - 1800, 1002, "user2", 1, 60.1, 3072, 6144),
            ]
            
            conn.executemany("""
                INSERT INTO user_summaries 
                (timestamp, uid, username, process_count, total_cpu_percent,
                 total_memory_rss_kb, total_memory_vsz_kb)
                VALUES (?, ?, ?, ?, ?, ?, ?)
            """, sample_summaries)
            
            conn.commit()
        
        yield db_path
        
        try:
            os.unlink(db_path)
        except OSError:
            pass
    
    @pytest.fixture
    def reporter(self, temp_db_with_data):
        """Create ProcessReporter instance with test data."""
        return ProcessReporter(temp_db_with_data)
    
    def test_get_user_summary_report(self, reporter):
        """Test user summary report generation."""
        result = reporter.get_user_summary_report(hours_back=24)
        
        assert len(result) == 2  # Two users in test data
        
        # Check structure of results
        for user_data in result:
            required_keys = [
                'uid', 'username', 'avg_cpu_percent', 'max_cpu_percent',
                'avg_memory_mb', 'max_memory_mb', 'avg_processes', 'max_processes',
                'sample_count'
            ]
            for key in required_keys:
                assert key in user_data
        
        # Results should be ordered by average CPU (descending)
        assert result[0]['avg_cpu_percent'] >= result[1]['avg_cpu_percent']
    
    def test_get_user_summary_report_specific_user(self, reporter):
        """Test user summary report for specific user."""
        result = reporter.get_user_summary_report(hours_back=24, uid=1001)
        
        assert len(result) == 1
        assert result[0]['uid'] == 1001
        assert result[0]['username'] == "user1"
    
    @pytest.mark.parametrize("sort_by,expected_order", [
        ("cpu", "avg_cpu"),
        ("memory", "avg_memory_mb")
    ])
    def test_get_top_processes_report_sorting(self, reporter, sort_by, expected_order):
        """Test top processes report with different sorting options."""
        result = reporter.get_top_processes_report(hours_back=24, limit=10, sort_by=sort_by)
        
        assert len(result) > 0
        
        # Verify sorting order
        if len(result) > 1:
            assert result[0][expected_order] >= result[1][expected_order]
    
    def test_get_time_series_data(self, reporter):
        """Test time series data retrieval."""
        result = reporter.get_time_series_data(uid=1001, hours_back=24)
        
        assert len(result) == 2  # Two data points for user1
        
        # Check structure
        for data_point in result:
            required_keys = ['timestamp', 'datetime', 'cpu_percent', 'memory_mb', 'process_count']
            for key in required_keys:
                assert key in data_point
        
        # Should be ordered by timestamp
        assert result[0]['timestamp'] <= result[1]['timestamp']
    
    def test_print_user_summary_report_no_data(self, capsys):
        """Test user summary report with no data."""
        # Create empty database
        fd, db_path = tempfile.mkstemp(suffix='.db')
        os.close(fd)
        
        try:
            reporter = ProcessReporter(db_path)
            reporter.print_user_summary_report(hours_back=24)
            
            captured = capsys.readouterr()
            assert "No data available" in captured.out
        finally:
            os.unlink(db_path)


class TestAdvancedReporter:
    """Test cases for AdvancedReporter class."""
    
    @pytest.fixture
    def temp_db_with_extended_data(self):
        """Create temporary database with extended sample data."""
        fd, db_path = tempfile.mkstemp(suffix='.db')
        os.close(fd)
        
        # Initialize database
        monitor = ProcessMonitor(db_path=db_path)
        
        # Insert extended sample data spanning multiple days
        base_time = int(time.time()) - (7 * 24 * 3600)  # 7 days ago
        
        with sqlite3.connect(db_path) as conn:
            # Generate data for 7 days
            for day in range(7):
                day_timestamp = base_time + (day * 24 * 3600)
                
                # Multiple samples per day
                for hour in range(0, 24, 6):  # Every 6 hours
                    timestamp = day_timestamp + (hour * 3600)
                    
                    # Sample process snapshots with varying resource usage
                    cpu_usage = 20 + (day * 5) + (hour / 24 * 10)  # Trending upward
                    memory_usage = 1000 + (day * 100)
                    
                    sample_snapshots = [
                        (timestamp, 1000 + hour, 1001, "user1", f"process_{hour}", 
                         cpu_usage, memory_usage, memory_usage * 2, memory_usage // 2),
                        (timestamp, 2000 + hour, 1002, "user2", f"process_{hour}", 
                         cpu_usage * 1.5, memory_usage * 1.5, memory_usage * 3, memory_usage),
                    ]
                    
                    conn.executemany("""
                        INSERT INTO process_snapshots 
                        (timestamp, pid, uid, username, command, cpu_percent, 
                         memory_rss_kb, memory_vsz_kb, memory_pss_kb)
                        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
                    """, sample_snapshots)
                    
                    # Sample user summaries
                    sample_summaries = [
                        (timestamp, 1001, "user1", 1, cpu_usage, memory_usage, memory_usage * 2),
                        (timestamp, 1002, "user2", 1, cpu_usage * 1.5, int(memory_usage * 1.5), memory_usage * 3),
                    ]
                    
                    conn.executemany("""
                        INSERT INTO user_summaries 
                        (timestamp, uid, username, process_count, total_cpu_percent,
                         total_memory_rss_kb, total_memory_vsz_kb)
                        VALUES (?, ?, ?, ?, ?, ?, ?)
                    """, sample_summaries)
            
            conn.commit()
        
        yield db_path
        
        try:
            os.unlink(db_path)
        except OSError:
            pass
    
    @pytest.fixture
    def advanced_reporter(self, temp_db_with_extended_data):
        """Create AdvancedReporter instance with extended test data."""
        return AdvancedReporter(temp_db_with_extended_data)
    
    def test_get_resource_trends(self, advanced_reporter):
        """Test resource trend analysis."""
        result = advanced_reporter.get_resource_trends(uid=1001, days_back=7)
        
        # Check structure
        required_keys = ['dates', 'avg_cpu', 'max_cpu', 'avg_memory_mb', 'max_memory_mb', 'avg_processes']
        for key in required_keys:
            assert key in result
            assert len(result[key]) > 0
        
        # All arrays should have same length
        lengths = [len(result[key]) for key in required_keys]
        assert all(length == lengths[0] for length in lengths)
    
    def test_find_resource_spikes(self, advanced_reporter):
        """Test resource spike detection."""
        # Use low thresholds to ensure we catch spikes in test data
        result = advanced_reporter.find_resource_spikes(
            hours_back=168,  # 7 days
            cpu_threshold=40.0,
            memory_threshold_gb=0.002  # 2MB
        )
        
        assert len(result) > 0  # Should find spikes with low thresholds
        
        # Check structure
        for spike in result:
            required_keys = ['timestamp', 'event_time', 'uid', 'username', 'spike_type', 
                           'cpu_percent', 'memory_gb', 'process_count']
            for key in required_keys:
                assert key in spike
    
    def test_get_process_lifecycle_report(self, advanced_reporter):
        """Test process lifecycle analysis."""
        result = advanced_reporter.get_process_lifecycle_report(
            hours_back=168,  # 7 days
            min_duration_minutes=1
        )
        
        assert len(result) > 0  # Should find processes in test data
        
        # Check structure
        for process in result:
            required_keys = ['pid', 'username', 'command', 'start_time', 'end_time',
                           'duration_minutes', 'avg_cpu_percent', 'max_cpu_percent',
                           'avg_memory_mb', 'max_memory_mb', 'sample_count']
            for key in required_keys:
                assert key in process
        
        # Should be sorted by duration (descending)
        if len(result) > 1:
            assert result[0]['duration_minutes'] >= result[1]['duration_minutes']
    
    def test_export_to_csv(self, advanced_reporter, temp_db_with_extended_data):
        """Test CSV export functionality."""
        with tempfile.NamedTemporaryFile(mode='w', suffix='.csv', delete=False) as temp_csv:
            csv_path = temp_csv.name
        
        try:
            # Test user summaries export
            advanced_reporter.export_to_csv(csv_path, 'user_summaries', hours_back=168)
            
            # Verify file was created and has content
            assert os.path.exists(csv_path)
            assert os.path.getsize(csv_path) > 0
            
            # Check CSV structure
            import csv
            with open(csv_path, 'r') as f:
                reader = csv.DictReader(f)
                rows = list(reader)
                assert len(rows) > 0
                
                # Check expected columns
                expected_columns = ['timestamp', 'event_time', 'uid', 'username', 
                                  'process_count', 'total_cpu_percent', 
                                  'total_memory_rss_kb', 'total_memory_vsz_kb']
                for col in expected_columns:
                    assert col in reader.fieldnames
        
        finally:
            try:
                os.unlink(csv_path)
            except OSError:
                pass
    
    def test_export_to_json(self, advanced_reporter):
        """Test JSON export functionality."""
        with tempfile.NamedTemporaryFile(mode='w', suffix='.json', delete=False) as temp_json:
            json_path = temp_json.name
        
        try:
            advanced_reporter.export_to_json(json_path, include_trends=True, hours_back=168)
            
            # Verify file was created and has content
            assert os.path.exists(json_path)
            assert os.path.getsize(json_path) > 0
            
            # Check JSON structure
            import json
            with open(json_path, 'r') as f:
                data = json.load(f)
                
            required_keys = ['export_timestamp', 'hours_back', 'user_summaries', 
                           'top_processes_cpu', 'top_processes_memory', 
                           'resource_spikes', 'user_trends']
            for key in required_keys:
                assert key in data
        
        finally:
            try:
                os.unlink(json_path)
            except OSError:
                pass
    
    def test_export_invalid_table(self, advanced_reporter):
        """Test CSV export with invalid table name."""
        with pytest.raises(ValueError, match="Unknown table"):
            advanced_reporter.export_to_csv("test.csv", "invalid_table")
    
    def test_print_spike_alerts_no_spikes(self, advanced_reporter, capsys):
        """Test spike alerts when no spikes are detected."""
        # Use very high thresholds to ensure no spikes
        advanced_reporter.print_spike_alerts(
            hours_back=1,
            cpu_threshold=999.0,
            memory_threshold_gb=999.0
        )
        
        captured = capsys.readouterr()
        assert "No resource spikes detected" in captured.out
    
    def test_print_process_lifecycle_report(self, advanced_reporter, capsys):
        """Test process lifecycle report output."""
        advanced_reporter.print_process_lifecycle_report(hours_back=168)
        
        captured = capsys.readouterr()
        assert "PROCESS LIFECYCLE REPORT" in captured.out
        assert "PID" in captured.out
        assert "User" in captured.out


class TestIntegration:
    """Integration tests for the complete monitoring system."""
    
    @pytest.fixture
    def integration_setup(self):
        """Setup complete monitoring system for integration testing."""
        fd, db_path = tempfile.mkstemp(suffix='.db')
        os.close(fd)
        
        monitor = ProcessMonitor(
            db_path=db_path,
            sample_interval=0.1,  # Very fast for testing
            retention_days=1
        )
        
        yield {
            'db_path': db_path,
            'monitor': monitor,
            'reporter': ProcessReporter(db_path),
            'advanced_reporter': AdvancedReporter(db_path)
        }
        
        try:
            if monitor.running:
                monitor.stop()
            os.unlink(db_path)
        except OSError:
            pass
    
    @patch('os.listdir')
    @patch('pathlib.Path.iterdir')
    @patch('builtins.open')
    def test_full_monitoring_cycle(self, mock_open, mock_iterdir, mock_listdir, integration_setup):
        """Test complete monitoring cycle from data collection to reporting."""
        setup = integration_setup
        monitor = setup['monitor']
        reporter = setup['reporter']
        
        # Mock /proc filesystem
        mock_iterdir.return_value = [MagicMock(name='1000', is_dir=lambda: True)]
        
        # Mock process files
        mock_files = {
            '/proc/1000/stat': "1000 (test) R 1 1 1 0 0 0 0 0 0 100 50 0 0 0 0 0 0 0 0 0 0 1024000 512",
            '/proc/1000/status': "Uid:\t1001\t1001\t1001\t1001\nVmRSS:\t1024 kB\nVmSize:\t2048 kB\nVmPSS:\t512 kB",
            '/proc/1000/cmdline': b"test_command\x00--arg\x00"
        }
        
        def mock_open_func(path, *args, **kwargs):
            if path in mock_files:
                if isinstance(mock_files[path], bytes):
                    return mock_open(read_data=mock_files[path]).return_value
                else:
                    return mock_open(read_data=mock_files[path]).return_value
            raise IOError(f"File not found: {path}")
        
        mock_open.side_effect = mock_open_func
        
        # Add target user
        with patch('pwd.getpwuid') as mock_getpwuid:
            mock_getpwuid.return_value.pw_name = 'testuser'
            monitor.add_target_users(['1001'])
        
        # Start monitoring
        monitor.start()
        
        # Let it collect some data
        time.sleep(0.5)
        
        # Stop monitoring
        monitor.stop()
        
        # Verify data was collected
        user_summaries = reporter.get_user_summary_report(hours_back=1)
        assert len(user_summaries) > 0
        assert user_summaries[0]['username'] == 'testuser'
    
    def test_error_handling_robustness(self, integration_setup):
        """Test system robustness under various error conditions."""
        setup = integration_setup
        monitor = setup['monitor']
        
        # Test with invalid user
        monitor.add_target_users(['nonexistent_user_99999'])
        
        # Should not crash
        monitor.start()
        time.sleep(0.1)
        monitor.stop()
        
        # Database should still be functional
        reporter = setup['reporter']
        result = reporter.get_user_summary_report(hours_back=1)
        assert isinstance(result, list)  # Should return empty list, not crash


@pytest.mark.performance
class TestPerformance:
    """Performance tests for monitoring system."""
    
    def test_large_process_list_performance(self):
        """Test performance with large number of processes."""
        # This would be a stress test for systems with many processes
        # Implementation would depend on specific performance requirements
        pass
    
    def test_database_query_performance(self):
        """Test database query performance with large datasets."""
        # This would test query performance with substantial data volumes
        # Implementation would depend on specific performance requirements
        pass


if __name__ == '__main__':
    # Run tests with coverage reporting
    pytest.main([
        __file__,
        '-v',
        '--tb=short',
        '--cov=process_monitor',
        '--cov=usage_examples',
        '--cov-report=term-missing',
        '--cov-report=html',
    ])
    
```

## ProcRec2
### ProcRec2.1
```python
#!/usr/bin/env python3
"""
stresshog.py — Controlled CPU and memory load generator.

Examples:
  # Max out 2 CPUs for 60s and hog 2 GiB
  python3 stresshog.py --cpus 2 --percent 100 --mem 2G --duration 60

  # Light CPU load (35%) across all cores, hog 512 MiB
  python3 stresshog.py -p 35 -m 512M

  # Allocate 70% of available RAM (respecting container cgroup cap), but keep 512 MiB free
  python3 stresshog.py --mem-pct 70 --mem-free 512M

  # Ignore cgroup cap (use physical RAM as the baseline)
  python3 stresshog.py --mem-pct 80 --no-cgroup

  # Pin workers to distinct cores on Linux and run 'nice'
  python3 stresshog.py --cpus 4 --affinity --nice 10
"""
from __future__ import annotations

import argparse
import math
import multiprocessing as mp
import os
import platform
import signal
import subprocess
import sys
import time
from typing import List, Optional

PAGE_SIZE = os.sysconf("SC_PAGE_SIZE") if hasattr(os, "sysconf") and "SC_PAGE_SIZE" in os.sysconf_names else 4096
class ChunkList(list):
    """List that allows instance attributes to stash housekeeping state."""
    pass

def get_allowed_cpus() -> list[int]:
    """Return the CPUs we’re allowed to run on (cpuset/affinity aware)."""
    if hasattr(os, "sched_getaffinity"):
        try:
            return sorted(os.sched_getaffinity(0))
        except Exception:
            pass
    return list(range(os.cpu_count() or 1))

def hybrid_sleep_until(t_end_ns: int) -> None:
    """
    Sleep most of the remaining time, then busy-spin the last ~100µs to avoid
    oversleep jitter. Uses perf_counter_ns for better resolution.
    """
    while True:
        now = time.perf_counter_ns()
        remaining = t_end_ns - now
        if remaining <= 0:
            return
        # For longer waits, let the OS sleep almost all of it.
        if remaining > 200_000:  # >200 µs
            # leave a small tail for spin
            time.sleep((remaining - 100_000) / 1e9)
        else:
            # final short spin
            while time.perf_counter_ns() < t_end_ns:
                pass
            return

        
# --------------------------- Parsing & Utilities ---------------------------



def parse_size(s: str) -> int:
    """
    Parse human-friendly sizes: 1024, 512K, 2M, 1.5G, 1T
    Uses binary powers (K=1024, M=1024^2, ...).
    """
    try:
        s = s.strip().upper().replace("IB", "")  # allow 'MiB', 'GiB'
        multipliers = {"K": 1024, "M": 1024**2, "G": 1024**3, "T": 1024**4}
        if s and s[-1] in multipliers:
            return int(float(s[:-1]) * multipliers[s[-1]])
        return int(float(s))
    except Exception as e:
        raise argparse.ArgumentTypeError(f"Invalid size '{s}': {e}")

def human(nbytes: int) -> str:
    units = ["B","KiB","MiB","GiB","TiB"]
    x = float(max(0, nbytes))
    for u in units:
        if x < 1024 or u == units[-1]:
            return f"{x:.2f} {u}"
        x /= 1024

def supports_affinity() -> bool:
    return hasattr(os, "sched_setaffinity") and hasattr(os, "getpid")

# --------------------------- RAM Introspection -----------------------------

def _linux_cgroup_limit_bytes() -> Optional[int]:
    """
    Return cgroup memory limit if set (v2 or v1), else None.
    """
    # cgroup v2 unified hierarchy
    try:
        p = "/sys/fs/cgroup/memory.max"
        if os.path.isfile(p):
            with open(p, "r") as f:
                s = f.read().strip()
            if s and s != "max":
                val = int(s)
                # Treat huge sentinel values as unlimited
                if val > 0 and val < (1 << 60):
                    return val
    except Exception:
        pass

    # cgroup v1
    try:
        p = "/sys/fs/cgroup/memory/memory.limit_in_bytes"
        if os.path.isfile(p):
            with open(p, "r") as f:
                val = int(f.read().strip())
            if val > 0 and val < (1 << 60):
                return val
    except Exception:
        pass

    return None

def _linux_memtotal_bytes() -> Optional[int]:
    try:
        with open("/proc/meminfo", "r") as f:
            for line in f:
                if line.startswith("MemTotal:"):
                    parts = line.split()
                    # value is in kB
                    return int(parts[1]) * 1024
    except Exception:
        return None
    return None

def _darwin_memtotal_bytes() -> Optional[int]:
    try:
        out = subprocess.check_output(["sysctl", "-n", "hw.memsize"], text=True).strip()
        return int(out)
    except Exception:
        return None

def _windows_memtotal_bytes() -> Optional[int]:
    try:
        import ctypes

        class MEMORYSTATUSEX(ctypes.Structure):
            _fields_ = [
                ("dwLength", ctypes.c_ulong),
                ("dwMemoryLoad", ctypes.c_ulong),
                ("ullTotalPhys", ctypes.c_ulonglong),
                ("ullAvailPhys", ctypes.c_ulonglong),
                ("ullTotalPageFile", ctypes.c_ulonglong),
                ("ullAvailPageFile", ctypes.c_ulonglong),
                ("ullTotalVirtual", ctypes.c_ulonglong),
                ("ullAvailVirtual", ctypes.c_ulonglong),
                ("sullAvailExtendedVirtual", ctypes.c_ulonglong),
            ]

        stat = MEMORYSTATUSEX()
        stat.dwLength = ctypes.sizeof(MEMORYSTATUSEX)
        ctypes.windll.kernel32.GlobalMemoryStatusEx(ctypes.byref(stat))
        return int(stat.ullTotalPhys)
    except Exception:
        return None

def total_physical_memory() -> int:
    """
    Best-effort total physical RAM in bytes (no third-party deps).
    """
    sysname = platform.system()
    if sysname == "Linux":
        v = _linux_memtotal_bytes()
        if v:
            return v
    elif sysname == "Darwin":
        v = _darwin_memtotal_bytes()
        if v:
            return v
    elif sysname == "Windows":
        v = _windows_memtotal_bytes()
        if v:
            return v

    # Fallback: try psutil if present (optional)
    try:
        import psutil  # type: ignore
        return int(psutil.virtual_memory().total)
    except Exception:
        pass

    # Last resort: a conservative 0 (caller must handle)
    return 0

def compute_mem_target_bytes(mem_arg: int, mem_pct: float, mem_free: int, cgroup_aware: bool, quiet: bool) -> int:
    """
    Decide how many bytes to allocate:
      1) If --mem is set (>0), use that (absolute mode).
      2) Else if --mem-pct is set (>0), allocate that percent of cap,
         where cap = physical RAM (or min(physical, cgroup limit) if cgroup-aware).
      3) Subtract --mem-free (floor at 0).
    """
    if mem_arg and mem_arg > 0:
        return max(0, mem_arg)

    # percent mode
    mem_pct = max(0.0, min(100.0, float(mem_pct)))
    if mem_pct <= 0.0:
        return 0

    phys = total_physical_memory()
    cap = phys

    cgroup_lim = None
    if cgroup_aware and platform.system() == "Linux":
        cgroup_lim = _linux_cgroup_limit_bytes()
        if cgroup_lim is not None:
            cap = min(cap, cgroup_lim)

    if cap <= 0:
        if not quiet:
            print("[warn] unable to determine RAM; skipping percent-based allocation", flush=True)
        return 0

    target = int(cap * (mem_pct / 100.0))
    target = max(0, target - max(0, mem_free))

    if not quiet:
        details = f"[mem] base={human(phys)}"
        if cgroup_aware and cgroup_lim:
            details += f", cgroup_cap={human(cgroup_lim)}"
        details += f", pct={mem_pct:.1f}%, free_reserve={human(mem_free)}, target={human(target)}"
        print(details, flush=True)

    return target

# --------------------------- CPU Worker -----------------------------------

def cpu_worker(stop_flag: mp.Value, load_percent: float, window_s: float,
               set_affinity_cpu: int | None, nice: int | None):
    """
    Deterministic CPU load generator:
    - Pins to a target CPU if requested.
    - Full-spin mode for ~100% load (>=99.5%).
    - For partial loads, a hybrid of busy-spin + short sleep to smooth jitter.
    """
    pid = os.getpid()

    # Niceness (Unix only)
    if nice is not None and hasattr(os, "nice"):
        try:
            os.nice(nice)
        except Exception:
            pass

    # Optional CPU affinity (Linux)
    if set_affinity_cpu is not None and supports_affinity():
        try:
            os.sched_setaffinity(pid, {set_affinity_cpu})
        except Exception:
            pass

    busy_frac = max(0.0, min(1.0, float(load_percent) / 100.0))
    # Keep windows reasonably small for smoother control; enforce >=1ms
    window_ns = max(1_000_000, int(max(1e-6, float(window_s)) * 1e9))

    # Fast path: ~100% load => pure spin (with occasional stop checks)
    if busy_frac >= 0.995:
        dummy = 0.0
        # Read without lock; acceptable for a stop flag
        while stop_flag.value:
            dummy += math.sqrt(dummy + 1.23456789)
            if dummy > 1e12:
                dummy = 0.0
        return

    # Duty-cycle mode with high-resolution timing and hybrid sleep
    dummy = 0.0
    check_counter = 0
    while stop_flag.value:
        t0 = time.perf_counter_ns()
        t_busy_end = t0 + int(window_ns * busy_frac)

        # Busy portion
        while time.perf_counter_ns() < t_busy_end:
            dummy += math.sqrt(dummy + 1.23456789)
            if dummy > 1e12:
                dummy = 0.0
            # Cheap periodic stop check to remain responsive
            check_counter += 1
            if (check_counter & 0x3FFF) == 0 and not stop_flag.value:
                return

        # Sleep/spin for the remainder of the window
        t_end = t0 + window_ns
        hybrid_sleep_until(t_end)


# --------------------------- Memory Hogger --------------------------------

def allocate_and_touch(total_bytes: int, chunk_bytes: int, touch_every_s: float, verbose: bool) -> List[bytearray]:
    """
    Allocate memory in chunks, touch each page to fault it in, and periodically
    re-touch to keep it hot.
    """
    if total_bytes <= 0:
        return ChunkList()

    chunks = ChunkList()
    allocated = 0
    idx = 0
    try:
        while allocated < total_bytes:
            want = min(chunk_bytes, total_bytes - allocated)
            blk = bytearray(want)
            # Touch each page so it becomes resident
            step = PAGE_SIZE
            for i in range(0, want, step):
                blk[i] = (blk[i] + 1) & 0xFF
            chunks.append(blk)
            allocated += want
            idx += 1
            if verbose:
                print(f"[mem] allocated {idx} chunks, total {human(allocated)}", flush=True)
    except MemoryError:
        if verbose:
            print(f"[mem] MemoryError: capped at {human(allocated)}", flush=True)

    # Start a background toucher in a daemon thread to keep pages hot
    import threading
    stop_evt = threading.Event()

    def toucher():
        while not stop_evt.is_set():
            for blk in chunks:
                sz = len(blk)
                for i in range(0, sz, PAGE_SIZE):
                    blk[i] = (blk[i] + 1) & 0xFF
            stop_evt.wait(touch_every_s)

    thr = threading.Thread(target=toucher, daemon=True)
    thr.start()

    # Stash stopper for cleanup
    chunks._toucher_stop_evt = stop_evt  # type: ignore[attr-defined]
    chunks._toucher_thread = thr         # type: ignore[attr-defined]

    return chunks

def free_chunks(chunks: List[bytearray]):
    if not chunks:
        return
    stop_evt = getattr(chunks, "_toucher_stop_evt", None)
    thr = getattr(chunks, "_toucher_thread", None)
    if stop_evt is not None:
        stop_evt.set()
    if thr is not None:
        thr.join(timeout=1.0)
    chunks.clear()

# --------------------------- Main -----------------------------------------

def main():
    parser = argparse.ArgumentParser(
        description="Generate controlled CPU and memory load.",
        formatter_class=argparse.ArgumentDefaultsHelpFormatter,
    )
    parser.add_argument("-c", "--cpus", type=int, default=os.cpu_count() or 1,
                        help="Number of CPU worker processes to launch")
    parser.add_argument("-p", "--percent", type=float, default=100.0,
                        help="Target CPU load per worker (0-100)")
    # Absolute and percent memory modes:
    parser.add_argument("-m", "--mem", type=parse_size, default=0,
                        help="Memory to allocate (absolute), e.g., 512M, 2G")
    parser.add_argument("--mem-pct", type=float, default=0.0,
                        help="Percent of available RAM to allocate (cgroup-aware on Linux)")
    parser.add_argument("--mem-free", type=parse_size, default=0,
                        help="Leave this much RAM free when using --mem-pct (e.g., 512M)")
    parser.add_argument("--no-cgroup", action="store_true",
                        help="Ignore Linux cgroup memory caps when computing --mem-pct")
    # Misc controls:
    parser.add_argument("--duration", type=float, default=0.0,
                        help="Time limit in seconds; 0 means run until interrupted")
    parser.add_argument("--window", type=float, default=0.1,
                        help="CPU duty-cycle window size in seconds")
    parser.add_argument("--chunk-size", type=parse_size, default=parse_size("64M"),
                        help="Allocation granularity for memory hog")
    parser.add_argument("--touch-interval", type=float, default=2.0,
                        help="Seconds between memory re-touch cycles")
    parser.add_argument("--affinity", action="store_true",
                        help="On Linux, pin each worker to a distinct CPU (best effort)")
    parser.add_argument("--nice", type=int, default=None,
                        help="Adjust niceness (Unix). Positive values lower priority.")
    parser.add_argument("--quiet", action="store_true", help="Reduce logging output")
    args = parser.parse_args()

    chunks = ChunkList()
    
    # Bounds/normalization
    if args.cpus < 0:
        parser.error("--cpus must be >= 0")
    if args.percent < 0 or args.percent > 100:
        parser.error("--percent must be between 0 and 100")
    if args.window <= 0:
        parser.error("--window must be > 0")
    if args.touch_interval <= 0:
        parser.error("--touch-interval must be > 0")
    if args.chunk_size <= 0:
        parser.error("--chunk-size must be > 0")
    if args.mem_pct < 0 or args.mem_pct > 100:
        parser.error("--mem-pct must be between 0 and 100")

    total_cpus = os.cpu_count() or 1
    n_workers = min(args.cpus, total_cpus) if args.cpus > 0 else 0

    # Decide memory target
    mem_target = compute_mem_target_bytes(
        mem_arg=args.mem,
        mem_pct=args.mem_pct,
        mem_free=args.mem_free,
        cgroup_aware=(not args.no_cgroup),
        quiet=args.quiet,
    )

    if not args.quiet:
        print(f"[info] total logical CPUs: {total_cpus}")
        print(f"[info] starting {n_workers} CPU workers at {args.percent:.1f}% each")
        chosen = args.mem if args.mem > 0 else mem_target
        print(f"[info] memory target: {human(chosen)}; chunk: {human(args.chunk_size)}")
        if args.affinity and not supports_affinity():
            print("[warn] CPU affinity not supported on this platform; ignoring --affinity")
        if args.nice is not None and not hasattr(os, "nice"):
            print("[warn] niceness not supported on this platform; ignoring --nice")
        if args.mem > 0 and args.mem_pct > 0:
            print("[info] both --mem and --mem-pct specified; using absolute --mem", flush=True)

    # Shared stop flag for workers
    stop_flag = mp.Value('b', True)

    # SIGINT/SIGTERM handling
    def handle_signal(signum, frame):
        if not args.quiet:
            print(f"\n[info] received signal {signum}; stopping...", flush=True)
        with stop_flag.get_lock():
            stop_flag.value = False

    for sig in (signal.SIGINT, signal.SIGTERM):
        try:
            signal.signal(sig, handle_signal)
        except Exception:
            pass

    # Start CPU workers
# Start CPU workers
    procs: List[mp.Process] = []
    if n_workers > 0:
        # NOTE: default start method is fine; we don't need to force 'spawn' here.
        allowed = get_allowed_cpus()
        if not args.quiet:
            print(f"[info] allowed CPUs (affinity mask): {allowed}")

        if supports_affinity() and args.affinity:
            if not args.quiet:
                print("[info] pinning workers to distinct CPUs (best effort)")
        else:
            # If the cpuset only exposes a single CPU, tell the user what's up.
            if supports_affinity() and len(allowed) == 1 and not args.quiet:
                print("[warn] OS/cgroup limits this process to 1 CPU; "
                      f"{n_workers} workers will time-slice on CPU {allowed[0]}. "
                      "Use --affinity after widening the cpuset if you expect parallel cores.")

        for i in range(n_workers):
            cpu_id = None
            if supports_affinity() and args.affinity and len(allowed) > 0:
                cpu_id = allowed[i % len(allowed)]
            p = mp.Process(
                target=cpu_worker,
                args=(stop_flag, args.percent, args.window, cpu_id, args.nice),
                daemon=True,
            )
            p.start()
            procs.append(p)

    # Allocate memory in main process (so we don't COW-duplicate it across children)
    chunks: List[bytearray] = []
    if (args.mem > 0) or (mem_target > 0):
        target_bytes = args.mem if args.mem > 0 else mem_target
        try:
            chunks = allocate_and_touch(target_bytes, args.chunk_size, args.touch_interval, verbose=not args.quiet)
        except Exception as e:
            print(f"[error] memory allocation failed: {e}", file=sys.stderr)

    # Duration / wait loop
    start = time.monotonic()
    try:
        if args.duration > 0:
            # Timed run
            while (time.monotonic() - start) < args.duration:
                time.sleep(0.2)
                with stop_flag.get_lock():
                    if not stop_flag.value:
                        break
            with stop_flag.get_lock():
                stop_flag.value = False
        else:
            # Run until interrupted
            while True:
                time.sleep(0.5)
                with stop_flag.get_lock():
                    if not stop_flag.value:
                        break
    finally:
        # Cleanup workers
        for p in procs:
            if p.is_alive():
                p.join(timeout=2.0)
            if p.is_alive():  # last resort
                p.kill()
        # Free memory
        free_chunks(chunks)
        if not args.quiet:
            print("[info] exited cleanly")

if __name__ == "__main__":
    main()

```
## Example queries
### Get total summary
```sql
SELECT 
    timestamp,
    datetime(timestamp, 'unixepoch') as snapshot_time,
    COUNT(DISTINCT uid) as active_users,
    SUM(total_cpu_percent) as total_cpu_percent,
    SUM(total_memory_rss_kb) as total_memory_rss_kb,
    SUM(total_memory_vsz_kb) as total_memory_vsz_kb,
    SUM(process_count) as total_processes,
    ROUND(SUM(total_memory_rss_kb) / 1024.0, 1) as total_memory_rss_mb,
    ROUND(SUM(total_memory_vsz_kb) / 1024.0, 1) as total_memory_vsz_mb
FROM user_summaries 
WHERE timestamp >= ? -- Replace with your time cutoff
GROUP BY timestamp 
ORDER BY timestamp;

```