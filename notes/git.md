# Git: Ignoring Files, Leaked Secrets, Line Endings

**What this note is for:** three real problems you hit, explained so you can recognise them again: a file you "ignored" is still tracked, a credential was committed, and Windows line endings corrupted keys and scripts.

Evidence labels: **(tested)** = I ran it in a throwaway repo; **(my notes)** = from your journal, not re-run; **(docs)** = official documentation.

Related: [security/access-control.md](security/access-control.md) (SSH key rules), [process-management.md](process-management.md) §10 (init scripts), [projects/ansible-devops-infra.md](projects/ansible-devops-infra.md) (where the committed key was found).

---

## 1. Three places a file can be

```
working folder  --git add-->  index (staging)  --git commit-->  history
```

`.gitignore` only affects the first step for files Git has **never** seen. Once a file is in the index or history ("tracked"), Git keeps tracking it whatever `.gitignore` says. Everything in section 2 follows from this.

## 2. `.gitignore` only affects untracked files

**(tested)** I committed `control/ssh_keys/key`, then wrote an ignore rule:

| Step | Result |
|---|---|
| rule `control/ssh_keys/` added, key already committed | `git status` still showed ` M control/ssh_keys/key` after editing it. **Still tracked.** |
| `git rm --cached` on the files, then commit | files remain on disk; `git ls-files` no longer lists them |
| `git log -- control/ssh_keys/key` afterwards | still shows both commits, and `git show HEAD~1:control/ssh_keys/key` still prints the secret |
| a **new** file created in the ignored folder | not shown by `git status` (ignored) |

So `git rm --cached` stops tracking **from now on**. The content stays in history.

### Pattern gotcha **(tested)**

In a fresh repo with untracked `control/ssh_keys/k1`:

| `.gitignore` line | Result |
|---|---|
| `./control/ssh_keys` | **matches nothing**: `git status` listed `?? control/`, and `git check-ignore` found no rule |
| `control/ssh_keys/` | ignored: `.gitignore:1:control/ssh_keys/ control/ssh_keys/k1` |
| `ssh_keys` | also ignored; no slash means "at any depth" |

So: no leading `./`, and a trailing `/` means "directory".

### Checking, correctly

```bash
git ls-files | grep ssh_keys          # is it tracked?
git check-ignore -v path/to/file      # which rule ignores it?
git check-ignore -v --no-index path   # same, even if the file is tracked
```

**Correction to your old note:** `git check-ignore -v` on a **tracked** file prints nothing and exits with 1, even when a rule matches **(tested)**. Without `--no-index` it only answers about untracked files. "No output" does not mean "no rule".

Put secrets in `.gitignore` **before** creating them (as you did for `vault_pass.txt`).

## 3. Leaked credentials: rotate, don't scrub

- Treat a leaked key, password or token as **compromised**, permanently.
- First step: revoke or rotate it. GitHub's guidance says exactly this: if the sensitive data is a secret, you first need to revoke and/or rotate it **(docs: GitHub, "Removing sensitive data from a repository")**.
- Rewriting history can remove the data from a repository only if you coordinate with everyone who cloned it **(docs: GitHub)**; the same page says removing it does not resolve its exposure in existing clones or forks.
- So the order is: generate a new credential, deploy it, retire the old one, **then** commit the `.gitignore` fix and the `git rm --cached`. Cleaning history is optional and secondary.
- Audit habit: after finding one committed secret, check whether other files of the same kind ("gitignore protects them") are tracked. That is how the SSH key was found in your project **(my notes)**.

## 4. CRLF line endings corrupting files

**Background.** Windows ends lines with two bytes (CR LF, `\r\n`); Linux with one (LF, `\n`). With `core.autocrlf=true`, Git on Windows converts LF to CRLF on checkout for files it considers text.

**(tested)** I forced this with `core.autocrlf=true` and re-checked out files:

| File | Result |
|---|---|
| `run.sh` (shebang `#!/bin/bash`) | now `#!/bin/bash^M$` in `cat -A`; running it gave `cannot execute: required file not found`, exit 127 |
| a key-shaped file | `-----BEGIN KEY-----^M$` |
| a real ed25519 key converted to CRLF | `ssh-keygen -y -f` printed `error in libcrypto` (the same symptom you saw) |
| after `sed -i 's/\r$//' file` | the script ran |

Why the script fails: the kernel looks for an interpreter named `/bin/bash\r`, which doesn't exist. The message is misleading: the old note says "No such file or directory"; bash 5.2 here says "required file not found". Both mean the same thing.

### Diagnose

```bash
git config --get core.autocrlf
cat -A file | head -5               # ^M$ at every line end = CRLF
git ls-files --eol                  # i/lf w/crlf = stored LF, checked out as CRLF (tested)
ssh-keygen -y -f keyfile            # errors if the key file is corrupt
```

### Fix

- On disk: `sed -i 's/\r$//' file` **(tested)**.
- Durable, independent of anyone's Git config: `.gitattributes`.

```
ssh_keys/*  -text
*.sh        text eol=lf
```

**(tested)** with `core.autocrlf=true`: the file under `ssh_keys/*` stayed LF (`-----BEGIN KEY-----$`), while an unprotected file next to it became CRLF; and `a.sh` with `*.sh text eol=lf` stayed LF and ran. `-text` means "never convert". `eol=lf` means "always LF in the working folder".

Use broad patterns, for example `control/roles/*/files/** -text`, so the whole class of bug cannot return.

## 5. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| ignored file still shows as modified | already tracked | `git rm --cached`, commit |
| `.gitignore` rule seems to do nothing | leading `./` or missing trailing `/` | `control/ssh_keys/` |
| `check-ignore` prints nothing | file is tracked | add `--no-index` |
| secret removed from latest commit but still visible | history keeps it | rotate the secret |
| `Load key ...: error in libcrypto` | CRLF in a key file | `-text` in `.gitattributes`, re-checkout |
| script says "No such file" but exists | CRLF after the shebang | `sed -i 's/\r$//'`, `eol=lf` |

## 6. Self-test

<details><summary>1. You added a file to `.gitignore` but `git status` still shows changes to it. Why?</summary>
It is already tracked; ignore rules only apply to untracked files. (§2)
</details>

<details><summary>2. After `git rm --cached secret`, is the secret gone?</summary>
Only from future commits. It remains in history. (§2)
</details>

<details><summary>3. What is the first action after committing a private key?</summary>
Rotate it: create a new one, deploy it, retire the old. (§3)
</details>

<details><summary>4. What does `^M$` at line ends in `cat -A` mean?</summary>
Windows (CRLF) line endings. (§4)
</details>

<details><summary>5. How do you make sure keys are never converted, whatever a developer's Git config?</summary>
`.gitattributes` with `-text` on the key paths. (§4)
</details>

<details><summary>6. `git check-ignore -v file` prints nothing. Does that prove no rule matches?</summary>
No. For tracked files you need `--no-index`. (§2)
</details>

## Sources

- All **(tested)** items: throwaway repos, git in my sandbox.
- https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
- Not tested: filter-repo/BFG, behaviour on actual Windows.
