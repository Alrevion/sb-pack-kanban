# sb-pack-kanban

Markdown boards for `deal` and `commitment` atoms: deal statuses, open tasks, tasks due soon, and overdue tasks.

## Rules

- Deal columns: `open`, `won`, `lost`, `paused`.
- Commitment columns: open, due soon, overdue.
- Every card should link back to its source atom.
- The board does not synchronize with atoms automatically.

## Files

- `plugins/surfaces/sb-pack-kanban/` — plugin manifest and rules;
- `surfaces/sb-pack-kanban/board.md` — general board;
- `surfaces/sb-pack-kanban/deals.md` — deals by status;
- `surfaces/sb-pack-kanban/commitments.md` — commitments by due date.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
