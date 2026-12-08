# WoW4Ever agent workspace

WoW4Ever is a private AzerothCore (WotLK 3.3.5a) sandbox for testing talents and class builds. This folder holds the
fork's own agent workflow; AzerothCore's coding rules stay in the root [AGENTS.md](../../AGENTS.md) and
`.agents/docs/`. Laid out after [ICM Architect](https://github.com/RinDig/icm-architect).

## Where things live

| Path | What it holds |
|---|---|
| [handoff.md](handoff.md) | how a session starts and ends, and the handoff issue's format |
| [review-budget.md](review-budget.md) | how much work may wait on Will's review at once |
| [ledger/](ledger/CONTEXT.md) | one record per change this fork makes against upstream AzerothCore |
| `_templates/` | blank starters: a new ledger entry or handoff issue is a copy, not a blank page |
| `_tools/` | `links.py` checks that every link in this folder resolves |

## Route by what just happened

| If | Go to | Then stop at |
|---|---|---|
| starting a session | [handoff.md](handoff.md), then the open `handoff` issue | first item on its Next list |
| about to open a PR | [review-budget.md](review-budget.md) | budget has room, or wait |
| a PR changing the fork merged | [ledger/CONTEXT.md](ledger/CONTEXT.md) | entry written and linked |
| ending a block of work | [handoff.md](handoff.md), "End of a block" | handoff issue updated |
| asked for status | the handoff issue and [ledger/](ledger/CONTEXT.md) | report what exists |

## The rules

- Only one session at a time changes the repository: PRs, SQL, patches, the ledger, the handoff issue. Others may run
  in parallel only for read-only work.
- Upstream files (root `AGENTS.md`, `.agents/`, `src/`, `data/sql/` outside `pending_db_*`) change only when the task
  needs it, and each change gets a ledger entry, so pulling AzerothCore updates stays easy.
- Before finishing, run `python3 -I docs/agents/_tools/links.py docs/agents` from the repo root.
