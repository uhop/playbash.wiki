# Release notes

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
