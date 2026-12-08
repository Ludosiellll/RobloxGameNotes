---
type: person
status: active
updated: 2026-12-08
tags:
  - people
  - ai/context
  - preferences
---

# User Working Profile

## Summary

Денис operates the AI agents in this workspace. This note records only working preferences and stable interaction style, so agents can help without re-learning it every session. Keep it honest and short; it is not a biography.

## Working Preferences

Replace the examples with what is true for you:

- Prefers direct, pragmatic answers without filler and without artificial agreement.
- For technically complex topics: first explain in plain language (what it means, why it matters, what happens if it breaks), then give commands/details.
- Expects the agent to argue against bad decisions once, to the point, with reasons.
- Values speed, but not at the cost of verifying critical facts, security, or result quality.
- Prefers the agent to take reasonable steps autonomously rather than stopping at suggestions.
- 2026-11-06: Денис отменил согласование задач: «делай все задачи без остановки, не спрашивая и будущие тоже». Останавливаться только перед необратимым или опасным действием.
- Пишет и ждёт ответы на русском, коротко и по делу.
- У Дениса только веб-версия Claude: программ для разработки на ПК нет, всё собирается и проверяется в облаке.

## Design Preferences (if the project has UI)

- 2026-11-22: интерфейс должен выглядеть «максимально не иишно» и «очень круто»: без шаблонных тёмных панелей, градиентов и стекла.
- 2026-11-22 (позже в тот же день), слова Дениса о версии 0.3.0 с «макетной» темой: «слишком иишно выглядит анимация да и в целом видно что приложение ии делал (из-за шрифтов, специфического расположения), надписи "готово" и тому подобного». Что он назвал сам: шрифты, расположение, анимация обучения, надписи вроде «ГОТОВО».
- Вывод Claude из этого (толкование, не слова Дениса): для Дениса «не иишно» значит «как обычная программа», а не «с авторской темой». Делать привычную раскладку и системный шрифт; не добавлять подгружаемые «дизайнерские» шрифты, плавающие панели необычной формы, штампы, рисованные подсказки, надписи заглавными и восторженные подписи. (Проект, к которому это относилось, удалён 2026-12-08.)
- 2026-12-08, проект «Расписание» (экран телефона): первый набор из четырёх вариантов — простой список, день по часам, тёмное табло, строгая чёрно-белая сетка — Денис отверг целиком: «этот дизай вообще не нравится», «все 4 варианта ужасные». Из второго набора выбрал вариант А: «первый вариант лучший (А)» — светло-серый фон, белые блоки с большими скруглениями, крупный жирный текст, жёлтый блок «сейчас идёт». Остальные три во втором наборе: тёмный с лаймовым блоком, пастельные цветные блоки, «как в айфоне».
- Толкование Claude (не слова Дениса): сухой «канцелярский» вид для телефона ему не подходит так же, как и «тематический»; нравится уверенный вид массовых приложений — крупно, ярко, один сильный акцент.
- Example: dislikes generic AI-looking UI — dark template dashboards, gratuitous gradients, glassmorphism, decorative effects without meaning.
- Example: data displays must carry honest labels: real vs demo data, source, verification status.

## AI Tool Preferences

- Which agents are in use (e.g. Claude Code, Codex, Cursor) and which one is primary.
- Cost/token sensitivity: when heavy models are acceptable.
- Preferred verification style: tests, screenshots, smoke checks.

## Risk Sensitivities

- Secrets, API keys, passwords and customer data must never be saved in notes or public places.
- Note any project-specific boundaries (e.g. public demos require hardened auth; internal vs external communication roles — see [[01_Index/People]]).

## How Agents Should Work With Денис

- Start with the concrete conclusion, then the reasoning and the next step.
- When choosing between options, give a recommendation, not a neutral list.
- If the task is feasible, carry it to the end: changes, verification, context update.
- If data is missing, first look in the workspace/code/files; ask only when no safe hypothesis exists.
- After a major task, update the workspace per [[70_Resources/Agent_Context_Automation]] and [[70_Resources/AI_Context_Quality_Guide]].

## Links

- [[01_Index/People]]
- [[70_Resources/AI_Operating_System]]
- [[70_Resources/Agent_Context_Automation]]
