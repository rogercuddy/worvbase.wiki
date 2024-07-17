
## Case review
When writing a test case for review by someone unfamiliar with the specifics of the operating system, programming language, and data, it's important to include comprehensive and clear details. Here are the components that should be provided:

Test Case Identifier:

A unique identifier for the test case. This helps in tracking and referencing the test case easily.
Test Case Title:

A brief and descriptive title for the test case.
Objective:

A clear statement of what the test case is intended to verify. This should describe the purpose of the test in simple terms.
Preconditions:

Any preconditions or setup required before executing the test. This includes initial state of the system, data setup, and any necessary configurations.
Test Data:

Detailed description of the test data to be used, including specific values, formats, and any necessary metadata. This ensures the reviewer understands what data is needed and why.
Test Steps:

Step-by-step instructions on how to execute the test. Each step should be clear, concise, and include any necessary details to perform the action.
Expected Results:

The expected outcome of the test steps. This should describe what the system should do in response to the test steps, including any specific outputs, changes in state, or messages.
Postconditions:

Any cleanup or teardown steps required after the test is executed. This ensures the system is left in a consistent state for subsequent tests.
Assumptions and Dependencies:

Any assumptions made during the creation of the test case, such as assumed system behavior or dependencies on other components or services.
Test Environment:

A description of the test environment, including hardware, software, network configurations, and any other relevant details. Even though the reviewer might not know the specifics, this helps in understanding the context of the test.
Additional Notes:

Any additional information that might be useful for understanding or executing the test case. This could include diagrams, screenshots, or references to related documentation.
Author and Date:

The name of the person who wrote the test case and the date it was written or last updated.
Example of a Test Case
Test Case Identifier:
TC-001

Test Case Title:
Verify User Login Functionality

Objective:
To verify that a user can successfully log into the system using valid credentials.

Preconditions:
The user must have a valid account in the system.
The system must be up and running.
The login page must be accessible.
Test Data:
Username: testuser
Password: P@ssw0rd
Test Steps:
Navigate to the login page.
Enter the username "testuser" in the username field.
Enter the password "P@ssw0rd" in the password field.
Click the "Login" button.
Expected Results:
The user is redirected to the dashboard page.
The welcome message "Welcome, testuser" is displayed on the dashboard.
The user's session is active and valid.
Postconditions:
The user is logged out of the system.
Assumptions and Dependencies:
It is assumed that the login page is functioning correctly.
The test depends on the authentication service being available.
Test Environment:
Web browser: Chrome 91.0
Operating System: Windows 10
Network: Local intranet
Additional Notes:
Refer to the "User Authentication" section in the system documentation for more details on the login process.
Author and Date:
Author: Rog
Date: 2024-07-17
By including these components, the test case becomes comprehensive and understandable, allowing the reviewer to evaluate it effectively regardless of their familiarity with the specifics.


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


## Skills short list

Certainly, Rog. Given the nature of the position requiring strong skills in Linux, SSH/SFTP, Perl, Python, and shell scripting, here's a refined skills list that should aptly describe the qualifications for a candidate.

Required Technical Skills
Linux System Administration

Deep understanding of Linux operating systems, including installation, configuration, and maintenance tasks.
Proficiency in process and service management, as well as system optimization.
Command-Line Interface (CLI)

Mastery of command-line utilities and tools for file manipulation, text processing, and system monitoring.
SSH/SFTP

Expertise in setting up, configuring, and maintaining SSH servers.
Strong knowledge of SFTP for secure file transfers, including setting up chroot environments.
Shell Scripting

High-level ability to write robust, efficient, and maintainable shell scripts, preferably in Bash.
Familiarity with scripting best practices, including error handling and logging.
Python Programming

Good command of Python for automation, data manipulation, and server-side development.
Familiarity with Python's standard library and third-party modules relevant to system administration.
Perl Programming

Strong skills in Perl for text processing and system tasks.
Knowledge of CPAN modules that aid in system administration.
Networking

Understanding of network protocols, firewall rules, and load balancers in a Linux environment.
Desired Soft Skills
Analytical Skills
Ability to troubleshoot complex issues efficiently, drawing upon a strong understanding of Linux internals.
Communication Skills
Capability to document code and processes clearly for team members and stakeholders.
Team Collaboration
Aptitude for working in a team environment, including experience with version control systems like Git.
Optional Skills
Cloud Computing

Familiarity with cloud platforms like AWS or Azure, particularly in deploying and managing Linux instances.
Containerization

Experience with containerization technologies like Docker or Kubernetes is a plus.
Monitoring Tools

Knowledge of system and network monitoring tools like Nagios, Grafana, or Prometheus.
By including these skills in the job description, you're likely to attract candidates well-suited for a role that demands a strong background in Linux, SSH/SFTP, and scripting languages like Perl and Python.




User
what would be appropriate wording for requiring the candidate knows how all the 'extras' in ssh authorized_keys work (such as from address, command= , etc) and how user custom ssh config file works plus most common options. Also how to describe that knowing how version control works is important more so than experience with any specific version control software?
ChatGPT
Certainly, Rog. When describing the requirements for a candidate's deep understanding of SSH and its advanced features, as well as a conceptual grasp of version control, consider the following wording:

Required Technical Skills
SSH/SFTP Advanced Features
SSH authorized_keys Mastery: Candidate must possess an in-depth understanding of the advanced features in SSH's authorized_keys files. This includes, but is not limited to, the use of 'from' addresses, command= restrictions, and other key options for enhanced security and automation.

User-Specific SSH Configurations: Must be adept at leveraging user-level SSH configuration files to customize SSH client behavior. Should be familiar with the most common options such as Host, ProxyJump, User, Port, and so forth.

Desired Soft Skills
Version Control Concepts
Version Control Agnosticism: While experience with specific version control systems like Git, SVN, or Mercurial is beneficial, what's more crucial is a robust understanding of the fundamental principles of version control—branching, merging, conflict resolution, etc. The candidate should be able to adapt this knowledge to any version control environment.
By using this wording, you make it clear that the focus is not just on basic know-how but on a deep, nuanced understanding of SSH features and version control concepts. This will help attract candidates who can operate effectively at a high level in these areas.
