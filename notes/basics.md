# Shell Basics

**What this note is for:** the everyday commands and shell features from week 1. After a few months away you should be able to read any one-liner in your other notes and know what each symbol does.

Evidence labels: **(tested)** = I ran it in my sandbox (Ubuntu, bash 5.2) while writing this note; **(my notes)** = from your old note, not re-run; **(docs)** = official documentation. Anything not labelled is plain definition.

Related: [filesystem-and-permissions.md](filesystem-and-permissions.md) (permissions, links), [shell-scripting.md](shell-scripting.md) (exit status, `set -e`, `$?`), [process-management.md](process-management.md) (pipes' siblings: `&`, `jobs`).

---

## 1. The one idea that explains most surprises

**The shell rewrites your command line before the program ever sees it.** Wildcards (`*`, `?`), braces (`{a,b}`), `$(( ))`, `~` and variables are all expanded by the shell first. The program only receives the final list of words.

Proof **(tested)**: with `touch a1 a2` and `set -x`, typing `echo a*` made the shell run `echo a1 a2`. `echo` never saw a `*`.

## 2. Command anatomy

```
command [options] [arguments]
ls      -l --all   /etc
```

- **options** change behaviour (`-l`, `--all`); single-letter options can be combined: `ls -la`.
- **arguments** say what to act on.

## 3. Moving around

| Command | Goes to | Note |
|---|---|---|
| `cd ~` | your home, `/home/<you>` | `~` is expanded by the shell |
| `cd /` | the top of the whole tree | **not** the same as `~` |
| `cd -` | the previous directory | prints it, and toggles back and forth |

**(tested)**: `cd /tmp; cd /; cd ~; cd -` landed back in `/`.

## 4. Reading files

| Command | Use |
|---|---|
| `cat file` | print the whole file (fine for short files) |
| `cat --number file` | with line numbers **(tested)** |
| `cat f1 f2 > f3` | join two files into a third **(tested)** |
| `cat > notes.txt` | type text, finish with Ctrl+D |
| `less file` | scroll a long file; `/word` searches, `q` quits |

Rule of thumb: `cat` to dump, `less` to read.

## 5. Wildcards (globbing)

The shell turns a pattern into the list of matching **file names** (section 1).

| Pattern | Matches |
|---|---|
| `*` | any run of characters |
| `?` | exactly one character |
| `[abc]` | one of a, b, c |
| `[[:upper:]]*` | names starting with an uppercase letter **(tested)** |
| `[![:lower:]]*` | names **not** starting with a lowercase letter **(tested: matched `Zed` and `9x`)** |

Classes: `[:alnum:]`, `[:alpha:]`, `[:digit:]`, `[:lower:]`, `[:upper:]`. This is not regex; it is a simpler language that only matches file names.

### The `ls l*` surprise, explained **(tested)**

With a file `lfile` and a directory `lib/`, `ls l*` printed `lfile` **and** the contents of `lib`. Why: the shell expanded `l*` to `lfile lib`. `ls` was then asked to list two names; for a directory name it lists what is inside. Use `ls -d l*` to see the entries themselves (printed `lfile` and `lib`).

## 6. Copy, move, remove

| Command | Behaviour | Tested |
|---|---|---|
| `cp a b` | `b` gets a's content | |
| `cp -R d1 d2` where `d2` **exists** | creates `d2/d1` | yes: `d2/d1/f` |
| `cp -R d1 d3` where `d3` **does not exist** | creates `d3` as a copy of `d1` | yes: `d3/f` |
| `mv a b` | rename (if `b` is not a directory) | yes |
| `mv dir1 dir2` | move into `dir2` if it exists, else rename | yes: `m3/m2` |
| `rm -r dir` | delete recursively | |

`rm` has **no trash**: after `rm gone`, `ls gone` says no such file **(tested)**. Run `echo rm *.log` first to see what the glob will expand to.

## 7. Redirection and pipes

| Symbol | Meaning |
|---|---|
| `>` | send stdout to a file, **overwriting** it |
| `>>` | send stdout to a file, **appending** |
| `\|` | stdout of the left command becomes stdin of the right |

**(tested)**: `echo one > o.txt; echo two > o.txt` leaves only `two`; `echo three >> o.txt` then leaves `two` and `three`.

`ls -l /usr/bin | less` is the classic use: browse a huge listing without making a file.

## 8. Arithmetic and braces

```bash
echo $((2+3+7))        # 12   (tested)
echo $(((5**2)+3))     # 28   (tested)
echo F-{A,B,C}-B       # F-A-B F-B-B F-C-B   (tested)
echo {1..5}            # 1 2 3 4 5           (tested)
```

`$(( ))` does **integer** arithmetic only.

## 9. Aliases and functions

```bash
alias l='ls -l'          # no spaces around =
```

- `alias l = 'ls -l'` fails: bash tries to alias three separate words and reports `alias: l: not found`, `alias: =: not found` **(tested)**.
- An alias typed in a terminal lasts for that session; putting it in `~/.bashrc` makes it permanent **(my notes; standard bash behaviour, not re-tested)**.
- For anything with more than one command, use a function:

```bash
today() {
    echo -n "Today's date is "
    date +"%A, %B %-d, %Y"
}
```

## 10. Running your own scripts as commands

1. The file must be executable: `chmod +x name`. (`umask` cannot do this for you: see [filesystem-and-permissions.md](filesystem-and-permissions.md) §5.)
2. Its folder must be on `PATH`. `echo $PATH` lists the folders in search order. You use `~/.local/bin`.
3. The file name **is** the command name: `helloworld`, not `helloworld.txt`.

## 11. Mistakes table

| Symptom | Cause | Fix |
|---|---|---|
| `title: command not found` after `title = "x"` | spaces around `=`; bash ran `title` as a command (exit status 127) **(tested)** | `title="x"` |
| `ls l*` shows files you did not expect | the glob also matched directories | `ls -d l*` |
| a file's old content vanished | used `>` instead of `>>` | use `>>` to append |
| `cp -R d1 d2` made `d2/d1` | `d2` already existed | remove `d2` first or copy `d1/.` into it |
| deleted the wrong files | `rm` with a wildcard, no trash | `echo` the command first |
| alias gone after closing the terminal | defined only in that session | add it to `~/.bashrc` |

## 12. Self-test

<details><summary>1. What does the shell do with `echo a*` before `echo` runs?</summary>
Replaces `a*` with the matching file names, e.g. `echo a1 a2`. (§1)
</details>

<details><summary>2. Difference between `cd /` and `cd ~`?</summary>
`/` is the top of the whole filesystem; `~` is your home directory. (§3)
</details>

<details><summary>3. Why did `ls l*` list the inside of a directory?</summary>
`ls` received the directory's name and lists directories' contents by default; `-d` stops that. (§5)
</details>

<details><summary>4. `>` vs `>>`?</summary>
`>` overwrites, `>>` appends. (§7)
</details>

<details><summary>5. Why does `alias l = 'ls -l'` fail?</summary>
Spaces around `=` split it into separate words. (§9)
</details>

## Sources

- Commands marked **(tested)**: run in my sandbox, bash 5.2.21.
- Your week-1 notes for everything marked **(my notes)**.
- Not re-tested: `.bashrc` persistence, `less` keys.
