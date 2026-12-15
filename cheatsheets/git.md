# Cheat sheet - Git and GitHub

## The picture

```
Anaga/wifiscan  --Fork (on GitHub)-->  <you>/wifiscan  --clone-->  your laptop
   upstream                              origin                     working copy
```

You push to **your fork** (`origin`). Pull requests go from your fork
to the original repo - only when a lab or homework asks for it.

## Once per repo

```
git clone https://github.com/<you>/wifiscan.git
cd wifiscan
git remote add upstream https://github.com/Anaga/wifiscan.git
git remote -v
```

Who are you (once per computer):

```
git config --global user.name "Your Name"
git config --global user.email "<id>+<you>@users.noreply.github.com"
```

(The noreply address is in GitHub Settings -> Emails.)

## Every piece of work

```
git switch main
git pull                                # or: sync your fork first, see below
git switch -c lab02-docker              # new branch
# ... edit files ...
git status                              # what changed? anything that must NOT go in?
git add services/fake-esp/Dockerfile    # name the files
git commit -m "Add Dockerfile for fake-esp"
git push -u origin lab02-docker         # first push of a branch
git push                                # later pushes
```

Then on GitHub: "Compare & pull request", if the task asks for a PR.

## Get the newest version of the original repo

On GitHub, in your fork: **Sync fork** -> Update branch. Then locally:
`git switch main` and `git pull`. Or on the command line:

```
git fetch upstream
git switch main
git merge upstream/main
git push
```

## Useful

| Command | What it does |
|---------|--------------|
| `git status` | what is changed, staged, untracked |
| `git diff` | the changes not yet added |
| `git log --oneline -5` | last 5 commits |
| `git restore <file>` | throw away your change in a file |
| `git restore --staged <file>` | un-add a file (keeps the change) |
| `git branch -a` | all branches, local and remote |

## Common mistakes

- **Cloned `Anaga/wifiscan` instead of your fork** -> `git push` is
  refused (403). `git remote -v` shows it. Fix: `git remote set-url
  origin https://github.com/<you>/wifiscan.git`.
- **Password does not work on push.** GitHub does not accept passwords
  for git. Windows: Git Credential Manager opens a browser login. macOS
  / Linux: `gh auth login`, or a personal access token as the password.
- **`git add .` added a secret** (`.env`) or junk (`.venv`). Check
  `git status` before every commit. Pushed a secret by mistake? Tell the
  instructor - the password must be changed, deleting is not enough.
- **Commit message in Russian or with curly quotes.** English, plain
  ASCII.
- **Committed on `main`.** `git switch -c <new-branch>` keeps the
  commit on the new branch; then push that branch.
