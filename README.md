# sb-pack-kanban

Markdown boards for `deal` and `commitment` atoms: deal statuses, open tasks, tasks due soon, and overdue tasks.

These are text views, not an automatically synchronized CRM. Moving a card on the board does not change the source atom status.

## What gets installed

- `plugins/surfaces/sb-pack-kanban/` — plugin manifest and rules;
- `surfaces/sb-pack-kanban/board.md` — general board;
- `surfaces/sb-pack-kanban/deals.md` — deals by status;
- `surfaces/sb-pack-kanban/commitments.md` — commitments by due date.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-kanban /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-kanban /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Open `deals.md` for the `open`, `won`, `lost`, and `paused` board, or `commitments.md` for tasks.
2. Ask an agent to group atoms by status and include source links.
3. To change a deal status, update the source `deal` atom separately.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Deal columns: `open`, `won`, `lost`, `paused`.
- Commitment columns: open, due soon, overdue.
- Every card should link back to its source atom.
- The board does not synchronize with atoms automatically.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
