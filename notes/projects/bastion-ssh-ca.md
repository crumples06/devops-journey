# Project: Segmented Bastion with an SSH Certificate Authority (repo `segmented-bastion-ca`)

**What this note is for:** after months away, this tells you what the lab is, why certificates replace copied keys, how to run it, and which things are currently broken or unfinished.

Evidence labels: **(tested)** = I ran it in my sandbox; **(my run)** = from your repo/journal, not re-run; **(docs)** = official documentation.

Related: [../networking/tools.md](../networking/tools.md) (SSH basics), [../docker/networking.md](../docker/networking.md), [../ansible/vault.md](../ansible/vault.md), [../ci-cd/github-actions.md](../ci-cd/github-actions.md).

---

## 1. The problem

With normal SSH you copy each person's public key into `authorized_keys` on every server, and you click "yes" to trust each server the first time. That scales badly: keys never expire, and "trust on first use" lets a fake server slip in.

## 2. The idea

Put a **certificate authority (CA)** in the middle. A CA is a key whose signature means "I vouch for this".

- Servers trust the **User CA**: any user certificate signed by it may log in. No `authorized_keys` needed.
- Clients trust the **Host CA**: any server certificate signed by it is genuine. No "yes/no" prompt.
- Certificates **expire** (hours, not forever), so a stolen one stops working by itself.

Plus network segmentation: servers sit on a network with no outside access; the only way in is through the bastion.

## 3. The picture

```
 your laptop / control container
        |  SSH (port 2222)
        v
   +---------+  public network + private network
   | bastion |----------------------+
   +---------+                      |
                           private network (internal: true)
                          +---------+---------+
                          | server1 | server2 |
                          +---------+---------+

   ca (step-ca, 127.0.0.1:9000)  on its own network 'ca'
   control (Ansible)             on 'public' + 'ca'
```

Three Docker networks **(my run, from `docker-compose.yml`)**: `public`, `private` (`internal: true`, so no route out), `ca`. Servers are only on `private`. The bastion is on both `public` and `private`, and publishes `2222:22`.

## 4. Words you need

| Word | Meaning |
|---|---|
| CA | a signing key; whoever trusts it accepts what it signs |
| User CA / Host CA | two separate signing keys. Separate on purpose: a user certificate must never pass as a host certificate **(docs: [OpenSSH cookbook](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Certificate-based_Authentication) recommends separate CAs)** |
| principal | the name inside a certificate. For a user cert: the login name. For a host cert: the host name |
| `TrustedUserCAKeys` | sshd option: "accept user certs signed by this CA" |
| `HostCertificate` | sshd option: "present this certificate to clients" |
| `@cert-authority` | a line in `known_hosts`: "trust host certs signed by this CA" |
| `ProxyJump` | ssh option: go through another host first |
| step-ca | the CA server software (smallstep) running as the `ca` container |
| provisioner | step-ca's login for requesting certificates; has a password |

## 5. The trust model, proven

I rebuilt the core idea locally with plain OpenSSH 9.6 (`ssh-keygen` as the CA, two sshd instances on loopback), because step-ca images could not be downloaded here. This tests the **SSH side** of your design, not step-ca itself. **(tested)**

| # | Case | Result |
|---|---|---|
| 1 | user cert, server has **no** `authorized_keys` and no `~/.ssh` | login succeeded |
| 2 | what the server log says | `Accepted publickey for admin ... ED25519-CERT ... ID me (serial 0) CA ECDSA SHA256:...` |
| 3 | client checks host cert | `Host '...' is known and matches the ED25519-CERT host certificate.` |
| 4 | plain key, no certificate | `Permission denied` |
| 5 | certificate from a different (rogue) CA | refused |
| 6 | real CA, but principal `notadmin` instead of `admin` | refused |
| 7 | expired certificate (valid 3 s, used after 6 s) | refused; server log `Certificate invalid: expired` |
| 8 | server with no host certificate, strict checking | `Host key verification failed` |

Also **(tested)**:

- A **misspelled sshd option** (`HostCertificates`) makes `sshd -t` fail with `Bad configuration option`, so check configs with `sshd -t` before starting.
- `sshd -T` prints the effective config; I used it to confirm `passwordauthentication no`, `permitrootlogin no`, `trustedusercakeys` and `hostcertificate`.
- `ssh host true` prints nothing on success. Silence plus exit 0 means it worked.

### The ProxyJump trap (explains an old mystery)

Going through the bastion with `ssh -F config server1` worked. Using the command line `-J admin@127.0.0.1:2201 ...` plus `-o UserKnownHostsFile=...` failed with `Host key verification failed` **(tested)**.

Reason: command-line options apply to the **final destination only**, not to the jump host. The ssh man page says so, and an OpenSSH maintainer confirmed it in bug 2951: use `~/.ssh/config` for jump-host settings **(docs: [ssh(1) text](https://grok.dragonflybsd.org/xref/dragonfly/crypto/openssh/ssh.1?r=2c81fb9c), [bug 2951](https://lists.mindrot.org/pipermail/openssh-bugs/2019-January/019877.html))**. So the jump connection used the default known_hosts file and did not know the bastion. This is why the repo keeps everything in `ssh_config`:

```
Host bastion
    HostName localhost
    Port 2222
    User admin
    IdentityFile keys/key
    CertificateFile keys/key-cert.pub

Host server1 server2
    ProxyJump bastion

Host *
    UserKnownHostsFile ca/known_hosts
    StrictHostKeyChecking yes
```

Order matters: ssh uses the **first** value found for each option, so specific `Host` blocks go before `Host *` **(docs: ssh_config(5))**.

## 6. Certificate lifetimes

| Certificate | Lifetime | Why |
|---|---|---|
| user (you) | 1 hour | a leaked one dies quickly |
| `ansible-control` | 8 hours | long enough for a run |
| host certs | 720 hours (30 days) | servers do not re-login often |

Host certs are renewed by the playbook when missing, when less than 7 days remain, or when `force_renew` is set **(my run, from `control/site.yml`)**.

## 7. Run it

From the repo README **(my run)**: `scripts/bootstrap.sh` does the first-time setup, `scripts/login.sh` gets you a user certificate, `scripts/reset.sh` wipes the lab.

What `bootstrap.sh` does, in order **(my run: read the script; `bash -n` passes on all 6 scripts, which only checks syntax)**:

1. Create `.env` with random `CA_PASSWORD` and `VAULT_PASSWORD` (`openssl rand -hex 16`).
2. Start the CA, export its public keys, write `ca/known_hosts` with an `@cert-authority` line.
3. `docker compose up -d --build --wait`.
4. Encrypt the vault.
5. Only if some host has no certificate yet: a relaxed first run (`accept-new`).
6. **Always** finish with a strict run, so a lab that "works" has really passed strict checking.

The container for each server runs `host_keygen.sh` as entrypoint: it creates host keys if missing, then `exec sshd -D -e`. `exec` makes sshd PID 1.

## 8. Problems you already hit (condensed)

The repo README has a table of about 20. The recurring themes:

| Theme | Lesson |
|---|---|
| trust bootstrapping | the control node must pin the CA root **fingerprint**, or it trusts whatever answers |
| two CAs mixed up | user CA goes in `TrustedUserCAKeys`; host CA goes in `known_hosts` as `@cert-authority` |
| host names in certificates | `host_principals` in `control/inventory.yml`: bastion has `[bastion, localhost]` because you connect to it as `localhost:2222`; server1 and server2 have their own names |
| passwords in git | `.env` is generated, not committed; the vault password sits in the container at `/root/.vault_pass` |

## 9. Current state: read before using again (today 2026-12-10)

- **Host certificates have almost certainly lapsed.** The README records them as valid until 2026-11-06, which is in the past. Re-run `bootstrap.sh` (or the playbook with `force_renew`) and `login.sh`. I could not verify this live: no step-ca here.
- **Rotate the provisioner password.** Your journal says it was pasted into a chat in week 17. Treat it as compromised; since the lab regenerates `.env`, running `reset.sh` then `bootstrap.sh` gives a new one.
- **Renewal is not scheduled.** It only happens when you run the playbook.
- **`docs/security-properties.md` is empty** (0 lines).
- **Stale comment in `control/site.yml`** says the provisioner password comes from the CA container's logs; the README says it comes from `.env`.
- Not re-run: step-ca, the CI positive/negative tests, Docker builds.

## 10. Self-test

<details><summary>1. Which CA do servers trust, and which do clients trust?</summary>
Servers trust the User CA (`TrustedUserCAKeys`). Clients trust the Host CA (`@cert-authority` in known_hosts). (§2, §4)
</details>

<details><summary>2. A certificate is signed by the right CA but login is refused. Name two causes.</summary>
Wrong principal (name does not match the login user), or expired. Both reproduced. (§5)
</details>

<details><summary>3. Why does command-line `-J` ignore your `-o UserKnownHostsFile`?</summary>
Command-line options apply only to the final destination. Jump-host settings must be in the config file. (§5)
</details>

<details><summary>4. Why two separate CAs?</summary>
So a user certificate can never be accepted as a host certificate or the reverse. (§4)
</details>

<details><summary>5. What is the first thing to do after months away?</summary>
Re-run bootstrap/login (host certs expired 2026-11-06 per the README) and rotate the leaked provisioner password. (§9)
</details>

## Sources

- Repo: `segmented-bastion-ca/Readme.md`, `docs/*.md`, `docker-compose.yml`, `control/site.yml`, `ssh_config`, `scripts/*.sh`.
- Certificates and trust lines: https://docs.fedoraproject.org/ca/fedora-server/administration/SSH-Advanced-Usage/ , https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/deployment_guide/sec-distributing_and_trusting_ssh_ca_public_keys , https://cgit.freebsd.org/src/plain/crypto/openssh/PROTOCOL.certkeys
- `-J` behaviour: links in §5.
