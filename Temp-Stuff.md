```python
import os
import hashlib
import re
from typing import List, Dict

# Define patterns for directories or files to skip (e.g., .git)
SKIP_PATTERNS = [
    r".*\.git.*",  # Skip .git directories and files
    r".*\.svn.*",  # Skip .svn directories and files
    r".*\.DS_Store",  # Skip Mac's .DS_Store files
]

def should_skip(file_path: str, skip_patterns: List[str]) -> bool:
    """
    Check if a given file path should be skipped based on skip patterns.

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

def compare_directories(staging_dir: str, real_dir: str, skip_patterns: List[str]) -> List[str]:
    """
    Compares files in staging and real directories to find files that exist in both directories
    but have different contents.

    Args:
        staging_dir (str): The staging directory to compare.
        real_dir (str): The real directory to compare.
        skip_patterns (List[str]): List of patterns to skip during comparison.

    Returns:
        List[str]: List of file paths that exist in both directories but have different contents.
    """
    # List all files in both directories, skipping over unwanted files
    staging_files = list_files(staging_dir, skip_patterns)
    real_files = list_files(real_dir, skip_patterns)

    # Identify files that exist in both directories
    matching_files = set(staging_files) & set(real_files)
    
    # Check for differences in file contents
    mismatched_files = []
    for file in matching_files:
        staging_file_path = os.path.join(staging_dir, file)
        real_file_path = os.path.join(real_dir, file)
        
        # Calculate the hash for both files
        staging_hash = calculate_hash(staging_file_path)
        real_hash = calculate_hash(real_file_path)
        
        if staging_hash and real_hash and staging_hash != real_hash:
            mismatched_files.append(file)
    
    return mismatched_files

def main():
    # Directories to compare
    staging_dir = '/cdwapps/staging/lib'
    real_dir = '/cdwapps/CIDW/lib'
    
    # Compare the directories and find mismatched files
    mismatched_files = compare_directories(staging_dir, real_dir, SKIP_PATTERNS)
    
    # Output the mismatched files
    if mismatched_files:
        print("=== Mismatched Files (differ in content) ===")
        for file in mismatched_files:
            print(f"- {file}")
    else:
        print("No mismatched files found.")

if __name__ == "__main__":
    main()

```