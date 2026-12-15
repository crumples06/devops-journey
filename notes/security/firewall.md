# Firewall

**What this note is for:** how `ufw` works, how to enable it without locking yourself out, and why you skipped firewalls inside containers.

Evidence labels: **(tested)** = I ran it; **(my notes)** = from your journal; **(docs)** = documentation.

**How I tested:** I installed `ufw` in my sandbox and ran it only inside a throwaway network namespace (`unshare -n`), so it could not touch the sandbox's real network. My sandbox's root has nearly all capabilities, so this does **not** reproduce a default Docker container.

Related: [access-control.md](access-control.md), [../networking/fundamentals.md](../networking/fundamentals.md), [../docker/networking.md](../docker/networking.md).

---

## 1. The idea

A firewall decides which packets may enter, leave or cross a machine. On Linux the packet filter is **netfilter**, inside the kernel. `iptables` and `nftables` are the tools that write its rules. **`ufw`** ("Uncomplicated Firewall") is a simpler front-end that writes those rules for you.

## 2. Defaults

| Direction | Default |
|---|---|
| incoming | **deny** |
| outgoing | **allow** |
| routed (forwarding) | disabled |

**(tested)** `ufw status verbose` after enabling printed `Default: deny (incoming), allow (outgoing), disabled (routed)`. The same defaults are described by DigitalOcean, Vultr and Ubuntu guides (docs). ufw is installed but **inactive** by default on Ubuntu until you enable it (docs).

## 3. The one rule that prevents a lockout

If you are connected over SSH, **allow SSH before enabling**: with default-deny incoming, enabling first cuts off your own session (docs: DigitalOcean, "Always Allow SSH Before Enabling UFW").

```bash
sudo ufw allow OpenSSH      # first
sudo ufw enable
sudo ufw status verbose
```

**(tested)** in my namespace: `allow OpenSSH` showed `22/tcp (OpenSSH) ALLOW IN Anywhere`; `enable` answered `Firewall is active and enabled on system startup`.

## 4. Everyday commands

```bash
sudo ufw allow OpenSSH            # by application profile
sudo ufw allow from 10.0.0.5      # one address
sudo ufw deny from 192.168.99.0/24   # a subnet
sudo ufw status numbered          # rules with numbers
sudo ufw status verbose
```

**(tested)** `status numbered` listed rules in order: 1 OpenSSH allow, 2 allow from 10.0.0.5, 3 deny from 192.168.99.0/24. Order matters because the first matching rule wins (standard firewall behaviour; I only confirmed the listing).

### What ufw writes underneath

**(tested)** after `enable`, `iptables -S` began with `-P INPUT DROP`, `-P FORWARD DROP`, `-P OUTPUT ACCEPT`, followed by many `ufw-*` chains (`ufw-before-input`, `ufw-after-input`, ...). So default-deny is literally the chain policy `DROP`, and your rules live in `ufw-*` chains that `INPUT` jumps to. I did not read each generated rule.

## 5. Why `ufw` and `fail2ban` failed in your containers

Both must change the kernel's firewall rules, which requires the capabilities **NET_ADMIN** and **NET_RAW**.

- Docker's default capability set is: AUDIT_WRITE, CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, MKNOD, NET_BIND_SERVICE, NET_RAW, SETFCAP, SETGID, SETPCAP, SETUID, SYS_CHROOT (docs: CIS Docker benchmark, 5.3). **NET_ADMIN is not in it**, and CIS lists it among capabilities that are usually not needed (docs). So `iptables` calls fail.
- The netfilter tables belong to the **host kernel**, not the container.

You could grant the capabilities, but chose not to **(my notes)**:

- that gives every container much more privilege than the benefit justifies;
- in a real deployment, firewalling belongs at the **host or cloud** layer (host `ufw`, cloud security groups).
- Separation between containers is done with **networks**, not rules: [../docker/networking.md](../docker/networking.md).

Not forcing a feature is a legitimate engineering decision. I did not re-create the Docker failure itself (no unprivileged Docker run available here); this explanation rests on the docs above and on your notes.

## 6. Correction

The old note referred to `iptables-nftables.md "once that's covered"`. That file does not exist in your notes yet.

## 7. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| SSH session dies when ufw is enabled | SSH not allowed first | `ufw allow OpenSSH` before `enable` |
| `iptables` fails in a container | no NET_ADMIN capability | firewall at the host/cloud layer |
| a deny rule has no effect | an earlier allow matches first | check `status numbered`, reorder |

## 8. Self-test

<details><summary>1. What are ufw's default policies?</summary>
Deny incoming, allow outgoing, routed disabled. (§2)
</details>

<details><summary>2. What do you do before `ufw enable` on a remote machine?</summary>
`ufw allow OpenSSH`. (§3)
</details>

<details><summary>3. What does default-deny look like in iptables?</summary>
`-P INPUT DROP`. (§4)
</details>

<details><summary>4. Why can't ufw run in a default container?</summary>
It needs NET_ADMIN, which Docker doesn't grant by default. (§5)
</details>

<details><summary>5. Where should firewalling be done for containers?</summary>
At the host or cloud layer, plus Docker networks. (§5)
</details>

## Still to cover

- Writing `iptables`/`nftables` rules directly.
- `fail2ban` on a real host or the phone server (needs NET_ADMIN/NET_RAW).

## Sources

- Tested: ufw defaults, rules, `iptables -S` in an isolated network namespace.
- https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands , https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu
- Docker default capabilities: https://tenable.com/audits/items/CIS_Docker_Community_Edition_L1_Docker_v1.1.0.audit:542368fae719653b31a6f5cd270f02f9
- Not tested: a real Docker run without NET_ADMIN, `fail2ban`, cloud security groups.
