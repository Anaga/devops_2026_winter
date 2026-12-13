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

- Everything you write in the course is in English: code, comments,
  commit messages, issues, pull requests, homework. You may ask
  questions in Russian.
- Plain ASCII only: no emoji, no long dashes, no curly quotes, no arrow
  symbols. Use `->`, `-` and `"`. Text editors and chat apps insert curly
  quotes - in a JSON file or a YAML file they break things.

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
