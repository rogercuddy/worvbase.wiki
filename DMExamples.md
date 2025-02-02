[Deep Merge Dicts](#deepmerge-)  


## DeepMerge 
```python
from typing import Dict, Any, Optional, List, Union, Type, Callable
from copy import deepcopy
import logging
from dataclasses import dataclass
from enum import Enum, auto

# Configure logging
logger = logging.getLogger(__name__)

class MergeStrategy(Enum):
    """Enumeration of strategies for merging lists."""
    REPLACE = auto()  # Replace existing list with new list
    EXTEND = auto()   # Extend existing list with new list
    UNIQUE = auto()   # Extend but maintain uniqueness

@dataclass
class MergeConfig:
    """Configuration for merge operation behavior.
    
    Attributes:
        max_depth: Maximum recursion depth
        type_checking: Enable strict type checking
        list_strategy: Strategy for merging lists
        type_validators: Dictionary of type-specific validation functions
    """
    max_depth: int = 100
    type_checking: bool = False
    list_strategy: MergeStrategy = MergeStrategy.REPLACE
    type_validators: Dict[Type, Callable[[Any], bool]] = None

    def __post_init__(self):
        if self.type_validators is None:
            self.type_validators = {}

class MergeError(Exception):
    """Base exception for merge operations."""
    pass

class TypeValidationError(MergeError):
    """Raised when type validation fails."""
    pass

class MaxDepthError(MergeError):
    """Raised when maximum recursion depth is exceeded."""
    pass

def deep_merge(
    base: Dict[str, Any],
    update: Dict[str, Any],
    config: Optional[MergeConfig] = None,
    _current_depth: int = 0
) -> Dict[str, Any]:
    """
    Performs an advanced deep recursive merge of two dictionaries with configurable behavior.
    
    Args:
        base: Base dictionary to merge into
        update: Dictionary whose values will override base
        config: Configuration object controlling merge behavior
        _current_depth: Internal parameter tracking recursion depth
        
    Returns:
        Dict[str, Any]: New merged dictionary
        
    Raises:
        TypeError: If either argument is not a dictionary or is None
        MaxDepthError: If maximum recursion depth is exceeded
        TypeValidationError: If type validation fails
        RecursionError: If circular references are detected
        
    Examples:
        Basic merge:
        >>> base = {'a': 1, 'b': {'c': 2}}
        >>> update = {'b': {'d': 3}, 'e': 4}
        >>> deep_merge(base, update)
        {'a': 1, 'b': {'c': 2, 'd': 3}, 'e': 4}
        
        With type checking:
        >>> config = MergeConfig(type_checking=True)
        >>> base = {'amount': 100.0}
        >>> update = {'amount': '200.0'}  # Will raise TypeValidationError
        >>> deep_merge(base, update, config)
        
        With list merging:
        >>> config = MergeConfig(list_strategy=MergeStrategy.EXTEND)
        >>> base = {'tags': [1, 2]}
        >>> update = {'tags': [3, 4]}
        >>> deep_merge(base, update, config)
        {'tags': [1, 2, 3, 4]}
        
        With custom type validation:
        >>> config = MergeConfig(
        ...     type_checking=True,
        ...     type_validators={float: lambda x: x >= 0}
        ... )
        >>> deep_merge({'rate': 0.1}, {'rate': -0.1}, config)  # Will raise TypeValidationError
    """
    # Initialize config if not provided
    if config is None:
        config = MergeConfig()
    
    # Validate inputs
    if not isinstance(base, dict) or not isinstance(update, dict):
        raise TypeError("Both arguments must be dictionaries")
    
    if base is None or update is None:
        raise TypeError("Arguments cannot be None")
    
    # Check recursion depth
    if _current_depth > config.max_depth:
        logger.error(f"Maximum merge depth {config.max_depth} exceeded")
        raise MaxDepthError(f"Maximum merge depth {config.max_depth} exceeded")
    
    # Create a deep copy to avoid modifying the original
    merged = deepcopy(base)
    
    for key, value in update.items():
        try:
            # Type validation if enabled
            if config.type_checking and key in merged:
                _validate_types(merged[key], value, config.type_validators)
            
            if key in merged:
                # Handle nested dictionaries
                if isinstance(merged[key], dict) and isinstance(value, dict):
                    merged[key] = deep_merge(
                        merged[key],
                        value,
                        config,
                        _current_depth + 1
                    )
                # Handle lists according to strategy
                elif isinstance(merged[key], list) and isinstance(value, list):
                    merged[key] = _merge_lists(merged[key], value, config.list_strategy)
                else:
                    merged[key] = deepcopy(value)
            else:
                merged[key] = deepcopy(value)
                
        except Exception as e:
            logger.error(f"Error merging key '{key}': {str(e)}")
            raise
    
    return merged

def _validate_types(base_value: Any, update_value: Any, validators: Dict[Type, Callable]) -> None:
    """
    Validates types and custom type constraints.
    
    Args:
        base_value: Original value
        update_value: New value to validate
        validators: Dictionary of type-specific validation functions
        
    Raises:
        TypeValidationError: If validation fails
    """
    # Skip None values
    if base_value is None or update_value is None:
        return
        
    # Check if types match
    if not isinstance(update_value, type(base_value)):
        raise TypeValidationError(
            f"Type mismatch: {type(base_value)} != {type(update_value)}"
        )
    
    # Apply custom validators if any exist for this type
    validator = validators.get(type(base_value))
    if validator and not validator(update_value):
        raise TypeValidationError(
            f"Validation failed for value: {update_value}"
        )

def _merge_lists(base_list: List, update_list: List, strategy: MergeStrategy) -> List:
    """
    Merges lists according to the specified strategy.
    
    Args:
        base_list: Original list
        update_list: List to merge
        strategy: Strategy to use for merging
        
    Returns:
        List: Merged list according to strategy
    """
    if strategy == MergeStrategy.REPLACE:
        return deepcopy(update_list)
    elif strategy == MergeStrategy.EXTEND:
        return deepcopy(base_list) + deepcopy(update_list)
    elif strategy == MergeStrategy.UNIQUE:
        # Use dictionary to maintain order while removing duplicates
        merged = deepcopy(base_list)
        seen = set(str(x) for x in merged)  # Convert to string for hashability
        for item in update_list:
            item_str = str(item)
            if item_str not in seen:
                merged.append(deepcopy(item))
                seen.add(item_str)
        return merged
    else:
        raise ValueError(f"Unknown merge strategy: {strategy}")

# Example usage with logging configuration
if __name__ == "__main__":
    # Configure logging
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    )
    
    # Example 1: Basic merge
    base = {
        'settings': {
            'timeout': 30,
            'retries': 3
        },
        'data': [1, 2, 3]
    }
    
    update = {
        'settings': {
            'timeout': 60,
            'new_setting': True
        },
        'data': [4, 5]
    }
    
    # Default merge
    result1 = deep_merge(base, update)
    logger.info("Basic merge result: %s", result1)
    
    # Example 2: With type checking
    config = MergeConfig(type_checking=True)
    try:
        result2 = deep_merge({'amount': 100.0}, {'amount': '200.0'}, config)
    except TypeValidationError as e:
        logger.error("Type validation error: %s", str(e))
    
    # Example 3: With list extension
    config = MergeConfig(list_strategy=MergeStrategy.EXTEND)
    result3 = deep_merge(
        {'tags': [1, 2]},
        {'tags': [3, 4]},
        config
    )
    logger.info("List extend result: %s", result3)
    
    # Example 4: With custom validation
    config = MergeConfig(
        type_checking=True,
        type_validators={
            float: lambda x: x >= 0,
            int: lambda x: x >= 0
        }
    )
    try:
        result4 = deep_merge({'rate': 0.1}, {'rate': -0.1}, config)
    except TypeValidationError as e:
        logger.error("Custom validation error: %s", str(e))
```

## Test Cases for DM
```python

import pytest
from typing import Dict, Any, List
from deep_merge import (
    deep_merge, MergeConfig, MergeStrategy,
    TypeValidationError, MaxDepthError
)

class TestDeepMerge:
    """Test suite for enhanced deep_merge function."""
    
    @pytest.fixture
    def basic_config(self) -> MergeConfig:
        """
        Provides basic merge configuration.
        
        Returns:
            MergeConfig with default settings
        """
        return MergeConfig()
    
    @pytest.fixture
    def type_checking_config(self) -> MergeConfig:
        """
        Provides configuration with type checking enabled.
        
        Returns:
            MergeConfig with type checking enabled
        """
        return MergeConfig(type_checking=True)
    
    @pytest.fixture
    def nested_dicts(self) -> tuple[Dict[str, Any], Dict[str, Any]]:
        """
        Provides pair of nested dictionaries for testing.
        
        Returns:
            Tuple of base and update dictionaries
        """
        base = {
            'a': 1,
            'b': {
                'c': 2,
                'd': {
                    'e': 3
                }
            }
        }
        update = {
            'b': {
                'd': {
                    'f': 4
                }
            }
        }
        return base, update
    
    @pytest.fixture
    def complex_financial_data(self) -> tuple[Dict[str, Any], Dict[str, Any]]:
        """
        Provides complex financial data structure for testing.
        
        Returns:
            Tuple of base and update dictionaries with financial data
        """
        base = {
            'account': {
                'id': 'ACC123',
                'balances': {
                    'USD': 1000.00,
                    'EUR': 850.00
                },
                'limits': [100, 200, 300],
                'metadata': {
                    'created': '2024-01-01',
                    'status': 'active'
                }
            }
        }
        update = {
            'account': {
                'balances': {
                    'USD': 1500.00,
                    'GBP': 750.00
                },
                'limits': [400, 500],
                'metadata': {
                    'status': 'premium',
                    'level': 'gold'
                }
            }
        }
        return base, update

    def test_basic_merge(self, basic_config: MergeConfig):
        """Test basic dictionary merge."""
        base = {'a': 1, 'b': 2}
        update = {'b': 3, 'c': 4}
        result = deep_merge(base, update, basic_config)
        assert result == {'a': 1, 'b': 3, 'c': 4}
    
    def test_nested_merge(self, nested_dicts: tuple[Dict[str, Any], Dict[str, Any]]):
        """Test merging of nested dictionaries."""
        base, update = nested_dicts
        result = deep_merge(base, update)
        assert result['b']['d'] == {'e': 3, 'f': 4}
    
    def test_complex_financial_merge(self, complex_financial_data: tuple[Dict[str, Any], Dict[str, Any]]):
        """Test merging of complex financial data structures."""
        base, update = complex_financial_data
        config = MergeConfig(list_strategy=MergeStrategy.REPLACE)
        result = deep_merge(base, update, config)
        assert result['account']['balances'] == {
            'USD': 1500.00,
            'EUR': 850.00,
            'GBP': 750.00
        }

    @pytest.mark.parametrize("strategy,expected", [
        (MergeStrategy.REPLACE, [3, 4]),
        (MergeStrategy.EXTEND, [1, 2, 3, 4]),
        (MergeStrategy.UNIQUE, [1, 2, 3, 4])
    ])
    def test_list_merge_strategies(self, strategy: MergeStrategy, expected: List[int]):
        """
        Test different list merging strategies.
        
        Args:
            strategy: List merge strategy to test
            expected: Expected result list
        """
        config = MergeConfig(list_strategy=strategy)
        base = {'list': [1, 2]}
        update = {'list': [3, 4]}
        result = deep_merge(base, update, config)
        assert result['list'] == expected
    
    def test_type_validation(self, type_checking_config: MergeConfig):
        """Test type validation enforcement."""
        base = {'amount': 100.0}
        update = {'amount': '200.0'}
        with pytest.raises(TypeValidationError):
            deep_merge(base, update, type_checking_config)
    
    def test_custom_validation(self):
        """Test custom type validation rules."""
        config = MergeConfig(
            type_checking=True,
            type_validators={float: lambda x: x >= 0}
        )
        base = {'rate': 0.1}
        update = {'rate': -0.1}
        with pytest.raises(TypeValidationError):
            deep_merge(base, update, config)
    
    def test_max_depth(self):
        """Test maximum recursion depth enforcement."""
        config = MergeConfig(max_depth=2)
        base = {'a': {'b': {'c': {'d': 1}}}}
        update = {'a': {'b': {'c': {'e': 2}}}}
        with pytest.raises(MaxDepthError):
            deep_merge(base, update, config)
    
    @pytest.mark.parametrize("base,update", [
        (None, {'a': 1}),
        ({'a': 1}, None),
        ("not_dict", {'a': 1}),
        ({'a': 1}, "not_dict")
    ])
    def test_invalid_inputs(self, base: Any, update: Any):
        """
        Test handling of invalid input types.
        
        Args:
            base: Base input to test
            update: Update input to test
        """
        with pytest.raises(TypeError):
            deep_merge(base, update)
    
    def test_unique_list_merge_with_duplicates(self):
        """Test unique list merge strategy with duplicate values."""
        config = MergeConfig(list_strategy=MergeStrategy.UNIQUE)
        base = {'list': [1, 2, 3]}
        update = {'list': [2, 3, 4]}
        result = deep_merge(base, update, config)
        assert result['list'] == [1, 2, 3, 4]
    
    @pytest.mark.parametrize("base_value,update_value,should_raise", [
        (100, 200, False),
        (100, "200", True),
        (100.0, 200.0, False),
        ([1, 2], [3, 4], False),
        ([1, 2], {'a': 1}, True),
        ({'a': 1}, {'b': 2}, False),
        ({'a': 1}, [1, 2], True)
    ])
    def test_type_checking_combinations(
        self,
        base_value: Any,
        update_value: Any,
        should_raise: bool
    ):
        """
        Test various type checking combinations.
        
        Args:
            base_value: Original value to test
            update_value: Update value to test
            should_raise: Whether TypeValidationError is expected
        """
        config = MergeConfig(type_checking=True)
        base = {'value': base_value}
        update = {'value': update_value}
        
        if should_raise:
            with pytest.raises(TypeValidationError):
                deep_merge(base, update, config)
        else:
            result = deep_merge(base, update, config)
            assert result['value'] == update_value

    def test_nested_list_merge(self):
        """Test merging of nested lists with different strategies."""
        config = MergeConfig(list_strategy=MergeStrategy.EXTEND)
        base = {
            'data': {
                'tags': [1, 2],
                'nested': {'more_tags': [3, 4]}
            }
        }
        update = {
            'data': {
                'tags': [5, 6],
                'nested': {'more_tags': [7, 8]}
            }
        }
        result = deep_merge(base, update, config)
        assert result['data']['tags'] == [1, 2, 5, 6]
        assert result['data']['nested']['more_tags'] == [3, 4, 7, 8]

    def test_immutability(self):
        """Test that original dictionaries are not modified."""
        base = {'a': {'b': [1, 2]}}
        update = {'a': {'b': [3, 4]}}
        original_base = deepcopy(base)
        original_update = deepcopy(update)
        
        result = deep_merge(base, update)
        
        assert base == original_base
        assert update == original_update
        assert result is not base
        assert result['a'] is not base['a']
        assert result['a']['b'] is not base['a']['b']

    def test_empty_structures(self):
        """Test merging with empty structures."""
        config = MergeConfig(list_strategy=MergeStrategy.EXTEND)
        base = {
            'empty_dict': {},
            'empty_list': [],
            'normal': {'a': 1}
        }
        update = {
            'empty_dict': {'new': 2},
            'empty_list': [1],
            'normal': {}
        }
        result = deep_merge(base, update, config)
        assert result['empty_dict'] == {'new': 2}
        assert result['empty_list'] == [1]
        assert result['normal'] == {'a': 1}

if __name__ == '__main__':
    pytest.main([__file__])
```
