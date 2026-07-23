---
name: conventional-commits
description: >-
  Write commit messages that follow the Conventional Commits 1.0.0 spec and
  derive changelog entries from history. Use whenever the user asks to "write a
  commit message", "commit this", "conventional commit", "what type is this
  commit", "generate a changelog", or "release notes from commits", or when a
  staged diff needs a well-formed commit subject, body, and footers.
---

# Conventional Commits

Produce commit messages that follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org).
A well-formed message makes history readable and lets tools derive SemVer bumps
and changelogs automatically.

## Format

```
<type>[optional scope][!]: <description>

[optional body]

[optional footer(s)]
```

- **type** — one of the allowed types below.
- **scope** — optional noun in parentheses naming the affected area, e.g. `feat(parser):`.
- **!** — append before the colon to flag a breaking change, e.g. `feat(api)!:`.
- **description** — imperative, lower-case, no trailing period, ≤ ~72 chars.

## Allowed types

| type | use for | SemVer |
|------|---------|--------|
| `feat` | a new feature | MINOR |
| `fix` | a bug fix | PATCH |
| `docs` | documentation only | — |
| `style` | formatting, whitespace, no code-meaning change | — |
| `refactor` | code change that neither fixes a bug nor adds a feature | — |
| `perf` | performance improvement | PATCH |
| `test` | adding or correcting tests | — |
| `build` | build system or dependencies | — |
| `ci` | CI configuration and scripts | — |
| `chore` | routine maintenance, no src/test change | — |
| `revert` | reverts a previous commit | — |

## How to write one from a diff

1. **Read the staged diff** (`git diff --cached`). If nothing is staged, read `git diff`.
2. **Pick the single most important change** — one commit expresses one logical change.
   If the diff mixes unrelated changes, suggest splitting into multiple commits.
3. **Choose the type** from the table by the change's *intent*, not the file type
   (editing a `.md` inside a feature is still `feat` if it ships behaviour).
4. **Add a scope** only if it clarifies — a module, package, or surface name.
5. **Write the description** in the imperative mood: "add", not "added"/"adds".
6. **Body (optional):** explain *what* and *why*, not *how*. Wrap at ~72 cols.
7. **Footers:**
   - Breaking change: `BREAKING CHANGE: <what broke and the migration>` (or `!` in the header).
   - Issue links: `Refs: #123`, `Closes: #123`.

## Breaking changes

Signal with **either** `!` after the type/scope **or** a `BREAKING CHANGE:` footer
(both is fine and clearest). A breaking change is a MAJOR SemVer bump regardless of type.

```
feat(auth)!: require signed tokens on all endpoints

BREAKING CHANGE: unsigned tokens are rejected. Re-issue tokens via `auth mint`.
```

## Generating a changelog

Group commits since the last tag by type into sections:

- `feat` → **Features**
- `fix` → **Bug Fixes**
- `perf` → **Performance**
- any commit with a breaking change → **⚠ BREAKING CHANGES** (list first)

For each entry use the description, add the scope as a prefix when present, and
link the commit/PR. Omit `chore`, `style`, `ci`, and `test` from user-facing notes
unless the user asks for the full log.

## Common mistakes to avoid

- Past-tense or capitalised descriptions ("Added feature.") — use "add feature".
- Vague subjects ("fix stuff", "update code") — name the actual change.
- Bundling unrelated changes into one commit.
- Using `feat`/`fix` for pure refactors or formatting.
- Forgetting the breaking-change marker when public behaviour changes.
