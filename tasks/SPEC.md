# Spec: Project Desk v7 — исправление комментариев и обзор «Требует внимания»

## Objective

Кандидат-руководитель (в демо — Анна) ведёт несколько проектов и каждое утро
должна быстро понять, где требуется её вмешательство, не открывая каждый проект.

Два результата:

1. **Исправить добавление комментариев.** `POST /api/tasks/{id}/comments`
   сейчас возвращает 501 после валидации. Нужно сохранять комментарий и
   возвращать его — smoke-тест `backend/tests/smoke.php` уже описывает
   ожидаемый контракт (HTTP 201, `author`, сохранение тела как plain text).
2. **Экран «Обзор» по всем проектам пользователя.** Один агрегированный
   список задач, требующих внимания, с понятной причиной и быстрым переходом
   к карточке задачи. Причины препятствий команда описывает свободным текстом —
   мы не парсим текст, а выводим факты (статус, срок, исполнитель, последняя
   реплика) и даём детерминированные причины.

### Пользовательские истории

- Как Анна, я открываю приложение и сразу вижу сводку по всем своим проектам:
  сколько задач заблокировано, просрочено, без исполнителя, не обновлялось
  давно.
- Как Анна, я вижу список таких задач с названием проекта, причиной и
  последним комментарием, и одним кликом открываю обсуждение.
- Как любой участник, я могу ответить в обсуждении задачи — комментарий
  сохраняется от моего имени.

## Tech Stack

- Backend: PHP 8.4+, PDO SQLite, без Composer-зависимостей.
  Файлы: `backend/src/Application.php` (маршруты/валидация),
  `backend/schema.sql` + `backend/src/Database.php` (схема и seed).
- Frontend: Angular 22, standalone-компонент, signals, FormsModule.
  Файлы: `frontend/src/app.ts`, `app.html`, `api.ts`, `models.ts`, `styles.css`.
- API: конверт `{data: ...}` / `{error: ...}`, заголовок `X-Demo-User`.

## Commands

```bash
# Запуск (Docker)
docker compose up --build -d --wait
docker compose exec -T app php backend/tests/smoke.php
docker compose down

# Локально без Docker (если есть PHP pdo_sqlite и Node 22.23+)
php -S 127.0.0.1:8098 backend/router.php
cd frontend && npm ci && npm start   # http://localhost:4200
php backend/tests/smoke.php          # из корня; поднимает свой сервер и temp-БД
cd frontend && npm run build         # включает vue-tsc typecheck
```

## Project Structure

- `backend/src/Application.php` — добавить обработчик комментариев и маршрут
  `GET /api/overview`.
- `backend/tests/smoke.php` — добавить проверки нового эндпоинта (не менять
  существующие проверки).
- `frontend/src/models.ts` — типы `OverviewItem`, `Overview`.
- `frontend/src/app.ts` / `app.html` — экран «Обзор» как стартовый вид,
  переход к проекту и карточке задачи из списка.
- `frontend/src/styles.css` — стили сводки и списка причин (в стиле существующих
  `.badge`, `.alert`, `.table-scroll`).
- `docs/api.md` — обновить таблицу маршрутов.
- `tasks/` — эта спецификация, план и список задач.

## Code Style

Существующий стиль: `declare(strict_types=1)`, `final class`, методы
`private function`, ошибки через `throw new ApiError('русское сообщение', код)`.
Frontend: signals, `@for/@if` в шаблоне, `api.request<T>()`.

```php
if ($method === 'POST' && preg_match('#^/api/tasks/(\d+)/comments$#', $path, $m)) {
    $task = $this->task((int) $m[1]);
    $this->writable($this->project($task['project_id']));
    $data = $this->input();
    $body = $this->text($data['body'] ?? null, 'Комментарий', 5000, true);
    $stmt = $this->db->prepare('INSERT INTO comments (task_id, user_id, body, created_at) VALUES (?, ?, ?, ?)');
    $stmt->execute([$task['id'], $this->userId, $body, gmdate('Y-m-d\TH:i:s\Z')]);
    $this->respond($this->comment((int) $this->db->lastInsertId()), 201);
    return;
}
```

```ts
// Frontend: новый маршрут-вид без роутера — поле view: 'overview' | 'project'
readonly view = signal<'overview' | 'project'>('overview');
```

## Testing Strategy

- `backend/tests/smoke.php` — black-box HTTP-проверки против временной БД;
  главный критерий приёмки. Сейчас падает на `POST .../comments` (ожидает 201).
  После исправления должен проходить целиком; добавлю проверки `GET /api/overview`:
  - видимость только своих проектов (Анна не видит задачу 11 Веры, Борис — свои);
  - причины `blocked`/`overdue`/`unassigned`/`stale` присутствуют на seed-данных;
  - задача из архивного проекта не попадает в обзор;
  - задача со статусом `done` не попадает.
- `cd frontend && npm run build` — сборка и typecheck как проверка фронта.
- Ручная проверка в браузере на `docker compose up`.

## Boundaries

- **Always:** сохранять конверт `{data}`/`{error}` и коды ошибок;
  проверять доступ через `project_members` (как `task()`/`project()`);
  комментарий писать от `$this->userId`; запускать `smoke.php` и
  `npm run build` перед сдачей.
- **Ask first:** изменение `schema.sql` (новые таблицы/поля), новые
  зависимости, изменение существующих эндпоинтов за пределами фикса 501.
- **Never:** коммитить `var/`, `node_modules`, собранный `public/`; публиковать
  секреты; менять демо-переключатель пользователя на «настоящую» авторизацию;
  парсить свободный текст комментариев для «детекции эскалации».

## Feature Design: `GET /api/overview`

Ответ `{data: { generated_at, counts: {blocked, overdue, unassigned, stale, total},
items: [...] }}`.

Элемент `items[]`:
`{task_id, project_id, project_name, project_archived, title, status,
assignee_id, due_at, updated_at, reasons: string[], last_comment:
{author, created_at, excerpt} | null}`.

Правила причин (только для задач со статусом != `done`, только проекты,
доступные пользователю и не архивные):

| Причина | Условие |
|---|---|
| `blocked` | `status = 'blocked'` |
| `overdue` | `due_at < now` (UTC) |
| `unassigned` | `assignee_id IS NULL` |
| `stale` | `updated_at < now - 3 дня` и нет `blocked`/`overdue` |

`last_comment` — последний комментарий задачи (автор, время, первые ~160
символов). Сортировка: задачи с `blocked`/`overdue` первыми, затем по
`updated_at` ASC. Лимит 100 элементов. `counts` — уникальные задачи по причине
(задача может иметь несколько причин).

**Допущения (влияние на продукт):**
- Архивные проекты исключены из обзора — это история, вмешательство не требуется.
- «Stale» = 3 дня без обновления `tasks.updated_at`; новый комментарий НЕ
  меняет `updated_at` задачи, поэтому свежий комментарий виден через
  `last_comment`, а не через сброс stale. Сознательно минимальное изменение.
- Обзор доступен всем пользователям (не только Анне) — данные уже ограничены
  их проектами.

## Success Criteria

1. `docker compose exec -T app php backend/tests/smoke.php` — все проверки PASS,
   включая комментарии (201) и новые проверки overview.
2. В UI: стартовый экран — «Обзор» со сводкой; клик по задаче открывает её
   проект и карточку с обсуждением; добавление комментария работает и
   отображается.
3. `cd frontend && npm run build` — успешно.
4. `docker compose up` — приложение запускается, сценарии сохранены:
   проекты, задачи, фильтры, карточка, архив read-only, смена пользователя.
5. Документация `docs/api.md` обновлена.

## Open Questions

- Порог «stale» принят 3 дня — при встрече можно скорректировать.
- Группировка в UI: по причинам или единый список с бейджами — решу вёрсткой,
  предпочтение единому списку с бейджами причин (компактнее).
