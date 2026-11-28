# inventory-cache

Ежедневный mirror справочных данных: `items`, `quests`, `prices`.
Используется как стабильный CDN на случай временной недоступности
исходного API.

## Структура

- `data/items.json` — предметы
- `data/quests.json` — задания
- `data/prices.json` — цены
- `data/status.json` — время последнего успешного обновления

## Автообновление

GitHub Actions workflow в `.github/workflows/update.yml` запускается ежедневно
и коммитит свежие данные если они изменились.

## Публичный доступ

Включи GitHub Pages: **Settings → Pages → Branch: main → Folder: / (root) → Save**.

Файлы станут доступны по:
- `https://<user>.github.io/<repo>/data/items.json`
- `https://<user>.github.io/<repo>/data/quests.json`
- `https://<user>.github.io/<repo>/data/prices.json`
- `https://<user>.github.io/<repo>/data/status.json`

## Лицензия

Публичные игровые данные. Структурированный дамп из открытого community API.
