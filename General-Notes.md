

## Mocking vs Monkey Patching

Both mocking and monkey patching are techniques used in software testing, particularly in unit tests, to isolate the code under test from external dependencies or functions. Although the two terms are sometimes used interchangeably, they have distinct characteristics and use-cases. Here's a breakdown:

Mocking
Purpose: Mocking is primarily used to simulate the behavior of real objects in a controlled way.
Granularity: Mocking can be fine-grained, allowing for the specification of return values, the order of method calls, and the number of times methods are called, among other things.
Control: Mocks can be programmed to follow specific behaviors, like throwing exceptions, returning predetermined values, or executing callbacks.
Verification: Mocking frameworks usually provide functionalities to assert how a mock has been used, e.g., what methods were called and what parameters were passed.
Libraries: Python has libraries specifically designed for mocking, such as unittest.mock in the standard library or the mocker fixture in pytest.
Lifecycle: Mocks are usually set up just before a test runs and are torn down automatically after the test, often by the testing framework itself.
Example with Python's unittest.mock:

```python
Copy code
from unittest.mock import Mock
mock_obj = Mock()
mock_obj.some_method.return_value = 'some value'
```

Monkey Patching
Purpose: Monkey patching is used to dynamically alter the behavior of classes or modules at runtime.
Granularity: Monkey patching is generally coarser and lacks built-in mechanisms for specifying return values or counting method calls.
Control: While you can make a monkey-patched function do anything, the patching usually happens directly on the class or module, affecting all instances.
Verification: Monkey patching doesn't provide a built-in way to verify how a function was called or what arguments were passed to it.
Libraries: Python doesn't have a standard library specifically for monkey patching, but you can easily do it using standard Python code.
Lifecycle: You are generally responsible for setting up and tearing down monkey patches, which can lead to side-effects if not managed carefully.
Example of Monkey Patching:

```python
import some_module
def fake_function(*args, **kwargs):
    return 'fake value'
some_module.some_function = fake_function
```

Summary:
Mocking is more controlled and usually involves using specialized libraries that provide a range of features to simulate and inspect object behavior.
Monkey Patching is more of a "quick and dirty" technique for dynamically changing behavior, without the same level of control or inspection capabilities.
In the context of unit tests, mocking is generally preferred over monkey patching for its fine-grained control and the ability to verify interactions, unless the latter is specifically required for testing more complex, integrated behaviors.