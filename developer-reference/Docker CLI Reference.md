---
theme: default
version: 1.0
tags: [docker, cli, containers, reference]
plugins: [com.thoughtasylum.collapse]
---

# Docker CLI Reference

Runtime commands for working with images, containers, networks, and volumes.

---

## Images

| Command                                        | Does                                                                     |
| :--------------------------------------------- | :----------------------------------------------------------------------- |
| `docker images`                                | List locally stored images                                               |
| `docker pull IMAGE[:TAG]`                      | Download an image from a registry (defaults to Docker Hub, `latest` tag) |
| `docker build -t NAME:TAG .`                   | Build an image from a `Dockerfile` in the current directory              |
| `docker build -f path/to/Dockerfile -t NAME .` | Build from a Dockerfile at a non-default path                            |
| `docker tag SRC NEW_NAME:TAG`                  | Add another tag to an existing image                                     |
| `docker push NAME:TAG`                         | Upload an image to a registry                                            |
| `docker rmi IMAGE`                             | Remove an image (fails if a container still uses it)                     |
| `docker image prune`                           | Remove dangling (untagged) images                                        |
| `docker image prune -a`                        | Remove all unused images, not just dangling ones                         |
| `docker history IMAGE`                         | Show the layer history of an image                                       |
| `docker inspect IMAGE`                         | Full JSON metadata for an image                                          |

## Containers — lifecycle

| Command                              | Does                                                                  |
| :----------------------------------- | :-------------------------------------------------------------------- |
| `docker run IMAGE`                   | Create and start a new container, foreground, from an image           |
| `docker run -d IMAGE`                | Run detached (background), printing the container ID                  |
| `docker run -it IMAGE sh`            | Interactive session with a pseudo-TTY (shells, REPLs)                 |
| `docker run --rm IMAGE`              | Auto-remove the container when it exits                               |
| `docker run --name NAME IMAGE`       | Give the container a fixed name instead of a random one               |
| `docker run -p HOST:CONTAINER IMAGE` | Publish a container port to the host                                  |
| `docker run -v HOST:CONTAINER IMAGE` | Bind-mount a host path (or named volume) into the container           |
| `docker run -e KEY=VALUE IMAGE`      | Set an environment variable                                           |
| `docker ps`                          | List running containers                                               |
| `docker ps -a`                       | List all containers, including stopped ones                           |
| `docker start NAME`                  | Start a stopped container                                             |
| `docker stop NAME`                   | Stop a running container (SIGTERM, then SIGKILL after a grace period) |
| `docker restart NAME`                | Stop then start                                                       |
| `docker rm NAME`                     | Remove a stopped container                                            |
| `docker rm -f NAME`                  | Force-remove, stopping it first if running                            |
| `docker container prune`             | Remove all stopped containers                                         |

## Containers — inspecting & interacting

| Command                        | Does                                                 |
|:-------------------------------|:-----------------------------------------------------|
| `docker exec -it NAME sh`      | Open a shell in an already-running container         |
| `docker exec NAME CMD`         | Run a one-off command in a running container         |
| `docker logs NAME`             | Show a container's stdout/stderr                     |
| `docker logs -f NAME`          | Follow (tail) logs live                              |
| `docker logs --tail 100 NAME`  | Show only the last 100 lines                         |
| `docker inspect NAME`          | Full JSON metadata (mounts, network, env, ...)       |
| `docker stats`                 | Live CPU/memory/network usage for running containers |
| `docker top NAME`              | Processes running inside a container                 |
| `docker cp NAME:/path ./local` | Copy a file out of a container (or reverse)          |
| `docker diff NAME`             | Files changed since the container was created        |

{collapse label="docker run — full flag cheatsheet"}

| Flag                                     | Effect                                                                          |
| :--------------------------------------- | :------------------------------------------------------------------------------ |
| `-d, --detach`                           | Run in background, print container ID                                           |
| `-it`                                    | Interactive + allocate a TTY (shorthand for -i -t)                              |
| `--rm`                                   | Remove container automatically on exit                                          |
| `--name NAME`                            | Assign a name instead of a random one                                           |
| `-p HOST:CONTAINER`                      | Publish a port (repeatable)                                                     |
| `-P`                                     | Publish all exposed ports to random host ports                                  |
| `-v HOST:CONTAINER`                      | Bind mount (repeatable); use a volume name instead of a path for a named volume |
| `--mount type=volume,src=NAME,dst=/path` | Long-form, more explicit equivalent of -v                                       |
| `-e KEY=VALUE`                           | Set an environment variable (repeatable)                                        |
| `--env-file .env`                        | Load environment variables from a file                                          |
| `--network NAME`                         | Attach to a specific network instead of the default bridge                      |
| `-w /path`                               | Set the working directory inside the container                                  |
| `--entrypoint CMD`                       | Override the image's ENTRYPOINT                                                 |
| `--restart policy`                       | none \| on-failure[:max-retries] \| always \| unless-stopped                    |
| `--memory 512m`                          | Hard memory limit                                                               |
| `--cpus 1.5`                             | CPU limit (fractional cores)                                                    |
| `-u UID:GID`                             | Run as a specific user instead of the image default                             |

{/collapse}

## Networks

| Command                                       | Does                                          |
| :-------------------------------------------- | :-------------------------------------------- |
| `docker network ls`                           | List networks                                 |
| `docker network create NAME`                  | Create a user-defined bridge network          |
| `docker network inspect NAME`                 | Show connected containers, subnet, gateway    |
| `docker network connect NETWORK CONTAINER`    | Attach a running container to another network |
| `docker network disconnect NETWORK CONTAINER` | Detach a container from a network             |
| `docker network rm NAME`                      | Remove a network (must be unused)             |
| `docker network prune`                        | Remove all unused networks                    |

Containers on the same user-defined network can reach each other by container name as a hostname — the default `bridge` network does not offer this, which is the main reason to create one.

## Volumes

| Command                      | Does                                                             |
|:-----------------------------|:-----------------------------------------------------------------|
| `docker volume ls`           | List named volumes                                               |
| `docker volume create NAME`  | Create a named volume                                            |
| `docker volume inspect NAME` | Show mount point and driver details                              |
| `docker volume rm NAME`      | Remove a volume (must be unused)                                 |
| `docker volume prune`        | Remove unused anonymous volumes (add `-a` to include named ones) |

## Compose basics

Compose commands assume a `compose.yaml` (or `docker-compose.yaml`) in the current directory.

| Command                          | Does                                                  |
| :------------------------------- | :---------------------------------------------------- |
| `docker compose up`              | Create and start all services, foreground             |
| `docker compose up -d`           | Same, detached                                        |
| `docker compose up --build`      | Rebuild images before starting                        |
| `docker compose down`            | Stop and remove containers, networks (keeps volumes)  |
| `docker compose down -v`         | Same, and also remove named volumes                   |
| `docker compose ps`              | List this project's containers                        |
| `docker compose logs -f`         | Follow logs across all services                       |
| `docker compose exec SERVICE sh` | Shell into a running service's container              |
| `docker compose build`           | Build (or rebuild) images without starting containers |
| `docker compose restart SERVICE` | Restart a single service                              |
| `docker compose stop`            | Stop containers without removing them                 |

## Cleaning up everything unused

```sh
docker system prune          # stopped containers, unused networks, dangling images, build cache
docker system prune -a       # also removes all unused images, not just dangling ones
docker system df             # disk usage breakdown by images/containers/volumes/cache
```
