---
name: backlog
description: Use when the user asks to write something into the backlog (беклог, бэклог), to list or prioritise the open backlog items, to change, defer or close one, to take one into work, to sort the open items into those a quick fix can do, those that need a choice and those that need a design session, or to fix the small open items without questions (Fix small items).
---

# Backlog

Keep the project's backlog in the format of `${CLAUDE_PLUGIN_ROOT}/skills/backlog/backlog-format.md`. Read that file before you write, update or close an item. You write items yourself and dispatch no agent for them. Every item is committed on the branch that is checked out when you write it. Never check out another branch to write an item.

The backlog directory, the head of an item, the test for a git-ignored backlog and the commit messages are those of the format file. When `git check-ignore -q <path>` exits 0 for a file you change, skip its commit and say so in your report.

## Write

Input: what to write, from the user or from the session.

1. When the backlog directory does not exist, ask the user where it goes, propose `docs/backlog/`, and create the directory they name. When they name a directory other than `docs/backlog/`, add this line to the project's `CLAUDE.md`, with `<directory>` set to their directory, and commit it with the message `docs: name the backlog directory`:

   ```
   `<directory>` — the backlog: one file per deferred task in the format of `sh:backlog`; closed items move to `closed/`.
   ```

   Do not change `.gitignore`.
2. Read the head of each open item with `sed '/^## /q' <item>`. When an open item describes the same problem, change that item with **Update**, tell the user that you did, and write no second item.
3. Write the item in the format, with today's date in its file name. Propose the priority and tell the user the reason in one sentence. Commit the item.
4. Report the path, the priority with its reason, and the branch. The default branch is the output of `git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. When that command fails, take the branch name after `ref: refs/heads/` on the line that ends in `HEAD` in the output of `timeout 30 git ls-remote --symref origin HEAD`. The time limit keeps a hung network from blocking the skill. When that fails too (no remote `origin`, no network, or no such line), name the branch and say nothing about the merge. Otherwise, when the branch is not the default branch, say that the item reaches the default branch with the merge.

When the user corrects the priority, change it with **Update**.

## Update

Input: an item and what to change, from the user or from another action: the priority, the state, a `Partly done` line, or a dated section.

1. When the item has no status line of the format, give it one as the format's section on old items says, and propose a priority when it has none.
2. Change the item as the format's section on updates says. Keep everything else. A `Partly done` line has the `remains` part of the format, taken from `## Done when`.
3. Commit it, and report the change and the branch.

## List

Input: none.

1. Read the head of every `.md` file directly in the backlog directory, not in `closed/` or another subdirectory, with `sed '/^## /q' <item>`. Read a body only as step 4 says.
2. Take the state, the priority and the date raised from the status line. For an old item, take them from whatever header it has, and the date from the file name when the header has none. A missing priority is "not set".
3. Show a numbered table with the columns priority, date raised, H1, remains and file name. The column remains holds the `remains` part of the newest `Partly done` line, `not stated` when that line has none, and nothing for an item without a `Partly done` line. Order the rows `high`, `normal`, `low`, then "not set"; within a priority, oldest first. Show the deferred items after the table, each with its condition, numbered after the table's last number.
4. For each item whose head has a `Partly done` line, read the whole item. When a dated part of its body, such as a section `## Update <YYYY-MM-DD>`, is newer than the newest `Partly done` line and records more work, say below the table that the head line of that item is stale, and give what remains from the newest part. Read every other item by its head only.
5. Below that, flag each item whose head says it is closed but which is still outside `closed/`. Propose to move them, and move only the ones the user confirms, with **Close by hand**.

Do not flag an item because its status line names a branch. An item raised in the review of a branch names that branch, and the merge of that branch does not close the item.

## Take into work

Input: a number from the last list, or a path.

When the item is under `closed/`, or its head records its close, say so and stop. Otherwise call `sh:design` with the item's path as the backlog item. Its step 1 sends small work to `sh:quick-fix` with the same path. The skill that finishes the work closes the item on the fix branch.

## Fix small items

Input: optionally the largest number of items to fix. There is no limit unless the user names one.

First report the open items in three groups and wait for the user's answer. Then fix the items the answer takes, one after another, each with `sh:quick-fix` in its unattended mode, and merge each clean result into the default branch. Never push, never run a command that changes state on another host, and never change another repository. Every question comes before the first item. After the answer to the report, the action asks nothing: it fixes in the same way the leftovers that fit `sh:quick-fix`, and writes to the backlog only those that need a design or belong to an unmerged branch.

Before the report:

1. Find the default branch: the output of `git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. When that command fails, take the branch name after `ref: refs/heads/` on the line that ends in `HEAD` in the output of `timeout 30 git ls-remote --symref origin HEAD`. The time limit keeps a hung network from blocking the skill. When that fails too (no remote `origin`, no network, or no such line), ask the user for the default branch.
2. Look for a peer session with `ListAgents`, as the section `## Peer sessions` of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md` says. When there is a peer, ask the user: wait, or work in the main tree anyway. Then, when `git status --short` prints anything, stop and ask the user how to handle the changes.
3. When the branch that is checked out is not the default branch, ask the user whether to check out the default branch or to stop. **List** reads the backlog of the branch that is checked out, and every item is fixed on a branch cut from the default branch.
4. Take the full test command as the last sentence of step 2 of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md` says: from the project's `CLAUDE.md`, then the README, else ask the user.

The report:

5. Read the heads and order the open items as steps 1 to 3 of **List** say. The deferred items, and the items whose head records their close, are not candidates. When there is no candidate, say so and end. Read each candidate whole. Read code only as far as a group depends on it.
6. Put each candidate into the first group that it meets, in the order **Not now**, **Needs a design**, **Quick fix with a choice**, **Quick fix, no choice**. For each candidate, `<slug>` is the slug that the section `## Unattended mode` of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md` gives the branch `fix/<slug>`, so that the check below finds the branch that `sh:quick-fix` would create.
   - **Not now**, shown below the three groups with its reason: its `## What to do` or its `## Done when` needs a change in another repository or on another host, it waits for data that does not exist yet, or `git rev-parse --verify --quiet refs/heads/fix/<slug>` prints a hash, which marks an unmerged branch of an earlier run of this action. A `## Related` section that names another repository does not put an item here.
   - **Needs a design**: it does not fit, also when the recommended option is what makes it too large. Never switch to a smaller option that was not recommended.
   - **Quick fix with a choice**: it fits one implementer task and changes no interface that other code depends on, and it has a `## Options` section, a `## What to do` that offers alternatives, or a `## Open questions` section. Pick the recommended option. With no recommended option, and for an open question, make your own choice and give the reason. Judge the size by the chosen option. Numbered steps that are all carried out are not alternatives.
   - **Quick fix, no choice**: every other item. The test for the fit is step 1 of `sh:quick-fix`.
7. A choice stays out of the item. An open question in an item stays as it is, as the format says: the decision lives in the report and in `## Resolution`.
8. **Codex.** When you are unsure of a choice, and the value `${user_config.codex_review}` is exactly `true`, and `codex` is on `PATH`, ask Codex. Create `<scratch>/backlog-codex-<YYYYMMDD-HHMMSS>` first, with `<scratch>` the session's scratchpad directory, else `mktemp -d`, because Codex exits 0 without writing its file when the directory is missing. Write the item, the options and the question to `codex-<slug>.txt` there, and run in the background `timeout 600 codex exec --sandbox read-only -o <directory>/codex-<slug>.md - < <directory>/codex-<slug>.txt`. Any other value of the option means no Codex. Wait for every such command before step 9. Read `codex-<slug>.md`, make the choice, and judge the group again when the choice changed. When the command exits non-zero, or its file is missing or empty, make the choice yourself and say so in the report.
9. Show the report: the three groups as numbered tables with one numbering, the chosen option and its reason for each item with a choice, and below them the items of **Not now**, numbered after the last table. Then stop and wait. The answer may come later in the session, and it continues at step 10, also when the user asked only for the report at first.

The answer:

- A word that accepts, such as "бери", takes both quick-fix groups.
- Bare numbers name the items to take. Numbers after "без" name the items to leave out of both quick-fix groups.
- An answer may give another choice for an item. It becomes the chosen option of that item.
- A number of **Needs a design** or **Not now** is not taken, also with another choice, and the report says so.

The work, after the answer. Every question came before this point, and nothing is asked after it:

10. Look for peer sessions again as step 2 says, because the answer may come much later. A peer that step 2 did not find stops the action with a short report that quotes its line, because nothing is asked after the answer. The unattended mode runs no check of its own. Otherwise say in one line that the action now runs without questions to its end, and name the items.
11. Take the items in the order of step 5, up to the largest number when the user named one. An item that returns `skipped: size` does not count toward that number.
12. Before each item, run `git checkout <default branch>`, then `git status --short`. When the checkout fails or the status prints anything, stop the action as step 14 says for a dirty tree, and name the item, the error text of a failed checkout and the files.
13. Load `sh:quick-fix` with the Skill tool, and run the section `## Unattended mode` of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md` with the item's path, the full test command, the default branch, and the chosen option with its reason when the item has one. Record the line it returns.
14. After the line, whatever it says, run `git status --short`. When it prints anything, stop the action. A line that starts `stopped: tree:` stops the action in the same way, also on a clean tree, because the environment may still be built for another commit. Stay on the branch that is checked out, give the report of step 17 with the files that `git status --short` prints and the review directories that the returned lines named, and end. Run no leftovers and ask nothing: the user can run **Leftovers** directly once the tree is clean. Write nothing on a fix branch. When the tree is clean and the line does not start `stopped: tree:`, go on with the next item.

After the last item:

15. Unless the action stopped as step 14 says, run `git checkout <default branch>`. When that checkout fails, treat it as a stop on a dirty tree as step 14 says: stay on the branch that is checked out, give the report of step 17 with the error text of the failed checkout and the files that `git status --short` prints, run no leftovers and ask nothing.
16. Handle the leftovers without a question:
    1. Collect the candidates as step 1 of **Leftovers** says, from the advice of every review directory that a returned line names, and from the open blocking defects of `round-4/full.md` in the review directory of each item that returned `unmerged:` with `open defects at the cap`. When there is no candidate, go to step 17.
    2. Sort each candidate on its own:
       - **fix**: the advice of an item that returned `merged:`, when it fits one implementer task and changes no interface that other code depends on, the test of step 1 of `sh:quick-fix`;
       - **backlog**: a candidate that needs a design, an open blocking defect of `round-4/full.md`, and the advice of an item that returned `unmerged:` or `stopped:`. The last two name the branch they were found on, because their code exists only on that branch;
       - **drop**: a candidate that is probably done already or whose benefit does not repay the work.
    3. Write each **backlog** candidate with **Write** on the default branch. Before each **Write** of this step, run `git checkout <default branch>`, because an unmerged set leaves its branch checked out and **Write** commits on the branch that is checked out. A failed checkout is a stop as step 15 says.
    4. When there are **fix** candidates, run `git checkout <default branch>` and `git status --short` as step 12 says. Then load `sh:quick-fix` with the Skill tool, and run the section `## Unattended mode` of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md` with:
       - in place of an item path, the full text of each **fix** candidate, as step 6 of **Leftovers** passes it to the fix-now mode;
       - the slug `leftovers-<YYYYMMDD-HHMMSS>`, with the time at which this set starts;
       - the full test command and the default branch.
    5. After each returned line, first run the check of step 14: `git status --short`, and the test for a line that starts `stopped: tree:`. When step 14 stops the action, stay on the branch that is checked out, write nothing, and give the report of step 17, with the candidates of this set and of the sets not yet run listed as not handled, so that the user can run **Leftovers** once the tree is clean.
    6. When the set returns `skipped: size`, run one set per source review directory in the same way, each with its own time in its slug. When all **fix** candidates come from one review directory, run no second set, and write each of them as an item of its own with **Write**, as sub-step 3 says. Write each candidate of a set per directory that returns `skipped: size` too in the same way.
    7. When a set returns `unmerged:`, or `stopped:` that step 14 did not stop on, write its candidates with **Write** as one backlog item `<date>-leftovers-<YYYYMMDD-HHMMSS>.md`, with the same time as its branch, as sub-step 3 says. The item names the branch `fix/leftovers-<YYYYMMDD-HHMMSS>` and the reason of the returned line, so that step 6 of a later run finds the branch and puts the item under **Not now**.
17. Report:
    - each item merged, with its branch, the commits that `git log --oneline <base hash>..<head hash>` prints with both hashes of its returned line, the number of `round-*` directories in its review directory, the commit or the `mv` that closed the item, and the error of a `not deleted:` part of its returned line;
    - each branch left unmerged, with its reason: the items that returned `unmerged:`, the items that returned `stopped:` on a clean tree, and the branches of an earlier run that step 6 put under **Not now**;
    - each item skipped, with its reason. An item with a chosen option that returned `skipped: size` is listed as needing a design: **Fix small items** tries no second option;
    - a list of decisions: each item, its option and the reason;
    - the new failures and the base failures of each item, with the path from its returned line. An `unmerged:` line with `tests failed` and no `; tests:` part means that the comparison did not run, and the report says so;
    - the items the action did not take, with their groups, also those past the largest number;
    - each leftovers set, with its branch, whether it merged, and the commits: for a merged set, those that `git log --oneline <base hash>..<head hash>` prints with both hashes of its returned line, together with the error of a `not deleted:` part; for any other set, those that `git log --oneline <base hash>..fix/leftovers-<YYYYMMDD-HHMMSS>` prints with the base hash of its returned line;
    - the advice of the review directory of each leftovers set, as plain lines, collected as step 1 of **Leftovers** says for the advice of a code review. They are not candidates, and they start no further set;
    - each backlog item written in step 16, with its path;
    - each dropped candidate, with its reason.

    Say that nothing was pushed. No merged tree had a new failure before its fast-forward, so run no further test.

## Close by hand

Input: an item, and an outcome from the user unless the item's head already records its close. Use this action for items that close without a fix branch of `sh:quick-fix` or `sh:design`: retracted, superseded, dropped, or fixed outside those skills. Use it also for the items that **List** flags.

1. When the item is under `closed/`, say so and change nothing.
2. When its head already records its close, only move it with its references, as the format's section on closing says. Do not touch its head.
3. Otherwise ask the user for the outcome when they have not given it. Write the `Closed` line and `## Resolution`, move the file and change the references, as the format's section on closing says.
4. Commit, and report the outcome, the path under `closed/` and the branch. When the commit changes a file that is not a `.md` file, name the commit as not reviewed and list those files.

## Leftovers

The procedure that `sh:review`, `sh:quick-fix` and `sh:implement` follow at their end, and the action for "what should go into the backlog before this session ends".

Input from a skill that runs this action: the sources of the candidates, with the path of the review directory when a source is the advice of a code review; whether fix now is allowed; the skill's intent and full test command when it has them; and the worktree when the skill works in one. With a worktree, every **Write** and every git command of this action runs in it, with the backlog directory that the format gives for a git worktree, and step 6 passes the worktree to the fix-now mode. Run directly, the source is the session, and there is no intent and no test command. Fix now is then allowed only when the branch that is checked out is not the default branch. The default branch is the output of `git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. When that command fails, take the branch name after `ref: refs/heads/` on the line that ends in `HEAD` in the output of `timeout 30 git ls-remote --symref origin HEAD`. The time limit keeps a hung network from blocking the skill. When that fails too (no remote `origin`, no network, or no such line), fix now is not allowed.

1. Collect the candidates: work that remains to be done, a problem that was not fixed, a question that was not answered. A skill that runs this action names its sources. Run directly, the source is the session.
   - The advice of a code review is the `## Advice` section of every findings file in the review directory. Read each section from the `## Advice` line to the next line that starts with `## `, never the whole file:

     ```
     awk 'FNR==1{f=0} /^## Advice/{f=1; print "== " FILENAME; next} /^## /{f=0} f' <review directory>/round-*/*.md
     ```

     Turn each remark into one candidate line, merge remarks that repeat across files, and skip `None.`. No fixer reports which advice it applied, so a candidate may already be done.
   - A rejected finding is not a candidate, because it is wrong. An accepted deviation is not a candidate, because it is done. The part of a backlog item that a branch did not cover is not a candidate either: it stays in the open item, under its `Partly done` line.
2. When there are no candidates, say so in one line and ask nothing. The action ends here, and the skill that ran it goes on with its next step.
3. Show all candidates as one numbered list in plain text, one line each: the candidate, a proposal, and the reason for the proposal in one clause. The proposal is `fix now`, `backlog` with its priority (`high`, `normal` or `low`), or `drop`. Do not use `AskUserQuestion`: the user answers in text.
   - A question about the candidates, in this list or later in the session, names the content of each candidate it covers next to its number, never the number alone, because the user sees a question without the list that came before it. A later question whose options cannot name the content of every candidate they cover is asked as a plain-text list.
   - When fix now is allowed, only the advice of a code review and, in a direct run, the candidates from the session may be fixed now. Propose `fix now` only for such a candidate. Mark "backlog only" each other candidate: an open blocking defect of a review that stopped at its cap, and a requirement of a spec's `## Deferred` section. Propose `backlog` or `drop` for it.
   - When fix now is not allowed, every candidate is backlog only. Show no marks, and propose `backlog` or `drop` for every candidate.
   - Propose `drop` for a candidate that is probably done already or whose benefit does not repay the work, and say which in the reason.
   - Below the list, show the answer forms. A short answer that accepts the list, such as "ok", accepts every proposal, and so does an answer that hands the choice to you, such as "decide yourself". An answer by sets names the candidates: `backlog: 1, 3; fix now: 2` when fix now is allowed, and `backlog: 1, 3` when it is not. A candidate that such an answer does not name is dropped. When fix now is allowed, say that a number named in both sets counts as fix now.
4. Sort the answer into the backlog set, the fix-now set and the dropped candidates.
   - An answer that accepts the list or hands the choice to you puts each candidate into the set of its proposal.
   - An answer by sets puts the named candidates into their sets. A candidate that it does not name is dropped. An answer with one bare set of numbers names the backlog set. A number named in both sets belongs to the fix-now set. A number that is backlog only belongs to the backlog set, also when the user named it to fix now; the report says so.
   - A candidate in the backlog set has the priority of its proposal. When its proposal was not `backlog`, **Write** proposes the priority.
5. Write each item of the backlog set with **Write**, and report their paths and the branch. Write nothing for the dropped candidates, and name them in one line of the report with their numbers and titles. Leave that line out when none is dropped.
6. When the fix-now set is empty, the action ends here, and the skill that ran it goes on with its next step. Otherwise load `sh:quick-fix` with the Skill tool, and run the section `## Fix-now mode` of `${CLAUDE_PLUGIN_ROOT}/skills/quick-fix/SKILL.md`. This step is the only place that starts a fix-now run. Pass:
   - the full text of each item of the fix-now set: for the advice of a code review, the whole remark from the `## Advice` section of its findings file, not the one-line candidate; for a candidate from the session, the candidate as the session states it, with its evidence;
   - the intent you were given, or none in a direct run;
   - the test command you were given, or none;
   - the worktree you were given, when there is one.
7. When the run returns `stopped: size: <reason>`, show the user the reason and offer to write the items of the fix-now set with **Write**. Write the ones they name. Return the result of the run to the skill that ran this action: `done`, `stopped: size: <reason>` or `stopped: <reason>`.
