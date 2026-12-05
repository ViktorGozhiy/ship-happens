# ship-happens

Skills and agents for Claude Code that take a change from an idea to a reviewed, merged branch. The plugin is called `sh`, so its skills are named `sh:design`, `sh:plan` and so on.

The main path starts with `sh:design`. It turns an idea into a spec that you approve, and `sh:review` checks the spec. `sh:plan` turns the spec into a short implementation plan without code. `sh:implement` carries out the plan with implementer agents in groups of four tasks, a fresh agent for each group, which write the tests and the code of each task. It has the whole branch reviewed once, runs the full test command and reports to you. After your approval of the spec the work runs without you, except at the points where a skill stops to ask. The action **Fix small items** of `sh:backlog` first reports the open items in three groups and waits for your answer. After the answer it asks you nothing: it fixes the leftovers that fit `sh:quick-fix` and writes the others to the backlog.

The side paths are `sh:quick-fix` for a small change, `sh:debugging` to find the root cause of a bug before anyone fixes it, `sh:pr-review` to review a pull request or a branch, and `sh:backlog` to keep a list of deferred work.

## Skills

| Skill | When to use it |
|---|---|
| `sh:design` | You have an idea for a feature or a change larger than one small fix. It reads the code, agrees the problem with you, compares two or three approaches with the `advisor` agent, writes a spec, has it reviewed and asks for your approval. Then it calls `sh:plan`. Small work goes to `sh:quick-fix`. |
| `sh:review` | A spec, a branch diff or a document needs an independent review. Reviewers write findings, a fixer corrects the real ones, and a fresh reviewer reads the result. It stops at a clean read or at a cap of two full reads for a document and three for a spec or a diff. A document other than a spec, such as a plan, a report, documentation or a presentation, is reviewed only when you ask or another skill requires it, and the `document-reviewer` agent reads it. For a document that sets a task, such as a ticket, a brief or a runbook, it also checks with the aspect `actionable` that the executor can do the work without asking. Other skills call it; you can call it directly. |
| `sh:plan` | A spec is approved and needs an implementation plan. The `plan-writer` agent writes a short plan without code: the tasks, the files of each task, the requirements of the spec that each task delivers and the behaviour it makes true. No review reads the plan. `sh:plan` reads it once, checks that it contradicts none of your decisions and that a task names each requirement of the spec, and then `sh:implement` starts. |
| `sh:implement` | A plan is ready. `implementer` agents write the tests and the code of each task in order, test first, a fresh agent for each group of four tasks, and each agent leaves notes in the plan for the next one. Then `sh:review` reads the whole branch, the full test command runs on the final tree, and you get a report and a choice: merge, open a pull request, or leave the branch. After a merge it deletes the merged branch with `git branch -d`, and a branch that `git branch -d` refuses stays. After it opens a pull request, it watches the CI checks of the pull request as `sh:pr-review` does. When another Claude Code session works in the repository, it can work in a worktree, and then it offers no merge. |
| `sh:quick-fix` | You ask for a small change that fits one task and changes no interface that other code depends on. It works on a branch `fix/<slug>`, has the change reviewed and tested, and asks what to do with the branch. After a merge it deletes the branch with `git branch -d`, and a branch that `git branch -d` refuses stays. After it opens a pull request, it watches the CI checks of the pull request as `sh:pr-review` does. In the unattended mode that **Fix small items** of `sh:backlog` starts, it asks nothing: it merges a clean branch into the default branch by fast-forward and deletes it with `git branch -d`, or leaves the branch. A test that also fails on the base commit with the same error does not block a merge, and the report always shows it. For that comparison it runs on the base commit only the tests that failed. Before it creates a branch, it looks for another Claude Code session in the same repository, as `sh:implement` and **Fix small items** do, and asks you first when it finds one. `sh:quick-fix` and `sh:implement` then offer to work in a worktree, and they do not merge its branch. `sh:pr-review` runs it in a worktree to fix named findings of a pull request. |
| `sh:debugging` | A bug, a failing test or unexpected behaviour needs its root cause found. It writes no test and no fix. It ends with the root cause, the evidence, and a description of a test that fails because of the cause, and hands that to `sh:quick-fix` or `sh:design`. |
| `sh:pr-review` | You ask to review a pull request by number or a branch by name. It checks with `git merge-tree` whether the head merges into the current base branch, and for a pull request it reads the merge state and the CI checks with `gh`. Three code reviewers read the diff, the skill confirms their findings itself, numbers them, and saves them as a review record in `.claude/reviews/`. The summary starts with what the pull request does and the problem it solves, then gives the merge state, the checks that failed or are pending, and the numbered findings, each with a proposal to post it or not; "ok" posts the proposed ones. It also checks the open review threads of colleagues and bots against the head, gives each a verdict, and lists them as `T1`, `T2` and so on. It replies in a thread or resolves it only when you name it, and a confirmed thread can be fixed like a finding. It does not check out the branch and posts nothing to GitHub unless you tell it to. When you name the numbers of findings to post, it posts them as one GitHub review, with a comment on the line of each finding. The posted findings are numbered from 1, not with the numbers of the review record, and the record keeps which posted number is which finding. When you name the numbers of findings to fix, it fixes them with `sh:quick-fix` in a worktree of its own, leaves your working tree alone, and asks one question: whether to push. It stops for a pull request from a fork, and it never force pushes. Its section `## Watch CI` watches the CI checks of a pull request after a push or on your request, reports each failure with its cause from the log, and gives a verdict on each open review thread. It runs after `sh:pr-review` pushes a fix, and after `sh:implement` or `sh:quick-fix` opens a pull request. |
| `sh:backlog` | You want to write something into the backlog, list or prioritise open items, change, defer or close one, or take one into work. Each item is one Markdown file, and **List** shows what remains of a partly done item. Its action **Fix small items** first reports the open items in three groups, a quick fix with no choice, a quick fix with a choice and work that needs a design, together with the items it cannot take now, and waits for your answer. Then it fixes the items you take in priority order, each on its own branch, merges each clean branch into the default branch and deletes it with `git branch -d`, keeping a branch that `git branch -d` refuses, fixes the leftovers that fit `sh:quick-fix` in the same way on one more branch, writes the leftovers that need a design to the backlog, and ends with a report of its decisions. At the end of `sh:quick-fix` and `sh:implement`, and at the end of a `sh:review` of a diff that you call directly, it also lists the leftovers of the session, each with a proposal to fix it now, to write it as a backlog item or to drop it. You accept the proposals with a short answer such as "ok", or name the candidates for each outcome, and a candidate you do not name is dropped. |

## Agents

The skills dispatch these agents. You do not call them yourself.

| Agent | Model | What it does |
|---|---|---|
| `advisor` | opus | Gives a second opinion on approaches and on a spec, and keeps its position through a dialogue. Used by `sh:design`. |
| `spec-reviewer` | opus | Reviews a spec for one aspect, or reads it in full for blocking defects, and writes a findings file. |
| `plan-writer` | opus | Writes a short implementation plan without code from a spec and the code. It builds nothing and runs no tests. |
| `implementer` | opus in plan mode, sonnet in change and fix mode | Carries out a plan task by task, writing the tests and the code, or one small change test first, or fixes a list of review findings, and commits. |
| `code-reviewer` | opus | Reviews a diff between two commits for one aspect, or reads it in full, running checks in its own git worktree. |
| `document-reviewer` | opus | Reviews a report, documentation, a presentation or a ticket for one aspect, or reads it in full, and writes a findings file. For a document that sets a task, it checks that the executor can act on it without asking. |

## Installation

In Claude Code:

```
/plugin marketplace add ViktorGozhiy/ship-happens
/plugin install sh@ship-happens
```

Claude Code loads agent definitions when it starts. Restart Claude Code after you install or update the plugin, or the skills will not find the agents.

## Codex review

The plugin has one option, `codex_review`. It is a boolean and is off by default.

When it is on, the first round of a spec review and of a `sh:review` of a diff also sends the target to Codex. Codex gets the path of the spec or the commit range, and the intent of the review. For a spec, Codex runs as `codex exec --sandbox read-only` and reads the files. For a diff, Codex works in its own git worktree of the head with `--sandbox workspace-write` and network access, installs the project's dependencies and runs the project's tests there, and is stopped after 1800 seconds. With network access, Codex can reach other hosts, and it can read ssh key files that have no passphrase. The ssh agent is removed from its environment, and the prompt forbids commands on another host. The `codex` CLI must be on `PATH`, and a review of a diff also needs `timeout` from GNU coreutils. The code reviews of `sh:quick-fix` and `sh:pr-review` do not use Codex. **Fix small items** may ask Codex about a choice on a backlog item, with `--sandbox read-only`.

When the option is off, an extra Claude reviewer with the aspect `adversarial` takes the place of Codex in the first round. The same happens when Codex is skipped. Codex counts as skipped when `codex` is not on `PATH`, when the command exits with an error, or when it writes no findings file with a verdict on its first line. The skill then reports "Codex review skipped" with the reason, adds the `adversarial` reviewer, and never reads a skipped run as a clean review. Document reviews do not use Codex.

## What the skills assume about a project

- The project is a git repository. The skills commit specs, plans, code and backlog items, and `sh:implement` and `sh:quick-fix` stop and ask when the working tree has uncommitted changes. A run of either that works in a worktree skips that check, because the changes may belong to the other session. `sh:implement` creates a branch named after the plan file, and `sh:quick-fix` creates `fix/<slug>`.
- The default branch is read with `git symbolic-ref --short refs/remotes/origin/HEAD`. That ref exists only after `git clone`, so when the command fails, the skills take the branch name after `ref: refs/heads/` on the line that ends in `HEAD` in the output of `timeout 30 git ls-remote --symref origin HEAD`. The time limit keeps a hung network from blocking a skill. The repository therefore needs an `origin` remote with its HEAD set. When both fail (no remote `origin`, no network, or no such line), `sh:implement` asks you for the branch if the branch named after the plan already exists, and a leftovers action or a `sh:review` of a diff that you call directly offers no fix-now run. `sh:pr-review` fetches from `origin`, and it needs the `gh` CLI to read a pull request by number, its merge state and its checks, and to post a review.
- Specs go to `<date>-<topic>.md` in the first of these that applies: the `specs/` subdirectory of a directory that the project's `CLAUDE.md` names for specs and plans together; a directory that `CLAUDE.md` names for specs alone; an existing directory of the project that already holds specs, such as `docs/superpowers/specs/`; `docs/specs/`.
- Plans go to the spec's file name without the `-design` suffix, in the first of these that applies: the `plans/` subdirectory of the directory that `CLAUDE.md` names for specs and plans together; a directory that `CLAUDE.md` names for plans alone; the `plans/` directory next to the spec's directory when that directory is named `specs`; `docs/plans/`.
- The backlog is the directory that `CLAUDE.md` names for it, else `docs/backlog/`. When the directory does not exist, `sh:backlog` asks where it goes, proposes `docs/backlog/`, and records another choice in `CLAUDE.md`. Closed items move to `closed/` inside it.
- The full test command comes from the project. `sh:quick-fix` takes it from `CLAUDE.md`, then the README, and asks you when neither names it. The `plan-writer` looks in the spec, `CLAUDE.md`, the README and the build files, and writes the command into the plan header. `sh:implement` runs that command once on the final tree. The `implementer` also looks in `CLAUDE.md` or the README for how to run a single test.
- The `implementer` and the `code-reviewer` run a long command, such as the full test command, in the background, and wait for it in Bash calls of at most 270 seconds. These waits need GNU `tail` with `--pid`, and `setsid`.
- A git-ignored spec or plan is still used, but the skills skip its commit and say so in the report. For a git-ignored backlog, `sh:backlog` makes no commit, and an item that `sh:quick-fix` or `sh:implement` closes is changed only after you answer "merge". `sh:pr-review` adds `.claude/reviews/` to the repository's `info/exclude` file when it is not ignored, so review records never show as untracked.
- No skill pushes or publishes before you answer its question about merging, opening a pull request, or leaving the branch. The exception is `sh:pr-review`, which asks no such question, posts to GitHub only when you tell it to, and pushes a fix to the branch of a pull request only after you answer its question about pushing. **Fix small items** of `sh:backlog` merges each clean branch, also the branch of its leftovers, into the default branch without asking after your answer to its report, and pushes nothing. `sh:pr-review` replies in a review thread or resolves it only when you name the thread.

The skills and agents read the project's `CLAUDE.md`, so that file is the place to tell Claude when to use them and where your documents live. For example:

```markdown
A new feature starts with sh:design, a small change with sh:quick-fix, a bug with sh:debugging.
Specs and plans are in `docs/`.
`docs/backlog/` — the backlog: one file per deferred task in the format of `sh:backlog`; closed items move to `closed/`.
The full test command is `make test`.
```

## Development

```
bash tests/check-structure.sh
```

The script needs `jq`, the `claude` CLI and `python3` with PyYAML, and it reports a missing tool as a failure. It first runs its own tests on small fixture trees. Then it checks the repository.

- The manifests are valid JSON with the expected names. `plugin.json` has the license `MIT` and sets `homepage` and `repository`. `claude plugin validate --strict` accepts both manifests.
- Every file of the repository layout exists.
- Every skill and agent has valid frontmatter with a matching name and a non-empty `description`. An agent also needs `model` set to `opus` or `sonnet`, and `tools`.
- No skill and agent share a name.
- No skill or agent contains `superpowers:` or the author's first name in any letter case.
- Every `sh:<name>` reference, every `${CLAUDE_PLUGIN_ROOT}/` path and every `${user_config.<key>}` reference in the skills and agents resolves.
- Every ``section `## <heading>` of `${CLAUDE_PLUGIN_ROOT}/<path>` `` reference names a heading that exists in that file.
- The skills and `README.md` still hold the text the specs rely on. The lists are `REQUIRED_TEXT` and `REQUIRED_COUNTS` in the script. `REQUIRED_TEXT` holds strings that must stand in a file, and `REQUIRED_COUNTS` holds strings that must stand on exactly the given number of lines of a file. It holds, for example, `git merge --ff-only fix/<slug>` and the `Fix small items` trigger, which must also stand in the `description` of the `sh:backlog` skill.

The script exits 0 only when all of that passes, and prints a `FAIL:` line for each problem.

## Credits

Parts of this plugin come from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent. `skills/plan/plan-format.md` keeps the section on file structure from its `writing-plans` skill, and `skills/debugging/SKILL.md` is shortened from its `systematic-debugging` skill.

## License

MIT. See [LICENSE](LICENSE), which also holds the license of superpowers.
