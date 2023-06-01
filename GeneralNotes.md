

Unit testing should ideally be done on individual units of code, such as functions or methods, in isolation from the rest of the system. When unit testing is dependent on calling the main method in a module, several issues may arise:


Difficulty in isolating functions: If the main method calls multiple functions, it may be difficult to isolate individual functions for testing. This could lead to problems in identifying the specific function causing a test failure.



Greater complexity: Testing through the main method often means that the setup for each test is more complex, and it may be harder to control the exact sequence of function calls.



Increased test execution time: Calling the main method may involve executing a lot of additional code not relevant to the specific unit test, leading to increased test execution time.



Tests may be less robust: Changes in the main method or in the functions it calls could potentially break the tests, even if the individual unit of code being tested has not changed.



Difficulty in creating test cases: If the functions being tested are deeply nested or require complex setup, it can be difficult to create test cases that accurately represent all possible states of the system.



Inability to test error paths: If the main method contains error handling code, it may be difficult to write tests that trigger and then verify the correct handling of error conditions.


In light of these potential issues, it is often preferable to structure code in a way that individual units (functions or methods) can be tested independently of each other, and then use integration tests to verify that the units work correctly when they interact. This typically involves designing code in a modular way, using principles such as single responsibility and dependency injection.


https://developer.ibm.com/articles/mq-downloads/#python
https://zato.io/pymqi/
https://github.com/ibm-messaging/mq-dev-patterns/tree/master/Python
