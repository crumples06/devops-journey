# Docker Storage

Written to be read cold. Read `fundamentals.md` first.
Facts marked **(tested)** were run on Docker 29.10.1 while writing these notes.

---

## 1. The problem

**A container's own files disappear when the container is removed.**

**Tested:** a container wrote `/tmp/f`, was removed, and a new container from the same image had no such file (`gone`).

So for a database, uploaded files, or keys that must survive recreation, data has to live **outside** the container. Docker gives three ways:

```
                   ┌───────── container ─────────┐
 writable layer  ──│ files written inside        │  deleted with the container
 volume          ──│ /var/opt/mssql  ◀─────────────── Docker-managed storage
 bind mount      ──│ /work           ◀─────────────── a folder I choose on the host
                   └─────────────────────────────┘
```

---

## 2. Volumes (Docker-managed)

A **named volume** is storage created and managed by Docker, kept in a Docker-owned directory on the host.

```bash
docker run -e MSSQL_SA_PASSWORD=pass -v mssql_data:/var/opt/mssql ...
#                                      │            └ path INSIDE the container
#                                      └ volume name (created automatically if missing)
```

**Tested:** a container wrote a file into volume `vol1`. After that container was removed, a new container mounting `vol1` still read it (`kept`).

```bash
docker volume ls                    # list
docker volume inspect vol1          # details; Mountpoint = /var/lib/docker/volumes/vol1/_data (tested)
docker volume rm vol1               # delete (data is gone)
```

Why volumes are preferred for app data:
- Do not grow the container's size.
- Faster than the container's writable layer, which needs a storage driver.
- Survive `docker rm`.

Downside: the files live in Docker's directory. They are not meant to be browsed or edited from the host.

---

## 3. Bind mounts (a host folder)

A **bind mount** maps a specific host file or folder into the container. The host owns the files.

```bash
docker run -v /tmp/hostdir:/data tiny
#             └ host path   └ container path
```

**Tested:** the container wrote `/data/g`, and the file appeared in `/tmp/hostdir/g` on the host.

Good for:
- Source code shared with a dev container (edit on the host, see it in the container)
- Files the container generates that I want on the host
- Config files shared into one or several containers

### Read-only
```bash
-v /tmp/hostdir:/data:ro            # tested: writing gives "Read-only file system"
```
Compose: `./ca:/ca:ro` (the control container can read the CA's public files but not change them).

### A bind mount hides what the image had at that path
**Tested:** an image contained `/app/hello.txt`. Running it with an empty host folder mounted at `/app` showed an empty `/app`. The mount covers the image's content at that path.

---

## 4. Volume or bind mount?

| | Volume | Bind mount |
|---|---|---|
| Who manages it | Docker | The host filesystem |
| Where | Docker's storage area | Any path I choose |
| Easy to edit from the host | No | Yes |
| Created automatically | Yes | No, I choose the host path |
| Typical use | Databases, generated keys | Source code, config |
| Permissions | Docker-managed | Host file permissions apply (see §6) |

Rule: **data the app owns → volume. Files I edit or want to see → bind mount.**

---

## 5. Storage in Compose

```yaml
services:
  bastion:
    volumes:
      - ./ca/user_ca.pub:/etc/ssh/user_ca.pub:ro      # bind mount, read-only (path starts with ./ or /)
      - bastion_host_keys:/etc/ssh/host_keys          # named volume

  control:
    volumes:
      - ./control:/work                               # bind mount, editable on the host

volumes:                       # top-level section: declares the named volumes
  bastion_host_keys:
  ca_data:
```

How to tell them apart at a glance: if the left side is a **path** (`./x`, `/x`) it is a bind mount. If it is a **plain name** it is a named volume and must be declared under `volumes:`.

Lifecycle (**tested**):

| Command | Named volumes |
|---|---|
| `docker compose down` | Kept |
| `docker compose down -v` | **Deleted** |

In the bastion lab the host keys and the CA live in named volumes, so each host keeps its identity across `down` / `up`. CI uses `down -v` deliberately, so every run starts from nothing.

---

## 6. Gotchas from my projects

| Symptom | Cause | Fix |
|---|---|---|
| SSH ignored my private key and fell back to a password prompt | After the bind mount from a Windows host, the key file had mode `0777`; SSH refuses keys others can read | `file` task with `mode: '600'` (`ansible/fundamentals.md`) |
| `error in libcrypto` loading a key | Git on Windows converted the key to CRLF line endings | `.gitattributes` with `-text` for key files |
| Shell script/entrypoint fails with a strange "not found" | CRLF in the script | Force LF via `.gitattributes` |
| Grafana files owned by root | Created by root while the service runs as another user | `owner:`/`group:` in the task |

Bind mounts bring host file permissions and line endings into the container. Volumes don't.

---

## 7. `docker cp`: one-off copy

Not storage. Copies a file once between host and a running container (`fundamentals.md` §9). Use a mount if the files need to stay in sync.

---

## 8. Self-test

<details><summary>1. What happens to a container's own files when it is removed?</summary>
They are deleted. (§1)
</details>

<details><summary>2. Volume or bind mount for a database's data?</summary>
Volume. (§4)
</details>

<details><summary>3. In Compose, how do I tell a named volume from a bind mount?</summary>
A path on the left side is a bind mount. A plain name is a named volume declared under top-level volumes:. (§5)
</details>

<details><summary>4. Does docker compose down delete my named volumes?</summary>
No. Only down -v does. (§5)
</details>

<details><summary>5. I mount an empty folder over /app. What does the container see in /app?</summary>
An empty folder. The mount hides the image's files there. (§3)
</details>

<details><summary>6. Why prefer a volume over writing into the container?</summary>
It survives removal and avoids the storage-driver overhead. (§2)
</details>

---

## Sources

- Tested on Docker 29.10.1 / Compose v5.8.1: data loss without a volume, volume persistence, mount point, bind mount write-through, `:ro`, bind mount hiding image content, `down` vs `down -v`.
- Volume and bind-mount use cases: journal week 9 (Docker documentation summary).
- Project files: `segmented-bastion-ca/docker-compose.yml`, `Infra-Showcase/.gitattributes`; journal weeks 14, 17-20.
- Not re-tested: the Windows permission and CRLF issues (they happened on my Windows host).
