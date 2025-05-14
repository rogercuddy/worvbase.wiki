[Executable Config](#executable-config)  


## Write Read CL37
The simplest way to verify that a file or directory is writable by the current user in Python is to use the `os.access()` function:

```python
import os
from pathlib import Path

# Check if file is writable (using string path)
if os.access('/path/to/file.txt', os.W_OK):
    print("File is writable")
else:
    print("File is not writable")

# Check if directory is writable
if os.access('/path/to/directory', os.W_OK):
    print("Directory is writable")
else:
    print("Directory is not writable")

# Using Path objects (modern Python)
path = Path('/path/to/file.txt')
if os.access(path, os.W_OK):
    print("File is writable")
else:
    print("File is not writable")
```

This is the most direct and reliable method because it uses the operating system's permission checking mechanism rather than trying to interpret permissions yourself.

Would you like me to explain or break down the code?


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


