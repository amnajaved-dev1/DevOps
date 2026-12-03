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
##Detailed Task Breakdown & Commands
