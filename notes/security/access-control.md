# Access Control: SSH

**What this note is for:** how SSH proves identity in both directions, how a bastion works, and how to harden `sshd` without locking yourself out. Certificate-based login is in [ssh-ca.md](ssh-ca.md).

Evidence labels: **(tested)** = I ran it with OpenSSH 9.6 in my sandbox; **(my notes)** = from your journal, not re-run; **(docs)** = official documentation.

Related: [firewall.md](firewall.md), [../projects/bastion-ssh-ca.md](../projects/bastion-ssh-ca.md), [../projects/ansible-devops-infra.md](../projects/ansible-devops-infra.md) (hardening role), [../filesystem-and-permissions.md](../filesystem-and-permissions.md).

---

## 1. SSH answers two questions

SSH opens a shell on another machine over an encrypted connection. Two programs: the client `ssh` and the server `sshd` (port 22 by default).

| Question | Answered by |
|---|---|
| "Is this really the server I meant to reach?" | the server's **host key** |
| "Are you allowed in?" | your **user key** |

### Host keys and `known_hosts`

- Each server has host keys in `/etc/ssh/ssh_host_*`.
- First connection: the client shows the server's fingerprint; answering yes stores it in `~/.ssh/known_hosts` (a non-standard port is written `[host]:2222`).
- Later connections: the client compares. A mismatch triggers the big warning.

**(tested)** with a `known_hosts` entry that doesn't match the server:

```
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
```

A changed key is exactly what a man-in-the-middle looks like, so never just delete the line without knowing why it changed. A legitimate reason: a rebuilt container generated new host keys. Host keys are created when `openssh-server` is installed, so containers from one image **share** keys unless regenerated at start **(my notes; see [../docker/dockerfile.md](../docker/dockerfile.md))**.

### User keys

- `ssh-keygen` makes a pair. The **private key stays with you**; the **public key** goes into `~/.ssh/authorized_keys` of the account you want to reach.
- Login: the server sends a challenge, your client signs it with the private key, the server checks the signature with the public key. The private key never travels; only a signature does.

### Private key permissions

**(tested)** with a key file at mode `0644`:

```
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for 'ukey_open' are too open.
This private key will be ignored.
```

ssh then falls back to other methods. If password login is still on, it asks for a password, which looks like a different bug **(my notes)**. A bind mount can land the file as `0777`, so add a task that sets `0600` before any key-based connection.

## 2. Bastion / jump host

A **bastion** is the single hardened entry point between the outside and private machines.

```
Host bastion
    HostName localhost
    Port 2222
    User admin
    IdentityFile keys/key

Host server1 server2
    User admin
    ProxyJump bastion
    IdentityFile keys/key
```

How it works:

1. Connection #1: client to bastion, authenticated.
2. Through it, the bastion relays bytes to `server1:22`.
3. Connection #2 runs **inside** that relayed path, directly between you and server1, authenticated again.

So the bastion only relays ciphertext: it cannot read your session, and your private key never has to be on it **(docs: Oracle's ProxyJump guide says it proxies all traffic straight through the jump host, like a tunnel)**.

### The hidden second connection

Connection #1 is a separate `ssh` process. **Command-line options apply to the final destination, not the jump host** (docs: ssh(1); OpenSSH maintainers in bug 2951 say jump-host settings belong in `~/.ssh/config`).

**(tested)**: `ssh -J admin@host:2201 -o UserKnownHostsFile=... -i key ...` failed with `Host key verification failed`, because the jump connection ignored my `UserKnownHostsFile`. The same route written in a config file worked. So put keys, certificates and known-hosts settings in `ssh_config`, in **every** relevant `Host` block. Also, the **first matching value wins** per option, so write specific `Host` blocks before `Host *` (docs: ssh_config(5)).

Network design: the bastion sits on both the public and private networks; servers only on private.

## 3. Hardening `sshd`

Use a drop-in file instead of editing the main config:

```
# /etc/ssh/sshd_config.d/hardening.conf   (pulled in by Include in sshd_config)
PasswordAuthentication no
PermitRootLogin no            # or prohibit-password
```

### Check before you apply **(tested)**

```bash
sshd -t                  # syntax check; prints the error and exits non-zero
sshd -T                  # prints the fully resolved, effective configuration
```

- A misspelled option (`HostCertificates`) made `sshd -t` print `Bad configuration option: HostCertificates` and exit 255. A bad config makes the reload fail, so always run `sshd -t` first.
- `sshd -T` showed `passwordauthentication no` and `permitrootlogin no`: the truth regardless of which file set them.

### Wrong file: client vs server

`ssh_config` is the **client** file, `sshd_config` the **server** file.

**(tested)** correction to your old note ("editing the wrong one succeeds silently"):

- A server-only option in the client file is **rejected**: `Bad configuration option: permitrootlogin`.
- But `PasswordAuthentication` exists in **both** files, so putting it in the client file is accepted and silently changes nothing on the server. That is the silent case.

### `PermitRootLogin without-password`

Your old note says this is unsupported and makes the reload fail. **(tested)** on OpenSSH 9.6: `sshd -t` accepted it and `sshd -T` printed `permitrootlogin without-password`. It is the **deprecated synonym** of `prohibit-password` (docs: FreeBSD OpenSSH commit message; Debian bug 1095922). Use `prohibit-password` in new configs, but if a reload failed for you, a different line was the cause.

### Reload, not restart

If `sshd` is PID 1 in a container, restarting it stops the container. Use **reload** **(my notes)**.

### Lockout-safe order

**Deploy, verify, then disable.** Never disable first.

1. Deploy the public key (Ansible `authorized_key`).
2. Prove key login works from a second terminal.
3. Only then set `PasswordAuthentication no`.

After `docker compose down && up`, fresh containers have no key deployed; with the password fallback removed that is a total lockout (`Permission denied (publickey,password)`). Keep a documented password-based bootstrap for fresh containers **(my notes)**. See the repo's note in [../projects/ansible-devops-infra.md](../projects/ansible-devops-infra.md) §8.

## 4. Trade-offs to remember **(my notes)**

- **`NOPASSWD:ALL` sudo** is used because Ansible modules generally don't work under narrow sudo rules. Mitigation: the account is reachable only by key or short-lived certificate. Scoped sudo was deferred.
- **A non-standard port** (Termux's 8022) is a mild deterrent, not security.
- **Firewalls inside containers** aren't practical: see [firewall.md](firewall.md).

## 5. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | server key changed (rebuild) or interception | find out which before editing `known_hosts` |
| key ignored, password prompt appears | private key mode too open | `chmod 600` |
| `-i` has no effect on the bastion hop | command-line options skip jump hosts | put them in `ssh_config` |
| reload fails | bad line in config | `sshd -t` first |
| setting has no effect | set in the client file | edit `sshd_config` / drop-in |
| locked out after rebuild | password auth disabled before a key was deployed | bootstrap run with password |

## 6. Still to cover

- `fail2ban` on a real host (it needs firewall capabilities; see [firewall.md](firewall.md)).
- `AllowUsers` / `Match` to restrict by user or source address.
- A key-rotation procedure and listening-port policy.
- Key-only login on the Termux phone (see [../projects/gitea-self-hosted.md](../projects/gitea-self-hosted.md)).

## 7. Self-test

<details><summary>1. Which key answers "is this the right server"?</summary>
The server's host key, checked against `known_hosts`. (§1)
</details>

<details><summary>2. Does the private key ever cross the network?</summary>
No, only a signature made with it. (§1)
</details>

<details><summary>3. Why does ssh ignore your private key even though the file exists?</summary>
Permissions are too open; it requires that others can't access it. (§1)
</details>

<details><summary>4. Can the bastion read your session to server1?</summary>
No: a second end-to-end encrypted connection runs through it. (§2)
</details>

<details><summary>5. Why did `-J` with `-o UserKnownHostsFile` fail?</summary>
Command-line options don't reach the jump-host connection. (§2)
</details>

<details><summary>6. How do you see which settings sshd really uses?</summary>
`sshd -T`. (§3)
</details>

<details><summary>7. What is the safe order to disable password login?</summary>
Deploy key, verify key login, then disable passwords. (§3)
</details>

## Sources

- Tested with OpenSSH 9.6p1 in my sandbox: host-key warning, key permissions, `sshd -t/-T`, client vs server options, `-J` behaviour.
- https://grok.dragonflybsd.org/xref/dragonfly/crypto/openssh/ssh.1?r=2c81fb9c , https://lists.mindrot.org/pipermail/openssh-bugs/2019-January/019877.html , https://docs.oracle.com/en/operating-systems/oracle-linux/openssh/openssh-UsingProxyJumpForAccessThroughaJumpHost.html
- `without-password` synonym: https://reviews.freebsd.org/rG0e12eb7b58ae29ccf52571e82af99c3a3a04b399 and https://lists.debian.org/debian-ssh/2025/02/msg00006.html
- Not re-tested: Ansible `authorized_key`, container behaviour, the bind-mount `0777` case.
