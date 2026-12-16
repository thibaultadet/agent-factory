---
name: push-pr
description: Cleans the branch's commits, checks the pre-review points, pushes it and opens (or updates) a GitHub PR with a body per the pr skill. Use when the user wants to open a PR or submit their work for review.
allowed-tools: Bash, Skill
---

Turn the current branch into a reviewable PR: a clean history, pushed, with a body written per the `mattpocock-skills:pr` skill.

## 1. Gather context

- `git status`: the working tree must be clean. If it is dirty, stop and ask.
- `git branch --show-current`, `git log main..HEAD --oneline`, `git diff main...HEAD --stat`.
- `git rev-parse --abbrev-ref @{u}` succeeds → the branch is already pushed.
- `gh pr view --json number,url,isDraft` succeeds → a PR already exists; steps 4 and 5 update it.

Done when you know the commits, the changed files, whether the branch is on the remote, and whether a PR exists.

## 1b. Verify a user-visible change

Only when the diff holds a **user-visible change** as `docs/agents/factory.md` § Verification defines it. Lint and tests passing do not show the screen works: run that section's skill on each flow the diff touches, before any history rewrite or push. Its proof (screenshot, report path) goes in Evidence (step 4). The launch fails → Evidence carries `UNVERIFIED: <launch command> failed`, and you tell the user.

Done when every touched flow has its proof or its `UNVERIFIED` line.

## 2. Check the pre-review points

Only when a PR exists. The **pre-review** is its latest comment whose body starts with `<!-- pre-review -->`:
```sh
gh api repos/{owner}/{repo}/issues/<n>/comments --paginate \
  --jq '[.[] | select(.body | startswith("<!-- pre-review -->"))] | last | .body'
```
No such comment → skip to step 3.

Each numbered point gets a verdict, from the code as it is now: ✅ addressed (name the commit or `file:line`) · 🔴 still open · ⚪ false positive (say why). Keep the pre-review's numbering and wording: every point stays listed, whatever its verdict. The comment itself stays as the reviewing agent wrote it; the verdicts go in the PR body (step 4).

Show the table to the user. Any 🔴 → ask whether to fix it first or push as is.

Done when every point has a verdict backed by code you read, and the user has decided on the 🔴 ones.

## 3. Clean the commits

Target: each commit is one logical change, and its message follows the repo's convention (read it from `git log main --oneline -20`, e.g. `type(scope): summary`). WIP, `fixup`, typo and "address review" commits fold into the commit they fix.

First, the **comment pass**: commits made after the last review reach the PR unchecked. List every comment the branch adds with the added-comments command of `docs/agents/factory.md` § Coding standards, `{base}` = `main` (none named → `factory-added-comments main`).
Hold each one against the comment rule of the coding standards doc `docs/agents/factory.md` § Coding standards names. One that restates the code, a commit message or a ticket, or heads a module, class or method, goes: delete it, or rename the code it explains. Fold each removal into the commit that added the comment (`git log -S '<text>'`), within the history rewrite below.

- History already meets the target → skip to step 4.
- Otherwise propose the target history (one line per commit: message + files) and wait for the user's go. If the branch is already pushed, say the push will need `--force-with-lease`.
- Rewrite it:
  ```sh
  before=$(git rev-parse HEAD)
  base=$(git merge-base main HEAD)
  git reset --soft $base
  git restore --staged .
  # per target commit, in order:
  git add <files> && git commit -m "<message>"
  ```
  A file shared by two target commits forces them into one; merge them rather than split the file.
- Verify: `git diff $before HEAD` is empty, and `git rev-list --count $base..HEAD` equals the number of target commits. The count guards the parent: a tree committed on a newer `main` matches `$before` yet reverts every merge since `$base`. Either check fails → `git reset --hard $before` and report.

Done when the history matches the target the user approved, sits on `$base`, and the tree is identical to `$before`.

## 4. Write the PR

The **linked issue** is the one the branch or commits name (e.g. `issue/<n>`, `#<n>`).

- **Title**: `#<n> ` first when there is a linked issue, then under 70 chars, imperative, in English.
- **Body**: call the Skill tool with `mattpocock-skills:pr` and follow it, in English. Evidence is what actually ran in this session or can run now (tests, command output, screenshots); with none, the Evidence section says so. Screenshots reach the body as images a reviewer can open: publish them with the publish-evidence command of `docs/agents/factory.md` § Verification and paste the Markdown it writes. A local path is not evidence. Add `Closes #<n>` for the linked issue. With a pre-review, add a `## Pre-review` section: every point, numbered as in the comment, with its step-2 verdict. End with:
  ```
  🤖 Generated with [Claude Code](https://claude.com/claude-code)
  ```
- PR exists → carry over its `## Issues` section verbatim (`gh pr view --json body`); `take-over-pr` reads it.
- Write the body to a file (`mktemp`), so Mermaid and code blocks reach GitHub intact.

Done when the title and the body file exist.

## 5. Push and open

- `git push -u origin HEAD`, or `git push --force-with-lease` when step 3 rewrote a pushed branch.
- No PR yet → `gh pr create --title "<title>" --body-file <body file>`.
- PR exists → `gh pr edit <n> --title "<title>" --body-file <body file>`.

Done when `gh` returns the PR URL. Give it to the user.
