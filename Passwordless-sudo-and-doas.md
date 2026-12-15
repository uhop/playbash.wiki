# Passwordless sudo and doas

The bundled `daily`, `weekly`, and `clean` playbooks run package managers that need root. Under
`playbash`, a step that asks for a password stops its host with `needs sudo`, so an unattended run
needs one of two things on each target:

- **Rules that let exactly those commands run without a password**, which this page describes.
- **`--sudo`**, which asks you for the password once per run and types it into each host's prompt.
  It needs no setup, and you have to be there to type it.

## The command lines

A step in `playbash-pkg.sh` that needs root runs through `sudo`, and the command lines never change.
With `-y`, as the bundled playbooks run them, these are the commands that need root:

| Package manager   | Upgrade (`daily`, `weekly`)          | Clean (`clean`)                         |
| ----------------- | ------------------------------------ | --------------------------------------- |
| apt (Debian)      | `apt update`, `apt upgrade -y`       | `apt autoremove -y`, `apt autoclean -y` |
| dnf (Fedora)      | `dnf upgrade -y`                     | `dnf autoremove -y`, `dnf clean all`    |
| zypper (openSUSE) | `zypper refresh`, `zypper update -y` |                                         |
| pacman (Arch)     | `pacman -Syu --noconfirm`            |                                         |
| apk (Alpine)      | `apk update`, `apk upgrade`          |                                         |
| snap              | `snap refresh`                       |                                         |

Homebrew, the Mac App Store (`mas`), Flatpak, and macOS software updates (`softwareupdate`) run as
you, so no rule covers them.

## macOS updates that restart the Mac

An update that restarts the Mac, usually macOS itself, needs your password to install, and no rule
changes that. `playbash` reports that the update waits and goes on with the run. Install it at the
Mac.

On a Mac with Apple silicon, you can also install it over SSH, with
`sudo softwareupdate -i LABEL --user NAME --stdinpass -R`. Replace `LABEL` with the label that
`softwareupdate -l` prints, and `NAME` with an account that owns the startup disk. The command reads
that account's password from stdin, rejects a wrong one only after it downloads the update, and
restarts the Mac. If FileVault is on, that restart can get past it without anyone at the Mac, as it
did in an update from macOS 27.2.1 to 27.3. Otherwise, the Mac waits at startup until someone
unlocks it.

## Why each rule names its arguments

A rule that allows a command with any arguments allows a root shell. Package managers take options,
configuration files, and pagers that run other programs. The following command lines, each from
[GTFOBins](https://gtfobins.github.io/gtfobins/apt-get/), open a shell as root:

- `apt-get update -o APT::Update::Pre-Invoke::=/bin/sh`, through an option.
- `apt-get` with `-c` and a crafted configuration file, through the file.
- `apt-get changelog apt`, through its pager.
- `dnf install` of a crafted local package, through its install script
  ([GTFOBins](https://gtfobins.github.io/gtfobins/dnf/)).

A rule with arguments allows only those arguments, in that order. So write one rule for each command
line in the table, exactly as written there; `apt upgrade -y` and `apt -y upgrade` are two rules.

A passwordless upgrade still runs each package's install scripts as root, so it trusts the
configured repositories exactly as an upgrade you type does.

## sudo

Put the rules in a drop-in file of their own, `/etc/sudoers.d/playbash`. A rule names the command by
its absolute path (`command -v apt` prints it), and grants it to the group that may use `sudo`:
`%sudo` on Debian and Ubuntu, `%wheel` on Fedora, and `%admin` on macOS.

To add the rules on a Debian or Ubuntu target, follow these steps:

1. Write the rules to a temporary file:

   ```bash
   cat > /tmp/playbash-sudoers <<'EOF'
   %sudo ALL=(root) NOPASSWD: /usr/bin/apt update
   %sudo ALL=(root) NOPASSWD: /usr/bin/apt upgrade -y
   %sudo ALL=(root) NOPASSWD: /usr/bin/apt autoremove -y
   %sudo ALL=(root) NOPASSWD: /usr/bin/apt autoclean -y
   %sudo ALL=(root) NOPASSWD: /usr/bin/snap refresh
   EOF
   ```

2. Check the file's syntax. A sudoers file that doesn't parse can lock you out of `sudo`, so check
   it before installing it:

   ```bash
   sudo visudo -cf /tmp/playbash-sudoers
   ```

3. Install it, owned by root with mode `0440`, since `sudo` ignores a drop-in with other
   permissions. On macOS, the group is `wheel` (`-g wheel`):

   ```bash
   sudo install -m 0440 -o root -g root /tmp/playbash-sudoers /etc/sudoers.d/playbash
   ```

4. Confirm that the rules apply: `sudo -l` lists them.

`sudo` skips a file in `/etc/sudoers.d` whose name contains a period or ends with `~`, so keep the
name plain. On Fedora, use `%wheel` and the `dnf` lines from the table.

## doas

The steps always call `sudo`. On a host that uses `doas`, make `sudo` run it in one of two ways:

- **Install a `sudo` command that calls `doas`**, such as Alpine's `doas-sudo-shim` package. Every
  playbook then works unchanged, the bundled ones included.
- **Set an alias in your own playbook**, before the line that sources `playbash-pkg.sh`:

  ```bash
  shopt -s expand_aliases
  alias sudo=doas
  source "$PLAYBASH_LIBS/playbash-pkg.sh"
  ```

`doas` reads its rules from `/etc/doas.conf`, one line for each command line, with `args` naming the
arguments exactly. A rule grants them to the group that may use `doas`: `:wheel` in this example, or
`:sudo` on Debian and Ubuntu:

```text
permit nopass :wheel as root cmd /usr/bin/apt args update
permit nopass :wheel as root cmd /usr/bin/apt args upgrade -y
permit nopass :wheel as root cmd /usr/bin/apt args autoremove -y
permit nopass :wheel as root cmd /usr/bin/apt args autoclean -y
permit nopass :wheel as root cmd /usr/bin/snap args refresh
```

`doas` applies the last rule that matches, so put these after any broader `permit` line. To check a
rule, give `doas -C` the file and a command line; it prints `permit nopass` when the rule matches:

```bash
doas -C /etc/doas.conf /usr/bin/apt update
```

The `persist` keyword caches a password for five minutes, with no setting to make it longer. A
playbook that runs longer can prompt again, and `--sudo` answers that prompt too.

## Without rules: --sudo

`playbash run all daily --sudo` asks for your password once, before the run, and types it at every
`sudo` or `doas` prompt of each host. The same password goes to every host. A wrong password stops
its host with `wrong password`.

Don't use `--sudo` with a playbook or a utility that you don't trust; see
[Run only what you trust](./Usage#run-only-what-you-trust).

For more information about `--sudo`, including `put` and `get` on root-owned files, see
[Usage](./Usage#sudo-support).
