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

- 2026-12-08: проект «Расписание» только начат; архитектура не утверждена. Замысел: разбор файлов колледжа чистыми функциями (TypeScript), экран расписания в браузере или внутри Telegram, серверная часть следит за страницей колледжа и рассылает уведомления. См. [[40_Decisions/2026-12-08_Schedule_App]].

## Main components

- Пока нет кода.

## Integrations

- Страница колледжа http://www.bobruisk.belstu.by/students/schedule-substitutions и файлы под `/uploads/schedule/` (xlsx, docx).
- Telegram Bot API — в планах, для уведомлений.

## Environments

- Облако Claude: сборка и проверки.
- Размещение серверной части не выбрано.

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
