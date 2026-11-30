# Plan: комментарии + обзор «Требует внимания»

Источник: `tasks/SPEC.md`. Спецификация согласована пользователем до старта.

## Компоненты и порядок

1. **Backend: комментарии** (`Application.php`) — заменить 501 на INSERT +
   ответ 201. Зависимостей нет, разблокирует smoke-тест.
2. **Backend: `GET /api/overview`** (`Application.php`) — агрегация по проектам
   пользователя без архивных; причины blocked/overdue/unassigned/stale;
   last_comment подзапросом. Один SQL с JOIN + LEFT JOIN comments.
3. **Smoke-тесты** (`backend/tests/smoke.php`) — проверки overview и уже
   существующая проверка комментариев.
4. **Frontend: модели + API** (`models.ts`) — типы Overview/OverviewItem.
5. **Frontend: экран «Обзор»** (`app.ts`, `app.html`, `styles.css`) — пункт в
   сайдбаре «Обзор» первым, стартовый вид; сводка counts; таблица items с
   бейджами причин; клик → selectProject + openTask.
6. **Docs** (`docs/api.md`) — строка `GET /api/overview`, пометка что comments
   реализованы.

## Риски

- Время в БД хранится текстом ISO UTC — сравнение `due_at < now` делается
  строковым сравнением (формат `Y-m-d\TH:i:s\Z` лексикографически корректен).
- N+1 в overview: используем один запрос с подзапросом last_comment, без
  циклов.
- Frontend: переход «обзор → проект → задача» должен корректно работать с
  generation-счётчиками, чтобы не было гонок загрузки.

## Проверки

- После п.1-3: `php backend/tests/smoke.php` локально (если есть PHP) или
  `docker compose exec -T app php backend/tests/smoke.php`.
- После п.5: `cd frontend && npm run build`.
- Финал: `docker compose up --build -d --wait` + ручной прогон в браузере.
