---
date: 2026-12-25
rubric: ai
title_ru: Open Maker предлагает создавать 3D-модели для печати через ИИ-агента
title_en: Open Maker lets AI agents produce editable models for 3D printing
dek_ru: Открытое приложение для Mac и Windows экспортирует STL, 3MF и STEP; часть функций пока обещана на будущее.
dek_en: The open-source Mac and Windows app exports STL, 3MF, and STEP files, with some features still on its roadmap.
source: https://t.me/xor_journal/10855
primary_source: https://afterlight.engineering/open-maker
primary_verified: true
generated: true
---

## Русская версия

Повод обнаружен 25 декабря в xor_journal и проверен по [странице разработчиков Open Maker](https://afterlight.engineering/open-maker) и открытому репозиторию проекта. Afterlight Engineering представила бета-версию приложения, в котором можно описать предмет словами, приложить изображение или эскиз и получить параметрическую 3D-модель. Программа работает на Mac и Windows и взаимодействует с уже используемым ИИ-агентом, например Claude Code, Codex, Cursor или OpenCode.

Важная особенность подхода — размеры модели остаются редактируемыми. Пользователь может попросить изменить деталь текстом, указать на неё в интерфейсе или передвинуть ползунок. История версий позволяет вернуться к прежнему варианту. Готовую конструкцию можно выгрузить в STL и 3MF для 3D-печати или в STEP для дальнейшей работы в CAD. Разработчики также показывают просмотр отдельных деталей и движения механизма, а приложение заявляет о проверках некоторых типичных проблем печати, например нависающих элементов.

Проект размещён с открытым кодом и распространяется как бета. По данным разработчиков, модели и проекты хранятся на компьютере пользователя. При этом генерация зависит от подключённого ИИ-агента: локальная работа интерфейса сама по себе не означает, что запросы к выбранной модели не покидают устройство. Возможности конкретного агента и его условия использования остаются отдельным вопросом.

На сайте есть дорожная карта. Анализ прочности, технические чертежи и некоторые возможности обмена проектами пока обозначены как будущие функции. Разработчики сравнивают Open Maker с Claude 3D Builds, но независимого испытания качества моделей и пригодности сложных изделий к производству в этом анонсе нет.

### Почему это важно

Такие инструменты сокращают путь от идеи до редактируемого чертежа, особенно для любительской печати и быстрых прототипов. Перед изготовлением детали всё равно стоит проверять размеры, устойчивость и ограничения принтера на конкретном проекте.

## English version

We found the story in xor_journal on December 25 and checked it against [Open Maker's developer page](https://afterlight.engineering/open-maker) and public repository. Afterlight Engineering has introduced a beta app that turns a written description, image, or sketch into a parametric 3D model. It runs on Mac and Windows and works with an AI agent the user already has, such as Claude Code, Codex, Cursor, or OpenCode.

The key design choice is that dimensions remain editable. A user can request a change in words, point to a feature in the interface, or move a slider. Version history makes it possible to return to an earlier design. Finished models can be exported as STL or 3MF files for 3D printing, or as STEP files for further CAD work. The developers also show views of separate parts and mechanical movement. The app claims to check for some common print problems, including unsupported overhangs.

The code is public and the software is in beta. According to the developers, projects are kept on the user's computer. Generation still depends on the connected AI agent, however. A locally running interface does not by itself establish that requests to the chosen model stay on the device. The model provider's own capabilities and terms are a separate consideration.

The product page includes a roadmap. Strength analysis, technical drawings, and some sharing features are described as future work. The makers position Open Maker against Claude 3D Builds, but the announcement does not contain independent tests of design quality or the manufacturability of complex parts.

### Why it matters

Tools like this can shorten the route from an idea to an editable design, especially for hobby printing and quick prototypes. Actual parts still need checks against the printer, materials, dimensions, and loads involved in each project.
