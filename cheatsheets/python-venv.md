# Cheat sheet - Python virtual environments and pip

A **venv** is a folder with its own Python and its own packages, for one
project. Packages of one project do not break another one. In a
container you do not need a venv - the container is already isolated.

The course uses Python 3.14 and always writes `python` (setup:
`course-conventions.md`, section 9).

## The four commands

From the service folder, e.g. `wifiscan/services/fake-esp`:

| Step | bash | PowerShell |
|------|------|------------|
| 1. Create (once) | `python -m venv .venv` | `python -m venv .venv` |
| 2. Activate (every new terminal) | `source .venv/bin/activate` | `.venv\Scripts\Activate.ps1` |
| 3. Install the packages | `pip install -r requirements.txt` | same |
| 4. Leave | `deactivate` | same |

After step 2 the prompt starts with `(.venv)`. Check:

```
python --version            # 3.14.x
python -c "import sys; print(sys.prefix)"   # ends with .venv
pip list                    # paho-mqtt is there
```

For tests and linting, also: `pip install -r requirements-dev.txt`,
then `python -m pytest` and `ruff check .`.

## Files you will see

| File | What it is |
|------|------------|
| `requirements.txt` | packages the program needs to run, pinned with `==` |
| `requirements-dev.txt` | extra packages for tests and linting |
| `pyproject.toml` | project settings: Python version, ruff, pytest |
| `.venv/` | the venv itself. Never commit it (it is in `.gitignore`), never copy it into an image (`.dockerignore`) |

## Common mistakes

- **`(.venv)` is not in the prompt.** You opened a new terminal and did
  not activate. `pip install` then goes into the system Python.
- **`No module named fake_esp`.** You are not in `src`. fake-esp starts
  with `cd src` then `python -m fake_esp`.
- **`No module named paho`.** Packages are not installed in THIS venv,
  or the venv is not active.
- **PowerShell: "running scripts is disabled".** Once:
  `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. Or use cmd:
  `.venv\Scripts\activate.bat`.
- **Wrong Python in the venv.** A venv keeps the Python it was created
  with. Wrong version -> delete `.venv` and create it again with the
  right `python`.
- **A venv moved or copied to another machine** does not work. It is
  local; recreate it from `requirements.txt`. (That is one reason we
  use images.)
