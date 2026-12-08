---
type: tech
status: active
updated: 2026-11-22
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
| Расписание | Приложение и бот с расписанием и заменами колледжа (кода пока нет) | GitHub `Ludosiellll/RobloxGame`, ветка `main` | — |

## Structure of the product repo

Проверено на коммите `2f16835` (2026-12-08): в ветке только `README.md`, `CLAUDE.md`, `.gitignore`. Прежний проект «Макет» удалён, его код — в истории git до `d159ed3`.

## Commands

- Пока нет.

## Gotchas / known failure modes

- 2026-11-22: из облака Claude нельзя отправлять теги и удалять ветки и релизы (403), `gh` не авторизован; списки запусков, шаги и релизы публичного репозитория читаются через `https://api.github.com/repos/Ludosiellll/RobloxGame/...` без входа.
- 2026-11-22: артефакт Claude отдаёт только обычные веб-типы файлов; `<a download>` в нём не работает — файл сохраняется через возможность `downloads`.
- 2026-11-22: проверку страницы «как у пользователя» делает навык `artifact-emulator`.
- 2026-11-22: независимая проверка кода отдельным агентом после крупной порции работы каждый раз находила настоящие ошибки, которых не ловили тесты; после переделки раскладки отдельно проверять телефон, клавиши и малые окна.
- 2026-12-08: сайт колледжа открывается по `http://`, из облака Claude доступен. Разбор форматов его файлов — в [[40_Decisions/2026-12-08_Schedule_App]].
- 2026-12-08: создание нового проекта Supabase из сеанса Claude блокируется защитой; использовать можно только то, что разрешит Денис.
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
