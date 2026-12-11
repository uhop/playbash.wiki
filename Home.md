# playbash

[![Node.js CI][node-ci-img]][node-ci-url] [![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/playbash.svg
[npm-url]: https://npmjs.org/package/playbash
[node-ci-img]: https://github.com/uhop/playbash/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/playbash/actions/workflows/tests.yml

`playbash` runs bash playbooks on many hosts over SSH, shows each host's output live, keeps a log
for each host, and ends with one summary of what needs your attention. This page routes you to the
right page; for the short pitch and the install, see the
[README](https://github.com/uhop/playbash#readme).

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/playbash)** &mdash;
ranked, deep-linked search through [wiki-search](https://github.com/uhop/wiki-search);
[install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback:
[GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fplaybash&type=wikis).

# Documentation

- [Usage](./Usage) &mdash; every command and option, the inventory, `@self`, logs, `doctor`, and
  `--sudo`.
- [Playbooks](./Playbooks) &mdash; writing a playbook: the helper, sections, events, host-local
  additions, the package-manager steps, and the bundled examples.
- [Passwordless sudo and doas](./Passwordless-sudo-and-doas) &mdash; the rules that let package
  updates run unattended, and what they cost.
- [Release notes](./Release-notes) &mdash; what changed in each version.
- [Design notes](https://github.com/uhop/playbash/blob/main/dev-docs/playbash-design.md) &mdash; why
  each part works as it does.
