# Project: Self-Hosted Git Server (Gitea on an Old Android Phone)

**What this note is for:** this project is **paused at a decision**. Reading this after months, you should learn what was tried, why it stopped, and what the choices are.

Evidence labels: **(my notes)** = your journal weeks 8, 11, 13 and the old project note; **(docs)** = official documentation. **Nothing here was re-run by me**: there is no Gitea compose file in any of your cloned repos, and the Termux/Android parts cannot be tested in my sandbox.

Concept notes: [../networking/tools.md](../networking/tools.md) (SSH, Termux), [../networking/reverse-proxy.md](../networking/reverse-proxy.md) (Caddy), [../networking/dns.md](../networking/dns.md) (DuckDNS, certificates), [../docker/compose.md](../docker/compose.md).

---

## 1. The problem and the idea

**Problem:** you want your own git server without paying for a VPS.

**Idea:** reuse an old Android phone as the always-on host. Stack: Gitea (the git web service) + MySQL (its database) in Docker, Caddy in front for HTTPS, and a DuckDNS name so the server has a stable address.

```
browser --HTTPS 443--> Caddy --> gitea:3000 --> mysql
                          ^
        DuckDNS name -> your public IP (kept updated by a DDNS client)
```

Gitea's own port 3000 is never published; only Caddy is reachable **(my notes)**.

## 2. Timeline

| Week | What happened |
|---|---|
| 8 | Phone became an SSH-reachable server using Termux |
| 11 | Chose Gitea; wrote a compose file (gitea + mysql); learned Caddy; hit certificate trust problems locally |
| 13 | Compose file worked on the laptop; Docker cannot be installed in Termux |

## 3. Phone setup (week 8) **(my notes)**

```
pkg install openssh          # SSH server
passwd                       # set a password
sshd                         # starts on port 8022, not 22
pkg install iproute2         # gives: ip addr show wlan0
ssh -p 8022 <termux-user>@<phone-ip>      # from the laptop
termux-wake-lock             # keep running with screen off
```

Also: Wi-Fi set from DHCP to **Static** so the phone's IP survives restarts. Routine after a reboot: open Termux, run `sshd`.

Why 8022: Termux runs without root, and ports below 1024 need privileges. Known weakness: password login on a non-standard port. Moving the port does not secure it; keys do.

## 4. Certificate problems in week 11, explained correctly

Your old note said the browser warning appeared because `certutil` was missing in the container. **That was wrong.** A container cannot change your laptop's browser trust, with or without `certutil`. Caddy's local CA is trusted only where its root certificate is installed **(docs: Caddy automatic HTTPS)**. The full explanation and your options are in [../networking/dns.md](../networking/dns.md) §8.

Other week-11 failures, in plain words:

| What failed | Why |
|---|---|
| `tanishserver.local` did not resolve | `.local` names need mDNS: something on the network must answer for that name |
| hosts file, LAN IP + self-signed certificate | blocked by permissions and trust, and you have no admin rights on the company network |

**Decision taken:** use a real domain (DuckDNS) that points at a publicly reachable server, so Let's Encrypt can issue a certificate every browser trusts.

Correction on how that works: the HTTP-01 check does **not** use DNS as proof. DNS only tells Let's Encrypt which address to visit; it then fetches a file over **port 80** **(docs: [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/))**. So port 80 must reach Caddy from the internet. Details in [../networking/dns.md](../networking/dns.md) §7.

## 5. The blocker (week 13): no Docker on the phone

Your note says Docker needs kernel features (cgroups, namespaces) that Android kernels are usually built without, and that a GitHub project works around it by running **QEMU**, an emulator, to create a full x86_64 virtual machine with Alpine inside, then running Docker in that **(my notes; I did not verify the kernel claim or the repo)**.

The cost: the phone becomes an emulator host, with performance and complexity concerns.

## 6. The decision still open

| Option | For | Against |
|---|---|---|
| QEMU + Alpine + Docker on the phone | keeps the compose file as is | emulation overhead; many moving parts |
| a small VPS | simplest, public IP and port 80 already available | costs money, which you wanted to avoid |
| Gitea directly in Termux, no Docker | no emulation | different install path from your compose work |

I cannot tell you which is best: I did not measure Gitea's performance on your phone, and I have no data for the QEMU speed.

## 7. Things to settle whichever option you pick

- **Reachability:** a home or mobile connection needs port forwarding for 80/443, or a tunnel. A DDNS client must keep the DuckDNS record updated.
- **Harden SSH on the phone** (keys only) before exposing anything.
- Gitea Actions / CI is a later step.
- Recreate the compose file somewhere in git. **It is not in any repo I could see**, so today it exists only on the laptop.

## 8. Self-test

<details><summary>1. Why is Gitea's port 3000 not published?</summary>
Only Caddy faces the internet and forwards to `gitea:3000` on the internal network. (§1)
</details>

<details><summary>2. Why did the browser warn about Caddy's certificate locally?</summary>
Caddy's local CA root is not installed on the laptop. `certutil` is irrelevant. (§4)
</details>

<details><summary>3. What does Let's Encrypt HTTP-01 need from your network?</summary>
Port 80 reachable from the internet, and a DNS name pointing at that server. (§4)
</details>

<details><summary>4. What stopped the project?</summary>
Docker cannot run in Termux because of Android kernel limits (per your notes). (§5)
</details>

<details><summary>5. What are the three options?</summary>
QEMU VM on the phone, a small VPS, or Gitea without Docker in Termux. (§6)
</details>

## Sources

- Your journal weeks 8, 11, 13 and the previous version of this note.
- https://letsencrypt.org/docs/challenge-types/ and https://caddyserver.com/docs/automatic-https (via [../networking/dns.md](../networking/dns.md)).
- **Not verified:** the Android kernel claim, the QEMU workaround repo, any Gitea configuration.
