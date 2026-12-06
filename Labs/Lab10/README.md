# Lab 10: Build and Manage Multi-Container Applications with Docker Compose

- **Name:** Amna Javed
- **Registration Number:** 23-BCS-009
- **GitHub Username:** amnajaved-dev1
- **Environment:** Assigned Ubuntu server (Docker Compose v2.22.0 or later)

## Objective

Use Docker Compose to run multi-container applications: Ubuntu with NGINX, Flask (built, watched, and backed by Redis), a split Compose project using `include`, WordPress with MariaDB, and a Node.js profile app with MongoDB and Mongo Express.

## Directory Structure

```
Labs/Lab10/
├── README.md
├── Lab10_Solution.pdf
├── Task1/  compose.yaml
├── Task2/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task3/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task4/  app.py, requirements.txt, Dockerfile, compose.yaml
├── Task5/  app.py, requirements.txt, Dockerfile, infra.yaml, compose.yaml
├── Task6/  compose.yaml
└── screenshots/
            ├── task1_compose_yaml.png
            ├── task1_compose_ps.png
            ├── task1_nginx_curl.png
            ├── task1_nginx_ping.png
            ├── task1_nginx_webpage.png
            ├── task2_compose_ps.png
            ├── task2_flask_webpage.png
            ├── task2_compose_down.png
            ├── task3_compose_watch.png
            ├── task3_flask_updated_page.png
            ├── task4_compose_ps.png
            ├── task4_counter_first_visit.png
            ├── task4_counter_after_refresh.png
            ├── task4_compose_down.png
            ├── task5_compose_files.png
            ├── task5_counter_page.png
            ├── task5_compose_down.png
            ├── task6_compose_ps.png
            ├── task6_wordpress_dashboard.png
            ├── task6_compose_down_volumes.png
            ├── task7_mongo_express_webpage.png
            ├── task7_profile_webpage.png
            ├── task7_compose_ps.png
            ├── task7_compose_logs.png
            └── task7_compose_down_volumes.png
```

Task 7 is cloned separately to `~/nodejs-app-staging` (staging branch of `WaqasSaleem97/nodejs-app`); its evidence is in `screenshots/`.

## Tasks Summary

| Task | What was done | Key commands | Port |
|------|---------------|--------------|------|
| 1 | Ubuntu (kept alive with `sleep infinity`) and NGINX; reached NGINX by name with `curl` and `ping` from Ubuntu | `docker compose up`, `docker compose ps`, `docker exec -it ubuntu_container /bin/bash` | 9000 |
| 2 | Built a Flask image from a Dockerfile and ran it | `docker compose up -d`, `docker compose ps`, `docker compose down` | 8000 |
| 3 | Compose Watch syncs `app.py` edits into `/code`; Flask debug reloader serves the new message | `docker compose up --watch` | 8000 |
| 4 | Flask + Redis visit counter (`redis:6379` on the Compose network) | `docker compose up -d`, `docker compose down` | 8000 |
| 5 | Redis defined in `infra.yaml` and loaded into `compose.yaml` with `include` | `docker compose up -d`, `docker compose down` | 8000 |
| 6 | WordPress with MariaDB, named volumes `db_data` and `wp_data` | `docker compose up -d`, `docker compose down -v` | 80 |
| 7 | Node.js app, MongoDB, and Mongo Express from the `staging` branch | `docker compose up -d --build`, `docker compose logs`, `docker compose down -v` | 3000, 8080, 27017 |

## Screenshots

All 25 screenshots are in `screenshots/` and also appear, in task order with captions, in `Lab10_Solution.pdf`.

| Task | Files |
|------|-------|
| 1 | `task1_compose_yaml.png`, `task1_compose_ps.png`, `task1_nginx_curl.png`, `task1_nginx_ping.png`, `task1_nginx_webpage.png` |
| 2 | `task2_compose_ps.png`, `task2_flask_webpage.png`, `task2_compose_down.png` |
| 3 | `task3_compose_watch.png`, `task3_flask_updated_page.png` |
| 4 | `task4_compose_ps.png`, `task4_counter_first_visit.png`, `task4_counter_after_refresh.png`, `task4_compose_down.png` |
| 5 | `task5_compose_files.png`, `task5_counter_page.png`, `task5_compose_down.png` |
| 6 | `task6_compose_ps.png`, `task6_wordpress_dashboard.png`, `task6_compose_down_volumes.png` |
| 7 | `task7_mongo_express_webpage.png`, `task7_profile_webpage.png`, `task7_compose_ps.png`, `task7_compose_logs.png`, `task7_compose_down_volumes.png` |

## Notes

- Flask debug mode is enabled in Tasks 2 to 5, so port 8000 was kept limited to the lab client.
- Ports 8000 (Tasks 2 to 5) were freed with `docker compose down` before each next task.
- The database passwords in Task 6 and the Mongo Express login in Task 7 are lab examples. The WordPress administrator password is not shown in any screenshot.
- `docker compose down -v` in Tasks 6 and 7 deletes the project's named volumes, including the site and database data.
