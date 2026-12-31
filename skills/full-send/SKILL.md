---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, until it is live and checked. Only
assume this autonomy when the user explicitly says "full send".

## Pick the route

The user's instructions and the repository's rules decide how changes ship:

- **Direct push:** for repositories they name as direct-push. No PR.
- **PR:** everywhere else.

If their instructions say certain changes need a yes first, "full send" does
not replace that yes.

## Permissions granted

- Push to the default branch of a direct-push repository, or merge the PR once
  the gate passes.
- Force-push this task's own branch with `--force-with-lease` after a rebase.
  Never force-push the default branch.
- Run whatever direct proof or tests the change needs without asking first
  (including browser, simulator/device, app, or dev-server checks). This
  overrides ask-first test rules, not repo rules on *how* to test or what
  permanent CI tests to keep.

## Steps

1. **Finish the change:** Make the smallest change that solves the goal.
2. **Prove it:** Verify every change directly (repro before/after, repo checks,
   or running the app for UI/runtime work). Delete temporary repro tests unless
   they clear the repo's testing bar.
3. **Ship it:** Rebase onto the latest default branch and rerun the checks if
   that changed anything. Then:
   - **Direct push:** commit only this task's files and push to the default
     branch. If the push is rejected, rebase and rerun the checks.
   - **PR:** file it with `file-pr`, take it to green with `babysit-pr`
     (`watch_pull_request` in T3 Code), and merge by the repo's normal method
     when the gate passes (never `--admin`).
4. **Check it's live:** Wait for CI and the deploy, then confirm the change
   works where people use it. If it broke something, revert first and fix
   second. If you cannot reach the live app, say so.
5. **Report:** Start with `Live` or `Not live` and a link the user can open.
   Then the commit or PR, the proof, and decisions made.

## Gate

All true on the latest commit:

- Proof covers every change in the diff.
- The repo's checks are green.
- For a PR: comments from review bots are fixed or dismissed with a reason, no
  human review still requests changes, and the branch is mergeable (`BEHIND` or
  `DIRTY` means rebase and re-verify).

## Asking the user

If blocked (cannot prove the change, gate cannot pass, ambiguous goal, obsolete
PR, or out-of-scope action like data deletion), stop watching any PR and use the
harness question tool with the blocker and options (recommendation first).
Decide everything else yourself and list those calls in the final report.
