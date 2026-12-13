# Lab 01 - Homework

Course: DevOps Engineer from Zero to Practice
Next lab: Wednesday 2026-12-16, 18:00

All tasks are **required** for everybody. Together they take about
2-2.5 hours (most of it is downloads that run on their own).

| # | Task                              | Time    | Deadline                     | Hand in |
|---|-----------------------------------|---------|------------------------------|---------|
| 1 | GitHub account                    | ~15 min | as soon as possible          | pull request (see below) |
| 2 | GitLab account, verified          | ~15 min | as soon as possible          | pull request |
| 3 | Your laptop is ready              | ~60 min | Tuesday 2026-12-15, 20:00    | pull request |
| 4 | Three questions                   | ~30 min | Tuesday 2026-12-15, 20:00    | pull request |
| 5 | Feedback on Lab 01                | ~15 min | Monday 2026-12-14, 20:00     | private message to the instructor |

Write in English, plain ASCII. If you are stuck for more than 30
minutes, post what you tried - a question counts as progress, silence
does not.

## How to hand in tasks 1-4

One file in this repo, by pull request:

1. Fork `Anaga/devops_2026_winter` on GitHub.
2. In your fork, create the file `Lab01/homework/<your-github-name>.md`
   (in the browser: Add file -> Create new file is fine this time).
3. Put the answers to tasks 1-4 in it, under the headings below.
4. Commit it to a new branch and open a pull request to
   `Anaga/devops_2026_winter`, title `Lab01 homework - <your name>`.

```
# Lab01 homework - <your name>

## Task 1 - GitHub
## Task 2 - GitLab
## Task 3 - Laptop
## Task 4 - Questions
```

If you cannot open a pull request yet, that is a finding too: write
exactly where you got stuck, and send the file to the instructor.

---

## Task 1 - GitHub account

If you already have one, use it. If not, create one at
https://github.com (free plan). Use a username you are happy to show to
an employer - your course work will be public.

Turn on two-factor authentication (Settings -> Password and
authentication).

Hand in: your GitHub username - your pull request shows it.

**Done when:** your pull request is open, and 2FA is on.

---

## Task 2 - GitLab account

Create an account at https://gitlab.com (free plan). Then check that
you can run CI pipelines: GitLab may ask new accounts to verify with a
phone number or a card before pipelines run. Do the verification now,
not in the lab where we need it (Lab 06).

How to check: create an empty project, then open Build -> Pipelines.
If GitLab asks you to verify your account, do it.

Hand in: your GitLab username, and "verified: yes / no / not asked".

**Done when:** both are in your file.

---

## Task 3 - Your laptop is ready

You need all of these in the next lab. Do NOT install Mosquitto or
PostgreSQL directly on your computer - in the next labs they run in
containers, and a locally installed service would block their ports
(1883, 5432).

- [ ] Docker works: `docker run --rm hello-world` prints "Hello from Docker!"
- [ ] The images we use are downloaded (this saves the class network -
      some are a few hundred MB):

      docker pull eclipse-mosquitto:2
      docker pull python:3.14-slim
      docker pull postgres:16
      docker pull nginx:alpine

- [ ] Python 3.14: `python --version` (Windows: `py -3.14 --version`)
      prints 3.14.x
- [ ] Git is installed: `git --version`
- [ ] VS Code is installed
- [ ] MQTT Explorer is installed and connects to the course broker
- [ ] (Windows only) you know where your WSL / Linux terminal is

Hand in: the output of these commands, copied as text (not a photo of
the screen):

```
docker version
docker run --rm hello-world
docker images
python --version
git --version
```

**Done when:** all boxes are ticked, or you wrote exactly which one
fails and what error you see.

---

## Task 4 - Three questions

Answer in your own words, 2-5 sentences each. No copy-paste from the
internet - if you use a source, put the link under the answer.

1. In Part C you started the same broker twice. Your messages were gone
   the second time. Why? What would you need to change so that the
   broker keeps them?
2. What is the difference between an image and a container? Use
   `eclipse-mosquitto:2` as the example.
3. In Part B you were a board. Name two things that went wrong (or
   could go wrong) when a person sends the messages by hand, which a
   program would not get wrong.

**Done when:** all three answers are in your file.

---

## Task 5 - Feedback on Lab 01

The labs change from week to week based on what you say. This works
only with concrete answers: a thumbs-up or "everything was fine" does
not tell the instructor what to keep or what to change. Honest feedback
never affects your results.

Send it as a **private message to the instructor** (not in the pull
request, not in the group chat). Answer every question in 1-3
sentences:

1. Which part of Lab 01 was the most useful for you, and why?
   (Part A - broker, Part B - being the board, Part C - first container,
   the slides, something else)
2. Where did you get lost, stuck or bored? Name the part and what
   happened.
3. Pace: too slow, OK, or too fast? For which part?
4. Online students: could you see and hear everything? What should
   change in the stream (screen, sound, chat, camera on the whiteboard)?
   In class: what would make it better in the room?
5. One thing the instructor should change for Lab 02.
6. Anything else you want to say.

**Done when:** the instructor has your message with answers to all six
questions.
