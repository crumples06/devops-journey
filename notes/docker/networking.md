# Docker Networking

Written to be read cold. Read `fundamentals.md` and `compose.md` first.
Facts marked **(tested)** were run on Docker 29.10.1 while writing these notes.

---

## 1. The problem

A container is isolated. Three different questions come up:

```
        ┌─────────── Docker host ────────────┐
 you ───┼─(1)──▶ container A ◀─(2)─▶ container B
 (host) │             │
        └─────────────┼─(3)──▶ internet
```

1. **Host → container:** how do I reach the server inside it? → **publish a port** (§2)
2. **Container ↔ container:** how does the app find the database? → **shared network + name** (§4)
3. **Container → outside:** can it download packages? Allowed by default, can be blocked (§6)

---

## 2. Publishing ports (host → container)

A port inside a container is **not reachable from the host** until it is published.

```bash
docker run -p 8080:80 nginx
#             │    └ port inside the container
#             └ port on the host
curl http://localhost:8080
```

- Without `-p`, the server runs fine, but only other containers on the same network can reach it.
- `-p 127.0.0.1:9000:9000` publishes **only to the host machine itself**. Other computers on the network cannot connect. My bastion lab does this for the CA's API.
- `EXPOSE` in a Dockerfile and `expose:` in Compose do **not** publish anything (`compose.md` §6).
- Only one thing can listen on a given host port at a time (§3).

---

## 3. Port conflicts: host vs container

**What happened (week 10):** a SQL Server container worked when queried from a terminal, but my Node app could not use it, however I changed the settings. The host machine also had SQL Server installed, listening on the same port. The app was connecting to the **host's** instance. No error appeared, because connecting to the host's SQL Server is a perfectly valid connection.

The class of bug: **a wrong-but-working connection fails silently.**

**Before publishing a port, check whether something already uses it:**

```bash
ss -ltnp | grep :1433            # Linux
netstat -ano | findstr :1433     # Windows (last column = process ID)
```

Quick proof of which server answered: query for something unique to the container, such as its hostname or a table only it has.

Not tested: this story happened on my Windows machine, so the exact way the two servers shared the port is not reproduced here.

---

## 4. Container ↔ container: networks and names

Containers on the same **user-defined network** can reach each other **by name**. Docker runs a small DNS server for that network.

**Tested** (three containers):

| From → to | By name works? |
|---|---|
| Two containers on the **default bridge** (plain `docker run`) | **No** (`getent hosts a1` returned nothing) |
| Two containers on a **user-defined network** | **Yes** (`b1` → `172.18.0.2`) |
| A container on the default bridge → one on a user-defined network | **No** |

Docker's documentation agrees: user-defined bridges provide automatic DNS between containers, while containers on the default bridge can only reach each other by IP address.

**Compose** makes a user-defined network for me, called `<project>_default`, and puts every service on it (`compose.md` §5). So in Compose, names work with no extra setup.

Example (Gitea setup, `projects/gitea-self-hosted.md`): Caddy forwards requests to the Gitea container by name:

```
reverse_proxy gitea:3000
```

Gitea's port 3000 is never published. Only Caddy's 443 is. Flow: `browser → Caddy :443 → gitea:3000 (inside the Docker network)`. See `networking/reverse-proxy.md`.

**Names resolve ≠ connection works.** After `getent hosts`, always do a real request (`curl`, a query).

```bash
getent hosts <service>           # run INSIDE a container: does the name resolve?
docker network ls                # list networks
docker network inspect <name>    # which containers are on it, with IPs
```

---

## 5. Separation: several networks (bastion lab)

A container can join several networks. Two containers can talk only if they share one.

```yaml
networks:
  private:
    internal: true      # no route to the outside world
  public:
  ca:
```

| Container | Networks | Reaches |
|---|---|---|
| `bastion` | `private`, `public` | server1, server2 (private) and the host (published port 2222) |
| `server1`, `server2` | `private` only | the bastion and each other |
| `ca` | `ca` only | control only |
| `control` | `public`, `ca` | the CA and the bastion; **not** the servers directly |

```
host ──:2222──▶ bastion ──private──▶ server1, server2
                  │
control ──ca network──▶ ca
```

- `server1` and `server2` cannot be reached except through the bastion. The CI pipeline proves it: connecting directly to server1's container IP must fail (`ci-cd/github-actions.md` §9).
- `internal: true` also stops those servers from reaching the internet.
- A name from another network does not resolve (tested in §4).
- Rule: **put each container only on the networks it needs.**

---

## 6. Other network modes

| Mode | What it means |
|---|---|
| `bridge` (default) | Private network on the host; containers get their own IPs; port publishing needed |
| user-defined bridge | Same, plus name resolution and isolation |
| `--network host` | Container shares the host's network directly. Docs: no port mapping needed or supported, and service-name DNS does not work |
| `--pid=host` | Not networking: shares the host's **process list** (see `dockerfile.md` §5b) |

Namespaces (the Linux feature behind all of this) and `--network host` use cases are worth a deeper look later.

---

## 7. The Docker socket warning

Mounting `/var/run/docker.sock` into a container gives that container full control of Docker on the host. That is **equivalent to root on the host** and bypasses every network boundary above.

Prefer calling a service's own network API, as my `control` container does with the CA's HTTPS API, over driving other containers with `docker exec` from inside a container.

---

## 8. Mistakes I actually made

| Symptom | Cause | Fix |
|---|---|---|
| App used the wrong database, no error | Host service on the same port | Check ports first (§3) |
| Server running in container, `curl localhost:8080` refused | Port not published | `-p 8080:8080` |
| Containers can't find each other by name | Default bridge, no DNS | Use Compose or a user-defined network |
| Name resolves but requests fail | Resolution proves nothing about the service | Make a real request |

---

## 9. Self-test

<details><summary>1. Server runs in a container but the host can't reach it. First thing to check?</summary>
Whether the port was published with -p. (§2)
</details>

<details><summary>2. How does the app container reach the db container?</summary>
By service/container name on a shared user-defined network, for example Compose's default network. (§4)
</details>

<details><summary>3. Why can't two plain docker run containers find each other by name?</summary>
They are on the default bridge, which has no DNS. (§4)
</details>

<details><summary>4. What does 127.0.0.1:9000:9000 change versus 9000:9000?</summary>
Only the host itself can connect. (§2)
</details>

<details><summary>5. How are server1 and server2 shielded from the outside?</summary>
They are only on a private network marked internal, so only the bastion (also on it) can reach them. (§5)
</details>

<details><summary>6. Why is mounting docker.sock dangerous?</summary>
It gives the container root-equivalent control over the host's Docker. (§7)
</details>

---

## Sources

- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge.md): user-defined bridges provide automatic DNS; default-bridge containers reach each other only by IP.
- [Networking in Compose](https://docs.docker.com/compose/networking/): default `<project>_default` network.
- [Compose networking: host mode](https://docs.docker.com/compose/how-tos/networking/.): host networking has no port mapping and no service-name DNS.
- Tested on Docker 29.10.1: name resolution on default vs user-defined vs cross network.
- Project files: `segmented-bastion-ca/docker-compose.yml`, `docs/ci.md`; journal weeks 10, 12, 17-20.
- Not tested: the SQL Server port-collision (Windows), `--network host`.
