---
type: tech
status: draft
updated: 2026-11-22
tags:
  - tech/map
---

# Tech Map

Technical map of the project: architecture, components, integrations, environments, tools. Implemented reality lives in [[30_Tech/Codebase_Map]]; this note holds the architecture-level picture.

## Architecture

- 2026-12-08: «Расписание» состоит из трёх частей. Серверная функция в Supabase каждые 10 минут (6:00–22:50 по Минску) читает страницу колледжа, разбирает файлы и хранит результат в Postgres; она же отвечает боту и отдаёт данные приложению. Приложение — статическая страница на GitHub Pages, открывается внутри Telegram и считает расписание дня у себя, теми же функциями, что и сервер. Бот в Telegram — команды и рассылка о новых заменах.
- Решение и разбор форматов файлов: [[40_Decisions/2026-12-08_Schedule_App]].

## Main components

- TypeScript 7, Vite 8, Vitest 5, esbuild (сборка серверной части), fflate (zip). Без UI-фреймворка.
- Playwright с Chromium из окружения — снимки приложения.

## Integrations

- Страница колледжа http://www.bobruisk.belstu.by/students/schedule-substitutions и файлы под `/uploads/schedule/`.
- Supabase: проект `raspisanie` (id `uqgmrekwgafdmcnknqlr`, регион eu-west-1) в отдельном аккаунте Дениса; функция `sched`, таблицы `sched_kv`, `sched_users`, задание pg_cron `sched-tick` (вызывает функцию через pg_net).
- Telegram Bot API: бот создан Денисом, токен — в секретах функции.

## Environments

- Облако Claude: сборка и проверки.
- Прод: функция `https://uqgmrekwgafdmcnknqlr.supabase.co/functions/v1/sched/…`, приложение — GitHub Pages репозитория `Ludosiellll/RobloxGame`.

## Tools

- IDE / AI agents: which are used in this project.
- Documentation: this workspace.
- Skills: bundled set in `template-skills/` (see [[70_Resources/Agent_Skills_Roadmap]] and the manifest).
- Agent workflow: [[70_Resources/Agent_Workflow_Protocol]]; auto-capture: [[70_Resources/Agent_Context_Automation]].
- Memory layer (optional): [[70_Resources/MGI_Mind_Local_Setup_Template]].
- Native app (optional, Windows): `tools/control-center-app/` — a control panel over the same notes/checks; prebuilt binary bundled, see [[30_Tech/Codebase_Map]] and `TEMPLATE_SETUP.md`.

## Links

- [[30_Tech/Codebase_Map]]
- [[10_Project/Project_Brief]]
- [[20_Domain/Domain_Map]]
- [[40_Decisions/Decision_Log]]
