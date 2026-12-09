# Dockerfile and Images

Written to be read cold. Read `fundamentals.md` first (image, container, layer).
Facts marked **(tested)** were run on Docker 29.10.1 while writing these notes.

---

## 1. The problem and the idea

**The problem:** a container starts from an image. Where does the image come from, and how do I make sure everyone gets the same one?

**A Dockerfile** is a text file listing, in order, the steps to build an image. `docker build` runs the steps and stores the result.

```
base image  +  step 1  +  step 2  +  step 3   ──docker build──▶   my image
(FROM)         (RUN)      (COPY)     (CMD)
```

---

## 2. Instructions

| Instruction | Runs when | Does |
|---|---|---|
| `FROM image` | build | Starting point. Every Dockerfile begins with it |
| `RUN cmd` | **build** | Run a command and keep the result in a new layer |
| `COPY src dest` | build | Copy files from the build folder into the image |
| `WORKDIR /path` | build + start | Set the current folder (created if missing) for later steps and for the container |
| `ENV K=v` | build + **runtime** | Environment variable, also visible in the running container |
| `ARG K` | build only | Variable available only while building (Compose: `build.args`) |
| `EXPOSE 22` | never (documentation) | Notes which port the app uses. **Does not publish it** |
| `CMD [...]` | **container start** | Default command. Can be replaced on the `docker run` line |
| `ENTRYPOINT [...]` | container start | The program that always runs. Extra arguments are passed to it |

The most confused pair: **`RUN` happens once while building. `CMD` happens every time a container starts.**

### CMD vs ENTRYPOINT (tested)

```dockerfile
CMD ["bash", "-c", "echo default-cmd"]
```
- `docker run img` → prints `default-cmd`.
- `docker run img bash -c 'echo overridden'` → prints `overridden`. Anything after the image name **replaces** CMD.

```dockerfile
ENTRYPOINT ["bash", "-c", "echo entrypoint-got: $0"]
CMD ["default-arg"]
```
- `docker run img` → `entrypoint-got: default-arg` (CMD became the argument)
- `docker run img other-arg` → `entrypoint-got: other-arg`

Rule of thumb: `ENTRYPOINT` = "this image is this program". `CMD` = "default, easy to override". My SSH image uses `ENTRYPOINT` for its start script.

### Shell form vs exec form

```dockerfile
CMD python3 server.py                 # shell form
CMD ["python3", "server.py"]          # exec form (JSON list)
```

**Tested:** a shell-form `CMD` is stored as `[/bin/sh -c ...]`, so a shell becomes PID 1 and the program is its child. Use the exec form unless a shell is really needed, for the signal reason in `fundamentals.md` §7 and §6 below. Shell form also requires `/bin/sh` to exist in the image.

---

## 3. Layers and the build cache

Every instruction that changes files creates a **layer**, stacked on the previous ones. Docker caches layers.

**Rule: if a layer changes, every layer after it is rebuilt.**

Slow ordering, rebuilds dependencies on every code edit:

```dockerfile
FROM python:3.12-slim
COPY . /app                         # code changes often → cache broken here
RUN pip install -r /app/requirements.txt    # …so this reruns every time
```

Fast ordering, rarely-changing steps first:

```dockerfile
FROM python:3.12-slim
COPY requirements.txt /app/         # changes rarely
RUN pip install -r /app/requirements.txt    # cached unless requirements change
COPY . /app                         # changes often, only this layer rebuilds
```

Other facts:
- Images can be built on **any** image, not only official ones. I can make an app image and use it as `FROM` for variants.
- A file deleted in a later layer is still stored in the earlier layer. This is why secrets must never be copied in and removed afterwards (§7).

---

## 4. Build and run

```bash
docker build -t python-server .        # -t names it; "." = build folder (the build context)
docker run -it -p 8080:8080 python-server
curl http://localhost:8080
```

- The **build context** is the folder passed to `docker build`. `COPY` can only use files inside it.
- Without `-t`, the image has no name. **Tested:** `docker build .` left an image that `docker images` did **not** list. `docker images -a` showed it as `<untagged>`.
- Name it afterwards: `docker image tag <image-id> python-server:latest`. (My old note wrote `docker image-id ...`, which is not a command.)
- `-p host:container` is needed to reach a server from the host. Without it the server runs but only other containers can reach it (`networking.md`).

---

## 5. Example Dockerfiles from my projects

### a) Python server

```dockerfile
FROM python                      # base image with Python
COPY server.py /server/          # put my script inside
WORKDIR /server                  # commands run from here
CMD python3 server.py            # start it when a container starts
```

### b) `processSnapshot` script

```dockerfile
FROM alpine:3.20
RUN apk add --no-cache bash procps util-linux    # alpine's package manager; --no-cache keeps the image small
WORKDIR /app
COPY processSnapshot /app/processSnapshot
RUN chmod +x /app/processSnapshot
CMD ["bash", "/app/processSnapshot"]
```

**Gotcha:** inside a container, a process-listing script sees only the container's own processes (its own **PID namespace**). To see the host's processes:

```bash
docker run --rm -it --pid=host process-snapshot
```

This weakens isolation: the container can now see, and with enough privilege affect, host processes. Use it only where genuinely needed.

### c) Ansible target (Infra-Showcase)

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y openssh-server python3 sudo   # SSH to connect, Python for Ansible, sudo for become
RUN useradd -rm -d /home/ansible -s /bin/bash -g root -G sudo -u 1000 ansible   # account Ansible logs in as
RUN echo 'ansible:ansible' | chpasswd                  # lab-only password, used for the first run
RUN echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers    # sudo without a prompt
RUN mkdir /var/run/sshd                                # sshd needs this folder
EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]                           # -D = stay in the foreground, so sshd is PID 1
```

Notes: `-r` creates a system account, `-m` a home folder, `-s` the login shell, `-G` extra groups. The primary group `root` and the fixed password are lab shortcuts, hardened later by Ansible. Why Ansible needs Python and sudo: `ansible/fundamentals.md`.

### d) SSH bastion (segmented-bastion-ca), annotated

```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y openssh-server sudo python3 && rm -f /etc/ssh/ssh_host_*
#   installing openssh-server generates host keys; deleting them in the SAME RUN keeps them out of every layer
RUN useradd -m -s /bin/bash admin && mkdir -p /var/run/sshd
RUN echo "admin ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/admin && chmod 440 /etc/sudoers.d/admin
#   sudo ignores files in sudoers.d that don't have mode 440
EXPOSE 22
COPY ./host_keygen.sh /usr/local/bin
RUN chmod +x /usr/local/bin/host_keygen.sh
COPY hardening.conf /etc/ssh/sshd_config.d/hardening.conf
ENTRYPOINT [ "/usr/local/bin/host_keygen.sh" ]     # generate keys at start, then become sshd
```

---

## 6. Containers without an init system

An **init system** (systemd) normally starts services, restarts them and tidies up. My containers have none. The main process, **PID 1**, is just `sshd -D` (or a script that ends in it).

| Consequence | Fix |
|---|---|
| **When PID 1 exits, the container stops** (tested). `service ssh restart` ends sshd, so the container dies | Use `reload`, which re-reads config without exiting |
| `systemctl` and Ansible's `systemd` module fail | Use `service`, or run the init script directly |
| Things systemd or install scripts do silently (create `/run/<svc>`, pidfiles, users) don't happen | Create them with explicit tasks |
| Service name differs from the program: the service is `ssh`, the binary `sshd` | `ls /etc/init.d/` |
| `apt-get install` without `-y` waits for a confirmation nobody can give | Always `-y` |
| PID 1 ignores SIGTERM unless it handles it, so `docker stop` waits 10 s (tested) | `exec` the server, or `docker run --init` |

### `exec` in an entrypoint

My real script (`host_keygen.sh`):

```bash
#!/bin/bash
mkdir -p /etc/ssh/host_keys
for type in rsa ecdsa ed25519; do
    key="/etc/ssh/host_keys/ssh_host_${type}_key"
    [ -f "$key" ] || ssh-keygen -t "$type" -f "$key" -N ""   # only create keys that don't exist yet
done
exec /usr/sbin/sshd -D -e
```

`exec` **replaces** the script's process with sshd. Without it, the shell stays PID 1 and sshd is its child. Signals from `docker stop` go to the shell, which does not forward them, so Docker waits out the timeout and kills it.

---

## 7. Do not bake identities or secrets into an image

- Everything in an image is shared by **every container** made from it and can be read by anyone who has the image.
- `openssh-server` creates host keys at install time. Containers from one image would share the same server identity, which defeats host verification.
- Fix used in the bastion lab: delete them in the **same `RUN`** as the install, create them at container start (`host_keygen.sh`), and store them on a **named volume** so they survive recreation (`storage.md`).
- The fixed `ansible:ansible` password in example (c) is acceptable only for a throwaway lab, and is replaced by key login (`ansible/fundamentals.md` §12).

---

## 8. Build time vs runtime

| Build time (once, when making the image) | Runtime (every container start) |
|---|---|
| `RUN`, `COPY`, `ARG` | `CMD`, `ENTRYPOINT`, `ENV` |
| Compose: `build:`, `build.args` | Compose: `environment:`, `command:` |

Healthchecks (`compose.md`) run at runtime: `CMD` runs a program directly, `CMD-SHELL` runs through `/bin/sh -c`.

---

## 9. Self-test

<details><summary>1. RUN vs CMD?</summary>
RUN executes while building and its result is saved. CMD is the default command each time a container starts. (§2)
</details>

<details><summary>2. Why copy requirements.txt before the rest of the code?</summary>
Layers after a changed layer are rebuilt, so rarely-changing steps go first to reuse the cache. (§3)
</details>

<details><summary>3. docker build . finished but docker images doesn't show it. Why?</summary>
It was not named, so it is untagged and hidden. Use `-t`, or `docker images -a`. (§4)
</details>

<details><summary>4. Why does the entrypoint end with exec sshd?</summary>
So sshd replaces the shell and becomes PID 1, receiving stop signals directly. (§6)
</details>

<details><summary>5. Why delete the SSH host keys in the same RUN that installs openssh-server?</summary>
Otherwise they stay in an earlier layer and every container shares one identity. (§7)
</details>

<details><summary>6. CMD ["a"] in the image, and I run docker run img b. What runs?</summary>
b. Arguments after the image name replace CMD. (§2)
</details>

---

## Sources

- [docker container stop](https://docs.docker.com/reference/cli/docker/container/stop.md) and [docker image ls](https://docs.docker.com/reference/cli/docker/image/ls.md)
- Tested on Docker 29.10.1: CMD override, ENTRYPOINT with CMD, shell-form CMD stored as `/bin/sh -c`, untagged build hidden from `docker images`, container stops when PID 1 exits, stop timings.
- Project files: `Infra-Showcase/dockerfile`, `segmented-bastion-ca/dockerfile`, `host_keygen.sh`; journal weeks 9, 14, 17-20.
- Not tested: build-cache speed difference (standard behaviour, described in the original notes), `--pid=host` (needs a real host PID view).
