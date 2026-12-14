# Release notes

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
