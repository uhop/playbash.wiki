# Usage

`playbash` runs bash playbooks across one or many hosts in parallel, collects the events each
playbook reports, and prints one summary at the end. This page covers every command and option. For
writing playbooks, see [Playbooks](./Playbooks).

## Quick start

The following commands show the common forms:

```bash
playbash list                                       # playbooks this machine can run
playbash hosts                                      # the inventory's hosts and groups
playbash run web1 daily                             # one host
playbash run web1,web2,db1 daily                    # a list of hosts
playbash run linux daily                            # a group from the inventory
playbash run all,-web2 daily                        # all without web2
playbash run all,@self daily                        # all and this machine, which runs locally
playbash run @self daily --report                   # this machine, with a plain-text report
playbash exec all -- uname -a                       # one command on every host
playbash push db1 ./setup.sh                        # upload a script and run it
playbash put all ./config.json /etc/app/config.json # copy a file to every host
playbash get all /etc/hostname /tmp/hostname-{host}.txt # copy a file from every host
```

## Commands

Every command takes its targets first: a comma-separated list of hosts and groups from the
[inventory](#inventory), `-name` to remove one, and `@self` for this machine.

| Command                                         | What it does                                                                    |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| `playbash run TARGETS PLAYBOOK`                 | Run a playbook by name, or a script or a folder by path                         |
| `playbash push TARGETS SCRIPT_PATH`             | Upload a script or a folder and run it                                          |
| `playbash debug TARGETS PLAYBOOK`               | Run with the live view off and every event, `info` too, in the summary          |
| `playbash exec TARGETS [--] COMMAND...`         | Run one command through the same pipeline, with no playbook                     |
| `playbash put TARGETS LOCAL_PATH [REMOTE_PATH]` | Copy a file or a folder to the targets                                          |
| `playbash get TARGETS REMOTE_PATH [LOCAL_PATH]` | Copy a file or a folder from the targets                                        |
| `playbash list`                                 | List the playbooks this machine can run; bundled ones are marked                |
| `playbash hosts`                                | List the hosts with their addresses, then the groups                            |
| `playbash log [HOST] [PLAYBOOK]`                | Show the latest log of a run, with terminal escapes removed                     |
| `playbash log [HOST] [PLAYBOOK] --stats`        | Count the logs and their sizes, by host or by playbook                          |
| `playbash log [HOST] [PLAYBOOK] --prune AGE`    | Delete logs older than AGE; a dry run unless `--apply` is given                 |
| `playbash doctor`                               | Check this machine's setup and every host's reach                               |
| `playbash --libs`                               | Print the folder of the installed package's `playbash.sh` and `playbash-pkg.sh` |

### Options

| Option              | Meaning                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `-n, --lines N`     | Lines of live output (5 by default for `run`, `push`, and `debug`; 0 for `exec`)            |
| `-p, --parallel N`  | Hosts at a time (0 by default, which means all)                                             |
| `--asc`, `--desc`   | Sort the hosts by name, from A to Z or from Z to A (in the order of the targets by default) |
| `--sudo`            | Ask for a password once and type it into each host's prompt ([Sudo support](#sudo-support)) |
| `--report`          | Print a plain-text summary of the actionable events on stdout (`run`, `push`)               |
| `-N, --no-precheck` | Skip the reach check before the run                                                         |
| `--stats`           | Show log counts and sizes (`log`)                                                           |
| `--by-command`      | Break the stats down by playbook within each host (`log`)                                   |
| `--prune AGE`       | Delete logs older than AGE, such as `2w`, `7d`, or `24h` (`log`)                            |
| `--apply`           | Delete for real with `--prune`                                                              |
| `--verbose`         | List each file in a `--prune` dry run                                                       |

Exit status: a single-host run exits with the host's status; a run on several hosts exits 1 when any
host failed, else 0; a run cancelled with Ctrl-C exits 130.

### Path templates

`put`, `get`, and `push` expand `{host}` in a path for each target:

```bash
playbash get all /etc/hostname /tmp/hostname-{host}.txt
playbash put all /tmp/hostname-{host}.txt /etc/hostname
playbash push all /tmp/{host}/setup.sh    # skips a host without its file
```

A `get` from several hosts needs `{host}` in the local path, so that one host's file doesn't
overwrite another's. The default local path is the file's name for one target, and `{host}-NAME` for
several.

### What a copy keeps and replaces

- **A file keeps its permissions** in both directions, so a private key stays private. `get` leaves
  a setuid, setgid, or sticky bit behind.
- **A file is replaced only by a whole one.** It arrives under a temporary name, and a copy that
  fails or that you cancel leaves the old file as it was.
- **A file never replaces a folder.** To put a file in a folder, end the path with `/`:
  `playbash put web1 ./nginx.conf /etc/nginx/`.
- **A folder is merged** into the one that is there. If some of its files can't be read, the copy
  fails and names them, and the other files are copied.

### Custom playbook paths

A playbook argument to `run` or `debug` that contains `/` is a path to a script, which is always
pushed and needs no `playbash-` prefix:

```bash
playbash run db1 ./check-disk.sh     # pushed, with a notice
playbash push db1 ./check-disk.sh    # the same, explicitly
```

On `@self`, a path runs in place.

#### Folder playbooks

A path can also name a folder, for a playbook that ships helpers of its own. The whole folder is
uploaded as one bundle:

```bash
playbash run db1 ./reports/disk/
```

- The folder needs an executable `main.sh`. `playbash` checks it before any SSH work and names the
  `chmod +x` command when the bit is missing.
- The tree is extracted into `~/.cache/playbash-staging/FOLDER/` on the host, beside the helper.
- `main.sh` finds its siblings through `SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)`, since the
  wrapper runs it by its absolute path.
- It sources the helper as a single-file playbook does:
  `source "${PLAYBASH_LIBS:-$HOME/.cache/playbash-staging}/playbash.sh"`.
- A path with `{host}`, such as `./reports/{host}/`, pushes each host its own folder.
- A pushed playbook can call only what the host has: a script it runs that the host lacks fails
  there.

The following layout is a folder playbook:

```text
reports/disk/
├── main.sh        # entry point, executable; sources playbash.sh and helper.sh
└── helper.sh      # a helper main.sh sources
```

## Inventory

`~/.config/playbash/inventory.json` names everything `playbash` may reach. A name the inventory
doesn't list is refused before anything connects, so a server you reach with plain `ssh` stays out
unless you add it. The file maps your network, so keep it out of public repositories; to copy it to
your other machines, use `put`:

```bash
playbash put all ~/.config/playbash/inventory.json ~/.config/playbash/inventory.json
```

The following inventory has three groups and two hosts with addresses of their own:

```json
{
  "linux": ["web1", "web2", "db1"],
  "mac": ["mini"],
  "all": ["linux", "mac"],
  "db1": "db1.example.com",
  "web2": {"address": "10.0.0.5", "user": "deploy"}
}
```

- **An array of strings** is a group. A member names a group or a host, or, after `-`, a host or a
  group to remove. A member that names no group is a host whose address is its name.
- **A string** is a host's address, needed only when it differs from the name.
- **An object with `address`** is the same, with other keys kept for your reference. Users, ports,
  and keys belong in `~/.ssh/config`.

A host or group name holds only letters, digits, `.`, `_`, and `-`, and starts with a letter, a
digit, or `_`. A name reaches remote command lines and log paths, so `playbash` refuses any other
before it connects.

### A host's own playbooks and pushed ones

`all` is an ordinary group, kept by convention for the hosts that `playbash run all daily`
maintains.

Every run stages the PTY wrapper, the helper, and the package-manager steps in
`~/.cache/playbash-staging/` on each host. One SSH call compares their SHA-256 hashes with the
package's copies, and a file that differs is uploaded. Then `run` uses the host's own
`~/.local/bin/playbash-NAME`; a host without it gets this machine's copy pushed, your
`~/.local/bin/playbash-NAME` or else the bundled example, and its status line says `(pushed)`.
`exec` stages only the wrapper. `put` and `get` need SSH alone; `run`, `exec`, and `push` also need
Python 3 on the host.

Keep your hosts in groups by operating system and build `all` from them, so a host added without a
group stays out of `all`.

### Group arithmetic

- A group's hosts are its additions, in order and without duplicates, minus its removals. A removal
  applies wherever it stands: `["-web2", "all"]` is the same as `["all", "-web2"]`.
- A group may name any group anywhere in the file. A cycle is an error that names it.
- Removing a name that is neither a host nor a group is an error, so a typo can't leave a host in.
- Target lists on the command line follow the same rules: `playbash run all,-web2 daily`. Start the
  list with an addition, since a leading `-web2` reads as an option.

Tab completion offers `@self`, the groups, and the hosts, and completes a removal after a `-`. To
turn it on, add `eval "$(playbash --bash-completion)"` to `~/.bashrc`.

### @self

`@self` is this machine, under its hostname. It runs with no SSH and needs `python3`, and otherwise
works like any other host: a playbook gets a terminal, and `--sudo` and Ctrl-C work. That makes it
the form for scheduled runs (`playbash run @self daily`). It works in lists too:
`playbash run all,@self daily`. Any other name for this machine is skipped (see
[Self detection](#self-detection)), and a group can't name `@self`.

### Offline hosts

Before any SSH work, the runner checks every target's reach in parallel with
`ssh -o ConnectTimeout=2 true`. A host that doesn't answer shows `offline` and counts neither as a
success nor as a failure. `-N` skips the check.

### Compressed transfers

Transfers compress with zstd when the host has the `zstd` binary:

- `put` and `get` of a folder send a tar stream through zstd.
- `put` and `get` of a file send its content through zstd.
- Staging a folder playbook, the helper files, or a pushed script works the same way.

On text such as scripts, configuration, and logs, that sends 3 to 5 times fewer bytes. A file goes
through zstd whenever the host has it, even when its content is compressed already, which costs 1–2%
in framing. This machine compresses with Node's built-in zstd, so it needs no `zstd` binary.

The runner asks each host once with `command -v zstd` and caches the answer in
`~/.cache/playbash/capabilities/HOST.json`. `playbash doctor` asks again and shows `zstd: present`
or `zstd: missing on remote`; run it after you install zstd on a host, or delete the host's file. A
host without zstd gets an uncompressed transfer.

## One host or many

A single target uses the **live rectangle**: the last lines of output, with terminal escapes other
than colors removed. In a live view, blank lines in a row show as one; a file and `playbash log`
keep them all.

Several targets use a **status board**: a line for each host, updated in place, then the last lines
of the host that printed most recently, kept on screen for at least 500 ms. `exec` shows each host's
output in the summary instead; `-n 5` turns the live lines on. Each host's log goes to
`~/.cache/playbash/runs/HOST/PLAYBOOK/`.

The board lists the hosts in the order of the targets, with the finished ones first. `--asc` and
`--desc` sort them by name in the board and in the summary; with `-p`, hosts start in that order
too. If you give both, the last one wins. On a short terminal, it shows fewer live lines, then fewer
hosts, and counts the rest: `… 8 more: 6 running, 1 failed, 1 ok`.

After the run, each host's events print in the order of the targets, or sorted if you asked for it,
and a failed section prints its last two lines under its name. What several hosts share appears once
more at the end as one line: an action of the same kind, such as
`⏵ reboot · 3 hosts: web1, web2, db1`, or the same warning, such as
`⚠ ntp · clock is off · 2 hosts: web1, db1`.

## Keep a run's output

`playbash` prints everything a run has to say on standard output, the summary included, so a file
holds the whole story:

```bash
playbash run web1 daily > daily.log
playbash exec all -- uname -a | less
```

- **In a file or a pipe, the output is plain text**: no colors, no other terminal escapes, and no
  live view. A progress bar leaves only its last state.
- **Standard error holds only what went wrong with `playbash` itself**, such as an inventory it
  can't read. With `--report`, standard output holds the report, and the summary moves to standard
  error.
- **A command's output is for reading, not an exact copy.** On a host, a command runs in a terminal,
  which joins its errors with its output. To copy a file, use `get`.
- **If the reader quits**, as `head` does, the run goes on, and its log has the rest of the output.
  To cancel the run, press Ctrl-C. A run on one host says so if standard error is a terminal.

To turn off colors on a terminal, set `NO_COLOR`, or `PLAYBASH_NO_COLOR` for `playbash` alone, to
any value.

## Interrupt a run with Ctrl-C

A single Ctrl-C interrupts the running section of the host on screen, and the run goes on. Use it
when one host shows something wrong while the others still work. A second Ctrl-C within 2 seconds
cancels the whole run.

- **The host on screen** is the one the status board showed a second before the press, since focus
  can move just before the press lands. The board keeps that host on screen for 3 seconds and names
  it. In a single-host run, it's that host.
- **A quiet host is marked.** When a host prints nothing for 30 seconds, the live view says how long
  it has been: `· quiet 95s`. It may be working, like a copy that prints nothing, or it may wait for
  a server that stalled. `playbash` never stops it for that by itself.
- **What stops** is the section that host runs. Its playbook goes on to the next section, the
  summary lists the section as `interrupted`, and the host ends with `exit 1`. With `exec`, the
  command stops.
- **Without a live view**, as under a scheduler, with the output in a file or a pipe, and during
  `put` and `get`, a single Ctrl-C cancels everything.

## Self detection

The runner compares each target's resolved IP address with this machine's network interfaces and
loopback addresses. A target that matches is this machine:

- A target that is this machine is dropped with a notice, unless the list names `@self`.
- A list of nothing but this machine is refused with the same hint.
- With `@self`, this machine runs locally with the same summary. Its address is `localhost`, so it
  runs locally even when DNS can't place the machine.

Two cases fool the check: a VPN interface's address counts as this machine, and an `~/.ssh/config`
alias that only SSH resolves isn't seen as this machine. `@self` runs this machine locally either
way.

## Per-run logs

Every run writes the host's full output, raw terminal escapes included, to
`~/.cache/playbash/runs/HOST/PLAYBOOK/TIMESTAMP.log`. **Don't print these files with `cat`**: an
escape sequence in the raw output can take over your terminal. `playbash log` removes the dangerous
escapes, and keeps colors on a terminal. When a run fails, its summary prints the command that opens
the log, then the path, which stays right after a rerun:

```bash
playbash log                  # the latest run on any host
playbash log db1              # the latest run on db1
playbash log db1 daily        # the latest daily run on db1
```

To count logs and prune old ones, use `--stats` and `--prune`:

```bash
playbash log --stats                  # by host
playbash log --stats --by-command     # by host and playbook
playbash log --prune 7d               # a dry run: what would be deleted
playbash log --prune 7d --apply       # delete for real
playbash log db1 --prune 3d --apply   # one host only
```

AGE takes `w` (weeks), `d` (days), `h` (hours), or `m` (minutes). Empty folders are removed after
pruning.

## Diagnostics

`playbash doctor` checks this machine's setup and every host's reach, with a hint under each
failure:

```bash
playbash doctor
```

On this machine, it checks:

- `~/.ssh/config` exists, with `ControlMaster`, `ControlPersist`, and `ControlPath` as `ssh -G`
  resolves them. SSH works without them, so each is a warning.
- `ssh-agent` holds at least one key, or a warning.
- The inventory is present and valid.
- Your playbooks in `~/.local/bin/playbash-*` are executable, and which bundled ones run.
- The package's helper files are in place.
- Your host-local additions parse.
- `python3` is on `PATH`.
- The run logs: their count and total size.

For each host the inventory lists, in parallel, it checks:

- Reach, over SSH with `BatchMode=yes` and a five-second limit to connect. A failure names its
  reason, such as `auth denied`, `timeout`, `refused`, `unknown host`, or `host key`, with a hint.
- `python3`, which every run needs. A host where it is missing or doesn't run fails the check.
- `zstd`, which compresses transfers. Without it, the host gets a warning.
- The host's local additions.

It ends with a count of the checks that passed, warned, and failed, and exits 1 if any failed.

## Scheduled runs

To run a playbook on a schedule, have each machine run its own copy on `@self` from cron, a systemd
timer, or launchd:

```bash
playbash run @self daily
```

The output is plain text, ready for a log; see [Keep a run's output](#keep-a-runs-output).

Nobody is there to press Ctrl-C when a command hangs. To stop a host that prints nothing for a given
number of seconds, set `PLAYBASH_STDIN_WATCH_TIMEOUT`. Choose more than your quietest step needs:

```bash
PLAYBASH_STDIN_WATCH_TIMEOUT=1800 playbash run @self daily
```

## Sudo support

By default, `playbash` recognizes a password prompt (`sudo`, `doas`, or `Password:`) and stops that
host with `needs sudo` in the summary. That suits targets with passwordless rules for the commands
their playbooks run; see [Passwordless sudo and doas](./Passwordless-sudo-and-doas). A stopped
host's whole process tree on the target ends too, so no `sudo` is left waiting there.

For targets that need a password, pass `--sudo`:

```bash
playbash exec db1 --sudo 'sudo apt update'
playbash run all daily --sudo
```

You type the password once, before the run, with echo off. The runner types it into each host's
prompt when the prompt appears, the same password for every host.

- **A wrong password** stops its host with `wrong password` within about 3 seconds.
- **Every `sudo` and `doas` prompt gets the password.** `sudo` remembers it for five minutes in the
  same session, so a long playbook can prompt more than once.
- **Another program's `Password:` prompt doesn't get it** and stops its host with `needs password`.
  `su` and `docker login` ask that way, for a password that isn't the one you typed. So does a
  `sudo` in a terminal of its own inside the playbook's, such as the one `ssh -t` opens.
- **The password** stays in the runner's memory and travels only through the encrypted SSH channel
  to the host. It is typed there only while `sudo` or `doas` waits for it with echo off, so it
  doesn't appear in the output. A Linux host that hides other users' processes (`hidepid`) hides
  `sudo` too, and stops with `needs password`.

### Run only what you trust

A playbook, a script, or a command runs with your rights on every target. Don't run one that you
don't trust, and don't let one call a utility that you don't trust. `--sudo` raises the stakes:

- **The rest of the playbook can become root.** After `sudo` accepts the password, it doesn't ask
  again for some minutes, whichever command in the playbook calls it.
- **A program can pose as `sudo`.** `playbash` knows `sudo` and `doas` by name, so another program
  of that name on the host gets the password.
- **Every host gets the same password.** A host that someone else controls learns the password of
  your other hosts.

### Sudo for put and get

`put` and `get` take `--sudo` too, for root-owned paths on the targets:

```bash
playbash put db1 --sudo ./nginx.conf /etc/nginx/nginx.conf
playbash get db1 --sudo /etc/shadow
```

A transfer wraps the host's command in `sudo -k -S sh -c '...'` and sends the password ahead of the
file content on standard input; `-k` makes `sudo` read the password even when it remembers one. A
wrong password is recognized from `sudo`'s message. `--sudo` doesn't cover root-owned files on this
machine: copy one somewhere readable with `sudo cp` first.

## Design notes

For why each part works as it does, see the
[design notes](https://github.com/uhop/playbash/blob/main/dev-docs/playbash-design.md).
