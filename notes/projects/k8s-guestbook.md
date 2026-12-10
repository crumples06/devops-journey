# Project: Kubernetes Guestbook (repo `k8s-guestbook`)

**What this note is for:** recall what this small Kubernetes project contains, how to deploy it, and which lessons it taught.

Evidence labels: **(tested)** = I ran it; **(my run)** = from the repo README or your journal; **(docs)** = official docs. I **could not run a live cluster**. What I did test: the manifests pass `kubernetes-validate` (7 objects, schema version 1.34) **(tested)**.

Concepts: [../kubernetes/fundamentals.md](../kubernetes/fundamentals.md), [../kubernetes/objects.md](../kubernetes/objects.md), [../docker/dockerfile.md](../docker/dockerfile.md).

---

## 1. What it is

A Flask + MySQL guestbook API. Three API Pods sit behind a Service and an Ingress. Each response names the Pod that served it, so you can **see** load balancing.

## 2. Traffic path

```
Ingress (host: localhost)
   -> Service guestbook-api :80
      -> 3 API Pods :3000  (Deployment)
         -> Service mysql :3306
            -> Pod mysql-0 (StatefulSet)
               -> PVC data-mysql-0 (1Gi)
```

API endpoints: `POST /entries`, `GET /entries`, `GET /healthz` **(my run)**.

## 3. Files

| File | Contains |
|---|---|
| `k8s/config.yaml` | ConfigMap `guestbook-config`, Secret `mysql-secret` |
| `k8s/mysql.yaml` | Service + StatefulSet, readiness probe using `mysqladmin ping` |
| `k8s/api.yaml` | Deployment (init container waits for MySQL, probes, resource limits) + Service |
| `k8s/ingress.yaml` | rule: host `localhost`, path `/` to the API |

## 4. Deploy

```bash
docker build -t guestbook-api:1.0 -f app/dockerfile app/     # image must exist in the cluster's runtime
kubectl apply -f k8s/config.yaml                             # config first: Pods read it at start
kubectl apply -f k8s/mysql.yaml
kubectl rollout status statefulset/mysql                     # wait until the DB is ready
kubectl apply -f k8s/api.yaml -f k8s/ingress.yaml
```

Why this order: the API Pods need the ConfigMap and Secret to exist. `kubectl apply -f k8s/` applies files alphabetically (`api.yaml` before `config.yaml`), so the API Pods can briefly show `CreateContainerConfigError` until the Secret appears **(my run)**. If the Ingress does not work, the README's fallback is `kubectl port-forward`.

## 5. Lessons

### Ingress routes by the `Host` header
With `host: guestbook.local` in the rule, `curl localhost` does not match. You must send `-H "Host: guestbook.local"`. You changed the rule to `localhost` **(my run)**.

### A database is a StatefulSet
It gives the Pod a stable name (`mysql-0`) and its own volume (`data-mysql-0`) that survives restarts. A Deployment's Pods are interchangeable and would not keep that identity **(docs: Kubernetes StatefulSet)**.

### The MySQL readiness probe uses `-h 127.0.0.1`
During the first start, MySQL's setup runs a temporary server reachable only through a local socket. A probe over TCP at `127.0.0.1` fails until the real server is up, so the Pod is not marked ready too early **(my run: README)**.

### `cryptography` in the app image
MySQL 8's default login method `caching_sha2_password` needs the `cryptography` Python package in the client **(my run: README)**.

### No CPU limit on purpose
CPU limits throttle; the README chose none and kept a memory limit **(my run)**. The memory limit of 128Mi may be tight.

## 6. Corrections to the old note

| Old claim | Correct |
|---|---|
| "Ingress NGINX retirement affects this setup" with no detail | The Ingress NGINX controller was **retired in March 2026**, meaning no more releases or security fixes. The Ingress object still works with other controllers. See [../kubernetes/objects.md](../kubernetes/objects.md) |
| "the `mysql` Service is not headless" listed as a limitation | accurate but misleading: a StatefulSet normally pairs with a headless Service for stable per-Pod DNS names. Here the API only needs one address, so a normal Service works; it simply does not give `mysql-0.mysql` style names |
| (implied) `Endpoints` objects | `Endpoints` is deprecated in favour of EndpointSlice; you rarely touch either directly |

## 7. Known limitations **(my run: README)**

- Plain-text Secret committed to git. Changing the Secret does **not** change the password inside an already-initialised MySQL volume.
- `/healthz` does not check the database, so a Pod can look healthy while the DB is down.
- A single MySQL instance: no replication, no failover.
- No input-length validation, authentication, rate limiting or pagination.
- 128Mi memory limit may be too small.

## 8. Self-test

<details><summary>1. Why can curl to localhost fail when the Ingress host is guestbook.local?</summary>
The Ingress matches on the Host header; send `-H "Host: guestbook.local"`. (§5)
</details>

<details><summary>2. Why StatefulSet for MySQL?</summary>
Stable name and its own persistent volume. (§5)
</details>

<details><summary>3. Why does the readiness probe use 127.0.0.1?</summary>
The first-run temporary server only listens on a socket; TCP checks avoid a false "ready". (§5)
</details>

<details><summary>4. Why do API Pods sometimes show CreateContainerConfigError?</summary>
They start before the Secret/ConfigMap exist if applied alphabetically. (§4)
</details>

<details><summary>5. After changing the Secret, why does the old MySQL still use the old password?</summary>
The password was set when the volume was first initialised. (§7)
</details>

## Sources

- Repo `k8s-guestbook`: README, `k8s/*.yaml`, `app/`.
- Kubernetes docs on StatefulSets, Ingress and EndpointSlice (via [../kubernetes/objects.md](../kubernetes/objects.md)).
- **Not run:** any live cluster, the image build, the MySQL first-run behaviour.
