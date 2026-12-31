---
name: sol-loop
description: Use when the user says "sol loop".
---

# sol-loop

Have a second model review your code before (or after) opening a PR.

Make the smallest possible changes to satisfy the reviewer. Push back on scope
creep. If the PR size starts to grow meaningfully from review changes, stop
immediately.

## Reviewer

Use a strong model from a different provider than yours: the one the user or
their instructions name, otherwise OpenAI's latest GPT Sol. Skip any provider
they told you not to spend tokens on. Run it with `delegate_task` and
`role: "review"` in T3 Code, or as a native subagent outside T3. One reviewer
at a time; it must not start subagents.

## Budget

- One round. Fix what it finds, prove the fixes yourself, and finish.
- A second round only to check the fix for a blocker.
- Up to 3 rounds for security, auth, permissions, money, data loss, or
  concurrency, or if the user asks.
- Stop early if a round only has nits, or if your edits are only docs,
  comments, formatting, or deleting redundant tests.

## 1. Scope

Check `git status --short` and keep unrelated changes out of scope (stop and
ask if they overlap). Find the base commit (`git merge-base HEAD
origin/<base-branch>` after `git fetch origin`, or `HEAD` for uncommitted work
only). Run the relevant checks before sending for review.

## 2. Review brief

Send this brief in round 1:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <results; note missing or pre-failing>

Read surrounding code. Find real bugs, broken callers, or mismatches with intent.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests (say whether to delete, trim, or fold).
Do not ask for tests on rare edge cases, UI polish, or nits. Only ask for a test if you name the realistic regression and why existing checks miss it.

Severity: blocker (intent is broken), should (real bug callers will hit), nit (everything else).
Reply format:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

## 3. Handle findings

Verify each finding and its severity yourself. Rare edge cases, other paths,
or bare "add a test" asks are nits no matter how they are labeled.

- **Agree:** Make the smallest fix (prefer deleting or narrowing code over
  adding helpers, caches, or options) and prove it works. Keep a permanent test
  only if it clears the repo's testing bar.
- **Disagree:** Reply with concrete evidence (`file:line`, test, or output).
- **Nit or out of scope:** Decline in one line and note it as a follow-up.

Re-run checks and `git diff --shortstat <base>`. If the PR grew meaningfully
from review changes, stop immediately and check with the user before doing more.

## 4. Follow-up rounds

Skip this unless the budget above allows another round and a blocker or
`should` still needs checking.

Send a fresh review task (or follow up the saved subagent) with the original
brief, what you fixed or disputed (with evidence), and the diff since the last
round. Ask the reviewer to check only open findings and changed code, and mark
each old ID as `resolved` or `still open: <reason>`.

## 5. Finish

- **Done:** Every blocker and `should` is fixed and proven, or answered with
  evidence. Fixed findings do not need another approval.
- **Stuck:** If you and the reviewer still disagree about a blocker, summarize
  both sides in 2-3 lines each and let the user decide.

Do not push during the review. Push afterwards if the user or their instructions
say to. When pushing to a PR, add above the model blurb:

`Reviewed with sol-loop: <N> rounds with <model display name>. Verdict: <approved | N findings fixed>.`

Summarize: rounds, model used, diff size before/after, what changed, declined
findings, and whether you pushed.
