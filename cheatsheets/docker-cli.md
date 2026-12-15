# Cheat sheet - Docker CLI

Image = packaged program, read-only. Container = a running copy of an
image. One image -> many containers.

## Images

| Command | What it does |
|---------|--------------|
| `docker build -t fake-esp:0.1 .` | build an image from the Dockerfile in `.` (the build context), name:tag |
| `docker images` | list local images, with size |
| `docker pull python:3.14-slim` | download an image |
| `docker history fake-esp:0.1` | the layers of an image and their size |
| `docker rmi fake-esp:0.1` | delete an image |

## Containers

| Command | What it does |
|---------|--------------|
| `docker run --rm fake-esp:0.1` | run in the foreground, delete the container when it stops |
| `docker run -d --name board1 fake-esp:0.1` | run in the background, with a name |
| `docker run ... -e MQTT_HOST=1.2.3.4 ...` | set one environment variable |
| `docker run ... --env-file .env ...` | set variables from a file (`KEY=value` lines, no quotes) |
| `docker run ... -p 8080:80 ...` | port: `host:container` |
| `docker run --rm -it python:3.14-slim bash` | an interactive shell in a fresh container |
| `docker ps` / `docker ps -a` | running / all containers, with exit codes |
| `docker logs -f board1` | follow the log (`Ctrl+C` leaves the log, not the container) |
| `docker exec -it board1 sh` | a shell inside a running container |
| `docker stop board1` | SIGTERM, then SIGKILL after 10 s |
| `docker rm board1` / `docker rm -f board1` | delete a stopped / any container |

## Dockerfile in one look

```
FROM python:3.14-slim          # base image, always with a tag
WORKDIR /app                   # folder for the next steps
COPY hello.py .                # from the build context into the image
RUN pip install requests       # runs at BUILD time, makes a layer
ENV LOG_LEVEL=INFO             # variable inside the image
CMD ["python", "hello.py"]     # what the CONTAINER runs; exec form
```

- Order: what changes rarely first (dependencies), what changes often
  last (code). Then rebuilds use the cache.
- `.dockerignore` next to the Dockerfile: files Docker must not read -
  `.env`, `.venv/`, caches, tests.
- Settings (hosts, passwords) never go into the Dockerfile. Pass them
  with `-e` or `--env-file` when you run.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | stopped normally |
| 1, 2, ... | the program reported an error (fake-esp: 2 = bad configuration) |
| 137 | killed with SIGKILL (128 + 9) - e.g. `docker stop` waited 10 s |

## Clean up

```
docker ps -a                   # stopped containers pile up
docker container prune         # delete all stopped containers
docker image prune             # delete untagged images
```

## Common mistakes

- **"Cannot connect to the Docker daemon"** - Docker Desktop is not
  running (Windows, macOS), or on Linux your user is not in the
  `docker` group.
- **`localhost` inside a container** is the container itself, not your
  laptop.
- **The container exits at once.** Read `docker logs <name>`, or run it
  without `-d` to see the error.
- **"The container name is already in use".** `docker rm <name>`
  first, or use `--rm`.
- **`docker stop` takes 10 s.** The program is not PID 1 or ignores
  SIGTERM - use the exec form of `CMD`.
- **Quotes in `--env-file`** are kept: `PASSWORD="x"` means the
  password is `"x"` with quotes.
