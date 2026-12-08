# CI with GitHub Actions

Written to be read cold. Examples are the workflows from **Infra-Showcase** and **segmented-bastion-ca**.

---

## 1. What CI is

**The problem:** a change works on my laptop, I merge it, and it turns out to be broken, because my laptop has leftover state or I forgot to test.

**CI (Continuous Integration):** every proposed change is automatically built and tested on a clean machine before it is merged.

(**CD**, Continuous Delivery/Deployment, goes further and releases the result. My workflows are CI only.)

**GitHub Actions** is GitHub's built-in system for this.

---

## 2. The core words

| Word | Meaning |
|---|---|
| **Workflow** | A YAML file in `.github/workflows/` |
| **Event / trigger** | What starts it (`on:`) |
| **Job** | A group of steps that runs on one machine |
| **Runner** | That machine. GitHub-hosted ones are fresh VMs, thrown away after the job |
| **Step** | One item in a job: either `run:` or `uses:` |
| `run:` | Shell commands |
| `uses:` | A reusable **action** someone published, e.g. `actions/checkout` |
| **Secret** | A hidden value stored in the repo settings |

```
event ──▶ workflow ──▶ job ──▶ runner ──▶ step 1, step 2, step 3 ... (in order)
```

- Steps in one job share the same disk, so a file made in step 2 exists in step 3.
- Separate jobs get separate runners, and run in parallel unless one declares `needs:`.

---

## 3. Skeleton

```yaml
name: CI                        # shown in the GitHub UI

on:                             # WHEN
  pull_request:
    branches: ["main"]          # PRs aimed INTO main
  workflow_dispatch:            # adds a manual "Run workflow" button

jobs:
  test-infra:                   # job id (my choice)
    runs-on: ubuntu-latest      # which runner
    steps:
      - name: Checkout code
        uses: actions/checkout@v4     # downloads my repo onto the runner

      - name: Say hello
        run: echo "hello"
```

**Without `checkout` the runner has none of my files.**

---

## 4. Walkthrough: Infra-Showcase pipeline

**Goal:** on every PR, prove the whole setup works from nothing and that load balancing really happens.

```
checkout → restore SSH keys → start containers → write vault password
        → run Ansible → check load balancing → tear down (always)
```

### Step 1: checkout
Only files **tracked in git** arrive. Gitignored keys and password files are missing.

### Step 2: restore the SSH keys from secrets
```yaml
- name: Restore SSH keys
  run: |
    mkdir -p control/ssh_keys
    printf '%s\n' "${{ secrets.ANSIBLE_SSH_PRIVATE_KEY }}" > control/ssh_keys/ansible_hardening_key
    printf '%s\n' "${{ secrets.ANSIBLE_SSH_PUBLIC_KEY }}" > control/ssh_keys/ansible_hardening_key.pub
    chmod 600 control/ssh_keys/ansible_hardening_key     # SSH rejects keys others can read
```
`run: |` means "the following lines are one multi-line script". §7 shows a safer way to pass secrets than this.

### Step 3: start the containers
```yaml
- name: Build and start services
  run: docker compose up --build --wait
```
`--wait` pauses until services are running, and healthy where a healthcheck exists (§5). It also implies detached mode, so the step can finish.

### Step 4: write the vault password file
```yaml
- name: Write vault password files
  env:
    VAULT_PASSWORD: ${{ secrets.ANSIBLE_VAULT_PASSWORD }}
  run: echo "$VAULT_PASSWORD" > control/vault_pass.txt
```
`./control` is mounted into the control container, so the container sees this file.

### Step 5: run Ansible inside the control container
```yaml
- name: Run ansible playbook
  run: docker exec control ansible-playbook -i inventory.ini playbook.yaml --vault-password-file vault_pass.txt
```
No `-it`: there is no human or terminal on a runner. With `-t`, `docker exec` can fail because there is no TTY.

### Step 6: prove load balancing
```yaml
- name: Verify load balancing
  run: |
    rm -f /tmp/results.txt
    for i in $(seq 1 10); do
      echo "Request $i"
      docker exec control curl -sS loadbalancer >> /tmp/results.txt
    done
    grep -q "web1" /tmp/results.txt && grep -q "web2" /tmp/results.txt
```
- Each web page contains its own host name.
- Ten requests, then require **both** names. One successful `curl` would only prove that *something* answered.
- `grep -q` prints nothing; it just succeeds or fails.

### Step 7: clean up
```yaml
- name: Tear down
  if: always()
  run: docker compose down
```

### Making it block bad merges
A workflow only *reports*. To *block*, add a **branch protection rule** (or ruleset) on `main` in the repo settings that requires this job's check to pass.

---

## 5. Healthchecks (Docker Compose, used by `--wait`)

"Container started" is not "ready". My control container installs Ansible *after* starting, so the playbook step would run too early.

A **healthcheck** is a command Docker runs repeatedly; exit code 0 = healthy.

```yaml
healthcheck:
  test: ["CMD-SHELL", "command -v ansible >/dev/null && command -v curl >/dev/null && command -v sshpass >/dev/null && ansible-galaxy collection list 2>/dev/null | grep -q community.mysql"]
  interval: 10s       # how often
  timeout: 1m         # max time for one check
  retries: 6          # failures before "unhealthy"
  start_period: 30s   # early failures don't count
```

| Form | Behaviour |
|---|---|
| `["CMD", "ansible", "--version"]` | Runs the program directly. Each argument is separate. No shell |
| `["CMD", "ansible --version"]` | **Broken:** looks for a program literally named `ansible --version` |
| `["CMD-SHELL", "a && b"]` | Runs via `/bin/sh -c`, so `&&` and pipes work |

`command -v X` = "does program X exist?". I use a chain of them because `which a b c` can differ between systems.

---

## 6. Exit codes and `if:`

Every command returns an **exit code**: `0` = success, anything else = failure. A step fails if its script fails, and the job turns red.

By default on Linux, `run:` uses `bash -e`: **the script stops at the first failing command.** So one failed `curl` in the loop fails the check, which is what I want.

**Trap:** the default does *not* include `pipefail`. In `failing_command | tee log.txt`, only the last command's code counts, so the step passes. Writing `shell: bash` on the step adds `-o pipefail`.

After a failure, later steps are skipped unless they say otherwise:

| Condition | Step runs when |
|---|---|
| (none) | Everything before succeeded |
| `if: failure()` | Something before failed |
| `if: always()` | Regardless |

---

## 7. Secrets

**Create:** repo → Settings → Secrets and variables → Actions.
**Use:** `${{ secrets.NAME }}`. (`${{ ... }}` is filled in by GitHub *before* the shell runs.)

**Preferred pattern:** pass through `env:`, then use a normal shell variable.

```yaml
- env:
    KEY: ${{ secrets.ANSIBLE_SSH_PRIVATE_KEY }}
  run: printf '%s\n' "$KEY" > key_file
```

Writing `${{ ... }}` directly inside the script pastes the value into the shell code, where quotes or `$` in it can break or change the command. My vault step uses `env:`; my SSH key step still pastes directly.

- Secrets are **not** given to workflows triggered by pull requests from **forks** (except `GITHUB_TOKEN`), or by Dependabot. Such runs would fail here with empty values.
- On GitHub-hosted runners, files written from secrets vanish with the VM. A **self-hosted** runner is not wiped automatically, so clean up there.
- A throwaway value used only inside CI can live in the workflow (`CI_CA_PASSWORD` in the SSH CA project). A real secret never.

---

## 8. CI starts from zero

This explains most "works locally, fails in CI" cases.

| My laptop | CI runner |
|---|---|
| Containers have run before | Brand new containers |
| SSH key already installed in them | Not installed |
| Gitignored files exist | Missing |

**Case:** the playbook failed at *Gathering Facts* with SSH permission denied. Fresh containers had no key yet. Fix: keep `ansible_password` in the inventory so the first run can log in and install it.

---

## 9. Walkthrough: SSH CA pipeline

**Background:** in this lab, you log in over SSH with a short-lived **certificate** signed by a CA, instead of a password or a permanently trusted key. The **bastion** is the one entry host; server1 and server2 are reached through it.

**Goal:** build the lab from nothing, prove allowed logins work **and forbidden ones are refused**.

| # | Step | Why |
|---|---|---|
| 1 | Write `.env` with a throwaway password | Later steps need to know it |
| 2 | Start only the CA | Everything depends on it |
| 3 | Lower the CA's minimum certificate lifetime (CI only) | So expiry can be tested quickly |
| 4 | `scripts/bootstrap.sh` | Same script a person uses, so docs and tests can't drift apart |
| 5 | `KEY_ID=ci-user bash scripts/login.sh` | Get a test certificate |
| 6 | Positive tests | Allowed things work |
| 7 | Negative tests | Forbidden things fail |
| 8 | `if: failure()` → `docker compose logs` | Evidence for debugging |
| 9 | `if: always()` → `docker compose down -v` | Clean up, including volumes |

Step 8 must come before 9: `down` removes the containers and their logs.

### Test the mechanism, not just the outcome

**Positive** (it worked *for the right reason*):
- `hostname` over SSH matches the container's own: reached the right machine.
- Server log shows `ED25519-CERT ... ID ci-user`: the certificate was used, not a plain key.
- `ssh -v` shows the host certificate matched: the client verified the server.

**Negative** (it failed *for the right reason*): no certificate, certificate from a fake CA, wrong principal (the user name written in the certificate), password login, expired certificate. Each must exit non-zero **and** print `Permission denied`; otherwise a typo or timeout would count as a pass. The sixth test (server1 not reachable directly) only checks that the connection fails.

**Prove a test can fail:** on a throwaway branch, remove the `sleep` before the expiry test and confirm the run goes red.

---

## 10. Failure log

| Symptom | Cause | Fix |
|---|---|---|
| Healthcheck fails immediately | `CMD` with a whole command in one string | `CMD-SHELL` |
| Multi-program check unreliable | `which a b c` | `command -v` chain |
| Gathering Facts: permission denied | Fresh containers have no key | Password for the first run |
| SSH key file "absent" | Key is no longer in git | Recreate from secrets |
| `error allocating terminal: open /dev/tty` | Misspelled variable gave an empty password, so `step` prompted | Fix name; guard with `${VAR:?message}` |
| `failed to decrypt JWE` | Password differs from the CA's | Use the one the CA was created with |
| `$` disappears or changes | Shell and Compose both expand `$` | `$$` = literal `$` in Compose |

- `${VAR:?message}` stops the script with the message if `VAR` is empty or unset.
- `docker compose exec -T ca <command>`: flags go **before** the service name; `-T` = no terminal.

---

## 11. Self-test

<details><summary>1. Why does CI need actions/checkout?</summary>
The runner starts without my repository.
</details>

<details><summary>2. A key file works locally but is "absent" in CI. Why?</summary>
It is not tracked in git. Recreate it from a secret.
</details>

<details><summary>3. How do I make cleanup run after a failed test?</summary>
if: always()
</details>

<details><summary>4. Why curl 10 times instead of once?</summary>
Once proves a response. Seeing both web1 and web2 proves balancing.
</details>

<details><summary>5. CMD vs CMD-SHELL?</summary>
CMD runs a program directly. CMD-SHELL runs a string through a shell.
</details>

<details><summary>6. What is a negative test, and what makes one trustworthy?</summary>
It checks that something forbidden is refused, and that it is refused for the expected reason.
</details>

<details><summary>7. command | tee file: the command fails. Does the step fail by default?</summary>
No. Add shell: bash (pipefail).
</details>

---

## Sources

- [Default shell options (GitHub runner design record)](https://github.com/actions/runner/blob/main/docs/adrs/0277-run-action-shell-options.md) and [observed `bash -e` default](https://github.com/github/docs/issues/23853)
- [Using secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
- Project files: `Test_Connection.yml`, `ci.yml`, `docker-compose.yml`, `ci/*.sh`, `docs/ci.md`; journal week 14.
