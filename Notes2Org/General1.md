# Notes for organization 1
[Check if in an interactive Python session](#check-if-in-an-interactive-python-session)  
[Argparse same argument both positional and option](#argparse-same-argument-both-positional-and-option)  
[Diff remote directories](#diff-remote-directories)  
[Rsync recursive remote path to local path](#rsync-recursive-remote-path-to-local-path)  



## Check if in an interactive Python session:

### Method 1: Check `sys.ps1` (Most Reliable for Python REPL)

```python
import sys

def is_interactive():
    """Check if we're in an interactive Python session"""
    return hasattr(sys, 'ps1') and sys.ps1 is not None

if is_interactive():
    print("Running in interactive mode")
else:
    print("Running in non-interactive mode")
```

### Method 2: Check if `sys.ps1` exists (most common approach)

```python
import sys

def is_interactive():
    """Check if we're in an interactive session by checking for ps1 attribute"""
    return hasattr(sys, 'ps1')

# Or more directly:
is_interactive = hasattr(sys, 'ps1') and sys.ps1 is not None
```

### Method 3: Check `sys.flags.interactive`

```python
import sys

def is_interactive():
    """Check if running in interactive mode using sys.flags"""
    return hasattr(sys, 'ps1') and sys.ps1 is not None

# Or using sys.flags (set with -i flag)
if hasattr(sys, 'ps1') and sys.ps1 is not None:
    print("Interactive mode")
```

### Method 4: Check if stdin is a tty (not foolproof but useful)

```python
import sys

def is_interactive():
    """Check if we're in an interactive session"""
    # Check for sys.ps1 (most reliable for Python interactive)
    if hasattr(sys, 'ps1') and sys.ps1 is not None:
        return True
    
    # Check if we're in IPython/Jupyter
    if 'IPython' in sys.modules:
        from IPython import get_ipython
        if get_ipython() is not None:
            return True
    
    # Check if stdin is a tty (common for interactive sessions)
    if sys.stdin.isatty():
        return True
    
    return False
```

### Method 5: For IPython/Jupyter detection

```python
def is_interactive():
    try:
        # Check for IPython
        from IPython import get_ipython
        ip = get_ipython()
        if ip is not None:
            return True
    except (ImportError, NameError):
        pass
    
    # Check for standard Python interactive
    return hasattr(sys, 'ps1') and sys.ps1 is not None
```

### Method 6: Check for common interactive environments

```python
def is_interactive():
    """Check if we're in an interactive environment"""
    # Check for standard Python interactive
    if hasattr(sys, 'ps1') and sys.ps1 is not None:
        return True
    
    # Check for IPython/Jupyter
    try:
        __IPYTHON__
        return True
    except NameError:
        pass
    
    # Check for common interactive indicators
    import __main__ as main
    if hasattr(main, '__file__'):
        # Likely running from a script
        return False
    
    # Check if we're in a REPL by checking if __main__ is a module
    if not hasattr(sys, 'ps1'):
        return False
    
    return hasattr(sys, 'ps1') and sys.ps1 is not None
```

### Simple one-liner check:

```python
import sys
is_interactive = hasattr(sys, 'ps1') and sys.ps1 is not None
```

### Example usage:

```python
import sys

def in_interactive_session():
    """Return True if running in interactive mode."""
    return hasattr(sys, 'ps1') and sys.ps1 is not None

if in_interactive_session():
    print("Running in interactive mode")
    # Do interactive-specific things
    # For example, don't block with input() prompts
    # or show different help text
else:
    print("Running in script mode")
```

### For Jupyter/IPython Notebooks:

```python
def is_notebook():
    """Check if we're in a Jupyter notebook"""
    try:
        from IPython import get_ipython
        if 'IPKernelApp' not in get_ipython().config:  # type: ignore
            return False
    except:
        return False
    return True
```

### Most Reliable Method:

The most reliable and widely accepted method is:

```python
import sys

def is_interactive():
    """Check if we're in an interactive Python session."""
    return hasattr(sys, 'ps1') and sys.ps1 is not None
```

This works because:
- In interactive mode, Python sets `sys.ps1` to a string (like `'>>> '` or `'... '`)
- In script mode, `sys.ps1` doesn't exist or is `None`

**Note:** This doesn't work in Jupyter notebooks or IPython, where you'd need to check for IPython or check if `__IPYTHON__` is defined.



## Argparse same argument both positional and option

### 1. **Basic Pattern for Both Positional and Optional**

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="Copy data from tables")
    parser.add_argument('tables', nargs='?', help='Single table name')
    parser.add_argument('--tables', nargs='+', help='Table names (space separated)')
    
    args = parser.parse_args()
    
    # Determine which tables to use
    tables = []
    if args.tables:
        tables = args.tables
    elif args.table:
        tables = [args.table]
    else:
        parser.error("Either provide a table name or use --tables")
    
    print(f"Copying tables: {tables}")

if __name__ == "__main__":
    main()
```

### 2. **Using Subparsers for Commands (Like Your Copy Data Example)**

For your `copy_data` subcommand scenario:

```python
import argparse

def copy_data_tables(tables):
    print(f"Copying data from tables: {tables}")

def main():
    parser = argparse.ArgumentParser(description="Data management tool")
    subparsers = parser.add_subparsers(dest='command', help='Available commands')
    
    # Create copy_data subcommand parser
    copy_parser = subparsers.add_parser('copy_data', help='Copy data between tables')
    
    # Add arguments in a way that allows both patterns
    copy_parser.add_argument('table', nargs='?', help='Single table name (positional)')
    copy_parser.add_argument('--tables', nargs='+', help='Table names (space separated)')
    copy_parser.add_argument('--tables-csv', help='Comma-separated list of tables')
    
    args = parser.parse_args()
    
    if args.command == 'copy_data':
        tables = []
        
        # Check for positional table argument
        if args.table:
            tables = [args.table]
        # Check for --tables argument
        elif args.tables:
            tables = args.tables
        # Check for --tables-csv argument
        elif hasattr(args, 'tables_csv') and args.tables_csv:
            tables = args.tables_csv.split(',')
        else:
            parser.error("Either provide a table name or use --tables or --tables-csv")
        
        copy_data_tables(tables)

if __name__ == "__main__":
    main()
```

### 3. **Using Mutually Exclusive Group (Cleaner for Single vs Multiple)**

```python
import argparse

def main():
    parser = argparse.ArgumentParser(description="Copy data from tables")
    
    # Create a mutually exclusive group for single vs multiple tables
    group = parser.add_mutually_exclusive_group()
    
    # Either a single table (positional)
    group.add_argument('table', nargs='?', help='Single table name (positional)')
    
    # Or multiple tables using --tables
    group.add_argument('--tables', nargs='+', help='Multiple table names')
    
    # Or a comma-separated list
    parser.add_argument('--tables-csv', help='Comma-separated list of tables')
    
    args = parser.parse_args()
    
    tables = []
    if args.table:
        tables = [args.table]
    elif args.tables:
        tables = args.tables
    elif args.tables_csv:
        tables = args.tables_csv.split(',')
    else:
        parser.error("Please provide table(s) to copy")
    
    print(f"Tables to copy: {tables}")

if __name__ == "__main__":
    main()
```

### 4. **Clean Implementation for Your Use Case**

Here's the most robust solution for your specific case:

```python
import argparse

def main():
    parser = argparse.ArgumentParser(
        description="Copy data between tables"
    )
    
    subparsers = parser.add_subparsers(dest='command', help='Commands')
    
    # Copy data command
    copy_parser = subparsers.add_parser('copy_data', help='Copy data between tables')
    
    # Single table (positional argument)
    copy_parser.add_argument(
        'table', 
        nargs='?',  # Makes it optional (0 or 1 argument)
        help='Single table name (positional)'
    )
    
    # OR multiple tables as comma-separated list
    copy_parser.add_argument(
        '--tables',
        help='Comma-separated list of tables'
    )
    
    # OR multiple tables as separate arguments
    copy_parser.add_argument(
        '--tables-list',
        nargs='+',
        help='Space-separated list of tables'
    )
    
    args = parser.parse_args()
    
    if args.command == 'copy_data':
        tables = []
        
        # Priority 1: Positional argument (single table)
        if args.table:
            tables = [args.table]
        # Priority 2: --tables (comma-separated)
        elif hasattr(args, 'tables') and args.tables:
            tables = args.tables.split(',')
        # Priority 3: --tables-list (space-separated)
        elif hasattr(args, 'tables_list') and args.tables_list:
            tables = args.tables_list
        else:
            parser.error("Must provide either a table name or --tables argument")
        
        print(f"Copying tables: {tables}")
        # Your copy_data function here

if __name__ == "__main__":
    main()
```

### Usage Examples:

```bash
# Single table (positional)
python script.py copy_data users

# Comma-separated list
python script.py copy_data --tables=users,orders,customers

# Space-separated list
python script.py copy_data --tables-list users orders customers
```

### Key Points:

1. **Positional Argument**: Use `nargs='?'` to make a positional argument optional
2. **Mutual Exclusivity**: Use `add_mutually_exclusive_group()` to ensure only one method is used
3. **Flexible Input**: Allow multiple input formats (positional, comma-separated, space-separated)
4. **Backward Compatibility**: Your existing `--tables` argument with comma-separated values continues to work

The `nargs='?'` for the positional argument makes it optional, allowing users to either provide a single table name as a positional argument or use the `--tables` switch. This maintains backward compatibility while adding the new syntax you want.


## Diff remote directories

### Method 1: Direct SSH and diff (For Small Dirs)
For comparing directories on two remote hosts:
```bash
# Method 1: Compare directory listings
ssh user@host1 "find /path/to/dir -type f -exec ls -la {} \;" > /tmp/host1_files.txt
ssh user@host2 "find /path/to/dir -type f -exec ls -la {} \;" > /tmp/host2_files.txt
diff /tmp/host1_files.txt /tmp/host2_files.txt
```

### Method 2: Compare Directory Structures
```bash
# Compare directory structures only
diff <(ssh user@host1 "find /path/to/dir -type f | sort") <(ssh user@host2 "find /path/to/dir -type f | sort")
```

### Method 3: Compare File Contents
```bash
# Compare checksums of files
diff <(ssh user@host1 "find /path/to/dir -type f -exec md5sum {} \;" | sort) \
     <(ssh user@host2 "find /path/to/dir -type f -exec md5sum {} \;" | sort)
```

### Method 4: Using rsync for Comparison
```bash
# Dry run to see what files differ (without actually syncing)
rsync -avn --delete -e ssh user@host1:/source/path/ user@host2:/destination/path/
```

### Method 5: Compare Specific Files
```bash
# Compare a specific file
diff <(ssh user@host1 "cat /path/to/file") <(ssh user@host2 "cat /path/to/file")
```

### Method 6: Using a More Detailed Diff
```bash
# Compare with timestamps and sizes
diff -u \
  <(ssh user@host1 "find /path/to/dir -type f -exec ls -la {} \;" | sort) \
  <(ssh user@host2 "find /path/to/dir -type f -exec ls -la {} \;" | sort)
```

### Method 7: Using `rsync` for Detailed Comparison
```bash
# This shows what would be transferred (dry run)
rsync -avzcn -e ssh user@host1:/source/path/ user@host2:/destination/path/
```

### Method 8: Using SSH and diff with Process Substitution
```bash
# Compare directory listings with details
ssh user@host1 "find /path/to/dir -type f -exec ls -la {} \;" > host1_files.txt
ssh user@host2 "find /path/to/dir -type f -exec ls -la {} \;" > host2_files.txt
diff -u host1_files.txt host2_files.txt
```

### Method 9: Compare with Checksums (More Accurate)
```bash
# Get checksums from host1
ssh user@host1 "find /path/to/dir -type f -exec md5sum {} \;" | sort > host1_checksums.txt

# Get checksums from host2
ssh user@host2 "find /path/to/dir -type f -exec md5sum {} \;" | sort > host2_checksums.txt

# Compare the checksums
diff host1_checksums.txt host2_checksums.txt
```

### Method 10: Using rsync for Detailed Comparison
```bash
# This shows what would be different if you synced the directories
rsync -avzcn --delete -e ssh user@host1:/source/path/ user@host2:/destination/path/
```

### Method 11: Compare Directory Trees
```bash
# Compare directory structure and file sizes
diff <(ssh user@host1 "find /path/to/dir -type f -printf '%p %s %TY-%Tm-%Td %TH:%TM\n' | sort") \
     <(ssh user@host2 "find /path/to/dir -type f -printf '%p %s %TY-%Tm-%Td %TH:%TM\n' | sort")
```

### Method 12: Using SSH Keys for Passwordless Login
For repeated comparisons, set up SSH keys:

```bash
# Generate SSH keys if you haven't
ssh-keygen -t rsa -b 4096

# Copy key to both hosts
ssh-copy-id user@host1
ssh-copy-id user@host2
```

### Method 13: Using a Script for Comparison
```bash
#!/bin/bash
# compare_dirs.sh
HOST1="user@host1"
HOST2="user@host2"
DIR="/path/to/compare"

echo "Comparing directories on $HOST1 and $HOST2..."

# Get file lists
ssh $HOST1 "find $DIR -type f -exec md5sum {} \;" | sort > /tmp/host1_checksums.txt
ssh $HOST2 "find $DIR -type f -exec md5sum {} \;" | sort > /tmp/host2_checksums.txt

echo "Differences found:"
diff /tmp/host1_checksums.txt /tmp/host2_checksums.txt

# Clean up
rm -f /tmp/host1_checksums.txt /tmp/host2_checksums.txt
```

### Example Usage:
```bash
# Compare two directories on different hosts
./compare_dirs.sh

# Or run directly:
diff <(ssh user@server1 "find /var/log -type f -exec md5sum {} \;" | sort) \
     <(ssh user@server2 "find /var/log -type f -exec md5sum {} \;" | sort)
```

### Tips:
1. Use SSH keys to avoid password prompts
2. For large directories, consider using `rsync --dry-run` first
3. Consider using `meld` or `vimdiff` for visual comparison if you can bring files locally
4. For very large comparisons, consider using `rsync --dry-run` for a quick diff

The most comprehensive method is usually the checksum comparison (Method 9), as it compares actual file contents, not just metadata.

## Rsync recursive remote path to local path


```bash
# Sync a remote directory to the same local path
# This example copies from remote server to local machine
rsync -avz --progress \
  --delete \
  --exclude="*.tmp" \
  --exclude=".git/" \
  --exclude=".DS_Store" \
  user@remote-server:/path/to/remote/directory/ \
  /local/same/path/
```

### Detailed Example with Common Options:

#### Basic Sync (One-way mirror):
```bash
rsync -avz -e ssh user@remote-server:/remote/path/ /local/same/path/
```

#### Preserve All Attributes:
```bash
rsync -avzP \
  --delete \
  --exclude=".DS_Store" \
  --exclude=".git/" \
  --exclude="*.tmp" \
  --exclude=".DS_Store" \
  user@remote-server:/remote/directory/ /local/same/path/
```

#### With Progress and Verbose Output:
```bash
rsync -avz --progress \
  --stats \
  --human-readable \
  --exclude="*.log" \
  --exclude="tmp/" \
  user@remote-server:/remote/path/ /local/same/path/
```

#### Dry Run First (Test Before Real Sync):
```bash
# Dry run to see what would be transferred
rsync -avz --dry-run \
  user@remote-server:/remote/path/ \
  /local/same/path/

# Then run actual sync
rsync -avz \
  --delete \
  user@remote-server:/remote/path/ \
  /local/same/path/
```

#### Example with Specific Exclusions:
```bash
rsync -avz \
  --delete \
  --exclude="*.log" \
  --exclude="tmp/" \
  --exclude=".cache/" \
  --exclude="*.tmp" \
  --exclude=".DS_Store" \
  --exclude=".git/" \
  user@remote-server:/path/to/source/ \
  /local/same/path/
```

#### With SSH Key Authentication:
```bash
rsync -avz -e "ssh -i /path/to/private/key" \
  user@remote:/remote/path/ \
  /local/same/path/
```

#### Preserve Permissions and Ownership:
```bash
rsync -avzog \
  --chmod=Du=rwx,Dg=rx,Do=rx,Fu=rwx,Fg=r,Fo=r \
  user@remote:/remote/path/ /local/same/path/
```

#### Incremental Backup with Hard Links (for snapshots):
```bash
# First, create a timestamp for the backup
backup_dir="/backup/$(date +%Y%m%d_%H%M%S)"
rsync -avz \
  --link-dest=/path/to/last/backup \
  user@remote:/remote/path/ \
  "$backup_dir/"
```

#### Common rsync options explained:
- `-a`: Archive mode (recursive, preserves permissions, timestamps, etc.)
- `-v`: Verbose output
- `-z`: Compress during transfer
- `--delete`: Delete files in destination that don't exist in source
- `--progress`: Show progress during transfer
- `--exclude`: Exclude files matching pattern
- `--include`: Include files matching pattern
- `--exclude-from=FILE`: Read exclude patterns from file

#### Example with SSH and Port Specification:
```bash
rsync -avz -e "ssh -p 2222" \
  user@remote:/remote/path/ \
  /local/same/path/
```

#### For Large Transfers with Resume Capability:
```bash
rsync -avz --partial --progress \
  user@remote:/path/on/remote/ \
  /local/same/path/
```

#### Important Notes:
1. **Trailing slashes matter**:
   - `source/` (with slash): copies contents of directory
   - `source` (no slash): copies the directory itself

2. **Always test with `--dry-run` first**:
   ```bash
   rsync -avzn --dry-run source/ destination/
   ```

3. **For large syncs, consider using `--partial` to allow resuming interrupted transfers.

4. **To preserve timestamps, permissions, and other attributes**, use:
   ```bash
   rsync -a source/ destination/
   ```

This will sync the remote directory structure to the same local path, preserving as much metadata as possible.




