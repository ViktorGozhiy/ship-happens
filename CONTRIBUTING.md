# Contributing

Open an issue before a larger change. Before you open a pull request, run the structure check:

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
- The skills, the agents and the files in `docs/` still hold the text the specs rely on. The lists are `REQUIRED_TEXT` and `REQUIRED_COUNTS` in the script. `REQUIRED_TEXT` holds strings that must stand in a file, and `REQUIRED_COUNTS` holds strings that must stand on exactly the given number of lines of a file. It holds, for example, `git merge --ff-only fix/<slug>` and the `Fix small items` trigger, which must also stand in the `description` of the `sh:backlog` skill.

The script exits 0 only when all of that passes, and prints a `FAIL:` line for each problem.
