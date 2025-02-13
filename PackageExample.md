[DS: Compare Packages](#ds-version)  
[Q2.5 Compare Packages](#q25max-example)  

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