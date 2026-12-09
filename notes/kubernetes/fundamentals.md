# Kubernetes Fundamentals

Written to be read cold. Each section only uses words explained above it.
Companion: `objects.md` (the YAML for each object, using my guestbook project). Project log: `projects/k8s-guestbook.md`.

How I marked evidence:
- **(my run)**: something I did and observed on Docker Desktop's cluster (journal weeks 19-21). Not re-run when these notes were rewritten.
- **(docs)**: stated in the official Kubernetes documentation.
- **(schema-checked)**: a manifest validated against the Kubernetes 1.34 API schemas with `kubernetes-validate`. This proves the YAML is well-formed and uses real fields. It does not prove it behaves as intended.

---

## 1. The problem and the idea

**The problem:** Docker runs containers on **one machine**. Compose describes several containers, but still on one host, and starts them **once**. If a container dies, or the machine dies, nothing brings the system back to the shape I described.

**Kubernetes' answer:** I give it a description of what should exist ("3 copies of this container, reachable at this name"). It runs a set of programs that **keep comparing reality with that description, forever**, and fix any difference.

```
          I declare:  "3 copies of guestbook-api"
                                │
                                ▼
   ┌────────────────────── control loop (never stops) ──────────────────────┐
   │   look at reality ──▶ differs from the declaration? ──▶ act to fix it  │
   └─────────────────────────────────────────────────────────────────────────┘
```

Analogy: a thermostat. I set 21°C. It keeps measuring and heating or cooling. I never tell it "turn the heater on".

| | Docker | Compose | Ansible | Kubernetes |
|---|---|---|---|---|
| Runs containers | one machine | one machine | (configures machines) | **many machines** |
| Acts | when I run a command | at `up` | once per run, then stops looking | **continuously** |
| Replaces a dead container | no | no | only on the next run | **yes, automatically** |

What Kubernetes does **not** do: build images (Docker does that), or run containers itself. It hands that to a **container runtime** (containerd). Docker-built images work because images follow the OCI standard.

---

## 2. The core words

| Word | Meaning |
|---|---|
| **Cluster** | The whole Kubernetes system: control plane + nodes |
| **Node** | One machine (or VM) in the cluster that runs Pods |
| **Control plane** | The "brain" components that decide what should run where (§3) |
| **Pod** | The smallest unit. 1 or more containers that share a network address. **Disposable** |
| **Controller** | A program running one control loop (for example "keep 3 Pods") |
| **Manifest** | A YAML file describing objects |
| **Object** | A thing stored in the cluster: Pod, Deployment, Service… |
| **Deployment** | "Keep N identical Pods running, update them safely" |
| **ReplicaSet** | What a Deployment creates to keep the exact Pod count |
| **Service** | A stable name and address in front of changing Pods |
| **Label** | A key=value tag on an object (`app=guestbook-api`) |
| **Selector** | A rule "objects whose labels match this" |
| **Namespace** | A named grouping inside a cluster. The default is `default` |

My cluster: Docker Desktop's built-in Kubernetes. `kubectl get nodes` showed one node, `Ready`, named `desktop-control-plane`, so the "cluster" is itself a container **(my run)**.

---

## 3. What a cluster is made of

```
 ┌──────────────── CONTROL PLANE ─────────────────┐       ┌──────── WORKER NODE ────────┐
 │  API server  ◀── everything talks to this ──   │       │ kubelet            (agent)  │
 │  etcd        (database of desired state)       │ ◀───▶ │ container runtime (containerd)
 │  scheduler   (picks a node for each Pod)       │       │ kube-proxy   (Service rules) │
 │  controller manager (runs the control loops)   │       │  [ Pod ] [ Pod ] [ Pod ]     │
 └────────────────────────────────────────────────┘       └─────────────────────────────┘
        ▲
        └── kubectl (my command-line client)
```

| Where | Component | Job |
|---|---|---|
| Control plane | **API server** | The only front door. `kubectl` and every other component use it |
| Control plane | **etcd** | Stores the declared (desired) state |
| Control plane | **Scheduler** | Chooses a node for every new Pod |
| Control plane | **Controller manager** | Runs the control loops |
| Worker | **kubelet** | Makes sure the containers assigned to this node are running |
| Worker | **Container runtime** | Actually starts them (containerd) |
| Worker | **kube-proxy** | Sets up the forwarding rules that make Services work |

Key point: components **do not call each other**. Each one reads and writes records through the API server and reacts to what it sees. That is why the steps in §5 look like a relay.

---

## 4. Declarative model and the shape of every object

**Declarative** = I describe the **result**, not the steps. Compare with my Ansible notes: Ansible converges once per run and stops looking. Kubernetes never stops.

Every object has the same skeleton:

```yaml
apiVersion: apps/v1        # which API group and version defines this kind
kind: Deployment           # what type of object
metadata:
  name: guestbook-api      # its name (unique per kind and namespace)
spec:                      # what I WANT (I write this)
  replicas: 3
# status:                  # what IS true now (the cluster fills this in; I never write it)
```

- ConfigMap and Secret have `data` / `stringData` instead of `spec`.
- See any object's live state, including `status`: `kubectl get deployment guestbook-api -o yaml`.
- Look up any field's meaning: `kubectl explain deployment.spec.selector`.
- Create starter YAML without creating anything: `kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml`.

---

## 5. What `kubectl apply` really does

Applying a Deployment with 3 replicas **(my run, week 19)**:

```
kubectl apply -f deployment.yaml
   │
   ▼ 1. API server saves the Deployment in etcd.            No containers exist yet.
   ▼ 2. Deployment controller sees it, creates a ReplicaSet.
   ▼ 3. ReplicaSet controller sees 0 Pods but wants 3, creates 3 Pod records (no node yet).
   ▼ 4. Scheduler sees Pods without a node, writes a node name on each.
   ▼ 5. kubelet on that node sees a Pod assigned to it, tells containerd to pull and start.
        Status goes ContainerCreating → Running.
```

Everything above is records changing in the API server. The only step that touches a container is the last one.

---

## 6. Pods are disposable

- **Delete a Pod and a new one appears** within seconds, with a **new name and new IP** **(my run)**. The ReplicaSet controller saw 2 Pods, wanted 3, and created another record. The old Pod was not restarted: it is gone.
- Therefore **never address a Pod directly**. That is the reason Services exist (§7).
- **Ownership chain:** Deployment → ReplicaSet → Pods. Each Pod records its owner. Deleting the Deployment removes everything below it **(my run)**.
- **Pod name** = `<deployment>-<replicaset hash>-<random suffix>`, for example `web-7887448d46-94h5k`. The middle part is a hash of the Pod template (the Deployment adds a `pod-template-hash` label for this, docs).
- Exception: a **StatefulSet** gives Pods fixed names (`mysql-0`) because identity matters for databases (`objects.md` §9).

---

## 7. Labels, selectors and Services

Objects find each other by **labels**, never by name.

```
Deployment  ── selector: app=web ──▶ owns Pods with label app=web
Service     ── selector: app=web ──▶ sends traffic to READY Pods with label app=web
```

### The experiments I ran (week 20) and what they show

| I did | Result |
|---|---|
| Relabelled one Pod to `app=stranger` | The ReplicaSet no longer counted it and started a replacement. The relabelled Pod kept running as an **orphan**. It disappeared from the Service's endpoints at once |
| Relabelled it back | The ReplicaSet counted it again, saw too many Pods, and deleted the newest one |
| Changed a **Service** selector to a typo (`app: wbe`) | **No error.** The Service just had zero endpoints |
| Made a **Deployment** selector not match its own template labels | `apply` was rejected. The selector can't be changed after creation |

Docs agree on the first row: a ReplicaSet takes ownership of any Pod without a controller owner that matches its selector. So overlapping selectors are dangerous.

**The silent failure to remember:** Kubernetes checks that YAML is valid, not that a selector matches anything. A broken Service selector looks healthy and serves nothing. Check with:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=<service>
```

### What a Service is

Not a program or a container. It is:
1. a **record** (a fixed virtual IP + a DNS name),
2. a list of ready Pod IPs (`EndpointSlice`),
3. forwarding rules on every node (kube-proxy).

Inside the cluster, Pods use its **name**: `guestbook-api`, `guestbook-api.default`, or `guestbook-api.default.svc.cluster.local` (docs-style format `<service>.<namespace>.svc.cluster.local`). Only **Ready** Pods are listed (§10).

### Endpoints is deprecated

My older notes used `kubectl get endpoints`. **Docs:** the `Endpoints` API is deprecated since Kubernetes v1.33, and reading it prints a warning. Use `EndpointSlice`:

```bash
kubectl get endpointslices -l kubernetes.io/service-name=guestbook-api
```

---

## 8. Updates and rollbacks

```
Deployment (replicas: 3)
   ├─ ReplicaSet "…-aaa"  (old template, image 1.0)   3 → 2 → 1 → 0
   └─ ReplicaSet "…-bbb"  (new template, image 1.1)   0 → 1 → 2 → 3
```

**A rolling update** happens when the **Pod template** changes (image, env, probes, resources…). The Deployment creates a **second ReplicaSet** and shifts Pods over gradually. Pods are **replaced, never edited in place** **(my run)**.

Changing only `replicas` creates **no** new ReplicaSet. Docs: scaling does not trigger a rollout. My run: 3 → 5 kept the 3 existing Pods and added 2.

### How gradual: `maxSurge` and `maxUnavailable`
Defaults are **25% each** (docs). Percentages are computed from the replica count, **rounding down for `maxUnavailable` and up for `maxSurge`** (docs). So:

| Replicas | Extra Pods allowed (surge) | Pods allowed to be unavailable | Meaning |
|---|---|---|---|
| 3 (my guestbook) | 1 | 0 | At most 4 Pods exist, and 3 are always ready |
| 5 (my week-19 test) | 2 | 1 | At most 7 Pods exist, at least 4 ready |

### Watching and undoing

```bash
kubectl rollout status deployment/web      # watch it finish
kubectl rollout undo deployment/web        # go back to the previous ReplicaSet
kubectl rollout restart deployment/web     # replace all Pods without changing the YAML
```

**Gotcha: `rollout undo` does not change my YAML file.** It changes the live object only. If the file still says the new image, the next `kubectl apply` rolls forward again. Fix the file **(my run, kubectl itself warned about this)**.

`rollout restart` is the supported way to make Pods pick up changed ConfigMap or Secret values used as **environment variables**: docs say env vars of running Pods are not updated when the source changes (`objects.md` §8).

---

## 9. Setup (Docker Desktop)

1. Docker Desktop → Settings → Kubernetes → Enable. `kubectl` is bundled.
2. **Always check the target cluster before running anything:**

```bash
kubectl config current-context     # expected here: docker-desktop
kubectl get nodes                  # expected: one node, Ready
```

`kubectl` sends commands to whichever cluster the current **context** names. A wrong context means changing the wrong cluster.

3. In PowerShell, use `curl.exe` (plain `curl` is an alias for something else).

Local images: my image `guestbook-api:1.0` is in no registry. With `imagePullPolicy: IfNotPresent` the node must already have it. Docker Desktop shares the local Docker daemon, so it does. For `kind`: `kind load docker-image`. For minikube: `minikube image load`.

---

## 10. Commands

Pattern: `kubectl <verb> <type> <name>`

| Command | Does |
|---|---|
| `kubectl apply -f file.yaml` | Create or update everything in the file (also `-f folder/`) |
| `kubectl get pods` | List. Also `nodes`, `services`, `deployments`, `rs`, `endpointslices` |
| `kubectl get pods -o wide` | Add Pod IPs and nodes |
| `kubectl get pods --show-labels` | Add labels |
| `kubectl describe pod <name>` | Details, with **Events** at the bottom |
| `kubectl logs <pod>` | A container's output (`deploy/<name>` picks one Pod of that Deployment) |
| `kubectl logs <pod> --previous` | The previous run of a restarted container |
| `kubectl get events` | Recent cluster events |
| `kubectl delete -f file.yaml` / `delete pod <name>` | Delete |
| `kubectl scale deployment <name> --replicas=5` | Change the count |
| `kubectl label pod <name> app=stranger --overwrite` | Change a label |
| `kubectl exec -it <pod> -- sh` | A shell inside a container |
| `kubectl port-forward service/web 8080:80` | `localhost:8080` → port 80 until Ctrl+C (local:remote) |
| `kubectl explain <field path>` | Field documentation |
| `kubectl get <type> <name> -o yaml` | Full object including `status` |
| `kubectl create <type> ... --dry-run=client -o yaml` | Generate starter YAML |

---

## 11. Debugging

**Always the same order:** `get pods` → `describe pod` → `logs` → `get events`. Most problems are visible in these four.

| What I see | Usual meaning | Where to look |
|---|---|---|
| `Pending` | Not scheduled yet. Often not enough CPU/memory on any node (`FailedScheduling` event) | `describe pod` → Events |
| `ContainerCreating` | Image being pulled or storage being attached **(my run: it was an image pull)** | `describe pod` |
| `ErrImagePull` / `ImagePullBackOff` | The image name/tag is wrong, or the node can't reach/authenticate to the registry | `describe pod` → Events |
| `CrashLoopBackOff` | The container starts, crashes, restarts repeatedly | `logs <pod> --previous` |
| `CreateContainerConfigError` | The Pod references a ConfigMap or Secret that doesn't exist (yet). My README: applying `k8s/` alphabetically created the API before its config, and it recovered by itself | `describe pod` |
| `OOMKilled` (in describe, exit code 137) | The container exceeded its **memory limit** and the kernel killed it | `describe pod` |
| `READY 0/1` while `Running` | The **readiness probe** is failing, so the Pod gets no traffic (docs) | `describe pod`, `logs` |

Not every row above comes from the official docs: `CreateContainerConfigError` is from my own README, `OOMKilled` and the readiness row are in the docs, and the rest are widely documented troubleshooting guides.

---

## 12. Gotchas

- **Silent Service selector typo** (§7).
- **`rollout undo` ≠ editing the file** (§8).
- **`port-forward` to a Service tunnels to one Pod**, chosen when it starts. It tests neither load balancing nor a changed selector **(my run)**. Use `kubectl get endpointslices ...` for that.
- A `curl: (7) Failed to connect` after a selector change was just my stopped port-forward, not the broken selector **(my run)**. Check the cause before blaming the change.
- **Check the context first** (§9).
- `kubectl apply -f k8s/` applies files in **alphabetical** order, so objects can briefly reference things not created yet.

---

## 13. Self-test

<details><summary>1. Why can't Compose replace Kubernetes?</summary>
Compose is single-host and acts once. Kubernetes spans machines and continuously corrects drift. (§1)
</details>

<details><summary>2. I delete one Pod of a Deployment. What happens and why?</summary>
A new Pod with a new name appears. The ReplicaSet controller sees fewer Pods than wanted and creates a record. (§5, §6)
</details>

<details><summary>3. List the four things kubectl apply touches before a container starts.</summary>
API server/etcd record, ReplicaSet, Pod records, scheduler's node assignment. Then the kubelet starts it. (§5)
</details>

<details><summary>4. A Service has no endpoints and no error. First suspect?</summary>
Its selector doesn't match any Pod's labels. (§7)
</details>

<details><summary>5. Which edits trigger a rolling update, and which don't?</summary>
Pod template changes do. Changing only replicas does not. (§8)
</details>

<details><summary>6. How many Pods exist at most during a rollout of 3 replicas with default settings?</summary>
4 (surge 1, unavailable 0). (§8)
</details>

<details><summary>7. rollout undo worked, then the bug returned after my next apply. Why?</summary>
The YAML file still had the bad version. (§8)
</details>

<details><summary>8. Why check kubectl config current-context?</summary>
Commands go to whichever cluster the context names. (§9)
</details>

---

## Sources

- [Ingress NGINX retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) (referenced in `objects.md`).
- [Endpoints deprecation, v1.33](https://kubernetes.io/blog/2025/04/24/endpoints-deprecation/)
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) and [rolling updates](https://kubernetes.io/docs/tasks/run-application/update-deployment-rolling/): scaling is not a rollout; surge/unavailable rounding; `rollout undo`.
- [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/): adoption by selector.
- [Probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/) and [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/).
- [Updating configuration via a ConfigMap](https://kubernetes.io/docs/tutorials/configuration/updating-configuration-via-a-configmap): env vars not updated; `rollout restart`.
- Journal weeks 19-21 and `k8s-guestbook/README.md` for everything marked **(my run)**.
- Not available while rewriting: a live cluster. Nothing marked **(my run)** was re-executed.
