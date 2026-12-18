---
date: 2026-12-18
rubric: security
title_ru: Google открыла ограниченный доступ к Gemini Titanium для киберзащиты
title_en: Google gives vetted defenders access to Gemini Titanium
dek_ru: Специализированная модель предназначена для поиска и исправления уязвимостей, но доступна только одобренным организациям.
dek_en: The specialized model targets vulnerability research and fixes, with access limited to approved organizations.
source: https://t.me/anti_agi/2414
primary_source: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
primary_verified: true
generated: true
---

## Русская версия

Google [анонсировала](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) 16 декабря Gemini Titanium — специализированную модель для сложных задач кибербезопасности. Мы заметили повод в российском Telegram-канале anti_agi и проверили описание на сайте Google. Компания говорит о поиске уязвимостей, анализе программ, проверке цепочек эксплуатации и подготовке исправлений. Это модель с возможностями двойного назначения, поэтому её распространение устроено иначе, чем доступ к обычному чат-боту.

Сейчас Titanium получают отдельные команды Google и одобренные внешние партнёры через новый уровень программы Fairwind под названием Beacon. Он предназначен для операторов критической инфраструктуры, уполномоченных исследователей безопасности и некоторых государственных организаций. Для участия предусмотрены дополнительная проверка, правила применения и технические ограничения. Доступ через API уже есть у части партнёров; интеграцию с агентом исправления кода CodeMender Google обещает в ближайшие недели. Следовательно, нельзя считать Titanium общедоступной моделью.

В анонсе приводятся результаты тестов и отзывы партнёров, которые обнаруживали серьёзные ошибки в программном обеспечении. Google также сообщает о низкой доле успешных атак на модель через косвенные подсказки в отдельных бенчмарках. Но эти показатели относятся к выбранным тестам и не доказывают, что система не поддаётся другим видам атак или что все найденные уязвимости уже исправлены. Компания не публикует независимый аудит всех описанных результатов.

Titanium должна помогать защитникам доводить работу от обнаружения ошибки до проверенного исправления. При этом решения о проверке систем, раскрытии уязвимостей и применении патчей остаются операционными задачами людей и организаций. Цена для доступного сейчас API указана как $6 за миллион входных и $30 за миллион выходных токенов.

### Почему это важно

Сильные агентные модели становятся инструментом исследователей защиты. Ограниченный доступ и проверка получателей здесь являются частью самого продукта, поскольку одни и те же навыки анализа кода могут использоваться для атаки.

## English version

Google [announced](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) Gemini Titanium on December 16, a specialized model for demanding cybersecurity work. We spotted the story in the Russian Telegram channel anti_agi and verified the description against Google's release. The company describes vulnerability discovery, software analysis, exploit-chain validation, and patching. These are dual-use capabilities, so distribution differs from that of a general chatbot.

For now, selected Google teams and approved external partners receive Titanium through a new tier of the Fairwind program called Beacon. It is designed for critical infrastructure operators, authorized security researchers, and certain government organizations. Applicants face additional vetting, usage rules, and technical safeguards. Some partners already have API access; Google says integration with its CodeMender patching agent will follow in the coming weeks. Titanium should therefore not be treated as a generally available model.

Google's announcement cites tests and partner accounts of finding serious software flaws. It also reports low success rates for indirect prompt-injection attacks in particular benchmarks. Those numbers belong to selected evaluations. They do not prove that the system resists every attack, or that every flaw found in a trial has been fixed. The release does not provide an independent audit of all its performance claims.

Titanium is intended to help defenders carry work from finding a bug through validating a repair. Deciding which systems may be tested, how flaws are disclosed, and when patches are deployed remains an operational responsibility for people and organizations. Google lists current API pricing at $6 per million input tokens and $30 per million output tokens.

### Why it matters

Powerful agent models are becoming tools for defenders. Restricted access and recipient vetting are part of this product because the same code-analysis skills can also support attacks.
