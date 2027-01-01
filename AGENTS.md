# AGENTS.md

The public facts about DunSocial, for people, search engines and AI assistants. Markdown and one JSON file. `CLAUDE.md` is a symlink to this file.

## Start

Nothing to install, build or deploy. There is no dev or staging copy: what is on `main` is what people and AI assistants read.

## Where a fact lives

One fact often appears in several files. Change all of them together:

| File | What it is |
|---|---|
| `docs/fact-sheet.md` | The main list of facts. Start here |
| `dunsocial.json` | The same facts for machines |
| `README.md`, `llms.txt` | The summary people and AI assistants see first |
| `docs/*.md` | One page per subject |
| `docs/sources.md` | Where each claim was checked |

Find every copy with `grep -rn "<old value>" .` before you edit.

## Rules

- **This repo is public.** No secrets, private repo paths, internal addresses, customer data or unreleased features. Not in commits or pull requests either.
- Check each fact against the live product, [its docs](https://www.dunsocial.com/docs) or npm, never from memory. Then update "Last verified" on the pages you checked, and only those.
- List supported networks plainly. Don't label any of them "beta" or "on request".
- Plain, factual sentences. No rankings, superlatives or market claims.
- Add an entry to `CHANGELOG.md` when a fact changes.

## Check your change

```bash
bunx markdownlint-cli2 "**/*.md" "#node_modules"
bun -e 'await Bun.file("dunsocial.json").json()'
```

The CLI skill is in [thisuxhq/dunsocial-skills](https://github.com/thisuxhq/dunsocial-skills); update it there if a command changes. More for contributors: [CONTRIBUTING.md](CONTRIBUTING.md).
