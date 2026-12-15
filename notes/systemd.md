# systemd

**What this note is for:** understand units, how to inspect and control services, how to read boot performance, and how to write a service. Read §6 (what you optimised) and §7 (the unit you built) carefully: your old note had several inaccuracies there.

**Important about evidence:** systemd is **not running** in my sandbox (PID 1 is not systemd; `systemctl is-system-running` returned `offline`). I could not run `systemctl`, `journalctl` or `systemd-analyze blame`. So nearly everything here is **(docs)** or **(my run)** (your own sessions). The only thing I executed is `systemd-analyze verify` on your unit file.

Evidence labels: **(tested)** = I ran it; **(my run)** = from your journal; **(docs)** = official documentation.

Related: [process-management.md](process-management.md) §8 (init scripts when there is no systemd), [shell-scripting.md](shell-scripting.md) §11 (`boot-time-check`), [projects/ansible-devops-infra.md](projects/ansible-devops-infra.md) §4 (why the containers have none).

---

## 1. What it is

systemd is the **first process** the kernel starts (PID 1). It starts services, tracks them, logs them, and manages the system. Everything it manages is a **unit**, identified by a file suffix:

| Suffix | Is |
|---|---|
| `.service` | a program/daemon |
| `.timer` | a schedule (like cron) |
| `.socket` | a listening socket |
| `.target` | a named group of units (like a runlevel) |
| `.mount` | a mount point |

## 2. Requirement vs ordering (the key idea)

Two separate questions: **"should unit B also be started?"** and **"in what order?"**

| Directive | Answers | Strength |
|---|---|---|
| `Wants=` | start it too; carry on if it fails | soft |
| `Requires=` | start it too; if it fails, I fail | hard |
| `After=` / `Before=` | order only; **does not start anything** | ordering |
| `Conflicts=` | starting one stops the other | exclusion |

(docs: systemd mailing list, Fedora Magazine, "requirement and ordering are different dimensions".) So `After=network-online.target` **without** `Wants=network-online.target` orders nothing useful if nobody else pulls that target in: the two are meant to be written as a pair **(docs)**. The sshd unit shows the pair: `Wants=sshd-keygen.service` and `After=network.target sshd-keygen.service` **(docs: Fedora Magazine)**.

## 3. `systemctl status`, read line by line **(my run)**

```
● gdm.service - GNOME Display Manager
     Loaded: loaded (...; disabled; preset: enabled)
     Active: active (running) since ...
   Main PID: 1930 (gdm3)
      Tasks: 5 (limit: 22931)
     CGroup: /system.slice/gdm.service
```

- `disabled` = not set to start at boot. If it is running anyway, something else started it.
- **Main PID** = the service's primary process.
- **Tasks** = processes/threads in the service's **cgroup**, including children. systemd tracks a service by its cgroup, which is why you can address `gdm` rather than the exact process name `gdm3`.
- The lines at the bottom are the latest log entries.

## 4. Commands

| Task | Command |
|---|---|
| is it running? | `systemctl is-active X` |
| did it fail? | `systemctl is-failed X` |
| starts at boot? | `systemctl is-enabled X` |
| list services | `systemctl list-units --type=service --state=running` (`--state=failed`) |
| start / stop / restart | `sudo systemctl start\|stop\|restart X` |
| re-read config without a restart | `sudo systemctl reload X` (if the service supports it) |
| who needs this? | `systemctl list-dependencies <target>` |
| forbid starting | `sudo systemctl mask X` |

### Corrections to the old note

- **`is-active` and `is-failed` are not "the same output".** `is-failed` checks whether the unit is in the `failed` state and returns exit code **0 if at least one is failed**, non-zero otherwise; `is-active` returns 0 if active **(docs: systemctl man page)**. In a script, `if systemctl is-failed X; then` means "X is broken".
- **`mask`** links the unit to `/dev/null`. It is a stronger `disable`: the unit cannot be started manually or automatically (docs: systemctl man page, Fedora Magazine). `disable` alone can still be started by hand or pulled in by a dependency.

## 5. `journalctl`: the logs **(my run; docs-consistent)**

```bash
journalctl -u X                 # all logs for a unit
journalctl -fu X                # follow live
journalctl -u X -b              # since last boot
journalctl -u X --since "2026-07-13 10:00:00" --until "2026-07-13 11:00:00"
```

The `--since/--until` pair answers "what happened in this time window" without a script.

## 6. Boot performance: what you did, and what the numbers mean

- `systemd-analyze blame`: lists units by how long each took to start.
- `systemd-analyze critical-chain`: the chain of units that **actually delayed** boot.

The man page warns that `blame` can mislead: a unit may be slow only because it waited for another one (docs). `blame` also does not display `Type=simple` services, because systemd treats them as started immediately (docs).

**Your optimisation (my run):** `NetworkManager-wait-online.service` took 5.485 s. You checked nothing depended on it (`systemctl list-dependencies network-online.target`), masked it, and boot dropped from 10.538 s to 8.415 s, which is **2.123 s** faster (my arithmetic).

Observation, not a claim about cause: the saving (2.1 s) is smaller than the unit's own 5.485 s. That is consistent with `blame` measuring a unit's duration while `critical-chain` shows what really blocked boot. Next time, check `critical-chain` **before and after**.

Caveat: masking this unit means `network-online.target` no longer waits for the network. Services that assume the network is ready at start can start too early. You noted nothing needs it at boot.

## 7. The unit you built: `boot-time-check`

```ini
[Unit]
Description=Check userspace boot time and notify if slow
After=graphical-session.target

[Service]
Type=oneshot
ExecStart=/home/tanish/.local/bin/boot-time-check

[Install]
WantedBy=default.target
```

**(tested)** I ran `systemd-analyze verify` on this file (with `ExecStart` pointed at `/bin/true`, since your script isn't here). It printed no warning about the unit; the only output was a note that IPv6 is not available in my sandbox. It also parses as valid INI sections. Both only prove the syntax, not behaviour.

Line by line:

- `Type=oneshot`: runs once and exits (docs).
- `ExecStart` must be an absolute path.
- `WantedBy=default.target`: `enable` creates a symlink so this unit is started when `default.target` is reached. For a **user** manager, `default.target` is brought up when the user's systemd instance starts (docs: Arch wiki).

### Corrections

1. **File location.** Your old note headed it `/etc/systemd/system/boot-time-check.service` but said it was a user unit. A **user** unit lives in `~/.config/systemd/user/` (docs: systemd.unit(5), Arch wiki). `/etc/systemd/system/` is for **system** units. Use `systemctl --user ...` only with the user location.
2. **`After=graphical-session.target`** does **not** make the service wait for the GNOME session in the way the old note says. `After=` only orders units that are both being started; it does not pull `graphical-session.target` in. To "wait for it", you would pair it with `Wants=` or `Requires=` (§2). I did not test what happens on your desktop.

Activate:

```bash
systemctl --user daemon-reload                       # re-read unit files
systemctl --user enable boot-time-check.service      # creates the WantedBy= symlink
```

**Still open (my notes):** the threshold in the script is hardcoded; the plan is a rolling average.

## 8. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| unit not found after you create it | wrong directory for system vs user | system: `/etc/systemd/system/`; user: `~/.config/systemd/user/` |
| edits have no effect | unit files not re-read | `systemctl [--user] daemon-reload` |
| `After=X` but X never started | ordering is not a requirement | add `Wants=X` |
| service can't be started at all | it was masked | `systemctl unmask X` |
| blame says A is slow, removing A didn't help | A may not be on the critical path | read `critical-chain` |

## 9. Self-test

<details><summary>1. What is the difference between `Wants=` and `After=`?</summary>
`Wants=` pulls another unit in; `After=` only orders it, and starts nothing. (§2)
</details>

<details><summary>2. `systemctl is-failed X` exits 0. What does that mean?</summary>
X is in the failed state. (§4)
</details>

<details><summary>3. What does `mask` do that `disable` doesn't?</summary>
Links the unit to `/dev/null`, so it can't be started even manually. (§4)
</details>

<details><summary>4. Where does a user unit file go?</summary>
`~/.config/systemd/user/`. (§7)
</details>

<details><summary>5. Why did masking a 5.5 s unit save only 2.1 s?</summary>
`blame` shows a unit's own time, not its effect on the critical path; check `critical-chain`. (§6)
</details>

<details><summary>6. What does the **Tasks** line in `status` count?</summary>
Processes/threads in the unit's cgroup. (§3)
</details>

## Sources

- systemctl and systemd-analyze man pages: https://man.archlinux.org/man/systemctl.1.en , https://www.man7.org/linux/man-pages/man1/systemd-analyze.1.html , https://gitweb.gentoo.org/fork/systemd.git/plain/man/systemd-analyze.xml
- Requirement vs ordering: https://fedoramagazine.org/systemd-unit-dependencies-and-order/ , https://lists.freedesktop.org/archives/systemd-devel/2018-March/040570.html
- Masking: https://fedoramagazine.org/systemd-masking-units/
- User unit paths: https://man7.org/linux/man-pages/man5/systemd.unit.5.html , https://wiki.archlinux.org/title/User_unit
- Your journal for everything marked **(my run)**. **Not run by me:** every `systemctl`/`journalctl` command, the boot timings, the unit's behaviour on your desktop.
