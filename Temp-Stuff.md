```python
import os
import re
import argparse
import hashlib
from typing import List, Dict

# Define junk file patterns (you can add more as needed)
JUNK_PATTERNS = [
    r".*\.bak$",   # Files ending with .bak
    r".*\.backup$", # Files ending with .backup
    r".*\.bkup$",  # Files ending with .bkup
    r".*\.\d{8}$", # Files ending with a date (YYYYMMDD)
    r".*\.tmp$",   # Temporary files ending with .tmp
]

# Define skip patterns for directories or files (e.g., .git)
SKIP_PATTERNS = [
    r".*\.git.*",  # Skip .git directories and files
    r".*\.svn.*",  # Example of skipping .svn directories if needed
    r".*\.DS_Store",  # Skip Mac's .DS_Store files
    # Add more patterns as needed
]

def should_skip(file_path: str, skip_patterns: List[str]) -> bool:
    """
    Check if a given file path should be skipped based on the skip patterns.

    Args:
        file_path (str): The file or directory path to check.
        skip_patterns (List[str]): List of regex patterns for files or directories to skip.

    Returns:
        bool: True if the file should be skipped, False otherwise.
    """
    for pattern in skip_patterns:
        if re.match(pattern, file_path):
            return True
    return False

def list_files(directory: str, skip_patterns: List[str]) -> List[str]:
    """
    Recursively lists all files in a directory and its subdirectories,
    skipping over specified patterns.

    Args:
        directory (str): The directory to traverse.
        skip_patterns (List[str]): Patterns of files/directories to skip.

    Returns:
        List[str]: A list of file paths relative to the provided directory.
    """
    files_list = []
    for root, dirs, files in os.walk(directory):
        # Remove directories from 'dirs' if they match the skip patterns
        dirs[:] = [d for d in dirs if not should_skip(os.path.join(root, d), skip_patterns)]
        
        for file in files:
            file_path = os.path.relpath(os.path.join(root, file), directory)
            if not should_skip(file_path, skip_patterns):
                files_list.append(file_path)
    return files_list

def identify_junk_files(real_files: List[str]) -> List[str]:
    """
    Identifies files that match junk patterns.

    Args:
        real_files (List[str]): List of file paths in the real directory.

    Returns:
        List[str]: List of junk files matching known patterns.
    """
    junk_files = []
    for file in real_files:
        for pattern in JUNK_PATTERNS:
            if re.match(pattern, file):
                junk_files.append(file)
                break
    return junk_files

def compare_directories(staging_files: List[str], real_files: List[str]) -> Dict[str, List[str]]:
    """
    Compare files between the staging and real directories.

    Args:
        staging_files (List[str]): Files in the staging directory.
        real_files (List[str]): Files in the real directory.

    Returns:
        Dict[str, List[str]]: A dictionary containing files that are in staging but not in real,
                              files that are in real but not in staging, and matching files.
    """
    in_staging_not_real = list(set(staging_files) - set(real_files))
    in_real_not_staging = list(set(real_files) - set(staging_files))
    matching_files = list(set(staging_files) & set(real_files))  # Intersection of both sets
    
    return {
        "in_staging_not_real": in_staging_not_real,
        "in_real_not_staging": in_real_not_staging,
        "matching_files": matching_files
    }

def calculate_hash(file_path: str) -> str:
    """
    Calculates the SHA-256 hash of a file.

    Args:
        file_path (str): Path to the file.

    Returns:
        str: The SHA-256 hash of the file's contents.
    """
    sha256_hash = hashlib.sha256()
    try:
        with open(file_path, "rb") as f:
            # Read the file in chunks to avoid memory issues with large files
            for byte_block in iter(lambda: f.read(4096), b""):
                sha256_hash.update(byte_block)
        return sha256_hash.hexdigest()
    except Exception as e:
        print(f"Error reading file {file_path}: {e}")
        return None

def find_mismatched_files(matching_files: List[str], staging_dir: str, real_dir: str) -> List[str]:
    """
    Finds files that exist in both staging and real directories but have different contents.

    Args:
        matching_files (List[str]): List of file paths that are in both staging and real directories.
        staging_dir (str): The path to the staging directory.
        real_dir (str): The path to the real directory.

    Returns:
        List[str]: List of file paths that have different contents in staging and real directories.
    """
    mismatched_files = []
    for file in matching_files:
        staging_file = os.path.join(staging_dir, file)
        real_file = os.path.join(real_dir, file)
        
        # Calculate the hash for both files
        staging_hash = calculate_hash(staging_file)
        real_hash = calculate_hash(real_file)
        
        if staging_hash and real_hash and staging_hash != real_hash:
            mismatched_files.append(file)
    
    return mismatched_files

def parse_arguments():
    """
    Parses command line arguments to allow specific operations.
    """
    parser = argparse.ArgumentParser(description="File comparison and junk finder script.")
    parser.add_argument('--find-junk', action='store_true', help="Find junk files in the real directory.")
    parser.add_argument('--compare-files', action='store_true', help="Compare files between staging and real directories.")
    parser.add_argument('--find-matching', action='store_true', help="Find files in real that match files in staging.")
    
    return parser.parse_args()

def main():
    # Parse command line arguments
    args = parse_arguments()
    
    # Directories to compare
    staging_dir = '/cdwapps/staging/lib'
    real_dir = '/cdwapps/CIDW/lib'
    
    # Get list of files in both directories
    staging_files = list_files(staging_dir, SKIP_PATTERNS)
    real_files = list_files(real_dir, SKIP_PATTERNS)
    
    # Default to running all operations if no specific flags are set
    run_all = not (args.find_junk or args.compare_files or args.find_matching)
    
    # 1. Find Junk Files
    if args.find_junk or run_all:
        extra_files = compare_directories(staging_files, real_files)["in_real_not_staging"]
        junk_files = identify_junk_files(extra_files)
        print("\n=== Junk Files ===")
        if junk_files:
            for junk_file in junk_files:
                print(f"- {junk_file}")
        else:
            print("No junk files identified.")

    # 2. Compare Files Between Staging and Real
    if args.compare_files or run_all:
        file_diff = compare_directories(staging_files, real_files)
        print("\n=== Files in Staging but not in Real ===")
        if file_diff["in_staging_not_real"]:
            for file in file_diff["in_staging_not_real"]:
                print(f"- {file}")
        else:
            print("No files in staging but not in real.")

        print("\n=== Files in Real but not in Staging ===")
        if file_diff["in_real_not_staging"]:
            for file in file_diff["in_real_not_staging"]:
                print(f"- {file}")
        else:
            print("No files in real but not in staging.")
    
    # 3. Find Matching Files Between Staging and Real
    if args.find_matching or run_all:
        matching_files = compare_directories(staging_files, real_files)["matching_files"]
        print("\n=== Matching Files (in both staging and real) ===")
        if matching_files:
            # Find mismatched files by comparing contents
            mismatched_files = find_mismatched_files(matching_files, staging_dir, real_dir)
            if mismatched_files:
                print("\n=== Mismatched Files (differ in content) ===")
                for file in mismatched_files:
                    print(f"- {file}")
            else:
                print("No mismatched files found.")
        else:
            print("No matching files found.")

if __name__ == "__main__":
    main()

```