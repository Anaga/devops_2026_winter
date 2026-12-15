# Lab 02 - Docker I: the board as a program

Course: DevOps Engineer from Zero to Practice
Date: Wednesday 2026-12-16, 18:00-21:00
Format: short demo, then individual work in your own fork
You need: your laptop with Docker working, a GitHub account, Git,
Python 3.14 (any 3.14.x; 3.15 is fine tonight too), MQTT Explorer.

---

## 1. The story

In Lab 01 you were the board: you typed every message by hand. Tonight
a program is the board. The dev team wrote it: `fake-esp` in the
`wifiscan` repository. Your job as DevOps is to make it run the same on
every machine - yours, your colleague's, a server, a CI runner - without
"but on my laptop it worked".

You will do it twice:

1. The old way: install Python, create a venv, install packages, set
   variables, start it. Note everything it took.
2. The DevOps way: write all of that down once, in a `Dockerfile`, and
   build an **image**. From then on, one command starts a board on any
   machine with Docker.

Then you will find out what makes an image good, and what makes it
dangerous.

### Where you meet this at work

This is not about IoT. Every company that ships software does the same:

- A bank or a fintech team builds one image per release. The image that
  passed the tests is exactly the image that goes to production - not
  "the same code, built again".
- "What exactly was running on 16 December?" - the image tag and digest
  answer it. That is what auditors and incident reviews ask.
- Rollback = start the previous image. No reinstalling, no guessing.
- The Dockerfile is reviewed like code, because it decides what runs in
  production.

---

## 2. Learning goals

After this lab you can:

- fork and clone a repository and run a Python service from it natively
- write a Dockerfile for a Python service and explain every line
- build, tag and run an image, and pass settings to it with `-e` and
  `--env-file`
- explain why `localhost` inside a container is not your laptop
- explain why `docker stop` sometimes takes 10 seconds, and fix it
- order a Dockerfile so that rebuilds are fast (layer cache)
- keep secrets and junk out of an image with `.dockerignore`
- run several boards from one image

---

## 3. Before you come (check the day before)

- [ ] `docker run --rm hello-world` prints "Hello from Docker!"
      (Docker Desktop must be **running** - "docker: command not found"
      or "cannot connect to the Docker daemon" usually means it is not
      started, or the terminal was opened before Docker was installed:
      open a new terminal.)
- [ ] `docker pull python:3.14-slim` is done (saves the class network)
- [ ] `git --version` works, you can log in to github.com
- [ ] `python --version` prints 3.14.x (3.15.x is also OK tonight)
- [ ] MQTT Explorer connects to the course broker

Cheat sheets for tonight (in this repo, `cheatsheets/`): `shells.md`,
`git.md`, `python-venv.md`, `docker-cli.md`.

Commands below are for bash (macOS, Linux, Git Bash, WSL). Where
PowerShell is different, it is shown under it.

---

## Part A - Fork, clone, run it the old way (~25 min)

### A1 - Your own copy of the product

1. Open https://github.com/Anaga/wifiscan and press **Fork**. Owner: you.
   Keep "Copy the main branch only". Create fork.
2. Clone **your fork** (not `Anaga/wifiscan`):

```
git clone https://github.com/<your-github-name>/wifiscan.git
cd wifiscan
git remote -v
```

You should see:

```
origin  https://github.com/<your-github-name>/wifiscan.git (fetch)
origin  https://github.com/<your-github-name>/wifiscan.git (push)
```

3. Open the folder in VS Code. Read `docs/architecture.md` (5 min) and
   `services/fake-esp/README.md`.

Questions for your notes:

- Which Python version does fake-esp need? Where is that written?
- How many settings does it have, and where do they come from?
- What does it do when it gets SIGTERM?

**Done when:** your fork exists on GitHub and you have a local clone of it.

### A2 - Run fake-esp natively

```
cd services/fake-esp
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

PowerShell:

```
cd services/fake-esp
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

(If PowerShell says "running scripts is disabled": run
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or use cmd
and `.venv\Scripts\activate.bat`. See `cheatsheets/python-venv.md`.)

Now point it at the course broker (values from the whiteboard) and
start it. `src` is where the code lives:

```
export MQTT_HOST=<BROKER_IP>
export MQTT_USER=student
export MQTT_PASSWORD='<password>'
cd src
python -m fake_esp
```

PowerShell:

```
$env:MQTT_HOST="<BROKER_IP>"
$env:MQTT_USER="student"
$env:MQTT_PASSWORD="<password>"
cd src
python -m fake_esp
```

Do NOT set `BOARD_ID`. The program makes an id from your computer name.

You should see (your id and numbers differ):

```
INFO fake-esp 0.1.0 starting, board id esp-5bce (from hostname 'NAZAR-PC'), seed 2317301207
INFO broker <BROKER_IP>:1883, topics wifiscan/esp-5bce/#, interval 10 s, ...
INFO connected to <BROKER_IP>:1883 as student
INFO esp-5bce | status online (retained) on wifiscan/esp-5bce/status
INFO esp-5bce | scan #0 | 8 networks | published
```

Find your board in MQTT Explorer. Then stop it with `Ctrl+C` and watch
the status topic.

**Done when:** your board's scans appear in MQTT Explorer, and after
`Ctrl+C` its status is `offline`.

### A3 - The contract is guarded

In Lab 01 two of you picked board ids with letters that are not hex.
Try one:

```
BOARD_ID=esp-0lga python -m fake_esp
echo $?
```

PowerShell:

```
$env:BOARD_ID="esp-0lga"; python -m fake_esp; $LASTEXITCODE
Remove-Item Env:BOARD_ID
```

You should see:

```
ERROR configuration error: BOARD_ID='esp-0lga' is invalid: expected 'esp-' and 4 lowercase hex characters, e.g. esp-3fa2
2
```

A program refuses what a person would have sent. Exit code 2 = "bad
configuration". Remember exit codes - you will see 0, 2 and 137 tonight.

### A4 - What did it take?

Write down, in your notes, everything you needed to get here: programs,
versions, commands, variables, differences between your shell and the
handout. Compare with your neighbour (or in the chat). This list is
what the Dockerfile will replace.

---

## Part B - Your first Dockerfile (~40 min)

### B0 - How a Dockerfile works (demo)

A Dockerfile is a recipe. Every instruction is one step, and most steps
make a **layer** of the image. Docker remembers layers: if a step and
everything before it did not change, the layer comes from the **cache**.

| Instruction | What it does | Example |
|-------------|--------------|---------|
| `FROM`      | the base image to start from. Always with a tag. | `FROM python:3.14-slim` |
| `WORKDIR`   | the folder inside the image where the next steps run (created if missing) | `WORKDIR /app` |
| `COPY`      | copy files from the **build context** (your folder) into the image | `COPY hello.py .` |
| `RUN`       | run a command while **building** (e.g. install packages) | `RUN pip install -r requirements.txt` |
| `ENV`       | set an environment variable inside the image | `ENV LOG_LEVEL=INFO` |
| `CMD`       | the command a **container** runs when it starts | `CMD ["python", "hello.py"]` |

An example for a different, one-file program:

```
FROM python:3.14-slim
WORKDIR /app
COPY hello.py .
CMD ["python", "hello.py"]
```

`docker build -t hello:0.1 .` builds it. The `.` at the end is the
build context: the folder whose files `COPY` can see.

### B1 - Write the Dockerfile for fake-esp

Create the file `services/fake-esp/Dockerfile` (exactly this name, no
extension) in your clone.

Translate what you did in Part A into instructions. Hints:

- Which base image gives you Python 3.14 without installing it?
- In the container you do not need a venv - the container is already
  isolated.
- `fake-esp` starts with `python -m fake_esp` from inside `src`. In a
  Dockerfile you do not `cd` - which instruction sets the folder?
- Settings like the broker address do NOT go into the Dockerfile.
  The same image must work with any broker.

Build it from `services/fake-esp`:

```
docker build -t fake-esp:0.1 .
docker images fake-esp
```

You should see something like:

```
REPOSITORY   TAG   IMAGE ID       CREATED         SIZE
fake-esp     0.1   3c1d2b7e9a10   5 seconds ago   ...MB
```

**Done when:** `docker build` ends without an error and `docker images`
shows `fake-esp:0.1`.

### B2 - Run it

```
docker run --rm fake-esp:0.1
```

Read the log. It does not reach the broker. Why? (Lab 01, C4.)

It needs the same settings as in Part A, given to the container:

```
docker run --rm -e MQTT_HOST=<BROKER_IP> -e MQTT_USER=student -e MQTT_PASSWORD=<password> fake-esp:0.1
```

Typing the password every time is slow and ends up in your shell
history. Put the settings into a file instead. Create
`services/fake-esp/.env` with:

```
MQTT_HOST=<BROKER_IP>
MQTT_USER=student
MQTT_PASSWORD=<password>
INTERVAL_S=5
```

No quotes, no spaces around `=`. (Windows Notepad: save as "All files",
or it becomes `.env.txt`.)

```
docker run --rm --env-file .env fake-esp:0.1
```

You should see a log like in A2, with a different board id than your
native run. Why is the id different?

Check that git does not see your `.env` (it holds a password):

```
git status
```

`.env` must NOT be listed. (Who makes git ignore it? Look at
`.gitignore` in the repo root.)

**Done when:** your containerised board publishes scans that you see in
MQTT Explorer, and `git status` does not show `.env`.

---

## Part C - Is it a good image? (~35 min)

Four checks. For each: run the experiment, write down what you saw,
fix the Dockerfile, rebuild with a new tag (`0.2`, `0.3`, ...), check
again.

### C1 - Does it stop properly?

Start a board in the background, with a name and without `--rm`:

```
docker run -d --name board1 --env-file .env fake-esp:0.1
docker logs -f board1
```

(`Ctrl+C` leaves the log view; the container keeps running.)

Now stop it and measure the time:

```
time docker stop board1
docker ps -a --filter name=board1
docker logs board1
```

PowerShell: `Measure-Command { docker stop board1 }`, then the same two
commands.

Look at three things: how long `docker stop` took, the exit code in
`docker ps -a` (`Exited (0)` or `Exited (137)`?), and whether the last
log lines say `stop signal received, going offline`.

Then write `CMD` in the **other** form and repeat. The two forms:

```
CMD ["python", "-m", "fake_esp"]       # exec form
CMD python -m fake_esp                 # shell form
```

Remove the stopped container before each new run: `docker rm board1`.

**Done when:** `docker stop` takes under 2 seconds, the exit code is 0,
and the log ends with:

```
INFO esp-xxxx | stop signal received, going offline
INFO esp-xxxx | status offline (retained) on wifiscan/esp-xxxx/status
INFO esp-xxxx | stopped
```

Question: with the "bad" form your board also showed `offline` in MQTT
Explorer. Who published it, if not your program? (Lab 01: last will.)

### C2 - Is the rebuild fast?

Build twice in a row. The second time every step says `CACHED`.

Now add one empty line at the end of `services/fake-esp/README.md` and
build again. Which steps ran again? Did `pip install` run again for a
README change?

Change the order of the instructions so that a change in the code or
the README does not reinstall the packages. Hint: `requirements.txt`
changes rarely, `src/` changes often.

Undo the README change afterwards: `git restore README.md`.

**Done when:** after a README change the `pip install` step says
`CACHED`.

### C3 - What did you put into the image?

```
docker run --rm fake-esp:0.1 ls -la /app
```

(Use the folder from your `WORKDIR` if it is not `/app`.)

Is your `.venv` in the image? Your `.env` with the password? `tests/`?
Try:

```
docker run --rm fake-esp:0.1 cat /app/.env
```

Look at the first lines of the build output too: `transferring
context: ... MB`. That is everything Docker read from your folder.

Anybody who gets this image gets your password. Fix it in two ways:

- copy only what the program needs (`COPY requirements.txt` and
  `COPY src`, not `COPY . .`), and
- add `services/fake-esp/.dockerignore` that keeps out the venv, the
  `.env` files, caches and tests.

**Done when:** `ls -la` in the image shows no `.env`, no `.venv`, no
`tests`, and the build context is a few KB.

### C4 - Many boards from one image

Start three boards in the background:

```
docker run -d --name board1 --env-file .env fake-esp:0.3
docker run -d --name board2 --env-file .env fake-esp:0.3
docker run -d --name board3 --env-file .env fake-esp:0.3
docker ps
```

(Use your latest tag.) Check MQTT Explorer: three different board ids,
from one image and one `.env`. Why are they different? (`docker exec
board1 hostname`)

Now the whole group, at the same time: start one more board with the id
from the README example:

```
docker run -d --name copycat --env-file .env -e BOARD_ID=esp-9c41 fake-esp:0.3
docker logs -f copycat
```

You should see, again and again:

```
WARNING connection to broker <BROKER_IP>:1883 lost: The connection was lost.
INFO retry in 5 s
INFO connected to <BROKER_IP>:1883 as student
```

What is happening? (Hint: the MQTT client id is the board id. What does
a broker do when a second client connects with the same id?)

Clean up:

```
docker rm -f board1 board2 board3 copycat
```

**Done when:** you can explain why three containers got three ids, and
why `esp-9c41` keeps losing its connection.

---

## Part D - Read a broken scan, save your work (~15 min)

### D1 - The scan from Lab 01

In MQTT Explorer open the retained message on
`wifiscan/esp-0lga/scan`. It was typed by hand in Lab 01. Compare it
with the contract (`docs/contract.md` in your fork).

**Done when:** you found four ways it breaks the contract.

### D2 - Commit and push to your fork

From the repository root:

```
git switch -c lab02-docker
git status
git add services/fake-esp/Dockerfile services/fake-esp/.dockerignore
git commit -m "Add Dockerfile and .dockerignore for fake-esp"
git push -u origin lab02-docker
```

Before `git add`, check `git status`: only your two files, no `.env`,
no `.venv`.

Do not open a pull request to `Anaga/wifiscan`. Your work lives in your
fork.

**Done when:** the branch `lab02-docker` with your Dockerfile is visible
on GitHub in your fork.

---

## Stretch (if you are done early)

- **S1 Size.** `docker images` - how big is your image? `docker history
  fake-esp:<tag>` - which layer is the biggest? `python:3.14` (without
  `-slim`) is about 1 GB: why would you not use it? (Do not pull it on
  the class WiFi.)
- **S2 Pin it.** `python:3.14-slim` moves when 3.14.x gets a new patch.
  Find the current exact tag on Docker Hub and pin it. When is pinning
  good, when is it annoying? (A real case: Lab 01 C2 was written for
  Mosquitto 2.0. Pulled at home later, the same `eclipse-mosquitto:2`
  tag gave 2.1.4 - and it behaved differently.)
- **S3 Not root.** `docker run --rm fake-esp:<tag> whoami`. Make the
  container run as a normal user (`USER`). Does fake-esp still work?
- **S4 A board that dies.** Run with `-e OFFLINE_AFTER_S=30`. What
  appears on the status topic after 30 s? Add `--restart on-failure`:
  does Docker start it again? Why not? Try `--restart always`.
- **S5 Tests in a container.** Can you run `python -m pytest` in your
  image? What is missing, and why (look where the tests read
  `contract.schema.json` from)?

---

## 4. Words of the evening

| Word            | Meaning                                                       |
|-----------------|---------------------------------------------------------------|
| Fork            | Your own copy of somebody's repository on GitHub              |
| Dockerfile      | The recipe for an image, one instruction per step             |
| Build context   | The folder Docker reads when it builds (`.` in `docker build .`) |
| Layer           | The result of one build step; images are stacks of layers     |
| Cache           | Docker reuses a layer if the step and everything before it did not change |
| `.dockerignore` | Files Docker must not read from the build context             |
| Exec form CMD   | `CMD ["python", "-m", "fake_esp"]` - the program is PID 1 and gets the signals |
| Shell form CMD  | `CMD python -m fake_esp` - a shell is PID 1, the program never hears SIGTERM |
| `--env-file`    | Settings for a container from a file, not from the image      |
| Exit code       | 0 = OK, 2 = bad config (fake-esp), 137 = killed (128 + 9, SIGKILL) |

---

## 5. Homework

See `homework/README.md` in this folder.
