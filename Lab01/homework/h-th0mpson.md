# Lab01 homework - kirill

## Task 1
GitHub username: h-th0mpson

## Task 2
GitLab username: h-th0mpson  
verified: yes

## Task 3 

```text
$ docker version

Client:
 Version:           29.1.3
 API version:       1.52
 Go version:        go1.24.13
 Git commit:        29.1.3-0ubuntu4.1
 Built:             Wed Apr 29 16:40:20 2026
 OS/Arch:           linux/amd64
 Context:           default

Server:
 Engine:
  Version:          29.1.3
  API version:      1.52 (minimum version 1.44)
  Go version:       go1.24.13
  Git commit:       29.1.3-0ubuntu4.1
  Built:            Wed Apr 29 16:40:20 2026
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          2.2.2
  GitCommit:        
 runc:
  Version:          1.4.0-0ubuntu1
  GitCommit:        
 docker-init:
  Version:          0.19.0
  GitCommit:        

$ docker run --rm hello-world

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
eclipse-mosquitto:2   fa12172a0513       42.4MB         13.8MB        
hello-world:latest    d773b3043ff1       25.9kB         9.49kB        
nginx:alpine          25a0ee122bb0        103MB         29.7MB        
postgres:16           ce8115080264        667MB          172MB        
python:3.14-slim      03d49e06b761        216MB         55.2MB  

$ python --version

Python 3.14.4

$ git --version

git version 2.53.0
```
## Task 4 - Questions
1. The messages disappeared because Mosquitto stores retained messages in RAM by default. When the container stops, the Mosquitto process terminates and the data in RAM is lost.
To save the massages, i need to enable persistence in the Mosquitto configuration(persistence true ; persistence_location /mosquitto/data), which allow it to save data to disk. Then i need to remove the --rm flag, which automatically deletes the container and its filesystem when it exits, or use a Docker volume or bind mount to store the data outside the container.  

    Sources:   
    https://docs.docker.com/engine/storage/  
    https://mosquitto.org/man/mosquitto-conf-5.html  
    $ man docker-run

2. A docker image(ex. eclipse-mosquitto) contains the application's code(ex. Eclipse Mosquitto), libraries, dependencies, configuration files(ex. mosquitto-no-auth.conf), while a container is an isolated environment created from that image in which the application runs.  

    Source:  
    https://docs.docker.com/learn/content/what-is-a-container/

3. Human error when entering data, forgetting to update seq or found, or using an invalid enc value.
