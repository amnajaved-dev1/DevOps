# Lab 9: Docker Volumes and Data Persistence

**Repository:** DevOps  
**Directory:** `Labs/Lab09`  
**Environment:** Ubuntu server with Docker

## Overview

This lab demonstrates how Docker volumes keep data after containers stop or are removed: a `VOLUME` declared in a Dockerfile, anonymous and named volumes, a bind mount, and MongoDB data persistence.

## Directory Structure

```
Lab09/
├── README.md
├── Lab9_Solution.pdf
├── task1/
│   └── Dockerfile
└── screenshots/
```

## Task 1 Dockerfile

```dockerfile
FROM ubuntu
VOLUME ["/myvolume1"]
CMD ["/bin/bash"]
```

## Volume Types Used

| Type | Task | Example |
|---|---|---|
| Dockerfile `VOLUME` (anonymous) | 1 | `/myvolume1` shared with `--volumes-from container1` |
| Anonymous volume | 2 | `-v /data` shared with `--volumes-from anonymous` |
| Bind mount | 3 | `-v ~/host:/data` |
| Named volume | 4 | `shared-data:/data` |
| Named volume (MongoDB) | 5 | `mongo-data:/data/db` |

## Task 1: Share a Docker Volume Between Containers

An image declares VOLUME ["/myvolume1"]. container1 writes myfile to the volume, and container2 reads it with --volumes-from after container1 has stopped.

**Commands**

```bash
docker build -t volume-demo .
docker run -it --name container1 volume-demo /bin/bash
docker inspect container1 --format '{{json .Mounts}}'
docker run -it --name container2 --volumes-from container1 ubuntu /bin/bash
```

**Build of volume-demo**

![Build of volume-demo](screenshots/task1_image_build.png)

**container1 writes Data to /myvolume1/myfile**

![container1 writes Data to /myvolume1/myfile](screenshots/task1_container1_write.png)

**Mounts of container1 (Type volume, Destination /myvolume1)**

![Mounts of container1 (Type volume, Destination /myvolume1)](screenshots/task1_volume_inspect.png)

**container2 reads Data via --volumes-from container1**

![container2 reads Data via --volumes-from container1](screenshots/task1_container2_read.png)

## Task 2: Create and Reuse an Anonymous Volume

An anonymous volume is created with -v /data, written to in container anonymous and read from container3.

**Commands**

```bash
docker run -it --name anonymous -v /data --privileged ubuntu /bin/bash
docker run -it --name container3 --volumes-from anonymous ubuntu /bin/bash
```

**Anonymous volume shared with container3**

![Anonymous volume shared with container3](screenshots/task2_anonymous_volume.png)

## Task 3: Share Host Files with a Bind Mount

The host directory ~/host is mounted at /data in container hc. A file written in the container appears on the host.

**Commands**

```bash
mkdir -p ~/host
docker run -it --name hc -v ~/host:/data --privileged ubuntu /bin/bash
ls ~/host
cat ~/host/test.txt
```

**Bind mount: test.txt visible on the host**

![Bind mount: test.txt visible on the host](screenshots/task3_bind_mount.png)

## Task 4: Share Data Using a Named Volume

The named volume shared-data keeps message.txt after the first --rm container is removed.

**Commands**

```bash
docker volume create shared-data
docker run --rm -v shared-data:/data ubuntu sh -c 'echo hello > /data/message.txt'
docker run --rm -v shared-data:/data ubuntu cat /data/message.txt
```

**Named volume shared-data**

![Named volume shared-data](screenshots/task4_named_volume.png)

## Task 5: Persist MongoDB Data Across Containers

A document inserted into MongoDB is still returned by a replacement container that uses the same mongo-data volume.

**Commands**

```bash
docker run -d --name mongodb -v mongo-data:/data/db -p 27017:27017 mongo
docker exec mongodb mongosh --quiet --eval 'db.demo.insertOne({course:"Docker"})'
docker rm -f mongodb
docker run -d --name mongodb-new -v mongo-data:/data/db mongo
docker exec mongodb-new mongosh --quiet --eval 'db.demo.find().toArray()'
```

**Document inserted into MongoDB**

![Document inserted into MongoDB](screenshots/task5_mongodb_insert.png)

**Document returned by mongodb-new**

![Document returned by mongodb-new](screenshots/task5_mongodb_persistence.png)

## Task 6: Inspect and Clean Up Docker Volumes

The stored files of both named volumes were inspected, dependent containers were checked, and unused volumes were removed and pruned.

**Commands**

```bash
sudo ls /var/lib/docker/volumes
docker volume inspect shared-data
sudo ls /var/lib/docker/volumes/shared-data/_data
docker volume inspect mongo-data
sudo ls /var/lib/docker/volumes/mongo-data/_data
docker ps -a --filter volume=shared-data
docker volume rm shared-data
docker volume ls --filter dangling=true
docker volume prune
```

**shared-data mount point and message.txt**

![shared-data mount point and message.txt](screenshots/task6_shared_data_inspect.png)

**mongo-data mount point and MongoDB files**

![mongo-data mount point and MongoDB files](screenshots/task6_mongo_data_inspect.png)

**Container check and removal of shared-data**

![Container check and removal of shared-data](screenshots/task6_volume_remove.png)

**docker volume prune prompt and result**

![docker volume prune prompt and result](screenshots/task6_volume_prune.png)

## Key Takeaways

- `--volumes-from` lets a new container reuse a volume from a stopped container.
- A bind mount shares a host directory directly with a container.
- Named volumes outlive `--rm` and removed containers, so MongoDB data survives container replacement.
- Volume data lives under `/var/lib/docker/volumes/<name>/_data`.
- `docker volume rm` removes a named volume once no container uses it; `docker volume prune` removes unused volumes.

## Submission Checklist

- [x] `task1/Dockerfile` declares `VOLUME ["/myvolume1"]`
- [x] Tasks 1-6 completed
- [x] All 13 screenshots in `screenshots/` with exact filenames
- [x] `Lab9_Solution.pdf` with captions in task order
