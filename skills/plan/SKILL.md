---
name: plan
description: Use when a design spec has been approved and needs an implementation plan.
---

# Plan

Turn an approved spec into a short implementation plan with `sh:plan-writer`, then hand the plan to `sh:implement`. You read no code and you do not write the plan. Pass absolute paths to agents.

## Input

The path of an approved spec.

## Steps

1. Work out the plan path. It is the plans directory plus the spec's file name without a `-design` suffix. The plans directory is, in this order: the `plans/` subdirectory of a directory that the project's `CLAUDE.md` names for specs and plans together; the directory it names for plans alone; the `plans/` directory next to the spec's directory when that directory is named `specs`; `docs/plans/`. For `docs/specs/2026-10-05-skill-set-design.md` the plan path is `docs/plans/2026-10-05-skill-set.md`. When the plan path and the spec path name the same file, stop and tell the user.
2. Dispatch `sh:plan-writer` with `spec`, `plan` and `format`. Use `${CLAUDE_PLUGIN_ROOT}/skills/plan/plan-format.md` as `format`. It returns `PLAN: <plan path>; TASKS: <n>`. When it ends with an error or returns neither that line nor one starting with `blocked: `, dispatch it once more. When that fails too, stop and report to the user.
3. When it returns a line starting with `blocked: `, no plan was written. There are two cases.
   - A line that starts with `blocked: the spec needs` is the size check: the spec needs more than 12 tasks. Never settle it from the dialogue. Stop and ask the user where to split, and show them the split point the plan-writer proposed. Move the requirements after the split point they chose from the spec body into the `## Deferred` section of the spec, which you add at the end of the spec when it has none, commit the spec, and dispatch `sh:plan-writer` again. A later spec, or a later amendment of this spec, brings the deferred requirements back into a body.
   - Any other line starting with `blocked: ` means the spec contradicts itself or the code, or cannot be built. Settle the point from your dialogue with the user when the dialogue answers it. Otherwise stop and ask the user. Once the point is settled, record the answer in the spec, commit the spec, and dispatch `sh:plan-writer` again.

   When `git check-ignore -q <spec path>` exits 0, skip the commit of the spec and say so in your report. This applies to both cases.
4. Commit the plan. When `git check-ignore -q <plan path>` exits 0, skip the commit and say so in your report.
5. Read the plan once and check two things.
   - The plan contradicts no decision taken with the user. When it does, stop and ask the user.
   - Each requirement of the spec is named by a `**Spec:**` line of a task or by an item of the plan's `## Finishing (main session)` section. Check the requirements in every section of the spec except `## Goal`, `## Why`, the section of the decisions the user made, the section of the decisions made in the design session, `## Out of scope`, `## Left to the implementer`, `## Known trade-offs`, `## Verification` and `## Deferred`. The checked sections are named by exclusion, because specs differ in their headings: some have `## Design`, others `## Changes`, `## Repository changes` or a section with the rule for the tests. A section heading on a `**Spec:**` line names every requirement under it.

   When a requirement is uncovered, dispatch `sh:plan-writer` once more with `spec`, `plan`, `format` and `uncovered`, the list of the uncovered requirements. Its returns go through steps 2 and 3 as those of the first dispatch, so a plan that now needs more than 12 tasks reaches the size check. Commit the plan as step 4 says, and read it again as this step says. When a requirement is still uncovered, stop and ask the user.
6. Call `sh:implement` with the plan path.

## Report

Return the plan path, the number of tasks, the requirements that were uncovered in the first plan, and any decision you took from the dialogue in step 3.
