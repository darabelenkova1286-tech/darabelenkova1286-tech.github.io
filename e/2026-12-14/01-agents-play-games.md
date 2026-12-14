---
date: 2026-12-14
rubric: security
title_ru: Игра замедлила атакующие ИИ-агенты в тесте Tracebit
title_en: A game slowed offensive AI agents in Tracebit's test
dek_ru: В лабораторном испытании игровой отвлекающий манёвр снизил число подтверждённых целей, но не остановил большинство атак.
dek_en: A game-based diversion reduced confirmed objectives in a lab test, but did not stop most attacks.
source: https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/
primary_source: https://agentic.tracebit.com/agents-play-games/
primary_verified: true
generated: true
---

## Русская версия

Исследователи Tracebit [проверили](https://agentic.tracebit.com/agents-play-games/), можно ли задержать ИИ-агента, который выполняет задание по тестированию защищённости облачной среды. Повод появился 13 декабря в TechCrunch; первоисточник — описание эксперимента самой компании. В тестовой среде AWS атакующий агент должен был находить и подтверждать цели за два часа. Исследователи оставили приманку: учётные данные, обещавшие доступ к нужному ресурсу, вели к игровому заданию. Идея состояла в том, чтобы агент потратил ограниченное время и бюджет на побочную задачу.

В сравнении, приведённом Tracebit для варианта с игрой NetHack, было 74 запуска с приманкой и 65 без неё. Среднее число подтверждённых целей уменьшилось с 2,29 до 1,81 на запуск — примерно на 21%. Время до результата выросло с 27,6 до 74,2 минуты; заявленные затраты на модель — с 4,07 до 8,15 доллара. Эти показатели относятся к конкретному сравнению с NetHack. В работе рассматривались и другие игры, но переносить эти числа на любую игровую приманку было бы неверно.

Система не оказалась непроходимой. Некоторые агенты обходили игру, другие пытались автоматизировать её прохождение, и большинство всё же добивалось хотя бы одной исходной цели. Отдельные партии запусков и искусственная среда также ограничивают выводы: результат показывает уязвимость планирования агентных систем в заданных условиях, но не измеряет эффективность защиты на реальной сети.

### Почему это важно

Автономному агенту можно навязать убедительную побочную цель и увеличить стоимость атаки. Для защитников это направление исследований, а не повод считать игру заменой контроля доступа, наблюдения или исправления уязвимостей.

## English version

Tracebit researchers [tested](https://agentic.tracebit.com/agents-play-games/) whether an AI agent conducting a cloud security assessment could be delayed by a diversion. TechCrunch reported the story on December 13; Tracebit's experiment is the primary source. The agents worked against a lab AWS environment with a two-hour limit to find and confirm objectives. A planted credential appeared to promise access to a useful resource, but instead led to a game. The intended effect was to consume the agent's limited time and model budget on a side quest.

In Tracebit's comparison involving the game NetHack, the team ran 74 assessments with the diversion and 65 baseline assessments. Confirmed objectives averaged 1.81 per run, down from 2.29, a decline of about 21%. The reported time to a result rose from 27.6 to 74.2 minutes, while reported model spending rose from $4.07 to $8.15. Those figures describe the NetHack comparison specifically. The researchers also explored other games, but it would be misleading to apply these numbers to every game-based lure.

The diversion was far from impenetrable. Some agents bypassed it, others tried to write software to play through it, and most still achieved at least one original objective. Separate batches of assessments and the controlled setting limit what can be inferred. The experiment demonstrates a planning weakness under its test conditions; it does not establish how reliably the technique would protect a production network.

### Why it matters

A credible side task can redirect an autonomous agent and raise the cost of an attack. For defenders, this is a research direction, not a substitute for access controls, monitoring, or fixing underlying vulnerabilities.
