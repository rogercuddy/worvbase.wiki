[Deep Merge Dicts](#deepmerge-)  
[Test DeepMerge](#test-deepmerge]  

## DeepMerge 
```python
from typing import Any, Dict, List, TypeAlias, Union, Callable

# Type alias for dictionaries that can be deeply merged
MergeableDict: TypeAlias = Dict[str, Any]


def deep_merge(original: MergeableDict, updates: MergeableDict) -> MergeableDict:
    """
    Recursively merge two dictionaries, with values from updates overwriting original.
    Handles nested dictionaries and lists at any depth.

    Args:
        original: The original dictionary to merge into
        updates: The dictionary with updates to merge

    Returns:
        A new merged dictionary with combined values
    """
    # Create a copy of original to avoid modifying it directly
    result = original.copy()

    for key, update_value in updates.items():
        if key not in result:
            # Key doesn't exist in original, simply add it
            result[key] = update_value
        else:
            # Key exists in both dictionaries, handle based on value types
            original_value = result[key]
            result[key] = _merge_values(original_value, update_value)

    return result


def _merge_values(original_value: Any, update_value: Any) -> Any:
    """Helper function to merge values based on their types."""
    # If both values are dictionaries, recurse
    if isinstance(original_value, dict) and isinstance(update_value, dict):
        return deep_merge(original_value, update_value)
    # If both values are lists, merge them
    elif isinstance(original_value, list) and isinstance(update_value, list):
        return update_value  # Simple replacement - could be enhanced to merge lists
    # For all other cases, use the new value
    else:
        return update_value

```

## Test DeepMerge
```python
import pytest
from arena.deep_merge.grok_deep_merge import deep_merge


@pytest.fixture
def basic_dictionaries():
    """Fixture providing basic dictionaries for simple merge tests."""
    return {
        "original": {"a": 1, "b": 2},
        "updates": {"b": 3, "c": 4},
        "expected": {"a": 1, "b": 3, "c": 4}
    }


@pytest.fixture
def nested_dictionaries():
    """Fixture providing nested dictionaries for complex merge tests."""
    original = {
        "a": {
            "b": {"c": 1, "d": 2},
            "e": 3
        }
    }
    updates = {
        "a": {
            "b": {"c": 4, "f": 5},
            "g": 6
        }
    }
    expected = {
        "a": {
            "b": {"c": 4, "d": 2, "f": 5},
            "e": 3,
            "g": 6
        }
    }
    return {"original": original, "updates": updates, "expected": expected}


@pytest.fixture
def list_dictionaries():
    """Fixture providing dictionaries with lists for list handling tests."""
    original = {
        "a": [1, 2, 3],
        "b": {"x": [4, 5, 6]}
    }
    updates = {
        "a": [7, 8, 9],
        "b": {"x": [10, 11]}
    }
    expected = {
        "a": [7, 8, 9],
        "b": {"x": [10, 11]}
    }
    return {"original": original, "updates": updates, "expected": expected}


class TestBasicMerging:
    """Tests for basic dictionary merging functionality."""

    def test_simple_merge(self, basic_dictionaries):
        """Test merging of two simple dictionaries with overlapping keys."""
        result = deep_merge(basic_dictionaries["original"], basic_dictionaries["updates"])
        assert result == basic_dictionaries["expected"]

    def test_empty_original(self):
        """Test merging when the original dictionary is empty."""
        original = {}
        updates = {"a": 1, "b": 2}
        expected = {"a": 1, "b": 2}
        assert deep_merge(original, updates) == expected

    def test_empty_updates(self):
        """Test merging when the updates dictionary is empty."""
        original = {"a": 1, "b": 2}
        updates = {}
        assert deep_merge(original, updates) == original

    def test_no_overlap(self):
        """Test merging dictionaries with no overlapping keys."""
        original = {"a": 1, "b": 2}
        updates = {"c": 3, "d": 4}
        expected = {"a": 1, "b": 2, "c": 3, "d": 4}
        assert deep_merge(original, updates) == expected


class TestNestedDictMerging:
    """Tests for merging nested dictionaries."""

    def test_single_level_nesting(self):
        """Test merging dictionaries with one level of nesting."""
        original = {
            "a": {"x": 1, "y": 2},
            "b": 3
        }
        updates = {
            "a": {"y": 3, "z": 4},
            "c": 5
        }
        expected = {
            "a": {"x": 1, "y": 3, "z": 4},
            "b": 3,
            "c": 5
        }
        assert deep_merge(original, updates) == expected

    def test_multi_level_nesting(self, nested_dictionaries):
        """Test merging dictionaries with multiple levels of nesting."""
        result = deep_merge(
            nested_dictionaries["original"],
            nested_dictionaries["updates"]
        )
        assert result == nested_dictionaries["expected"]


class TestListHandling:
    """Tests for handling lists within dictionaries."""

    def test_list_replacement(self, list_dictionaries):
        """Test that lists are replaced rather than merged."""
        result = deep_merge(
            list_dictionaries["original"],
            list_dictionaries["updates"]
        )
        assert result == list_dictionaries["expected"]

    def test_mixed_list_dict(self):
        """Test merging when lists contain dictionaries."""
        original = {
            "a": [{"x": 1}, {"y": 2}],
            "b": 3
        }
        updates = {
            "a": [{"x": 3}, {"z": 4}]
        }
        expected = {
            "a": [{"x": 3}, {"z": 4}],
            "b": 3
        }
        assert deep_merge(original, updates) == expected


class TestTypeHandling:
    """Tests for handling different value types."""

    def test_different_types(self):
        """Test merging dictionaries with various value types."""
        original = {
            "a": 1,
            "b": "string",
            "c": True,
            "d": None
        }
        updates = {
            "a": 2,
            "b": "new_string",
            "c": False,
            "d": "not_none"
        }
        expected = {
            "a": 2,
            "b": "new_string",
            "c": False,
            "d": "not_none"
        }
        assert deep_merge(original, updates) == expected

    def test_type_overwrite(self):
        """Test that values of different types overwrite the original."""
        original = {
            "a": 1,
            "b": {"x": 1},
            "c": [1, 2, 3]
        }
        updates = {
            "a": "string",
            "b": 2,
            "c": "string"
        }
        expected = {
            "a": "string",
            "b": 2,
            "c": "string"
        }
        assert deep_merge(original, updates) == expected


class TestOriginalPreservation:
    """Tests to ensure original dictionary is not modified."""

    def test_original_not_modified(self):
        """Test that the original dictionary is not modified by the merge."""
        original = {
            "a": 1,
            "b": {"x": 1, "y": 2},
            "c": [1, 2, 3]
        }
        original_copy = original.copy()
        updates = {
            "a": 2,
            "b": {"x": 3, "z": 4},
            "c": [4, 5, 6]
        }
        deep_merge(original, updates)
        assert original == original_copy


if __name__ == "__main__":
    pytest.main([__file__, "-v"])

```