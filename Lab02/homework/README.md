# Lab 02 - Homework

Course: DevOps Engineer from Zero to Practice
Next lab: Lab 03 - the date is confirmed at the end of Lab 02

All tasks are **required**, unless marked "stretch". Together they take
about 2 hours.

| # | Task                                  | Time    | Deadline                    | Hand in |
|---|---------------------------------------|---------|-----------------------------|---------|
| 1 | Your Dockerfile passes all checks     | ~45 min | Monday 2026-12-21, 20:00    | pull request |
| 2 | Five questions                        | ~30 min | Monday 2026-12-21, 20:00    | pull request |
| 3 | Map the other services for Lab 03     | ~30 min | Monday 2026-12-21, 20:00    | pull request |
| 4 | Stretch: report a README problem      | ~15 min | Monday 2026-12-21, 20:00    | issue link in the pull request |
| 5 | Feedback on Lab 02                    | ~15 min | Friday 2026-12-18, 20:00    | private message to the instructor |

Answers in your own words (tasks 2, 3 and 5) may be in Russian or in
English, as you prefer; keep technical terms and commands as they are.
Commands, command output and anything in `wifiscan` (task 4) stay in
English. Paste command output as text, never as a photo of the screen. Stuck for more than 30 minutes? Post what you
tried and the exact error - a question counts as progress, silence does
not.

Never paste the broker address or password into any file or pull
request. Replace them with `<BROKER_IP>` and `<password>`.

## How to hand in tasks 1-4

As in Lab 01 (see `course-conventions.md`, section 5):

1. Sync your fork of `Anaga/devops_2026_winter` (on GitHub: "Sync
   fork"), then `git pull` in your clone.
2. Branch `homework/lab02-<your-github-name>`.
3. Add one file: `Lab02/homework/<your-github-name>.md`. Touch nothing
   else.
4. Open a pull request with the title `Lab02 homework - <your name>`.

This time use git on the command line, not the browser editor
(`cheatsheets/git.md`).

```
# Lab02 homework - <your name>

## Task 1 - Dockerfile
## Task 2 - Questions
## Task 3 - Services
## Task 4 - README problem (stretch)
```

---

## Task 1 - Your Dockerfile passes all checks

Finish what you started in class. In your fork of `wifiscan`, branch
`lab02-docker`, the files `services/fake-esp/Dockerfile` and
`services/fake-esp/.dockerignore` must pass all four checks of Part C:

- [ ] C1: `docker stop` takes under 2 s, exit code 0, the log ends with
      `stopped`
- [ ] C2: after a change in `README.md`, the `pip install` step is
      `CACHED`
- [ ] C3: no `.env`, `.venv` or `tests` in the image
- [ ] C4: three containers from one image get three different board ids

Hand in, in your file:

1. The link to the branch in your fork.
2. The output of these commands, run from `services/fake-esp` after
   adding an empty line to `README.md` (undo it afterwards with
   `git restore README.md`):

```
docker build -t fake-esp:hw .
docker run --rm fake-esp:hw ls -la
docker run -d --name hw --env-file .env fake-esp:hw
docker stop hw
docker ps -a --filter name=hw
docker logs hw
docker rm hw
```

(Add `time` before `docker stop` in bash, or use `Measure-Command` in
PowerShell, and include the time.)

**Done when:** the branch is pushed, and the output in your file shows
all four checks passing - or you wrote exactly which check fails and
what you see.

---

## Task 2 - Five questions

Answer in your own words, in Russian or in English, 2-5 sentences
each. If you use a source, put the link under the answer.

1. `docker run --rm fake-esp:0.1` without settings did not reach the
   broker, although the same program reached it natively in Part A.
   Why? What did you change, and why does that change NOT go into the
   Dockerfile?
2. Exec form vs shell form `CMD`: what happens when you run
   `docker stop` with each? Explain where the 10 seconds and the exit
   code 137 come from. In the shell form, who published `offline` on
   the status topic?
3. Why does the order of `COPY` and `RUN pip install` matter? Use your
   own build output as the example.
4. You put the password into `.env`. Name two ways it could still have
   leaked into a public place, and what protects you from each one.
5. Several people started a board with `BOARD_ID=esp-9c41`. What
   happened and why? You will run 20 boards next week. How do you make
   sure it cannot happen?

**Done when:** all five answers are in your file.

---

## Task 3 - Map the other services for Lab 03

In Lab 03 the whole system starts with one command. To get there you
need to know what each part needs. Read `docs/architecture.md` and the
READMEs of `services/ingest`, `services/api` and `services/web` in your
fork. Fill this table in your file:

| Service   | How it starts (command, from which folder) | Settings it needs (env variables) | Port it listens on | Talks to |
|-----------|-----------------|-----------|------|----------|
| fake-esp  |                 |           |      |          |
| mosquitto | (ready-made image) |        |      |          |
| ingest    |                 |           |      |          |
| postgres  | (ready-made image) |        |      |          |
| api       |                 |           |      |          |
| web       |                 |           |      |          |

Then answer in 2-3 sentences: which of these services need a
Dockerfile written by you, and which come as ready-made images?

Also make sure these images are downloaded (some hundred MB - not on
the class WiFi):

```
docker pull postgres:16
docker pull nginx:alpine
docker pull eclipse-mosquitto:2
```

**Done when:** the table is complete, the answer is there, and
`docker images` shows the three images (paste its output).

---

## Task 4 - Stretch: report a README problem

You are DevOps: you do not fix application code or the dev team's docs,
you report problems so that the dev team fixes them.

While following `services/fake-esp/README.md` tonight, did something
not work as written on your computer? (Hint: look at the Python command
in "Run it locally", and at how variables are set in the examples, if
you use PowerShell.)

Open an issue in `Anaga/wifiscan` (not in your fork):

- Title: what is wrong, in one line.
- Body: what you did, what you expected, what happened (exact error as
  text), your OS and shell, and what you suggest.

Write the issue in English - it is for the dev team. One problem per
issue. Check first that nobody has reported it already.

**Done when:** the link to your issue is in your file.

---

## Task 5 - Feedback on Lab 02

Send it as a **private message to the instructor** (not in the pull
request, not in the group chat), in Russian or in English. Answer
every question in 1-3 sentences. Honest feedback never affects your
results.

1. Which part of Lab 02 was the most useful for you, and why?
   (A - native run, B - first Dockerfile, C - the four checks, D -
   broken scan and git push, the demo, the slides)
2. Where did you get lost or stuck? Name the part and the step.
3. Were the "You should see" examples in the handout helpful? Where did
   your output look different?
4. Pace: too slow, OK, or too fast? For which part?
5. Online students: could you see the commands on the shared screen?
   In class: what would make it better in the room?
6. One thing the instructor should change for Lab 03.

**Done when:** the instructor has your message with answers to all six
questions.
