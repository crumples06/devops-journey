# Docker Compose

Written to be read cold. Read `fundamentals.md` and `dockerfile.md` first.
Facts marked **(tested)** were run with Docker Compose v5.8.1 on Docker 29.10.1 while writing these notes.

---

## 1. The problem and the idea

**The problem:** a real system is several containers (web servers, load balancer, database…). Starting each one with a long `docker run` command, plus its network, volumes and variables, is slow and easy to get wrong.

**Compose** lets me describe the whole set in one file, `docker-compose.yml`, and manage it with a few commands.

```
docker-compose.yml  ──docker compose up──▶  network + volumes + all containers, started
                    ◀─docker compose down──  all of it removed
```

Compose runs on **one host**. (Spreading containers over several machines is what Kubernetes is for, see `kubernetes/`.)

---

## 2. The file, annotated (Infra-Showcase)

```yaml
services:                      # each key below is a SERVICE = one container definition
  web1:                        # the service name
    build: .                   # build an image from the Dockerfile in this folder…
    expose:
      - 22                     # (documentation / container-to-container only, §6)
    networks:
      - ansible_net
    container_name: web1       # optional fixed Docker name (§4)

  control:
    image: python:3.11-slim    # …or use a ready-made image instead of building
    working_dir: /work         # folder the command starts in
    volumes:
      - ./control:/work        # bind mount: host folder ./control appears at /work (storage.md)
    stdin_open: true           # keep stdin open  }  together = `docker run -it`
    tty: true                  # give it a terminal}
    command: >                 # replaces the image's CMD (YAML ">" joins the lines)
      bash -c "apt-get update && apt-get install -y sshpass curl && pip install ansible && bash"
    healthcheck: ...           # §7

  monitoring:
    build: .
    ports:
      - "3000:3000"            # publish host 3000 → container 3000 (§6)

networks:
  ansible_net:                 # declare a named network (§5)
```

### Keys you will meet

| Key | Meaning |
|---|---|
| `image:` / `build:` | Use an existing image / build one (`build:` can be a folder or `context:` + `dockerfile:`) |
| `command:` / `entrypoint:` | Override `CMD` / `ENTRYPOINT` from the image |
| `environment:` / `env_file:` | Variables for the running container (§3) |
| `ports:` / `expose:` | Publish to host / container-to-container only (§6) |
| `networks:` | Which networks the service joins (`networking.md`) |
| `volumes:` | Bind mounts and named volumes (`storage.md`) |
| `depends_on:` | Start order, optionally wait for health (§7) |
| `healthcheck:` | How Docker decides the service is ready (§7) |
| `container_name:` | Fixed container name (§4) |
| `working_dir:`, `stdin_open:`, `tty:` | As shown above |

---

## 3. Variables

Two **different** mechanisms, easy to mix up:

| | Where it is read | Purpose |
|---|---|---|
| A `.env` file next to `docker-compose.yml` | By **Compose itself**, when reading the file | Fills `${VAR}` placeholders inside the compose file |
| `environment:` / `env_file:` on a service | By the **container's process** | Variables the app sees |

A variable in `.env` is **not** automatically given to a container. It reaches the container only if the service lists it.

```yaml
services:
  ca:
    environment:
      DOCKER_STEPCA_INIT_PASSWORD: ${CA_PASSWORD:?run scripts/bootstrap.sh first}
      #                             └ from .env or my shell  └ "required, else stop with this message"
```

- `${VAR:?message}` stops with the message if `VAR` is empty or missing. **Tested.**
- **Compose reads the whole file for every command**, so a missing required variable breaks even `docker compose down`. **Tested:** `down` failed with `required variable SECRET is missing a value`. Workaround: `CA_PASSWORD=unused docker compose down -v`.
- Variables already set by Compose exist before the app starts. A library such as Node's `dotenv` therefore does nothing for them.
- Check what a container really has: `docker compose exec web printenv | grep VAR`. **Tested:** shows the value set under `environment:`.
- `$$` in a compose file is a literal `$`.
- `environment:` = runtime. `build.args` = build time, matched to an `ARG` in the Dockerfile.

---

## 4. Service name vs container name

```yaml
services:
  app:                         # ← SERVICE NAME
    container_name: custom_app_name    # ← CONTAINER NAME (optional)
```

| Name | Used by |
|---|---|
| **Service name** `app` | `docker compose exec/logs/restart/ps`, and DNS between containers |
| **Container name** | `docker ps`, `docker logs`, `docker exec` |

**Tested:**
- `docker compose exec app ...` worked. `docker compose exec custom_app_name ...` failed (`service "custom_app_name" is not running`).
- `docker exec custom_app_name ...` worked.
- From another container, **both** `app` and `custom_app_name` resolved to the same IP (both are DNS aliases on the network).

Without `container_name`, Docker names containers `<project>-<service>-<number>`, for example `cp1-web-1`. The project name defaults to the folder name.

---

## 5. Networks in Compose

**Tested:** a compose file with **no** `networks:` section still gets a network, named `<project>_default` (here `cp1_default`), and every service joins it. From `web`, `getent hosts db` returned the db container's IP.

So:
- Service-name DNS works with **no** `networks:` section. An older version of this note implied a custom network was always needed. That applies to plain `docker run` on the default bridge, not to Compose (`networking.md` §4).
- Write `networks:` when I want **separation**, for example a database reachable only by the API.

Details, and the bastion lab's three-network layout, are in `networking.md`.

---

## 6. `ports` vs `expose`

```yaml
ports:
  - "8080:80"             # host 8080 → container 80. Reachable from outside Docker
  - "127.0.0.1:9000:9000" # same, but only from the host machine itself (the CA's API in my bastion lab)
expose:
  - "80"                  # only documents the port for other containers
```

**Tested:** a service with only `expose: ["80"]` showed `80/tcp` in `docker ps` and **no host mapping**.

Compose documents `expose` as ports "accessible to linked services" that "should not be published to the host".
In practice, containers on the same network can usually reach each other on **any** listening port, so `expose` is mostly documentation. Do not rely on it as a firewall. To block access, put containers on separate networks.

---

## 7. Healthchecks, `--wait` and `depends_on`

**The problem:** "container started" does not mean "ready". My `control` container installs Ansible *after* it starts.

A **healthcheck** is a command Docker runs repeatedly. Exit code 0 = healthy.

```yaml
healthcheck:
  test: ["CMD-SHELL", "command -v ansible >/dev/null && command -v curl >/dev/null && command -v sshpass >/dev/null && ansible-galaxy collection list 2>/dev/null | grep -q community.mysql"]
  interval: 10s        # how often to run it
  timeout: 1m          # longest one run may take
  retries: 6           # consecutive failures before "unhealthy"
  start_period: 30s    # failures in this window don't count
```

| Form | Behaviour |
|---|---|
| `["CMD", "prog", "arg"]` | Runs the program directly. **No shell**, so `&&` and pipes don't work. `["CMD", "ansible --version"]` looks for a program literally named `ansible --version` |
| `["CMD-SHELL", "a && b"]` | Runs through `/bin/sh -c`, so the image needs `/bin/sh`. `&&`, pipes and several commands work |

`command -v prog` succeeds if the program exists. It is portable, unlike `which a b c`.

### Waiting for health

```bash
docker compose up -d --wait       # start, then block until services are running/healthy
```
**Tested:** with a database that became healthy after ~3 s, `up --wait` returned after ~4.7 s, and `docker compose ps` showed `(healthy)`. `--wait` implies detached mode. Used in CI (`ci-cd/github-actions.md`).

### Start order

```yaml
app:
  depends_on:
    db:
      condition: service_healthy    # don't start app until db's healthcheck passes
```
**Tested:** with this, `app` was created only after `db` reported healthy. Plain `depends_on: [db]` only orders *starting*, not *readiness*. Compose docs: services marked `service_healthy` are guaranteed healthy before the dependent starts.

---

## 8. Commands

```bash
docker compose up -d                  # create + start everything, in the background
docker compose up -d --build          # rebuild images first
docker compose up -d --force-recreate web   # recreate one service's container
docker compose down                   # stop and remove containers and the network
docker compose down -v                # …and also named volumes (data is deleted)
docker compose ps                     # status of this project's containers
docker compose logs -f [service]      # follow logs of all, or one service
docker compose exec <service> <cmd>   # run in a running container
docker compose restart <service>
docker compose build --no-cache <service>   # rebuild ignoring the cache
```

**Tested:** `down` kept the named volume. `down -v` removed it.

Flags go **before** the service name: `docker compose exec -T ca <command>` (`-T` = no terminal, needed in scripts and CI).

When behaviour makes no sense, rebuild forcibly (`--build`, `--no-cache`, `--force-recreate`). Many of my bugs were stale images or a stale `.env`.

---

## 9. Lessons from the bastion lab

- A container with no server process can be kept alive: `CMD ["sleep", "infinity"]` (the `control` image does this).
- Read-only bind mount: `./ca:/ca:ro`. **Tested:** writing inside gave `Read-only file system`.
- Force LF line endings for shell scripts with `.gitattributes`, or entrypoints fail on Windows checkouts (`CRLF`).
- A network declared `internal: true` has no route to the outside (`networking.md`).
- `docker compose down -v` in CI wipes the CA volume on purpose.

---

## 10. Still to do

- Gitea + MySQL (`projects/gitea-self-hosted.md`): decide `depends_on` with a MySQL healthcheck so Gitea doesn't start before the database accepts connections. (The compose file itself is not in the repositories, so this has not been written down here.)
- Gitea Actions / CI once the server is running.

---

## 11. Self-test

<details><summary>1. What does Compose add over docker run?</summary>
One file describes all containers, networks and volumes, started and removed together. (§1)
</details>

<details><summary>2. A variable is in .env but the app can't see it. Why?</summary>
.env feeds ${} substitution in the compose file. The service must list it under environment: or env_file:. (§3)
</details>

<details><summary>3. docker compose exec custom_app_name fails, docker exec custom_app_name works. Why?</summary>
Compose commands take the service name, Docker commands take the container name. (§4)
</details>

<details><summary>4. Do I need a networks: section for web to reach db by name?</summary>
No. Compose's default network provides name resolution. (§5)
</details>

<details><summary>5. ports vs expose?</summary>
ports publishes to the host. expose is container-to-container and mostly documentation. (§6)
</details>

<details><summary>6. CMD vs CMD-SHELL in a healthcheck?</summary>
CMD runs a program directly. CMD-SHELL runs the string in /bin/sh, so && and pipes work. (§7)
</details>

<details><summary>7. depends_on: [db] and the app still fails to connect. Why?</summary>
It only orders starting. Use a healthcheck plus condition: service_healthy. (§7)
</details>

---

## Sources

- [Networking in Compose](https://docs.docker.com/compose/networking/): Compose creates `<project>_default` and services reach each other by service name.
- [Compose workload spec](https://docs.docker.com/reference/compose-file/workload-spec/): `expose`, `depends_on` `service_healthy`.
- Tested on Compose v5.8.1: default network and DNS, container name aliases, `expose` not published, `--wait`, `service_healthy`, `${VAR:?}` breaking `down`, `down` vs `down -v`, read-only mount.
- Project files: `Infra-Showcase/docker-compose.yml`, `segmented-bastion-ca/docker-compose.yml`; journal weeks 12-14.
