# CLAUDE.md — AI Assistant Guide for Random File Picker

## Project Overview

Random File Picker is a Python utility that randomly selects a specified number of files from a source directory and moves them to a destination directory. It ships in two forms:

| File | Description |
|------|-------------|
| `Random_File_Picker.py` | Command-line (CLI) version |
| `Random_File_Picker {GUI}.py` | Tkinter desktop GUI version |
| `RFP.exe` | Pre-compiled Windows executable (PyInstaller) |
| `RANDOM FILE PICKER/RFP.exe` | Duplicate compiled artifact inside build folder |

**Version:** 2.2.1.0 (uses an internal "Extended Versioning System")  
**License:** GNU General Public License v2.0  
**Python requirement:** 3.5 or higher  
**Original author:** THE_PHOENIX_777_TDW (2018)

---

## Repository Structure

```
random-file-picker/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md          # GitHub bug report template
│       └── feature_request.md     # GitHub feature request template
├── RANDOM FILE PICKER/            # PyInstaller build output folder
│   ├── RFP.exe                    # Compiled executable
│   ├── build/                     # PyInstaller intermediate build files
│   ├── dist/                      # PyInstaller distribution output
│   └── pycache/                   # Python bytecode cache
├── .gitignore                     # Standard Python .gitignore
├── CONTRIBUTION.md                # Contribution policy and request format
├── LICENSE                        # GNU GPL 2.0
├── README.md                      # User-facing documentation
├── RFP.exe                        # Compiled Windows executable (root copy)
├── Random_File_Picker {GUI}.py    # Tkinter GUI variant
└── Random_File_Picker.py          # CLI variant
```

---

## Code Architecture

### CLI Version (`Random_File_Picker.py`)

A single-script, top-level procedural script with no functions or classes.

**Flow:**
1. Prompts user for source directory, destination directory, and file count.
2. Iterates `no_of_files` times, each time calling `random.choice(os.listdir(source))` to pick a file.
3. Moves each file with `shutil.move(source_file, dest_file)`.
4. Prints a summary of moved files.

**Stdlib imports:** `os`, `random`, `shutil`

### GUI Version (`Random_File_Picker {GUI}.py`)

Tkinter-based desktop application with a single window.

**Layout (grid-based):**
- Row 1: "Enter no of files" label + `Entry` (IntVar)
- Row 2: "Enter Source Directory" label + `Entry` (StringVar)
- Row 3: "Enter Destination Directory" label + `Entry` (StringVar)
- Row 5: "Transfer Files" button → calls `RFP()`
- Row 7: Success label rendered after transfer

**Core function `RFP()`:** Reads the three input variables, runs the same `random.choice` + `shutil.move` loop as the CLI version, then displays a confirmation label.

**Stdlib imports:** `os`, `random`, `shutil`, `datetime` (imported but unused), `sys` (imported but unused), `tkinter`

---

## Running the Project

### CLI
```bash
python Random_File_Picker.py
# Follow prompts: source dir, destination dir, number of files
```

### GUI
```bash
python "Random_File_Picker {GUI}.py"
# A Tkinter window opens; fill fields and click "Transfer Files"
```

### Compiled Executable (Windows only)
```
RFP.exe
```

---

## Known Limitations & Gotchas

1. **Windows-only paths.** Both scripts use a hardcoded backslash separator (`"%s\%s" % (source, random_file)`). On macOS/Linux this will silently build a wrong path. Use `os.path.join(source, random_file)` for cross-platform behaviour.

2. **Duplicate picks.** `random.choice` can select the same file more than once in the same run if `no_of_files > 1`. No deduplication is in place. After a file is moved, it disappears from the source and a repeat pick on the next iteration will raise `FileNotFoundError`.

3. **No error handling.** Neither script validates that the source/destination paths exist before executing. If they do not exist, `shutil.move` will silently create a file named after the destination path string (a known footgun documented in the README warning).

4. **Destructive operation.** Files are **moved**, not copied. There is no undo. Ensure backups exist before running.

5. **Unused imports in GUI.** `datetime` and `sys` are imported but never referenced — safe to remove.

6. **Build artifacts committed.** The `RANDOM FILE PICKER/` directory contains PyInstaller `build/`, `dist/`, and `pycache/` subdirectories. These are ordinarily excluded by `.gitignore` but were committed before the ignore rules were in place.

---

## Development Conventions

- **No test suite.** There are no automated tests; manually verify file moves before committing.
- **No linting or formatting tools** are configured (no `pyproject.toml`, `setup.py`, or `requirements.txt`).
- **No external dependencies.** Only Python stdlib is used; no `pip install` is required.
- **Contribution is restricted.** Per `CONTRIBUTION.md`, new contributors must submit a request with their profile and reason. Do not open unsolicited PRs.
- **Issue reporting:** Use the provided GitHub issue templates (`.github/ISSUE_TEMPLATE/`) for bug reports and feature requests.

---

## Suggested Improvements (for future work)

- Replace `"%s\%s" % (source, f)` with `os.path.join(source, f)` in both scripts.
- Add input validation: check that source and destination directories exist before starting the loop.
- Use `random.sample` instead of repeated `random.choice` calls to avoid duplicate picks.
- Add a `--copy` flag (or GUI checkbox) so users can copy instead of move.
- Extract the core logic into a reusable function to enable unit testing.
- Add a `requirements.txt` or `pyproject.toml` even if empty, to signal no external deps.
- Remove committed build artifacts (`RANDOM FILE PICKER/build/`, `dist/`, `pycache/`).

---

## Git Branch Strategy

| Branch | Purpose |
|--------|---------|
| `master` | Stable release branch |
| `RANDOM-FILE-PICKER` | Alternate development branch |
| `claude/*` | AI-assisted development branches |

All AI-assisted changes should be developed on a `claude/<slug>` branch and submitted via pull request for review.
