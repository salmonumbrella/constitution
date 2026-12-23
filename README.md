<h1 align="center">Clanker Constitution</h1>

<p align="center">
  <a href="https://github.com/kenn-io/constitution/releases/latest"><img src="https://img.shields.io/github/v/release/kenn-io/constitution?label=Release" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg" alt="License: CC BY 4.0"></a>
  <a href="CONSTITUTION.md"><img src="https://img.shields.io/badge/Docs-CONSTITUTION.md-blue" alt="Docs"></a>
  <a href="https://discord.gg/fDnmxB8Wkq"><img src="https://img.shields.io/badge/Discord-Join-5865F2?logo=discord&amp;logoColor=white" alt="Discord"></a>
</p>

<p align="center">
  <a href="CONSTITUTION.md">Read the Constitution</a> ·
  <a href="#use-it-globally">Setup Guide</a> ·
  <a href="https://github.com/kenn-io/constitution/releases">Releases</a>
</p>

**Concise default operating principles for coding agents.**

The Clanker Constitution is one Markdown file,
[`CONSTITUTION.md`](CONSTITUTION.md), that tells coding agents how to work: what
they may do without asking, when to stop, and how to check and report their
work. Direct user instructions and more specific repository instructions
override it. The current release is
[`v2026.11.30`](https://github.com/kenn-io/constitution/releases/tag/v2026.11.30).

## What you can do

- **Set defaults for every project.** Link one checkout into your global Codex
  and Claude Code instructions. See [Use it globally](#use-it-globally).
- **Pin a version in a repository.** Commit a copy from a release tag and update
  it through pull requests. See
  [Use it in a repository](#use-it-in-a-repository).
- **Override it where you need to.** Your own instructions and a repository's
  more specific ones take precedence.
- **Adapt it.** Share or modify it under CC BY 4.0, keeping the attribution and
  identifying your changes.

## Use it globally

Keep a persistent checkout of this repository on trusted `main`. Link
`CONSTITUTION.md` to `~/.codex/AGENTS.md` and to
`~/.claude/rules/clanker-constitution.md`. Preserve existing destinations; merge
the principles manually if either destination already exists.

## Use it in a repository

Copy `CONSTITUTION.md` from a reviewed release tag to the repository root. Have
the root `AGENTS.md` tell agents to read and follow it, and have the root
`CLAUDE.md` import it with `@CONSTITUTION.md`. Keep downstream copies pinned;
update them through normal pull-request review instead of fetching at agent
startup.

An unchanged mirror must retain the provenance and attribution notices. A
modified copy must retain attribution, identify its changes, and must not
present itself as an exact canonical version.

## Versioning

Releases use calendar tags such as `v2026.08.10`. A second release on the same
date appends a numeric component, such as `v2026.08.10.1`. Tags are immutable.

## License

Clanker Constitution © 2026 Kenn Software LLC. Licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
