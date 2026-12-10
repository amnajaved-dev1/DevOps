# Lab 11: Publish and Run Docker Images with Docker Hub

| | |
|---|---|
| **GitHub username** | `amnajaved-dev1` |
| **Docker Hub namespace** | `amnajaveddev1` |
| **Execution environment** | Assigned Ubuntu server (`amnajaved-dev1@ubuntu`, IP `192.168.154.128`) |
| **Application source** | `staging` branch of `WaqasSaleem97/nodejs-app`, cloned at `~/nodejs-app-staging` |
| **Image** | `amnajaveddev1/my-app:1.0` |
| **Image digest** | `sha256:b22bcefacb444a7a09b93b37085bfd60974e4df1dcc63facf5b9f826ee191345` |

## Objective

Build the Node.js image from the staging branch and publish it to Docker Hub. Run the app, MongoDB and Mongo Express with Docker Compose using the published image. Push the same image to the Nexus Docker registry. Finally, log out of both registries and confirm the saved logins are gone.

## Directory layout

```
Labs/Lab11/
├── README.md
├── Lab11_Solution.pdf
└── screenshots/
    ├── task1_image_build.png
    ├── task1_push_denied.png
    ├── task1_docker_login.png
    ├── task1_image_push.png
    ├── task1_dockerhub_tag.png
    ├── task1_local_image_removed.png
    ├── task2_registry_compose.png
    ├── task2_compose_pull.png
    ├── task2_compose_ps.png
    ├── task2_mongo_express_webpage.png
    ├── task2_profile_webpage.png
    ├── task3_nexus_login.png
    ├── task3_nexus_push.png
    ├── task3_nexus_tag.png
    └── task4_registry_logout.png
```

---

## Task 1: Build and Push an Image to Docker Hub

### 1.1 Build and tag the image

```bash
git clone --branch staging --single-branch https://github.com/WaqasSaleem97/nodejs-app.git ~/nodejs-app-staging
cd ~/nodejs-app-staging
docker build -t amnajaveddev1/my-app:1.0 .
```

The build finished with `Successfully tagged amnajaveddev1/my-app:1.0`.

![Image build](screenshots/task1_image_build.png)

### 1.2 Create the Docker Hub repository

A public repository named `my-app` was created in the `amnajaveddev1` namespace through the Docker Hub web interface.

### 1.3 Push while signed out (expected failure)

```bash
docker logout
docker push amnajaveddev1/my-app:1.0
```

Docker CLI had no credentials, so the push was refused with `push access denied ... insufficient_scope: authorization failed`.

![Push denied](screenshots/task1_push_denied.png)

### 1.4 Sign in with a personal access token

A personal access token with **Repo Read & Write** permission was generated in Docker account settings. It was pasted at the password prompt and is not shown in any screenshot.

```bash
docker login -u amnajaveddev1
```

![Docker login](screenshots/task1_docker_login.png)

### 1.5 Push the image

```bash
docker push amnajaveddev1/my-app:1.0
```

![Image push](screenshots/task1_image_push.png)

### 1.6 Verify tag `1.0` on Docker Hub

The `1.0` tag is listed on the Tags tab of `hub.docker.com/r/amnajaveddev1/my-app`. The digest `b22bcefacb44...` matches the push output.

![Docker Hub tag](screenshots/task1_dockerhub_tag.png)

### 1.7 Remove the local image

```bash
docker rmi amnajaveddev1/my-app:1.0
```

The local tag was untagged and its layers deleted. The image remains on Docker Hub.

![Local image removed](screenshots/task1_local_image_removed.png)

---

## Task 2: Run the Docker Hub Image with Compose

### 2.1 Update `compose.yaml`

The `build: .` line was removed from `my-app`, and its image now points to the published Docker Hub image. The MongoDB and Mongo Express services and the `mongo-data` volume are unchanged.

```yaml
services:
  my-app:
    image: docker.io/amnajaveddev1/my-app:1.0
    container_name: my-app
    ports:
      - "3000:3000"
    ...
```

![Compose file](screenshots/task2_registry_compose.png)

### 2.2 Start the stack

```bash
docker compose up -d
```

Compose pulled `docker.io/amnajaveddev1/my-app:1.0` from Docker Hub, because the local copy had been removed, and started all three containers.

![Compose pull](screenshots/task2_compose_pull.png)

### 2.3 Check the services

```bash
docker compose ps
```

`my-app`, `mongo` and `mongo-express` are all running, with ports `3000`, `8080` and `27017` published.

![Compose ps](screenshots/task2_compose_ps.png)

### 2.4 Mongo Express (port 8080)

`http://192.168.154.128:8080` shows the Mongo Express database list (`admin`, `config`, `local`) after sign-in.

![Mongo Express](screenshots/task2_mongo_express_webpage.png)

### 2.5 Node.js profile page (port 3000)

`http://192.168.154.128:3000` loads the User profile page.

![Profile page](screenshots/task2_profile_webpage.png)

---

## Task 3: Push an Image to the Nexus Registry

Nexus from Lab 06 was reused: web UI on port **8006**, Docker connector of `docker-hosted` on port **8007**. The Docker daemon was configured to allow the HTTP registry in `/etc/docker/daemon.json`:

```json
{
  "insecure-registries": ["192.168.154.128:8007"]
}
```

```bash
sudo systemctl reload docker
```

### 3.1 Log in to Nexus

```bash
docker login 192.168.154.128:8007
```

![Nexus login](screenshots/task3_nexus_login.png)

### 3.2 Tag and push to Nexus

```bash
docker tag amnajaveddev1/my-app:1.0 192.168.154.128:8007/my-app:1.0
docker push 192.168.154.128:8007/my-app:1.0
```

The digest is identical to the Docker Hub push, so it is the same image.

![Nexus push](screenshots/task3_nexus_push.png)

### 3.3 Verify in Nexus

In **Browse → docker-hosted → v2 → my-app → tags**, tag `1.0` is listed at `http://192.168.154.128:8006`.

![Nexus tag](screenshots/task3_nexus_tag.png)

---

## Task 4: Log Out of Docker Hub and Nexus

```bash
cat ~/.docker/config.json        # reviewed privately, not submitted
docker logout
docker logout 192.168.154.128:8007
cat ~/.docker/config.json        # confirm both entries removed
```

Docker removed the saved credentials for both `https://index.docker.io/v1/` and `192.168.154.128:8007`.

![Registry logout](screenshots/task4_registry_logout.png)

---

## Summary

- Built `amnajaveddev1/my-app:1.0` from the staging branch.
- Showed that an unauthenticated push is denied, then signed in with a personal access token and pushed the image to Docker Hub.
- Confirmed tag `1.0` on Docker Hub, removed the local copy, and ran the full stack with Compose, which pulled the image from Docker Hub.
- Pushed the same image (same digest) to the Nexus `docker-hosted` repository.
- Logged out of both registries.
