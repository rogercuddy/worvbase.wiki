[Deep Merge Dicts](#deepmerge-)  
[Test DeepMerge](#test-deepmerge)  
[Explain DM](#explain-dm)  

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

## Explain DM
Below is an explanatory text that you can share with your team to clarify how the `deep_merge` function differs from the standard dictionary `update` method in Python. This text is written in a way that is clear, concise, and suitable for team documentation or knowledge sharing.

---

### Understanding `deep_merge` vs. Standard Dictionary `update` Method

When working with dictionaries in Python, merging two dictionaries is a common task. Python's built-in dictionary `update` method is often used for this purpose, but it has limitations that may not suit all use cases, especially when dealing with nested data structures. Our custom `deep_merge` function provides a more robust and flexible alternative. Below, we explain the key differences between `deep_merge` and the standard `update` method to help you understand when and why to use `deep_merge`.

#### 1. **Shallow Merge vs. Deep Merge**
   - **Standard `update` Method**:
     - The `update` method performs a *shallow merge*. This means it only merges keys at the top level of the dictionaries. If a key exists in both dictionaries and its value is a nested structure (e.g., a dictionary or list), the entire value from the second dictionary overwrites the value in the first dictionary.
     - Example:
       ```python
       original = {"a": 1, "b": {"x": 10, "y": 20}}
       updates = {"b": {"x": 100}}
       original.update(updates)
       print(original)  # Output: {'a': 1, 'b': {'x': 100}}
       ```
       Notice that the entire nested dictionary under key `"b"` is replaced, and the `"y": 20` entry is lost.

   - **`deep_merge` Function**:
     - The `deep_merge` function performs a *deep merge*. Instead of overwriting nested structures, it recursively merges them. This means that nested dictionaries are combined key by key, preserving values from the original dictionary that are not explicitly updated.
     - Example:
       ```python
       original = {"a": 1, "b": {"x": 10, "y": 20}}
       updates = {"b": {"x": 100}}
       result = deep_merge(original, updates)
       print(result)  # Output: {'a': 1, 'b': {'x': 100, 'y': 20}}
       ```
       Notice that the `"y": 20` entry is preserved, and only `"x"` is updated.

#### 2. **Handling of Non-Dictionary Values**
   - **Standard `update` Method**:
     - The `update` method does not distinguish between value types. If a key exists in both dictionaries, the value from the second dictionary always overwrites the value in the first, regardless of the type of the values.
     - Example:
       ```python
       original = {"a": [1, 2], "b": {"x": 10}}
       updates = {"a": [3, 4], "b": "string"}
       original.update(updates)
       print(original)  # Output: {'a': [3, 4], 'b': 'string'}
       ```
       The original values are completely replaced, even if they are complex types like lists or dictionaries.

   - **`deep_merge` Function**:
     - The `deep_merge` function is type-aware. It handles nested dictionaries by merging them recursively and provides special handling for lists (currently replacing them, but this could be extended). For non-dictionary and non-list values, it behaves like `update` by replacing the original value with the new one.
     - Example:
       ```python
       original = {"a": [1, 2], "b": {"x": 10}}
       updates = {"a": [3, 4], "b": {"x": 100}}
       result = deep_merge(original, updates)
       print(result)  # Output: {'a': [3, 4], 'b': {'x': 100}}
       ```
       For nested dictionaries, it merges recursively, but for lists, it currently replaces the original list (this behavior could be customized if needed).

#### 3. **Preservation of Original Data**
   - **Standard `update` Method**:
     - The `update` method modifies the original dictionary in place. This means the original data is lost unless you explicitly create a copy of the dictionary beforehand.
     - Example:
       ```python
       original = {"a": 1, "b": 2}
       updates = {"b": 3, "c": 4}
       original.update(updates)
       print(original)  # Output: {'a': 1, 'b': 3, 'c': 4}
       ```
       The `original` dictionary is mutated, and there is no way to retrieve its original state without a prior copy.

   - **`deep_merge` Function**:
     - The `deep_merge` function is non-destructive. It creates a copy of the original dictionary before performing the merge, ensuring that the original dictionary remains unchanged. The merged result is returned as a new dictionary.
     - Example:
       ```python
       original = {"a": 1, "b": 2}
       updates = {"b": 3, "c": 4}
       result = deep_merge(original, updates)
       print(result)    # Output: {'a': 1, 'b': 3, 'c': 4}
       print(original)  # Output: {'a': 1, 'b': 2}
       ```
       Notice that `original` remains unchanged, and `result` contains the merged data.

#### 4. **Flexibility for Customization**
   - **Standard `update` Method**:
     - The `update` method provides no mechanism for customizing its behavior. It always performs a shallow merge with replacement, and there is no way to modify how it handles specific types or nested structures.

   - **`deep_merge` Function**:
     - The `deep_merge` function is designed to be extensible. For example, the `_merge_values` helper function can be modified to handle additional types (e.g., merging lists instead of replacing them) or to implement custom merge strategies for specific use cases. This makes it much more adaptable to complex requirements.

#### 5. **When to Use Each**
   - **Use `update` When**:
     - You only need to merge dictionaries at the top level (shallow merge).
     - You are okay with the original dictionary being modified in place.
     - You want a simple, fast solution and don't need to handle nested structures.

   - **Use `deep_merge` When**:
     - You need to merge nested dictionaries recursively, preserving values that are not explicitly updated.
     - You want to avoid modifying the original dictionary.
     - You need a solution that can be customized to handle specific types or merge strategies.
     - You are working with complex, deeply nested data structures.

#### Summary Table

| Feature             | `dict.update()`         | `deep_merge()`                 |
|---------------------|-------------------------|--------------------------------|
| Merge Type          | Shallow                 | Deep (recursive)               |
| Nested Dictionaries | Overwrites entire value | Merges key by key              |
| Lists               | Overwrites entire list  | Overwrites (customizable)      |
| Modifies Original   | Yes (in place)          | No (returns new dictionary)    |
| Customization       | Not possible            | Extensible via `_merge_values` |

By understanding these differences, you can choose the right tool for your specific use case and leverage `deep_merge` when working with complex, nested data structures that require careful merging.

--- 

This text should help your team understand the benefits and use cases of `deep_merge` compared to the standard `update` method, making it easier to decide when to use each approach.
