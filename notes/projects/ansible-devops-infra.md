# Project: Ansible DevOps Infra (repo `Infra-Showcase`)

**What this note is for:** if you come back in a few months and have forgotten this project, read this file top to bottom. It tells you what the project is, how to run it from nothing, why it is built the way it is, and what is still wrong with it.

Evidence labels used below:

- **(tested)**: I ran it in my sandbox while writing this note.
- **(my run)**: from your journal or repo docs. I did not re-run it.
- **(docs)**: official documentation.

Concepts used here are explained in: [../ansible/fundamentals.md](../ansible/fundamentals.md), [../ansible/vault.md](../ansible/vault.md), [../ci-cd/github-actions.md](../ci-cd/github-actions.md), [../docker/compose.md](../docker/compose.md), [../monitoring/prometheus-grafana.md](../monitoring/prometheus-grafana.md), [../networking/reverse-proxy.md](../networking/reverse-proxy.md).

---

## 1. The problem and the idea

**Problem:** show that one Ansible playbook can build a whole multi-tier setup (load balancer, web servers, database, monitoring) from nothing, repeatably, with no cloud account.

**Idea:** use Docker containers as if they were servers. Ansible connects to them over SSH, exactly as it would to real machines. One command rebuilds everything.

## 2. The picture

```
              control  (runs ansible-playbook)
                 |  SSH
   +-------------+------------+-----------+------------+
   |             |            |           |            |
loadbalancer    web1         web2         db       monitoring
 (nginx)       (nginx)      (nginx)     (MySQL)   (Prometheus + Grafana)

Every host also runs: node_exporter (port 9100) and hardened sshd.
Browser/curl --> loadbalancer --> web1 or web2
```

Five managed hosts plus the `control` container. The `monitoring` host publishes Grafana on port 3000 **(my run, from `docker-compose.yml`)**.

## 3. Words you need

| Word | Meaning here |
|---|---|
| control node | The container where `ansible-playbook` runs. Hosts are never configured from your laptop directly. |
| managed host | A container (`web1`, `web2`, `db`, `loadbalancer`, `monitoring`) with only `openssh-server`, `python3` and `sudo`. |
| role | A folder of tasks for one job: `web`, `loadBalancer`, `db`, `hardening`, `node_exporter`, `monitoring`. |
| inventory | `inventory.ini`: which hosts exist and which group each is in (`web`, `lb`, ...). |
| vault | Encrypted file for secrets: `vars/vault.yml`. See [../ansible/vault.md](../ansible/vault.md). |
| bootstrap credentials | The temporary SSH password (`ansible`) used only for the first run, before key-only login exists. |

## 4. Why containers behave differently from real servers

This is the single biggest source of confusion in the project.

- **There is no systemd inside the containers.** `sshd` is PID 1. Ansible's `service`/`systemd` modules therefore cannot be used the usual way, so daemons (nginx, MySQL, node_exporter, Prometheus) are started with SysV-style init scripts using `start-stop-daemon` **(my run)**.
- **You must never restart `sshd`.** It is PID 1; if it exits, the container stops. That is why the hardening role uses a **reload** handler, not restart **(my run)**.
- A script that ends with `exit 0` hides failures, and a script with the shebang `#!bin/bash` (no leading slash) only works when launched from `/`. I reproduced both: `service` runs scripts from `/`, so it worked, and running the same script from another directory failed **(tested)**. Details and the fixed script are in [../monitoring/prometheus-grafana.md](../monitoring/prometheus-grafana.md).

## 5. Run it from cold

These commands are what the CI pipeline runs, so they are the known-good sequence **(my run: from `.github/workflows/Test_Connection.yml`)**:

```bash
# 1. build and start all containers; --wait blocks until healthchecks pass
docker compose up --build --wait

# 2. configure everything from inside the control container
docker exec control ansible-playbook -i inventory.ini playbook.yaml \
    --vault-password-file vault_pass.txt

# 3. prove load balancing: both backends must appear
for i in $(seq 10); do curl -s loadbalancer; done | sort | uniq -c   # run where 'loadbalancer' resolves

# 4. tear down
docker compose down
```

How to read this: step 1 only creates empty "servers". Step 2 is where Ansible installs and starts everything. Step 3 is the acceptance test. In CI the vault password is written to `vault_pass.txt` from a GitHub secret passed via `env:`, and teardown uses `if: always()` so it runs even after a failure.

## 6. What each role does

| Role | Hosts | Does |
|---|---|---|
| `web` | web1, web2 | installs nginx; templates `index.html.j2`, whose page title includes `inventory_hostname`, so you can see which backend answered |
| `loadBalancer` | loadbalancer | nginx with an `upstream` block built from `groups['web']` and `least_conn` |
| `db` | db | MySQL; uses `community.mysql` modules with `login_unix_socket`; creates the user with `host: "%"` so other containers can connect |
| `hardening` | all | key-only SSH, `PermitRootLogin prohibit-password`, handler `reload ssh` |
| `node_exporter` | all | metrics on port 9100 |
| `monitoring` | monitoring | Prometheus + Grafana |

### The secrets chain (easy to forget)

```
vars/vault.yml   (encrypted, holds the real values)
      |
vars/main.yml    (plain, refers to the vault names)
      |
vars_files: in the play   (loads them)
```

Why two files: `main.yml` shows which variables exist; only `vault.yml` is encrypted. Full explanation: [../ansible/vault.md](../ansible/vault.md).

## 7. How failover really works (correction)

The repo's runbook (`incident-runbook-web1-demo.md`) explains the demo like this **(my run)**: stop nginx on `web1`; baseline responses alternate web1/web2; during the outage all 5 responses come from web2; `curl -v` straight to web1 shows *connection refused*; after restart both serve again. Its conclusion credits `least_conn`.

**That conclusion is not correct.** `least_conn` only chooses *which* backend gets a request. Skipping a dead backend is nginx's default passive failover. I tested this locally with nginx and two Python backends **(tested)**:

| Situation | Result |
|---|---|
| both up | responses alternate A, B |
| one backend stopped | every request still returns 200, served by the other one |
| both stopped | 502; error log says "Connection refused" |
| backend restarted | the load balancer kept sending everything to the other backend for about 12 seconds, then A served again |

The ~12 s matches the documented defaults: `max_fails=1` and `fail_timeout=10s`. After one failed attempt nginx treats the server as unavailable for 10 s **(docs: [nginx admin guide](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-health-check/))**. With a single server in an upstream group these two parameters are ignored and the server is never marked down **(docs)**. I only measured one run; treat "about 12 s" as an observation, not a guaranteed number.

Two more things from the same test **(tested)**: without `proxy_set_header`, a backend sees `Host: web_backend` (the upstream name) and no client IP; and passive failover costs the first unlucky request an attempt on the dead server, it does not pre-check health.

**What monitoring can and cannot see.** The demo found that node_exporter shows `web1` as healthy while nginx is stopped. That is expected: node_exporter measures the machine, not nginx **(my run)**.

## 8. Mistakes and gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `ansible_password=ansible` is uncommented in `inventory.ini` | it is needed for the first run, before keys exist (the hardening README says so); the main README says it is commented out by default | pick one truth and make both docs agree; remove the password after bootstrap **(my run: repo files disagree)** |
| `StrictHostKeyChecking=no` in `ansible_ssh_common_args` | convenience for rebuilding containers whose host keys change | acceptable in a throwaway lab; never on real hosts |
| the `web` README says ufw is installed | the tasks file does not install it | README is wrong, or the task is missing **(my run)** |
| the old note said the monitoring host has roles `monitoring, node_exporter` | the play also applies `hardening` | corrected above |
| the old note's "Remaining" list: demo, runbook, README | all three exist in the repo | corrected; see [../monitoring/prometheus-grafana.md](../monitoring/prometheus-grafana.md) §8 |
| service "started" but not running | init script ends with `exit 0` or has `#!bin/bash` | run the binary in the foreground to see the real error |
| container exits during hardening | `sshd` restarted | use `reload`, never restart |
| Prometheus does not scrape the monitoring host | the `monitoring` group is not in the scrape loop **(tested earlier against the config)** | add the group to the loop if you want it |

## 9. Still open

- Reconcile the two READMEs about the bootstrap password.
- Fix the `ufw` claim in the `web` role README.
- No Alertmanager: the stack draws graphs but notifies nobody.
- node_exporter inside a limited container still reports the **host's** memory and CPU count **(tested)**, so per-container resource graphs are misleading.

## 10. Self-test

<details><summary>1. Why can't you use the normal service module for nginx here?</summary>
There is no systemd; sshd is PID 1. Daemons start through init scripts. (§4)
</details>

<details><summary>2. Why does the hardening role reload instead of restart sshd?</summary>
Restarting would stop PID 1 and the container with it. (§4)
</details>

<details><summary>3. Which setting makes traffic skip a dead web server: least_conn?</summary>
No. It is nginx's default passive failover (`max_fails=1`, `fail_timeout=10s`). `least_conn` only picks among healthy servers. (§7)
</details>

<details><summary>4. Why does Grafana show web1 healthy while its nginx is stopped?</summary>
node_exporter is a separate process and measures the machine, not nginx. (§7)
</details>

<details><summary>5. What are the four commands to rebuild from cold?</summary>
`docker compose up --build --wait`, `docker exec control ansible-playbook ...`, the curl loop, `docker compose down`. (§5)
</details>

## Sources

- Repo files: `Infra-Showcase/README.md`, `incident-runbook-web1-demo.md`, `case-study-multi-tier-infra.md`, `inventory.ini`, `docker-compose.yml`, role READMEs, `.github/workflows/Test_Connection.yml`.
- nginx failover and defaults: https://docs.nginx.com/nginx/admin-guide/load-balancer/http-health-check/ and https://tengine.taobao.org/nginx_docs/en/docs/http/ngx_http_upstream_module.html
- **Not re-run:** the Docker/Ansible/CI pipeline itself (Docker Hub was blocked in my sandbox), MySQL tasks, Grafana.
