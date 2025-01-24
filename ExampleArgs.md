[Example1 Arg Usage](#example1-arg-usage)  

## Example1 arg usage
```python
import argparse
import sys
from lib.encryption_utils import DefaultEncryptionUtil

# Get the singleton instance of DefaultEncryptionUtil
encryption_util = DefaultEncryptionUtil()

def encrypt_string(algorithm, key, string):
    """
    Encrypts a string using the specified algorithm.

    :param algorithm: The encryption algorithm (aes, rsa, tea).
    :param key: The key for the encryption (if required by the algorithm).
    :param string: The string to encrypt.
    :return: The encrypted string.
    """
    if algorithm == "aes":
        return encryption_util.encrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.encrypt_rsa(string, key) if key else encryption_util.encrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.encrypt_tea(string, key) if key else encryption_util.encrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def decrypt_string(algorithm, key, string):
    """
    Decrypts a string using the specified algorithm.

    :param algorithm: The decryption algorithm (aes, rsa, tea).
    :param key: The key for the decryption (if required by the algorithm).
    :param string: The string to decrypt.
    :return: The decrypted string.
    """
    if algorithm == "aes":
        return encryption_util.decrypt_aes(string)
    elif algorithm == "rsa":
        return encryption_util.decrypt_rsa(string, key) if key else encryption_util.decrypt_rsa(string)
    elif algorithm == "tea":
        return encryption_util.decrypt_tea(string, key) if key else encryption_util.decrypt_tea(string)
    else:
        raise ValueError(f"Unsupported algorithm: {algorithm}")

def main():
    parser = argparse.ArgumentParser(
        description="A command-line tool for encrypting and decrypting strings."
    )

    # Add subcommands
    subparsers = parser.add_subparsers(dest="command", required=True)

    # Encrypt subcommand
    encrypt_parser = subparsers.add_parser("enc", help="Encrypt a string.")
    encrypt_parser.add_argument("--aes", action="store_true", help="Use AES encryption.")
    encrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA encryption.")
    encrypt_parser.add_argument("--tea", action="store_true", help="Use TEA encryption (default if no algorithm is specified).")
    encrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA encryption (optional).")
    encrypt_parser.add_argument("string", nargs="?", help="The string to encrypt. If omitted, reads from stdin.")

    # Decrypt subcommand
    decrypt_parser = subparsers.add_parser("dec", help="Decrypt a string.")
    decrypt_parser.add_argument("--aes", action="store_true", help="Use AES decryption.")
    decrypt_parser.add_argument("--rsa", action="store_true", help="Use RSA decryption.")
    decrypt_parser.add_argument("--tea", action="store_true", help="Use TEA decryption (default if no algorithm is specified).")
    decrypt_parser.add_argument("--key", type=str, help="The key for RSA or TEA decryption (optional).")
    decrypt_parser.add_argument("string", nargs="?", help="The string to decrypt. If omitted, reads from stdin.")

    args = parser.parse_args()

    # Determine the algorithm
    algorithm = "tea"  # Default to TEA
    if args.aes:
        algorithm = "aes"
    elif args.rsa:
        algorithm = "rsa"
    elif args.tea:
        algorithm = "tea"

    # Read the string
    input_string = args.string or sys.stdin.read().strip()
    if not input_string:
        parser.error("No input string provided.")

    try:
        if args.command == "enc":
            result = encrypt_string(algorithm, args.key, input_string)
        elif args.command == "dec":
            result = decrypt_string(algorithm, args.key, input_string)
        print(result)
    except Exception as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)

if __name__ == "__main__":
    main()

```


## Hooks Example
```python
# Method 1: Using monkey patching
import json

# Store the original function
original_dumps = json.dumps

# Define our hook function
def dumps_hook(*args, **kwargs):
    print(f"Args received: {args}")
    print("JSON dumps was called!")
    return original_dumps(*args, **kwargs)

# Replace the original function with our hook
json.dumps = dumps_hook

# Now any call to json.dumps will go through our hook
result = json.dumps({"test": 123})


# Method 2: Using a decorator/wrapper
from functools import wraps
import requests

# Store original function
original_get = requests.get

# Create wrapper
def get_hook(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"HTTP GET request to: {args[0]}")
        return func(*args, **kwargs)
    return wrapper

# Apply hook
requests.get = get_hook(requests.get)

# Now any requests.get will go through our hook
# response = requests.get('https://api.example.com')


# Method 3: Using class inheritance
class MyList(list):
    def append(self, item):
        print(f"Appending item: {item}")
        super().append(item)

# Using the hooked list
my_list = MyList()
my_list.append(42)
```


