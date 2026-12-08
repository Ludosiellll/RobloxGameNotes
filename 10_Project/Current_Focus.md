---
type: project
status: active
updated: 2026-12-08
tags:
  - project/current
  - ai/context
---

# Current Focus

Keep this note under ~120 lines. It answers one question: what is true about the work *right now*. During weekly maintenance, move finished stories into [[10_Project/Roadmap]], [[30_Tech/Codebase_Map]] or decision notes.

## Now

- 2026-12-08: новое направление — «Расписание»: приложение и бот с расписанием и заменами колледжа. Решение, слова Дениса и разбор файлов колледжа: [[40_Decisions/2026-12-08_Schedule_App]].
- 2026-12-08: прежний проект «Макет» удалён по просьбе Дениса. Код убран из `main` (коммит `2f16835`; всё осталось в истории git), страница-артефакт удалена безвозвратно, заметки убраны. Не удалены и остаются на GitHub: релизы `v0.1.0`–`v0.4.0` с установщиками — из сеанса Claude их удалить нельзя.
- Что сделано по новому проекту: изучена страница колледжа и оба формата файлов; нарисованы два набора вариантов экрана «Сегодня»; Денис выбрал вариант А «Крупные блоки» (https://claude.ai/artifact/HbQVjbo7PeKvsCgHTTkqHG). Кода пока нет.
- Не решено: где размещать серверную часть для уведомлений (см. Open в решении).

## Restrictions

Agents check this section before editing anything. Keep it explicit and dated.

- 2026-11-01: агенты работают только в репозиториях `Ludosiellll/RobloxGame` (код, ветка `main`; имя осталось от прошлого проекта) и `Ludosiellll/RobloxGameNotes` (заметки, ветка `master`).
- Никаких ключей, токенов и паролей в заметках и репозиториях (в том числе ключ GLM).
- Чужой код и модели — только с лицензией, разрешающей использование (MIT, CC0 и подобные).
- 2026-11-22: Денис просит решать всё самому; останавливаться только перед необратимым.

## Next steps

- Claude: разбор файлов колледжа (xlsx, docx, страница) чистыми функциями с тестами; расписание дня с наложенными заменами; экран в стиле варианта А; уведомления.
- Денис: решить, где размещать серверную часть; создать бота в Telegram, когда дойдёт до уведомлений.

## Open questions

- Размещение серверной части: Supabase (какой проект) или GitHub Actions.
- Нужен ли режим для преподавателей (расписание по фамилии).

## Blockers

- Нет блокеров.

## Links

- [[01_Index/AI_Context]]
- [[10_Project/Project_Brief]]
- [[10_Project/Roadmap]]
- [[30_Tech/Codebase_Map]]
- [[60_Tasks/Task_Log]]
- [[70_Resources/Agent_Workflow_Protocol]]
