# Docker Fundamentals

Written to be read cold. Each section only uses words explained above it.
Companions: `dockerfile.md` (building images), `compose.md` (many containers), `networking.md`, `storage.md`.
Facts marked **(tested)** were run on Docker 29.10.1 while writing these notes.

---

## 1. The problem and the idea

**The problem:** an application works on my machine and breaks on another, because of different library versions, different installed software, or a different OS setup.

**Docker's answer:** package the app together with everything it needs. Run that package the same way on any machine that has Docker.

A **container** is not a small virtual machine. It is an ordinary process on the host, with restrictions that make it *see* its own private filesystem, process list and network.

| | Virtual machine | Container |
|---|---|---|
| Has its own kernel | Yes | **No, shares the host's kernel** |
| Start time | Slow (boots an OS) | Fast (starts a process) |
| Isolation | Strong | Weaker (same kernel) |

Consequence: containers need the host kernel's isolation features (namespaces, cgroups). Android's kernel is usually built without them, which is why Docker could not be installed in Termux (see `projects/gitea-self-hosted.md`).

---

## 2. The core words

| Word | Meaning | Analogy |
|---|---|---|
| **Image** | Read-only package: files + settings + default command | A recipe, or a class |
| **Container** | A running (or stopped) instance made from an image | A meal cooked from it, or an object |
| **Dockerfile** | Text file with the steps to build an image | The recipe's writing |
| **Registry** | Server that stores and distributes images | An app store |
| **Docker Hub** | The default public registry | |
| **Layer** | One step of an image; layers stack | See `dockerfile.md` |
| **Volume / bind mount** | Storage that outlives a container | See `storage.md` |
| **Network** | Virtual network containers talk over | See `networking.md` |

One image can produce many containers (web1 and web2 in my Ansible project both come from one image).

---

## 3. How the pieces connect

```
 docker CLI  ──REST API (unix socket)──▶  Docker daemon  ──▶ containers
 (the client)                              (does the work)       images, networks, volumes
                                                 │
                                                 └── pulls images from a registry (Docker Hub)
```

- The `docker` command you type is only a **client**. The **daemon** (`dockerd`) builds images and runs containers.
- They talk over a socket, normally `/var/run/docker.sock`. Whoever can use that socket controls Docker, which is why mounting it into a container is dangerous (see `networking.md`).
- **Docker Engine** = daemon + client + the parts that run containers. **Docker Desktop** (Windows/Mac) adds a GUI.

---

## 4. Life of a container

```
Dockerfile ──docker build──▶ IMAGE ──docker run──▶ CONTAINER (running)
                                                      │ docker stop / process exits
                                                      ▼
                                                 CONTAINER (stopped, still on disk)
                                                      │ docker rm
                                                      ▼
                                                    gone (its writable data too)
```

- `docker run` = `create` + `start`. If the image is not on the machine, it is pulled first.
- A container runs **one main process**. When that process ends, the container stops **(tested: a container whose command was `sleep 2` showed `Exited (0)` after 2 seconds)**.
- A stopped container still exists until removed. `docker run --rm` removes it automatically when it stops.

---

## 5. Commands

### Images

| Command | Does |
|---|---|
| `docker pull mysql` | Download an image |
| `docker images` | List images on this machine |
| `docker images -a` | Also show intermediate and untagged images |
| `docker image tag <id> name:tag` | Give an image a name afterwards |
| `docker rmi <image>` | Remove an image |
| `docker build -t name:tag .` | Build from the Dockerfile in `.` (details in `dockerfile.md`) |

### Containers

| Command | Does |
|---|---|
| `docker run <image>` | Create and start a container |
| `docker ps` | List running containers (`-a` = all, including stopped) |
| `docker stop <c>` | Ask it to stop, force-kill after a grace period |
| `docker kill <c>` | Force-kill at once |
| `docker rm <c>` | Delete a stopped container (`-f` = stop it first) |
| `docker logs <c>` | Show what the main process printed |
| `docker exec <c> <cmd>` | Run an extra command inside a running container |
| `docker cp` | Copy files between host and container |
| `docker inspect <c>` | Full details as JSON |

`<c>` = container name or ID.

### Flags to recognise

| Flag | Meaning |
|---|---|
| `-d` | Run in the background (detached) |
| `-it` | `-i` keep input open + `-t` give it a terminal. Needed for a shell, **not** in CI |
| `--rm` | Remove the container when it stops |
| `--name x` | Choose the container name |
| `-p 8080:80` | Publish: host port 8080 → container port 80 (see `networking.md`) |
| `-e KEY=value` | Set an environment variable |
| `-v name:/path` | Attach storage (see `storage.md`) |

Everything else: `docker --help`, `docker <command> --help`.

---

## 6. Logs and exec

`docker logs` shows only the output (stdout and stderr) of the container's **main process**, the one that was started when the container began.

**Tested:** a container's main process printed `from-pid1`. A second command run with `docker exec` printed `from-exec` to my terminal. `docker logs` showed only `from-pid1`.

Why it is designed this way: `exec` is for quick debugging, so its output should not mix into the application's log.

Useful forms:

```bash
docker logs -f web            # follow live
docker logs --tail 30 web     # last 30 lines
docker logs --since 5m web    # last 5 minutes
```

`docker exec` runs a command in an **already running** container:

```bash
docker exec -it sql_dev /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "YourPassword" -C -Q "SELECT 1"
#            │  │        └ path of the program INSIDE the container
#            │  └ container name
#            └ interactive + terminal
# sqlcmd options: -S server  -U user  -P password  -C trust the server certificate  -Q run this query
```

`-S localhost` works because the command runs inside the container, where "localhost" is the container itself.

Docker Desktop also has a terminal tab that does the same as `docker exec -it <c> sh`.

---

## 7. Stopping: `stop` vs `kill`

| | Signal sent | Then |
|---|---|---|
| `docker stop` | `SIGTERM` ("please shut down") | After a grace period (default **10 s**, change with `-t`), `SIGKILL` |
| `docker kill` | `SIGKILL` at once | Nothing, the process cannot refuse |

**Tested, using a container's main process (PID 1):**

| Main process | Time `docker stop` took |
|---|---|
| Ignores SIGTERM (a plain `sleep 300`, no handler) | **10.1 s** (waited out the grace period, then was killed) |
| Handles SIGTERM (`trap "exit 0" TERM`) | 0.14 s |
| Same ignoring process, started with `docker run --init` | 0.13 s |
| Ignoring process, `docker stop -t 1` | 1.2 s |

Meaning: the main process of a container is **PID 1**, and a PID 1 process without its own SIGTERM handling ignores SIGTERM. `docker stop` then just waits 10 seconds. Fixes: write the entrypoint so the real server becomes PID 1 (`exec`, see `dockerfile.md`), or use `--init` (a tiny init process that forwards signals).

If a container always takes ~10 s to stop, this is the cause.

---

## 8. Environment variables and quoting

`-e` sets a variable inside the container, at start:

```bash
docker run -e MSSQL_SA_PASSWORD=pass ...      # sets the SQL Server admin password
docker inspect sql_dev --format "{{.Config.Env}}"     # see what it actually got
```

**Tested:** `docker inspect e1 --format '{{.Config.Env}}'` printed `[FOO=bar]`.

`--format` takes a Go template. For casual looking, Docker Desktop shows the same data formatted.

**Passwords containing `$`:** the *shell*, not Docker, decides what happens to `$`.

| Where | Rule |
|---|---|
| PowerShell | Single quotes `'pa$$word'` |
| cmd.exe | Double quotes or none |
| `.env` files read by tools like `dotenvx` | The tool does its own `$` expansion, with its own rules |
| Compose files | `$$` means a literal `$` |

---

## 9. Copying files

```bash
docker cp ./file.txt web1:/tmp/file.txt     # host → container
docker cp web1:/tmp/out.log ./out.log       # container → host
```

**Tested:** copied a file into a running container and read it back.
It is a one-off copy, not a shared folder. For shared files use a bind mount (`storage.md`).

---

## 10. Mistakes I actually made

| Symptom | Cause | Fix |
|---|---|---|
| App could not connect to the SQL container, but `sqlcmd` inside the container worked | Host also ran SQL Server on the same port; my app connected to the host's, silently | Check the port is free **before** publishing it (`networking.md`) |
| `echo` run with `docker exec` missing from `docker logs` | Logs only show the main process | Expected, see §6 |
| Built image invisible in `docker images` | Untagged builds are hidden | `docker images -a`, and name builds with `-t` |
| Password with `$` was cut short | Shell expansion | Quote for the shell in use, §8 |

---

## 11. Self-test

<details><summary>1. Container vs VM: what is the key difference?</summary>
A container shares the host kernel and is just an isolated process. A VM has its own kernel. (§1)
</details>

<details><summary>2. Image vs container?</summary>
Image: the read-only template. Container: a running or stopped instance made from it. (§2)
</details>

<details><summary>3. A container exits immediately. Why?</summary>
Its main process finished. A container lives only as long as its main process. (§4)
</details>

<details><summary>4. Why does exec output not show in docker logs?</summary>
Logs only capture the main process's stdout/stderr. (§6)
</details>

<details><summary>5. docker stop always takes 10 seconds. Why, and what are two fixes?</summary>
PID 1 ignores SIGTERM, so Docker waits out the grace period. Use `exec` in the entrypoint, or `--init`. (§7)
</details>

<details><summary>6. What does the docker command actually talk to?</summary>
The Docker daemon, through a socket. (§3)
</details>

---

## Sources

- [docker container stop](https://docs.docker.com/reference/cli/docker/container/stop.md): SIGTERM, then SIGKILL after a grace period.
- [docker image ls](https://docs.docker.com/reference/cli/docker/image/ls.md): default hides intermediate and dangling images.
- Tested on Docker 29.10.1: logs vs exec, stop timings, exit when PID 1 ends, inspect, cp.
- Not tested: the SQL Server port-conflict story (it happened on my Windows machine, journal week 10) and the PowerShell/cmd quoting rules (journal week 10).
