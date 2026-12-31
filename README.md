# slopstack

The agent skills I use every day, cleaned up so anyone can use them. Most of
them come from Theo's [tstack](https://github.com/t3dotgg/tstack). They work in
Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change live with nobody watching: proves it, ships it by direct push or PR, and checks the deploy. |
| `full-stop` | "full stop" | Takes a change to a PR that is ready for you to merge, and never merges it. |
| `taste` | (automatic) | Checks visual work against the usual reasons it gets sent back, before you see it. |
| `council` | "council" | Gets one round of review from three models from different providers, and fixes the real bugs. |
| `sol-loop` | "sol loop" | Has one model from another provider review a change, and fixes the real bugs. |
| `file-pr` | "file a PR" | Files a PR with a clear title and 2-3 sentences, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` and `full-stop` use `file-pr` and `babysit-pr`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr` uses `babysit-pr` when you also ask it to babysit.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

```bash
git clone https://github.com/n1stal/slopstack
cp -R slopstack/skills/* ~/.claude/skills/   # Claude Code
cp -R slopstack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council` and `sol-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
