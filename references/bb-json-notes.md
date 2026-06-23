# bb --json field paths (confirmed against PR 1721 in sam_nrds/nrds_mvp2 on 2026-06-22)

`bb pr comments list <id> --json` returns: **wrapped under `.comments`** (not a bare array)

Top-level wrapper keys: `workspace`, `repoSlug`, `pullRequestId`, `count`, `comments`

## Per comment object (`.comments[]`)

- id: `.id` (integer, e.g. `775221151`)
- body: `.content.raw` (string; `.content.markup` is always `"markdown"`; `.content.html` is rendered HTML)
- author display name: `.user.display_name`
- author account id: `.user.account_id`
- created: `.created_on` (ISO 8601 string, e.g. `"2026-03-29T17:07:46.892622+00:00"`)
- updated: `.updated_on`
- deleted flag: `.deleted` (boolean; `true` = deleted; when deleted, `.content.raw` is `""`)
- pending flag: `.pending` (boolean; `false` for published comments)
- inline (present only on inline comments — key absent on general PR comments):
  - file: `.inline.path` (e.g. `"kilo/views.py"`)
  - to-line (new-file line number): `.inline.to` (integer or null)
  - from-line (old-file line number): `.inline.from` (integer or null)
  - `.inline.start_from` and `.inline.start_to` also present (for range anchors; observed as `null` in all inspected comments)
- resolved indicator: **NOT present** — the `bb` CLI does NOT include a `resolution` field in `bb pr comments list --json` output. The key is entirely absent from the comment object. There is no way to distinguish resolved vs. unresolved from this output alone.
- reply parent: `.parent.id` (integer; key is absent when the comment is a top-level comment, not a reply)

## Complete key set observed (union across all comments in PRs 1721, 1823, 1541, 1471)

```
content, created_on, deleted, id, inline, links, parent, pending, pullrequest, type, updated_on, user
```

`resolution` was **never observed** in any comment across all inspected PRs. This was checked across both OPEN PRs (1721 with 9 comments, 1471 with 4 comments, 1541 with 3 comments) and a MERGED PR (1823 with 7 comments).

## Observations summary

- PRs inspected: 1721 (9 comments, 8 inline, 7 with `.parent`, 0 resolved), 1823 (7 comments, 6 inline, 4 with `.parent`), 1541 (3 comments, 2 inline), 1471 (4 comments, 1 deleted with `.deleted=true`)
- Inline comments confirmed: yes (`.inline` object present)
- Reply thread confirmed: yes (`.parent.id` links to parent comment id)
- Resolved comments: could NOT observe — `.resolution` field does not appear at all in `bb` CLI output (it exists in the raw Bitbucket REST API v2.0 but `bb` does not surface it)
- Deleted comments confirmed: yes (`.deleted=true`; body is empty string `""`)
- `from` line is `null` in all observed inline comments (all pointed at the new file's added lines only)

## Gotcha: never pipe `bb … --json | jq`

`bb pr comments list <id> --json | jq …` fails **deterministically** with
`jq: parse error: Unfinished string at EOF` — bb truncates its piped stdout on
exit (bun/Node flushes pipes asynchronously, and the process exits before the
tail is written). Confirmed reproducible on PR 1721 (3/3 tries failed).

Both of these work reliably (3/3):
- in-process embedded jq: `bb pr comments list <id> --json --jq '.comments | length'`
- redirect to a file, then read it: `bb pr comments list <id> --json > /tmp/c.json`

File redirects flush synchronously, so they are NOT affected — only pipes are.

## `bb pr list --json` structure

Wraps PRs under `.pullRequests[]` (not `.values`).
- PR id: `.id`
- Source branch: `.source.branch.name`
- Comment count: `.comment_count` (integer)
- State: `.state` (e.g. `"OPEN"`, `"MERGED"`)
- Author: `.author.display_name`
- PR title: `.title`
- Description: `.description`
