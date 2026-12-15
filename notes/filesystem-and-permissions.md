# Filesystem and Permissions

**What this note is for:** understand `ls -l` output, how permissions really work (including on directories), what links and inodes are, and where things live in the Linux tree.

Evidence labels: **(tested)** = I ran it in my sandbox; **(my notes)** = from your old note, not re-run; **(docs)** = official documentation.

Related: [basics.md](basics.md), [shell-scripting.md](shell-scripting.md), [security/access-control.md](security/access-control.md) (SSH key permission rules).

---

## 1. Reading `ls -l`

```
-rwxr-xr-x 1 root root 0 Dec 10 17:22 s.sh
```

| Part | Meaning |
|---|---|
| `-` | file type: `-` file, `d` directory, `l` symlink, `c` character device |
| `rwx r-x r-x` | permissions for owner, group, everyone else, in that order |
| `1` | number of hard links to this inode (§7) |
| `root root` | owner, group |
| `0` | size in bytes (`-h` for KB/MB) |
| date, name | modification time, name |

Types **(tested)**: `/dev/null` and `/dev/tty` start with `c`; a symlink starts with `l`; a directory with `d`.

Useful flags: `-a` hidden files, `-F` (`--classify`) adds `/` to directories, `@` to symlinks, `*` to executables **(tested)**, `-d` shows the entry itself instead of a directory's contents, `-i` shows inode numbers.

## 2. Permissions as numbers

Each of r, w, x is a bit: r=4, w=2, x=1. Add them per group.

| Octal | Binary per group | String |
|---|---|---|
| 755 | 111 101 101 | `rwxr-xr-x` |
| 640 | 110 100 000 | `rw-r-----` |
| 700 | 111 000 000 | `rwx------` |

**(tested)**: `chmod 755` gave `rwxr-xr-x`; `chmod 640` gave `rw-r-----`; the symbolic form `chmod u+x,g-r` then changed it to `rwx------` (the owner gained x, the group lost r). Check with `stat -c '%a %A' file`.

## 3. What r, w, x mean on a directory

This is the part the old note did not cover, and it is the part people get wrong. **(tested as non-root users; root bypasses most permission checks, which is standard behaviour I did not demonstrate)**

| Bit | On a file | On a directory |
|---|---|---|
| r | read content | **list the names** inside |
| w | change content | **create, rename, delete entries** inside |
| x | run it | **enter it / reach things by name** |

Results:

- Directory `644` for the owner (r, no x): `ls` lists the names, but `cat d/f` is **Permission denied**.
- Directory `711` for others (x only): `ls d` is denied, but `cat d/f` on a known name **works**.
- Directory `744` for others (r only): `ls d` lists `f`, but `cat d/f` is denied.
- Directory `555` (no w): `touch d/new` and `rm d/f` are both denied.
- A file with mode `000` **was deleted** by its owner because the directory was writable: deleting depends on the **directory's** write bit, not the file's.
- `/tmp` is `drwxrwxrwt`, mode `1777`. The trailing `t` is the sticky bit. I did not test its effect here.

## 4. Mistakes that look like bugs

| Symptom | Cause |
|---|---|
| `Permission denied` on a file whose own mode looks fine | a parent directory lacks `x` for you |
| can list a directory but not open files | directory has `r` but not `x` |
| can't delete a file you own | the directory is not writable for you |

## 5. umask: it cannot make files executable

`umask` removes permission bits from the mode a program asks for. New **files** are requested as `666` and new **directories** as `777` (docs: umask(2)).

**(tested)**:

| umask | new file | new dir |
|---|---|---|
| 022 | 644 | 755 |
| 077 | 600 | 700 |
| 000 | **666** | 777 |

Even with `umask 000` a new script is `666`: **no execute bit**. Your old notes (here and in `shell-scripting.md`) considered using `umask` to avoid `chmod +x`; that could never have worked. You still need `chmod +x` per script. The decision to skip `umask` was right, but for a different reason than the one noted.

## 6. `/etc/passwd` and `/etc/shadow`

One line per account, 7 fields separated by `:`:

```
username:x:UID:GID:comment:home:shell
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
```

- **(tested)** every line in my sandbox's file has exactly 7 fields (61 lines).
- The password field is `x`: the real hash is in `/etc/shadow`, which is `rw-r----- root shadow`, while `/etc/passwd` is world-readable **(tested)**.
- **System accounts** (`daemon`, `bin`, ...) run background services with limited rights; their shell is `nologin`, so nobody can log in as them. Human accounts have a real shell. That is why your laptop had 49 lines and two people.

## 7. Links and inodes

An **inode** is the record that holds a file's metadata: size, permissions, type, timestamps, owner, group, and where the data blocks are. **It does not hold the name.** A directory is a table mapping names to inode numbers. (docs: kernel ext4 docs say the inode, not the directory entry, stores the metadata.)

| | Hard link | Symbolic link |
|---|---|---|
| Create | `ln orig hard` | `ln -s orig soft` |
| Inode | **same** as the original | own inode, stores a path |
| After deleting the original | still works | **dangling** |
| Across filesystems | no | yes |
| To a directory | no | yes |

**(tested)** with `orig`, `hard`, `soft`:

- `ls -li` showed `orig` and `hard` with the same inode (885839) and link count 2; `soft` had its own inode and showed `soft -> orig`.
- After `rm orig`: `cat hard` still printed the content; `cat soft` failed with no such file.
- `stat -c %h` went from 2 to 1 when one of two names was removed: the data goes away only when the link count reaches 0 and nothing has the file open.
- `ln D Dh` on a directory: `hard link not allowed for directory`.
- `ln` from `/tmp` to `/dev/shm`: `Invalid cross-device link` (different filesystems).

### Inode limits

The number of inodes is **fixed when an ext4 filesystem is created** (docs: kernel.org says ext4 inode tables are statically allocated at mkfs time). You can run out of inodes with free disk space left. **XFS allocates inodes dynamically** (docs: Red Hat). Check with `df -i` **(tested: 3% used here)**. So "fixed at creation" is true for ext4, not for every filesystem.

## 8. The directory tree

| Path | Purpose (FHS) | Notes |
|---|---|---|
| `/` | root of the tree | `/root` is a different thing: root's home |
| `/bin`, `/sbin`, `/lib` | essential programs and libraries | **(tested)** on this Ubuntu they are **symlinks** to `usr/bin`, `usr/sbin`, `usr/lib` |
| `/boot` | boot loader, kernel | |
| `/dev` | device files | `c` = character device (byte stream), `b` = block device |
| `/etc` | host-specific configuration | |
| `/home` | users' home directories | `cd ~` |
| `/media` | removable media (USB, CD) | |
| `/mnt` | a **temporarily** mounted filesystem | |
| `/proc` | live kernel and process info | one numbered directory per PID **(tested: `/proc/<pid>`)** |
| `/tmp`, `/var`, `/usr`, `/opt` | temporary files, variable data, programs, add-on software | |

(docs: Filesystem Hierarchy Standard 3.0 lists these; `/home` is marked optional.)

**Correction:** the old note says each home directory "can have its own `bin`, `dev`, `etc`". That is not part of the standard. The FHS defines `/home` only as holding users' home directories; what is inside is up to the user. If you saw such folders, they were created by something specific, and I could not tell what from the note.

`/bin` on your laptop held real files and symlinks like `GET -> lwp-request`; on merged-`/usr` systems `/bin` itself is the symlink, as above.

## 9. Self-test

<details><summary>1. What do the three `rwx` groups in `ls -l` stand for?</summary>
Owner, group, everyone else, in that order. (§1)
</details>

<details><summary>2. What does 640 mean?</summary>
Owner read+write, group read, others nothing: `rw-r-----`. (§2)
</details>

<details><summary>3. A directory has mode 711 for others. Can they `ls` it? Can they `cat` a known file in it?</summary>
`ls` no, `cat` yes (if the file itself is readable). (§3)
</details>

<details><summary>4. You own a file but cannot delete it. Why?</summary>
Deleting needs write permission on the directory, not on the file. (§3)
</details>

<details><summary>5. Can `umask` make new scripts executable?</summary>
No. New files start at 666, so there is never an execute bit. (§5)
</details>

<details><summary>6. You delete the original of a hard link and of a symlink. What happens to each?</summary>
Hard link still works; symlink dangles. (§7)
</details>

<details><summary>7. Disk has free space but you cannot create files. What do you check?</summary>
`df -i`: you may be out of inodes (fixed at creation on ext4). (§7)
</details>

## Sources

- Tested in my sandbox: permissions, umask, links, directory bits, passwd fields.
- umask: https://man7.org/linux/man-pages/man2/umask.2.html
- ext4 static inode tables: https://kernel.org/doc/html/v7.2/_sources/filesystems/ext4/inode_table.rst.txt ; XFS dynamic inodes: https://access.redhat.com/node/5687161
- FHS 3.0: https://specifications.freedesktop.org/fhs/latest-single
- Not re-tested: sticky-bit behaviour, `/boot` contents, `/dev/hpet`.
