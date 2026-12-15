# Course conventions

How we work in the practical labs. Read it once, come back when in doubt.

## 1. Roles

| Role     | Who                 | Owns |
|----------|---------------------|------|
| Dev team | AI developer agents | the application code in `wifiscan` |
| DevOps   | you                 | everything around the code: containers, Compose, CI pipelines, configuration, docs |

You never fix application code yourself. Ask: "Would this change what
the program does?" Yes -> open an issue for the dev team. No -> it is
your work, in your fork.

## 2. Language and characters

- Everything that is part of the project is in English: code, comments,
  configuration, commit messages, branch names, and issues and pull
  requests in `wifiscan`. That is how real teams work, and the dev team
  reads it.
- Your own words may be in Russian or in English, as you prefer:
  answers to homework questions, explanations, notes, feedback to the
  instructor. Technical terms, commands and command output stay as they
  are - do not translate them.
- Plain ASCII in everything that is code, configuration or a command:
  no emoji, no long dashes, no curly quotes, no arrow symbols. Use `->`,
  `-` and `"`. Text editors and chat apps insert curly quotes - in a
  JSON file, a YAML file or a shell command they break things. Russian
  text in your answers is of course fine.

## 3. Repos

- `devops_2026_winter` (this repo): handouts, homework, cheat sheets,
  slides. You add only your homework files here.
- `wifiscan`: the product. You work in your own fork of it. Pull
  requests to `Anaga/wifiscan` only when a lab asks for it.

## 4. Every lab

Why -> demo -> you do it yourself, step by step, until "Done when".
Every lab handout lists what you need before you come. Check it the day
before - "Docker does not start" in the first 30 minutes costs you the
lab.

## 5. Homework

- Always written, always with a deadline and a "Done when". Required,
  unless a task says "stretch".
- Hand in by pull request to this repo, unless the homework file says
  otherwise:
  1. Fork `devops_2026_winter` (once), or sync your fork.
  2. Branch `homework/labNN-<your-github-name>`.
  3. Add one file `LabNN/homework/<your-github-name>.md`. Touch nothing
     else.
  4. Open a pull request with the title `LabNN homework - <your name>`.
- Late is better than never - but say so in the pull request.

## 6. When you are stuck

- In class: after 10 minutes, say it.
- At home: after 30 minutes, post what you tried and the exact error
  message (as text, not a photo). A question counts as progress. Silence
  does not.

## 7. Secrets

Never put passwords, tokens, server addresses or keys into any repo -
all our repos are public. Values like the course broker address and
password are given in class, on the whiteboard. If you pushed a secret
by mistake, tell the instructor at once: deleting the file is not
enough, the secret has to be changed.

## 8. Windows, macOS, Linux

Commands in handouts are written for a bash shell (Linux, macOS, Git
Bash, WSL). In PowerShell some things look different - see the cheat
sheet "bash vs PowerShell". When a command fails on Windows, first check
whether it is a shell difference.

## 9. Python: always `python`

The course uses Python 3.14, and every handout writes `python` - never
`python3` or `python3.14`. Make sure `python --version` prints 3.14.x
on your machine (one-time setup):

| System | One-time setup |
|--------|----------------|
| Windows | Python install manager: `py install 3.14`, then `py install --configure` (adds the aliases to PATH), then open a new terminal |
| Ubuntu / WSL | `sudo apt install python-is-python3` |
| macOS (Homebrew) | `brew install python@3.14`, then add `$(brew --prefix python@3.14)/libexec/bin` to PATH in `~/.zshrc` and open a new terminal |

Inside a virtual environment and inside a `python:3.14` container,
`python` is always there.
