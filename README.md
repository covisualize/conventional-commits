# conventional-commits

A [Grok Build](https://github.com/xai-org/grok-build) / Claude Code plugin that helps the
agent write commit messages following the [Conventional Commits 1.0.0](https://www.conventionalcommits.org)
spec and derive changelogs from history — correct `type`, `scope`, imperative subject,
and breaking-change footers, straight from your staged diff.

## What it does

- Turns a staged diff into a well-formed Conventional Commit (subject, body, footers).
- Picks the right `type`/`scope` by intent and flags breaking changes (`!` / `BREAKING CHANGE:`).
- Groups commits into a SemVer-aware changelog (Features / Bug Fixes / Performance / Breaking).

## Install

Add it from the xAI plugin marketplace:

```
grok plugin marketplace add xai-org/plugin-marketplace
grok plugin install conventional-commits
```

## How it works

The plugin ships a single skill (`skills/conventional-commits/SKILL.md`). It contains no
executable code, network calls, or hooks — it only guides the agent's commit-writing. Zero
runtime permissions required.

## License

MIT © Charles Obah
