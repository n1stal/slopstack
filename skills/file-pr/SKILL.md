---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists. Review the
diff against the base branch (usually `origin/main`) to make sure its contents
match the goal.

**Title:** follow the repository's conventions. Say who benefits and what
improves.

BAD

> ❌ perf(server): negotiate permessage-deflate on the websocket

GOOD

> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

**Description:** 2-3 sentences. Say what was wrong, what is better now, and how
you checked it. Name a real risk if there is one. No tables, no
implementation inventory, no collapsed details. Add screenshots only if the
user asks or the repository requires them. If the repository has its own PR
template or rules, follow those instead.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Now your preferences always apply. Checked by starting threads from the sidebar and with cmd+n.

End with `Created with <model> in <harness>.`, using the model name the harness
reports. If it does not report one, name only the harness.

Check the title and description for secrets and private details. Open a real PR
rather than a draft. If `gh pr create` fails because the GraphQL rate limit is
used up, use REST:
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`.

If the user also asked to babysit it, continue with `babysit-pr`. Do not post a
follow-up comment unless it serves the user's request. When one is needed, use
`leaving-pr-comments`.
