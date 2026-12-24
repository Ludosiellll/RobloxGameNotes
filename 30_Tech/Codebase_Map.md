---
type: tech
status: active
updated: 2026-12-23
tags:
  - tech/codebase
  - ai/context
---

# Codebase Map

Map of repositories, modules, entry points, commands and gotchas. This is the implemented truth — agents read it before touching code and update it after learning something durable.

## Repositories

| Repository | Purpose | Location | Key commands |
| --- | --- | --- | --- |
| This workspace | Project context and AI OS | `D:\robloxgame` | `tools/check_agent_health.ps1`, `tools/check_ai_os_readiness.ps1`, `tools/sync_mgimind.ps1` |
| Расписание | Приложение в Telegram и бот с расписанием и заменами колледжа | GitHub `Ludosiellll/RobloxGame`, ветка `main` | `npm test`, `npm run build`, `node scripts/shots.mjs` |

## Structure of the product repo

Проверено 2026-12-23 (после двух недель работы бота).

- `src/core/` — чистая логика под тестами: `xml.ts`, `docx.ts`, `xlsx.ts` (значения, объединения, цвет заливки; zip через fflate), `text.ts` (латинские буквы в русских словах, сравнение групп), `dates.ts` (минское время, верхняя/нижняя неделя от опорной даты), `timetable.ts` (лист Excel → расписание групп), `subs.ts` (таблица Word → замены и объявления), `site.ts` (страница колледжа → ссылки на файлы), `bind.ts` (замены → группы расписания, опечатки в названиях), `hints.ts` (`noFile`, `dayStatus`: что сказать про день без файла — одинаково в боте и приложении), `holidays.ts`, `day.ts` (`dayView`: расписание дня с наложенными заменами).
- `src/server/` — `render.ts` (тексты бота), `watch.ts` (что изменилось с прошлой проверки), `initdata.ts` (проверка подписи данных входа Telegram), `index.ts` (функция Supabase: `GET …/data`, `POST …/me`, `POST …/tg`, `POST …/tick`). Собирается в один файл `supabase/functions/sched/index.ts` (`scripts/bundle-server.mjs`).
- `src/app/` — приложение для Telegram (вариант А): день с блоком «сейчас», неделя, замены, звонки, выбор группы. Время можно подменить в адресе: `?now=2026-12-08T10:20`, группу — `?g=`, дату — `?d=`.
- `supabase/migrations/` — таблицы `sched_kv` (состояние), `sched_users` (подписчики) и задание pg_cron `sched-tick`.
- `tests/fixtures/` — настоящие файлы колледжа от 2026-12-08 (страница, xlsx, docx).
- `.github/workflows/pages.yml` — тесты, сборка и выкладка приложения на GitHub Pages.

Игра «Ограбь монстра» — папка `roblox/` того же репозитория, брошена 2026-12-24. Устройство: `roblox/docs/ARCHITECTURE.md`; тесты из `roblox/`: `$ROBLOX_TOOLS/bin/lune run tools/test.luau`, всё вместе `tools/check.sh`. Состояние и продолжение: [[60_Tasks/2026-12-23_Rob_The_Monster_Pause]].

Новая War of Prompts — папка `wop/` (2026-12-24, заменит `promptfight/`). `docs/CONTRACT.md` — кто за что отвечает и как части связаны, `docs/FIGHT.md` — правила боя, `docs/RIG.md` и `docs/MODELS.md` — бойцы и модели. `src/shared/core` — правила, `src/server` — сервер, `src/client` — экран. `models/*.py` лепят модели в Blender, `models/cover.py` рисует обложки из настоящей сцены. `store/` и `tools/store.py` — пропуска, товары, значок и описание; `tools/cloud.py` запускает проверку на настоящем сервере Roblox. Проверки: `tools/tests.sh`, типы: `tools/types.sh`.

Игра «Бой промптов» для Roblox — папка `promptfight/` (2026-12-24). `src/shared/core` — правила боя, заказов и разбор промпта, сверены с пробой через `tests/golden.json`; `src/shared/data` — словарь, собирается `tools/gen.mjs` из пробы; `src/server` — всё решает сервер, бой уходит клиентам рецептом (слова, уровни, зерно, время начала); `src/client` — камера, бойцы, экраны. Проверки: `tools/check.sh`, часть — `tools/tests.sh Duel`; прохождения идут на поддельном движке `roblox/tests/engine` (общий с прежней игрой, поэтому папку `roblox/` не удалять). Снимки без Roblox — `tools/shots/all.sh`, сложность лестницы — `tools/balance.luau`. Надписи на лежачих деталях ставить на грань Back повёрнутой детали: на Top текст в Roblox лёг бы боком.

Проба «Бой промптов» — папка `prototypes/prompt-fight/`: `core.js` правила без графики, `lexicon.js` словарь, `prompt.js` запрос к модели, `build.js` сборка бойца, `stage.js` стол, `main.js` ход игры. Проверки: `node --test core.test.mjs`; как снимать — в её `README.md`. Сборку приложения «Расписание» она не трогает.

## Commands

- `npm test` (бот целиком с поддельными сайтом, базой и Telegram — `tests/bot.test.ts`; опечатки, внесённые в настоящие файлы колледжа, — `tests/typos.test.ts`), `npm run build` (типы, приложение в `dist/`, серверная часть в `supabase/functions/sched/`).
- `node scripts/app-check.mjs <data.json> <папка>` — проверки приложения в браузере (общая группа, сбои сервера, нет связи, праздники, отменённые пары, узкий экран). Ответы, которые должны прийти в нужный момент, держать «воротами» (`gate`), а не таймерами: под нагрузкой таймеры дают ложный успех.
- `node scripts/shots.mjs <data.json> <папка>` — снимки собранного приложения в Chromium; данные сервера подменяются сохранённым ответом `…/data`.
- Выкладка серверной части: `POST https://api.supabase.com/v1/projects/uqgmrekwgafdmcnknqlr/functions/deploy?slug=sched` (multipart: `metadata` с `verify_jwt:false` и файл `index.ts`). SQL: `POST …/database/query`. Токен Supabase подставляет прокси среды (сохранён Денисом через защищённую форму для `api.supabase.com`), в командах его нет.
- Проверить бота без Telegram: `POST …/functions/v1/sched/tg` с заголовком `x-telegram-bot-api-secret-token` и поддельным сообщением, затем посмотреть `sched_users`.

## Gotchas / known failure modes

- 2026-11-22: из облака Claude нельзя отправлять теги и удалять ветки и релизы (403), `gh` не авторизован; списки запусков, шаги и релизы публичного репозитория читаются через `https://api.github.com/repos/Ludosiellll/RobloxGame/...` без входа.
- 2026-11-22: артефакт Claude отдаёт только обычные веб-типы файлов; `<a download>` в нём не работает — файл сохраняется через возможность `downloads`.
- 2026-11-22: проверку страницы «как у пользователя» делает навык `artifact-emulator`.
- 2026-11-22: независимая проверка кода отдельным агентом после крупной порции работы каждый раз находила настоящие ошибки, которых не ловили тесты; после переделки раскладки отдельно проверять телефон, клавиши и малые окна.
- 2026-12-08: сайт колледжа открывается по `http://`, из облака Claude доступен. Разбор форматов его файлов — в [[40_Decisions/2026-12-08_Schedule_App]].
- 2026-12-08: создание нового проекта Supabase из сеанса Claude блокируется защитой; использовать можно только то, что разрешит Денис.
- 2026-12-08: Supabase не отдаёт HTML из функций и хранилища (приходит как текст), поэтому приложение лежит на GitHub Pages, а функция отдаёт только данные.
- 2026-12-08: GitHub Pages нельзя включить из сборки (`Resource not accessible by integration`): Денис включает их один раз в настройках репозитория (Settings → Pages → Source: GitHub Actions).
- 2026-12-08: в новых проектах Supabase таблицы, созданные через SQL, не выдают права роли `service_role` сами: нужен `grant select, insert, update, delete … to service_role`, иначе функция получает 403.
- 2026-12-08: Telegram принимает токен в адресе запроса, поэтому подставить его через прокси среды нельзя; токен бота лежит в секретах функции Supabase (`TELEGRAM_BOT_TOKEN`), Денис ввёл его сам. Адрес для сообщений бот регистрирует сам при первой проверке сайта.
- 2026-12-08: в ячейках Excel слова бывают перенесены по слогам («Общество- ведение») — `squash` склеивает.
- 2026-12-08: сверка двух файлов как тест: у каждой строки замен преподаватель из «кого заменяет» должен стоять в расписании на эту пару. Тест ловит ошибки разбора обоих форматов сразу.
- 2026-12-08: в листе Excel общее занятие курса записано одной ячейкой, объединённой через колонки нескольких групп; разбор по «своим» колонкам группы его не видит. `readBlock` берёт предмет из любого объединения, начинающегося в этой строке и накрывающего колонку предмета.
- 2026-12-08: пустые пары в Excel помечены знаком «−» (U+2212), а не дефисом: `isNone` знает все виды тире.
- 2026-12-08: непонятная строка файла замен не должна становиться объявлением: объявление на группу скрывает её обычные пары. Объявлением считается только короткая строка, у которой первая ячейка — названия групп; остальное идёт в `unparsed` и показывается как предупреждение.
- 2026-12-08: рассылка идёт через очередь в состоянии (`outbox`), сохраняемую до отправки: при обрыве остаток уходит при следующей проверке. Блокировка бота — колонка `blocked`, а не режим «не присылать».
- 2026-12-08: приложение, оставленное открытым на ночь, должно само перейти на новый день (`state.follow`); сохранённые данные проверяются (`usable`) — иначе старый формат в localStorage даёт пустой экран.
- 2026-12-23: колледж правит файл замен руками, и «-//-» приходит как «-//» и «//-». Бот принимал это за новую группу: 17, 22 и 23 декабря терялись замены (в том числе у РС02-24 — 5 из 9 подписчиков). Правило: всё, что состоит из тире, косых и кавычек, — «та же группа»; строка с группой, которой нет в расписании, идёт в предупреждения (`bindGroups`).
- 2026-12-23: одна замена вместо двух занятий записана строками с объединёнными по вертикали ячейками; `readDocx` повторяет объединённую ячейку в каждой строке, `parseSubs` склеивает такие строки. «нет» в предмете или аудитории — пары не будет. «1 курс» — все группы курса (курс берётся из заголовка листа Excel).
- 2026-12-23: сайт стал писать адреса во встроенных данных как `\u002F…` — время публикации не находилось. Сайт хранит одну запись о заменах и перезаписывает её; старые файлы остаются доступны по адресам.
- 2026-12-23: jsonb меняет порядок полей: сравнивать объект из базы с новым через `JSON.stringify` нельзя (`groupPart` сравнивает значения по порядку). Из-за этого «Замены изменились» приходило всем подряд.
- 2026-12-23: приложение, открытое кнопкой под полем ввода (`KeyboardButton.web_app`), не получает `initData` — так устроен Telegram. Поэтому в адресе кнопки лежит ключ `u=<номер>.<подпись>` (`chatKey`); группы в адресах кнопок быть не должно — старая кнопка возвращала бы прежнюю группу.
- 2026-12-23: примерно 10% вызовов функции Supabase срываются на стороне площадки (503, «connection timeout»). Проверка сайта идёт каждые 5 минут, приложение повторяет запрос само.
- 2026-12-23: журналы Supabase на бесплатном тарифе хранятся сутки, ответы pg_net — 6 часов. История проверок сайта теперь в таблице `sched_log`. Адрес журналов: `GET /v1/projects/<ref>/analytics/endpoints/logs` (ClickHouse SQL, без `*`); прежний `logs.all` удалён.
- 2026-12-23: вторая независимая проверка нашла 48 недочётов, исправлены. Правила, которые из неё следуют:
  - группу строки запоминать до разбора номера пары: иначе ошибка в одной ячейке отдаёт следующие «-//-» соседней группе;
  - короткая строка с номером пары во второй колонке — замена с объединёнными ячейками, а не объявление (`spread` в `subs.ts`);
  - непонятая строка не пропадает: идёт в `unparsed`, предупреждение видят только похожие группы (`mayConcern`);
  - «3,2», «4-2» — половина пары; «1-2» — две пары, если перед ней у группы нет «1/1»;
  - неделя берётся из того заголовка, чья дата выбрана (файл делают из вчерашнего); при споре решает чередование;
  - занятие в Excel может быть объединено через несколько пар (ЛХ02-25с, суббота); цвет, которого нет в подписи, рядом с половиной «верхняя/нижняя» — противоположная неделя (ТМ3, пятница).
- 2026-12-23: сервер. Проверку сайта ведёт одна копия (`lock` в `sched_kv`, место освобождается через 4 минуты). С какого времени сайт не открывается — ключ `down`; через полчаса бот и приложение прямо говорят об этом. Файл, который не скачивается полчаса, объявляется отдельно (`failed`, `unread.gone`). Письма в очереди перед отправкой сверяются с группой и настройками человека; 401/404 от Telegram (меняют токен) письма не выбрасывают. После увеличения `PARSER` перечитываются и файлы, которых на странице уже нет.
- 2026-12-23: приложение. Без свежих данных (старше 5 минут или нет связи) не утверждать, что замен нет. Карточка «Сейчас» не показывается, если обычных пар, скорее всего, нет (`NoFile.doubt`: практика или каникулы).
- 2026-12-23: выбор группы. Важнее последний, где бы его ни сделали: сервер хранит время выбора (`sched_users.grp_at`, миграция `0006`). Приложение шлёт в `/me` поля `group`, `age` (сколько миллисекунд назад выбрали — часы телефона могут врать, поэтому не время, а возраст) `id` (имя выбора, хранится в `sched_users.grp_pick`, миграция `0007`; выбор в боте его стирает) и `over` (id прежних выборов этого телефона, про которые неизвестно, дошли ли они). Ответ сервера — группа, которая в силе. Неотправленный выбор лежит в `sched.push` и уходит, когда появилась связь; стирать его раньше ответа нельзя. Запрос идёт с `keepalive`: доходит, даже если приложение сразу закрыли.
- 2026-12-23: разбор. Строка с номером пары может относиться к нескольким группам, к «1 и 2 курс» и ко «Все группы» (`own` в `subs.ts`): замену получает каждая. Текст в ячейке, объединённой через аудиторию и предмет, — это занятие, а не аудитория.
- 2026-12-23: обновление основного расписания. Сначала переводим подписчиков (`regroup`), потом сохраняем новое расписание: если база не ответила, следующая проверка повторит всё целиком. После смены расписания уже прочитанные замены заново привязываются к группам (`bindGroups`) по исходному виду из файла (`raw`): иначе опечатка в расписании стирала бы замены группы навсегда.
- 2026-12-23: перед выкладкой нового разбора репетировать на копии настоящего состояния с поддельным Telegram: видно, кому ушло бы письмо.
- 2026-12-23: праздники — `src/core/holidays.ts` (указ № 157, Радуница по формуле, переносы вписываются вручную каждый год: `MOVED`).
- Capture verified bug patterns here after each diagnosis (see [[70_Resources/Procedure_Bug_Diagnosis_Loop]]).

## AI OS tools (this workspace)

- `tools/check_agent_health.ps1` — checks wikilinks/secrets/memory freshness/hygiene.
- `tools/check_ai_os_readiness.ps1` — additionally checks entry points/protocol/router/evals/scripts.
- `tools/install_ai_os_scheduled_tasks.ps1` — installs hidden resilient readiness/memory/watcher/Control Center tasks; see `TEMPLATE_SETUP.md` Step 6.
- `tools/install_ai_os_supervisor_linux.ps1` — registers the shared Linux supervisor through `systemd --user`, with XDG Autostart fallback.
- `tools/start_mgimind.ps1` — starts the configured local memory service and waits for its actual readiness endpoint.
- `tools/sync_mgimind.ps1` — imports workspace markdown folders into the memory library (`-Dirs` accepts a comma-joined string; pass it as ONE string across the `powershell.exe -File` boundary).
- `tools/watch_agent_reimport.ps1` — debounced change watcher, autostarted by full setup when memory is configured.
- `tools/run_scheduled_readiness.ps1` — wrapper for scheduled readiness runs (see `TEMPLATE_SETUP.md` Step 6).
- `tools/control-center-app/` — optional native desktop app v0.6.2 for Windows/Linux x86_64 (Rust + Tauri 2; server-rendered HTML over a `dash://` protocol). The packaged platform binary lives in `bin/`; it is read-only over existing notes except explicit append-only captures, and it only accesses the memory library named by this workspace's local config. Build: `cargo build --release`; self-test: `cargo run --release -- --selftest`; visual export: `ai-os-control-center[.exe] --render-pages <output folder>`.
- `tools/ai-os-installer-app/` — Setup 0.4.5 shared source. The current verified Windows packages are 0.4.5; the current published Linux `.deb`/AppImage packages remain 0.4.1 until the shared source is rebuilt and reverified on Linux. Windows bundles NSIS/WebView2; Linux packages bundle verified PowerShell Core, MGI-Mind and codebase-memory binaries.
- `tools/build_ai_os_linux.sh` — reproducible Linux x86_64 build, workspace contract test and artifact checksums. CI runs it on Ubuntu 22.04.

## Links

- [[30_Tech/Tech_Map]]
- [[01_Index/AI_Context]]
- [[40_Decisions/Decision_Log]]
