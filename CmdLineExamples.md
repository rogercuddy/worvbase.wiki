


## Argparse with nested subcommands
```python
#!/usr/bin/env python3
import argparse


def main():
    parser = argparse.ArgumentParser(
        description="Example CLI with nested subcommands"
    )

    # Top-level parser needs subparsers
    subparsers = parser.add_subparsers(dest="command", required=True)

    # ============================================================
    # user COMMAND
    # ============================================================
    user_parser = subparsers.add_parser("user", help="Manage users")
    user_subparsers = user_parser.add_subparsers(
        dest="user_cmd", required=True
    )

    # user add
    user_add = user_subparsers.add_parser("add", help="Add a new user")
    user_add.add_argument("username", help="Username to add")
    user_add.add_argument("--admin", action="store_true",
                          help="Give the user admin privileges")
    user_add.set_defaults(func=cmd_user_add)

    # user delete
    user_del = user_subparsers.add_parser("delete", help="Delete a user")
    user_del.add_argument("username", help="Username to delete")
    user_del.add_argument("--force", action="store_true",
                          help="Force deletion without confirmation")
    user_del.set_defaults(func=cmd_user_delete)

    # ============================================================
    # system COMMAND
    # ============================================================
    system_parser = subparsers.add_parser("system", help="System operations")
    system_subparsers = system_parser.add_subparsers(
        dest="sys_cmd", required=True
    )

    # system status
    sys_status = system_subparsers.add_parser("status", help="Show system status")
    sys_status.add_argument("--verbose", action="store_true",
                            help="Show detailed system information")
    sys_status.set_defaults(func=cmd_system_status)

    # system restart
    sys_restart = system_subparsers.add_parser("restart", help="Restart system")
    sys_restart.add_argument("--now", action="store_true",
                             help="Restart immediately")
    sys_restart.set_defaults(func=cmd_system_restart)

    # Parse args and run the selected command
    args = parser.parse_args()
    args.func(args)


# --------------------------------------------------------------
# Command handlers
# --------------------------------------------------------------
def cmd_user_add(args):
    print(f"[USER ADD] username={args.username}, admin={args.admin}")


def cmd_user_delete(args):
    print(f"[USER DELETE] username={args.username}, force={args.force}")


def cmd_system_status(args):
    print(f"[SYSTEM STATUS] verbose={args.verbose}")


def cmd_system_restart(args):
    print(f"[SYSTEM RESTART] now={args.now}")


if __name__ == "__main__":
    main()

```

