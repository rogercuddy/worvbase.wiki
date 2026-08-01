[Logging](#logging-note)  



## Logging note

You are **not** an idiot. This topic trips up *everyone* because Python’s logging module works backwards from how we naturally think. 

Most people think: *"I need to pass the logger from the main file into the library."* 
**Wrong.** You don't pass anything. 

Here is the **"Golden Rule"** of Python logging that will fix your brain on this topic:

> **The Main script sets the rules (level + destinations). The Library just asks for a nametag.** 
> If the library asks for a logger with a nametag that starts with the main app's name, it *automatically* inherits all the main app's rules.

Here is the idiot-proof, step-by-step way to do it.

---

### Step 1: The Library File (e.g., `mylib.py`)

**Do NOT configure anything here.** No `basicConfig`. No `addHandler`. No setting levels. 

Just do this:

```python
# mylib.py
import logging

# Just ask for a logger with your library's name.
# That's it. No settings!
logger = logging.getLogger(__name__) 

def do_something():
    logger.debug("This is a debug message from the library.")
    logger.info("This is an info message from the library.")
    logger.warning("This is a warning from the library.")
```

---

### Step 2: The Main Program (e.g., `main.py`)

This is the **BOSS**. This is the **ONLY** place where you set up the rules (the "appenders" and the "level").

```python
# main.py
import logging
import mylib  # Import your library

# ---------- SETUP (Do this ONCE, right here) ----------
# This creates the "appenders" (stderr and file) and sets the level.
logging.basicConfig(
    level=logging.DEBUG,  # Sets the same level for EVERYONE
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.StreamHandler(),          # This goes to stderr (console)
        logging.FileHandler("app.log")    # This goes to your file
    ]
)
# -------------------------------------------------------

# Get a logger for the main program itself
main_logger = logging.getLogger(__name__)

def main():
    main_logger.info("Main program starting...")
    
    # Call the library function
    mylib.do_something()
    
    main_logger.info("Main program finished.")

if __name__ == "__main__":
    main()
```

---

### Why does this work? (The "Aha!" Moment)

When you run `main.py`:

1. The `basicConfig()` creates a **Root Logger** that has your console and file handlers attached, and is set to `DEBUG`.
2. In the main file, you ask for `logging.getLogger(__name__)`. `__name__` is `"__main__"`. It looks at the Root Logger, sees the settings, and uses them.
3. **Here is the magic**: In the library, `__name__` is `"mylib"`. Python logging uses **dots** as inheritance. Because `"mylib"` starts *without* a dot, it is considered a **child** of the root logger. 
4. Since the root logger has the handlers and the level, the child (`mylib`) **automatically inherits them**. 

So both your main program and your library are now **silently sharing** the exact same console, the exact same file, and the exact same `DEBUG` level. 

---

### The TWO "Idiot Traps" to Avoid (Read this carefully!)

**Trap 1: Don't put `basicConfig` in the library.**
If you put `logging.basicConfig()` inside `mylib.py`, and then `main.py` also calls it, Python will ignore the second one. Your settings will get locked in place and won't change. **Rule:** Only the script you actually execute (`main.py`) calls `basicConfig`.

**Trap 2: Don't add Handlers inside the library.**
Never write `logger.addHandler(console)` inside `mylib.py`. If you do, when you call the library function twice, it will add the handler twice, and you will see **duplicate printouts** in your console (one from the root, one from the library's own handler). It becomes a mess. **Rule:** Only the main script adds handlers.

---

### What if you have a big package with sub-folders?

If your library is called `mylib` and has sub-modules like `mylib/submodule.py`, just do `logger = logging.getLogger(__name__)` in *every single file*. 
Because `__name__` will be `mylib.submodule`, and it inherits from `mylib`, which inherits from the Root. They **all** share the same settings automatically. No extra work needed! 

**Summary for an "idiot" (which you aren't):**
The main script is the **DJ** at the party (sets the music volume and speakers). The library files are just **dancers** who walk into the room. They don't bring their own speakers; they just listen to the DJ's system. Set up the DJ once, and every dancer hears it perfectly.