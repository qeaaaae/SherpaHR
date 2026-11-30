# Tasks

- [ ] T1: Реализовать `POST /api/tasks/{id}/comments` (INSERT + 201 + author)
  - Acceptance: smoke-проверки «comment records acting user», «changes persist»,
    «comment content retained» проходят; 404/409/422 границы сохранены.
  - Verify: `php backend/tests/smoke.php` (или docker exec) — PASS.
  - Files: `backend/src/Application.php`
- [ ] T2: Добавить `GET /api/overview`
  - Acceptance: `{data:{generated_at,counts,items}}`; только проекты
    пользователя, без архивных; причины blocked/overdue/unassigned/stale;
    last_comment; сортировка и лимит 100.
  - Verify: новые проверки в smoke.php зелёные.
  - Files: `backend/src/Application.php`, `backend/tests/smoke.php`
- [ ] T3: Модели frontend
  - Acceptance: `Overview`, `OverviewItem`, `OverviewReason` в models.ts.
  - Verify: `npm run build`.
  - Files: `frontend/src/models.ts`
- [ ] T4: Экран «Обзор» в UI
  - Acceptance: сайдбар-пункт «Обзор» (стартовый), сводка counts, список задач
    с причинами и переходом в карточку; комментарий добавляется и виден.
  - Verify: `npm run build`; ручная проверка в браузере.
  - Files: `frontend/src/app.ts`, `frontend/src/app.html`,
    `frontend/src/styles.css`
- [ ] T5: Обновить `docs/api.md`
  - Acceptance: маршрут overview описан; comments больше не 501.
  - Verify: чтение diff.
  - Files: `docs/api.md`
- [ ] T6: Финальная проверка и сдача
  - Acceptance: smoke PASS целиком; build PASS; compose up работает;
    журнал/issue/PR по sherpa-hr-task-lifecycle.
  - Verify: команды из README + `tasks/SPEC.md` Success Criteria.
  - Files: все изменённые.
