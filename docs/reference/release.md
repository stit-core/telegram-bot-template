# Release

Зона репо: **код → image в registry, STOP.** Выкатка тега — в хабе `<org>/infra` (`make bump`).
Полный флоу — skill `/release`.

## Один образ

В отличие от go-backend (api+migrate lockstep) у бота **нет migrate-образа**: бот stateless, весь
state (FSM/диалоги/dedup/identity-link) живёт в Redis, схему БД он не держит. Фоновые подсистемы
(notifications-подписчики, jobs) поднимаются **в том же процессе** через точки расширения tgbotkit —
отдельного worker-образа тоже нет.

## Одна команда

```bash
make release VERSION=vX.Y.Z
```

`scripts/release.sh`: валидирует semver (`:latest`/lightweight отвергаются) → confirm-промпт →
annotated tag на HEAD → preflight (main / clean / annotated-тег / buildx / docker-auth) →
`docker buildx --platform linux/amd64 --push` **одного** образа `<registry>/<org>/bot:<v>`
(registry и орга — из `git remote origin`, registry переопределяется env `REGISTRY`; multi-stage uv,
приватный `pylibinfra[tgbotkit]` через build-secret `git_token`; `SERVICE_VERSION`/`GIT_COMMIT`
зашиты в образ) → печатает агрегированный **INFRA-HANDOFF** и STOP.

Pre-flight (до команды): зелёный `make check` + startup-smoke (`pytest -k collision`: `setup_dialogs`
без коллизий `StatesGroup` — кривой State-граф не виден юнит-тестам, но уронит бот на старте).
Скрипт ставит тег до своего preflight, поэтому ветку `main` и чистое дерево проверь заранее.

## Версионирование (semver)

- **patch** — bugfix без изменения флоу/контрактов.
- **minor** — новая фича/диалог, новые ключи i18n, обратно совместимо.
- **major** — **удаление/переименование живого `State`** (ломает открытые диалоги), breaking
  notification-subject / контракт бэкенда.

Удаление State релизится только как major и только через `state-migration` (deprecation) —
[architecture.md](architecture.md) § Non-goals, rule `state-lifecycle`.

## Handoff (выполняется в хабе, не здесь)

`make release` печатает блок с заголовком канона хаба `=== INFRA HANDOFF · <org>/bot vX.Y.Z ===`
(`bot` — сервис бота в хабе) — что передать в хаб `<org>/infra`: `BOT_TAG → <v>`, накопленные разделы
`## Handoff` активных планов `.claude/plans/` (rule `infra-impact`) и команду выкатки
`make bump SVC=bot TAG=<v>` (правит `BOT_TAG` в `.env` на VPS + force-recreate; `make ship` там — про доставку
самого infra-репо). Строки INFRA-HANDOFF из `.claude/plans/backlog.md` скрипт не агрегирует — их передают
вместе с блоком. `make ship`/`make bump`/`ssh` отсюда **не выполняются** — блок уходит в хаб (сессии корня в
папке `infra/` или инфра-админу).

## Verify (в infra-репо)

`make ps` → bot `healthy` (httpkit `/health`; `/ready` — пробы Bot API/Redis/NATS); в логах на
старте `"starting" service=bot version=<v> commit=<sha>` (`SERVICE_VERSION`/`GIT_COMMIT` из образа).

Deploy-замечание: платёжные фичи на Telegram Stars (подписки/возвраты) требуют включённых
subscriptions/refunds у бота в BotFather — это настройка бота, не env.

## Откат

Полностью в infra-репо: `make bump SVC=bot TAG=<предыдущий>`. ⚠️ Откат образа
**не откатывает удалённый State**: если в релизе вырезали живой State, dialog-stack юзеров в Redis
ссылается на исчезнувший State (`UnknownState`) — откат их не «вернёт». Поэтому удаление State —
всегда через `state-migration`, не «откатим если что».
