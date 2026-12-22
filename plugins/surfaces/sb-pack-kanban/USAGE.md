# sb-pack-kanban

Содержит Markdown-доски для сделок `deal` и обязательств `commitment`: статусы сделок, открытые, ближайшие и просроченные задачи.

## Правила

- Deal-колонки: `open`, `won`, `lost`, `paused`.
- Commitment-колонки: open, due soon, overdue.
- Каждая карточка должна ссылаться на исходный атом.
- Доска не синхронизируется с атомами автоматически.

## Файлы

- `plugins/surfaces/sb-pack-kanban/` — манифест и правила;
- `surfaces/sb-pack-kanban/board.md` — общая доска;
- `surfaces/sb-pack-kanban/deals.md` — сделки по статусам;
- `surfaces/sb-pack-kanban/commitments.md` — обязательства по срокам.

Пак декларативный: без исполняемого кода. Шаблоны и правила используются пользователем или агентом; автоматических записей в `memory/` нет.
