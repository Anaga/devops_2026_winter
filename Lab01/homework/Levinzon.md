# Lab01 homework - Natalia Levinzon

## Task 1 - GitHub

GitHub username: Levinzon

## Task 2 - GitLab

GitLab username: Levinzon
verified: yes

## Task 3 - Laptop

VS Code is installed. MQTT Explorer connected to the course broker and displayed the `wifiscan` topic tree.

```text
$ docker version
Client: Docker Engine - Community
 Version:           29.10.1
 API version:       1.57
 Go version:        go1.27.4
 Git commit:        c48360f
 Built:             Tue Nov 24 19:46:59 2026
 OS/Arch:           darwin/amd64
 Context:           desktop-linux

Server: Docker Desktop 4.102.0 (247973)
 Engine:
  Version:          29.10.1
  API version:      1.57 (minimum version 1.40)
  Go version:       go1.27.4
  Git commit:       54cd494
  Built:            Tue Nov 24 19:44:43 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          v2.4.2
  GitCommit:        b7a25261e029d68978bbf290df0a62fc819b3c51
 runc:
  Version:          1.5.3
  GitCommit:        v1.5.3-0-g46365c62
 docker-init:
  Version:          0.19.0
  GitCommit:        de40ad0

$ docker run --rm hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
d5e71e642bf5: Download complete
Digest: sha256:8c1bdbe92e92a6c632bd8ece95b3547a40c7607df1e44fd91f649a030a4abdd1
Status: Downloaded newer image for hello-world:latest

Hello from Docker!

This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:

 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

$ docker images
IMAGE                 ID             DISK USAGE   CONTENT SIZE   EXTRA
eclipse-mosquitto:2    fa12172a0513       42.4MB         13.8MB   U
hello-world:latest    8c1bdbe92e92       25.9kB         9.49kB
nginx:alpine          25a0ee122bb0        103MB         29.7MB
postgres:16           ce8115080264        667MB          172MB
python:3.14-slim      03d49e06b761        216MB         55.2MB

$ python3.14 --version
Python 3.14.11

$ git --version
git version 2.50.1 (Apple Git-155)
```

## Task 4 - Questions
1. I got online back when I reconnected MQTT Explorer to the same broker. After I stopped the container and started a new one, the status was gone. Docker removed the old container because I used --rm, and Mosquitto was keeping the status in memory. To keep it after a restart, I would enable persistence in Mosquitto and use a Docker volume for its data.

2. eclipse-mosquitto:2 is the image Docker downloaded. The container is what Docker created from that image to run Mosquitto. After I stopped the container, the image was still listed in docker images.

3. When sending scans by hand, I could forget to increase seq and send the same number twice. I could also remove a network and forget to update found. A program can increment seq and count the networks automatically.
