# Routing

Which reviewers a diff gets, from the paths it changes. `factory:implement-issue` (§ 3) and `factory:review` read it.

- `spec`, `bugs` and `standards` always run.
- `mockup`, `data`, `security` and `perf` are **conditional**: each runs when the diff matches its row of `docs/agents/factory.md` § Reviewer triggers. No such section → no conditional reviewer runs.
