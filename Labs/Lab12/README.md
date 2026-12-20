# Lab 12: Jenkins Freestyle CI — Maven Builds and Docker Image Publishing

| | |
|---|---|
| **Student** | Amna Javed |
| **Registration No.** | 2023-BSCS-009 |
| **GitHub username** | amnajaved-dev1 |
| **Execution environment** | Assigned Ubuntu server (`192.168.154.128`) |
| **Submission repository** | DevOps |
| **Submission directory** | `Labs/Lab12` |
| **Screenshot directory** | `Labs/Lab12/screenshots` |

Run Jenkins LTS in Docker, locate the initial administrator password from the container and its named volume, and finish the Jenkins setup wizard. Then configure Maven and Node.js, and use Freestyle jobs to check tool versions, trigger a second job automatically, check out a Git repository, build a Java application with Maven, and publish its Docker image to Docker Hub and Nexus.

```
DevOps/
└── Labs/
    └── Lab12/
        ├── README.md
        ├── Lab12_Solution.pdf
        ├── assets/                  # Jenkins setup examples
        └── screenshots/
            ├── task1_jenkins_running.png
            ├── task1_jenkins_volume.png
            ├── task1_jenkins_dashboard.png
            ├── task2_jenkins_maven.png
            ├── task2_jenkins_nodejs_plugin.png
            ├── task2_jenkins_nodejs_tool.png
            ├── task2_nodejs_versions.png
            ├── task3_maven_console.png
            ├── task3_npm_console.png
            ├── task3_downstream_trigger.png
            ├── task3_nodejs_console.png
            ├── task4_pull_repo_git_config.png
            ├── task4_pull_repo_console.png
            ├── task4_pull_repo_build_files.png
            ├── task4_pull_repo_workspace.png
            ├── task5_freestyle_script_console.png
            ├── task5_maven_test_console.png
            ├── task5_maven_package_console.png
            ├── task5_maven_jar.png
            ├── task6_redis_image.png
            ├── task6_docker_build_console.png
            ├── task6_java_maven_image.png
            ├── task6_dockerhub_tag.png
            ├── task7_nexus_push_console.png
            └── task7_nexus_image_tag.png
```

The images in `assets/` illustrate the steps. The labels and layout may vary by Jenkins version. Use your own Ubuntu server's IP address and capture your own work.

## Lab Objective

- Start Jenkins in a container and access it through host port 8000.
- Trace `/var/jenkins_home` inside the container to the `jenkins_home` volume on Ubuntu.
- Unlock Jenkins, install the suggested plugins, and create an administrator account.
- Locate system, security, and plugin settings and identify the available job types.
- Configure Maven and a Node.js installation in Jenkins, and verify Node.js and npm installed inside the container.
- Run Maven and shell steps in Freestyle jobs, then verify that one successful job triggers another.
- Check out a repository in a Freestyle job and locate its build records and project files.
- Run a repository script, run Maven tests, and locate the packaged JAR in the Jenkins workspace.
- Build a Docker image from a Jenkins job and push it to Docker Hub and Nexus with bound credentials.

## Prerequisites

- Your assigned Ubuntu server with Docker installed, and a browser that can reach the server.
- Free host ports 8000 and 50000, and a fresh Jenkins setup for the first-run wizard. If the server already has an initialized Jenkins installation or volume, use a fresh lab environment.
- Network access to pull `jenkins/jenkins:lts`, download plugins, and reach the NodeSource package repository. Use the assigned lab network for the setup wizard.

## Task List

1. Task 1: Install Jenkins and Complete Initial Setup
2. Task 2: Configure Maven and Node.js in Jenkins
3. Task 3: Create and Chain Freestyle Jobs
4. Task 4: Check Out a Git Repository in Jenkins
5. Task 5: Run a Script and Build with Maven
6. Task 6: Build and Push a Docker Image from Jenkins
7. Task 7: Push the Docker Image to Nexus Repository
8. Final Submission Checklist
9. Submission

## Screenshot Rules

Read these rules before starting.

> Exam evaluation screenshots are not graded. They are for practice only and do not count toward the lab marks.

Use an Ubuntu account whose terminal prompt shows your registered GitHub username before `@` and `ubuntu` as the hostname:

```
YourGitHubUsername@ubuntu:~$
```

The spelling must match the `user_name` registered in the Student Marks Portal. The comparison is case-insensitive.

- For terminal evidence, show your prompt, the requested commands, and the relevant output. For browser evidence, show the page and its address bar with your Ubuntu terminal visible beside it.
- Follow the screenshot instruction directly below each step. Group only the commands requested for that screenshot.
- Save readable, unedited PNGs inside `Labs/Lab12/screenshots/` with the exact filenames below.
- Keep the initial Jenkins password, the administrator password, and other credentials out of the submission. View the startup logs and password file contents privately.
- Capture your own work. The examples in `assets/` are for guidance.
- Commit and push your completed `Labs/Lab12` directory to your DevOps repository before the deadline.

### Required Screenshot Filenames

Lab 12 requires these 25 guided-task screenshots. Save them inside `Labs/Lab12/screenshots/` using the exact filenames below:

```
task1_jenkins_running.png
task1_jenkins_volume.png
task1_jenkins_dashboard.png
task2_jenkins_maven.png
task2_jenkins_nodejs_plugin.png
task2_jenkins_nodejs_tool.png
task2_nodejs_versions.png
task3_maven_console.png
task3_npm_console.png
task3_downstream_trigger.png
task3_nodejs_console.png
task4_pull_repo_git_config.png
task4_pull_repo_console.png
task4_pull_repo_build_files.png
task4_pull_repo_workspace.png
task5_freestyle_script_console.png
task5_maven_test_console.png
task5_maven_package_console.png
task5_maven_jar.png
task6_redis_image.png
task6_docker_build_console.png
task6_java_maven_image.png
task6_dockerhub_tag.png
task7_nexus_push_console.png
task7_nexus_image_tag.png
```

## Getting Started

Copy this lab's `README.md` and `assets/` into `Labs/Lab12/` in your existing DevOps repository. On your assigned Ubuntu server, create the directory for your evidence:

```bash
mkdir -p ~/DevOps/Labs/Lab12/screenshots
```

If your checkout is stored somewhere else, use its actual path. Run the Docker commands on Ubuntu.

---

## Task 1: Install Jenkins and Complete Initial Setup

Start the Jenkins LTS container:

```bash
docker run -d --name jenkins \
  -p 8000:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --restart unless-stopped \
  jenkins/jenkins:lts
```

Docker maps host port 8000 to Jenkins' web port 8080. Port 50000 is mapped for inbound agents, and the named volume stores Jenkins home.

```bash
docker ps | grep jenkins
```

**Screenshot as `task1_jenkins_running.png`** — show both `docker run` and `docker ps | grep jenkins` in one screenshot, including the output that shows the running container and both port mappings.

Check startup in your terminal:

```bash
docker logs jenkins
```

Wait for Jenkins to finish starting. Read these logs privately because the initial setup password can appear in them. Clear the password from view before taking any further screenshot.

Open `http://<server-ip>:8000` in your browser, replacing `<server-ip>` with your assigned Ubuntu server's IP address. The first visit opens **Unlock Jenkins**.

Open an interactive shell inside the container:

```bash
docker exec -it jenkins bash
```

Read the initial administrator password privately:

```bash
cat /var/jenkins_home/secrets/initialAdminPassword
```

Keep the value for the unlock form. Do not paste it into the terminal or capture it in a screenshot. Return to the Ubuntu host:

```bash
exit
```

Clear the password from the visible terminal before taking the volume screenshot.

On Ubuntu, inspect the named volume and find its `Mountpoint`:

```bash
docker volume inspect jenkins_home
```

On a standard Ubuntu Docker installation, the mount point is `/var/lib/docker/volumes/jenkins_home/_data`. If your output shows a different path, substitute that path below. Use the following commands to find the `secrets` directory and the `initialAdminPassword` filename:

```bash
sudo ls /var/lib/docker/volumes/jenkins_home/_data
sudo ls /var/lib/docker/volumes/jenkins_home/_data/secrets
```

**Screenshot as `task1_jenkins_volume.png`** — show the volume mount point and directory listings with the `initialAdminPassword` filename. Make sure any earlier password output is out of view.

Read the file on the host and confirm it contains the same value as the file inside the container:

```bash
sudo cat /var/lib/docker/volumes/jenkins_home/_data/secrets/initialAdminPassword
```

Keep the output private. Finish both password checks before unlocking Jenkins.

Paste the initial password into the browser's **Administrator password** field and select **Continue**. On **Customize Jenkins**, select **Install suggested plugins** and wait while Jenkins downloads and installs them automatically.

On **Create First Admin User**, enter your username, password, full name, and email, and select **Save and Continue**. If **Instance Configuration** appears, confirm the Jenkins URL is `http://<server-ip>:8000/` for your lab server. Select **Save and Finish**, then **Start using Jenkins**.

Open the Jenkins dashboard. Sign in with the new administrator account if Jenkins prompts you.

**Screenshot as `task1_jenkins_dashboard.png`** — show the Jenkins dashboard after signing in to your instance.

Open **Manage Jenkins**. Locate the system configuration, security, and plugin options. Your version may show **System**, **Security**, and **Plugins** where the example shows older labels.

Return to the dashboard and select **New Item**. Locate **Freestyle project**, **Pipeline**, **Multibranch Pipeline**, and **Folder**. Leave the page without creating an item for now.

**Screenshots required:** `task1_jenkins_running.png`, `task1_jenkins_volume.png`, `task1_jenkins_dashboard.png`

---

## Task 2: Configure Maven and Node.js in Jenkins

### Jenkins Plugin and UI

Open **Manage Jenkins → Tools** (called *Global Tool Configuration* in the example).

In the **Maven** section, select **Add Maven**. Enter `maven-3` as the name, keep **Install automatically** selected, and choose an available Maven 3.9.x version under **Install from Apache**. Select **Save**.

**Screenshot as `task2_jenkins_maven.png`** — reopen **Tools** and show the saved Maven installation name and version.

Open **Manage Jenkins → Plugins** (called *Manage Plugins* in the example). Open **Available plugins**, search for `NodeJS`, select the NodeJS plugin, and choose **Install**. Wait for installation to finish. If the plugin is already installed, find it under **Installed plugins**.

**Screenshot as `task2_jenkins_nodejs_plugin.png`** — show the NodeJS plugin under **Installed plugins**.

Return to **Manage Jenkins → Tools**. Under **NodeJS installations**, select **Add NodeJS**. Enter `my-nodejs` as the name, keep **Install automatically** selected, choose an available Node.js 26.x release under **Install from nodejs.org**, and select **Save**.

**Screenshot as `task2_jenkins_nodejs_tool.png`** — reopen **Tools** and show the saved NodeJS installation name and version.

Jenkins installs a configured tool when a job first uses it.

### Install Directly on the Server

From your assigned Ubuntu server, open a root shell inside the running Jenkins container:

```bash
docker exec -u 0 -it jenkins bash
```

Run the remaining commands inside that container. Update the package index and install curl:

```bash
apt update && apt install -y curl
```

Download the NodeSource setup script for Node.js 26:

```bash
curl -fsSL https://deb.nodesource.com/setup_26.x \
  -o nodesource_setup.sh
```

Run the script to add the NodeSource package repository:

```bash
bash nodesource_setup.sh
```

Install Node.js:

```bash
apt install -y nodejs
```

Check both versions inside the container:

```bash
node --version
npm --version
```

**Screenshot as `task2_nodejs_versions.png`** — show both commands and their version output in one terminal screenshot. `node --version` should report `v26.x.x`.

Type `exit` to return to your Ubuntu shell. This installation is available inside the running Jenkins container. If you recreate that container from the original Jenkins image, repeat the command-line installation.

**Screenshots required:** `task2_jenkins_maven.png`, `task2_jenkins_nodejs_plugin.png`, `task2_jenkins_nodejs_tool.png`, `task2_nodejs_versions.png`

---

## Task 3: Create and Chain Freestyle Jobs

Use the Jenkins instance from Tasks 1 and 2. The shell steps below use the Node.js and npm installation inside the Jenkins container. The build numbers, versions, and installation paths in your console may differ from the examples.

### Create and Run 1st-Job

1. From the Jenkins dashboard, select **New Item**, enter `1st-Job`, choose **Freestyle project**, and select **OK**.
2. In **Build Steps**, select **Add build step → Invoke top-level Maven targets**.
3. In **Maven Version**, select `maven-3`, the installation you named in Task 2. In **Goals**, enter `--version`, then select **Save**.
4. On the 1st-Job page, select **Build Now**.
5. Under **Builds**, open the menu beside the latest build and select **Console Output**.
6. Find the Apache Maven version, the Maven home path, and `Finished: SUCCESS`.

**Screenshot as `task3_maven_console.png`** — show the Maven version, Maven home path, and successful build in the console.

7. Return to 1st-Job and select **Configure**.
8. Keep the Maven step. Under **Build Steps**, select **Add build step → Execute shell**.
9. Enter the following in **Command**, then select **Save**:

```bash
npm --version
```

10. Select **Build Now** again and open **Console Output** for the new build.
11. Check that the build prints the Maven information first, then the npm version, and finishes successfully.

**Screenshot as `task3_npm_console.png`** — show the `npm --version` command, its output, and `Finished: SUCCESS` in the latest build log.

### Create and Trigger 2nd-Job

1. From the dashboard, select **New Item**, enter `2nd-Job`, choose **Freestyle project**, and select **OK**.
2. Under **Build Steps**, select **Add build step → Execute shell**. Enter this command in **Command**:

```bash
nodejs --version
```

3. Select **Save**. Leave 2nd-Job unbuilt so that its first run is triggered by 1st-Job.
4. Open 1st-Job and select **Configure**. In **Post-build Actions**, select **Add post-build action → Build other projects**.
5. In **Projects to build**, select `2nd-Job`. Choose **Trigger only if build is stable** and select **Save**.

**Screenshot as `task3_downstream_trigger.png`** — show the 2nd-Job selection and the **Trigger only if build is stable** setting.

6. Return to the dashboard, open the menu beside 1st-Job, and choose **Build Now**.
7. Wait for 1st-Job to succeed. Jenkins then queues and runs 2nd-Job automatically. Check the dashboard for the results of both jobs.
8. Open the latest build of 2nd-Job and select **Console Output**. Find `Started by upstream project "1st-Job"`, the Node.js version, and `Finished: SUCCESS`.

If the console says `nodejs: not found`, change the shell command in 2nd-Job to `node --version`, the command you verified in Task 2. Save it, then run **Build Now** on 1st-Job again.

**Screenshot as `task3_nodejs_console.png`** — show the upstream 1st-Job message, the Node.js version, and the successful result in the same console.

**Screenshots required:** `task3_maven_console.png`, `task3_npm_console.png`, `task3_downstream_trigger.png`, `task3_nodejs_console.png`

---

## Task 4: Check Out a Git Repository in Jenkins

### Configure and Run Pull-Repo

From the Jenkins dashboard, select **New Item**, enter `Pull-Repo`, choose **Freestyle project**, and select **OK**.

Under **Source Code Management**, select **Git** and enter this **Repository URL**:

```
https://github.com/WaqasSaleem47/java-maven-app.git
```

Leave **Credentials** set to `- none -` for this public repository.

**Only if you use your own private repository:** enter its HTTPS clone URL instead. Under **Credentials**, select **Add → Jenkins** and fill in the form:

| Field | Value |
|---|---|
| Kind | Username with password |
| Scope | Global, as shown |
| Username | Your GitHub username |
| Password | A GitHub personal access token with read access to that repository's contents |
| ID | `Java-Maven-Repo-credentials` |
| Description | `Java-Maven-Repo-credentials` |

Select **Add**, then choose the saved entry from **Credentials**. Keep the token out of screenshots and your submission.

Under **Branches to build**, confirm that **Branch Specifier** is `*/main`. `main` is the sample repository's default branch. If Jenkins shows a different value, enter `*/main`. If you chose your own repository, use its default branch instead. Leave **Build Steps** empty, then select **Save**.

**Screenshot as `task4_pull_repo_git_config.png`** — show the repository URL and Branch Specifier. Keep the credential form closed.

On the Pull-Repo page, select **Build Now**. Open **Console Output** for the build. Look for the clone or fetch messages, the checkout of the selected branch, and `Finished: SUCCESS`.

**Screenshot as `task4_pull_repo_console.png`** — show the Git fetch or clone, the branch checkout, and the successful build result.

### Inspect the Job Files and Workspace

From your Ubuntu terminal, open a shell inside the running Jenkins container:

```bash
docker exec -it jenkins bash
```

Inside the container, list the Jenkins home, the Pull-Repo job directory, and its first build's files:

```bash
ls /var/jenkins_home
ls /var/jenkins_home/jobs/
ls /var/jenkins_home/jobs/Pull-Repo/
ls /var/jenkins_home/jobs/Pull-Repo/builds/
ls /var/jenkins_home/jobs/Pull-Repo/builds/1/
```

The `jobs/Pull-Repo/` directory holds the job configuration and its `builds/` directory holds the build records. If your completed build number differs, use that number in the last path.

**Screenshot as `task4_pull_repo_build_files.png`** — show the Pull-Repo job folder, the build number under `builds/`, and the contents of that numbered directory.

Still inside the container, list the workspace directories and view the files Jenkins checked out:

```bash
ls /var/jenkins_home/workspace/
ls /var/jenkins_home/workspace/Pull-Repo/
ls /var/jenkins_home/workspace/Pull-Repo@tmp
```

Look for `pom.xml` in `Pull-Repo/` when using the sample repository. `Pull-Repo@tmp`, when present, holds temporary files used by Jenkins. The checked-out project files are in `Pull-Repo/`.

**Screenshot as `task4_pull_repo_workspace.png`** — show the Pull-Repo workspace and its checked-out files. The `@tmp` folder is optional.

**Screenshots required:** `task4_pull_repo_git_config.png`, `task4_pull_repo_console.png`, `task4_pull_repo_build_files.png`, `task4_pull_repo_workspace.png`

---

## Task 5: Run a Script and Build with Maven

Use the Pull-Repo Freestyle job from Task 4, the Maven installation from Task 2, and Node.js and npm installed in the Jenkins container.

### Run the Repository Script

Open the `jenkins-jobs` branch of the sample repository. Find and open `freestyle-build.sh`. The script prints the npm version.

In Jenkins, open **Pull-Repo → Configure → Source Code Management**. Use `https://github.com/WaqasSaleem47/java-maven-app.git` as the Repository URL. Leave **Credentials** at `- none -` for this public repository. Under **Branches to build**, set **Branch Specifier** to `*/jenkins-jobs`.

Under **Build Steps**, select **Add build step → Execute shell**. Enter these commands and select **Save**:

```bash
chmod +x freestyle-build.sh
./freestyle-build.sh
```

Select **Build Now**. Open **Console Output** for the latest build. Confirm that Jenkins checked out `jenkins-jobs`, ran `freestyle-build.sh`, printed the npm version, and finished successfully.

**Screenshot as `task5_freestyle_script_console.png`** — show the branch checkout, script commands, npm version, and `Finished: SUCCESS`.

### Run the Maven Tests

Return to Pull-Repo and select **Configure**. Keep the shell step. Under **Build Steps**, choose **Add build step → Invoke top-level Maven targets**.

Select the `maven-3` installation from Task 2 in **Maven Version**. Set **Goals** to `test`, then select **Save**.

Select **Build Now** and open the new **Console Output**. Maven runs `AppTest.java`, which checks that the application status is OK. Look for the test result, zero failures and errors, and `BUILD SUCCESS`.

**Screenshot as `task5_maven_test_console.png`** — show the AppTest result and the successful Maven test run.

### Package the Application and Find the JAR

Open **Configure** again. Add another **Invoke top-level Maven targets** step after the test step. Select the same Maven installation, set **Goals** to `package`, and select **Save**.

Select **Build Now**. In **Console Output**, find the package invocation, the JAR path in `target/`, and `BUILD SUCCESS`. The package phase also runs the earlier Maven test phase.

**Screenshot as `task5_maven_package_console.png`** — show Maven packaging the application, the JAR filename, and `BUILD SUCCESS`.

On the Ubuntu host, open the Jenkins container shell if it is not already open:

```bash
docker exec -it jenkins bash
```

Inside the container, locate the target directory and list its contents:

```bash
ls /var/jenkins_home/workspace/Pull-Repo/
ls /var/jenkins_home/workspace/Pull-Repo/target
```

You should see `java-maven-app-1.1.0-SNAPSHOT.jar` in the output.

**Screenshot as `task5_maven_jar.png`** — show both directory listings and the JAR created by your Maven build.

**Screenshots required:** `task5_freestyle_script_console.png`, `task5_maven_test_console.png`, `task5_maven_package_console.png`, `task5_maven_jar.png`

---

## Task 6: Build and Push a Docker Image from Jenkins

### Connect Jenkins to the Host Docker Engine

Use your assigned, isolated Ubuntu lab server with Docker Engine running and host port 8080 available. The mounted socket gives Jenkins jobs control of the host's Docker daemon.

On the Ubuntu host, stop and remove the existing Jenkins container. The `jenkins_home` volume keeps the jobs, settings, and workspaces.

```bash
docker stop jenkins
docker rm jenkins
```

Find the Docker CLI on Ubuntu:

```bash
which docker
```

Start Jenkins with the Docker socket and the Docker CLI mounted:

```bash
docker run -d --name jenkins \
  -p 8000:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(which docker):/usr/bin/docker:ro" \
  --restart unless-stopped \
  jenkins/jenkins:lts
```

Open Jenkins at `http://<server-ip>:8000` and sign in with your existing account.

Open a shell as the normal Jenkins user:

```bash
docker exec -it jenkins bash
```

Try pulling Redis:

```bash
docker pull redis
```

The pull normally reports `permission denied`. Exit back to the Ubuntu shell:

```bash
exit
```

Open a shell as root inside the same Jenkins container:

```bash
docker exec -u 0 -it jenkins bash
```

For this isolated lab only, temporarily change the socket permissions and exit. The socket is shared with the host, so this gives all local users Docker access until the original permissions are restored.

```bash
chmod 666 /var/run/docker.sock
exit
```

Open a normal Jenkins shell again:

```bash
docker exec -it jenkins bash
```

Pull Redis again and verify the image:

```bash
docker pull redis
docker images | grep redis
```

**Screenshot as `task6_redis_image.png`** — show the successful Redis pull and the `redis:latest` image in the listing.

### Build the Image in Pull-Repo

In Jenkins, open **Pull-Repo → Configure**. Keep the Maven test and package steps. Remove the shell step from Task 5 that ran `freestyle-build.sh`; the Node.js installation in the removed container is no longer available.

Below the Maven package step, select **Add build step → Execute shell**. The repository's Dockerfile copies the JAR from `target/`, so keep packaging before the Docker build. Enter this command and select **Save**:

```bash
docker build -t java-maven-app:1.0 .
```

Select **Build Now**. Open **Console Output** for the latest build. Scroll to the end and confirm Docker tagged the image as `java-maven-app:1.0` and Jenkins finished successfully.

**Screenshot as `task6_docker_build_console.png`** — show the tagged image and `Finished: SUCCESS` in the build log.

Inside the Jenkins container shell, list the built image:

```bash
docker images | grep java-maven-app
```

**Screenshot as `task6_java_maven_image.png`** — show the `java-maven-app` repository and `1.0` tag.

### Create the Docker Hub Repository

Sign in to Docker Hub and open **My Hub → Repositories**. Select **Create repository**. Choose your own Docker Hub username as the namespace, name the repository `java-maven-app`, select **Public**, and choose **Create**.

### Bind Docker Hub Credentials and Push the Image

In **Pull-Repo → Configure → Environment** (called *Build Environment* in the example), check **Use secret text(s) or file(s)**. Under **Bindings**, select **Add → Username and password (separated)**.

Set **Username Variable** to `USERNAME` and **Password Variable** to `PASSWORD`. Under **Specific credentials**, select your Docker Hub credential. If it is missing, use **Add → Jenkins** and create a *Username with password* credential with your Docker Hub username and a Docker Hub access token with **Read & Write** permissions. Use the token in the Password field. Keep the token out of screenshots and the shell command.

Replace the Docker **Execute shell** command with these commands. Replace `<docker-username>` in both image names with your Docker Hub username before running the commands. Jenkins provides `$USERNAME` and `$PASSWORD` from the credential binding.

```bash
docker build -t <docker-username>/java-maven-app:1.0 .
echo $PASSWORD | docker login -u $USERNAME --password-stdin
docker push <docker-username>/java-maven-app:1.0
```

Select **Save**, then **Build Now**. Once the push succeeds, open `java-maven-app` in your Docker Hub namespace and select **Tags**. Confirm that tag `1.0` appears.

**Screenshot as `task6_dockerhub_tag.png`** — show your Docker Hub `java-maven-app` repository and its `1.0` tag.

**Screenshots required:** `task6_redis_image.png`, `task6_docker_build_console.png`, `task6_java_maven_image.png`, `task6_dockerhub_tag.png`

---

## Task 7: Push the Docker Image to Nexus Repository

Use the Nexus instance from Lab 06. Replace `NEXUS_HOST` in the setup and `<NEXUS_URL>` in the Jenkins commands with your assigned Ubuntu server's IP address. Port 8006 is for the Nexus web interface; port 8007 is for Docker commands.

### Start Nexus and Configure Docker

If the `nexus` container is already running, reuse it. If it exists but is stopped, run:

```bash
docker start nexus
```

If the container was deleted, recreate it on Ubuntu:

```bash
docker run -d \
  --name nexus \
  --restart unless-stopped \
  -p 8006:8081 \
  -p 8007:8007 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3:latest
```

Wait for Nexus to open at `http://NEXUS_HOST:8006`. If this is a fresh Nexus instance, finish the initial setup in Lab 06, Task 1.

If the `docker-hosted` repository does not exist, follow Lab 06, Task 6 to create it. Check that it is online and its HTTP connector is 8007. In Nexus settings, open **Realms** and make sure **Docker Bearer Token Realm** is active.

On the Ubuntu host, configure Docker to allow HTTP for your lab registry:

```bash
sudo mkdir -p /etc/docker
sudo nano /etc/docker/daemon.json
```

Add the entry below using your Ubuntu server's IP address. If the file already contains settings, keep them and add the endpoint to the existing `insecure-registries` list, or add that key if it is missing. Use this HTTP registry only on the lab network.

```json
{
  "insecure-registries": [
    "NEXUS_HOST:8007"
  ]
}
```

Save the file and reload Docker:

```bash
sudo systemctl reload docker
```

### Bind Nexus Credentials and Push from Jenkins

Open **Pull-Repo → Configure → Environment** (*Build Environment*). Keep the Docker Hub binding from Task 6. Under **Use secret text(s) or file(s) → Bindings**, select **Add → Username and password (separated)** again.

Set **Username Variable** to `NEXUS_USERNAME` and **Password Variable** to `NEXUS_PASSWORD`. Under **Specific credentials**, select your Nexus credential. If it is missing, choose **Add → Jenkins** and save a *Username with password* credential for your Nexus account with permission to push to `docker-hosted`.

In **Execute shell**, add the `java-maven-app:1.0` tag to the existing build so it gives both names to the same image. After the Docker Hub push, add the Nexus tag, login, and push commands as shown below. Replace `<docker-username>` with your Docker Hub username and `<NEXUS_URL>` with the same Ubuntu IP used in `daemon.json`. Enter the IP without `http://` or a port.

```bash
docker build -t <docker-username>/java-maven-app:1.0 -t java-maven-app:1.0 .
echo $PASSWORD | docker login -u $USERNAME --password-stdin
docker push <docker-username>/java-maven-app:1.0

docker tag java-maven-app:1.0 <NEXUS_URL>:8007/java-maven-app:1.0
echo $NEXUS_PASSWORD | docker login -u $NEXUS_USERNAME --password-stdin <NEXUS_URL>:8007
docker push <NEXUS_URL>:8007/java-maven-app:1.0
```

Select **Save** and then **Build Now**. In **Console Output**, check that the push to port 8007 completed and Jenkins shows `Finished: SUCCESS`.

**Screenshot as `task7_nexus_push_console.png`** — show the successful Nexus push for `java-maven-app:1.0` and the final build result.

Open `http://NEXUS_HOST:8006`. In **Browse → docker-hosted**, expand **v2 → java-maven-app → tags → 1.0**. The reference shows the `my-app` example; look for `java-maven-app` in your repository.

**Screenshot as `task7_nexus_image_tag.png`** — show the `java-maven-app` image and its `1.0` tag in Nexus.

**Screenshots required:** `task7_nexus_push_console.png`, `task7_nexus_image_tag.png`

---

## Summary

You started Jenkins in Docker, verified that its home directory uses a named volume, and completed setup with the suggested plugins and a new administrator. You explored the management pages and available job types, configured Maven and Node.js in Jenkins, and verified Node.js and npm in the container. Then you created Freestyle jobs, checked their console output, and confirmed that 1st-Job automatically triggered 2nd-Job after a successful build. You also checked out a Git repository in Pull-Repo and inspected its Jenkins build files and workspace. Then you ran a script from the `jenkins-jobs` branch, tested the Java application, and found the JAR Maven packaged. Finally, you gave Jenkins access to the host Docker engine, built an image from the JAR, and pushed tag `1.0` to Docker Hub and Nexus.

## Final Submission Checklist

- [ ] Jenkins opened on port 8000 in Task 1 and opens on port 8080 after Task 6.
- [ ] I found the same initial password through the container and the `jenkins_home` volume.
- [ ] The suggested plugins are installed, and I can open the dashboard with my administrator account.
- [ ] I found the management settings and all four required item types.
- [ ] I saved the Maven and Node.js tool configurations, installed the NodeJS plugin, and checked Node.js and npm inside the container.
- [ ] I verified the Maven and npm versions in 1st-Job and confirmed that the automatically triggered 2nd-Job printed its Node.js version.
- [ ] Pull-Repo checked out the configured branch, and I located its build files and repository workspace inside the Jenkins container.
- [ ] The `jenkins-jobs` script printed the npm version, the Maven tests passed, and I found the packaged JAR in `Pull-Repo/target/`.
- [ ] Jenkins pulled Redis, built `java-maven-app:1.0`, and pushed tag `1.0` to my Docker Hub repository.
- [ ] The Pull-Repo job pushed `java-maven-app:1.0` to Nexus, and I found the tag in `docker-hosted`.
- [ ] All 25 screenshots use the exact filenames in `Labs/Lab12/screenshots/`, with no password values in view.
- [ ] `Lab12_Solution.pdf` contains my identity, captions, and the required evidence in step order.
- [ ] My `Labs/Lab12` directory is visible in my DevOps repository on GitHub.

## Submission

Save the PDF as `Labs/Lab12/Lab12_Solution.pdf`. Include your full name, registration number, and GitHub username. Add a short caption below each screenshot and keep the original screenshots in `Labs/Lab12/screenshots/`.

If your student repository ignores PDFs, stage the solution file with:

```bash
git add -f Labs/Lab12/Lab12_Solution.pdf
```

Submit the URL of your own `DevOps/Labs/Lab12` directory.

## Official References

- Jenkins: Install Jenkins with Docker and complete the setup wizard
- Jenkins: Manage Jenkins
- Jenkins: Manage tools
- Apache Maven: Build lifecycle
- Jenkins: Trigger downstream jobs with BuildTrigger
- Node.js: Command-line options
- Jenkins: Manage plugins
- Jenkins: Git plugin
- Jenkins: Default job and build record locations
- GitHub: Manage personal access tokens
- Jenkins: NodeJS plugin
- NodeSource: Node.js distributions
- Docker CLI: Inspect a volume
- Docker: Publish a container port
- Docker: Docker daemon access and security
- Jenkins: Credentials Binding plugin
- Docker Hub: Create a repository
- Docker: Sign in with `--password-stdin`
- Sonatype: Docker authentication and the Docker Bearer Token Realm
- Docker: Configure an insecure registry
