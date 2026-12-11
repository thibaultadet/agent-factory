---
name: diagram
description: Explains a technical subject or a code change as an Archify diagram: an interactive HTML it opens, or with `--target github` static SVGs for a PR. Use when the user asks for "un schéma", a diagram, a visual of a flow, an architecture or a diff, or when another skill (catch-up, implement-issue) picks the diagram format.
metadata:
  credits:
    article: "Quatre façons d'expliquer un harnais"
    author: Taha K
    url: "https://tahak.me/posts/quatre-facons-expliquer-un-harnais/"
    renderer: "Archify (tt-a1i/archify, Apache-2.0)"
---

# Explain — Archify diagram

This skill decides **what** to draw; Archify draws it. `$ARCHIFY` is the first of these that exists: `$ARCHIFY_BIN`, `~/.claude/skills/archify/bin/archify.mjs`, `~/.agents/skills/archify/bin/archify.mjs`. Its root is two folders up. None exists → say Archify is missing (`npx -y skills add tt-a1i/archify --skill archify --global --copy --yes`) and stop; on the github target, end with `NO VIEW: archify missing`.

Schemas, examples, layout and gate repair come from Archify itself: once a view is picked, read `<root>/SKILL.md`, plus `<root>/references/pr-review.md` when the subject is a diff.

## Targets

| | **local** (default: catch-up, a user request) | **github** (`--target github`: the factory) |
|---|---|---|
| Subject | anything, or a diff | a diff, `<base>...<head>` |
| Language | the user's (`meta.locale`) | English |
| Gates | `finalize` | `pr validate`, `pr build` |
| Delivers | one HTML, opened | static SVGs (light and dark) and a pack receipt, nothing opened |

Both work in a **temp dir** outside the checkout: `work=$(mktemp -d "${TMPDIR:-/tmp}/explain-diagram.XXXXXX")`. Run every Archify command from `$work` with `--repo-root <repo>`, so every candidate, `meta.output` and `.archify/` folder lands there, never in the repo.

## Pick the view

On the github target, a change gets **no view** when it is any of:

- small: under ~30 changed lines (added plus removed) of production code, tests excluded, and the PR body (or, before the PR exists, the issue) already states the rule;
- dependencies only;
- copy only.

It then ends with `NO VIEW: <reason>`, one sentence with its numbers (`NO VIEW: 14 production lines, the issue states the rule`), and stops. Locally the user asked for the diagram: always draw it.

Otherwise test the change against the rows in order; the first match is the **main** view. Add at most two more views, each `"collapsed": true`, when one branch of the change needs its own view to stay at 5–8 nodes.

| Change shape | Archify type |
|---|---|
| New user-facing feature (≥1 actor + the system) | flow: `workflow` (`schema_version: 2`), one lane per actor |
| Statuses, a state machine, delays | `lifecycle` |
| Precise technical exchange (auth, external API, retries) | `sequence` |
| Migration with ≥2 tables or a new relation | `erd` |
| Refactor moving responsibility (behaviour change, or large) | `architecture`, classes as components, change marks |
| Changed business rule (priority, condition) | decision tree: `workflow` with decision nodes |

## Reading conventions

- **Size**: 5–8 nodes. A `sequence`: ≤6 participants, ≤10 messages. A `workflow` fits GitHub's column at ≤6 columns with `"width": 160` on every node; labels short enough that the change badge stays clear of them.
- **Numbered steps**: each node is one step, and the reader follows the numbers.
  - The `label` says what happens in business terms and starts with its number: `4 · Refuses with a reason`. Archify draws no `step` field: the number lives in the label.
  - The `sublabel` names one class, short enough to fit (`Approve#reject`, not the full namespace). In a `sequence`, the class goes in the participant's `sublabel` and the number in the message `label`. An external system keeps its role as `sublabel` and cites no source.
  - `meta.subtitle` says how to read the view, though Archify's defaults leave it out: `Follow 1 → 6; the badges mark what this PR changes.`
- **Edges**: flows only, each labelled with a verb or its payload (`POST /reports`, `enqueue`, `returns the PDF`). One reading direction: left to right for a request, top to bottom for a lifecycle.
- **Terms**: the code's own domain terms: class names, the code-side terms of `GLOSSARY.md` when the project has one.
- **Diff**: `change` marks (`added`, `modified`, `removed`) with one hop of unchanged context. A non-obvious rule (a lock, an error path, a delay) gets a short `explanation`.
- **Citations**: `sources` on every primary node, or every participant of a `sequence` (messages take none), pinned by `meta.repository` (`url`, `revision` = `headSha`, plus `base_revision` = `baseSha` for a diff). Archify checks each one against the pinned commit: a failing citation is fixed, never dropped.
- **Reference examples**, read the one matching the main view before writing it: [`examples/flow.workflow.json`](examples/flow.workflow.json) (a feature flow: two actors and the system, change-marked) and [`examples/sequence.sequence.json`](examples/sequence.sequence.json) (a sign-in exchange with PKCE, one change per message). Their facts are fictional: copy the shape, never the content.

## Local

1. **Pin the subject.** A diff: `git merge-base <base> <head>`, then `git diff --find-renames <merge-base> <head>`. Read the code each node stands for: behaviour comes from the code, not from a name.
2. **Pick the view** (§ Pick the view).
3. **Write** `$work/candidate.json`, in the user's language.
4. **Finalize**: `node "$ARCHIFY" finalize <type> candidate.json <slug>.html --repo-root <repo> --quality showcase --json`, repaired per Archify's SKILL.md until it passes. When only `browser-check` fails for want of a browser, run `deliver` then `check --require-provenance` instead, and say the view was not checked in a browser.
5. `open "$work/<slug>.html"`. In chat: one line with the path, then at most 3 bullets on what to look at first.

Done when the HTML is open and its gates passed.

## GitHub

The caller names `<base>` and `<head>` (the factory: `origin/<parent>` and `HEAD`).

1. **Pin the diff**: `node "$ARCHIFY" pr preflight --repo-root <repo> --base <base> --head <head> --init "$work/pack" --json`. It pins `baseSha` (the merge-base) and `headSha` in the manifest `$work/pack/pr-pack.json`; its `files[]` give each path's `category` (`code`, `test`…) and line counts. Read the hunks: `git diff --find-renames <baseSha> <headSha>`.
2. **Pick the view** (§ Pick the view), the no-view test included.
3. **Write** each view in English into `$work/pack/<id>.<type>.json` (its `meta.output` is only a name: `<id>.html`). Then fill the manifest: `title`, a one-sentence `summary`, `repository` (`owner/name`), `"nodeBadges": "compact"` (the labelled badge covers short labels), and `views[]` (`id`, `title`, `type`, `caption`, `input` relative to the manifest), the main view first and the others `"collapsed": true`. No `story`: GitHub gets static images.
4. **Build**: `node "$ARCHIFY" pr validate pack/pr-pack.json --repo-root <repo> --json`, then `node "$ARCHIFY" pr build pack/pr-pack.json --out-dir out --repo-root <repo> --platform github --no-html --json`. Repair each diagnostic as Archify's references say; a layout diagnostic (`*-overflow`, `*-readability`, a route conflict) usually yields to a shorter label, a narrower node or an automatic route. Five failed builds → `NO VIEW: <last diagnostic code>`.
5. **Look**: render the light SVG to PNG (`rsvg-convert -w 1800`, else `qlmanage -t -s 1800`) and read it. A badge over a label, crossed text or a cut legend is a repair: back to step 4. No converter → skip, and say the view was not looked at.
6. **Report**, as the last lines: `ARCHIFY: <$ARCHIFY>`, `RECEIPT: $work/out/pr-pack.receipt.json`, then one `SVG: <path>` per image the receipt lists.

Done when the report ends in `ARCHIFY:`, `RECEIPT:` and `SVG:` lines, or in one `NO VIEW:` line.
