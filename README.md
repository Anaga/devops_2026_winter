# devops_2026_winter

DevOps Engineer from Zero to Practice - practical labs.
This is a shared repo for Gamma Intelligence students, winter 2026/27 group.

**DevOps Engineer from Zero to Practice**
Practical labs: 7 sessions x 4 academic hours, Wednesdays 18:00-21:00,
Gamma office (Tartu mnt) and online. Theory lectures with Roman run in
parallel and are not in this repo.

What you build in the labs: a real small system - WiFi scanner boards,
an MQTT broker, a database, an API and a web page - packaged with Docker
and built and tested by three CI systems: GitHub Actions, GitLab CI and
Jenkins.

## Course documents

- [Schedule](schedule.md)
- [Course conventions](course-conventions.md) - how we work, how to hand
  in homework, how to ask for help. Read it once.

## The project

The application lives in its own repo: **[Anaga/wifiscan](https://github.com/Anaga/wifiscan)**.
You fork it and do your DevOps work in your fork. Start with its
[architecture](https://github.com/Anaga/wifiscan/blob/main/docs/architecture.md).

This repo (`devops_2026_winter`) holds the lab handouts, homework,
cheat sheets and slides. `wifiscan` holds the product.

## Labs

Materials appear here on the day of the lab or the day before.

| # | Date | Folder | Topic |
|---|------|--------|-------|
| 1 | Wed 2026-12-09 | [Lab01](Lab01) | Be the board - MQTT by hand, first container |
| 2 | Wed 2026-12-16 | [Lab02](Lab02) | Docker I - images, Dockerfile, the fake board as a program |
| 3 | Wed 2026-12-23 | Lab03 | Docker II - Compose: the whole system in one command |
| 4 | Wed 2026-12-30 | Lab04 | GitHub Actions I - test, build, push an image |
| 5 | Wed 2027-01-06 | Lab05 | GitHub Actions II - versions, releases, a bug the CI catches |
| 6 | Wed 2027-01-13 | Lab06 | GitLab CI - the same pipeline in another tool |
| 7 | Wed 2027-01-20 | Lab07 | Jenkins, three CI systems compared - final session |

Dates around the holidays may move - see [Schedule](schedule.md).

## Cheat sheets

Short pages with the commands you need, with examples on `wifiscan`.
See [cheatsheets](cheatsheets).

## Homework

Unless the homework file says otherwise, hand in by pull request to
this repo: one file `LabNN/homework/<your-github-name>.md`. Details in
[Course conventions](course-conventions.md).
