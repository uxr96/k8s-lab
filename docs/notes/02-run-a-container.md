# Lesson 2: Run a container with Docker

_Date: 2026-11-23_

## Goal

Run containers by hand with plain Docker before Kubernetes does it for me.

## Concepts

- **Image vs container.** An image is the packaged, read-only template (the
  *recipe*). A container is a running instance of an image (the *meal*). One image
  can start many containers.
- **Pulling.** If an image isn't stored locally, Docker downloads it from a registry
  (Docker Hub by default) first.
- **Port mapping.** A container has its own network. `-p 8080:80` means "traffic to
  port 8080 on my PC goes to port 80 inside the container", which is where nginx
  listens. That's why the browser used `localhost:8080`.
- **Detached mode.** `-d` runs the container in the background instead of
  attaching the terminal to it.
- **A container lives as long as its main process.** hello-world prints a message
  and exits, so its container stops right away. nginx keeps running because its
  main process is a server that never finishes on its own.

## Commands I worked out

| Command | What it does |
|---|---|
| `docker run hello-world` | Pulls the test image if needed, runs it, prints a message, exits. |
| `docker run -d -p 8080:80 nginx` | Runs nginx in the background, published on localhost:8080. |
| `docker ps` / `docker ps -a` | Lists running containers / all containers, including stopped ones. |
| `docker stop <name>` | Stops a container (it still exists, just isn't running). |
| `docker rm <name>` | Deletes a stopped container. |

## Gotchas

- **Stop ≠ remove.** A stopped container still exists and keeps its filesystem
  until you `rm` it. This comes back in Lesson 4.
