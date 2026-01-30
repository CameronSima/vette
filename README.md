# Vette Language Specification

**Version:** 0.1.0-draft  
**Authors:** Cam, Claude  
**Status:** Working Draft  
**Target:** Python 3.12+ superset

---

## 1. Overview

Vette is a Python superset designed for the AI-assisted scripting era. It adds syntax and runtime features that make scripts **safe to run without line-by-line auditing** while maintaining Python's expressiveness.

### Core Principles

1. **Danger should be visible** — Side effects and fallible operations have explicit syntax markers
2. **Trust but verify** — Scripts declare their capabilities; runtime enforces them
3. **Progressive disclosure** — Quick scripts stay quick; safety features are opt-in but encouraged
4. **AI-native** — Designed for humans reviewing AI-generated code

### The Problem We're Solving

Current workflow:
```
Human: "Write a script to organize my photos by date"
AI: [generates 80 lines of Python]
Human: [either trusts blindly OR audits line-by-line]
```

Vette workflow:
```
Human: "Write a Vette script to organize my photos by date"
AI: [generates 80 lines of Vette]
Human: `vette run organize.vt --dry-run`
       → "Would move 47 files from ~/Downloads to ~/Photos/{year}/{month}"
Human: `vette run organize.vt`
       → Done.
```

---

## 2. File Extension and Shebang

```
.vt        — Vette source files
.vette     — Alternative extension (supported but .vt preferred)
```

Shebang:
```python
#!/usr/bin/env vette
```

Vette files are valid Python with additional syntax. Pure Python files can be run through Vette's safety layer using `vette run script.py`.

---

## 3. Syntax Extensions

### 3.1 Effect Markers

#### The `!` Operator (Side Effects)

Any operation that modifies external state MUST be prefixed with `!`:

```python
# File operations
!mkdir("~/Photos/2024")
!move(src, dest)
!delete(path)
!write(path, content)

# Network operations  
response = !fetch("https://api.example.com/data")
!send_email(to="cam@example.com", body=msg)

# Shell execution
!run("ffmpeg -i input.mp4 output.gif")

# Database writes
!db.execute("INSERT INTO users VALUES (?)", [name])
```

**Read operations do NOT require `!`:**
```python
# These are fine without !
files = glob("*.jpg")
content = read("config.json")
data = db.query("SELECT * FROM users")
env_var = env("HOME")
```

**Rationale:** You can scan a Vette script for `!` and immediately see every line that changes state. No knowledge of library internals required.

#### The `?` Operator (Fallible Operations)

Operations that can fail MUST be suffixed with `?`:

```python
# File operations that might fail
content = read("config.json")?        # File might not exist
data = parse_json(content)?           # Might be invalid JSON
date = extract_exif_date(photo)?      # Might lack EXIF data

# Network operations
response = !fetch(url)?               # Network might fail
user = !api.get_user(id)?             # User might not exist

# Combining ! and ?
!send_email(to=addr, body=msg)?       # Side effect that can fail
```

**What happens on failure:**
- By default, `?` returns `None` on failure (like Rust's `ok()`)
- Use `??` for a default value: `date = extract_date(f)?? date.today()`
- Use `?!` to raise on failure: `data = parse_json(content)?!`

**Rationale:** Explicit fallibility prevents silent failures in AI-generated code. The operator makes error handling visible without verbose try/except blocks.

### 3.2 Capability Declarations

Scripts declare what resources they need access to:

```python
#!/usr/bin/env vette
@capabilities(
    filesystem = {
        read: ["~/Downloads", "~/Documents"],
        write: ["~/Photos/**"],
    },
    network = False,
    shell = False,
    env = ["HOME", "USER"],
)

def organize_photos():
    for f in glob("~/Downloads/*.jpg"):
        date = extract_exif_date(f)?? date.today()
        dest = f"~/Photos/{date.year}/{date.month}"
        !mkdir(dest, parents=True)
        !move(f, dest / f.name)
```

**Capability options:**

| Capability | Values | Default |
|------------|--------|---------|
| `filesystem.read` | List of paths/globs | `[]` (none) |
| `filesystem.write` | List of paths/globs | `[]` (none) |
| `network` | `True`, `False`, or list of domains | `False` |
| `shell` | `True` or `False` | `False` |
| `env` | `True`, `False`, or list of var names | Common safe vars |
| `subprocess` | `True`, `False`, or list of commands | `False` |

**Path expansion:**
- `~` expands to home directory
- `**` means recursive
- Paths are normalized and resolved before checking

**Runtime enforcement:**
- If a script tries to exceed declared capabilities, Vette raises `CapabilityError`
- `--permissive` flag allows exceeding capabilities with warnings
- `--strict` flag treats capability warnings as errors

### 3.3 Intent Blocks

Scripts can declare their purpose for verification:

```python
@intent("""
Move all JPG files from Downloads to Photos, organized by year/month
based on EXIF date. Fall back to file modification date if no EXIF.
""")

@invariants(
    files_preserved = True,      # No files deleted, only moved
    no_overwrites = True,        # Never overwrite existing files
    destinations_under = "~/Photos",
)

def organize_photos():
    ...
```

**Intent uses:**
- Displayed in `--dry-run` output for human verification
- AI assistants can verify code matches stated intent
- Future: automated testing against invariants

---

## 4. Runtime Modes

### 4.1 Execution Modes

```bash
vette run script.vt                  # Normal execution
vette run script.vt --dry-run        # Log effects without executing
vette run script.vt --sandbox        # Execute in isolated filesystem
vette run script.vt --interactive    # Confirm each effect
vette run script.vt --permissive     # Allow capability overruns with warnings
```

### 4.2 Dry Run Mode (`--dry-run`)

All `!` operations are intercepted and logged instead of executed:

```
$ vette run organize.vt --dry-run

Script: organize.vt
Intent: Move all JPG files from Downloads to Photos, organized by year/month

Capabilities requested:
  ✓ Read: ~/Downloads
  ✓ Write: ~/Photos/**
  ✗ Network: none
  ✗ Shell: none

Effects (dry run):
  !mkdir ~/Photos/2024/01/
  !mkdir ~/Photos/2024/02/
  !move ~/Downloads/IMG_001.jpg → ~/Photos/2024/01/IMG_001.jpg
  !move ~/Downloads/IMG_002.jpg → ~/Photos/2024/01/IMG_002.jpg
  ... (45 more moves)

Summary:
  Directories created: 2
  Files moved: 47 (156 MB total)
  Files deleted: 0
```

### 4.3 Sandbox Mode (`--sandbox`)

Effects execute in an isolated environment:

```
$ vette run organize.vt --sandbox

[Executing in sandbox...]

Sandbox results:
  Created: ~/Photos/2024/01/ (23 files)
  Created: ~/Photos/2024/02/ (24 files)
  Removed from source: ~/Downloads/*.jpg (47 files)

Apply changes to real filesystem? [y/n/diff]
```

**Implementation options:**
- Docker container with mounted volumes
- overlayfs copy-on-write layer
- Temporary directory with symlinks

### 4.4 Interactive Mode (`--interactive`)

Each `!` operation prompts for confirmation:

```
$ vette run organize.vt --interactive

!mkdir ~/Photos/2024/01/
  Create directory? [y/n/all/skip-mkdir/quit] y

!move ~/Downloads/IMG_001.jpg → ~/Photos/2024/01/IMG_001.jpg  
  Move file? [y/n/all/skip-move/quit] all

Moving 47 files...
Done.
```

---

## 5. Standard Library Wrappers

Vette provides wrapped versions of dangerous stdlib functions:

### 5.1 Filesystem (`vette.fs`)

```python
from vette.fs import read, write, move, copy, delete, mkdir, glob, exists

# Reading (no ! required)
content = read("file.txt")
files = glob("**/*.py")
if exists(path): ...

# Writing (! required)
!write("output.txt", content)
!move(src, dest)
!copy(src, dest)
!delete(path)
!mkdir(path, parents=True)
```

### 5.2 Network (`vette.net`)

```python
from vette.net import fetch, download

# All network operations require !
response = !fetch("https://api.example.com/data")?
!download(url, dest_path)?
```

### 5.3 Shell (`vette.shell`)

```python
from vette.shell import run, capture

# Shell execution always requires !
!run("echo hello")
output = !capture("ls -la")?
```

### 5.4 Using Raw Python Libraries

You can still import and use standard Python libraries, but Vette tracks their side effects:

```python
import shutil
import os

# These will trigger capability checks at runtime
shutil.move(src, dest)  # Warning: unmarked side effect
os.remove(path)         # Warning: unmarked side effect
```

**Strict mode** (`--strict`) treats unmarked side effects as errors.

---

## 6. Error Handling

### 6.1 The `?` Result Type

The `?` operator returns a `Result[T]` that's either `Ok(value)` or `Err(error)`:

```python
result = parse_json(content)?

# Check success
if result.ok:
    data = result.value
else:
    print(f"Failed: {result.error}")

# Or use with default
data = parse_json(content)?? {}

# Or raise on error  
data = parse_json(content)?!
```

### 6.2 Chaining Fallible Operations

```python
# Early return on any failure
def process_config():
    content = read("config.json")?
    data = parse_json(content)?
    validated = validate_schema(data)?
    return validated

# All-or-nothing
def fetch_all_users():
    users = []
    for id in user_ids:
        user = !api.get_user(id)?
        if user.err:
            return Err(f"Failed to fetch user {id}")
        users.append(user.value)
    return Ok(users)
```

---

## 7. CLI Interface

### 7.1 Commands

```bash
vette run <script>           # Execute script
vette check <script>         # Static analysis without execution
vette fmt <script>           # Format script
vette transpile <script>     # Output pure Python equivalent
```

### 7.2 Run Options

```bash
--dry-run, -n          # Show effects without executing
--sandbox, -s          # Execute in isolated environment  
--interactive, -i      # Confirm each effect
--permissive, -p       # Allow capability overruns
--strict               # Treat warnings as errors
--quiet, -q            # Minimal output
--verbose, -v          # Detailed output
--capabilities, -c     # Show required capabilities and exit
```

### 7.3 Check Output

```bash
$ vette check organize.vt

organize.vt
  ✓ Syntax valid
  ✓ All effects marked
  ✓ All fallible ops marked
  ⚠ Line 15: glob() result not checked for empty
  
Capabilities required:
  filesystem.read: ~/Downloads
  filesystem.write: ~/Photos/**
  network: none
  shell: none
```

---

## 8. Transpilation

Vette can output pure Python for environments without the Vette runtime:

```bash
$ vette transpile organize.vt > organize.py
```

**Transpilation rules:**
- `!` markers become comments: `# !effect`
- `?` operators become try/except blocks
- Capability declarations become docstrings
- Intent blocks become comments

This allows sharing scripts with non-Vette users while preserving documentation.

---

## 9. IDE Integration

### 9.1 Syntax Highlighting

- `!` operators highlighted in warning color (orange/yellow)
- `?` operators highlighted distinctly (blue)
- Capability blocks highlighted as decorators
- Intent blocks highlighted as docstrings

### 9.2 Inline Warnings

- Unmarked side effects get squiggly underlines
- Unhandled fallible operations get warnings
- Capability mismatches shown inline

### 9.3 LSP Features

- Hover on `!` shows "Side effect: filesystem write"
- Hover on `?` shows possible error types
- "Show all effects" command lists every `!` in file
- "Generate capabilities" infers required capabilities

---

## 10. Future Considerations

### 10.1 AI Integration

- `@ai_generated(model="claude-3", verified_by="cam", date="2024-01")` metadata
- `@clarify("What should happen if file exists?")` markers for ambiguous cases
- Automated intent verification through AI review

### 10.2 Testing

- `vette test` command runs scripts in sandbox and verifies invariants
- Property-based testing for file operations
- Snapshot testing for dry-run output

### 10.3 Package Management

- `vette.lock` for reproducible capability requirements
- Capability auditing for dependencies
- Trusted package registry with pre-verified capabilities

---

## 11. Implementation Roadmap

### Phase 1: MVP (2-4 weeks)
- [ ] Basic parser for `!` and `?` syntax
- [ ] Runtime wrapper for filesystem operations
- [ ] `--dry-run` mode
- [ ] CLI with `run` and `check` commands

### Phase 2: Safety (2-4 weeks)  
- [ ] Capability declarations and enforcement
- [ ] `--sandbox` mode (Docker-based)
- [ ] `--interactive` mode
- [ ] Network operation wrappers

### Phase 3: Polish (2-4 weeks)
- [ ] Intent blocks and invariants
- [ ] Transpilation to pure Python
- [ ] VS Code extension
- [ ] Documentation site

### Phase 4: Community (ongoing)
- [ ] Package manager integration
- [ ] AI assistant integrations
- [ ] Standard library expansion

---

## Appendix A: Example Scripts

### A.1 Photo Organizer

```python
#!/usr/bin/env vette
@capabilities(
    filesystem = {
        read: ["~/Downloads"],
        write: ["~/Photos/**"],
    },
)

@intent("Move JPGs from Downloads to Photos organized by EXIF date")

@invariants(
    files_preserved = True,
    no_overwrites = True,
)

from vette.fs import glob, mkdir, move
from vette.media import exif_date
from datetime import date

def main():
    for f in glob("~/Downloads/*.jpg"):
        d = exif_date(f)?? date.fromtimestamp(f.stat().st_mtime)
        dest = f"~/Photos/{d.year}/{d.month:02d}"
        !mkdir(dest, parents=True)
        !move(f, dest / f.name)
        print(f"Moved {f.name} → {dest}")

if __name__ == "__main__":
    main()
```

### A.2 API Data Fetcher

```python
#!/usr/bin/env vette
@capabilities(
    network = ["api.example.com"],
    filesystem = {write: ["./data"]},
)

@intent("Fetch user data from API and save as JSON")

from vette.fs import write, mkdir
from vette.net import fetch
import json

def main(user_ids: list[int]):
    !mkdir("./data")
    
    for uid in user_ids:
        response = !fetch(f"https://api.example.com/users/{uid}")?
        if response.err:
            print(f"Failed to fetch user {uid}: {response.error}")
            continue
            
        user = response.value.json()?
        if user.ok:
            !write(f"./data/user_{uid}.json", json.dumps(user.value))
            print(f"Saved user {uid}")

if __name__ == "__main__":
    import sys
    main([int(x) for x in sys.argv[1:]])
```

### A.3 Cleanup Script

```python
#!/usr/bin/env vette
@capabilities(
    filesystem = {
        read: ["~/Downloads"],
        write: ["~/Downloads"],  # delete requires write
    },
)

@intent("Delete temp files older than 7 days from Downloads")

@invariants(
    only_deletes_matching = "*.tmp",
    confirms_before_delete = True,
)

from vette.fs import glob, delete
from datetime import datetime, timedelta

def main():
    cutoff = datetime.now() - timedelta(days=7)
    
    for f in glob("~/Downloads/*.tmp"):
        if datetime.fromtimestamp(f.stat().st_mtime) < cutoff:
            !delete(f)
            print(f"Deleted {f.name}")

if __name__ == "__main__":
    main()
```

---

## Appendix B: Grammar (EBNF sketch)

```ebnf
effect_expr     = "!" expression
fallible_expr   = expression "?"
default_expr    = expression "??" expression  
raise_expr      = expression "?!"

capability_decl = "@capabilities" "(" capability_dict ")"
intent_decl     = "@intent" "(" string ")"
invariant_decl  = "@invariants" "(" invariant_dict ")"
```

Full grammar TBD based on Python 3.12 grammar extension.

---

*End of specification*
