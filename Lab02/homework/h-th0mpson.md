# Lab02 homework - kirill

## Task 1 - Dockerfile

1. https://github.com/h-th0mpson/wifiscan/tree/lab02-docker

2.
```
$ docker build -t fake-esp:hw .
[+] Building 0.2s (10/10) FINISHED                                                                                                                                     docker:default
 => [internal] load build definition from Dockerfile                                                                                                                             0.0s
 => => transferring dockerfile: 208B                                                                                                                                             0.0s
 => [internal] load metadata for docker.io/library/python:3.14-slim                                                                                                              0.0s
 => [internal] load .dockerignore                                                                                                                                                0.0s
 => => transferring context: 57B                                                                                                                                                 0.0s
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b704b0e027a2ae2e                                                        0.0s
 => => resolve docker.io/library/python:3.14-slim@sha256:03d49e06b761277805c529646a538515c22d7b1e2240fc62b704b0e027a2ae2e                                                        0.0s
 => [internal] load build context                                                                                                                                                0.0s
 => => transferring context: 344B                                                                                                                                                0.0s
 => CACHED [2/5] WORKDIR /app                                                                                                                                                    0.0s
 => CACHED [3/5] COPY requirements.txt .                                                                                                                                         0.0s
 => CACHED [4/5] RUN pip install -r requirements.txt                                                                                                                             0.0s
 => CACHED [5/5] COPY src/ .                                                                                                                                                     0.0s
 => exporting to image                                                                                                                                                           0.1s
 => => exporting layers                                                                                                                                                          0.0s
 => => exporting manifest sha256:a99d1c96e732526e594698e3fddeb4b054352f6070acf34ccc04e42cfc7a50ff                                                                                0.0s
 => => exporting config sha256:0abe4cbb89555289f46ea78c8aa0fcdfd5086f5c5a59721d9f708e030721369d                                                                                  0.0s
 => => exporting attestation manifest sha256:0dd3cc5603edc128fdbbca9f49bc43debd806d54f90f500ce7251ca9fb4e70b8                                                                    0.0s
 => => exporting manifest list sha256:057cbdc5264ffba222acb4ae2aafdf4065a8487d4679f836550197a3b76d36f2                                                                           0.0s
 => => naming to docker.io/library/fake-esp:hw                                                                                                                                   0.0s
 => => unpacking to docker.io/library/fake-esp:hw                                                                                                                                0.0s

View build details: docker-desktop://dashboard/build/default/default/uemezp9b9ncg7okcpjymailu2

$ docker run --rm fake-esp:hw ls -la
total 16
drwxr-xr-x 1 root root 4096 Dec 16 16:56 .
drwxr-xr-x 1 root root 4096 Dec 22 18:07 ..
drwxrwxr-x 2 root root 4096 Dec 22 12:52 fake_esp
-rw-rw-r-- 1 root root   17 Dec 16 16:56 requirements.txt

$ docker run -d --name hw --env-file .env fake-esp:hw
803fb5b5c1b1c6267dd872c35874ff09adf17feaee3a9d7416139b07cbb02b9d

$ time docker stop hw
hw

real	0m0.304s
user	0m0.012s
sys	0m0.010s

$ docker ps -a --filter name=hw
CONTAINER ID   IMAGE         COMMAND                 CREATED          STATUS                      PORTS     NAMES
803fb5b5c1b1   fake-esp:hw   "python3 -m fake_esp"   34 seconds ago   Exited (0) 15 seconds ago             hw

$ docker logs hw
2026-12-22 18:08:04,706 INFO fake-esp 0.1.0 starting, board id esp-9daa (from hostname '803fb5b5c1b1'), seed 3695127944
2026-12-22 18:08:04,706 INFO broker 135.181.94.174:1883, topics wifiscan/esp-9daa/#, interval 15 s, networks 8, bad msg rate 0, offline after never
2026-12-22 18:08:04,729 INFO connected to 135.181.94.174:1883 as student
2026-12-22 18:08:04,729 INFO esp-9daa | status online (retained) on wifiscan/esp-9daa/status
2026-12-22 18:08:04,730 INFO esp-9daa | scan #0 | 8 networks | published
2026-12-22 18:08:19,708 INFO esp-9daa | scan #1 | 8 networks | published
2026-12-22 18:08:22,512 INFO esp-9daa | stop signal received, going offline
2026-12-22 18:08:22,516 INFO esp-9daa | status offline (retained) on wifiscan/esp-9daa/status
2026-12-22 18:08:22,516 INFO esp-9daa | stopped

$ docker rm hw
hw
```

## Task 2 - Questions
## Task 3 - Services

| Service   | How it starts (command, from which folder) | Settings it needs (env variables)                                                                                                                       | Port it listens on | Talks to |
|-----------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|----------|
| fake-esp  | python -m fake-esp, services/fake-esp/src  | MQTT_HOST; MQTT_PORT; MQTT_USER; MQTT_PASSWORD; TOPIC_PREFIX; BOARD_ID; BOARD_NAME; INTERVAL_S; NETWORKS; BAD_MSG_RATE; OFFLINE_AFTER_S; SEED; LOG_LEVEL|         |broker (MQTT, client)|
| mosquitto | (ready-made image)                         |                                                                                                                                                         |        1883        |          |
| ingest    | python -m ingest, services/ingest          | MQTT_HOST; MQTT_PORT; MQTT_USER; MQTT_PASSWORD; TOPIC_PREFIX; DATABASE_URL; LOG_LEVEL                                                                   |                    |broker (MQTT, client), postgres (SQL)|
| postgres  | (ready-made image)                         |                                                                                                                                                         |        5432        |          |
| api       | pyhton -m api, service/api                 | DATABASE_URL; HOST; PORT; APP_VERSION; APP_COLOR; GIT_SHA; NETWORK_TIL_S; STALE_AFTER_S; LOG_LEVER                                                      |        8000        |postgres(SQL)|
| web       |                                            |                                                                                                                                                         |         80      |api (HTTP, from the browser)|


## Task 4 - README problem (stretch)
