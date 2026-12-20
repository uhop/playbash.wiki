# Playbooks

A playbook is a bash script. `playbash run TARGETS NAME` runs the playbook named NAME on each
target, and a run's sections and events become the summary at the end.

## Where a name finds its playbook

For `playbash run all daily`, each target looks for its own `~/.local/bin/playbash-daily` first. A
target without one gets this machine's copy pushed, from the first of these places that has it:

1. Your `~/.local/bin/playbash-daily`.
2. The bundled `examples/daily` the package ships.

`playbash list` prints every name this machine can push and marks a bundled one `(bundled)`. A run
on `@self` takes the same order on this machine.

A playbook argument that contains `/` is a path instead: a script, or a folder whose executable
`main.sh` is the entry point. A path is always pushed. For more information, see
[Usage](./Usage#custom-playbook-paths).

## Write one

This playbook backs up a folder, prunes old logs, and reports a reboot when the kernel changed:

```bash
#!/usr/bin/env bash
set -euCo pipefail
source "${PLAYBASH_LIBS:-$HOME/.cache/playbash-staging}/playbash.sh"

playbash_section backup  rsync -a /srv/data/ /backup/data/
playbash_section prune   find /backup/logs -mtime +30 -delete

if [ -e /var/run/reboot-required ]; then
  playbash_reboot "kernel updated"
fi

playbash_section_report
```

Save it as `~/.local/bin/playbash-backup`, make it executable, and run it:

```bash
chmod +x ~/.local/bin/playbash-backup
playbash run all backup
```

## What a playbook gets

Under `playbash`, a playbook runs in a terminal of the same size as yours, or 80 columns by 24 rows
when your output goes to a file or a pipe. Its messages are in English, and dates, numbers, and sort
order follow the `C` locale on every host, in UTF-8. Run by hand, it uses your own settings.

## The helper

Every run stages the helper, `playbash.sh`, in `~/.cache/playbash-staging` on its host, and sets
`PLAYBASH_LIBS` to that folder. A playbook sources it from there, with the same folder as the
default, so the script also runs by hand on any host that `playbash` has reached once. Run by hand,
with no `PLAYBASH_REPORT` set, the helper prints its events to stderr.

A script that `playbash` doesn't run, such as a cron job or a maintenance command, sources the
helper from the installed package, whose folder `playbash --libs` prints:

```bash
source "$(playbash --libs)/playbash.sh"
source "$(playbash --libs)/playbash-pkg.sh"
```

The helper runs under bash 3.2, so a playbook that uses only it runs on a Mac's `/bin/bash`.

### Sections

- `playbash_section NAME COMMAND [ARGS...]` prints NAME as a heading, then runs COMMAND, a function
  or a program, in a subshell with `set -e` on. A failure is recorded under NAME, and the playbook
  goes on to the next line. When COMMAND leaves the terminal changed, such as in raw mode, where
  Ctrl-C does nothing, the section puts the settings back.
- `playbash_section_report` returns 1 when any section failed. Make it the playbook's last command,
  so the run's status says whether every section passed. Run by hand, it also lists the failed ones.
- `playbash_section_reset` forgets the failures recorded so far.

The heading follows a blank line. It is bold cyan when the playbook's output is a terminal, as on
every host and in a run by hand, and plain in a pipe. To turn the color off in a run by hand, set
`NO_COLOR` or `PLAYBASH_NO_COLOR` to any value.

A section can run a script that has sections of its own. Each inner section goes by its full name,
`OUTER/NAME`, in its heading and in the summary. This playbook runs two scripts:

```bash
playbash_section docker   update-stacks
playbash_section updates  update-packages
playbash_section_report
```

When `update-stacks` runs a section for each Docker stack, and `update-packages` one for each
package manager, the summary of a run where three of them failed says which and of what kind:

```
✗ web1 daily exit 1 in 74.8s
  ⚠ docker/media · failed (exit 1)
    … toomanyrequests: retry-after: 12.338µs, allowed: 44000/minute
  ⚠ docker/monitor · failed (exit 1)
    … Error response from daemon: Get "https://lscr.io/v2/": net/http: TLS handshake timeout
  ⚠ updates/apt · failed (exit 100)
    … Error: Failed to fetch http://archive.ubuntu.com/ubuntu/dists/resolute/InRelease
    … Error: Some index files failed to download.
  ↳ playbash log web1 daily
    /home/me/.cache/playbash/runs/web1/daily/2026-12-14T17-00-27-281Z.log
```

The `…` lines are the last two that the section printed, which usually say why it failed.

End `update-stacks` and `update-packages` with `playbash_section_report` too. The summary then
leaves out `docker` and `updates`, which failed only because a section inside them did.

A single Ctrl-C at the runner interrupts the section running on the host on screen, and the playbook
goes on. Run by hand, a playbook is a script like any other: one Ctrl-C ends it, also in a terminal
that an earlier command left in raw mode.

### Events

Events reach the summary at the end of the run:

- `playbash_info MESSAGE [--target WHAT]` is a progress note that `playbash debug` shows.
- `playbash_warn MESSAGE [--target WHAT]` is something to know.
- `playbash_error MESSAGE [--target WHAT]` is an error the playbook recorded and went past.
- `playbash_action KIND MESSAGE [--target WHAT]` is something to do after the run, such as
  restarting a service.
- `playbash_reboot MESSAGE` is the action `reboot`.
- `playbash_step NAME` labels the events that follow; `playbash_section` sets it.

What several hosts share appears in the summary as one line: an action of the same kind, such as
`⏵ reboot · 3 hosts`, or the same warning.

## Host-local additions

One host can add steps to a playbook that every host shares. When a playbook calls `playbash_local`,
it sources `~/.config/playbash/local/NAME.sh` if this host has one, where NAME is the playbook's
name: `daily.sh` for `playbash-daily`.

```bash
# on web1 only: ~/.config/playbash/local/daily.sh
playbash_section reports  make-reports --daily
```

To copy it there, use `put`:

```bash
playbash put web1 ./daily.sh ~/.config/playbash/local/daily.sh
```

- The file is a fragment that the playbook sources. It isn't executable and isn't on `PATH`.
- Its sections appear in the summary like any other. A file that doesn't parse is skipped with an
  error, and a failure inside it fails the run; neither stops the rest of the playbook.
- A folder playbook (`main.sh`) passes its name: `playbash_local weekly`.
- `playbash doctor` lists each host's additions and flags one that doesn't parse.

## Package-manager steps

`playbash-pkg.sh`, staged beside the helper, holds the steps the bundled playbooks are built from.
Source it after the helper:

```bash
source "$PLAYBASH_LIBS/playbash-pkg.sh"

for manager in $(playbash_pkg_managers upgrade); do
  playbash_section "$manager" playbash_pkg_upgrade "$manager" -y
done
playbash_pkg_reboot_check
```

- `playbash_pkg_managers upgrade` prints the package managers installed here, in the order a run
  takes them: apt, dnf, zypper, pacman, apk, `softwareupdate` (macOS), Homebrew, `mas`, Flatpak, and
  Snap. `playbash_pkg_managers clean` prints the ones with a clean step: apt, dnf, Homebrew, and
  Flatpak.
- `playbash_pkg_upgrade MANAGER [-y]` refreshes the manager's metadata and upgrades what it
  installed.
- `playbash_pkg_clean MANAGER [-y]` removes unused dependencies and cached downloads.
- `playbash_pkg_reboot_check` reports a reboot that installed updates wait for:
  `/var/run/reboot-required` on Debian, or `needs-restarting -r` on Fedora.

`-y` answers the manager's prompts. Each step prints its command line in the heading's color, then
runs it, through `sudo` where it needs root. Those command lines never change, so a passwordless
rule can name each one; for the list, the rules, and hosts that use `doas`, see
[Passwordless sudo and doas](./Passwordless-sudo-and-doas).

On a Mac, `softwareupdate` runs as you and installs the updates that need no restart. An update that
restarts the Mac, usually macOS itself, needs your password, so the step only prepares the way:

- The first run that finds the update starts its download in the background and reports it, as in
  `macOS 27.4 started downloading in the background`. The run goes on to the next package manager.
- Later runs report `macOS 27.4 is still downloading` or `macOS 27.4 waits to be installed`.
- If macOS refuses the download, or the download stops, the summary shows a warning with the reason.

When several such updates wait, the step reports each one and downloads none. To install one, see
[macOS updates that restart the Mac](./Passwordless-sudo-and-doas#macos-updates-that-restart-the-mac).

## Bundled examples

| Playbook | What it does                                                                         |
| -------- | ------------------------------------------------------------------------------------ |
| `daily`  | Upgrades with every package manager installed, then reports a pending reboot         |
| `weekly` | Runs `daily`'s upgrades, then reports firmware updates where `fwupdmgr` is installed |
| `clean`  | Removes unused dependencies and cached downloads with every package manager          |
| `hello`  | Prints one line and a few sample events                                              |
| `sample` | Shows the live view with a progress bar and a few events                             |

Each manager runs in a section of its own, so one that fails leaves the others running, and each of
`daily`, `weekly`, and `clean` calls `playbash_local`. `weekly` reports firmware updates and applies
none, since a firmware update can ask to restart the machine.

To change one, copy it to `~/.local/bin` under its playbook name and edit the copy; it wins over the
bundled one:

```bash
cp "$(playbash --libs)/../examples/weekly" ~/.local/bin/playbash-weekly
```
