# Lab 8: Building, Networking, and Publishing Docker Applications

*Execution environment:* Ubuntu Server (`amnajaved-dev1@ubuntu`)  
*Submission repository:* `DevOps`  
*Submission directory:* `Labs/Lab08`  
*Screenshot directory:* `Labs/Lab08/screenshots`

## Overview

This lab covers building custom Docker images using Ubuntu, serving web pages on port `3000`, comparing how `CMD` and `ENTRYPOINT` handle runtime arguments, connecting containers by name on custom Docker bridge networks (`app-net` and `mongo-network`), running MongoDB with `mongo-express`, and running a Node.js application both directly on the Ubuntu host and inside a custom Docker container (`my-app:1.0`).

## Directory Structure

```text
DevOps/
└── Labs/
    └── Lab08/
        ├── README.md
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
Lab ObjectivesUse FROM, LABEL, COPY, RUN, ADD, WORKDIR, and CMD in a Dockerfile.Build and run custom Docker images, then inspect container logs.Configure ENV and EXPOSE and publish container ports with -p.Keep a container running by starting a web server as its main process.Compare CMD and ENTRYPOINT behavior when running images with and without extra arguments.Create custom Docker bridge networks, verify container-to-container communication by name, inspect network details, reconnect containers, and clean up resources.Run MongoDB and mongo-express on a shared Docker network (mongo-network) using environment variables for authentication.Configure and run a Node.js application on the Ubuntu host against MongoDB, then package and run it as a Docker container (my-app:1.0).Completed TasksTask 1: Build an Ubuntu Image that Prints a File (my-ubuntu:1.0)Created task1/myfile and task1/Dockerfile using FROM ubuntu, COPY, RUN, ADD, WORKDIR /app, and CMD ["cat", "myfile"].Built my-ubuntu:1.0, ran my-ubuntu-demo, and verified the two-line output via docker logs my-ubuntu-demo.   Task 2: Serve an HTML Page on Port 3000 (my-ubuntu:1.1)   Created task2/Dockerfile installing python3, setting ENV PAGE_TITLE="DevOps", generating index.html, exposing port 3000, and running python3 -m http.server 3000 --bind 0.0.0.0.Built my-ubuntu:1.1, started my-ubuntu-web with -p 3000:3000, and verified the rendered webpage in Chrome.Task 3: Compare CMD and ENTRYPOINTCMD (my-image:cmd): Verified default execution prints Hello from CMD, whereas passing ls -l replaces the CMD instruction.ENTRYPOINT (my-image:entrypoint): Verified default execution prints Hello from ENTRYPOINT, whereas passing goodbye appends the argument (Hello from ENTRYPOINT goodbye).Task 4: Connect Containers with a Docker Network (app-net)Created custom bridge network app-net and ran nginx (nginx:alpine) on app-net.Verified DNS resolution and HTTP connectivity to http://nginx from both a temporary alpine container and an interactive ubuntu-app-net container (ping and curl).Inspected app-net, disconnected and reconnected nginx, and cleaned up all containers and the custom network.Task 5: Run MongoDB and mongo-express on a Docker Network (mongo-network)Pulled mongo and mongo-express images and created mongo-network.Started mongodb and mongo-express on mongo-network with root credentials (admin / password) and published mongo-express on port 8081.Signed in to http://<server-ip>:8081 (admin / pass) and verified the mongo-express administration interface.Task 6: Run the Node.js App on the Host and in Docker (my-app:1.0)Republished mongodb on host port 27017 (-p 27017:27017), cloned nodejs-app, configured mongoUrlLocal to localhost:27017, installed dependencies (npm install), and verified the User Profile application running on the Ubuntu host at port 3000.Updated mongoUrlLocal to mongodb:27017, built the my-app:1.0 Docker image, ran the my-app container on mongo-network with -p 3000:3000, and verified the containerized User Profile webpage in Chrome.   Final Submission Checklist   [x] Task 1 contains Dockerfile and myfile.   [x] Task 2 contains Dockerfile with ENV PAGE_TITLE and RUN echo to generate index.html inside the image.[x] Task 3 contains separate cmd/Dockerfile and entrypoint/Dockerfile files.[x] All five required Docker images built successfully with the required tags (my-ubuntu:1.0, my-ubuntu:1.1, my-image:cmd, my-image:entrypoint, my-app:1.0).[x] Task 1 container printed both lines and its logs show the same output.[x] Task 2 evidence shows my-ubuntu-web serving its page on port 3000 before that container was stopped in Task 6.[x] Task 3 shows the default CMD, its replacement by ls -l, and both ENTRYPOINT runs.[x] Task 4 shows successful ping and HTTP requests to nginx from Alpine and Ubuntu, plus network inspection and cleanup.[x] Task 5 shows both images, mongo-network, the two container-start commands with their returned IDs, and the mongo-express page after login on port 8081.[x] Task 6 screenshots show the localhost connection line, host server startup, and the app in the browser on port 3000.[x] Task 6 also shows the mongodb connection line, a successful my-app:1.0 build, and the app running in Docker on port 3000.[x] All 33 guided-task screenshots use the exact filenames in Labs/Lab08/screenshots/.[x] Complete DevOps/Labs/Lab08 directory pushed to GitHub.


Detailed Task Breakdown & CommandsTask 1: Build an Ubuntu Image that Prints a File (my-ubuntu:1.0)Files Created: task1/myfile and task1/DockerfileDockerfile Instructions Used: FROM ubuntu, LABEL, COPY myfile /app/, RUN echo "my text" >> /app/myfile, ADD https://www.python.org/static/community_logos/python-logo.png /app/, WORKDIR /app, and CMD ["cat", "myfile"].Commands Executed:Bashdocker build -t my-ubuntu:1.0 .
docker images
docker run --name my-ubuntu-demo my-ubuntu:1.0
docker logs my-ubuntu-demo
Outcome: Built my-ubuntu:1.0, printed both lines (Hello from myfile and my text) upon container execution, and confirmed identical output in docker logs my-ubuntu-demo.Screenshots: task1_dockerfile.png, task1_image_build.png, task1_image_run.png, task1_container_logs.png.Task 2: Serve an HTML Page on Port 3000 (my-ubuntu:1.1)Files Created: task2/DockerfileDockerfile Instructions Used: Installed python3, defined ENV PAGE_TITLE="DevOps", generated index.html using $PAGE_TITLE, exposed port 3000, and configured CMD ["python3", "-m", "http.server", "3000", "--bind", "0.0.0.0"].Commands Executed:Bashdocker build -t my-ubuntu:1.1 .
docker run -d --name my-ubuntu-web -p 3000:3000 my-ubuntu:1.1
docker ps
Outcome: Served the generated HTML page on http://192.168.154.128:3000 with tab title DevOps and heading I am a DevOps engineer.Screenshots: task2_web_files.png, task2_image_build.png, task2_container_running.png, task2_webpage.png.Task 3: Compare CMD and ENTRYPOINTFiles Created: task3/cmd/Dockerfile and task3/entrypoint/DockerfileCommands Executed:Bash# CMD behavior
docker build -t my-image:cmd .
docker run my-image:cmd
docker run my-image:cmd ls -l

# ENTRYPOINT behavior
docker build -t my-image:entrypoint .
docker run my-image:entrypoint
docker run my-image:entrypoint goodbye
Outcome: Confirmed CMD ["echo", "Hello from CMD"] is completely overridden when ls -l is passed, whereas ENTRYPOINT ["echo", "Hello from ENTRYPOINT"] appends goodbye as an argument (Hello from ENTRYPOINT goodbye).Screenshots: task3_cmd_dockerfile.png, task3_cmd_build.png, task3_cmd_run.png, task3_entrypoint_dockerfile.png, task3_entrypoint_build.png, task3_entrypoint_run.png.Task 4: Connect Containers with a Docker Network (app-net)Commands Executed:Bashdocker network create app-net
docker run -d --name nginx --network app-net nginx:alpine
docker run --rm --network app-net alpine ping -c 3 nginx
docker run --rm --network app-net alpine wget -qO- http://nginx
docker run -it --network app-net --name ubuntu-app-net ubuntu /bin/bash
# Inside ubuntu-app-net: apt update && apt install -y iputils-ping curl, curl http://nginx, ping nginx
docker network inspect app-net
docker network disconnect app-net nginx
docker network connect app-net nginx
docker rm -f nginx ubuntu-app-net
docker network rm app-net
Outcome: Verified container DNS resolution and HTTP connectivity by container name (nginx) from both Alpine and Ubuntu containers, inspected app-net JSON metadata, reconnected nginx, and cleaned up all resources.   Screenshots: task4_network_setup.png, task4_alpine_ping.png, task4_alpine_http.png, task4_ubuntu_packages.png, task4_ubuntu_http.png, task4_ubuntu_ping.png, task4_network_inspect.png, task4_network_cleanup.png.Task 5: Run MongoDB and mongo-express on a Docker Network (mongo-network)Commands Executed:Bashdocker pull mongo
docker pull mongo-express
docker network create mongo-network
docker run -d -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password --name mongodb --network mongo-network mongo
docker run -d -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=password -e ME_CONFIG_MONGODB_SERVER=mongodb --network mongo-network --name mongo-express mongo-express
Outcome: Connected mongo-express to mongodb over mongo-network and verified the mongo-express web dashboard on http://192.168.154.128:8081 (admin / pass).Screenshots: task5_mongo_pull.png, task5_mongo_express_pull.png, task5_images_network.png, task5_containers_run.png, task5_mongo_express_webpage.png.Task 6: Run the Node.js App on the Host and in Docker (my-app:1.0)Host Execution (localhost:27017):Published MongoDB on port 27017 (-p 27017:27017), stopped my-ubuntu-web to free port 3000, cloned nodejs-app, set mongoUrlLocal = "mongodb://admin:password@localhost:27017", ran npm install and node server.js, and verified the User Profile page at http://192.168.154.128:3000.Container Execution (mongodb:27017):Updated mongoUrlLocal = "mongodb://admin:password@mongodb:27017", built my-app:1.0, started the container on mongo-network, and verified the containerized User Profile webpage in Chrome:Bashcd ~/nodejs-app
docker build -t my-app:1.0 .
docker run -d -p 3000:3000 --network mongo-network --name my-app my-app:1.0
Screenshots: task6_server_js.png, task6_app_running.png, task6_webpage.png, task6_container_server_js.png, task6_image_build.png, task6_container_webpage.png.   Final Submission Checklist   [x] Task 1 contains Dockerfile and myfile.   [x] Task 2 contains Dockerfile with ENV PAGE_TITLE and RUN echo to generate index.html inside the image.   [x] Task 3 contains separate cmd/Dockerfile and entrypoint/Dockerfile files.   [x] All five required Docker images built successfully with the required tags (my-ubuntu:1.0, my-ubuntu:1.1, my-image:cmd, my-image:entrypoint, my-app:1.0).   [x] Task 1 container printed both lines and its logs show the same output.   [x] Task 2 evidence shows my-ubuntu-web serving its page on port 3000 before that container was stopped in Task 6.   [x] Task 3 shows the default CMD, its replacement by ls -l, and both ENTRYPOINT runs.   [x] Task 4 shows successful ping and HTTP requests to nginx from Alpine and Ubuntu, plus network inspection and cleanup.   [x] Task 5 shows both images, mongo-network, the two container-start commands with their returned IDs, and the mongo-express page after login on port 8081.   [x] Task 6 screenshots show the localhost connection line, host server startup, and the app in the browser on port 3000.   [x] Task 6 also shows the mongodb connection line, a successful my-app:1.0 build, and the app running in Docker on port 3000.   [x] All 33 guided-task screenshots use the exact filenames in Labs/Lab08/screenshots/.   [x] Complete DevOps/Labs/Lab08 directory pushed to GitHub.
<ElicitationsGroup message="Would you like help with anything else for your Lab 8 submission?">
  <Elicitation label="Verify all 33 screenshots in my GitHub folder" query="Check my Labs/Lab08/screenshots folder on GitHub to confirm all 33 filenames match the instructor's requirements."/>
  <Elicitation label="Help me assemble the Lab 8 Solution PDF" query="Give me a quick step-by-step way on Windows to insert all 33 screenshots into the Lab 8 Solution document and save it as a PDF."/>
</ElicitationsGroup>
