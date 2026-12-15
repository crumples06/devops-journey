# SSH Certificate Authority (user and host certificates)

**What this note is for:** understand why SSH certificates exist, what the two CAs do, and how to check that a certificate is really being used. The step-by-step lab and its current state are in [../projects/bastion-ssh-ca.md](../projects/bastion-ssh-ca.md). SSH basics: [access-control.md](access-control.md).

Evidence labels: **(tested)** = I ran it with OpenSSH 9.6 (`ssh-keygen` as the CA); **(my notes)** = from your journal, not re-run; **(docs)** = documentation. I could **not** run `step-ca` or `step` here (images not downloadable), so everything about step-ca specifically is **(my notes)**.

---

## 1. The problem and the idea

With plain keys, every server must list every user's public key, and every client must remember every server's fingerprint. With a **CA**:

- servers trust **one** user-CA key; any user certificate signed by it may log in;
- clients trust **one** host-CA key; any server certificate signed by it is genuine;
- certificates can be **short-lived** (1 h, 8 h), limiting damage from a stolen key.

## 2. The two directions

| | Signs | Proves | Configured on |
|---|---|---|---|
| **User CA key** | a user's *public* key, making a user certificate | "this person may log in" | servers: `TrustedUserCAKeys /etc/ssh/user_ca.pub` |
| **Host CA key** | a server's *public* host key, making a host certificate | "this server is genuine" | server: `HostCertificate ...`; clients: `@cert-authority` line in `known_hosts` |

Only public keys move around; signing creates a `-cert.pub` file next to the key. Use **separate** CAs for users and hosts (docs: OpenSSH cookbook).

## 3. Principals

A certificate is valid only for the names listed as **principals**.

- User certificate: the principal is the Unix login name. `--principal admin` lets it log in as `admin`.
- Host certificate: the client compares the name it typed with the certificate's principals.

**(tested)**:

- A user certificate with principal `notadmin` was refused for login as `admin`.
- A host certificate with only principal `bastion` was refused for a connection to `localhost`: `Certificate invalid: name is not a listed principal`, then `Host key verification failed`. After re-signing with `bastion,localhost`, it worked. So if you reach the bastion as `localhost:2222`, `localhost` must be a principal.
- `ssh-keygen -L -f cert.pub` shows type, signing CA, key ID, serial, validity, principals **(tested)**.

## 4. Three trust anchors, not one **(my notes)**

| Trust anchor | Protects | Used by |
|---|---|---|
| X.509 root certificate | the CA's **HTTPS API** | the `step` CLI, via `step ca bootstrap` |
| User CA public key | **who may log in** | servers |
| Host CA public key | **which servers are genuine** | clients |

`step ca bootstrap --ca-url https://ca:9000 --fingerprint <fp>` downloads the root certificate, verifies it against a fingerprint supplied **out of band**, and saves config under the running user's `~/.step`. It has nothing to do with SSH trust.

## 5. Running step-ca in Docker **(my notes)**

- Image `smallstep/step-ca`; `DOCKER_STEPCA_INIT_SSH: "true"` creates two SSH signing keys (user and host) on first start.
- Keep its state in a named volume so it keeps its identity across restarts.
- Put it on its own network; publish its API on `127.0.0.1` only.
- The CA is an HTTPS API, so `step` can sign over the network from any container that has it. Driving containers with Ansible over `docker exec` is a trap: the Alpine CA image has no Python, and mounting `/var/run/docker.sock` is root-equivalent on the host.

## 6. Signing **(my notes; the commands themselves not re-run)**

```bash
# user certificate, short-lived
step ssh certificate --sign --provisioner admin --principal admin --not-after 1h tanish /tmp/key.pub

# host certificate, with that host's principals
step ssh certificate --sign --host --provisioner admin \
  --principal bastion --principal localhost --not-after 720h bastion bastion_host.pub
```

- The last two arguments are the certificate's **key ID** and the public key to sign. The key ID appears in server logs, so give automation a distinct one (`ansible-control` vs `tanish`). **(tested)** the log shows it: `ID me (serial 0)`.
- `--provisioner-password-file /dev/stdin` lets automation pipe the password in without writing it to disk.

The plain-OpenSSH equivalent, which I ran **(tested)**:

```bash
ssh-keygen -s user_ca -I me -n admin -V +1h ukey.pub          # user cert
ssh-keygen -s host_ca -I host-v1 -h -n localhost -z 1 -V +1d hk.pub   # host cert (-h)
```

## 7. Wiring **(tested with plain OpenSSH; same directives)**

Server (`sshd` config):

```
TrustedUserCAKeys /etc/ssh/user_ca.pub
HostCertificate /etc/ssh/host_keys/ssh_host_ed25519_key-cert.pub
```

Client (`ssh_config`), in **every** host block because `ProxyJump` opens two connections:

```
CertificateFile keys/key-cert.pub
```

Client trust of host certificates:

```
@cert-authority [localhost]:2222,bastion,server1,server2 <host CA public key>
```

`Host *` with `UserKnownHostsFile` pointing at that file and `StrictHostKeyChecking yes` makes the client refuse anything it cannot verify, with no prompt.

### The `[host]:port` pattern: what I could and could not confirm

Your old note says the pattern must match how the client actually connects. **(tested)** on port 2301:

| `known_hosts` line | Result |
|---|---|
| `@cert-authority [localhost]:2301 <CA>` | worked every time |
| `@cert-authority otherhost <CA>` | `No ED25519 host key is known for [localhost]:2301 ... Host key verification failed` |
| `@cert-authority [localhost]:9999 <CA>` | same failure |
| `@cert-authority localhost <CA>` (no port) | **worked in 4 of 5 runs**; one run printed `Host key verification failed` and I could not find why |

So a wrong **name or port** is rejected, which supports your note. Whether a port-less name also works is **not reliable**; keep the `[host]:port` form, which is what ssh itself records.

Once certificates work, delete `authorized_keys` provisioning: the CA signature becomes the only way in.

## 8. Verify that the certificate is really used

A login can succeed without a certificate being involved (a fallback key, a wrong file). Look at what is presented **(tested)**:

```bash
ssh -v -F ssh_config server1 true 2>&1 | grep -iE "Server host certificate|known and matches|Offering public key"
```

Output seen:

```
Server host certificate: ssh-ed25519-cert-v01@openssh.com SHA256:..., serial 1 ID "host-v1" CA ...
Host '[localhost]:2301' is known and matches the ED25519-CERT host certificate.
Offering public key: ukey-cert.pub ED25519-CERT SHA256:...
```

The server's log shows `Accepted publickey for admin ... ED25519-CERT ... ID me (serial 0) CA ...`.

### Renewal proof

**(tested)** I re-signed the host certificate with serial 2 and sent the server a reload (`kill -HUP`): `ssh -v` then showed `serial 2`, while `ssh-keygen -lf` showed the **same host-key fingerprint** as before. So the key persists, only the certificate rotates; clients need no change because they trust the CA, not a fingerprint. An unchanged serial after renewal means the server did not reload.

## 9. Expiry and renewal

- **(tested)** an expired user certificate is refused, and the server log says `Certificate invalid: expired`.
- Host certs issued for 30 days are a recurring job. Automate it (Ansible: computed `renew` condition, handler to reload); see [../projects/bastion-ssh-ca.md](../projects/bastion-ssh-ca.md) §6.
- `sshd` as PID 1 in a container must be **reloaded**, never restarted.
- If a human certificate expires you are simply refused: re-issue, copy to the **correct filename** (you once wrote `key-cert.pu`), and `ssh-add` again if you use an agent.

## 10. Mistakes table

| Symptom | Cause |
|---|---|
| `failed to decrypt JWE: invalid password` | wrong secret (CA key password vs provisioner password) **(my notes)** |
| certificate present but ignored | wrong filename, or `CertificateFile` missing from one `ProxyJump` block |
| `Certificate invalid: name is not a listed principal` | the name you connect to isn't in the host cert **(tested)** |
| `Certificate invalid: expired` | validity ended **(tested)** |
| `No ED25519 host key is known` | no `@cert-authority` line matches the name/port, or the server has no host cert **(tested)** |
| Git Bash mangles a `/path` argument | set `MSYS_NO_PATHCONV=1` before `docker exec` **(my notes)** |

## 11. Still open and updates **(my notes)**

- **Weeks 18-20 update:** expiry rejection and the from-blank host-certificate path now run in CI, which supersedes the old "not exercised" lines. `step-ca`'s `admin` provisioner refuses SSH certificates under 5 minutes; only the throwaway CI CA lowers `minUserSSHCertDuration`. Set the provisioner password with `DOCKER_STEPCA_INIT_PASSWORD` from `.env`. Mount `user_ca.pub` read-only; the file must exist first or Docker creates a **directory** there. Hosts generate their own keys and the CA signs them; a host never holds the CA private key.
- **First-run gap:** strict checking needs host certificates, but the playbook that issues them must connect first. Use a separate config with `StrictHostKeyChecking accept-new` and a scratch known-hosts file, passed so **both** `ProxyJump` hops see it, then run again strictly as proof.
- **Weak points:** the control node holds the provisioner password at runtime, so it can mint certificates for any principal. `admin` has passwordless sudo, mitigated by short-lived certificates. Nothing schedules renewal yet.

## 12. Self-test

<details><summary>1. Which CA key do servers trust, which do clients trust?</summary>
Servers: user CA (`TrustedUserCAKeys`). Clients: host CA (`@cert-authority`). (§2)
</details>

<details><summary>2. A valid certificate is refused for login. Name two causes.</summary>
Wrong principal, or expired. (§3, §9)
</details>

<details><summary>3. Why must `localhost` be a principal of the bastion's host certificate?</summary>
You connect to it as `localhost:2222`; the client checks the name you typed. (§3)
</details>

<details><summary>4. After renewal, what changes on the wire and what stays?</summary>
The certificate serial changes; the host key fingerprint stays. (§8)
</details>

<details><summary>5. How do you prove the certificate was used?</summary>
`ssh -v` shows `Server host certificate ... serial N` and `Offering public key: ...-cert.pub`. (§8)
</details>

<details><summary>6. Why doesn't the host ever hold the CA private key?</summary>
The CA signs the host's public key remotely; the private key stays with the CA. (§11)
</details>

## Sources

- Tested with OpenSSH 9.6p1: certificate login, principals, expiry, serial change, `-v` output, `known_hosts` patterns.
- https://docs.fedoraproject.org/ca/fedora-server/administration/SSH-Advanced-Usage/ , https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/6/html/deployment_guide/sec-distributing_and_trusting_ssh_ca_public_keys , https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Certificate-based_Authentication , https://cgit.freebsd.org/src/plain/crypto/openssh/PROTOCOL.certkeys
- **Not run by me:** step-ca, `step` CLI, the CI pipeline.
