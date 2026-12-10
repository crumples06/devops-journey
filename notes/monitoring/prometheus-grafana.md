# Monitoring Stack in My Ansible Project (node_exporter + Prometheus + Grafana)

Written to be read cold. Read `fundamentals.md` first for the words metric, scrape, target, `up`, PromQL.
Project log: `projects/ansible-devops-infra.md`. Related: `ansible/fundamentals.md` (roles, templates, handlers), `ansible/vault.md`, `process-management.md`.

How I marked evidence:
- **(tested)**: I ran it while rewriting these notes with the project's exact versions (node_exporter 1.10.2, Prometheus 3.12.0) and my real role files.
- **(my run)**: from journal week 15 and the role README. Not re-run.
- **(docs)**: official or vendor documentation (Sources at the bottom).
- **Grafana was not tested**: its download host was blocked in the test environment.

---

## 1. What I built

```
 web1, web2, loadbalancer, db, monitoring     ← every host runs node_exporter  (:9100)
                    │ scraped every 15 s
                    ▼
 monitoring host:  Prometheus (:9090)  ──datasource──▶  Grafana (:3000)  ──▶ my browser
```

Playbook mapping (`playbook.yaml`):

| Play | Roles applied |
|---|---|
| `web` | web, hardening, **node_exporter** |
| `loadBalancer` | loadBalancer, hardening, **node_exporter** |
| `db` | db, hardening, **node_exporter** |
| `monitoring` | **monitoring** (Prometheus + Grafana), hardening, **node_exporter** |

Why two roles: `node_exporter` is a **runs-everywhere** concern, like `hardening`. `monitoring` is **runs-once, knows about everything**. Keeping them apart means adding a host only needs one new line in the inventory.

Compose detail: only the `monitoring` container publishes a port (`3000:3000`), so Grafana is the only thing reachable from my laptop. Everything else talks over the `ansible_net` Docker network.

---

## 2. The node_exporter role

Tasks, in order: download the tarball → extract to `/tmp` → copy the binary to `/usr/local/bin/node_exporter` → copy an init script to `/etc/init.d/node_exporter` → `service node_exporter start`.

- The tarball holds `node_exporter`, `LICENSE`, `NOTICE` **(tested)**.
- The start task uses `command:` with `changed_when: true`, so it **always reports "changed"**. That is the cost of not having a `service`/`systemd` module that works without an init system (`ansible/fundamentals.md`, idempotency).
- **It runs as root.** node_exporter itself prints a warning at startup that it "is designed to run as unprivileged user, root is not required" **(tested)**. My init script has no `--chuid`, so root is what I get.

---

## 3. Prometheus config generated from the inventory

Template `prometheus.yml.j2`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets:
{% for host in groups['web'] + groups['loadBalancer'] + groups['db'] %}
          - '{{ host }}:9100'
{% endfor %}
```

Rendered with a sample inventory **(tested)**:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets:
          - 'web1:9100'
          - 'web2:9100'
          - 'loadbalancer:9100'
          - 'db:9100'
```

(My test used `localhost` for `web1`; the shape is identical.) `promtool check config` returned `SUCCESS` for it.

How it works: `groups['web']` is the list of hosts in the `[web]` inventory group. `+` joins lists. Add a host to the inventory, rerun the playbook, and Prometheus gains a target. The same trick builds the nginx `upstream` block in the `loadBalancer` role.

**Gap I found:** the loop lists `web`, `loadBalancer` and `db`, **not `monitoring`**. I added a `monitoring` group to the test inventory and it did **not** appear in the output **(tested)**. But the playbook installs node_exporter on the monitoring host too. So that host exports metrics and nobody collects them. My journal's "all four targets up" matches: web1, web2, loadbalancer, db. Fix if wanted: add `+ groups['monitoring']` to the loop.

Why `{{ host }}` works as an address: Prometheus resolves `web1` through Docker's built-in DNS on the shared network (`docker/networking.md`). When a name does not resolve, the target shows `down` with `lookup web2 ... no such host` **(tested)**.

---

## 4. Starting daemons without systemd

My containers have no init system (`sshd -D` is PID 1), so the Ansible `systemd`/`service` modules cannot manage daemons. Instead each daemon gets a small SysV-style script in `/etc/init.d/` that uses **`start-stop-daemon`**:

```
service prometheus start
   └─ runs /etc/init.d/prometheus start
        └─ start-stop-daemon --start --background --make-pidfile --pidfile /var/run/prometheus.pid --exec /usr/local/bin/prometheus -- <args>
              → forks the daemon into the background and writes its PID to the pidfile
```

- `--background`: detach and return immediately.
- `--make-pidfile`: write the PID to the pidfile (for daemons that don't write their own).
- Later `stop` finds the process by that pidfile.

### Three weaknesses in my scripts, found by running them

I installed my exact `node_exporter.init` and `prometheus.init` and exercised them **(tested)**.

**1. Failures are invisible.** The scripts end with `exit 0`, and `--background` returns before the daemon has parsed its config. With a deliberately broken `prometheus.yml`:

| What I expected | What happened |
|---|---|
| `service prometheus start` fails | It printed nothing and returned **0** |
| A running process | **None** was running |
| A log with the reason | **No log**: the daemon's output is discarded |
| No leftover state | A **stale pidfile** remained |

To see the real reason I had to run the binary in the foreground, as I did in week 15: `prometheus --config.file=... ` printed `yaml: line 7: did not find expected key`. Starting node_exporter twice also returns 0 ("already running" is only printed).

**2. The shebang is `#!bin/bash` (no leading slash).** It is a *relative* path. Results **(tested)**:

| How the script was run | Result |
|---|---|
| `service prometheus start` | Works |
| `cd / && /etc/init.d/prometheus start` | Works |
| `cd /tmp && /etc/init.d/prometheus start` | **Fails**: `cannot execute: required file not found` (exit 127) |

It works through `service` only because `service` changes to `/` first, so `bin/bash` happens to resolve to `/bin/bash`. Correct form: `#!/bin/bash`.

**3. The usage message is misspelled:** `{start|stop\restart}`.

### A tested fix

This version fixes all three, logs the daemon's output, and makes `service ... start` return non-zero when the daemon dies. Tested with a good config (rc 0, process running, stop works) and a bad config (rc 1, message printed, no stale pidfile, reason in the log):

```bash
#!/bin/bash
NAME=prometheus
DAEMON=/usr/local/bin/prometheus
PIDFILE=/var/run/prometheus.pid
LOGFILE=/var/log/prometheus.log
ARGS="--config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus/"

start() {
    start-stop-daemon --start --background --make-pidfile --pidfile "$PIDFILE" \
        --startas /bin/bash -- -c "exec $DAEMON $ARGS >> $LOGFILE 2>&1" || return 1
    sleep 2                                   # give it time to crash on a bad config
    if ! start-stop-daemon --status --pidfile "$PIDFILE"; then
        echo "$NAME failed to start, see $LOGFILE" >&2
        rm -f "$PIDFILE"
        return 1
    fi
}
stop() {
    start-stop-daemon --stop --pidfile "$PIDFILE" --retry 5 && rm -f "$PIDFILE"
}
case "$1" in
    start)   start ;;
    stop)    stop ;;
    restart) stop; start ;;
    *) echo "Usage: $0 {start|stop|restart}" >&2; exit 2 ;;
esac
```

How it differs: `--startas /bin/bash -- -c "exec ... >> log 2>&1"` runs the daemon through a shell only to attach the log redirect (`exec` replaces the shell, so the pidfile holds the daemon's PID). The `sleep 2` + `--status` check turns a silent crash into a failure. `stop` returns 1 when nothing is running (tested, harmless). The script does not `exit 0` unconditionally.

### Line endings (CRLF)

If a script was saved on Windows, line 1 becomes `#!/bin/bash\r`. **(tested)** `service` then prints `env: '/etc/init.d/prometheus': No such file or directory` (rc 127). Running it directly prints `cannot execute: required file not found`. Both say "no such file" about a file that exists: the missing thing is the interpreter `bash\r`.

| Check | Command |
|---|---|
| See hidden characters | `cat -A script \| head -1` shows `^M$` |
| Fix | `sed -i 's/\r$//' script` |
| Prevent | `.gitattributes`: `*.init text eol=lf` (see `git.md`) |

---

## 5. The monitoring role (order of tasks)

1. Download and extract Prometheus. Copy `prometheus` and `promtool` to `/usr/local/bin`. Create `/etc/prometheus` and `/var/lib/prometheus`.
2. Render `prometheus.yml` (notifies handler `restart prometheus`). Deploy init script. `service prometheus start`.
3. Add the Grafana apt repository with `deb822_repository`, install `grafana`.
4. Deploy the datasource file, the Grafana init script, create `/run/grafana`.
5. Start Grafana, then **wait for `/api/health` to return 200** (retries 15 × 3 s). This avoids acting before Grafana is ready.
6. Create `/var/lib/grafana/plugins`, install plugins only if `grafana cli plugins ls` does not list them.
7. Download community dashboard 1860 ("Node Exporter Full") and deploy the dashboard provider file.

Housekeeping: `tasks/main.yml` contains the **same "Deploy datasource provisioning file" task three times in a row**. It is harmless (the second and third report "ok") but is leftover from editing and can be deleted.

Prometheus 3.12.0 tarball holds `LICENSE`, `NOTICE`, `prometheus`, `prometheus.yml`, `promtool` **(tested)**. There is **no `consoles` or `console_libraries` directory**, matching my week-15 finding; older install guides still tell you to copy them.

---

## 6. Grafana provisioning (no clicking)

Grafana reads provisioning files from `/etc/grafana/provisioning/` and applies them at startup (docs: "to add or update during startup").

Datasource (`datasource.yml.j2`):

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://localhost:9090
    isDefault: true
    editable: true
```

`localhost` works because Prometheus and Grafana run in the **same container**.

Dashboard provider (`dashboard.yml.j2`) tells Grafana to load every JSON file in `/etc/grafana/provisioning/dashboards` and re-scan every 30 s (`updateIntervalSeconds: 30`). The community dashboard JSON is downloaded into that folder.

Checks **(my run)**: `GET /api/health` → 200 when up. `GET /api/datasources` returning `[]` means the datasource file did not register.

### The admin password is read only once

`admin_password` in `grafana.ini` is applied when the admin account is **first created**. After the database exists, editing the config and restarting does nothing. My week-15 run showed this; a Grafana configuration template also comments that the password "can be changed before first start of grafana, or in profile settings". To change it later use `grafana cli admin reset-admin-password <new>` (from my role README; not re-tested) or delete `/var/lib/grafana/grafana.db` to re-bootstrap.

A related trap from my run: I renamed `admin_password` to `grafana_admin_password` in one place only. The template rendered an empty value and Grafana silently used `admin`/`admin`. After a rename, search for **every** reference.

The password itself comes from Ansible Vault: `roles/monitoring/vars/vault.yml` (`vault_admin_password`) → `vars/main.yml` (`grafana_admin_password: "{{ vault_admin_password }}"`) → `grafana.ini.j2`. The play must list `vars_files: roles/monitoring/vars/vault.yml` because Ansible only auto-loads a role's `vars/main.yml` (`ansible/vault.md`).

---

## 7. Troubleshooting table

| Symptom | Real cause | How I found / confirm it |
|---|---|---|
| `service X start` says "No such file or directory" but the file exists | CRLF in line 1 (`bash\r`) | `cat -A` shows `^M`; **tested** |
| `service X start` returns 0 but nothing runs | Daemon crashed after being backgrounded (bad config) | Run the binary in the foreground; `promtool check config` |
| Init script works via `service`, fails when run directly | Relative shebang `#!bin/bash` | **tested** |
| `did not find expected key` | YAML sibling keys not aligned | `promtool check config`; `cat -n` the **rendered** file, not the template. **tested** |
| `field job name not found in type config.ScrapeConfig` | Typo `job name` instead of `job_name` | `promtool`. **tested** (a different message from the indentation error) |
| Grafana: pidfile permission denied | `--make-pidfile` created it as root before `--chuid` dropped privileges, and Grafana writes its own pidfile | **my run**: drop `--make-pidfile` for Grafana |
| Grafana cannot read provisioning file | File deployed `mode 0640` but owned by `root:root` | **my run**: set `owner`, `group` and `mode` together |
| `/api/datasources` returns `[]` | The templated file rendered as 0 bytes | **my run**: check the file's contents |
| `grafana cli plugins ls`: no such directory | `/var/lib/grafana/plugins` is normally made by the package's postinst | **my run**: add a `file` task |
| Admin login keeps the old password | Password only applied on first start | **my run**; see §6 |
| A target shows `down`, others `up` | Name doesn't resolve, exporter not running, or wrong port | Targets page error text, `curl host:9100/metrics`. **tested** |
| All hosts' CPU/memory graphs look identical | Containers expose the host's CPU/memory | `fundamentals.md` §7. **tested** |

The rule behind the Grafana rows: **anything root creates that a non-root service must read or write needs explicit `owner` and `group`, not just mode bits.** And what systemd and apt postinst scripts create invisibly (runtime dirs, plugin dirs) must be created by hand here.

---

## 8. Not done

- **Alertmanager**: skipped on purpose. Without it nothing sends a notification; this stack only draws graphs.
- The kill-and-recover demo, the runbook and the architecture README **are done** (corrected: an older version of this note listed them as open). They are in the Infra-Showcase repo as `incident-runbook-web1-demo.md`, `case-study-multi-tier-infra.md` and `README.md`. See [../projects/ansible-devops-infra.md](../projects/ansible-devops-infra.md) for what the demo showed and how failover really works.
- Still true: node_exporter reports `web1` as healthy while nginx on it is stopped, because they are separate processes. Only a check against nginx itself would catch that.

---

## 9. Self-test

<details><summary>1. Which host runs node_exporter, and which runs Prometheus and Grafana?</summary>
Every host runs node_exporter. Only the monitoring host runs Prometheus and Grafana. (§1)
</details>

<details><summary>2. How does Prometheus learn about a new host I add to the inventory?</summary>
The template loops over inventory groups, so a rerun of the playbook regenerates the target list. The monitoring group is not in the loop. (§3)
</details>

<details><summary>3. `service prometheus start` printed nothing and returned 0, yet Prometheus is not running. Why, and what is the fastest check?</summary>
--background returns before the daemon parses its config and the script always exits 0. Run `promtool check config` or run the binary in the foreground. (§4)
</details>

<details><summary>4. Why can the init script work through `service` but not when run directly?</summary>
`#!bin/bash` is relative; `service` runs from `/`. (§4)
</details>

<details><summary>5. I changed `admin_password` in grafana.ini and restarted. Login still uses the old one. Why?</summary>
It is only read when the admin account is first created. (§6)
</details>

<details><summary>6. Why did Grafana fail to read a provisioning file that Ansible deployed with mode 0640?</summary>
It was owned by root:root and the grafana user was not in that group. Set owner and group too. (§7)
</details>

<details><summary>7. Why are the CPU graphs the same on every host?</summary>
Containers expose the host's CPU and memory to node_exporter. (§7 and fundamentals §7)
</details>

---

## Sources

- Prometheus docs: [first steps](https://prometheus.io/docs/tutorials/getting_started/), [command-line flags](https://prometheus.io/docs/prometheus/latest/command-line/prometheus/).
- Grafana docs: [provisioning](https://grafana.com/docs/grafana/next/administration/provisioning/) (files applied at startup). The first-start-only admin password is confirmed by my own run and by a [Grafana configuration template comment](https://gitlab.archlinux.org/archlinux/infrastructure/-/raw/66c4994c1eb7aa48181d7ae2a623eecd868f8175/roles/grafana/templates/grafana.ini.j2). I did not retrieve the official page for that setting.
- Pushgateway port and Alertmanager context: [Prometheus and Grafana architecture write-up](https://jinwonmin.github.io/en/posts/prometheus-grafana-part01-ch02).
- `start-stop-daemon` behaviour: tested with version 1.22.6 (Debian dpkg).
- Journal week 15 and `Infra-Showcase/control/roles/*` for everything marked **(my run)** and for the file contents quoted above.
