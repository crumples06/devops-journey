# Process Management

**What this note is for:** see what is running, stop it the right way, and understand states like "zombie" and "stopped". After months away you should know which signal does what and why `kill -9` is the last resort.

Evidence labels: **(tested)** = I ran it in my sandbox; **(my notes)** = from your journal, not re-run; **(docs)** = official documentation.

Related: [shell-scripting.md](shell-scripting.md) (`trap`, awk), [systemd.md](systemd.md), [monitoring/prometheus-grafana.md](monitoring/prometheus-grafana.md) (init scripts in use), [projects/ansible-devops-infra.md](projects/ansible-devops-infra.md) §4.

---

## 1. The idea

Every running program is a **process** with a number (**PID**) and a **parent** (**PPID**). Everything below is about: listing processes (`ps`, `htop`, `pgrep`), talking to them (signals via `kill`), and keeping some in the background (`&`, `jobs`).

## 2. `ps`: a snapshot

```bash
ps -e                    # every process: PID TTY TIME CMD
ps -ef                   # adds UID, PPID, C, STIME
ps -eF                   # adds SZ, RSS, PSR
ps -eo pid,c,comm --sort -c | head -30     # your go-to: top processes by C
```

All of these ran in my sandbox **(tested)**. Notes:

- Three option styles exist (UNIX with `-`, BSD without, GNU with `--`). Stick to one.
- `cmd` is the full command line, `comm` only the program name.
- `--sort col` ascending, `--sort -col` descending.
- **CPU% in `ps` is a lifetime average**, not what the process is doing now: CPU time used divided by the time the process has been running (docs: ps man page, Red Hat). A process that was busy for an hour and idle for a day shows low CPU%. For "right now", use `htop`/`top`.

Use `ps` in scripts, `htop` to investigate live.

## 3. `htop` columns

| Column | Meaning |
|---|---|
| RES | RAM the process actually uses (resident set size) |
| MEM% | RES as a share of physical RAM |
| CPU% | share of **one core** right now; can exceed 100% on multi-core (800% on 8 cores) |
| S | state, see below |

| State | Meaning |
|---|---|
| R | running |
| S | sleeping (waiting for something) |
| D | uninterruptible sleep (usually waiting on I/O; cannot be interrupted) |
| T | stopped (paused) |
| Z | zombie |
| I | idle kernel thread |

**(tested)** In my sandbox `ps -eo s` showed I, R, S and Z.

## 4. `pgrep`, `pkill`, `killall`

```bash
pgrep brave        # PIDs by name
pgrep -c sleep     # count         (tested: 3)
pgrep -l sleep     # PID + name    (tested)
pkill sleep        # signal by name (tested)
killall brave      # same idea; useful for programs with many child processes
```

## 5. Signals: what `kill` really does

`kill` does not necessarily kill; it **sends a signal**. Default is SIGTERM.

| Signal | Number | Sent by | Can the process handle it? |
|---|---|---|---|
| SIGINT | 2 | Ctrl+C | yes |
| SIGTERM | 15 | `kill pid` | yes |
| SIGKILL | 9 | `kill -9 pid` | **no**, the kernel removes it |
| SIGTSTP | 20 | Ctrl+Z | yes (pauses it) |

(numbers **(tested)** with `kill -l`)

**(tested)**:

- A script with `trap 'echo got-TERM; exit 0' TERM` received SIGTERM, printed `got-TERM` and exited 0: it got to clean up.
- A script with `trap '' TERM` **ignored** SIGTERM and was still alive afterwards; `kill -9` ended it (`Killed`). That is why you try plain `kill` first and use `-9` last: with -9 files may not be flushed and temp files remain.
- `kill -0 PID` sends nothing; it only checks whether you could signal the process. Handy in scripts. **Gotcha:** it also succeeds on a zombie (§7).

### Ctrl+C is not Ctrl+Z

- **Ctrl+C** = SIGINT: "please stop".
- **Ctrl+Z** = SIGTSTP: "pause". **(tested)** `kill -TSTP` moved a `sleep` to state `T`; `kill -CONT` returned it to `S`. In a shell, `fg` or `bg` does the resume for you.

## 6. Background jobs

```bash
sleep 100 &       # run in the background
jobs              # list this shell's jobs
```

**(tested)** `jobs` printed `[1]-  Running` and `[2]+  Running`: the number is the job number; `+` marks the current job (default target of `fg`/`bg`); `-` the previous one. States: Running, Stopped, Done.

## 7. Zombies

A zombie is a process that has **finished** but whose parent has not yet collected its exit status ("reaped" it). It uses no CPU or memory but keeps its PID.

**(tested)**:

- A forked child that exits immediately showed state `Z` in `ps` and `/proc/<pid>/status`: `State: Z (zombie)`.
- `kill -9` on the zombie did nothing: still `Z`. It is already dead; only the parent can clear it.
- When the parent called `wait`, the entry disappeared.
- If the parent exits, init (PID 1) should adopt and reap it. In my sandbox PID 1 does **not** reap, so a zombie whose PPID is 1 stayed forever, and a daemon stopped with `start-stop-daemon --stop` also ended as `Z` while `kill -0` still succeeded. This is a property of my sandbox's PID 1. It illustrates why a container's PID 1 must reap children.

Detect them (your script):

```bash
ZOMBIES=$(ps -eo pid,s,comm | awk '$2 ~ /^Z/ { print }')
```

## 8. Init scripts without systemd (containers)

In a container with no systemd, a daemon gets a SysV-style script using `start-stop-daemon` **(my notes)**:

```sh
start-stop-daemon --start --background --make-pidfile --pidfile /var/run/foo.pid \
  --exec /usr/local/bin/foo -- --flag
start-stop-daemon --stop --pidfile /var/run/foo.pid
```

**(tested)** with `--chuid notadmin --exec /bin/sleep`: the pidfile was owned by **root** (written before privileges are dropped) while the daemon ran as **notadmin**. That confirms your lesson: with `--chuid`, a program that wants to rewrite its own pidfile cannot.

Lessons from your projects **(my notes)**:

- `--make-pidfile` is only for daemons that don't write their own pidfile (Grafana does).
- Anything a `--chuid` daemon needs (pidfile dir, runtime dir, config) must be **owned** by that user, not merely readable.
- Without systemd or package install scripts, create `/run/<svc>` yourself.
- To translate a systemd unit to an init script, map `ExecStart`, `EnvironmentFile`, `User`/`Group`, `RuntimeDirectory` (see [systemd.md](systemd.md)).
- If it won't start, **run the binary in the foreground** so errors reach the terminal.
- CRLF in the script breaks the shebang (see [git.md](git.md) §4).
- PID 1 in a container: if it exits, the container stops, so use `reload`, not `restart`.

## 9. Scripts you wrote **(my notes)**

- **zombieProcesses**: reports zombies (awk snippet above).
- **processSnapshot**: live process list sorted by RAM, flags anything over 500 MB. See [shell-scripting.md](shell-scripting.md) §3 for the `$LINES` bug it hit.

## 10. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| process ignores `kill` | handler ignores SIGTERM | wait; then `kill -9` as last resort |
| `kill -9` on a `Z` process does nothing | already dead; parent hasn't reaped | fix or restart the parent |
| `ps` CPU% low for a busy process | lifetime average | use `htop` |
| program "stopped" after Ctrl+Z | it is paused, not killed | `fg` / `bg` |
| service "started" but not running | script hid the failure | run the binary in the foreground |

## 11. Self-test

<details><summary>1. What is the difference between `kill` and `kill -9`?</summary>
`kill` sends SIGTERM, which the process can handle and use to clean up. `-9` is SIGKILL, applied by the kernel with no cleanup. (§5)
</details>

<details><summary>2. Ctrl+C vs Ctrl+Z?</summary>
SIGINT asks it to terminate; SIGTSTP pauses it (state T) until `fg`/`bg`. (§5)
</details>

<details><summary>3. Can you kill a zombie?</summary>
No. It's already dead; the parent must reap it. (§7)
</details>

<details><summary>4. Why can `ps` CPU% mislead?</summary>
It is the average over the process's whole life. (§2)
</details>

<details><summary>5. What do `+` and `-` in `jobs` mean?</summary>
Current job and previous job. (§6)
</details>

<details><summary>6. Why is the pidfile owned by root when the daemon runs as another user?</summary>
`--make-pidfile` writes it before `--chuid` drops privileges. (§8)
</details>

## Sources

- Tested in my sandbox: signals, traps, zombies, jobs, pgrep, start-stop-daemon.
- ps CPU% definition: https://access.redhat.com/node/260903 and https://man.voidlinux.org/man1/procps.1
- Not re-tested: `htop` (not installed), `killall -9`, systemd-managed processes.
