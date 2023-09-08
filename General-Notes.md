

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
