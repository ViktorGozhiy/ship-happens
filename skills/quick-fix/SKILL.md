---
name: quick-fix
description: Use when the user asks for a small change that fits one task and changes no interface that other code depends on.
---

# Quick fix

Carry out a small change, often one backlog item, on a branch with `sh:implementer`, review it with `sh:code-reviewer`, then ask the user about merging, except in the unattended mode that the **Fix small items** action of `sh:backlog` starts, which asks nothing, and in the pull request mode that `sh:pr-review` starts, which ends before its push question. You never write code and never fix a failure yourself. Pass absolute paths to agents. Before the first action of `sh:backlog` in a run, whether **Write**, **Update** or **Leftovers**, load `sh:backlog` with the Skill tool, because the rules of its actions stand only in that skill.

## Input

A description of the change, and optionally the path of a backlog item in the format of `${CLAUDE_PLUGIN_ROOT}/skills/backlog/backlog-format.md`. With an item path, the description of the change is the item's whole text, including `## Done when`, so that a clean review checks the item's goal. When the user narrowed the change to part of the item, the description is the item's whole text followed by a sentence that names the part this change covers.

## Steps

1. Check that the change fits one implementer task and changes no interface that other code depends on. If not, stop and propose `sh:design`, and pass it the backlog item path when the input has one. Ask the user to confirm only for a real choice between solutions.
2. Look for a peer session as the section `## Peer sessions` below says, before you check for uncommitted changes. When there is a peer, ask the user: wait, work in a worktree without a merge, or work in the main tree anyway. After "work in a worktree", follow `## Work in a worktree` below: the state of the main tree does not matter, and the check of uncommitted changes in this step does not run. Otherwise, when `git status` shows uncommitted changes, stop and ask the user how to handle them. Take the full test command from the project's `CLAUDE.md`, then the README, else ask the user.
3. Run `git rev-parse HEAD` and keep the hash as the base. Create the branch `fix/<slug>` with a short lowercase `<slug>`. In a worktree, step 1 of `## Work in a worktree` takes the place of this step.
4. Dispatch `sh:implementer` in change mode with `change` set to the description. Do not pass the full test command: the implementer runs the tests that cover its change, and you run the full command in step 9. `blocked` stops the skill: report the reason. When the change is larger than step 1 allows, also propose `sh:design`, and pass it the backlog item path when the input has one. Record `deviated` for the report, and add its text to the `intent` of the reviewers and fixers. When the implementer ends with an error or returns none of the three lines, stop and report to the user.
5. Create the review directory `<scratch>/review-code-<YYYYMMDD-HHMMSS>` with an empty `rejections.md`. `<scratch>` is the session's scratchpad directory, else `mktemp -d`.
6. Run `git rev-parse HEAD`. Dispatch one `sh:code-reviewer` with `target` `<base>..<HEAD hash>`, `aspect` `full`, `findings_file` `<review directory>/round-1/full.md`, `rejections_file` `<review directory>/rejections.md`, and `intent` the description.
7. When the reviewer ends with an error, or its findings file is missing or has no verdict line, dispatch it once more. When that fails too, stop and report to the user. A missing file is never read as `clean`. On `clean`, go to step 9.
8. Otherwise dispatch `sh:implementer` in fix mode with `findings_dir` set to the round directory that holds the findings, `rejections_file`, and `intent` the description. When the fixer ends with an error or returns a line starting with `blocked: `, stop and report that to the user. Otherwise record each `deviated:` line it returns for the report, and add its text to the `intent` of every later reviewer and of every later fixer. Run `git rev-parse HEAD`. Dispatch one fresh reviewer on `<base>..<new head>`, writing `round-2/full.md` after the first fix, `round-3/full.md` after the second, or `round-4/full.md` after the third. Repeat from step 7. When `round-3/full.md` reports a blocking defect, the third fix and `round-4/full.md` follow without a question. When `round-4/full.md` reports a blocking defect, stop and show the user the open blocking defects and the advice of the review directory as one numbered list. Collect the advice as the **Leftovers** action of `sh:backlog` in `${CLAUDE_PLUGIN_ROOT}/skills/backlog/SKILL.md` says for the advice of a code review. The user can name the ones to write: write them on the fix branch with the **Write** action of `sh:backlog`.
9. Run the test command on the final tree with its output in `<review directory>/test-head.txt`, by a plain redirect, because with `| tee` the exit status is that of `tee`. When it exits non-zero, follow `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/test-failures.md`: its steps compare the failures with the base commit, and its section `## After the comparison` says what follows, up to the stop.
10. When the input named a backlog item and step 9 left no new failure, close the item in the format of `${CLAUDE_PLUGIN_ROOT}/skills/backlog/backlog-format.md`.
    - When the item does not exist or is under `closed/`, change nothing and say so in the report.
    - When the user narrowed the change to part of the item, the change is a `Partly done` line that names the fix branch, what was done, and in its `remains` part what of `## Done when` is not true yet, added with the **Update** action of `sh:backlog`. The item stays open.
    - Otherwise the change is the close with the outcome `fixed on <branch>`, as the format's section on closing says, with `## Resolution` written from the output of `git log --format=%B <base>..HEAD`.
    - Tracked backlog: make the change and its commit in this step, on the fix branch. Git-ignored backlog: change nothing before the merge question. Step 13 makes the change.
11. Report the change, taken from the output of `git log --format=%B <base>..HEAD`, any deviation from step 4 and each `deviated:` line a fixer returned in step 8, the review rounds and the test result, and any line in which an implementer said it could not tell how to run single tests. When step 10 wrote a `Partly done` line, or left one for step 13, repeat the line. When `test-comparison.md` exists, list the new failures and the base failures with its path. Name each commit made after the review as not reviewed, except the commit of step 10: name it as a documentation commit made after the review. When that commit changes a file that is not a `.md` file, name it as not reviewed and list those files. With the report, run the **Leftovers** action of `sh:backlog` with fix now allowed. Its source is the advice of the review directory, whose path you pass. Pass the description as the intent, and the test command of step 2. **Leftovers** writes the candidates that the answer puts in the backlog set on the fix branch, and then runs the candidates it puts in the fix-now set on the fix branch, in the fix-now mode of this skill.
12. Take the result that **Leftovers** returns. After `done`, after `stopped: size: <reason>`, or when **Leftovers** started no fix-now run, ask with `AskUserQuestion`: merge into the base branch, open a pull request, or leave the branch. In a worktree, the question offers what `## Work in a worktree` says. Do not push or publish before the answer. After any other `stopped: <reason>`, ask no merge question and stop. Report the reason, then list the commits that `git log --oneline <fix-now base>..HEAD` prints, with the hash in place of `<fix-now base>`, and say that they carry open defects. When step 10 left the change of a git-ignored backlog for later, say that stopping skips it.
13. Carry out their answer. After "open a pull request", once the branch is pushed and the pull request exists, load `sh:pr-review` with the Skill tool and run the section `## Watch CI` of `${CLAUDE_PLUGIN_ROOT}/skills/pr-review/SKILL.md` with the number of the pull request and the output of `git rev-parse HEAD` in the tree that pushed, which is `<worktree>` in a worktree. Start no watch after "leave the branch" or after a push that the user made by hand. After "merge", once the merge is done, run `git branch -d fix/<slug>`. When `git branch -d` fails, report its error and keep the branch. Never run `git branch -D`. After "open a pull request" or "leave the branch" the branch stays, and a run in a worktree does not merge, so it deletes nothing. When step 10 left the change of a git-ignored backlog for later: after "merge", once the merge is done, make that change. It needs no commit. After any other answer, leave the item as it is and tell the user.

When the work proves larger than step 1 allows, stop, say so, and propose `sh:design`, and pass it the backlog item path when the input has one.

## Peer sessions

`sh:quick-fix`, `sh:implement` and the **Fix small items** action of `sh:backlog` look for another Claude Code session in the same repository before they create or switch a branch in the main working tree. Each runs this check before its check of uncommitted changes, because the unsaved edits of a peer are such changes, and an answer such as "commit them" would act on the files of the peer.

1. When the session has a tool `ListAgents`, call it. Without the tool, skip the check, and the skill goes on as when it finds no peer.
2. A peer is a listed session whose name equals the name of the top directory of `git rev-parse --show-toplevel`, or starts with that name and a hyphen. `ListAgents` does not list the current session.
3. When there is a peer, ask the user before the first change, with the answers that the skill names, and quote the line of the peer from `ListAgents`, because a session of another repository with a similar name, or an idle session, also matches. When `git status --short` prints anything, say in the question that the changes may belong to the peer.
4. The answer "wait" stops the skill with a short report, and the user starts it again later. Never poll for the peer.

## Work in a worktree

A normal run works in a worktree when the user chose it in step 2, because a peer session holds the main working tree.

1. In place of step 3: find the default branch, the output of `git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. When that command fails, take the branch name after `ref: refs/heads/` on the line that ends in `HEAD` in the output of `timeout 30 git ls-remote --symref origin HEAD`. The time limit keeps a hung network from blocking the skill. When that fails too (no remote `origin`, no network, or no such line), ask the user for the default branch. Run `git rev-parse <default branch>` and keep the hash as the base. The base is the default branch, because the branch in the main tree belongs to the peer. Take `<slug>` as step 3 says. Create `<scratch>/quick-fix-<YYYYMMDD-HHMMSS>`, with `<scratch>` as step 5 says, and run `git worktree add -b fix/<slug> <worktree> <default branch>`, where `<worktree>` is the directory `wt` in it.
2. Set the worktree up as step 5 of the section on fixing named findings of `sh:pr-review` does. When `<worktree>/.gitmodules` exists, run `git -C <worktree> submodule update --init --recursive`. Run the setup command that the project's `CLAUDE.md` or README names, with `cd <worktree> &&` at its start. Copy from the main working tree into `<worktree>` each git-ignored file that the test command reads, such as `.env`, because without it tests may skip silently and the run looks green.
3. Every git command, every rebuild and every test run of the skill runs in `<worktree>`, with `git -C <worktree>` or `cd <worktree> &&`. This holds also for the base run of `test-failures.md`, the close commit of step 10, the **Write** calls of steps 8 and 11, and a fix-now run that **Leftovers** starts. Every implementer gets the parameter `worktree`. In step 11, pass `<worktree>` to **Leftovers**.
4. A tracked backlog item is used at its path in the worktree: the same path relative to the repository root, under `<worktree>`. **Write** and **Update** run on that copy, so their commits land on `fix/<slug>`. A git-ignored backlog stays in the main working tree, as `${CLAUDE_PLUGIN_ROOT}/skills/backlog/backlog-format.md` says.
5. The question of step 12 offers no merge, because the peer holds the main working tree. It offers to open a pull request against the default branch, which pushes the branch, or to leave the branch. It names the branch, the worktree, the command that merges the branch from the main tree once the peer is done, `git checkout <default branch> && git merge --ff-only fix/<slug>`, and the command that removes the worktree, `git worktree remove <worktree>`. The worktree stays.
6. With a git-ignored backlog, step 13 changes the item only after a merge, so the item stays open, and the report says so.

## Fix-now mode

The **Leftovers** action of `sh:backlog` runs this mode when the answer puts leftovers in the fix-now set. The work stays on the branch that is checked out and ends before the merge question of the skill that ran **Leftovers**.

Input: the items to fix, each with its full text; the intent of the skill that ran **Leftovers**, which is empty in a direct run of **Leftovers**; optionally the full test command; and optionally the worktree of a normal run that works in one. With a worktree, every git command, every rebuild, every test run and every **Write** of this mode, with its commit, runs in it, and every implementer gets the parameter `worktree`.

Run these steps of the normal run, with these changes:

1. Step 1, on all items together. When they do not fit one implementer task, or change an interface that other code depends on, make no commit and return `stopped: size: <reason>`.
2. Step 2, without the peer check. Take the test command as step 2 says only when the input has none.
3. In place of step 3, run `git rev-parse HEAD` and keep the hash as the fix-now base. Create no branch. In every step this mode runs, `<base>` is the fix-now base, so steps 6 and 8 review `<fix-now base>..<HEAD hash>`. The base of the skill that ran **Leftovers** keeps its value, also when that skill is a normal run of `sh:quick-fix`, whose step 13 uses it.
4. Step 4, with `change` set to the items followed by the intent.
5. Steps 5 to 8, with `intent` set to the intent followed by the items. When `round-4/full.md` reports a blocking defect, the numbered list you show the user holds only the open blocking defects. Write the ones they name on the branch that is checked out, in the worktree when the input has one, with the **Write** action of `sh:backlog`.
6. Step 9.
7. The report of step 11, with the fix-now base in place of the base. Name each commit made after the review as not reviewed, as step 11 says. List the advice of the fix-now review directory as plain lines, collected as the **Leftovers** action of `sh:backlog` says for the advice of a code review. Do not offer it as a list.

Do not run step 10: this mode closes no backlog item. Offer no leftovers, and do not ask the merge question.

Return one of these to **Leftovers**:

- `done` when step 9 left no new failure.
- `stopped: size: <reason>` when step 1 found the items too large. No commit was made.
- `stopped: <reason>` when the mode stopped after it started work: a `blocked` implementer, a blocking defect in `round-4/full.md`, new failures remaining after the second run, or any other stop in steps 4 to 9. The report then lists the commits that `git log --oneline <fix-now base>..HEAD` prints, with the hash in place of `<fix-now base>`, as carrying open defects, and names the uncommitted changes a blocked implementer left in the tree.

## Unattended mode

Only the **Fix small items** action of `sh:backlog` runs this mode. It asks the user nothing, and it returns one line to that action in place of the report, the leftovers and the merge question.

Input: the path of a backlog item, the full test command, the default branch, and optionally the chosen option with its reason. The description of the change is the item's whole text, as `## Input` says. With a chosen option, a sentence that names the option follows the text. This sentence does not narrow the change, so step 10 closes the item and writes no `Partly done` line. `## Resolution` also names the option and the reason, because `git log` does not hold them.

For the leftovers of **Fix small items**, the input holds a description and a slug in place of the item path, with the full test command and the default branch. The description is the description of the change. With it, the branch is `fix/<slug>`, step 10 does not run, and there is no `## Resolution`. Without a close commit, the condition on the close commit holds. The merge conditions, the return lines and the comparison of `test-failures.md` are the same as with an item path, and in step 8 of `test-failures.md` the source of the change is the description.

Merge the fix branch only when all of these hold:

- the review ended with a clean read within the cap of step 8;
- no implementer returned a `deviated:` line, neither in change mode nor in fix mode;
- the first run in step 9 left no new failure;
- in a tracked backlog, the close commit of step 10 changes only `.md` files.

A deviation changes the goal that the review checks against. A commit made after a test run with a new failure, and a close commit that changes a reference in code or configuration, are read by no reviewer and covered by no test run.

Whenever the work proves larger than step 1 allows after step 1 has passed it, in any later step, return `stopped: <reason>` and propose nothing, not `sh:design` either. This overrides the sentence of step 4 that proposes `sh:design` when the change is larger than step 1 allows, and the paragraph after step 13.

Run the steps of the normal run with these changes:

1. Step 1: when the change does not fit, make no commit and return `skipped: size: <reason>`. Never ask about a choice between solutions, and propose no `sh:design`. Try no second option.
2. Step 2 does not run. The caller checked the tree and passed the test command.
3. Step 3: the branch is `fix/<slug>`, where `<slug>` is the item's file name without the date prefix and without `.md`, or the slug of the input with a description.
4. Step 4: return `stopped: <reason>` when the implementer returns `blocked`, ends with an error or returns none of the three lines. The branch is not merged after a `deviated:` line.
5. Steps 5 to 8: return `stopped: <reason>` when a reviewer fails twice as step 7 says, or when a fixer ends with an error or returns a line starting with `blocked: `. The branch is not merged after a `deviated:` line of a fixer. When `round-4/full.md` reports a blocking defect, the review ends there and the branch is not merged. Show nothing to the user and write nothing into the backlog.
6. Step 9: run the test command once with its output in `<review directory>/test-head.txt`, by a plain redirect, because with `| tee` the exit status is that of `tee`, also when the branch will not be merged for another reason. When it fails, dispatch no implementer. Run the comparison of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/test-failures.md`, which is its steps and not its section `## After the comparison`, only when the first two conditions above hold, so that a branch that cannot merge costs no second run. The branch is not merged, with the reason `tests failed`, after a failing run with no comparison, after a new failure and after a void result.
7. Step 10, only with an item path and only when the first three conditions above hold. In a tracked backlog, close the item and commit the close on the fix branch. When that commit changes a file that is not a `.md` file, the branch is not merged. In a git-ignored backlog, change nothing in this step; step 9 of this list closes the item after the merge.
8. Steps 11 to 13 do not run: make no report to the user, run no **Leftovers** and ask no merge question.
9. When all four conditions hold, run `git checkout <default branch>`. When the checkout fails, run no merge and the branch stays unmerged. Then run `git merge --ff-only refs/heads/fix/<slug>`, with the full ref so that a tag of the same name is not merged instead. When the fast-forward fails, the branch stays unmerged. After the fast-forward, run `git rev-parse refs/heads/fix/<slug>` and keep the hash as the head hash, then run `git branch -d fix/<slug>`. After the merge, with an item path in a git-ignored backlog, close the item as step 10 says; it needs no commit.

Return one line:

- `merged: fix/<slug>; base: <base hash>; head: <head hash>; review: <review directory>` after the fast-forward. Add `; tests: <path>`, with the path of `test-comparison.md`, when that file exists. When `git branch -d` failed, add `; not deleted: <the first line of the error>` after every other part.
- `unmerged: <reason>; branch: fix/<slug>; base: <base hash>; review: <review directory>` when the branch stays unmerged. `<reason>` is one or more of `deviated: <text>`, `open defects at the cap`, `tests failed`, `close changes <files>`, `checkout failed` and `fast-forward failed`, separated by commas. Add `; tests: <path>`, with the path of `test-comparison.md`, when that file exists, so that the report can name the test that blocked the branch.
- `skipped: size: <reason>` when step 1 found the change too large. No branch and no commit were made.
- `stopped: <reason>` when the mode stopped in steps 4 to 8, or when the work proved larger than step 1 allows. Add `; branch: fix/<slug>; base: <base hash>` when the branch exists, `; review: <review directory>` when the review directory exists, and `; uncommitted: <paths>`, with the paths that `git status --short` prints, when a blocked implementer left uncommitted changes.

## Pull request mode

Only `sh:pr-review` runs this mode. It fixes named findings in a worktree on the head of a pull request, and it ends before the push question of `sh:pr-review`.

Input: the worktree, an absolute path; the items, each with its full text; the intent, which is the title and the body of the pull request; and the full test command.

Every git command, every rebuild and every test run of these steps runs in `<worktree>`, with `git -C <worktree>` or `cd <worktree> &&`.

Run these steps of the normal run, with these changes:

1. Step 1, on all items together. When they do not fit, make no commit and return `stopped: size: <reason>`. Ask no question about a choice between solutions: make the choice and name it in the report.
2. Step 2 does not run: the worktree is new.
3. In place of step 3, run `git -C <worktree> rev-parse HEAD` and keep the hash as the base. Create no branch.
4. Step 4, with `change` set to the items followed by the intent, and the parameter `worktree`.
5. Steps 5 to 8, with `intent` set to the intent followed by the items, and the parameter `worktree` for every fixer. The reviewers need no change, because they work from commit hashes. When `round-4/full.md` reports a blocking defect, show the user the open blocking defects as a numbered list, write nothing into the backlog, and return `stopped: <reason>`: this mode has no fix branch.
6. Step 9, with the parameter `worktree` for the implementer of its section `## After the comparison`.
7. The report of step 11, with the head of the pull request in place of the base: the `deviated:` lines, the commits made after the review, and the new failures and the base failures. List the advice as plain lines, as the fix-now mode says.

Do not run step 10, and offer no leftovers and no merge question.

Return one of these to `sh:pr-review`:

- `done` when step 9 left no new failure.
- `stopped: size: <reason>` when step 1 found the items too large. No commit was made.
- `stopped: <reason>` when the mode stopped after it started work: a `blocked` implementer, a blocking defect in `round-4/full.md`, new failures remaining after the second run, or any other stop in steps 4 to 9. When `test-failures.md` stopped on a failed return to the head, add `; head: <head hash>`, the head hash of its step 3.
