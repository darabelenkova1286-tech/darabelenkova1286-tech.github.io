---
date: 2026-12-28
rubric: ai
title_ru: TinyASR выпустила компактные открытые модели распознавания речи
title_en: TinyASR releases compact open speech recognition models
dek_ru: Архивы моделей занимают около 30–38 МиБ и могут работать на устройстве или в браузере.
dek_en: Model downloads are about 30–38 MiB and can run on a device or in a browser.
source: https://t.me/xor_journal/10868
primary_source: https://github.com/dkaraush/tinyasr
primary_verified: true
generated: true
---

## Русская версия

Повод обнаружен 27 декабря в xor_journal и проверен по [репозиторию TinyASR](https://github.com/dkaraush/tinyasr) и странице моделей Telegram на Hugging Face. Разработчики опубликовали библиотеку и квантованные модели для перевода речи в текст. В зависимости от языка сжатый файл модели занимает примерно 30–38 МиБ. Поддерживаются мобильные устройства, обычные компьютеры и запуск в браузере через WebAssembly.

На странице проекта говорится о покрытии 75 языков и их вариантов, в том числе русского. Модели умеют выдавать промежуточный текст во время речи, затем уточнять результат по завершённому фрагменту. В комплекте заявлены знаки препинания, заглавные буквы, временные отметки слов и определение конца реплики. Отдельный компактный компонент определяет язык звучащей речи. Открытый код и файлы моделей дают разработчикам возможность изучить систему и встроить её в собственные приложения.

Основная идея — выполнять распознавание на устройстве. Это может снижать задержку и объём аудио, который приходится отправлять на сервер. Но локальный режим нужно проверять в конкретном приложении: наличие модели с возможностью работы без облака само по себе не гарантирует, что любое использующее её приложение не передаёт записи наружу. Веб-демо и приложение, использующее библиотеку, могут иметь собственные правила обработки данных.

Авторы приводят сравнительные таблицы ошибок распознавания и измерения скорости для разных устройств. Это результаты проекта на выбранных наборах данных и настройках, а не доказательство одинакового качества на шумной записи, в каждом акценте или на любом устройстве. В частности, маленький размер модели не означает, что ей не нужна оперативная память: разработчики называют около 40–46 МБ после загрузки для некоторых вариантов.

### Почему это важно

Компактное распознавание речи расширяет выбор для приложений, которым нужны автономная работа и быстрый отклик. Практическую пригодность следует оценивать по нужному языку, качеству своих записей и условиям обработки аудио.

## English version

We found the story in xor_journal on December 27 and checked it against [TinyASR's repository](https://github.com/dkaraush/tinyasr) and Telegram's model page on Hugging Face. The developers have released a library and quantized models for converting speech to text. Depending on the language, a compressed model download takes roughly 30–38 MiB. The software targets mobile devices, desktop computers, and browsers through WebAssembly.

The project says it covers 75 languages and script variants, including Russian. Its models can show provisional text while someone speaks and refine the result when a segment ends. The package also offers punctuation, capitalization, word timestamps, and end-of-turn detection. A separate small component identifies the spoken language. Public code and model files allow developers to examine the system and integrate it into their applications.

The central idea is on-device recognition. That can reduce latency and the amount of audio that needs to be sent to a server. But privacy depends on the application using the model. A library capable of local inference does not guarantee that every app built around it keeps recordings on the device. A web demo or downstream product may have its own data handling rules.

The developers provide comparisons of recognition errors and speed across selected datasets and devices. These are project-reported measurements under particular settings, not proof of equal performance on noisy recordings, every accent, or all hardware. A small download also does not eliminate memory needs: the developers describe roughly 40–46 MB in memory for some loaded models.

### Why it matters

Compact speech recognition gives developers another option for offline use and quick responses. Its value for a particular product depends on the target language, real recording conditions, device performance, and data handling choices.
