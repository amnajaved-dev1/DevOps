# Lab 8: Building, Networking, and Publishing Docker Applications

**Repository:** DevOps  
**Directory:** `Labs/Lab08`  
**Environment:** Ubuntu server with Docker

## Overview

This lab covers writing Dockerfiles on Ubuntu, comparing `CMD` and `ENTRYPOINT`, connecting containers with Docker networks, running MongoDB with mongo-express, and running a Node.js app both on the host and as a Docker image.

## Directory Structure

```text
DevOps/
└── Labs/
    └── Lab08/
        ├── README.md
        ├── Lab8_Solution.pdf
        ├── task1/
        │   ├── Dockerfile
        │   └── myfile
        ├── task2/
        │   └── Dockerfile
        ├── task3/
        │   ├── cmd/
        │   │   └── Dockerfile
        │   └── entrypoint/
        │       └── Dockerfile
        └── screenshots/
            ├── task1_dockerfile.png
            ├── task1_image_build.png
            ├── task1_image_run.png
            ├── task1_container_logs.png
            ├── task2_web_files.png
            ├── task2_image_build.png
            ├── task2_container_running.png
            ├── task2_webpage.png
            ├── task3_cmd_dockerfile.png
            ├── task3_cmd_build.png
            ├── task3_cmd_run.png
            ├── task3_entrypoint_dockerfile.png
            ├── task3_entrypoint_build.png
            ├── task3_entrypoint_run.png
            ├── task4_network_setup.png
            ├── task4_alpine_ping.png
            ├── task4_alpine_http.png
            ├── task4_ubuntu_packages.png
            ├── task4_ubuntu_http.png
            ├── task4_ubuntu_ping.png
            ├── task4_network_inspect.png
            ├── task4_network_cleanup.png
            ├── task5_mongo_pull.png
            ├── task5_mongo_express_pull.png
            ├── task5_images_network.png
            ├── task5_containers_run.png
            ├── task5_mongo_express_webpage.png
            ├── task6_server_js.png
            ├── task6_app_running.png
            ├── task6_webpage.png
            ├── task6_container_server_js.png
            ├── task6_image_build.png
            └── task6_container_webpage.png


```

## Docker Images Built

| Image | Task | Purpose |
|---|---|---|
| `my-ubuntu:1.0` | 1 | Prints `myfile` with `cat` |
| `my-ubuntu:1.1` | 2 | Serves an HTML page on port 3000 |
| `my-image:cmd` | 3 | Demonstrates `CMD` override |
| `my-image:entrypoint` | 3 | Demonstrates `ENTRYPOINT` appending |
| `my-app:1.0` | 6 | Node.js User profile app |

## Task 1: Build an Ubuntu Image that Prints a File

Image my-ubuntu:1.0 built from an Ubuntu Dockerfile using FROM, LABEL, COPY, RUN, ADD, WORKDIR and CMD. The container prints both lines of myfile and its logs show the same output.

**Commands**

```bash
docker build -t my-ubuntu:1.0 .
docker images
docker run --name my-ubuntu-demo my-ubuntu:1.0
docker logs my-ubuntu-demo
```

**Task 1 Dockerfile**

![Task 1 Dockerfile](screenshots/task1_dockerfile.png)

**Build of my-ubuntu:1.0**

![Build of my-ubuntu:1.0](screenshots/task1_image_build.png)

**docker images and docker run output**

![docker images and docker run output](screenshots/task1_image_run.png)

**docker logs my-ubuntu-demo**

![docker logs my-ubuntu-demo](screenshots/task1_container_logs.png)

## Task 2: Serve an HTML Page on Port 3000

Image my-ubuntu:1.1 uses ENV PAGE_TITLE and RUN echo to generate index.html, and serves it with Python's http.server on port 3000.

**Commands**

```bash
docker build -t my-ubuntu:1.1 .
docker run -d --name my-ubuntu-web -p 3000:3000 my-ubuntu:1.1
docker ps
```

**Task 2 Dockerfile**

![Task 2 Dockerfile](screenshots/task2_web_files.png)

**Build of my-ubuntu:1.1**

![Build of my-ubuntu:1.1](screenshots/task2_image_build.png)

**my-ubuntu-web running with port 3000 mapped**

![my-ubuntu-web running with port 3000 mapped](screenshots/task2_container_running.png)

**Web page in browser on port 3000**

![Web page in browser on port 3000](screenshots/task2_webpage.png)

## Task 3: Compare CMD and ENTRYPOINT

CMD is fully replaced by the arguments given to docker run (ls -l), whereas ENTRYPOINT appends them (Hello from ENTRYPOINT goodbye).

**Commands**

```bash
docker build -t my-image:cmd .
docker run my-image:cmd
docker run my-image:cmd ls -l

docker build -t my-image:entrypoint .
docker run my-image:entrypoint
docker run my-image:entrypoint goodbye
```

**CMD Dockerfile**

![CMD Dockerfile](screenshots/task3_cmd_dockerfile.png)

**Build of my-image:cmd**

![Build of my-image:cmd](screenshots/task3_cmd_build.png)

**CMD default run and override with ls -l**

![CMD default run and override with ls -l](screenshots/task3_cmd_run.png)

**ENTRYPOINT Dockerfile**

![ENTRYPOINT Dockerfile](screenshots/task3_entrypoint_dockerfile.png)

**Build of my-image:entrypoint**

![Build of my-image:entrypoint](screenshots/task3_entrypoint_build.png)

**ENTRYPOINT runs with and without goodbye**

![ENTRYPOINT runs with and without goodbye](screenshots/task3_entrypoint_run.png)

## Task 4: Connect Containers with a Docker Network

User-defined network app-net lets Alpine and Ubuntu containers reach NGINX by container name. The network was inspected, nginx was disconnected and reconnected, then everything was cleaned up.

**Commands**

```bash
docker network ls
docker network create app-net
docker network ls
docker run -d --name nginx --network app-net nginx:alpine
docker run --rm --network app-net alpine ping -c 3 nginx
docker run --rm --network app-net alpine wget -qO- http://nginx
docker run -it --network app-net --name ubuntu-app-net ubuntu /bin/bash
docker network inspect app-net
docker network disconnect app-net nginx
docker network connect app-net nginx
docker rm -f nginx
docker rm -f ubuntu-app-net
docker network rm app-net
```

**Network creation and NGINX start**

![Network creation and NGINX start](screenshots/task4_network_setup.png)

**Ping nginx from Alpine**

![Ping nginx from Alpine](screenshots/task4_alpine_ping.png)

**HTTP request to nginx from Alpine**

![HTTP request to nginx from Alpine](screenshots/task4_alpine_http.png)

**Installing iputils-ping and curl in Ubuntu container**

![Installing iputils-ping and curl in Ubuntu container](screenshots/task4_ubuntu_packages.png)

**curl http://nginx from Ubuntu**

![curl http://nginx from Ubuntu](screenshots/task4_ubuntu_http.png)

**ping nginx from Ubuntu**

![ping nginx from Ubuntu](screenshots/task4_ubuntu_ping.png)

**docker network inspect app-net**

![docker network inspect app-net](screenshots/task4_network_inspect.png)

**Disconnect, reconnect and cleanup**

![Disconnect, reconnect and cleanup](screenshots/task4_network_cleanup.png)

## Task 5: Run MongoDB and mongo-express on a Docker Network

MongoDB and mongo-express run together on mongo-network, with credentials passed as environment variables. mongo-express is reached on port 8081.

**Commands**

```bash
docker pull mongo
docker pull mongo-express
docker images
docker network create mongo-network
docker network ls
docker run -d -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password --name mongodb --network mongo-network mongo
docker run -d -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=password -e ME_CONFIG_MONGODB_SERVER=mongodb --network mongo-network --name mongo-express mongo-express
```

**docker pull mongo**

![docker pull mongo](screenshots/task5_mongo_pull.png)

**docker pull mongo-express**

![docker pull mongo-express](screenshots/task5_mongo_express_pull.png)

**Images and mongo-network**

![Images and mongo-network](screenshots/task5_images_network.png)

**Starting mongodb and mongo-express**

![Starting mongodb and mongo-express](screenshots/task5_containers_run.png)

**mongo-express page after login**

![mongo-express page after login](screenshots/task5_mongo_express_webpage.png)

## Task 6: Run the Node.js App on the Host and in Docker

The Node.js app first runs on the host using mongodb://admin:password@localhost:27017, then is packaged as my-app:1.0 and run on mongo-network using mongodb://admin:password@mongodb:27017.

**Commands**

```bash
docker stop mongodb && docker rm mongodb
docker run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password --name mongodb --network mongo-network mongo
docker restart mongo-express
docker stop my-ubuntu-web
cd ~/nodejs-app/app && npm install && node server.js
cd ~/nodejs-app
docker build -t my-app:1.0 .
docker run -d -p 3000:3000 --network mongo-network --name my-app my-app:1.0
```

**server.js with localhost:27017**

![server.js with localhost:27017](screenshots/task6_server_js.png)

**node server.js listening on port 3000**

![node server.js listening on port 3000](screenshots/task6_app_running.png)

**User profile app running on the host**

![User profile app running on the host](screenshots/task6_webpage.png)

**server.js with mongodb:27017**

![server.js with mongodb:27017](screenshots/task6_container_server_js.png)

**Build of my-app:1.0**

![Build of my-app:1.0](screenshots/task6_image_build.png)

**User profile app running in Docker**

![User profile app running in Docker](screenshots/task6_container_webpage.png)

## Key Takeaways

- `COPY`, `RUN`, `ADD`, `WORKDIR` and `CMD` build and run a simple image; `docker logs` reads output of a stopped container.
- `EXPOSE` only documents a port; `-p host:container` publishes it.
- `CMD` is replaced by arguments to `docker run`; `ENTRYPOINT` keeps its command and appends them.
- On a user-defined bridge network, containers resolve each other by name (`nginx`, `mongodb`).
- The Node.js connection string uses `localhost:27017` on the host and `mongodb:27017` inside Docker.

## Submission Checklist

- [x] Task 1 Dockerfile and `myfile`
- [x] Task 2 Dockerfile with `ENV PAGE_TITLE` and `RUN echo`
- [x] Task 3 separate `cmd` and `entrypoint` Dockerfiles
- [x] All five required images built with the required tags
- [x] All 33 guided-task screenshots in `screenshots/` with exact filenames
