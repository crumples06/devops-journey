# Shell Scripting

**What this note is for:** write small, safe bash scripts and remember why each habit exists. If you only read one section, read §2 (`set -euo pipefail` and its traps).

Evidence labels: **(tested)** = I ran it in my sandbox (bash 5.2.21); **(my notes)** = from your journal, not re-run; **(docs)** = official documentation.

Related: [basics.md](basics.md), [process-management.md](process-management.md), [systemd.md](systemd.md) (running a script as a service), [filesystem-and-permissions.md](filesystem-and-permissions.md) (`chmod`, `umask`).

---

## 1. Script skeleton

```bash
#!/bin/bash
set -euo pipefail

name="${1:-}"                 # first argument, empty if missing
if [ -z "$name" ]; then
    echo "usage: $0 NAME" >&2
    exit 2
fi
echo "hello $name"
```

- First line `#!/bin/bash`: which program runs the file. It must not have a CRLF ending (see [git.md](git.md) §4).
- Make it executable: `chmod +x script`. `umask` cannot do this for you; new files never get an execute bit **(tested, see [filesystem-and-permissions.md](filesystem-and-permissions.md) §5)**.
- To use it as a command: put it in a folder on `PATH` (`~/.local/bin`), and name it without an extension.

## 2. `set -euo pipefail`: what each letter does

| Option | Effect | Tested |
|---|---|---|
| `-e` | stop at the first failing command | `false; echo x` printed `x` without `-e`; with `-e`, exit status 1 and nothing printed |
| `-u` | using an unset variable is an error | `echo "$1"` with no argument: `$1: unbound variable` (bash exited with status 127 here) |
| `-o pipefail` | a pipeline fails if **any** part fails | `false \| true`: status 0 without, **1 with** |

Use `${1:-default}` to read a possibly-missing argument under `-u` **(tested: prints `default`)**. This is what fixed your `shiftingParameters` bug.

### `set -e` does not do what people think **(tested)**

| Case | What happened |
|---|---|
| failing command inside `if`, or before `\|\|` | **not** treated as an error: `if false; then :; fi; false \|\| true` survived |
| `x=$(false)` | the script **stops** |
| a function called as `if f; then`, containing `false` | `-e` is ignored **inside** it: it continued to the next line |
| `((n=0))` | the arithmetic result 0 means "false" (status 1), so the script **stops** |
| `n=$((n+1))` | fine |

Practical rules: don't rely on `-e` inside functions used in conditions; use `n=$((n+1))` instead of `((n++))` style when `-e` is on; check critical steps explicitly.

## 3. Variables

```bash
title="System Information"      # no spaces around =
echo "$title"                   # always quote
```

- `title = "x"` fails: bash runs `title` as a command, exit status 127 **(tested)**.
- **Unquoted variables break tests** **(tested)**: with `v=""`, `[ $v = x ]` gives `[: =: unary operator expected` (status 2). `[ "$v" = x ]` works.
- **Don't reuse names bash uses.** `LINES` and `COLUMNS` are set by bash itself: the manual says they are set automatically if `checkwinsize` is enabled, or in an interactive shell on window resize, and POSIX warns against using them as your own names **(docs)**.
  - Reproduced **(tested)**: in a script attached to a terminal (40 rows), `LINES=5; ls >/dev/null; echo $LINES` printed **40**. Bash overwrote my value after the external command `ls` ran. Without a terminal (a plain `bash -c`) `LINES` stayed empty. That is your `processSnapshot` bug: `head -n "$LINES"` silently used the terminal height.
  - Fix: use another name (`MAX_LINES`, which stayed `5`).

## 4. Output and redirection

```bash
./sysinfo > sysinfo.html        # stdout to a file, overwrite
./sysinfo >> log.txt            # append
cmd 2>/dev/null                 # discard error messages
echo "error" >&2                # write to stderr
```

## 5. Exit status

Every command ends with a number; **0 = success, anything else = failure**. `$?` holds the last one.

**(tested)**

| Command | `$?` |
|---|---|
| `true` | 0 |
| `false` | 1 |
| `ls /nonexistent` | 2 |
| `grep -q zzz /etc/passwd` (no match) | 1 (not an error, "found nothing") |
| unknown command | 127 |

Your script's own exit code: `exit N`, or the status of the last command.

## 6. Conditions (`test`, `[ ]`, `[[ ]]`)

```bash
if [ -f .bash_profile ]; then
    echo "You have a bash_profile"
else
    echo "You don't have one"
fi
```

- Spaces inside the brackets are mandatory: `[ -f /etc/passwd]` fails with `missing ']'` (status 2) **(tested)**.
- Quote variables inside `[ ]` (§3).
- `[[ ... ]]` is bash's extended test and supports regex:

```bash
for v in 12 -3 abc 4.5 ""; do
    [[ $v =~ ^-?[0-9]+$ ]] && echo "$v int" || echo "$v NOT int"
done
```
**(tested)**: `12` and `-3` are ints; `abc`, `4.5` and the empty string are not. This is the check your `evenOdd` script uses.

## 7. Positional parameters and `shift`

| Name | Meaning |
|---|---|
| `$0` | script name |
| `$1`, `$2`, ... | arguments |
| `$#` | number of arguments (not counting `$0`) |
| `shift` | drop `$1`; `$2` becomes `$1` |

```bash
while [ $# -gt 0 ]; do
    echo "arg: $1"
    shift
done
```
**(tested)** with `./pp.sh a "b c" d`: `$#` was 3; the loop printed `a`, `b c`, `d` (quotes keep `b c` together); afterwards `$#` was 0.

Your `sysinfo` script uses this to handle `-i` (ask for output file), `-h` (help), `-f FILE` **(my notes)**.

## 8. Loops and `case`

```bash
for i in {1..5}; do echo "$i"; done

n=0
while [ "$n" -lt 3 ]; do n=$((n+1)); done

case "$answer" in
    y*|Y*) echo "yes" ;;
    *)     echo "no"  ;;
esac
```
All three forms ran correctly **(tested)**.

## 9. `trap`: run code on a signal or on exit

```bash
trap 'echo "cleanup on EXIT"' EXIT
trap 'echo "caught INT"; exit 130' INT
```

**(tested)**: sending SIGINT printed `caught INT`, then `cleanup on EXIT`, and the script's status was 130 (128 + signal 2). Use `EXIT` for cleanup that must always run. SIGKILL cannot be trapped (see [process-management.md](process-management.md) §5).

## 10. awk

Reads input line by line and splits it into fields.

```
awk 'pattern { action }' file
```

| Item | Meaning |
|---|---|
| `$0`, `$1`, `$NF` | whole line, first field, last field |
| `NR`, `NF` | line number, number of fields |
| `FS`, `OFS`, `RS`, `ORS` | input/output field and record separators |
| `-F:` | set the field separator |
| `-v var="$shellvar"` | pass a shell variable in |

**(tested)** on a 4-line file:

```bash
awk 'NR==2, NR==3 {print NR,$0}' d.txt       # lines 2 to 3 inclusive
awk '{print $NF}' d.txt                      # last field of each line
awk -v threshold="2" '$2>threshold {print $3}' d.txt
echo "a:b:c" | awk -F: '{print $2, NF}'      # b 3
awk '$2 ~ /^[34]$/ {print $1}' d.txt         # regex match on a field
```
Your zombie finder is the same idea: `ps -eo pid,s,comm | awk '$2 ~ /^Z/ { print }'`.

## 11. Scripts you wrote **(my notes; I could not see them)**

| Script | What it does |
|---|---|
| `sysinfo` | HTML system report; `-i`, `-h`, `-f` flags |
| `evenOdd` | validates an integer with a regex, then modulo 2 |
| `shiftingParameters` | `shift` practice; fixed an unbound-variable bug |
| `zombieProcesses` | zombies via `ps` + `awk` |
| `processSnapshot` | live process list by RAM; flags > 500 MB; hit the `$LINES` bug |
| `boot-time-check` | compares boot time to a threshold, `notify-send` if slower; run by a systemd user unit ([systemd.md](systemd.md) §7); the threshold is still hardcoded |

## 12. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| `command not found` on an assignment | spaces around `=` | `x="1"` |
| `[: missing ']'` | no space before `]` | `[ -f file ]` |
| `unary operator expected` | unquoted empty variable | `"$v"` |
| script keeps going after an error | no `set -e`, or error hidden in `if`/`\|\|` | `set -euo pipefail`; check key steps |
| script stops on `((n=0))` | arithmetic result 0 returns status 1 | use `n=$((...))` |
| `head -n "$LINES"` uses terminal height | variable name collides with bash's own | rename |
| "no such file" on a script that exists | CRLF after shebang | [git.md](git.md) §4 |

## 13. Self-test

<details><summary>1. What does `set -o pipefail` change?</summary>
A pipeline fails if any command in it fails, not just the last. (§2)
</details>

<details><summary>2. Why does `[ $v = x ]` break when v is empty?</summary>
It becomes `[ = x ]`; quote the variable. (§3)
</details>

<details><summary>3. Why did your `$LINES` variable change by itself?</summary>
Bash sets LINES from the terminal size; reuse a different name. (§3)
</details>

<details><summary>4. Exit status when `grep` finds nothing?</summary>
1. 0 means found, 1 not found, 2 error. (§5)
</details>

<details><summary>5. What does `shift` do?</summary>
Removes `$1`, moves the rest down by one. (§7)
</details>

<details><summary>6. When does a `trap ... EXIT` run?</summary>
Whenever the script exits, including after a caught signal. (§9)
</details>

## Sources

- Tested in my sandbox with bash 5.2.21 (not tested: `shellcheck`, not installed).
- LINES/COLUMNS: https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html and the bug-bash thread https://go.mail-archive.com/bug-bash@gnu.org/msg35941.html (Bash 5.3 man page text quoted there; POSIX warning about reusing these names).
- Your scripts could not be viewed, only your descriptions.
