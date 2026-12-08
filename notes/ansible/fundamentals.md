# Ansible Fundamentals

Written to be read cold. Start at the top: each section only uses words explained above it.
Examples come from my two projects: **Infra-Showcase** (web, load balancer, db, monitoring) and **segmented-bastion-ca** (SSH certificates). Secrets are in `vault.md`.

---

## 1. What Ansible is

**The problem:** I have several machines. Each needs packages installed, config files written and services started. Doing it by hand over SSH is slow, and the machines end up slightly different.

**Ansible's answer:** I describe *what each machine should look like* in YAML files. Ansible connects to the machines and makes them match.

```
   CONTROL NODE                        MANAGED NODES
   (Ansible is installed here)         (the machines being configured)

   control container  ───── SSH ─────▶ web1
   - inventory         ───── SSH ─────▶ web2
   - playbook          ───── SSH ─────▶ loadbalancer, db, monitoring
```

- Nothing Ansible-specific is installed on managed nodes. They need SSH and Python (see my `dockerfile`: `openssh-server python3 sudo`).
- I **push** from the control node. The managed nodes don't pull anything.

---

## 2. The core words

| Word | Meaning | Question it answers |
|---|---|---|
| **Inventory** | List of managed machines, sorted into groups | *Which machines exist?* |
| **Module** | A ready-made tool for one kind of job (`apt`, `copy`, `service`) | *What tool does the work?* |
| **Task** | One call to one module, with arguments | *What is one step?* |
| **Play** | "Run these tasks on these hosts" | *Who gets which steps?* |
| **Playbook** | A YAML file holding one or more plays | *What is the whole job?* |
| **Role** | A folder that packages tasks and their files for reuse | *How do I avoid repeating myself?* |

The smallest complete playbook (`first_playbook.yml`):

```yaml
- name: Install and optionally start a package   # a PLAY
  hosts: web                                     # who: the "web" group
  become: true                                   # use sudo
  vars:
    package_name: nginx
  tasks:
    - name: Install package                      # a TASK
      apt:                                       # the MODULE
        name: "{{ package_name }}"               # {{ }} = insert a variable
        state: present                           # desired state: installed
        update_cache: true                       # like `apt update` first

    - name: Start package service
      service:
        name: "{{ package_name }}"
        state: started
```

Note the wording: `state: present` / `started` describe a **result**, not a command.

---

## 3. Running it and reading the output

```bash
ansible-playbook -i inventory.ini playbook.yaml
#                 └ which machines └ what to do
```

If `-i` is forgotten (and no config file names an inventory), the result is `Could not match supplied host pattern`.

| Status | Meaning |
|---|---|
| `ok` | Already in the desired state, or a read-only step ran |
| `changed` | Ansible modified something |
| `skipped` | A `when:` condition was false |
| `failed` | The task errored. That host gets no further tasks |
| `unreachable` | Could not connect (SSH, key, password, network) |

Order of execution: plays run top to bottom. Inside a play, a task runs on all targeted hosts, then the next task starts. Before the first task, **Gathering Facts** collects information about each host, so an SSH problem usually shows up there.

Useful flags:

```bash
--syntax-check          # parse only
--check --diff          # dry run, show what would change (command/shell tasks are skipped)
--limit web1            # only this host
-v / -vvv               # more detail (-vvv helps with SSH problems)
-e force_renew=true     # set a variable from the command line
```

One-off command without a playbook (called **ad-hoc**), good for checking reality:

```bash
ansible -i inventory.ini web -m ping
ansible -i inventory.ini db -b -a "service mysql status"     # -b = become
```

---

## 4. Inventory

My `inventory.ini`:

```ini
[web]
web1
web2

[loadBalancer]
loadbalancer

[db]
db

[monitoring]
monitoring

[all:vars]                    # variables for every host
ansible_user=ansible          # log in as this user
ansible_password=ansible      # only needed for the FIRST run on fresh containers
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
ansible_ssh_private_key_file=ssh_keys/ansible_hardening_key
```

- `[web]` is a group. `hosts: web` in a play means web1 and web2.
- `all` is a built-in group containing every host.
- The names work as addresses here because Docker's network resolves container names.
- I have a group `db` and a host `db`, which gives `Found both group and host with same name`. It is a warning. Renaming the host to `db1` would remove it.
- `StrictHostKeyChecking=no` turns off host identity checking. Acceptable for throwaway lab containers only.

The same idea in YAML, with per-host variables (`inventory.yml`, SSH CA project):

```yaml
all:
  children:                   # sub-groups
    ssh_hosts:
      vars:
        ansible_user: admin
      hosts:
        bastion:
          host_principals: [bastion, localhost]   # only bastion has this value
        server1:
          host_principals: [server1]
```

---

## 5. Roles

**The problem:** one playbook holding every task for every machine gets long and repetitive.

**A role** is a folder with a fixed layout. Ansible knows what each sub-folder is for.

```
roles/web/
  tasks/main.yml        # the steps                       (loaded automatically)
  handlers/main.yml     # steps run only on change, §8    (loaded automatically)
  defaults/main.yml     # variables, easy to override     (loaded automatically)
  vars/main.yml         # variables, hard to override     (loaded automatically)
  templates/            # files with variables in them    (used by `template`)
  files/                # files copied unchanged          (used by `copy`)
  meta/main.yml         # role info and dependencies
```

Only **`main.yml`** is auto-loaded. `vars/vault.yml` sitting next to it is ignored unless I load it (see `vault.md`).

The playbook then just maps groups to roles (`playbook.yaml`, shortened):

```yaml
- hosts: web
  become: yes
  roles:
    - web              # runs roles/web/tasks/main.yml
    - hardening
    - node_exporter

- hosts: db
  become: yes
  vars_files:
    - roles/db/vars/vault.yml
  roles:
    - db
    - hardening
    - node_exporter
```

- web1 and web2 get identical setup from one `web` role.
- `hardening` is written once and used by all four plays.
- Roles run in the order listed.
- `ansible-galaxy init roles/NAME` creates the empty layout.

Large real applications usually aren't copied in through `files/`. The alternatives are git clone on the target, pre-built artifacts, or containers.

---

## 6. Tasks and modules

Modules used in my projects:

| Module | Does | Example use |
|---|---|---|
| `apt` | Install or remove packages | nginx, mysql-server |
| `service` | Start, stop, reload, enable services | nginx, ssh |
| `copy` | Put a file on the host, unchanged | init scripts |
| `template` | Fill in variables, then put the file on the host | `nginx.conf.j2` |
| `file` | Create directories, set owner and mode | `/etc/prometheus` |
| `lineinfile` | Ensure one line in a file | `PasswordAuthentication no` |
| `get_url` / `unarchive` | Download / extract | Prometheus tarball |
| `authorized_key` | Add an SSH public key for a user | hardening |
| `wait_for` / `uri` | Wait for a file or port / call a URL | MySQL socket, Grafana health |
| `fetch` | Copy a file **from** the host to the control node | host public keys |
| `command` | Run a program (no pipes or `&&`) | `step ...` |
| `shell` | Run through a shell (pipes work) | only when needed |

- Full names look like `ansible.builtin.apt` or `community.mysql.mysql_db` (**FQCN**: namespace.collection.module). Short names work for built-ins.
- A **collection** is an add-on bundle of modules: `ansible-galaxy collection install community.mysql`.
- Module documentation in the terminal: `ansible-doc lineinfile`.
- With `copy`, `src` is on the control node. Add `remote_src: true` when the source file is already on the managed node.

---

## 7. Idempotency

**Idempotent** = running it a second time changes nothing, because things are already correct. A second run should ideally show `changed=0`.

Most modules do this themselves: `apt state: present` checks whether the package is installed first. **`command` and `shell` cannot know** what the program did, so they report `changed` every time. I have to tell Ansible.

| Tool | Use when | Example |
|---|---|---|
| `creates: <path>` | The command leaves a file behind; skip if it exists | `step ca bootstrap` |
| `changed_when: false` | Read-only command | `step ca health` |
| `when: <condition>` | I can compute whether work is needed | certificate renewal, §13 |

```yaml
- name: Trust the CA's HTTPS API
  command:
    cmd: step ca bootstrap --ca-url https://ca:9000 --fingerprint {{ ca_fingerprint }}
    creates: "{{ ansible_env.HOME }}/.step/certs/root_ca.crt"
```

`changed_when: true` is the opposite: it only declares "always report changed". It does **not** make a task idempotent. My `db`, `monitoring` and `node_exporter` roles use `command: service ...` with it, so those tasks run and show `changed` on every run.

---

## 8. Handlers

**The problem:** nginx should reload when its config changes, but not on every run.

**A handler** is a task that runs only if another task **notifies** it and that task reported `changed`.

```yaml
# roles/loadBalancer/tasks/main.yml
- name: Deploy nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: reload nginx            # must match the handler's name exactly

# roles/loadBalancer/handlers/main.yml
- name: reload nginx
  service:
    name: nginx
    state: reloaded
```

| Situation | Handler runs? |
|---|---|
| Config changed | Yes |
| Config already identical (`ok`) | No |
| Five tasks notify it | Once |
| When? | After the play's tasks/roles finish, not immediately |
| A later task fails on that host | **No, by default** |

The last row is a trap: on the next run the config task says `ok`, so it never notifies, and the service keeps running the old config. Fix by reloading by hand, or run with `--force-handlers`.

To run pending handlers right now: `- meta: flush_handlers`.

---

## 9. Variables

**Use** a variable with `{{ name }}`. In YAML, a value that *starts* with `{{` must be quoted: `name: "{{ package_name }}"`.

**Where they come from**, weakest first (simplified; the full list is longer):

1. Role `defaults/main.yml`: meant to be overridden
2. Inventory and `group_vars/` / `host_vars/`
3. Play `vars:` and `vars_files:`
4. Role `vars/main.yml`
5. `set_fact` and `register` (created while running)
6. `-e` on the command line: always wins

Rule of thumb: put adjustable settings in `defaults/`, fixed internals in `vars/`.

Real case: my `monitoring` role defines `grafana_http_port` in both `defaults/` and `vars/`. The `vars/` copy wins, so setting the port in the inventory would have no effect.

- `group_vars/all/*.yml` next to the playbook or inventory is loaded automatically for every host (the SSH CA project relies on this).
- Variables in roles listed under `roles:` are visible to the **whole play**, including roles listed earlier. An older version of these notes said the opposite. That was wrong: the real bug was an unloaded `vault.yml` (see `vault.md`).

**Built-in variables:**

| Variable | Value |
|---|---|
| `inventory_hostname` | Current host's name in the inventory (`web1`) |
| `groups['web']` | List of hosts in the group (`['web1','web2']`) |
| `playbook_dir` | Folder containing the playbook |
| `ansible_env.HOME` | A **fact** (gathered from the host): the user's home directory |

See facts for a host: `ansible -i inventory.ini web1 -m setup`.

---

## 10. Templates (Jinja2)

**The problem:** a config file needs to differ per host, or list other hosts.

A **template** is a file ending in `.j2` containing placeholders. The `template` module fills them in on the control node and writes the result to the managed node.

| Syntax | Meaning |
|---|---|
| `{{ x }}` | Insert the value |
| `{% for ... %}` / `{% if ... %}` | Logic (not printed) |
| `{# ... #}` | Comment |
| `{{ x \| default(9090) }}` | **Filter**: transform a value (here, fallback) |

**Per-host content** (`index.html.j2`):

```html
<title>My Page (from {{ inventory_hostname }})</title>
```

web1 and web2 each name themselves, which is how load balancing can be proven.

**Content built from the inventory** (`nginx.conf.j2`):

```jinja
upstream web_backend {
    least_conn;
{% for web in groups['web'] %}
    server {{ web }};
{% endfor %}
}
```

Renders as:

```nginx
upstream web_backend {
    least_conn;
    server web1;
    server web2;
}
```

Add `web3` to the inventory, run again, and the load balancer includes it. `prometheus.yml.j2` does the same with `groups['web'] + groups['loadBalancer'] + groups['db']`.

**Trap:** give `dest` the full file name.

```yaml
dest: /var/www/html/index.html    # correct
dest: /var/www/html/              # creates index.html.j2, which nginx won't serve as the index
```

---

## 11. Conditions, loops, saving results

```yaml
- name: Get list of installed plugins
  command: grafana cli plugins ls
  register: installed_plugins          # save the output in a variable
  changed_when: false

- name: Install Grafana plugins
  command: "grafana cli plugins install {{ item }}"
  loop: "{{ grafana_plugins }}"        # one run per list entry, called `item`
  when: item not in installed_plugins.stdout     # no {{ }} inside `when`
```

A registered result has `.stdout`, `.stderr`, `.rc` (exit code, 0 = success).

Retry until something is ready:

```yaml
- uri:
    url: "http://localhost:{{ grafana_http_port }}/api/health"
  register: grafana_health
  until: grafana_health.status == 200
  retries: 15
  delay: 3          # seconds between tries
```

- `failed_when: false` = don't fail even if the command errors (I check `.rc` myself).
- Values passed with `-e name=false` arrive as **text**. Use `| bool` in conditions.

---

## 12. Where and as whom a task runs

| Setting | Effect |
|---|---|
| (default) | On the managed node, over SSH, as `ansible_user` |
| `become: true` | Switch user with sudo (root by default) |
| `connection: local` | No SSH; run on the control node |
| `delegate_to: localhost` | Run **this task** on the control node, but still "for" the current host, with its variables |

- To configure the control node itself, use `hosts: localhost` plus `connection: local`.
- On a local play, `become: true` makes things like `step ca bootstrap` write into **root's** home, which may not be the user I meant.
- `delegate_to` example: the CA signing step runs on the control node once per host, using that host's `inventory_hostname` and `host_principals`.
- My `dockerfile` gives the `ansible` user `NOPASSWD:ALL`, so `become` never stops to ask for a password.

**How the first login works (Infra-Showcase):** the image creates user `ansible` with password `ansible` → first run logs in with `ansible_password` (needs `sshpass` on control) → `hardening` installs the public key → then disables password login → later runs use the key.

**Order matters:** install key, prove it works, *then* disable passwords. Fresh containers (after `docker compose down && up`) need the password line again, or I'm locked out.

---

## 13. Worked example: renew certificates only when needed

From `site.yml` (SSH CA project). It combines most of the ideas above.

| Step | Task | Concept |
|---|---|---|
| 1 | Run `ssh-keygen -L` on the host's certificate | `register`, `failed_when: false`, `changed_when: false` |
| 2 | Set `renew` = forced, or no certificate, or under 7 days left | `set_fact`, filters |
| 3 | Copy the host's public key to control | `fetch`, `when: renew \| bool` |
| 4 | Sign it with the CA, on control | `delegate_to`, `stdin`, `no_log` |
| 5 | Copy the certificate back to the host | `copy`, `notify` |
| 6 | Reload sshd, only if step 5 changed something | handler |

Result: running it daily is safe. `-e force_renew=true` forces the renewal path for testing.

---

## 14. Mistakes I actually made

### Containers have no init system
In my containers, `sshd` is **PID 1** (the first process). There is no systemd.

| Symptom | Why | Fix |
|---|---|---|
| `systemd` module fails | No systemd running | Use `service` |
| Restarting sshd killed the container | A container stops when PID 1 exits | `state: reloaded` (re-reads config, keeps running) |
| `sshd` service not found | On Ubuntu the service is `ssh` | Check `ls /etc/init.d/` |
| Missing directories, pidfiles, users for Grafana etc. | systemd or install scripts normally handle it | Create them with `file` tasks, ship an init script |

### "Success" that wasn't

| Symptom | Why | Fix |
|---|---|---|
| Hardening had no effect | `lineinfile` edited `ssh_config` (client) not `sshd_config` (server). No error | Check the real result |
| `changed: true` but MySQL was stopped | `service` + `state: restarted` did stop then start; my conclusion was that start ran before stop had finished | `command: service mysql restart` with `changed_when: true` |

The `service` module also has a `sleep:` option (seconds between stop and start) for slow init scripts. I haven't tried it on MySQL.

**Lesson:** `changed` is not proof. Verify with `service X status`, `curl`, or a login test. If results disagree, compare: manual `docker exec`, ad-hoc Ansible command, and the module.

### Others

| Symptom | Why | Fix |
|---|---|---|
| Wrote `start:` under `service` | Not a parameter | `state: started` |
| Page missing when nginx started | Task order | Deploy the page, then start |
| apt hung and held its lock | A manual `apt install` without `-y` waited for input | Use `-y`, or use the `apt` module, which doesn't prompt |
| MySQL connection errors | `mysql_db` / `mysql_user` couldn't log in over TCP | `login_unix_socket:`; install `python3-pymysql` on the target |
| `Connection refused` / socket missing | MySQL still starting | `wait_for` the socket file |
| SSH ignored the key | Mode `0777` after bind mount | `file` task with `mode: '600'`, `delegate_to: localhost` |

---

## 15. Self-test

Answer before opening.

<details><summary>1. What is the difference between a play, a playbook and a role?</summary>
A play maps hosts to tasks or roles. A playbook is the file of plays. A role is a reusable folder of tasks, handlers, variables and files. (§2, §5)
</details>

<details><summary>2. A config task shows "ok". Does its handler run?</summary>
No. Only "changed" notifies. (§8)
</details>

<details><summary>3. Why does a command task show "changed" every run, and what are three fixes?</summary>
Ansible can't know what the command did. creates:, changed_when:, when:. (§7)
</details>

<details><summary>4. defaults/ or vars/ for a port someone may want to override?</summary>
defaults/. (§9)
</details>

<details><summary>5. copy or template for a file containing {{ inventory_hostname }}?</summary>
template. copy would leave the braces as literal text. (§10)
</details>

<details><summary>6. delegate_to: localhost vs hosts: localhost?</summary>
delegate_to moves one task to the control node while keeping the current host's variables. hosts: localhost targets the control node itself. (§12)
</details>

<details><summary>7. Fresh containers, "Permission denied" at Gathering Facts. Why?</summary>
The SSH key isn't installed yet. The first run needs password login. (§12)
</details>

---

## Sources

- [Roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html) and [role variable scope](https://docs.ansible.com/projects/ansible-core/2.15/playbook_guide/playbooks_reuse_roles.html)
- [Handlers](https://docs.ansible.com/projects/ansible-core/devel/playbook_guide/playbooks_handlers.html)
- [service module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/service_module.html)
- Tested with ansible-core 2.22.1: handler once / not on unchanged / skipped after failure, `.j2` kept with a directory `dest`, later role's `vars/main.yml` visible to an earlier role, `vars/vault.yml` not auto-loaded.
- The container and MySQL mistakes come from my journal (weeks 13-14) and were not re-tested.
