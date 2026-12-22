---
name: kpplus
description: Помощь по репозиторию КП Плюс (PriceReader) — структура, запуск сервиса, внесение изменений, обновление README, проверки перед публикацией. Использовать при любой работе в этом репозитории: правках кода, тестах, документации, деплое, подготовке к GitHub.
---

# КП Плюс (репозиторий PriceReader) — навигация и рабочие правила

Продукт: **КП Плюс** (в коде пакет `pricereader`, домен кп-плюс.рф) — веб-сервис для подготовки и проверки коммерческих предложений в строительстве. Два контура одной платформы: **подрядчик** (спецификация + счета → КП в Excel, аналоги, договоры/КС) и **заказчик** (объекты, тендеры, эталон по своим счетам, сравнение КП, «Моё КП»).

Полное описание текущего состояния — `ОПИСАНИЕ_ФУНКЦИОНАЛЬНОСТИ.md` (написано для анализа LLM, все разделы пронумерованы §, ссылайтесь на него по номерам). Для людей есть `README.md` (см. раздел README ниже) и `АЛГОРИТМ_СОПОСТАВЛЕНИЯ.md` (детали конвейера подбора цен). `DEPLOY_VPS.md` устарел частично: прод ушёл с Docker на systemd + venv (см. раздел Запуск на VPS).

## Ключевые инварианты (не ломать)

- **Цена всегда из счёта.** LLM возвращают только `material_index` в пронумерованном справочнике строк; придумывание цен запрещено. Нет строки — цена 0/пусто, никогда не «примерная».
- **Технические признаки проверяет код**, не модель: `pricereader/tech_rules/*.py` + `match_rules_ext.py`. Пара с `tech_status=conflict` запрещена даже если её предложил LLM или кэш (исключение — подтверждённый человеком кэш для Ду/PN, но не для типа арматуры).
- **Изоляция по `company_id`.** Любая выборка материалов/КП/тендеров фильтруется по компании. Гостевые ссылки на ВОР изолированы: подрядчик не видит чужих цен.
- **Цены хранятся с НДС.** Ставка — по дате счёта (до 2026-01-01 → 20%, с → 22%) или явная ставка счёта (`vat_rate`). См. `vat.py`, `vat_test`.
- **Два конвейера не смешивать:** конвейер A (подбор цен, `match_*`, spec↔счета, с LLM) и конвейер B (анализ КП заказчика, `conveyor_b.py`, `tender_totals.py` — без LLM, `norm_text` + difflib ≥ 0.80 / токены).
- Секреты — только в `.env` (`ADMIN_EMAILS`, `DEMO_PASSWORD`, ключи LLM/SMTP/БД). В коде email/паролей нет и не должно появляться.

## Карта репозитория

| Задача | Где код | Тесты |
|---|---|---|
| Flask-приложение, маршруты, шаблоны | `pricereader/webapp.py` (≈ монолит), `pricereader/templates/`, `pricereader/static/` | `test_cyrillic_urls` и профильные |
| Конвейер A: подбор цен материалов | `match_framework.py`, `match_iter2.py`, `match_params.py`, `match_policy.py`, `smeta_builder.py` (`prices_for_names`) | `test_match_iter*`, `test_match_policy_*`, `test_match_framework` |
| Жёсткие правила товаров | `match_rules_ext.py`, `pricereader/tech_rules/` (cable, fitting, insulation, heater, pump, vessel, duct, gauge, fastener, steel, concrete, brick, gypsum, paint) | `test_tech_*`, `tests/test_tech_cable.py` |
| Нормализация имён / entity-кэш | `name_normalize.py`, `entity_identity.py`, `entity_repository.py`, `material_rules.py` | `test_entity_*` |
| Разбор документов | `specification_parser.py`, `spec_llm.py`, `spec_ocr.py` (спецификации PDF), `invoice_analyzer.py`, `invoice_parser.py`, `document_reader.py` (счета PDF/Excel) | `test_invoice_*` |
| КП подрядчика: редактор, экспорт | `kp.py`, `kp_repository.py`, `kp_check_*` (отчёт «проверено»), `template_writer.py`, `template_layout.py`, `smeta_writer.py` | `test_kp*` |
| КП на аналогах | `analogue_kp.py` | `test_analogue_kp` |
| Договоры и КС-2/КС-6а/КС-3 | `contract*.py`, `ks2*.py`, `ks6*.py`, `ks3*.py`, `arps.py` | `test_contract`, `test_ks*`, `test_arps` |
| Заказчик: объекты, тендеры, сводка | `tender_repository.py`, `tender_totals.py`, `conveyor_b.py`, `dashboard.py`, `my_kp.py`, `vor_reader.py` (Вор заказчика) | `test_tender_totals`, `test_dashboard`, `test_my_kp*` |
| Гостевые приглашения ВОР / email | `vor_invite*.py`, `vor_invite_views.py`, `mailer.py` | `test_vor_invite*` |
| Уточнение цен | `price_rounds.py` | `test_price_rounds` |
| Подписки | `subscriptions.py`, `run_config.py` | `test_subscriptions` |
| Внутренний поиск вакансий сметчиков | пакет `leadhunter/` (рядом с `pricereader`), запуск `python -m leadhunter.run`, cron раз в час | `test_leadhunter` |
| Тарифы/НДС/категории | `vat.py`, `categories.py`, `category_*.py` | `test_vat`, `test-categories*` |

Плюс: `smeta_template.xlsx` — стандартный шаблон сметы; `pricereader/data/` — словари (brands.json); `alembic/` — миграции только leadhunter-таблиц; схема остального приложения дописывается `ensure_tables*` при старте.

## Запуск локально (Windows)

```powershell
.venv\Scripts\python -m pricereader.webapp   # → http://127.0.0.1:5000
```

- Требуется PostgreSQL (настройки в `.env`) и `.env` с ключами (LLM-провайдер: `GIGACHAT_*` или `PROXY_API_KEY`; `ADMIN_EMAILS`; SMTP; `CONTACT_EMAIL`).
- При старте приложение само дополняет схему БД — миграции руками не нужны (кроме `alembic upgrade head` для leadhunter).
- Не запускайте интерпретатор из непонятных каталогов; в корне лежит мусор (`_tmp_*`, `_recover_*`), его не трогать и не исполнять.

## Tests

```powershell
.venv\Scripts\python -m pytest tests/test_<профильный>.py -x -q
```

- Тесты не ходят в живой БД: `tests/conftest.py` мокает подписки, маршруты проверяются без сети.
- Перед коммитом в модуль с мачтингом/товарами гоняйте профильный тест **и** смежные (пример: правка `tech_rules/cable.py` → `test_tech_cable.py` + `test_match_iter2.py`).
- Полный `pytest` долгий; по умолчанию достаточно профильных + затронутых интеграционных.
- `logs/*.txt`, `logs/*.dump` — рабочие артефакты прогонов и дампы БД, не тестовые данные.

## Внесение изменений

- Правки бизнес-логики матчинга сначала сверяют с `ОПИСАНИЕ_ФУНКЦИОНАЛЬНОСТИ.md` §5–6: там зафиксированы поведенческие контракты (пороги difflib 0.80, кэш no-match 24ч, `needs_review` правила и т.д.). Если меняете поведение — обновите соответствующий § и профильные тесты.
- Маршруты имеют «дубли» латиница/кириллица (`/объекты` и `/objects`) — при новых URL заводить оба префикса (пагда `test_cyrillic_urls`).
- Длинные операции (разбор счетов, анализ) идут в фоне в процессе (не Celery), статус по `GET .../status/<job_id>`; рестарт убивает jobId'ы — не делайте новых cron'ов.
- Excel-шаблоны правятся только кодом (`template_writer`), не бинарно.

## README (конвенции)

- `README.md` — **для людей** (GitHub/клиенты): боль → решение → роли подрядчик/заказчик → главный принцип «цена из счёта» → стек → быстрый старт. Без §-ов, без маршрутов, без имён таблиц.
- `ОПИСАНИЕ_ФУНКЦИОНАЛЬНОСТИ.md` — **для анализа LLM**: исчерпывающее, §-нумерация, таблицы маршрутов/БД. Именно на него ссылается навык и промпты.
- Обновляя функциональность — сначала правьте § в ОПИСАНИИ, затем сжимайте изменения в README до 2–4 строк. Не позволяйте README разрастаться и не дублируйте в нём детали API.

## Проверки перед публикацией / коммитом

- `git status` — в репо много приватного мусора, **не коммитить**: `logs/` (дампы, отчёты прогонов), `_tmp_*`, `_recover_*`, `invoices*/`, `uploads/`, `server_uploads/`, `smeta_ready_*.xlsx`, `Дамп*/`, `Биржевая/`, `Штаб/`, `Отделстрой/`, `Юр. документы/`, `html страницы для анализа/`, `yandex_*.html`, `~$*.xlsx`, `.env`, `price.sql`, `prices.sql`, `prices.json` (реальные данные, цены, реквизиты).
- Безопасно публиковать: `pricereader/` (без данных в `pricereader/data/` — проверить brands.json на чувствительность), `leadhunter/`, `tests/`, `alembic/`, шаблоны `.xlsx`, `README.md`, `ОПИСАНИЕ_ФУНКЦИОНАЛЬНОСТИ.md` (проверить, что в ней нет контактов/секретов), `requirements.txt`, `alembic.ini`, `Dockerfile*`.
- Перед пушем в публичный GitHub — grep на секреты: `grep -rE "PROXY_API_KEY|GIGACHAT_.*KEY|PASSWORD\s*=\s*['\"]" pricereader/ leadhunter/`.

## Запуск на VPS (прод)

- Хост `/var/www/smeta`, venv Python 3.12, systemd-юнит `kpplus`: gunicorn 127.0.0.1:5000 (см. `restart_kpplus.sh`), nginx + certbot.
- Обновление: rsync файлов → при смене зависимостей `bash restart_kpplus.sh --deps` → иначе просто `bash restart_kpplus.sh`. Скрипт сам пишет VERSION-хэш правил, делает рестарт и ждёт ответ 200 до 40 с.
- Docker (`docker_restart_prices.sh`, `Dockerfile`) — **старая схема, больше не основная**; не «чинить» её вместо systemd.
- Ошибки в проде смотреть: `journalctl -u kpplus -n 80 --no-pager`.
