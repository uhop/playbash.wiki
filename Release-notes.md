# Release notes

## 4.3.0 (2026-12-20)

- **Breaking: one Ctrl-C ends a playbook that you run by hand**, as it ends any script. Through
  4.2.0, it ended the running section, and a second one within 2 seconds ended the playbook. In a
  `playbash` run, one Ctrl-C still ends only the running section of the host on screen. For more
  information, see [Interrupt a run with Ctrl-C](./Usage#interrupt-a-run-with-ctrl-c).
- **A broken terminal is put right.** A command can leave the terminal in raw mode, where Ctrl-C has
  no effect and each line starts where the last one ended. chezmoi 2.75.0 can do that
  ([chezmoi issue 5338](https://github.com/twpayne/chezmoi/issues/5338)). `playbash_section` puts
  the terminal's settings back after its command, and a playbook that starts in such a terminal
  corrects it first.
- **Live views that fit the terminal.** On a short terminal, the status board shows fewer live
  lines, then fewer hosts, and counts the rest. 4.2.0 left a copy of the board on the screen at each
  update. Tabs, emoji, and East Asian characters keep the rows in line, and blank lines in a row
  show as one. For more information, see [One host or many](./Usage#one-host-or-many).
- **Hosts in the order that you type them.** The board lists them so, with the finished ones first;
  4.2.0 listed them from Z to A. `--asc` and `--desc` sort the hosts by name in the board, the
  summary, and the report, and set the order that they start in with `-p`.
- **Warnings you can read on a white background.** A playbook run by hand prints its warnings in
  orange, the color that the summary uses. 4.2.0 printed them in yellow.

Fixed:

- A Ctrl-C typed as soon as the `--sudo` password prompt showed could be lost, and the prompt
  stayed.

Internal: both live views draw through one class.

## 4.2.0 (2026-12-15)

**Upgrade if you use `--sudo`.** Through 4.1.0, a line of a host's output that only looked like a
password prompt got the password typed, and the password could show on your screen and in the run's
log. Another program that asked for a password, such as `docker login`, got it too. The password now
goes only to `sudo` and `doas` while they wait for it, and another program's password prompt stops
the host with `needs password`. For more information, see [Sudo support](./Usage#sudo-support).

To list the logs that hold the password, run the following command, type the password, and press
Enter:

```bash
IFS= read -rs p && printf '%s\n' "$p" | grep -rlFf - ~/.cache/playbash/runs
```

If it lists any, delete those logs and change the password.

- **A Mac goes on past a macOS update.** The `softwareupdate` step, which `daily` and `weekly` run,
  installs the updates that need no restart. An update that restarts the Mac needs your password, so
  the step asks macOS to download it in the background, and the summary says whether the download
  started and that the update waits. 4.1.0 stopped the Mac with `needs sudo`, and its other package
  managers waited too. For more information, see
  [macOS updates that restart the Mac](./Passwordless-sudo-and-doas#macos-updates-that-restart-the-mac).
- **`--sudo` answers every `sudo` and `doas` prompt.** 4.1.0 answered the first one and took the
  second for a wrong password. A password with letters outside ASCII works, and Ctrl-C at the prompt
  ends `playbash`.
- **Failures that say why.** A failed section shows the last two lines that it printed. A section
  inside another goes by its full name, such as `docker/media`, and the outer one is left out. A
  failed host prints the command that opens its log. For more information, see
  [The helper](./Playbooks#the-helper).
- **`@self` works like any other host.** Its playbook gets a terminal, so colors, `--sudo`, and a
  Ctrl-C for one section work. It now needs `python3` on this machine, and a command that reads
  standard input waits for it, where 4.1.0 gave it none.
- **A reader that quits doesn't stop a run.** With `| head`, 4.1.0 cancelled a run on one host. The
  run now goes on, its log has the rest of the output, and Ctrl-C cancels it.
- **`playbash doctor` checks `python3`** on every host, since every run needs it. It no longer fails
  when your SSH key has a name of its own or `~/.ssh/config` is missing, and no longer asks for a
  `Host` entry for each host.
- **A terminal of your size, in UTF-8.** A playbook's terminal is as large as yours, and `ls` prints
  a name such as `résumé.txt` whole.
- **Breaking: events have no `ts` field**, and the helpers ignore a `--data` option. `playbash`
  itself read neither. A tool of yours that reads `$PLAYBASH_REPORT` must do without them.

Fixed:

- On a Linux host, a playbook that printed nothing ran on after its SSH connection dropped.
- A cancelled `@self` run left a playbook that ignored `SIGTERM` running.
- With `--sudo`, a playbook that ended as it got the password could end the run for every host.
- `playbash doctor` printed an SSH error that it didn't know with its terminal escapes.

Internal: one path runs a playbook on one host, on several, and on `@self`; support for a wrapper
older than the runner is gone; and `playbash log --stats` and `--prune` no longer count logs from
before the package, which lie directly in `~/.cache/playbash/runs`.

## 4.1.0 (2026-12-13)

**Upgrade if you use `get`.** In 4.0.0, `playbash get` of a file that the host didn't have emptied
the local file of that name and reported success. It happened on hosts with zstd.

- **Breaking: the summary goes to standard output**, with the rest of the run. Standard error holds
  only the errors of `playbash` itself. A script that read the summary from standard error must read
  standard output. With `--report`, standard output holds the report, and the summary stays on
  standard error.
- **Breaking: the package-manager steps always call `sudo`.** 4.0.0 called `doas` where it found
  `/etc/doas.conf`. A host that has `doas` without `sudo` needs a `sudo` command that runs `doas`,
  or an alias; see the [sudo and doas guide](./Passwordless-sudo-and-doas#doas).
- **Silence doesn't stop a playbook.** 4.0.0 stopped a host that printed nothing for 90 seconds,
  which ended quiet commands such as a long `rsync`. The live view marks a quiet host instead
  (`· quiet 95s`), and `PLAYBASH_STDIN_WATCH_TIMEOUT` sets a limit for
  [unattended runs](./Usage#scheduled-runs).
- **Section headings.** `playbash_section` prints its name before the command runs, and the package
  steps print their command lines in the same color.
- **Output you can keep.** In a file or a pipe, a run prints plain text, whole, however slow the
  reader is. 4.0.0 left color codes in it and dropped what a slow reader hadn't taken. On one host,
  a reader that quits, as `head` does, cancels the run. For more information, see
  [Keep a run's output](./Usage#keep-a-runs-output).
- **Safer copies.** A file replaces the old one only once it has arrived whole, `get` keeps its
  permissions as `put` does, and files of 2 GiB and larger work. `put` refuses to replace a folder
  with a file; 4.0.0 saved the file in the folder under a hidden temporary name. For more
  information, see [What a copy keeps and replaces](./Usage#what-a-copy-keeps-and-replaces).
- **Clearer summaries.** A warning that several hosts share shows its text, different warnings stay
  apart, and an error names its target.

Fixed:

- A warning or an error with a color code in its text was lost.
- `put` of a folder stopped responding when `tar` reported many errors.
- A host that refused a large `put` ended the run for every host.
- A run that failed could exit with status 0.
- One failed connection turned off compression for that host until the next `playbash doctor`.

## 4.0.0 (2026-12-10)

**The first release as a package of its own.** `playbash` moved out of the dotfiles into its own
repository, with its history, and installs from npm (`npm install -g playbash`). The installed
package finds its remote side beside itself.

- **No installs on targets.** Every run stages the PTY wrapper, the helper, and the package-manager
  steps in `~/.cache/playbash-staging` on its host, after one SHA-256 check (0.32 to 0.40 s a host
  on the maintainer's machines), so a target needs only SSH, bash, and Python 3, and runs the
  wrapper that matches the runner. Staged files are written through a temporary file and a rename.
  An `@self` run stages the same files on this machine.
- **Bundled playbooks.** `daily`, `weekly`, and `clean` upgrade and clean with every package manager
  a host has: apt, dnf, zypper, pacman, apk, Homebrew, the Mac App Store, Flatpak, Snap, and macOS
  software updates. `weekly` also reports firmware updates. They are built on the new
  **package-manager steps** (`playbash-pkg.sh`: `playbash_pkg_managers`, `playbash_pkg_upgrade`,
  `playbash_pkg_clean`, `playbash_pkg_reboot_check`), whose root command lines are fixed, so
  passwordless rules can name them; the [sudo and doas guide](./Passwordless-sudo-and-doas) lists
  them.
- **A name finds a playbook in three places**: the target's own `~/.local/bin/playbash-NAME`, then
  yours, then the bundled example. `playbash list`, tab completion, and `playbash doctor` show the
  bundled ones.
- **`playbash --libs`** prints the installed package's folder of `playbash.sh` and
  `playbash-pkg.sh`, for a script that `playbash` doesn't run.
- **The helper runs under bash 3.2**, the bash a Mac ships as `/bin/bash`. Until this release, a
  `declare -g` stopped every playbook with sections there.
- **Breaking: inventory names** hold only letters, digits, `.`, `_`, and `-`, and start with a
  letter, a digit, or `_`. An inventory with another name fails to load and names the entry.
- **Breaking: the helper's default path** is `~/.cache/playbash-staging`, where `~/.local/libs` was.
  The runner sets `PLAYBASH_LIBS` on every run, so a playbook that sources
  `${PLAYBASH_LIBS:-…}/playbash.sh` keeps working under `playbash`.
- **Documentation**: this wiki, with [Usage](./Usage), [Playbooks](./Playbooks), and the
  [sudo and doas guide](./Passwordless-sudo-and-doas); a security policy and contribution guide in
  the repository.

Internal: Node.js 22.15 or later, the version whose built-in zstd the transfers use, with the
fallback for older versions removed; the test suite runs on Linux and macOS, under Apple's bash 3.2,
and against a host whose login shell is zsh.

## Earlier releases

Versions 1.0.0 through 3.9.2 shipped inside the maintainer's dotfiles, without release notes of
their own. Their history is this repository's git log, which came over with the code, and the
version list in the
[design notes](https://github.com/uhop/playbash/blob/main/dev-docs/playbash-design.md#versioning).
