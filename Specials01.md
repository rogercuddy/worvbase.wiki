[Executable Config](#executable-config)  
[PW Complexity](#pw-complexity)  

## WriteRead GK
Here are the simplest and most effective ways to verify if a file or directory is writable by the current user on Linux, starting with the most straightforward methods. These approaches use Python's standard library and are designed for ease of use while being reliable.

### 1. Using `os.access()` (Simplest and Most Direct)
The `os.access()` function is the simplest way to check if a path is writable by the current user. It directly queries the operating system to test permissions.

```python
import os

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    return os.access(path, os.W_OK)

# Example usage
path = "/path/to/file_or_directory"
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's easy:**
- Single function call
- No need to manually check file stats or permissions
- Works for both files and directories
- Built into the Python standard library

**Caveats:**
- `os.access()` checks permissions based on the real user ID, not the effective user ID, which might not always reflect the actual ability to write (e.g., in cases involving setuid programs or filesystem quirks). However, for most common use cases, it's sufficient.
- It doesn't create the file or directory if it doesn't exist; it only checks existing paths.

### 2. Using `pathlib` with `os.access()` (Modern Approach)
If you're using `pathlib` for path handling (as in your original code), you can combine it with `os.access()` for a modern, object-oriented approach.

```python
from pathlib import Path
import os

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    path = Path(path)
    return os.access(path, os.W_OK)

# Example usage
path = Path("/path/to/file_or_directory")
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's easy:**
- Integrates seamlessly with `pathlib`
- Same simplicity as `os.access()`, but with modern path handling
- Automatically handles path conversions

### 3. Trying to Write (Most Reliable, but Not Simplest)
If you need absolute certainty that a path is writable (e.g., to handle edge cases where `os.access()` might not reflect reality due to filesystem quirks or permissions), you can attempt to write to the path. This is more reliable but less simple, as it involves actual filesystem operations.

```python
from pathlib import Path
import os
import tempfile

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user by attempting to write.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
    """
    path = Path(path)
    try:
        if path.is_dir():
            # For directories, try creating a temporary file
            with tempfile.NamedTemporaryFile(dir=path):
                pass
        elif path.is_file():
            # For files, try opening in append mode
            with open(path, 'a'):
                pass
        else:
            # If path doesn't exist, check if parent directory is writable
            parent = path.parent
            if not parent.exists():
                return False
            with tempfile.NamedTemporaryFile(dir=parent):
                pass
        return True
    except (PermissionError, OSError):
        return False

# Example usage
path = Path("/path/to/file_or_directory")
if is_writable(path):
    print(f"{path} is writable")
else:
    print(f"{path} is not writable")
```

**Why it's reliable but not simplest:**
- Actually tests the ability to write, catching edge cases where `os.access()` might be misleading
- Handles non-existent paths by checking the parent directory
- More complex due to the need for try-except blocks and actual filesystem operations
- May have side effects (e.g., creating temporary files), though these are cleaned up automatically

### Recommendations
For most use cases, **the simplest and best approach is `os.access()`** because:
- It's a single line of code
- It doesn't modify the filesystem
- It's fast and efficient
- It's built into the Python standard library
- It works for both files and directories

Use the "try to write" approach only if you need absolute certainty or are dealing with complex filesystem setups (e.g., NFS, special permissions, or setuid scenarios).

### Example with Error Handling and Logging
Here's a practical example using `os.access()` with error handling and logging, suitable for production use:

```python
from pathlib import Path
import os
import logging

def is_writable(path):
    """
    Check if a path (file or directory) is writable by the current user.
    
    Args:
        path: str or Path object representing the file or directory path
        
    Returns:
        bool: True if writable, False otherwise
        
    Raises:
        ValueError: If path is invalid
    """
    try:
        path = Path(path)
        writable = os.access(path, os.W_OK)
        logging.debug(f"Checked writability of {path}: {'writable' if writable else 'not writable'}")
        return writable
    except ValueError as e:
        logging.error(f"Invalid path provided: {path}. Error: {e}")
        raise

# Example usage
if __name__ == "__main__":
    logging.basicConfig(level=logging.DEBUG)
    
    # Test with existing file
    path1 = Path("/tmp/test.txt")
    path1.touch()  # Create an empty file for testing
    print(f"Is {path1} writable? {is_writable(path1)}")
    
    # Test with existing directory
    path2 = Path("/tmp")
    print(f"Is {path2} writable? {is_writable(path2)}")
    
    # Test with non-existent path
    path3 = Path("/nonexistent/path")
    print(f"Is {path3} writable? {is_writable(path3)}")
```

This example includes error handling, logging, and `pathlib` for robust path management, making it suitable for real-world applications.


## Executable Config
Gem-2.5: Okay, this is a common pattern, and Python offers several ways to achieve it, with varying degrees of safety and complexity. Given your Perl heritage, you're used to a certain level of "trust" in these config files.

The core methods you'll likely consider are:

1.  **`exec()`**: Directly executes a string of Python code.
2.  **`importlib`**: Programmatically imports Python modules.

Let's break them down.

**Core Idea: A Mutable Configuration Dictionary**

The most straightforward way to manage this is to have a central configuration dictionary that gets populated by the base configuration and then modified by the override files.

```python
# config_manager.py

import os
import importlib.util

# --- Configuration Dictionary ---
# This will hold all our configuration values.
# It's populated by base_config.py and then modified by overrides.
config = {}

# --- Environment Tier Logic ---
def get_environment_tier():
    # Example: Determine tier from an environment variable
    # In a real scenario, this could be more complex
    return os.environ.get("APP_TIER", "development").lower()

# --- Base Configuration Loading ---
def load_base_config():
    """
    Loads the base configuration.
    In this example, we assume base_config.py defines variables
    or a function that returns a dictionary.
    For simplicity, let's assume it directly modifies our global `config`
    or provides functions/values we can use.
    """
    global config
    tier = get_environment_tier()
    print(f"Loading base configuration for tier: {tier}")

    # Option A: Base config file directly sets values in a dict it knows about
    # (This requires base_config.py to import `config` from here, or be exec'd)
    # For now, let's do it more explicitly:
    if tier == "production":
        config['DATABASE_URL'] = "prod_db_url"
        config['DEBUG'] = False
        config['API_ENDPOINT'] = "https://api.example.com"
    elif tier == "staging":
        config['DATABASE_URL'] = "staging_db_url"
        config['DEBUG'] = True
        config['API_ENDPOINT'] = "https://staging-api.example.com"
    else: # development or default
        config['DATABASE_URL'] = "dev_db_url"
        config['DEBUG'] = True
        config['API_ENDPOINT'] = "http://localhost:8000/api"
    
    config['TIER'] = tier
    print(f"Base config loaded: {config}")


# --- Method 1: Using exec() ---
def apply_override_exec(filepath):
    """
    Loads and executes a Python file, allowing it to modify the global `config` dict.
    """
    global config
    if not os.path.exists(filepath):
        print(f"Warning: Override file not found: {filepath}")
        return

    print(f"Applying override using exec(): {filepath}")
    try:
        with open(filepath, 'r') as f:
            code = f.read()
        
        # Prepare a limited global scope for the exec'd code
        # It will have access to the 'config' dictionary and 'os' module
        # You can add other safe, necessary modules/functions here.
        exec_globals = {
            'config': config, # The mutable config dictionary
            'os': os,         # For environment variable checks, etc.
            '__builtins__': { # Limit builtins for a bit more safety
                'print': print,
                'True': True, 'False': False, 'None': None,
                'int': int, 'str': str, 'list': list, 'dict': dict, 'set': set,
                'len': len, 'range': range,
                # Add other safe builtins as needed
            }
        }
        # By passing exec_globals as both globals and locals,
        # assignments in the override file will modify exec_globals['config']
        exec(code, exec_globals, exec_globals) 
        print(f"Config after {os.path.basename(filepath)} (exec): {config}")
    except Exception as e:
        print(f"Error executing override file {filepath}: {e}")
        # Decide if you want to halt or continue if an override fails
        # raise # or pass

# --- Method 2: Using importlib ---
def apply_override_importlib(filepath):
    """
    Loads a Python file as a module and calls a predefined function within it.
    The override file must define a function, e.g., `apply_config(current_config)`.
    """
    global config
    if not os.path.exists(filepath):
        print(f"Warning: Override file not found: {filepath}")
        return

    print(f"Applying override using importlib: {filepath}")
    try:
        module_name = os.path.splitext(os.path.basename(filepath))[0]
        
        # Create a spec for the module
        spec = importlib.util.spec_from_file_location(module_name, filepath)
        if spec is None:
            print(f"Could not create module spec for {filepath}")
            return
            
        # Create a new module based on the spec
        module = importlib.util.module_from_spec(spec)
        
        # Execute the module in its own namespace
        # The module can import 'os' or other things itself.
        # To modify the main config, it needs a way to access it.
        # We'll pass it to a well-known function.
        spec.loader.exec_module(module)
        
        # Call a predefined function in the loaded module
        if hasattr(module, 'apply_config'):
            module.apply_config(config) # Pass the mutable config dict
            print(f"Config after {os.path.basename(filepath)} (importlib): {config}")
        else:
            print(f"Warning: Override file {filepath} does not have an 'apply_config' function.")
            
    except Exception as e:
        print(f"Error importing or executing override file {filepath}: {e}")
        # raise # or pass

# --- Main Configuration Loading Function ---
def load_configuration(override_files=None):
    """
    Loads base configuration and then applies any specified override files.
    override_files: A list of file paths to override files.
    """
    global config
    config = {} # Reset config if called multiple times (or manage differently)
    
    load_base_config()

    if override_files is None:
        override_files = []

    # Example: Look for a standard developer override file
    developer_override = "developer_local_config.py"
    if os.path.exists(developer_override):
        if developer_override not in override_files: # Avoid double-loading if specified
            override_files.append(developer_override)
            
    # Choose your preferred method or allow mixing
    # For this example, let's use exec() for files ending with _exec.py
    # and importlib for others, or just pick one.
    # Let's default to exec() as it's closer to the Perl "eval" style.
    
    for override_file in override_files:
        # You could choose based on file name or a parameter
        # if override_file.endswith("_import.py"):
        #    apply_override_importlib(override_file)
        # else:
        apply_override_exec(override_file) # Using exec by default

    return config

# --- Example Usage (typically in your app's entry point) ---
if __name__ == "__main__":
    print("--- Scenario 1: No overrides ---")
    cfg = load_configuration()
    print(f"Final Config (Scenario 1): {cfg}\n")

    # Create dummy override files for testing
    with open("my_override_exec.py", "w") as f:
        f.write("print('Executing my_override_exec.py')\n")
        f.write("config['DATABASE_URL'] = 'override_db_url_exec_method'\n")
        f.write("config['NEW_SETTING_EXEC'] = True\n")
        f.write("if config.get('TIER') == 'development':\n")
        f.write("    config['API_ENDPOINT'] = 'http://localhost:9999/dev-api-exec'\n")

    with open("my_override_import.py", "w") as f:
        f.write("import os\n") # Modules can import their own things
        f.write("print('Executing my_override_import.py via apply_config')\n")
        f.write("def apply_config(current_config):\n")
        f.write("    current_config['DATABASE_URL'] = 'override_db_url_import_method'\n")
        f.write("    current_config['NEW_SETTING_IMPORT'] = True\n")
        f.write("    if current_config.get('TIER') == 'development':\n")
        f.write("        current_config['API_ENDPOINT'] = 'http://localhost:7777/dev-api-import'\n")

    print("--- Scenario 2: With exec override ---")
    cfg_exec = load_configuration(override_files=["my_override_exec.py"])
    print(f"Final Config (Scenario 2 - exec): {cfg_exec}\n")

    # To demonstrate importlib method, we'd need to modify load_configuration
    # or call apply_override_importlib directly. For simplicity, let's adapt:
    
    print("--- Scenario 3: Forcing importlib for an override ---")
    # Reset base config first
    load_base_config() # This re-initializes the global `config`
    apply_override_importlib("my_override_import.py")
    current_cfg_import = config.copy() # Get the current state
    print(f"Final Config (Scenario 3 - import): {current_cfg_import}\n")

    # Cleanup dummy files
    os.remove("my_override_exec.py")
    os.remove("my_override_import.py")

```

**Explanation and Comparison:**

**1. `exec()` Method**
   *   **How it works:** Reads the file content into a string and executes it using `exec(code, globals, locals)`.
   *   **Override File Content (e.g., `my_override_exec.py`):**
     ```python
     # This code will be exec'd. It has access to 'config' and 'os'
     # (and limited __builtins__) as defined in exec_globals.
     print(f"Applying my_override_exec.py. Current API: {config.get('API_ENDPOINT')}")
     config['DATABASE_URL'] = 'dev_specific_db'
     config['DEBUG'] = True # Override debug flag
     config['CUSTOM_DEV_FEATURE'] = "enabled"
     if os.environ.get('USER') == 'some_developer':
         config['API_ENDPOINT'] = 'http://localhost:1234/my-service'
     ```
   *   **Pros:**
      *   Very flexible, directly mirrors the Perl "execute arbitrary code" approach.
      *   Override files can be very simple, just assignments.
      *   Easy to pass a mutable `config` dictionary that the override code can directly modify.
   *   **Cons:**
      *   **Security Risk:** `exec()` is powerful. Even with a controlled filesystem, a developer could accidentally (or intentionally, in a dev environment) write code with unintended side effects if they manage to bypass the limited `globals`.
      *   Harder to debug issues within the `exec`'d code (stack traces can be less clear).
      *   Linting and static analysis tools might struggle with `exec`'d code.

**2. `importlib` Method**
   *   **How it works:** Uses `importlib.util.spec_from_file_location` and `importlib.util.module_from_spec` to load the override file as a Python module. Then `spec.loader.exec_module(module)` executes it.
   *   **Override File Content (e.g., `my_override_import.py`):**
     ```python
     # This file will be imported as a module.
     # It needs a defined way to interact with the main config.
     import os # Can have its own imports

     def apply_config(current_config):
         # Modify the passed-in config dictionary
         print(f"Applying my_override_import.py. Current API: {current_config.get('API_ENDPOINT')}")
         current_config['DATABASE_URL'] = 'dev_specific_db_imported'
         current_config['DEBUG'] = True
         current_config['CUSTOM_DEV_FEATURE_IMPORTED'] = "enabled_via_import"
         if os.environ.get('USER') == 'some_developer':
             current_config['API_ENDPOINT'] = 'http://localhost:5678/my-service-imported'
     
     # Other functions or classes can exist here too, but apply_config is the entry point.
     ```
   *   **Pros:**
      *   More "Pythonic" and generally considered safer than `exec()` because the code runs within a standard module namespace.
      *   Better for static analysis and IDEs.
      *   Clearer contract if you enforce a specific function (e.g., `apply_config(config)`) to be called.
   *   **Cons:**
      *   Slightly more boilerplate for the override file (needs to define the function).
      *   Import caching: If an override file changes and you try to re-import it *in the same Python process run* without specific cache-busting or `importlib.reload()`, you'll get the cached version. For config files loaded once at startup, this is usually not an issue. If you need to reload them dynamically *during* runtime, `exec()` or `importlib.reload()` would be necessary.

**Safety Precautions:**

1.  **Controlled Filesystem (You have this):** This is the biggest one. If only authorized personnel can place/modify these files, the risk of malicious code is significantly reduced.
2.  **Principle of Least Privilege (for `exec()`):**
    *   When using `exec()`, provide a very restricted `globals` dictionary. Don't just pass `globals()`.
    *   Include only the `config` dictionary itself and any absolutely necessary, safe modules (like `os` for environment checks, `datetime`, etc.).
    *   You can even restrict `__builtins__` to a known-safe subset, as shown in the `apply_override_exec` example. This prevents the executed code from easily accessing dangerous built-ins like `open`, `eval`, `exec`, `import`, etc., unless you explicitly provide them.
3.  **Clear Contract (for `importlib`):** Define a specific function signature (e.g., `apply_config(current_config_dict)`) that override modules must implement. This makes intent clear.
4.  **Error Handling:** Wrap the execution/import in `try...except` blocks to catch errors in the override files. Log these errors clearly. Decide if a faulty override should halt the application or just be skipped with a warning.
5.  **Logging:** Log which override files are being loaded and whether they succeed. This is crucial for debugging.
6.  **Code Review (if applicable):** If these override files are ever part of a shared repository (even for dev configurations), they should be subject to code review like any other code. For purely local, untracked developer overrides, this is less feasible, relying more on developer discipline.
7.  **Simplicity in Overrides:** Encourage developers to keep override files simple. They are for configuration, not for complex application logic. The more complex they are, the higher the risk of bugs or unintended side effects.
8.  **Documentation:** Clearly document how overrides work, what they can access, and best practices for creating them.

**Recommendation:**

*   If your override files are expected to be very simple (mostly variable assignments with some light conditional logic) and you want the closest feel to the Perl approach, **`exec()` with a carefully restricted global scope** is viable, especially given your controlled filesystem.
*   If you prefer a more structured and "Pythonic" approach, or if overrides might become slightly more complex (e.g., defining helper functions within the override file), the **`importlib` method with a defined entry point function (`apply_config`)** is generally safer and cleaner.

The example `config_manager.py` shows how to implement both. You can choose one or even mix them. For your use case, `exec()` with the restricted globals is probably the most direct translation of the Perl behavior. The key is to be mindful of what you expose to the `exec`'d code.


## PW Complexity

```python
#!/usr/bin/env python3

import argparse
import random
import string
import sys

# --- Configuration ---
MIN_LENGTH = 25
REQUIRED_CHARACTER_SETS = 3

CHAR_SETS = {
    "uppercase": string.ascii_uppercase,
    "lowercase": string.ascii_lowercase,
    "numeric": string.digits,
    "special": "!@#$%^&*()_+-=[]{}|;:'\",.<>/?~"
}


# --- Color definitions (for Linux terminals) ---
class Colors:
    GREEN = '\033[92m'
    RED = '\033[91m'
    YELLOW = '\033[93m'
    BLUE = '\033[94m'
    MAGENTA = '\033[95m'
    CYAN = '\033[96m'
    WHITE = '\033[97m'
    BOLD = '\033[1m'
    UNDERLINE = '\033[4m'
    ENDC = '\033[0m'  # Resets all attributes

    @staticmethod
    def supports_color():
        """Check if the terminal supports colors."""
        return sys.stdout.isatty() and sys.platform.startswith("linux")

    @staticmethod
    def colorize(text, color_code):
        if Colors.supports_color():
            return f"{color_code}{text}{Colors.ENDC}"
        return text


# --- Password Verification Logic ---
def verify_password(password):
    """
    Verifies a password against the defined criteria.

    Args:
        password (str): The password to verify.

    Returns:
        tuple: (bool, list) where bool is True if all criteria are met,
               and list contains messages about unmet criteria.
    """
    criteria_met = True
    unmet_criteria = []

    # 1. Check length
    if len(password) < MIN_LENGTH:
        criteria_met = False
        unmet_criteria.append(
            f"{Colors.colorize('Length:', Colors.RED)} Must be at least {MIN_LENGTH} characters. (Found: {len(password)})"
        )
    else:
        unmet_criteria.append(
            f"{Colors.colorize('Length:', Colors.GREEN)} Meets minimum length of {MIN_LENGTH} characters. (Found: {len(password)})"
        )

    # 2. Check character sets
    present_sets_count = 0
    sets_status = []

    if any(c in CHAR_SETS["uppercase"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Uppercase characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Uppercase characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["lowercase"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Lowercase characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Lowercase characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["numeric"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Numeric characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Numeric characters', Colors.RED)} missing.")

    if any(c in CHAR_SETS["special"] for c in password):
        present_sets_count += 1
        sets_status.append(f"{Colors.colorize('✓ Special characters', Colors.GREEN)} present.")
    else:
        sets_status.append(f"{Colors.colorize('✗ Special characters', Colors.RED)} missing.")

    unmet_criteria.extend(sets_status)

    if present_sets_count < REQUIRED_CHARACTER_SETS:
        criteria_met = False
        unmet_criteria.append(
            f"{Colors.colorize(f'Character Sets:', Colors.RED)} Requires at least {REQUIRED_CHARACTER_SETS} of 4 character sets. (Found: {present_sets_count})"
        )
    else:
        unmet_criteria.append(
            f"{Colors.colorize(f'Character Sets:', Colors.GREEN)} Meets requirement of at least {REQUIRED_CHARACTER_SETS} of 4 character sets. (Found: {present_sets_count})"
        )

    return criteria_met, unmet_criteria


# --- Password Generation Logic ---
def generate_password(length=MIN_LENGTH):
    """
    Generates a password that meets the defined criteria.

    Args:
        length (int): The desired length of the password. Must be >= MIN_LENGTH.

    Returns:
        str: A generated password, or None if generation fails unexpectedly.
    """
    if length < MIN_LENGTH:
        raise ValueError(f"Desired length {length} is less than minimum required {MIN_LENGTH}")

    for _ in range(100):  # Attempt a few times to ensure criteria are met, just in case of edge random cases
        password_chars = []
        all_available_chars = "".join(CHAR_SETS.values())

        # Ensure at least REQUIRED_CHARACTER_SETS are included
        chosen_set_keys = random.sample(list(CHAR_SETS.keys()), k=REQUIRED_CHARACTER_SETS)

        # Add one character from each of the chosen required sets
        for key in chosen_set_keys:
            password_chars.append(random.choice(CHAR_SETS[key]))

        # Fill the rest of the password length
        remaining_length = length - len(password_chars)
        for _ in range(remaining_length):
            password_chars.append(random.choice(all_available_chars))

        # Shuffle thoroughly to mix the characters
        random.shuffle(password_chars)
        generated_pass = "".join(password_chars)

        # Verify the generated password (should usually pass)
        is_valid, _ = verify_password(generated_pass)
        if is_valid and len(generated_pass) == length:  # Double check length due to shuffle/sampling
            return generated_pass

    # Fallback if generation fails after attempts (highly unlikely with this logic)
    # This part ensures we always return a compliant password if possible
    # A more robust way to ensure 3/4 sets:
    password_chars = []
    # 1. Select 3 (or 4, let's make it exactly REQUIRED_CHARACTER_SETS for simplicity here)
    #    character sets to guarantee inclusion from.
    sets_to_include = random.sample(list(CHAR_SETS.keys()), REQUIRED_CHARACTER_SETS)

    # 2. Add one character from each of these sets.
    for set_key in sets_to_include:
        password_chars.append(random.choice(CHAR_SETS[set_key]))

    # 3. For the remaining characters, pick from the union of ALL character sets.
    #    This gives more variety and helps satisfy the 3/4 rule implicitly
    #    if we hadn't explicitly added them.
    combined_chars = "".join(CHAR_SETS.values())
    for _ in range(length - len(password_chars)):
        password_chars.append(random.choice(combined_chars))

    # 4. Shuffle the list of characters to make the password random.
    random.shuffle(password_chars)
    final_password = "".join(password_chars)

    # Final check
    is_valid, _ = verify_password(final_password)
    if is_valid and len(final_password) == length:
        return final_password
    else:
        # This should ideally not be reached if logic is sound and length is sufficient
        print(Colors.colorize("Error: Could not generate a compliant password. Please try again.", Colors.RED),
              file=sys.stderr)
        return None


# --- Main Application ---
def main():
    parser = argparse.ArgumentParser(
        description=f"{Colors.colorize('Password Genie', Colors.MAGENTA + Colors.BOLD)} - Generate and Verify Secure Passwords.",
        formatter_class=argparse.RawTextHelpFormatter  # Allows for newlines in help text
    )
    subparsers = parser.add_subparsers(dest="command", required=True, help="Available commands")

    # --- Generate command ---
    generate_parser = subparsers.add_parser(
        "generate",
        help="Generate a new password.",
        description=f"""
{Colors.colorize('Generate a new password meeting the following criteria:', Colors.CYAN)}
  - At least {MIN_LENGTH} characters long.
  - Contains characters from at least {REQUIRED_CHARACTER_SETS} of these 4 sets:
    * Uppercase letters (A-Z)
    * Lowercase letters (a-z)
    * Numeric digits (0-9)
    * Special characters (e.g., !@#$%^&*)
        """
    )
    generate_parser.add_argument(
        "-l", "--length",
        type=int,
        default=MIN_LENGTH,
        help=f"Specify the length of the password (default: {MIN_LENGTH}, min: {MIN_LENGTH})."
    )
    generate_parser.add_argument(
        "--no-color", action="store_true", help="Disable colored output."
    )

    # --- Verify command ---
    verify_parser = subparsers.add_parser(
        "verify",
        help="Verify an existing password against the criteria.",
        description=f"""
{Colors.colorize('Verify an existing password against the following criteria:', Colors.CYAN)}
  - At least {MIN_LENGTH} characters long.
  - Contains characters from at least {REQUIRED_CHARACTER_SETS} of these 4 sets:
    * Uppercase letters (A-Z)
    * Lowercase letters (a-z)
    * Numeric digits (0-9)
    * Special characters (e.g., !@#$%^&*)
        """
    )
    verify_parser.add_argument(
        "password",
        type=str,
        help="The password to verify."
    )
    verify_parser.add_argument(
        "--no-color", action="store_true", help="Disable colored output."
    )

    args = parser.parse_args()

    if args.no_color:
        # Monkey patch Colors.supports_color if --no-color is used
        Colors.supports_color = lambda: False

    if args.command == "generate":
        if args.length < MIN_LENGTH:
            print(Colors.colorize(
                f"Error: Specified length {args.length} is less than the minimum required length of {MIN_LENGTH}.",
                Colors.RED), file=sys.stderr)
            sys.exit(1)

        print(Colors.colorize("Generating password...", Colors.YELLOW))
        password = generate_password(args.length)
        if password:
            print(f"\n{Colors.colorize('Generated Password:', Colors.GREEN + Colors.BOLD)}")
            print(Colors.colorize(password, Colors.WHITE + Colors.BOLD))

            # Optionally, verify the generated password and show details (should always pass)
            # print("\n--- Verification of Generated Password ---")
            # is_valid, details = verify_password(password)
            # for detail in details:
            #     print(f"  {detail}")
            # if is_valid:
            #     print(Colors.colorize("\nThis generated password meets all criteria!", Colors.GREEN))
            print(
                f"\n{Colors.colorize('Password strength:', Colors.CYAN)} {Colors.colorize('Strong (meets all defined criteria)', Colors.GREEN)}")
            print(Colors.colorize(f"Length: {len(password)}", Colors.CYAN))
        else:
            print(Colors.colorize("Failed to generate a password meeting all criteria.", Colors.RED))
            sys.exit(1)

    elif args.command == "verify":
        print(f"\n{Colors.colorize('Verifying password:', Colors.YELLOW)} '{args.password}'")
        print(f"{Colors.colorize('--- Password Criteria Status ---', Colors.BLUE + Colors.BOLD)}")
        is_valid, unmet_criteria_messages = verify_password(args.password)

        for message in unmet_criteria_messages:
            print(f"  {message}")

        if is_valid:
            print(
                f"\n{Colors.colorize('Overall Status:', Colors.GREEN + Colors.BOLD)} {Colors.colorize('Password MEETS all security criteria.', Colors.GREEN)}")
        else:
            print(
                f"\n{Colors.colorize('Overall Status:', Colors.RED + Colors.BOLD)} {Colors.colorize('Password DOES NOT MEET all security criteria.', Colors.RED)}")
            print(Colors.colorize("Please address the items marked with '✗' or 'Length/Character Sets' issues above.",
                                  Colors.YELLOW))


if __name__ == "__main__":
    main()

```