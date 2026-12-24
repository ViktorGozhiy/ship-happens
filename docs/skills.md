# Skills and agents

The [README](../README.md) has the short version.

## `sh:design`

Use it when you have an idea for a feature or a change larger than one small fix.

The skill reads the code, agrees the problem with you, compares two or three approaches with the `advisor` agent, writes a spec, has it reviewed and asks for your approval. Then it calls `sh:plan`. Small work goes to `sh:quick-fix`.

## `sh:review`

Use it when a spec, a branch diff or a document needs an independent review.

Reviewers write findings, a fixer corrects the real ones, and a fresh reviewer reads the result.

It stops at a clean read or at a cap of two full reads for a document and three for a spec or a diff.

A document other than a spec, such as a plan, a report, documentation or a presentation, is reviewed only when you ask or another skill requires it, and the `document-reviewer` agent reads it. For a document that sets a task, such as a ticket, a brief or a runbook, it also checks with the aspect `actionable` that the executor can do the work without asking.

Other skills call it; you can call it directly.

## `sh:plan`

Use it when a spec is approved and needs an implementation plan.

The `plan-writer` agent writes a short plan without code: the tasks, the files of each task, the requirements of the spec that each task delivers and the behaviour it makes true.

No review reads the plan. `sh:plan` reads it once, checks that it contradicts none of your decisions and that a task names each requirement of the spec, and then `sh:implement` starts.

## `sh:implement`

Use it when a plan is ready.

`implementer` agents write the tests and the code of each task in order, test first, a fresh agent for each group of four tasks, and each agent leaves notes in the plan for the next one.

Then `sh:review` reads the whole branch, the full test command runs on the final tree, and you get a report and a choice: merge, open a pull request, or leave the branch.

After a merge it deletes the merged branch with `git branch -d`, and a branch that `git branch -d` refuses stays.

After it opens a pull request, it watches the CI checks of the pull request as `sh:pr-review` does.

When another Claude Code session works in the repository, `sh:implement` can work in a worktree, and then it offers no merge.

## `sh:quick-fix`

Use it for a small change that fits one task and changes no interface that other code depends on.

The skill works on a branch `fix/<slug>`, has the change reviewed and tested, and asks what to do with the branch. After a merge it deletes the branch with `git branch -d`, and a branch that `git branch -d` refuses stays.

After it opens a pull request, it watches the CI checks of the pull request as `sh:pr-review` does.

In the unattended mode that **Fix small items** of `sh:backlog` starts, it asks nothing: it merges a clean branch into the default branch by fast-forward and deletes it with `git branch -d`, or leaves the branch.

A test that also fails on the base commit with the same error does not block a merge, and the report always shows it. For that comparison it runs on the base commit only the tests that failed.

Before it creates a branch, it looks for another Claude Code session in the same repository, as `sh:implement` and **Fix small items** do, and asks you first when it finds one. `sh:quick-fix` and `sh:implement` then offer to work in a worktree, and they do not merge its branch.

`sh:pr-review` runs it in a worktree to fix named findings of a pull request.

## `sh:debugging`

Use it when a bug, a failing test or unexpected behaviour needs its root cause found.

The skill writes no test and no fix. It ends with the root cause, the evidence, and a description of a test that fails because of the cause, and hands that to `sh:quick-fix` or `sh:design`.

## `sh:pr-review`

Use it to review a pull request by number or a branch by name.

The skill checks with `git merge-tree` whether the head merges into the current base branch, and for a pull request it reads the merge state and the CI checks with `gh`.

Three code reviewers read the diff, the skill confirms their findings itself, numbers them, and saves them as a review record in `.claude/reviews/`.

The summary starts with what the pull request does and the problem it solves, then gives the merge state, the checks that failed or are pending, and the numbered findings, each with a proposal to post it or not; "ok" posts the proposed ones.

It also checks the open review threads of colleagues and bots against the head, gives each a verdict, and lists them as `T1`, `T2` and so on. It replies in a thread or resolves it only when you name it, and a confirmed thread can be fixed like a finding.

It does not check out the branch and posts nothing to GitHub unless you tell it to.

When you name the numbers of findings to post, it posts them as one GitHub review, with a comment on the line of each finding. The posted findings are numbered from 1, not with the numbers of the review record, and the record keeps which posted number is which finding.

When you name the numbers of findings to fix, it fixes them with `sh:quick-fix` in a worktree of its own, leaves your working tree alone, and asks one question: whether to push. It stops for a pull request from a fork, and it never force pushes.

Its section `## Watch CI` watches the CI checks of a pull request after a push or on your request, reports each failure with its cause from the log, and gives a verdict on each open review thread. It runs after `sh:pr-review` pushes a fix, and after `sh:implement` or `sh:quick-fix` opens a pull request.

## `sh:backlog`

Use it to write something into the backlog, to list or prioritise open items, to change, defer or close one, or to take one into work.

Each item is one Markdown file, and **List** shows what remains of a partly done item.

Its action **Fix small items** first reports the open items in three groups, a quick fix with no choice, a quick fix with a choice and work that needs a design, together with the items it cannot take now, and waits for your answer. Then it fixes the items you take in priority order, each on its own branch, merges each clean branch into the default branch and deletes it with `git branch -d`, keeping a branch that `git branch -d` refuses, fixes the leftovers that fit `sh:quick-fix` in the same way on one more branch, writes the leftovers that need a design to the backlog, and ends with a report of its decisions.

At the end of `sh:quick-fix` and `sh:implement`, and at the end of a `sh:review` of a diff that you call directly, it also lists the leftovers of the session, each with a proposal to fix it now, to write it as a backlog item or to drop it. You accept the proposals with a short answer such as "ok", or name the candidates for each outcome, and a candidate you do not name is dropped.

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
