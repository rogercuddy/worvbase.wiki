[Convert Bytes](#convertbytes)

## Convert Bytes
```python
def bytes_to_human_readable(n_bytes: int) -> str:
    """
    Convert the number of bytes to a human-readable string format.

    Args:
        n_bytes (int): The number of bytes.

    Returns:
        str: A human-readable string representing the size.

    Raises:
        ValueError: If the provided value for bytes is negative.
    """
    # Constants for unit conversions
    KB = 1024
    MB = KB * 1024
    GB = MB * 1024
    TB = GB * 1024
    PB = TB * 1024

    if n_bytes < 0:
        raise ValueError("Number of bytes must be non-negative.")

    if n_bytes < KB:
        return f"{n_bytes} B"
    elif n_bytes < MB:
        return f"{n_bytes / KB:.2f} KB"
    elif n_bytes < GB:
        return f"{n_bytes / MB:.2f} MB"
    elif n_bytes < TB:
        return f"{n_bytes / GB:.2f} GB"
    elif n_bytes < PB:
        return f"{n_bytes / TB:.2f} TB"
    else:
        return f"{n_bytes / PB:.2f} PB"

# Test the function
print(bytes_to_human_readable(1023))  # Should return "1023 B"
print(bytes_to_human_readable(2048))  # Should return "2.00 KB"
print(bytes_to_human_readable(2097152))  # Should return "2.00 MB"
print(bytes_to_human_readable(5368709120))  # Should return "5.00 GB"

# test cases
import pytest
from your_module import bytes_to_human_readable  # Replace 'your_module' with the actual module name

class TestBytesToHumanReadable:
    """Test cases for bytes_to_human_readable function."""

    @pytest.mark.parametrize("input_byte, expected_output", [
        (1023, "1023 B"),
        (2048, "2.00 KB"),
        (2097152, "2.00 MB"),
        (5368709120, "5.00 GB"),
        (10995116277760, "10.00 TB"),
        (11258999068426240, "10.00 PB")
    ])
    def test_conversion(self, input_byte, expected_output):
        """Test the byte-to-human-readable conversion."""
        assert bytes_to_human_readable(input_byte) == expected_output

    def test_negative_bytes(self):
        """Test the behavior when negative bytes are passed."""
        with pytest.raises(ValueError):
            bytes_to_human_readable(-1)

```

