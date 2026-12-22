# sb-pack-kanban

Содержит Markdown-доски для сделок `deal` и обязательств `commitment`: статусы сделок, открытые, ближайшие и просроченные задачи.

Это текстовые представления, а не автоматически синхронизируемый CRM. Перемещение карточки на доске не меняет статус исходного атома.

## Что установится

- `plugins/surfaces/sb-pack-kanban/` — манифест и правила;
- `surfaces/sb-pack-kanban/board.md` — общая доска;
- `surfaces/sb-pack-kanban/deals.md` — сделки по статусам;
- `surfaces/sb-pack-kanban/commitments.md` — обязательства по срокам.

## Установка

Из официального реестра SBP:

```bash
sb install alrevion/sb-pack-kanban /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

Можно установить локальный каталог вместо реестра:

```bash
sb install /path/to/sb-pack-kanban /path/to/vault
```

Release-архив также поддерживается через `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Как пользоваться

1. Откройте `deals.md` для доски `open`, `won`, `lost`, `paused` или `commitments.md` для задач.
2. Попросите агента сгруппировать атомы по статусам и добавить ссылки на источники.
3. Если нужно изменить статус сделки, обновите исходный `deal`-атом отдельно.

Подробные правила и поля шаблонов: `plugins/**/USAGE.md`.

## Важно

- Deal-колонки: `open`, `won`, `lost`, `paused`.
- Commitment-колонки: open, due soon, overdue.
- Каждая карточка должна ссылаться на исходный атом.
- Доска не синхронизируется с атомами автоматически.

## Лицензия

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Коммерческая лицензия: `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
