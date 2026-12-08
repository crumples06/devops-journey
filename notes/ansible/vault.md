# Ansible Vault and Secrets

Read `fundamentals.md` first (variables and roles are used here).

---

## 1. The problem and the idea

My playbooks need passwords (database, CA). The project is in git. A password written in plain YAML is readable by anyone who can read the repo.

**Ansible Vault encrypts the file.** The encrypted file can be committed. To use it, Ansible needs the **vault password**, which is *not* committed.

```
vault.yml (encrypted, in git)  +  vault password (NOT in git)  =  readable at run time
```

An encrypted file starts like this:

```
$ANSIBLE_VAULT;1.1;AES256
6138...long hex...
```

**If the vault password gets into git, the encryption protects nothing.**

---

## 2. Commands

| Command | Does |
|---|---|
| `ansible-vault create FILE` | New encrypted file, opens an editor |
| `ansible-vault encrypt FILE` | Encrypt an existing plain file |
| `ansible-vault view FILE` | Show contents, file stays encrypted |
| `ansible-vault edit FILE` | Edit, re-encrypts on save |
| `ansible-vault decrypt FILE` | Back to plain text (easy to commit by accident) |
| `ansible-vault rekey FILE` | Change the vault password |

### Three ways to give the password

```bash
--ask-vault-pass                         # type it
--vault-password-file vault_pass.txt     # read from a file (a PATH, never the password itself)
export ANSIBLE_VAULT_PASSWORD_FILE=/root/.vault_pass     # set once; SSH CA project does this in compose
```

---

## 3. Setting it up, step by step

```bash
# 1. Ignore the password file BEFORE creating it
echo "control/vault_pass.txt" >> .gitignore

# 2. Create it
echo "<generated password>" > control/vault_pass.txt

# 3. Confirm git is NOT tracking it. This must print nothing.
git ls-files control/vault_pass.txt

# 4. Write the secret in its own file, then encrypt (from control/)
ansible-vault encrypt roles/db/vars/vault.yml --vault-password-file vault_pass.txt

# 5. Check it decrypts
PAGER=cat ansible-vault view roles/db/vars/vault.yml --vault-password-file vault_pass.txt

# 6. Run
ansible-playbook -i inventory.ini playbook.yaml --vault-password-file vault_pass.txt
```

Step 3 matters because **`.gitignore` has no effect on a file git already tracks**. To stop tracking one: `git rm --cached PATH`, commit, and change the secret.

---

## 4. How the secret reaches a task

```
roles/db/vars/vault.yml  (encrypted)     vault_db_password: "..."
            │  loaded by vars_files in the play
roles/db/vars/main.yml   (plain)         db_password: "{{ vault_db_password }}"
            │  loaded automatically
roles/db/tasks/main.yml                  password: "{{ db_password }}"
```

**Why two names?** It is a convention. Tasks use `db_password`. Anyone searching the repo finds `db_password: "{{ vault_db_password }}"` and knows the real value is in a vault file. Searching inside an encrypted file is impossible.

---

## 5. Getting the encrypted file loaded

**Only `main.yml` is auto-loaded in a role's `vars/`.** A file named `vault.yml` there is ignored until told otherwise.

**Option A: `vars_files` in the play** (Infra-Showcase)

```yaml
- hosts: db
  become: yes
  vars_files:
    - roles/db/vars/vault.yml
  roles:
    - db
```

**Option B: `group_vars/all/`** (SSH CA project). Everything in this folder is loaded automatically.

```
control/group_vars/all/vars.yml    # ca_provisioner_password: "{{ vault_ca_provisioner_password }}"
control/group_vars/all/vault.yml   # encrypted: vault_ca_provisioner_password
```

(`include_vars` as a task is a third way.)

### The bug I hit

- Error: `vault_db_password` is undefined.
- `ansible-vault view` worked, so the file looked fine. Viewing only proves it *decrypts*, not that the playbook *loads* it.
- Cause: nothing loaded `vault.yml`.
- The same mistake had existed earlier in the `hardening` role, unnoticed because no task used the variable.

**Correction to my old notes:** I first blamed role order (`db` ran before `hardening`). That is not how it works: variables of roles listed under `roles:` are visible to the whole play. The file simply was never loaded.

Still good practice: keep a secret with the role that uses it.

---

## 6. What Vault does not protect

Vault protects the secret **in the file**. During a run it is decrypted, and a task can print it or write it to disk.

```yaml
- name: Issue a certificate
  command:
    cmd: step ssh certificate ... --provisioner-password-file /dev/stdin ...
    stdin: "{{ ca_provisioner_password }}"   # sent straight to the program
    stdin_add_newline: false
  no_log: true                               # hide this task's input and output
```

- `no_log: true` keeps it out of the output and logs.
- `stdin:` keeps it out of the process list and off disk, unlike putting it in the command line or a temp file.
- Downside of `no_log`: errors are hidden too. When debugging, remove it only with a throwaway secret.

---

## 7. Vault in CI

The CI machine only has what is in git, so the password file is missing. Store the password as a GitHub **repository secret** and recreate the file during the job:

```yaml
- name: Write vault password file
  env:
    VAULT_PASSWORD: ${{ secrets.ANSIBLE_VAULT_PASSWORD }}
  run: echo "$VAULT_PASSWORD" > control/vault_pass.txt
```

Details in `ci-cd/github-actions.md`.

The SSH CA project takes another route: `bootstrap.sh` generates random passwords into a gitignored `.env` and creates the vault file on each setup, so no secret is stored in git at all.

---

## 8. Four passwords in the SSH CA setup

A **CA** (certificate authority) signs certificates. Ask: *what does this password unlock?*

| Password | Unlocks | Where it is |
|---|---|---|
| Vault password | The encrypted `vault.yml` | Given at run time |
| CA provisioner password | Permission to ask the CA to sign | Inside `vault.yml`; the task passes it to `step` |
| CA key password | The CA's own private keys | A file in the CA container, read at startup |
| SSH key passphrase | A private key file | Turned off for the automation key |

`failed to decrypt JWE: invalid password` = wrong provisioner password (for example, I used the CA key password, or it differs from the one the CA was initialised with).

---

## 9. If a secret gets committed

1. Treat it as compromised.
2. **Change the secret** (new password or key). This is the actual fix.
3. `git rm --cached PATH`, fix `.gitignore`, commit.
4. Rewriting history is optional cleanup and does not undo copies others already have.

For a leaked vault password: `rekey` alone is not enough, because old encrypted versions in history still open with the old password. **Also change the values inside the vault.**

See `git.md`.

---

## 10. Self-test

<details><summary>1. What is safe to commit, and what is not?</summary>
The encrypted file is meant to be committed. The vault password is not.
</details>

<details><summary>2. ansible-vault view works but the playbook says the variable is undefined. Why?</summary>
The file is never loaded. Use vars_files, include_vars or group_vars.
</details>

<details><summary>3. What does --vault-password-file take?</summary>
A path to a file.
</details>

<details><summary>4. I added a file to .gitignore. How do I know it is not tracked?</summary>
git ls-files PATH prints nothing.
</details>

<details><summary>5. Does Vault stop a password appearing in task output?</summary>
Don't rely on it. Add no_log: true.
</details>

---

## Sources

- [Ansible roles: what is loaded, and variable scope](https://docs.ansible.com/projects/ansible-core/2.15/playbook_guide/playbooks_reuse_roles.html)
- Tested with ansible-core 2.22.1: encrypted file header, failure without a password, `vars_files` loading, role variable visibility.
- Project files: `playbook.yaml`, `roles/db/`, `site.yml`, `bootstrap.sh`; journal week 14.
