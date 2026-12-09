# Kubernetes Objects (with my guestbook project)

Written to be read cold. Read `fundamentals.md` first for the words Cluster, Pod, label, selector, ReplicaSet.
Every YAML block marked **full object** was validated against the Kubernetes 1.34 schemas (`kubernetes-validate`): the fields exist and are well-formed. That does not prove the behaviour; behaviour is marked **(my run)** (journal weeks 19-21, not re-run for this rewrite) or **(docs)**.

The project: a Flask API (`guestbook-api`, 3 Pods) that stores entries in MySQL (`mysql`, a StatefulSet), exposed through an Ingress.

```
 browser ─▶ Ingress ─▶ Service guestbook-api ─▶ 3 × API Pods ─▶ Service mysql ─▶ Pod mysql-0 ─▶ volume
            (host rule)   (stable name)           (Deployment)     (stable name)   (StatefulSet)
```

---

## 1. Which object for what

| I need… | Object | Why |
|---|---|---|
| N identical, replaceable copies | **Deployment** | Keeps N Pods, does rolling updates |
| One stable name in front of Pods | **Service** | Pod IPs change; the Service name does not |
| Non-secret settings | **ConfigMap** | Keeps config out of the image |
| Passwords, tokens | **Secret** | Same shape as ConfigMap, handled with more care (§6) |
| A Pod with a fixed name and its own disk | **StatefulSet** | `mysql-0` keeps its identity and volume |
| HTTP routing from outside by host/path | **Ingress** | Needs a controller installed (§13) |

A Deployment does not create Pods directly: Deployment → ReplicaSet → Pods (`fundamentals.md` §6).

---

## 2. Deployment (the API)

**Full object, from my `k8s/api.yaml`** (the Service in the same file is in §4):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook-api
spec:
  replicas: 3                    # keep 3 Pods
  selector:
    matchLabels:
      app: guestbook-api         # "the Pods I own are the ones with this label"
  template:                      # the Pod blueprint. Changing anything in here = rolling update
    metadata:
      labels:
        app: guestbook-api       # MUST match the selector above, or apply is rejected
    spec:
      initContainers:            # run to completion, in order, BEFORE the main containers (§11)
        - name: wait-for-mysql
          image: busybox:1.36
          command: ["sh", "-c", "until nc -z -w 1 mysql 3306; do sleep 1; done"]
      containers:
        - name: api
          image: guestbook-api:1.0
          imagePullPolicy: IfNotPresent    # use the node's local copy if it has one
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: guestbook-config     # every key becomes an env var
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: DB_PASSWORD
          readinessProbe:                  # §10
            httpGet: { path: /healthz, port: 3000 }
          livenessProbe:
            httpGet: { path: /healthz, port: 3000 }
            initialDelaySeconds: 20
          resources:                       # §12
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 128Mi }
```

Three things people (me) forget:
1. **`selector` must match `template.metadata.labels`.** If not, `apply` is rejected **(my run)**. The selector can't be changed after creation.
2. **The `template` is the Pod.** Anything under it changing creates a new ReplicaSet.
3. `imagePullPolicy: IfNotPresent` is what lets a locally-built image work. My image is in no registry, so if the node didn't already have it, the Pod would end in `ErrImagePull`.

---

## 3. Labels: who is allowed to find whom

```
Deployment selector  app=guestbook-api  ──▶ which Pods it counts and owns
Pod template labels  app=guestbook-api  ──▶ what each new Pod gets
Service selector     app=guestbook-api  ──▶ which Pods get traffic
```

All three strings must agree. Kubernetes validates only the first-to-second pair; a Service typo is accepted silently and yields zero endpoints **(my run)**.

---

## 4. Service

**Full object** (second object in `k8s/api.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: guestbook-api
spec:
  selector:
    app: guestbook-api       # send traffic to READY Pods with this label
  ports:
    - port: 80               # the port other Pods call:  http://guestbook-api:80
      targetPort: 3000       # the port the container listens on
```

- No `type` given, so it is **ClusterIP** (docs: the default): reachable only inside the cluster.
- Inside the cluster the name `guestbook-api` resolves to it (`guestbook-api.default.svc.cluster.local` is the full form).
- `port` vs `targetPort`: callers use 80, the Flask app listens on 3000. The Service translates.
- Check it has Pods behind it: `kubectl get endpointslices -l kubernetes.io/service-name=guestbook-api`. (`kubectl get endpoints` still prints but the Endpoints API is deprecated since v1.33, docs.)

| Service type | Reachable from | Use |
|---|---|---|
| ClusterIP (default) | inside the cluster | Pod-to-Pod |
| NodePort | a port on every node | simple outside access |
| LoadBalancer | an external load balancer, if the platform provides one | cloud setups |
| Headless (`clusterIP: None`) | DNS returns the Pod IPs themselves, no virtual IP | StatefulSets (§9) |

I did not test NodePort or LoadBalancer; the table is from the docs.

---

## 5. ConfigMap

**Full object** (from `k8s/config.yaml`, first half):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: guestbook-config
data:
  DB_HOST: mysql          # = the Service name from §9, resolved by cluster DNS
  DB_PORT: "3306"         # values are strings, so numbers are quoted
  DB_NAME: guestbook
  DB_USER: guestbook
```

Because the Deployment uses `envFrom: configMapRef`, each key becomes an environment variable in the container. The app reads `DB_HOST` and gets `mysql`.

---

## 6. Secret

**Full object** (second half of `k8s/config.yaml`):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
stringData:                  # I write plain text here
  MYSQL_ROOT_PASSWORD: root
  DB_PASSWORD: devpass
```

- `stringData` is a convenience: the API server stores it base64-encoded under `data`. Writing `data:` myself would mean encoding first.
- **base64 is not encryption.** Anyone who can read the Secret can decode it in one command. Docs say Secrets are stored unencrypted in etcd by default unless encryption at rest is configured, and recommend restricting access.
- These passwords are throwaway development values. A real password must not be committed in a YAML file in git.
- Used by `secretKeyRef` (one key, §2) or by `envFrom: secretRef` (all keys).

---

## 7. How config gets into a container

```
ConfigMap guestbook-config ──envFrom──▶  DB_HOST, DB_PORT, DB_NAME, DB_USER  ─┐
Secret mysql-secret ──secretKeyRef──▶    DB_PASSWORD                         ─┴▶ container environment
```

If a referenced ConfigMap or Secret doesn't exist when the Pod starts, the Pod shows `CreateContainerConfigError`. My README: `kubectl apply -f k8s/` applies files alphabetically, the API Pods briefly started before `config.yaml`, and they recovered once it existed.

---

## 8. Changing config later

**Docs:** environment variables are set when a container starts. Updating a ConfigMap does **not** update the env vars of running Pods. To pick up new values:

```bash
kubectl rollout restart deployment/guestbook-api
```

(Values mounted as files behave differently; I don't use that.) I did not re-test this in my cluster.

---

## 9. StatefulSet (MySQL)

A Deployment's Pods are interchangeable and disposable. A database Pod is not: it needs the **same disk** back after a restart. A StatefulSet gives:
- fixed Pod names: `mysql-0`,
- one PersistentVolumeClaim per Pod, which survives the Pod being replaced,
- ordered start/stop.

**Full objects** (`k8s/mysql.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  selector:
    app: mysql
  ports:
    - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql          # the Service that gives this set its network name
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef: { name: mysql-secret, key: MYSQL_ROOT_PASSWORD }
            - name: MYSQL_DATABASE
              valueFrom:
                configMapKeyRef: { name: guestbook-config, key: DB_NAME }
            - name: MYSQL_USER
              valueFrom:
                configMapKeyRef: { name: guestbook-config, key: DB_USER }
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef: { name: mysql-secret, key: DB_PASSWORD }
          readinessProbe:
            exec:
              command: ["mysqladmin", "ping", "-h", "127.0.0.1"]
            initialDelaySeconds: 15
            periodSeconds: 5
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:        # one PVC created per Pod from this template
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

Notes:
- My `mysql` Service is a normal ClusterIP Service (it has no `clusterIP: None`), so `mysql` resolves to one virtual IP. A StatefulSet's `serviceName` is normally a **headless** Service per the docs; mine works because the API reaches it through the name `mysql` on port 3306 only. I did not test per-Pod DNS names like `mysql-0.mysql`.
- **Docs:** deleting a StatefulSet does **not** delete its PVCs. The data volume stays unless I delete the PVC myself (`kubectl get pvc`).
- Why `replicas: 1`: running several MySQL copies needs replication configured, and the StatefulSet does not do that for me.
- The `readinessProbe` runs a command inside the container (`exec`). Until it succeeds, the Pod is not Ready and the `mysql` Service sends it nothing.

---

## 10. Probes: three different questions

| Probe | Question | If it fails | I use it |
|---|---|---|---|
| **readiness** | "Can this Pod take traffic now?" | Removed from the Service's endpoints. **Not restarted** | API and MySQL |
| **liveness** | "Is it stuck?" | The container is **restarted** | API |
| **startup** | "Has it finished starting?" | Holds off the other two until it passes | not used |

(docs for all three rows.) My API's `/healthz` is used by both readiness and liveness. `initialDelaySeconds: 20` on liveness avoids restarting the API while it is still retrying its database connection on startup (`app.py` `init_db` retries 30 times).

Danger of liveness probes: a probe that fails because of a slow dependency restarts the Pod repeatedly. My `/healthz` is the app's own health endpoint.

---

## 11. Init container

Runs before the main container and must succeed first. Mine loops until `mysql:3306` accepts a connection:

```
until nc -z -w 1 mysql 3306; do sleep 1; done
```

Without it the API would start, fail to reach MySQL, and rely on its own retry loop. Docs: init containers run one at a time, in order, each to completion, before app containers start.

---

## 12. Resources

```yaml
resources:
  requests: { cpu: 50m, memory: 64Mi }   # what the scheduler reserves when choosing a node
  limits:   { memory: 128Mi }            # the cap
```

| Setting | What happens when exceeded (docs) |
|---|---|
| Memory **limit** | The container is killed: `OOMKilled`, exit code 137 |
| CPU **limit** | The container is **throttled** (slowed), not killed. I set no CPU limit |
| Request too large for every node | Pod stays `Pending` |

`50m` = 50 millicores = 5% of one CPU core. `64Mi` = 64 mebibytes.

---

## 13. Ingress

An **Ingress** is only a set of rules. Nothing acts on it until an **Ingress controller** is installed.

**Full object** (`k8s/ingress.yaml`):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: guestbook
spec:
  ingressClassName: nginx        # which controller should handle this
  rules:
    - host: localhost
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: guestbook-api
                port:
                  number: 80
```

**Status update (checked December 2026): Ingress NGINX is retired.** My old notes said "announced for retirement in March 2026". Per the Kubernetes project's announcement the retirement date was March 2026, so it now no longer receives releases or security fixes. The recommended direction is the **Gateway API** (the newer routing API). Consequences for me: the Ingress object is still valid Kubernetes, but the controller I used for the project is unmaintained. A new setup should use a different Ingress controller or Gateway API. I did not test Gateway API.

---

## 14. One request, end to end

```
curl http://localhost/entries
  1. Ingress controller (nginx) matches host localhost, path /        ← Ingress rule
  2. Sends it to Service guestbook-api:80                              ← Service
  3. Service forwards to one READY API Pod on port 3000                ← selector + readiness
  4. Flask reads DB_HOST=mysql (from ConfigMap) and connects to Service mysql:3306
  5. Service mysql forwards to Pod mysql-0
  6. MySQL reads/writes /var/lib/mysql, which is the PVC from volumeClaimTemplates
```

The API returns the Pod's hostname (`socket.gethostname()` in `app.py`), so repeated calls show different Pod names. That is how I saw load spread across the 3 replicas **(my run)**.

---

## 15. Mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Service selector typo | No error, zero endpoints | Check `get endpointslices` |
| Deployment selector ≠ template labels | `apply` rejected | Make them identical |
| ConfigMap changed, Pods not restarted | Old env values stay | `rollout restart` |
| Treating base64 as protection | Secret readable by decoding | Restrict access, enable encryption at rest |
| Local image + wrong pull policy | `ErrImagePull` | `IfNotPresent` + image present on node |
| `kubectl apply -f k8s/` order | Brief `CreateContainerConfigError` | Wait, or apply config first |
| Ingress without a controller | Nothing routes | Install a controller |
| Memory limit too low | `OOMKilled` | Raise the limit after checking real use |

---

## 16. Self-test

<details><summary>1. Why does a Deployment have both `selector` and `template.metadata.labels`?</summary>
The selector says which Pods it owns, the template labels are put on the Pods it creates. They must match. (§2)
</details>

<details><summary>2. A Service shows no error but returns nothing. What do I check?</summary>
Its selector against the Pod labels, via `get endpointslices`. (§3, §4)
</details>

<details><summary>3. What is the difference between `port` and `targetPort`?</summary>
`port` is what callers use on the Service, `targetPort` is the container's port. (§4)
</details>

<details><summary>4. I edited the ConfigMap. Why does the running API still have the old value?</summary>
Env vars are fixed at container start. Run `rollout restart`. (§8)
</details>

<details><summary>5. Why a StatefulSet for MySQL and not a Deployment?</summary>
Stable Pod name and a per-Pod volume that survives replacement. (§9)
</details>

<details><summary>6. Readiness vs liveness failure?</summary>
Readiness: removed from traffic. Liveness: container restarted. (§10)
</details>

<details><summary>7. What kills a container for memory, what only slows it for CPU?</summary>
Memory limit → OOMKilled. CPU limit → throttling. (§12)
</details>

<details><summary>8. Why might my Ingress project need changes for a new cluster?</summary>
The Ingress NGINX controller is retired; pick another controller or Gateway API. (§13)
</details>

---

## Sources

- [Ingress NGINX retirement announcement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
- [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) and [Endpoints deprecation](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/)
- [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Updating configuration via a ConfigMap](https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap/)
- [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) and [init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Resource management for containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- `k8s-guestbook/k8s/*.yaml`, `app/app.py`, `README.md`, journal weeks 19-21 for **(my run)** claims.
- Not available while rewriting: a live cluster. Nothing marked **(my run)** was re-executed.
