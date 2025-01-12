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
[Temp2](#https://github.com/rogercuddy/worvbase/wiki/images/tmp2.png)



