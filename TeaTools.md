[TestTea](#testtea)  

## TestTea
```python
import pytest
from tea_encryption_util import TeaEncryptionUtil


class TestTeaEncryptionUtil:
    """Unit tests for the TeaEncryptionUtil class."""

    @pytest.fixture(scope='class')
    def tea_util_default(self):
        """Fixture for TeaEncryptionUtil instance with default key."""
        return TeaEncryptionUtil()

    @pytest.fixture(scope='class')
    def tea_util_custom(self):
        """Fixture for TeaEncryptionUtil instance with custom key."""
        return TeaEncryptionUtil(key='mysecurekey')

    def test_decrypt_perl_compatibility(self, tea_util_default):
        """Test decryption compatibility with Perl code."""
        encrypted_str = "7IHNgq87FL8b72T9GUFZNA"
        decrypted_str = tea_util_default.decrypt(encrypted_str)
        assert decrypted_str == "teststring0", f"Test failed: {decrypted_str}"

    def test_encrypt_decrypt_default_key(self, tea_util_default):
        """Test encryption and decryption with the default key."""
        original_str = "somerandomstring"
        encrypted_str = tea_util_default.encrypt(original_str)
        decrypted_str = tea_util_default.decrypt(encrypted_str)
        assert decrypted_str == original_str, f"Encryption/Decryption failed: {decrypted_str}"

    def test_encrypt_decrypt_custom_key(self, tea_util_custom):
        """Test encryption and decryption with a custom key."""
        original_str = "anotherstring"
        encrypted_str = tea_util_custom.encrypt(original_str)
        decrypted_str = tea_util_custom.decrypt(encrypted_str)
        assert decrypted_str == original_str, f"Encryption/Decryption failed: {decrypted_str}"

    def test_encrypt_decrypt_override_key(self, tea_util_default):
        """Test encryption and decryption with an overridden key."""
        original_str = "yetanotherstring"
        custom_key = "differentkey"
        encrypted_str = tea_util_default.encrypt(original_str, key=custom_key)
        decrypted_str = tea_util_default.decrypt(encrypted_str, key=custom_key)
        assert decrypted_str == original_str, f"Encryption/Decryption failed: {decrypted_str}"

# To run the tests, use the command:
# pytest test_tea_encryption_util.py
```

```python
import struct
import random
from typing import Dict, Any


class TeaEncryptionUtil:
    """Utility class for TEA (Tiny Encryption Algorithm) encryption and decryption.

    Attributes:
        key (str): The encryption key.
    """

    _a2b: dict[str | Any, int | Any] = {
        'A': 0, 'B': 1, 'C': 2, 'D': 3, 'E': 4, 'F': 5, 'G': 6, 'H': 7,
        'I': 8, 'J': 9, 'K': 10, 'L': 11, 'M': 12, 'N': 13, 'O': 14, 'P': 15,
        'Q': 16, 'R': 17, 'S': 18, 'T': 19, 'U': 20, 'V': 21, 'W': 22, 'X': 23,
        'Y': 24, 'Z': 25, 'a': 26, 'b': 27, 'c': 28, 'd': 29, 'e': 30, 'f': 31,
        'g': 32, 'h': 33, 'i': 34, 'j': 35, 'k': 36, 'l': 37, 'm': 38, 'n': 39,
        'o': 40, 'p': 41, 'q': 42, 'r': 43, 's': 44, 't': 45, 'u': 46, 'v': 47,
        'w': 48, 'x': 49, 'y': 50, 'z': 51, '0': 52, '1': 53, '2': 54, '3': 55,
        '4': 56, '5': 57, '6': 58, '7': 59, '8': 60, '9': 61, '-': 62, '_': 63,
    }

    _b2a = {v: k for k, v in _a2b.items()}
    _a2b['+'] = 62

    def __init__(self, key='rogmud'):
        """Initialize the TeaEncryptionUtil class.

        Args:
            key (str): The encryption key.
        """
        self.key = key

    @staticmethod
    def _str2binary(s):
        """Convert a string to a list of 32-bit integers.

        Args:
            s (str): The input string.

        Returns:
            list: A list of 32-bit integers.
        """
        result = []
        for i in range(0, len(s), 4):
            part = s[i:i + 4].ljust(4, '\0').encode('latin-1')
            result.append(struct.unpack(">I", part)[0])
        return result

    @staticmethod
    def _binary2str(l):
        """Convert a list of 32-bit integers to a string.

        Args:
            l (list): A list of 32-bit integers.

        Returns:
            str: The output string.
        """
        result = b''.join([struct.pack(">I", x) for x in l])
        return result.decode('latin-1')

    def _ascii2str(self, a):
        """Convert a pseudo-base64 string to a byte string.

        Args:
            a (str): The pseudo-base64 input string.

        Returns:
            str: The output byte string.
        """
        a = ''.join([c for c in a if c in self._a2b])
        result = []
        i = 0
        while i < len(a):
            b1 = self._a2b[a[i]] << 2
            if i + 1 < len(a):
                b1 |= self._a2b[a[i + 1]] >> 4
                result.append(b1)
                b2 = (self._a2b[a[i + 1]] & 15) << 4
                if i + 2 < len(a):
                    b2 |= self._a2b[a[i + 2]] >> 2
                    result.append(b2)
                    b3 = (self._a2b[a[i + 2]] & 3) << 6
                    if i + 3 < len(a):
                        b3 |= self._a2b[a[i + 3]]
                        result.append(b3)
            i += 4
        return bytes(result).decode('latin-1')

    def _str2ascii(self, b):
        """Convert a byte string to a pseudo-base64 string.

        Args:
            b (str): The input byte string.

        Returns:
            str: The pseudo-base64 output string.
        """
        result = []
        i = 0
        while i < len(b):
            b1 = ord(b[i])
            i += 1
            result.append(self._b2a[b1 >> 2])
            carry = b1 & 3
            if i >= len(b):
                result.append(self._b2a[carry << 4])
                break
            b2 = ord(b[i])
            i += 1
            result.append(self._b2a[(b2 >> 4) | (carry << 4)])
            carry = b2 & 15
            if i >= len(b):
                result.append(self._b2a[carry << 2])
                break
            b3 = ord(b[i])
            i += 1
            result.append(self._b2a[(b3 >> 6) | (carry << 2)])
            result.append(self._b2a[b3 & 63])
        return ''.join(result)

    def _binarydigest(self, s):
        """Generate a binary digest from a string.

        Args:
            s (str): The input string.

        Returns:
            tuple: A tuple of four 32-bit integers representing the binary digest.
        """
        s = chr(15 - (len(s) % 16)) + s + '\0' * (15 - (len(s) % 16))
        str_binary = self._str2binary(s)
        key = [0x61626364, 0x62636465, 0x63646566, 0x64656667]
        c0, c1 = 0x61626364, 0x62636465
        c2, c3 = 0x61626364, 0x62636465
        for i in range(0, len(str_binary), 4):
            v0, v1, v2, v3 = str_binary[i:i + 4]
            c0, c1 = self._tea_code(v0 ^ c0, v1 ^ c1, *key)
            c2, c3 = self._tea_code(v2 ^ c2, v3 ^ c3, *key)
            c0, c1, c2, c3 = c1, c2, c3, c0
        return c0, c1, c2, c3

    @staticmethod
    def _tea_code(v0, v1, k0, k1, k2, k3):
        """Encrypt a 64-bit block using the TEA algorithm.

        Args:
            v0 (int): The first 32 bits of the block.
            v1 (int): The second 32 bits of the block.
            k0 (int): The first 32 bits of the key.
            k1 (int): The second 32 bits of the key.
            k2 (int): The third 32 bits of the key.
            k3 (int): The fourth 32 bits of the key.

        Returns:
            tuple: A tuple of two 32-bit integers representing the encrypted block.
        """
        delta = 0x9e3779b9
        sum = 0
        for _ in range(32):
            sum += delta
            v0 += ((v1 << 4) + k0) ^ (v1 + sum) ^ ((v1 >> 5) + k1)
            v0 &= 0xFFFFFFFF
            v1 += ((v0 << 4) + k2) ^ (v0 + sum) ^ ((v0 >> 5) + k3)
            v1 &= 0xFFFFFFFF
        return v0, v1

    @staticmethod
    def _tea_decode(v0, v1, k0, k1, k2, k3):
        """Decrypt a 64-bit block using the TEA algorithm.

        Args:
            v0 (int): The first 32 bits of the block.
            v1 (int): The second 32 bits of the block.
            k0 (int): The first 32 bits of the key.
            k1 (int): The second 32 bits of the key.
            k2 (int): The third 32 bits of the key.
            k3 (int): The fourth 32 bits of the key.

        Returns:
            tuple: A tuple of two 32-bit integers representing the decrypted block.
        """
        delta = 0x9e3779b9
        sum = delta << 5
        for _ in range(32):
            v1 -= ((v0 << 4) + k2) ^ (v0 + sum) ^ ((v0 >> 5) + k3)
            v1 &= 0xFFFFFFFF
            v0 -= ((v1 << 4) + k0) ^ (v1 + sum) ^ ((v1 >> 5) + k1)
            v0 &= 0xFFFFFFFF
            sum -= delta
        return v0, v1

    def encrypt(self, s, key=None):
        """Encrypt a string using the TEA algorithm.

        Args:
            s (str): The input string.
            key (str, optional): The encryption key. Defaults to None.

        Returns:
            str: The encrypted string in pseudo-base64 format.
        """
        key = self._binarydigest(key if key else self.key)
        npads = 7 - (len(s) % 8)
        s = chr(npads | 0xF8) + s + ''.join(chr(random.randint(0, 255)) for _ in range(npads))
        blocks = self._str2binary(s)
        c0, c1 = 0x61626364, 0x62636465
        result = []
        for i in range(0, len(blocks), 2):
            v0, v1 = blocks[i:i + 2]
            c0, c1 = self._tea_code(v0 ^ c0, v1 ^ c1, *key)
            result.extend([c0, c1])
        return self._str2ascii(self._binary2str(result))

    def decrypt(self, s, key=None):
        """Decrypt a pseudo-base64 string using the TEA algorithm.

        Args:
            s (str): The encrypted pseudo-base64 string.
            key (str, optional): The decryption key. Defaults to None.

        Returns:
            str: The decrypted string.
        """
        key = self._binarydigest(key if key else self.key)
        blocks = self._str2binary(self._ascii2str(s))
        c0, c1 = 0x61626364, 0x62636465
        result = []
        for i in range(0, len(blocks), 2):
            v0, v1 = blocks[i:i + 2]
            de0, de1 = self._tea_decode(v0, v1, *key)
            result.extend([c0 ^ de0, c1 ^ de1])
            c0, c1 = v0, v1
        decrypted_str = self._binary2str(result)
        npads = ord(decrypted_str[0]) & 7
        return decrypted_str[1:-(npads) or None]


# Testing the conversion
if __name__ == "__main__":
    key = "rogmud"
    encrypted_str = "7IHNgq87FL8b72T9GUFZNA"
    tea_util = TeaEncryptionUtil(key)
    decrypted_str = tea_util.decrypt(encrypted_str)
    assert decrypted_str == "teststring0", f"Test failed: {decrypted_str}"

    # Further tests
    original_str = "somerandomstring"
    key = "mysecurekey"
    encrypted_str = tea_util.encrypt(original_str, key)
    decrypted_str = tea_util.decrypt(encrypted_str, key)
    assert decrypted_str == original_str, f"Encryption/Decryption failed: {decrypted_str}"

    print("All tests passed.")
```