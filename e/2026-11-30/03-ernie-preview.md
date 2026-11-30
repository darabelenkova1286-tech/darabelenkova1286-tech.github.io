---
date: 2026-11-30
rubric: ai
title_ru: Baidu открыла веса промежуточной версии ERNIE 5.5 Flash Preview
title_en: Baidu releases weights for the intermediate ERNIE 5.5 Flash Preview
dek_ru: Модель с разреженной архитектурой и контекстом до миллиона токенов опубликована как предварительный чекпойнт, а не финальный релиз.
dek_en: The sparse model offers a one-million-token context but is explicitly an unfinished preview checkpoint.
source: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
primary_source: https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview
primary_verified: true
generated: true
---

## Русская версия

Baidu на прошлой неделе [опубликовала веса ERNIE 5.5 Flash Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) в собственном репозитории Hugging Face. Это версия после дополнительного обучения на базе ранее выпущенной ERNIE 5.5 Flash Base. Компания прямо называет её промежуточным чекпойнтом: доработка продолжается, а некоторые способности могут уступать ожиданиям от финального выпуска. Поэтому название Preview здесь отражает реальный статус модели.

По карточке разработчика, это текстовая модель с архитектурой Mixture of Experts: 280 млрд параметров всего и около 14 млрд активных на каждый токен. Контекстное окно заявлено до 1 048 576 токенов. Большой контекст позволяет подавать модели объёмные документы или историю работы агента, но сама длина окна не доказывает, что ответы по далёким частям текста всегда будут точными. Для такого вывода нужны отдельные проверки на конкретных задачах.

Baidu предлагает несколько наборов весов. Основной репозиторий содержит экспертов в компактном формате FP4 и дополнительную головку DSpark для ускорения генерации; есть варианты FP8 и BF16. Компания рекомендует BF16 для дообучения и указывает, что на оборудовании без поддержки нужных FP4-операций разумнее использовать другой вариант. В карточке приведены инструкции для запуска через vLLM и SGLang, так что это доступные для развёртывания файлы, а не только закрытый API.

Лицензию важно читать внимательно. Для весов Preview указана Apache 2.0, но Baidu отдельно отмечает, что базовая ERNIE 5.5 Flash Base остаётся под собственной лицензией. Показатели на программных и агентных тестах в карточке в значительной части получены самой компанией; их стоит проверять независимо. Опубликованные демонстрации длительной работы показывают предполагаемые сценарии, но не заменяют воспроизводимую оценку качества.

### Почему это важно

Открытые веса дают исследователям и разработчикам возможность запускать и проверять модель в своей инфраструктуре. Главный вопрос теперь — насколько заявленные скорость, работа с длинным контекстом и агентные навыки сохраняются в независимых испытаниях и при доступных бюджетах на вычисления.

## English version

Baidu [published the ERNIE 5.5 Flash Preview weights](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) in its Hugging Face repository last week. The release is a post-trained version of the earlier ERNIE 5.5 Flash Base. Baidu explicitly describes it as an intermediate checkpoint: training continues, and some capabilities may not yet meet the standard of the eventual full release. The word Preview therefore describes a meaningful limitation, not just a brand label.

According to the developer's model card, this is a text-only Mixture of Experts model with 280 billion parameters overall and about 14 billion active for each token. Its advertised context length is 1,048,576 tokens. A large window makes it possible to submit substantial documents or an agent's longer work history, but the window size alone does not establish that the model will reliably retrieve or reason over every distant passage. That requires task-specific evaluation.

Baidu offers several weight variants. The default repository uses compact FP4 expert weights and includes a DSpark draft head intended to accelerate decoding. FP8 and BF16 versions are also available. The company recommends BF16 for fine-tuning and points users without suitable FP4 hardware toward other variants. The model card includes deployment instructions for vLLM and SGLang, so the release consists of files developers can run rather than access to a closed API alone.

Licensing deserves a careful read. The Preview weights are listed under Apache 2.0, while Baidu says the underlying ERNIE 5.5 Flash Base remains under a different, model-specific license. Many benchmark figures on the model card come from Baidu's own evaluations; independent reproduction would be useful. Long-running task demonstrations indicate intended uses, but are not a substitute for repeatable testing across applications.

### Why it matters

Downloadable weights allow researchers and developers to run and inspect the model on their own infrastructure. The open question is whether its reported speed, long-context handling and agent performance hold up in independent tests and at realistic compute budgets.
