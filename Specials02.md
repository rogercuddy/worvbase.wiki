[Executable Config](#executable-config)  



## Executable Config
O3: Below is a “play-book” that most teams follow when they have to keep the “executable-config” idea but switch from Perl to Python.

------------------------------------------------
1. Mechanics – ways to execute a user file
------------------------------------------------
Method                           | 1-liner                                    | What you get back
--------------------------------|--------------------------------------------|---------------------------------
`runpy.run_path()`              | `cfg = runpy.run_path(path_to_py)`         | A plain dict; no module created.
`exec()`                        | `exec(open(f).read(), g, l)`               | Whatever names you leave in `l`.
`importlib` (+ temp module)     | `mod = load_module_from_path(f)` (see below) | A real module object.
`subprocess + python -c/-m`     | Run file in another interpreter            | Full isolation; slower.

A helper for the importlib way:

```python
import importlib.util, pathlib, types

def load_module_from_path(path: str, name: str | None = None) -> types.ModuleType:
    path = pathlib.Path(path)
    spec = importlib.util.spec_from_file_location(name or path.stem, path)
    mod  = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)          # runs file
    return mod
```

------------------------------------------------
2. Typical pattern for “tier + overrides”
------------------------------------------------
```python
# config_loader.py
from pathlib import Path
import runpy, os

BASE_DIR = Path(__file__).parent
TIER     = os.getenv("APP_TIER", "dev")      # prod / qa / dev / …

def _load(path):
    return runpy.run_path(path, init_globals=dict(TIER=TIER))

def load_config():
    cfg = _load(BASE_DIR / f"{TIER}_defaults.py")   # ➊ always present

    # ➋ apply zero or more overrides in lexical order
    for override in sorted((BASE_DIR / "overrides").glob("*.py")):
        cfg.update(_load(override))

    return cfg
```

• A developer drops `overrides/janes_test.py` with arbitrary Python – it is picked up automatically.  
• Users instantiate config once at start-up:

```python
CONF = load_config()
DB_DSN = CONF["DB_DSN"]
```

------------------------------------------------
3. How dangerous is `exec` really?
------------------------------------------------
Python was never meant to be “restricted-exec safe”.  If an attacker can write Python they can usually break out of anything you do in-process (monkey–patch built-ins, import `os`, fork shells, …).  
So protection is layered:

Layer                         | Practical action
----------------------------- | -------------------------------------------------------
File-system trust             | You already have this (“only ops/devs can write”).
Process privilege             | Run the service as a non-root user, no sudo, limited filesystem ACLs.
OS sandbox (optional)         | Docker / chroot / seccomp / gVisor / Firejail, etc.
Time/CPU restraint            | Run code in a separate process and give it cgroup / ulimit.
Language sandbox *(weak)*     | Provide a trimmed `__builtins__`, but do **not** treat this as a hard guarantee.

Example of the weak “namespace sandbox”:

```python
SAFE_BUILTINS = {
    "str": str, "int": int, "float": float,
    "dict": dict, "list": list, "set": set,
    "len": len, "sum": sum, "min": min, "max": max,
}
ns = {}
exec(code, {"__builtins__": SAFE_BUILTINS, "TIER": TIER}, ns)
```

This stops accidental `import os; os.remove("/")`, but a determined attacker can still smash it with e.g. `().__class__.__bases__[0].__subclasses__()` tricks. Use only when you already trust writers.

------------------------------------------------
4. Hardening checklist
------------------------------------------------
☑ Separate Unix user/UID that owns the running process.  
☑ Read-only root FS mount if possible.  
☑ Optional: launch config evaluation in a subprocess, pass the resulting dict over a pipe (prevents infinite loops crashing your main service).  
☑ Validate the keys/values you actually care about (e.g. make sure `DB_PORT` is an int, `MODE` in { "ro", "rw" }, etc.).  
☑ Keep the “dynamic” surface area small – anything constant per tier goes in a static data file (YAML, TOML), only the weird edge cases live in the executable override.

------------------------------------------------
5. If you can get rid of arbitrary code – even better!
------------------------------------------------
Perl historically used `.pl` configs because Perl didn’t have good data-only formats.  
In 2024 you have:

• TOML (`tomli`, `tomllib`) – feels like `ini` but typed.  
• YAML – flexible, but please pin loader (`yaml.safe_load`).  
• JSON + Jinja2 – for “templated” configs.  
• Pydantic v2 / `dataclasses` – Python file but only declarative assignments.

If 95 % of your overrides are “just assign a different constant”, switching to data-only wins you auditability and safety; leave a single back-door like `PYTHON_CONFIG_HOOK=/path/hook.py` for the 5 % heavy cases.

------------------------------------------------
Bottom line
------------------------------------------------
• `runpy.run_path()` or an `importlib` helper gives you “import a file on the fly” in one line.  
• Chain default-per-tier file(s) first, then zero or more override files, last-writer-wins.  
• Execute the code in a controlled namespace or (better) in a throw-away subprocess under a low-privilege user.  
• True security comes from OS isolation and access control, not from trying to cripple Python’s `exec`.


## PW Complexity
O4M
Here’s a self-contained Python3 script that does exactly what you asked—on Linux it can generate a 25–35 char password (securely, with at least 3 of 4 categories) or verify an existing one.  It even has:

• ANSI-colorized output  
• Optional length override (within range)  
• A “copy to clipboard” switch (using `xclip`)  

Save it as, e.g. `password_tool.py`, `chmod +x`, and enjoy:

```python
#!/usr/bin/env python3
"""
password_tool.py

Generate or verify passwords between 25 and 35 chars long,
with at least 3 of these 4 categories:
  - lowercase
  - uppercase
  - digits
  - special chars (-~#%()*,./;:?[]`{|}+<=>)

Usage:
  ./password_tool.py generate [--length N] [--copy]
  ./password_tool.py verify   <password>
"""

import argparse
import secrets
import string
import subprocess
import sys

# ANSI colors
class C:
    RED    = '\033[31m'
    GREEN  = '\033[32m'
    YELLOW = '\033[33m'
    CYAN   = '\033[36m'
    BOLD   = '\033[1m'
    ENDC   = '\033[0m'

SPECIALS = "-~#%()*,./;:?[]`{|}+<=>"
LOWER    = string.ascii_lowercase
UPPER    = string.ascii_uppercase
DIGITS   = string.digits
ALL_CHARS = LOWER + UPPER + DIGITS + SPECIALS

MIN_LEN = 25
MAX_LEN = 35

def generate_password(length: int) -> str:
    """Generate a secure password of given length with ≥3 categories."""
    if length < MIN_LEN or length > MAX_LEN:
        raise ValueError(f"Length must be between {MIN_LEN} and {MAX_LEN}.")
    # Ensure at least 3 categories are represented
    categories = [LOWER, UPPER, DIGITS, SPECIALS]
    # pick 3 categories randomly to guarantee coverage
    chosen = secrets.choice(categories)
    # More robust: pick at least one from 3 distinct categories
    seeds = []
    cats = secrets.sample(categories, k=3)
    for cat in cats:
        seeds.append(secrets.choice(cat))
    # Fill the rest
    remaining = length - len(seeds)
    pwd_chars = seeds + [secrets.choice(ALL_CHARS) for _ in range(remaining)]
    secrets.SystemRandom().shuffle(pwd_chars)
    return ''.join(pwd_chars)

def verify_password(pw: str) -> bool:
    """Check length and category requirements; print diagnostics."""
    ok = True
    length = len(pw)
    print(f"{C.BOLD}Verifying password:{C.ENDC} {pw!r}")
    # length check
    if length < MIN_LEN or length > MAX_LEN:
        print(f" {C.RED}✗{C.ENDC} Length = {length}; must be {MIN_LEN}–{MAX_LEN}")
        ok = False
    else:
        print(f" {C.GREEN}✓{C.ENDC} Length = {length}")

    # category checks
    has_lower  = any(c in LOWER    for c in pw)
    has_upper  = any(c in UPPER    for c in pw)
    has_digit  = any(c in DIGITS   for c in pw)
    has_special= any(c in SPECIALS for c in pw)

    cats = [
        ("lowercase",  has_lower),
        ("UPPERCASE",  has_upper),
        ("digits",     has_digit),
        ("specials",   has_special),
    ]
    sat = sum(1 for _, v in cats if v)
    for name, v in cats:
        sym = "✓" if v else "✗"
        col = C.GREEN if v else C.RED
        print(f" {col}{sym}{C.ENDC} contains {name}")
    if sat < 3:
        print(f"{C.RED}✗{C.ENDC} Only {sat} categories present; need ≥3.")
        ok = False
    else:
        print(f"{C.GREEN}✓{C.ENDC} {sat} categories present")

    return ok

def copy_to_clipboard(text: str):
    """Try to copy `text` to clipboard via xclip."""
    try:
        p = subprocess.Popen(['xclip', '-selection', 'clipboard'],
                             stdin=subprocess.PIPE)
        p.communicate(input=text.encode('utf-8'))
        if p.returncode == 0:
            print(f"{C.CYAN}Copied to clipboard via xclip.{C.ENDC}")
        else:
            print(f"{C.YELLOW}Warning:{C.ENDC} xclip returned code {p.returncode}")
    except FileNotFoundError:
        print(f"{C.YELLOW}Warning:{C.ENDC} xclip not found; install it or omit --copy")

def main():
    p = argparse.ArgumentParser(
        prog="password_tool.py",
        description="Generate or verify very strong passwords (25–35 chars, ≥3 categories)."
    )
    sub = p.add_subparsers(dest='command', required=True)

    # generate
    g = sub.add_parser('generate', help="Generate a new password")
    g.add_argument('--length', '-l', type=int, default=MIN_LEN,
                   help=f"Password length [{MIN_LEN}–{MAX_LEN}], default {MIN_LEN}")
    g.add_argument('--copy', '-c', action='store_true',
                   help="Copy the password to clipboard via xclip")

    # verify
    v = sub.add_parser('verify', help="Verify an existing password")
    v.add_argument('password', help="The password to check")

    args = p.parse_args()

    if args.command == 'generate':
        try:
            pw = generate_password(args.length)
        except ValueError as e:
            print(f"{C.RED}Error:{C.ENDC} {e}")
            sys.exit(1)
        print(f"{C.BOLD}Your new password:{C.ENDC} {pw}")
        if args.copy:
            copy_to_clipboard(pw)

    elif args.command == 'verify':
        ok = verify_password(args.password)
        sys.exit(0 if ok else 1)

if __name__ == '__main__':
    main()
```

How to use
----------

1. Make it executable:  
   `chmod +x password_tool.py`

2. Generate a default‐length password (25 chars):  
   `./password_tool.py generate`

3. Generate a 30 char password and copy it to clipboard:  
   `./password_tool.py generate --length 30 --copy`

4. Verify a password:  
   `./password_tool.py verify mySuper$ecretPassword123`

Exit code is `0` if verification succeeds, nonzero otherwise—perfect for scripting. Enjoy! 🚀
