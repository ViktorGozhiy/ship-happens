![The maritime signal flags S, H, I and P above the name ship-happens](docs/images/social-preview.png)

# ship-happens

[![Release](https://img.shields.io/github/v/release/ViktorGozhiy/ship-happens)](https://github.com/ViktorGozhiy/ship-happens/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**You approve the spec. Claude Code plans the work, writes the tests and the code, has the branch reviewed by agents that did not write it, and comes back with a report.**

`ship-happens` is a Claude Code plugin with eight skills and six agents. You make the decisions at the start and at the end. In between, it stops only when it needs an answer from you.

## Install

In Claude Code:

```
/plugin marketplace add ViktorGozhiy/ship-happens
/plugin install sh@ship-happens
```

Restart Claude Code, open a git repository and describe what you want:

```
/sh:design add rate limiting to the public API
```

Restart Claude Code after each update of the plugin too. It loads agents only at start, and without them the skills do not work.

### Or let your agent install it

Paste this into Claude Code:

```
Install this plugin for me: https://github.com/ViktorGozhiy/ship-happens
```

<details>
<summary>Instructions for the agent</summary>

Follow these steps when your user has asked you to install this plugin.

1. Run in a shell:

   ```
   claude plugin marketplace add ViktorGozhiy/ship-happens
   claude plugin install sh@ship-happens
   ```

2. Run `claude plugin list` and check that `sh@ship-happens` is enabled.
3. Leave the option `codex_review` unset, and tell the user that it exists. It sends specs and code to Codex, so turning it on is the user's decision.
4. Tell the user to restart Claude Code. The agents of the plugin load only at start.
5. Offer to add this line to the user's global `~/.claude/CLAUDE.md`, or to the `CLAUDE.md` of the current project if they prefer that. Add it only after a yes:

   ```
   A new feature starts with sh:design, a small change with sh:quick-fix, a bug with sh:debugging.
   ```

</details>

## How it works

```mermaid
flowchart LR
    idea([Your idea]) --> design["<b>sh:design</b><br/>questions, approaches,<br/>reviewed spec"]
    design --> approve{{"You approve<br/>the spec"}}
    approve --> plan["<b>sh:plan</b><br/>short plan"]
    plan --> implement["<b>sh:implement</b><br/>tests and code"]
    implement --> review["<b>sh:review</b><br/>independent review<br/>and fixes"]
    review --> report{{"You choose: merge, PR<br/>or leave the branch"}}
```

- **Decisions come first.** `sh:design` reads your code, asks its questions and shows you two or three approaches before anything is written.
- **The author never reviews its own work.** Reviewers start with a clean context, and a fresh one reads the result after the fixes.
- **Reviews end.** Each review stops at a clean read or at a fixed number of rounds, and you see what is still open.
- **Long work stays focused.** A fresh agent takes each group of four tasks and gets notes from the one before it.
- **Nothing is pushed behind your back.** The skills push or post to GitHub only after you say so.

## Skills

| Skill | Use it when |
|---|---|
| `sh:design` | you have an idea for a feature or a larger change |
| `sh:quick-fix` | the change is small and fits one task |
| `sh:debugging` | something is broken and you need the root cause before a fix |
| `sh:pr-review` | you want a pull request reviewed, its comments checked or its CI watched |
| `sh:review` | a spec, a diff or a document needs an independent review |
| `sh:backlog` | you want to put work off, or have the small open items fixed in one go |
| `sh:plan` | a spec is approved; `sh:design` calls it for you |
| `sh:implement` | a plan is ready; `sh:plan` calls it for you |

## Requirements

- Claude Code and a git repository with an `origin` remote.
- The `gh` CLI for pull requests.
- GNU coreutils (`tail`, `timeout`) and `setsid`. Linux has them. macOS does not ship these versions, and the plugin has not been tested there.

## Documentation

- [Skills and agents](docs/skills.md): what each one does, step by step
- [Project setup](docs/project-setup.md): where specs, plans and the backlog go, and what to put in `CLAUDE.md`
- [Codex review](docs/codex-review.md): an optional second reviewer from another vendor, off by default
- [Contributing](CONTRIBUTING.md): how to run the checks

Found a bug or have an idea? [Open an issue](https://github.com/ViktorGozhiy/ship-happens/issues).

## License

[MIT](LICENSE). Two files include adapted text from another MIT project, see [third-party notices](THIRD_PARTY_NOTICES.md).
