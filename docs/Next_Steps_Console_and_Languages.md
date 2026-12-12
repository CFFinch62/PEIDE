# Next steps: a real console, then other languages

Handoff notes for the next agent working with Chuck on this repo. Written
2026-10-05 at the end of a session that reorganized the helpers and
templates and published release v7.3. Line numbers refer to commit
`ebe72c7` and will drift.

## Context you need first

- **Two repos.** This one (`PE Editor 7.3`, published as
  [CFFinch62/PEIDE](https://github.com/CFFinch62/PEIDE)) is the generic app
  for beginners: no solutions, a single sample helper module, ten templates.
  Chuck's personal copy (`PE Editor RF 7.3 - Chuck`) has his solutions and
  is never pushed. Both share the same app code, so changes here may later
  be copied there.
- **Audience.** Absolute beginners, most of whom will stay in Basic mode
  (problems 1-100). Keep features simple to discover and hard to misuse.
- **Machines.** Chuck develops on Linux only. Windows and macOS are for
  testing and building releases. The repos live in Dropbox, which
  occasionally leaves "conflicted copy" files, including inside `.git`.
- **Working agreements.** Commit and push only when Chuck asks. Build with
  `/usr/bin/python3 build.py` (PyInstaller is installed for the system
  Python, not the venv). Don't put Project Euler answers or
  beyond-problem-100 solutions in this repo; templates use non-Euler
  examples on purpose.
- **Testing the GUI.** `QT_QPA_PLATFORM=offscreen` crashes (QtWebEngine),
  so run the app on the real display (`DISPLAY=:0`) and capture just its
  window with `wmctrl -l` plus `import -window <id>`. Tell Chuck first: the
  window appears on his screen.

## How "Run Code" works today

Entry point: `MainWindow.run_code()` (`pe_editor.py:487`) calls
`RunManager.run_solution()` (`run_manager.py:51`), which:

1. Refuses code without `def solve(` (`run_manager.py:71`).
2. Writes a temporary `.py` file: a **preamble** (adds the project folder to
   `sys.path`, creates `problem_manager`, defines `debug()`), then the
   user's code, then a **footer** that calls `solve()`, times it, and prints
   marker lines: `EXECUTION_STARTED`, `Result: ...`,
   `Execution time: ... seconds`, `DEBUG_OUTPUT_START` ... `DEBUG_OUTPUT_END`,
   `EXECUTION_COMPLETED`, or `Error:` / `Line:` / `Traceback:` on failure
   (`run_manager.py:100-200`). Error line numbers are shifted back by the
   preamble length.
3. Runs it with `os.system("python3 -u file > out 2> err")`
   (`run_manager.py:219-221`). **This blocks the whole UI** until the
   program ends.
4. Reads the output files afterwards and parses the markers with regexes
   (`run_manager.py:240-320`). Results go to the status area and the
   Debug Output tab; `verify_solution()` (`run_manager.py:529`) checks the
   answer.

Consequences for beginners: no output until the program finishes, the app
looks frozen meanwhile, `input()` can't work, and there is no way to stop a
runaway loop.

### Check these first (possible Windows bugs)

- The output path is hard-coded to `/tmp` (`run_manager.py:84`, `:256`).
  Use `tempfile.gettempdir()`.
- The interpreter is the literal command `python3`
  (`run_manager.py:219`), which usually doesn't exist on Windows (`python`
  or `py` instead). Confirm whether solutions run at all in the Windows
  release before building on top of this.
- `pe_editor.py:41` sets `QT_QPA_PLATFORM_PLUGIN_PATH` to an Anaconda path
  that only exists on one machine; probably safe to remove, but test.

## Step 1: a real console (do this first)

Smaller, useful even for Python-only users, and the other languages will run
through it.

**Approach: `QProcess`.** Run the program as a `QProcess` instead of
`os.system`:

- Connect `readyReadStandardOutput` / `readyReadStandardError` to append text
  to a new **Console** panel as it arrives (stdout normal, stderr in red).
- A one-line input box under the console writes to the process's stdin
  (`process.write(text + "\n")`), so `input()` works.
- A **Stop** button calls `process.kill()`; show "stopped by user".
- On `finished(exit_code, exit_status)`, run the existing marker parsing on
  the collected output, so result display, timing, saved execution time,
  the Debug Output tab and `verify_solution()` keep working unchanged.
- Keep `-u` (unbuffered) for Python so prints appear immediately.
- Hide the marker lines (`EXECUTION_STARTED`, `DEBUG_OUTPUT_*`, ...) from the
  console, or print them to a separate channel, so beginners only see their
  own output.
- Disable Run while a program is running; re-enable on finish.

**Where:** most of the work is in `run_manager.py` (replace the
`os.system` block and file reading) plus a new `ui/console_panel.py` added
as a tab next to Debug Output (tabs are added in `pe_editor.py` lines
177-249; Debug Output is at line 249). `run_solution()` currently returns a result dict
synchronously; it will need to become signal-based (start, then emit
`finished(result)`), so `run_code()` must handle the result in a slot.

**Watch for:** `test_helper_function()` (`run_manager.py:356`) and the
Templates panel's Test Template (`ui/templates_panel.py:473`, runs with
`exec` in-process) are separate paths; leave them alone at first.

## Step 2: other languages

Start with interpreted languages Chuck mentioned (for example JavaScript
via Node, Ruby, Lua, Julia). Compiled languages can come later by adding a
compile step.

### Suggested design: a language profile per language

One small definition per language, e.g. in `languages.py` or
`settings/languages.json`:

| Field | Python | JavaScript (example) |
|---|---|---|
| name | Python | JavaScript |
| extension | `.py` | `.js` |
| run command | `python3 -u {file}` | `node {file}` |
| comment prefix | `#` | `//` |
| starter template | current template | `function solve() {...}` |
| highlighting rules | current | keywords, strings, comments |
| formatter / linter | Black / Pylint | optional (Prettier / none) |

### Simpler contract for non-Python languages

The Python preamble (`problem_manager`, `debug()`) can't be injected into
other languages. Suggest instead:

- The program **prints its answer as the last line** of output.
- The app times the whole process run.
- Data files are passed in, e.g. an environment variable `PE_DATA_DIR`
  (or the file path as an argument), instead of `problem_manager`.
- Keep Python on its current richer path, so existing features don't
  regress.

### Places that assume Python today

- `problem_manager.py:215`, `:243`: solution files are `solution_N.py`.
  Needs `solution_N.<ext>`, plus a rule for which language a problem uses
  (per problem, or one global setting; ask Chuck).
- The `# Execution time:` comment written into solution files and read back
  by `get_execution_time()` (regex at `problem_manager.py:260`): needs the
  language's comment prefix.
- `ui/syntax_highlighter.py`: Python rules only.
- `ui/code_formatter.py`: Black and Pylint.
- `helpers/` and `templates/` are Python; the helper tools
  (`tools/test_helpers.py`, `tools/build_helper_index.py`) read Python
  docstrings. Probably keep helpers Python-only at first and say so in the
  UI.
- `run_problems.py` and the answer-check flow assume the Python markers.

### Questions to settle with Chuck before step 2

1. One language for the whole app (a setting) or chosen per problem?
2. Which languages first? Is "installed on the user's machine" acceptable
   (the app would check and explain if `node` etc. are missing)?
3. Should helpers and templates exist for other languages, or stay Python?

## Suggested order

1. Check the two Windows issues above.
2. Console with `QProcess`, Python only; release it on its own.
3. Language profiles, with Python moved onto the profile system first (no
   behaviour change).
4. Add one interpreted language end to end (run, save, highlight, timing).
5. Add more languages by profile only.
