# Plan format

An implementation plan is one Markdown file. It splits the work of a spec into tasks, and for each task it names the files, the requirements of the spec that the task delivers, and the behaviour the task makes true. The implementer reads the whole plan and the whole spec, and writes the tests and the code of each task in the real tree, in the order of the tasks.

## Header

The header comes first and holds:

- the goal, in one or two sentences;
- the path of the spec;
- the constraints that apply to every task, such as rules from the project's `CLAUDE.md`, the commit message style, and files that must not change;
- the project's full test command, written out in full;
- the interfaces that more than one task uses, with names and types.

The header holds no branch name, because `sh:implement` derives the branch from the plan's file name.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns. If the codebase uses large files, don't unilaterally restructure - but if a file you're modifying has grown unwieldy, including a split in the plan is reasonable.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Task Right-Sizing

A task is the smallest unit that carries its own test cycle. When drawing task boundaries: fold setup, configuration, scaffolding, and documentation steps into the task whose deliverable needs them; split only where each part leaves the tests green on its own. Each task ends with an independently testable deliverable. Order the tasks so that each one needs only the tasks before it.

## No code

The plan carries no production code and no test code. The implementer writes both in the real tree, test first, and runs the tests there. A fenced block is allowed only for a command that a task must run, such as a measurement, and for a signature of an interface in the header.

## Task Structure

Each task has its own section in this form:

````markdown
### Task <n>: <title>

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py`
- Test: `tests/exact/path/to/test_file.py`

**Spec:** <the requirements of the spec that the task delivers, by section heading or a short quotation>

**Behaviour:** <what the task makes true, including each error case that the spec names for it>

Decided in plan: <a choice the spec left open, when the task has one>

- [ ] Task <n> done
````

- `**Files:**` lists every file the task creates or changes. It also lists each test or fixture file that uses a name the spec removes, renames or changes the signature of, in the task that makes that change.
- `**Spec:**` names the requirements of the spec that the task delivers, by section heading or by a short quotation. A section heading names every requirement under it, so name a heading only when the task delivers the whole section.
- `**Behaviour:**` states what is true after the task, in terms a test can check, including each error case that the spec names for the task. A task whose deliverable is a document states what the document must contain, and the implementer writes its text.
- A task has no steps. The implementer decides the steps.
- The line `- [ ] Task <n> done` is the last line of the section and the only checkbox of the task. An unchecked task is one whose `- [ ] Task <n> done` line is unticked.

## Size Check

A plan has at most 12 tasks. Count the tasks before you write the plan. When the spec needs more, write no plan, and return `blocked: the spec needs <n> tasks; split point: <after which requirement the code is working and tested>`. The user chooses where to split. The requirements after the split point move out of the spec body into a `## Deferred` section of the spec, and the plan covers what remains in the body. A requirement under `## Deferred` is not a requirement of the plan.

## Deliverable names

Never name a file `report.md`, `findings.md` or `summary.md`. Name a document deliverable by its subject, for example `attempt-cost.md`.

## Open choices

When the spec leaves a choice open, make the choice in the plan. Start the line that states it with `Decided in plan:`, so that a reviewer can find every choice the spec did not make.

## Another host

A task changes only the working tree and the local test environment. It may run commands on another host that only read, such as reading a journal for a measurement.

A command changes state on another host when it changes anything outside the working tree and the local test environment: an `ssh` command that writes, moves, restarts or checks out; `kubectl apply`; `terraform apply`; creating a release; a request that changes a production API; a migration of a remote database. `git push` and the creation of a pull request are not covered by this definition: they run when the user chose a push or "open a pull request" in the final question of the implementation run.

Each command that changes state on another host goes into `## Finishing (main session)`, and no task runs it. A measurement that needs the changed code deployed goes there too, together with the deploy.

## Finishing

The last section is `## Finishing (main session)`. It lists the branch review, the full test run, the push, the pull request, and the steps that change state on another host, including a measurement that needs the changed code deployed. The implementer never runs this section. The push and the pull request happen only if the user chooses them in the final question of the implementation run. The steps that change state on another host run only after the user answered "merge" to that question, after the merge is done, and after a separate question that lists those steps and that the user answers yes.

Implementers add a section `## Notes for the next implementer` directly before `## Finishing (main session)`, with their notes for the implementer of the next tasks. `sh:plan-writer` does not write that section. `## Finishing (main session)` stays the last section.
