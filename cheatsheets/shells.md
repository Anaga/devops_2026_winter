# Cheat sheet - bash vs PowerShell vs cmd

Handouts are written for **bash** (macOS, Linux, Git Bash, WSL). On
Windows you may be in PowerShell or cmd. When a command fails on
Windows, first check: is it a shell difference?

How to know where you are: the prompt. `PS C:\...>` = PowerShell,
`C:\...>` = cmd, `user@host:~$` or `$` = bash.

## The differences you will meet

| What | bash | PowerShell | cmd |
|------|------|------------|-----|
| Set a variable for this terminal | `export MQTT_HOST=1.2.3.4` | `$env:MQTT_HOST="1.2.3.4"` | `set "MQTT_HOST=1.2.3.4"` |
| Set it for one command only | `INTERVAL_S=2 python -m fake_esp` | (no short form - set, run, remove) | (no short form) |
| Read a variable | `echo $MQTT_HOST` | `echo $env:MQTT_HOST` | `echo %MQTT_HOST%` |
| Remove a variable | `unset MQTT_HOST` | `Remove-Item Env:MQTT_HOST` | `set "MQTT_HOST="` |
| Exit code of the last command | `echo $?` | `$LASTEXITCODE` | `echo %ERRORLEVEL%` |
| Continue a long line | `\` at the end | `` ` `` (backtick) at the end | `^` at the end |
| Activate a venv | `source .venv/bin/activate` | `.venv\Scripts\Activate.ps1` | `.venv\Scripts\activate.bat` |
| Measure time | `time docker stop board1` | `Measure-Command { docker stop board1 }` | - |
| HTTP request | `curl http://localhost:8000/health` | `curl.exe http://localhost:8000/health` | `curl http://localhost:8000/health` |
| Path separator | `/` | `\` (and `/` mostly works) | `\` |

## Common mistakes (all of them happened in this course)

- **A variable "does not work".** You set it in one terminal and run the
  program in another. Variables live only in the terminal where you set
  them.
- **A variable "is still there".** `export` / `$env:` keeps it until you
  close the terminal. The next run still uses the old `BOARD_ID`.
- **`curl` in PowerShell is not curl.** It is an alias for
  `Invoke-WebRequest`. Type `curl.exe`.
- **"Running scripts is disabled on this system"** when activating a
  venv in PowerShell. Once: `Set-ExecutionPolicy -Scope CurrentUser
  RemoteSigned`. Or use cmd and `activate.bat`.
- **A program is "not found" right after installing it** (Python,
  Docker, Git). The PATH changed, your terminal did not. Close it, open
  a new one. Docker also needs Docker Desktop to be **running**.
- **Quotes from chat or Word.** Curly quotes break commands, JSON and
  YAML. Type quotes yourself: `"` and `'`.
- **Git Bash changes paths.** `docker run ... ls /app` becomes
  `C:/Program Files/Git/app`. Use `MSYS_NO_PATHCONV=1 docker run ...`,
  write `//app`, or use PowerShell for that command.
- **Long commands with `\`** copied into PowerShell fail. Put the
  command on one line, or replace `\` with a backtick.
