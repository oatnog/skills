---
name: pr-review
description: Use when reviewing a Bitbucket Cloud pull request, reading PR review comments, or addressing review feedback on a Bitbucket PR. Reads PR context and comments via the bb CLI, produces a token-light context brief grouped by file and thread, then helps address actionable feedback.
---

# Bitbucket PR Review

Read a Bitbucket Cloud PR and its review comments, summarize them tightly, then
address the actionable feedback. Wraps the `bb` CLI (gildas/bitbucket-cli) — it
reuses bb's existing authentication and never handles credentials.

`bb` infers the workspace/repo from the **current directory's git remote**, so
run these commands from inside the repo checkout for the PR.

**JSON filtering:** prefer bb's embedded `--jq '<expr>'` (runs in-process) or
redirect `--json` output to a file and read that. Do NOT pipe
`bb … --json | jq` — bb truncates piped stdout on exit (a bun/Node
flush-on-exit bug), which produces `Unfinished string at EOF` parse errors.

## Step 0 — Preflight

Confirm `bb` is installed and authenticated by making one trivial authenticated
call from inside the repo:

```bash
if ! command -v bb >/dev/null; then
  echo "bb not installed"
elif ! bb pr list --limit 1 --json >/dev/null 2>&1; then
  echo "bb unavailable here (not authenticated, or not inside the Bitbucket repo checkout)"
fi
```

If `bb` is missing, tell the user to install it
(https://github.com/gildas/bitbucket-cli). If the probe fails, check you are in
the right repo directory; if it still fails, tell them to run `bb auth login`.
Never handle credentials yourself.

## Step 1 — Identify the PR

If the user gave a PR id, use it. Otherwise infer from the current branch:

```bash
branch=$(git rev-parse --abbrev-ref HEAD)
bb pr list --json --jq ".pullRequests[] | select(.source.branch.name==\"$branch\") | .id"
```

- Exactly one id → use it.
- Zero or multiple → do not guess. List the candidates with their titles and ask
  the user which PR:

  ```bash
  bb pr list --json --jq ".pullRequests[] | select(.source.branch.name==\"$branch\") | {id, title, state}"
  ```

## Step 2 — Narrow context first (cheap before expensive)

```bash
bb pr view <id> --json        # intent, author, state (+ reviewers/approvals if present)
bb pr diff <id> --stat        # changed-file map + churn
bb pr diff <id> --name-only   # bare file list
```

Do NOT pull the full diff yet. Build a model: what is this PR for, and which
files does it touch?

## Step 3 — Read comments

```bash
# Capture to a file (then read it), or filter in-process with --jq. Never `| jq`.
bb pr comments list <id> --json --limit 100 > /tmp/pr-comments.json
bb pr comments list <id> --json --limit 100 --jq '.count'   # e.g. check the total
```

The output is an object: `.count` is the true total and comments are in
`.comments[]`. `--limit 100` caps what is returned — if
`(.comments | length) < .count`, re-fetch with a higher `--limit` so you don't
silently miss comments. Per comment:
- body: `.content.raw`
- author: `.user.display_name`
- created: `.created_on`
- inline location (present only on inline comments): `.inline.path`, with
  `.inline.to` / `.inline.from` line numbers
- reply parent: `.parent.id` (absent on top-level comments)
- deleted flag: `.deleted`

Organize them:
- Skip comments where `.deleted == true` (they have empty bodies).
- Split **inline** comments (have `.inline`) from **general** ones (no `.inline`).
- Thread replies under their parent via `.parent.id`.

**Resolution status:** `bb` does NOT expose whether a comment thread is resolved
(the field is absent from `bb pr comments list` and `bb pr activity`). Do not
claim resolved/unresolved. Present every non-deleted comment, threaded, and let
the reader judge from the thread whether it looks addressed.

## Step 4 — Context brief (the milestone)

Produce a tight summary:
- **Intent** — 1–2 lines on what the PR does (from `bb pr view`).
- **Files** — the changed-file map from `--stat`.
- **Comments** — inline comments grouped by file → line, general comments in
  their own section, with replies threaded under their parent.

Pull a specific diff hunk only for the comment under discussion, lazily — read
the file at that path/line, or:

```bash
bb pr diff <id> --color never | sed -n '<start>,<end>p'
```

Stay token-light: never dump the whole diff or every comment body unless asked.

## Step 5 — Address feedback

Decide with the user which comments are actionable (since bb cannot tell you which
are already resolved, confirm rather than assume).

**Response discipline** — evaluate each comment critically; do not blind-implement:
- **If the `superpowers:receiving-code-review` skill is available, invoke it now**
  for the full discipline.
- **If it is not available, apply this inlined short form:**
  - Treat each comment as a *proposal*, not an order.
  - Verify the claim against the actual code before acting.
  - When a suggestion is wrong or makes things worse, say so (in the brief, for
    the user) instead of complying performatively.

Then make the code changes. Posting reply comments (`bb pr comments add`) is out
of scope for this skill.
