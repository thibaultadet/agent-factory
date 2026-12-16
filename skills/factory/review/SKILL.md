---
name: review
description: "Runs the factory's specialist reviewers (the `factory:*` agents of the cloud routine) on the current branch's commits, against its parent and issue, and reports their findings. Use when the user wants the factory review, or the same review as the cloud, on a local branch. For a generic review since any commit or tag, use `/code-review`; for uncommitted changes, `engineering:review-changes`."
allowed-tools: Bash, Read, Agent
---

Review the current branch with the reviewers `factory:implement-issue` uses. One pass, **report only**: files, commits and GitHub stay as they are, and the findings go to the user.

## 1. Scope

- **Parent**: the branch the user names, else `main`. `git fetch origin refs/heads/<parent>` fails → stop and report git's error: the reviewers diff against `origin/<parent>`.
- **Diff**: `git diff --name-only origin/<parent>...HEAD`. Empty → stop: there is nothing to review.
- **Uncommitted changes**: `git status --porcelain` lists any → keep the list for the brief and the report.
- **Issue**: the number the user gives, else the one the branch name holds, else the one the messages of `git log origin/<parent>..HEAD` name. Check a candidate with `gh api repos/{owner}/{repo}/issues/<n> --jq '{title, is_pr: has("pull_request")}'`: a pull request or a 404 is no issue. Several left → ask the user which one. A number the user gave that fails the check → stop and say so.

Done when the parent, the changed paths and the issue (or its absence) are known, or you stopped.

## 2. Route

Read `${CLAUDE_PLUGIN_ROOT}/reviewers/routing.md` and apply it to the changed paths. Without an issue, drop `spec` and `mockup`: both check the branch against it.

Done when each of the seven reviewers is either routed or **not run** with its reason: trigger not matched, no § Reviewer triggers, no issue, or agent missing from your agent list.

## 3. Dispatch

Dispatch the routed reviewers **in parallel**, all in one message, each as `subagent_type: factory:<reviewer>`. Leave `model` and `effort` out: each reviewer's frontmatter sets them. The brief:

« Do only this task. Review issue #<n>, this branch against `<parent>`. Return your findings. »

- No issue → « Do only this task. Review this branch against `<parent>`. It has no issue: review the diff without a spec. Return your findings. »
- Uncommitted changes → append « These files have uncommitted changes, outside this review: <list>. Read their committed version with `git show HEAD:<path>`. »

Done when every dispatched reviewer returned. One that failed, or returned a `skipped` line, counts as not run, with that reason.

## 4. Report

Open with the parent, the issue (number and title, or none) and, when there are some, a warning that the uncommitted changes were not reviewed, naming the files. Then:

1. **Certain**: the `(certain)` findings, grouped by reviewer.
2. **To confirm**: the `(to confirm)` findings, grouped by reviewer.
3. Every `MOCKUP UNRENDERED` line, and any other note a reviewer returned (missing evidence, a manual check).
4. **Nothing to report**: the reviewers that ran and found nothing.
5. **Not run**: each reviewer that did not run, with its reason.

Copy each finding line as the reviewer wrote it, in its order (worst first). Leave out an empty section.

Done when each of the seven reviewers appears in the report and every line they returned is in it.
