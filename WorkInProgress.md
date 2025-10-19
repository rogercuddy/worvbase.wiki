

## Argparse: Optional-Value Flag with Implicit Default 

In Python's `argparse`, you can achieve this behavior using the `nargs='?'` parameter combined with `const` and `default` parameters. Here's how it works:

## Basic Solution

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument(
    '--output', 
    nargs='?',      # Accepts 0 or 1 arguments
    const='default_output.txt',  # Value when flag is used without argument
    default=argparse.SUPPRESS    # Don't include in namespace if flag not used
)

args = parser.parse_args()

# Check if the option was used
if hasattr(args, 'output'):
    print(f"Output file: {args.output}")
else:
    print("Output option was not used")
```

## How it works:

- **`nargs='?'`**: Makes the argument optional (0 or 1 values)
- **`const='default_output.txt'`**: This value is used when the flag is present but no value is provided (e.g., `--output`)
- **`default=argparse.SUPPRESS`**: Prevents the argument from appearing in the namespace if the flag isn't used at all

## Example usage:

```bash
# Flag not used at all
python script.py
# Output: "Output option was not used"

# Flag used without value
python script.py --output
# Output: "Output file: default_output.txt"

# Flag used with explicit value
python script.py --output custom.txt
# Output: "Output file: custom.txt"
```

## Alternative approach (if you prefer a sentinel value):

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument(
    '--output',
    nargs='?',
    const='default_output.txt',
    default=None  # or any sentinel value
)

args = parser.parse_args()

if args.output is not None:
    print(f"Output file: {args.output}")
else:
    print("Output option was not used")
```

## Complete working example:

```python
#!/usr/bin/env python3
import argparse

def main():
    parser = argparse.ArgumentParser(description='Example with optional argument')
    parser.add_argument(
        '--config',
        nargs='?',
        const='config.ini',
        default=argparse.SUPPRESS,
        help='Configuration file (default: config.ini if specified without value)'
    )
    
    args = parser.parse_args()
    
    if hasattr(args, 'config'):
        print(f"Using config file: {args.config}")
        # Your logic here
    else:
        print("No config file specified")

if __name__ == '__main__':
    main()
```

This pattern is particularly useful for flags that can optionally take a value, where you want to distinguish between:
1. The flag not being used at all
2. The flag being used without a value (use default)
3. The flag being used with an explicit value

The key is using `argparse.SUPPRESS` as the default, which removes the attribute from the namespace entirely when the argument isn't provided, allowing you to check for its existence with `hasattr()`.


# Subcommands and Argparse
## 🐍 **Complete Tutorial: Using Subcommands with `argparse` in Python**

This tutorial will walk you through building a robust, scalable command-line interface (CLI) using Python’s built-in `argparse` module — focusing on **subcommands**, shared options, subcommand-specific behavior, and real-world best practices.

---

## 🎯 What You’ll Learn

✅ How to structure a CLI with multiple subcommands  
✅ How to define common/shared arguments across subcommands  
✅ How to add unique arguments per subcommand  
✅ How to handle arguments differently depending on the active subcommand  
✅ How to dispatch logic cleanly using function pointers  
✅ Best practices for maintainable, user-friendly CLIs

---

## 🧱 1. Why Use Subcommands?

Subcommands let you build tools like:

```bash
git commit -m "message"
docker build -t myapp .
kubectl get pods --namespace=default
```

Each subcommand (`commit`, `build`, `get`) has its own set of flags and behaviors, but shares global options (like `--help`, `--verbose`).

Without subcommands, your CLI becomes cluttered and confusing.

---

## 🛠️ 2. Basic Setup

Start by importing `argparse` and creating the main parser:

```python
import argparse

def main():
    parser = argparse.ArgumentParser(
        prog="projectctl",
        description="A project management CLI with subcommands.",
        epilog="Use 'projectctl <subcommand> --help' for more info."
    )
```

> 💡 `prog` sets the program name shown in help.  
> 💡 `epilog` adds text at the bottom of help output.

---

## 👨‍👩‍👧‍👦 3. Define Shared Arguments with a Parent Parser

Create a “parent” parser to hold arguments common to all subcommands:

```python
    # Create parent parser for shared args
    parent_parser = argparse.ArgumentParser(add_help=False)
    parent_parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="Enable verbose output"
    )
    parent_parser.add_argument(
        "--config", "-c",
        type=str,
        default="config.yaml",
        help="Path to config file (default: config.yaml)"
    )
```

> 🔑 Key: `add_help=False` prevents duplicate `--help` flags when inherited.

---

## ➕ 4. Add Subparsers

Now create the subparser container:

```python
    subparsers = parser.add_subparsers(
        title="Available Commands",
        dest="command",           # Stores which subcommand was used
        required=True,            # Python 3.7+ — forces user to pick a subcommand
        help="Choose a command to run"
    )
```

> ⚠️ Without `required=True`, your script might crash if no subcommand is given.

---

## 🆕 5. Define Individual Subcommands

### ✅ Example: `create` subcommand

```python
    create_parser = subparsers.add_parser(
        "create",
        parents=[parent_parser],   # Inherit shared args
        help="Create a new project",
        description="Initialize a new project from a template."
    )
    create_parser.add_argument(
        "name",
        type=str,
        help="Name of the new project"
    )
    create_parser.add_argument(
        "--template", "-t",
        choices=["python", "react", "go", "rust"],
        default="python",
        help="Project template to use"
    )
    create_parser.add_argument(
        "--force", "-f",
        action="store_true",
        help="Overwrite existing directory"
    )
    create_parser.set_defaults(func=create_project)  # Magic! See step 6.
```

> 💡 Positional argument `"name"` — required project name  
> 💡 `choices=` restricts input to known values  
> 💡 `set_defaults(func=...)` — assigns handler function

---

### 🔨 Example: `build` subcommand

```python
    build_parser = subparsers.add_parser(
        "build",
        parents=[parent_parser],
        help="Build the project",
        description="Compile or bundle the project for deployment."
    )
    build_parser.add_argument(
        "--target", "-T",
        choices=["debug", "release"],
        default="debug",
        help="Build configuration profile"
    )
    build_parser.add_argument(
        "--clean",
        action="store_true",
        help="Clean build artifacts before building"
    )
    build_parser.set_defaults(func=build_project)
```

---

### 🚀 Example: `deploy` subcommand

```python
    deploy_parser = subparsers.add_parser(
        "deploy",
        parents=[parent_parser],
        help="Deploy the project",
        description="Deploy built artifacts to cloud environment."
    )
    deploy_parser.add_argument(
        "--env", "-e",
        choices=["staging", "production"],
        required=True,
        help="Target environment for deployment"
    )
    deploy_parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Simulate deployment without making changes"
    )
    deploy_parser.set_defaults(func=deploy_project)
```

---

## 🔄 6. Dispatch Logic with Handler Functions

Each subcommand should map to a function that handles its logic. We do this with `set_defaults(func=...)`.

Define your handlers:

```python
def create_project(args):
    print(f"Creating project '{args.name}' from template '{args.template}'")
    if args.force:
        print("⚠️  Overwriting existing files if they exist.")
    print(f"Using config: {args.config}")
    if args.verbose:
        print("💬 Verbose: Logging extra creation steps...")

def build_project(args):
    print(f"Building project in '{args.target}' mode")
    if args.clean:
        print("🧹 Cleaning previous build artifacts...")
    print(f"Config used: {args.config}")
    if args.verbose:
        print("💬 Verbose: Showing compiler output and performance stats")

def deploy_project(args):
    print(f"Deploying to '{args.env}' environment")
    if args.dry_run:
        print("🌀 Dry-run mode: No actual changes will be made.")
    print(f"Deployment config: {args.config}")

    # Special handling: warn if verbose in production
    if args.verbose and args.env == "production":
        print("❗ Warning: Verbose logging in production may expose sensitive data!")
```

Then in `main()`:

```python
    args = parser.parse_args()
    args.func(args)  # Call the function assigned to the chosen subcommand
```

> ✅ Clean, decoupled, scalable!

---

## 🧪 7. Test Your CLI

Save as `projectctl.py` and try these commands:

```bash
# Show top-level help
python projectctl.py --help

# Show create help
python projectctl.py create --help

# Run commands
python projectctl.py create myproject --template react -v
python projectctl.py build --target release --clean -c build.conf
python projectctl.py deploy --env production --dry-run -v
```

---

## 📦 8. Advanced Tips & Best Practices

### ✅ Use `metavar` for Cleaner Help Text

```python
create_parser.add_argument(
    "name",
    metavar="<project-name>",
    help="Name of the new project"
)
```

Help output becomes:
```
positional arguments:
  <project-name>        Name of the new project
```

---

### ✅ Group Related Arguments

```python
group = create_parser.add_argument_group('Advanced Options')
group.add_argument("--timeout", type=int, default=30)
group.add_argument("--retry", type=int, default=3)
```

---

### ✅ Validate Arguments in Handlers

Don’t just rely on `choices=` or `required=` — sometimes you need custom validation:

```python
def deploy_project(args):
    if args.env == "production" and not args.config.endswith(".prod.yaml"):
        parser.error("Production deployments require a .prod.yaml config file!")
    # ... rest of logic
```

> 💡 Use `parser.error("message")` to show error + exit gracefully.

---

### ✅ Handle Unknown Subcommands Gracefully

In Python <3.7, `required=True` isn’t available. You can manually check:

```python
args = parser.parse_args()
if not hasattr(args, 'func'):
    parser.print_help()
    sys.exit(1)
args.func(args)
```

---

### ✅ Return Exit Codes

Make your CLI scripty-friendly:

```python
def create_project(args):
    try:
        # ... logic
        return 0
    except Exception as e:
        print(f"❌ Error: {e}", file=sys.stderr)
        return 1

# Then in main:
sys.exit(args.func(args))
```

---

## 🧩 9. Full Working Example

Here’s the complete, runnable code:

```python
#!/usr/bin/env python3
import argparse
import sys

def create_project(args):
    print(f"Creating project '{args.name}' from template '{args.template}'")
    if args.force:
        print("⚠️  Overwriting existing files if they exist.")
    print(f"Using config: {args.config}")
    if args.verbose:
        print("💬 Verbose: Logging extra creation steps...")
    return 0

def build_project(args):
    print(f"Building project in '{args.target}' mode")
    if args.clean:
        print("🧹 Cleaning previous build artifacts...")
    print(f"Config used: {args.config}")
    if args.verbose:
        print("💬 Verbose: Showing compiler output and performance stats")
    return 0

def deploy_project(args):
    if args.env == "production" and not args.config.endswith(".prod.yaml"):
        print("❌ Error: Production deployments require a .prod.yaml config file!", file=sys.stderr)
        return 1

    print(f"Deploying to '{args.env}' environment")
    if args.dry_run:
        print("🌀 Dry-run mode: No actual changes will be made.")
    print(f"Deployment config: {args.config}")

    if args.verbose and args.env == "production":
        print("❗ Warning: Verbose logging in production may expose sensitive data!")

    return 0

def main():
    parser = argparse.ArgumentParser(
        prog="projectctl",
        description="A project management CLI with subcommands.",
        epilog="Use 'projectctl <subcommand> --help' for more info on each command."
    )

    # Shared arguments
    parent_parser = argparse.ArgumentParser(add_help=False)
    parent_parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="Enable verbose output"
    )
    parent_parser.add_argument(
        "--config", "-c",
        type=str,
        default="config.yaml",
        help="Path to config file (default: config.yaml)"
    )

    # Subparsers
    subparsers = parser.add_subparsers(
        title="Available Commands",
        dest="command",
        required=True,
        help="Subcommand to execute"
    )

    # CREATE
    create_parser = subparsers.add_parser(
        "create",
        parents=[parent_parser],
        help="Create a new project",
        description="Initialize a new project from a template."
    )
    create_parser.add_argument(
        "name",
        metavar="<project-name>",
        help="Name of the new project"
    )
    create_parser.add_argument(
        "--template", "-t",
        choices=["python", "react", "go", "rust"],
        default="python",
        help="Project template to use"
    )
    create_parser.add_argument(
        "--force", "-f",
        action="store_true",
        help="Overwrite existing directory"
    )
    create_parser.set_defaults(func=create_project)

    # BUILD
    build_parser = subparsers.add_parser(
        "build",
        parents=[parent_parser],
        help="Build the project",
        description="Compile or bundle the project for deployment."
    )
    build_parser.add_argument(
        "--target", "-T",
        choices=["debug", "release"],
        default="debug",
        help="Build configuration profile"
    )
    build_parser.add_argument(
        "--clean",
        action="store_true",
        help="Clean build artifacts before building"
    )
    build_parser.set_defaults(func=build_project)

    # DEPLOY
    deploy_parser = subparsers.add_parser(
        "deploy",
        parents=[parent_parser],
        help="Deploy the project",
        description="Deploy built artifacts to cloud environment."
    )
    deploy_parser.add_argument(
        "--env", "-e",
        choices=["staging", "production"],
        required=True,
        help="Target environment for deployment"
    )
    deploy_parser.add_argument(
        "--dry-run",
        action="store_true",
        help="Simulate deployment without making changes"
    )
    deploy_parser.set_defaults(func=deploy_project)

    # Parse and dispatch
    args = parser.parse_args()
    sys.exit(args.func(args))

if __name__ == "__main__":
    main()
```

---

## 📚 10. Further Reading

- [Official `argparse` documentation](https://docs.python.org/3/library/argparse.html)
- [Python CLI design patterns (Real Python)](https://realpython.com/command-line-interfaces-python-argparse/)
- Consider [`click`](https://click.palletsprojects.com/) or [`typer`](https://typer.tiangolo.com/) for advanced CLIs

---

## ✅ Summary

You now know how to:

- Structure a CLI with multiple subcommands
- Share common arguments cleanly
- Add unique options per subcommand
- Dispatch logic cleanly and safely
- Validate contextually and return proper exit codes
- Write help text users will love

Go forth and build amazing CLIs! 🚀🐍

---

Let me know if you’d like to extend this into nested subcommands (`cmd subcmd subsubcmd`), plugins, autocomplete, or config file integration!
