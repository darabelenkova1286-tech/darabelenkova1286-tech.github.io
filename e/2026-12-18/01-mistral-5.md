---
date: 2026-12-18
rubric: ai
title_ru: Mistral выпустила две открытые модели пятого поколения
title_en: Mistral releases two fifth-generation open-weight models
dek_ru: Nano и Flash доступны в предварительной версии; компания делает ставку на компактность и самостоятельное размещение.
dek_en: Nano and Flash are available in preview, with size and self-hosting central to Mistral's pitch.
source: https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/
primary_source: https://mistral.ai/news/mistral-5/
primary_verified: true
generated: true
---

## Русская версия

Французская Mistral [представила](https://mistral.ai/news/mistral-5/) 17 декабря семейство Mistral 5: модели Nano и Flash. Об анонсе мы узнали из TechCrunch и сверили параметры с публикацией разработчика. Обе модели доступны в предварительной версии: веса можно скачать, а сами модели — попробовать через сервисы Mistral и партнёров. Это запуск для экспериментов и внедрения с оговорками, а не утверждение о завершённой стабильной версии.

Nano содержит 95 миллиардов параметров, из которых при обработке токена активны около 7 миллиардов. По словам Mistral, модель помещается на одном ускорителе NVIDIA Hopper. Более крупная Flash имеет 422 миллиарда параметров и около 24 миллиардов активных. Оба варианта созданы совместно с NVIDIA и относятся к архитектуре, в которой для каждого запроса используется часть общей модели. Разница важна для стоимости вычислений, хотя реальная скорость зависит от оборудования, длины запроса и способа размещения.

Компания делает акцент на задачах программирования и агентной работе. В собственной проверке на 200 задачах, составленных из ранее слитых изменений внутреннего репозитория и исключённых из обучения, Flash решила 77% задач с первой попытки. Такая оценка полезна для понимания подхода Mistral, но не заменяет независимую проверку на рабочих задачах других организаций. Сравнения с конкурентами в пресс-материале тоже следует читать с учётом выбранных тестов и настроек.

Веса распространяются по Mistral Ecosystem Open-Weight 5 — модифицированной MIT-лицензии с условиями для крупных коммерческих пользователей и провайдеров моделей. Поэтому «открытые веса» не означают отсутствие любых ограничений. Предварительные тарифы API начинаются с $0,105 за миллион входных токенов для Nano и $0,21 для Flash.

### Почему это важно

Новые модели расширяют выбор для команд, которым нужно разворачивать ИИ на своей инфраструктуре и контролировать расходы. Окончательный вывод об их качестве потребует независимых испытаний после предварительного запуска.

## English version

French AI company Mistral [introduced](https://mistral.ai/news/mistral-5/) the Mistral 5 family on December 17: Nano and Flash. We found the announcement through TechCrunch and checked the specifications against Mistral's own release. Both models are in preview. Their weights can be downloaded, and they can be tried through Mistral and partner services. This is a launch for testing and deployment with caveats, rather than a claim that the models have reached a final stable release.

Nano has 95 billion total parameters, with about 7 billion active for a given token. Mistral says it can run on a single NVIDIA Hopper accelerator. The larger Flash has 422 billion total parameters and about 24 billion active. Both were developed with NVIDIA and use an architecture that activates only part of the full model for each request. That distinction matters for compute costs, although actual speed depends on hardware, prompt length, and deployment choices.

Mistral emphasizes coding and agent work. In its internal evaluation of 200 tasks derived from merged changes to its own codebase and held out from training, Flash solved 77% on the first attempt. The test helps explain Mistral's approach but cannot replace independent evaluation on other organizations' work. Claims comparing the new models with rivals likewise depend on the chosen benchmarks and settings.

The weights use the Mistral Ecosystem Open-Weight 5 license, a modified MIT license with conditions for large commercial users and model hosting providers. “Open-weight” therefore does not mean unrestricted use. Preview API pricing starts at $0.105 per million input tokens for Nano and $0.21 for Flash.

### Why it matters

The models give teams that want to host AI on their own infrastructure another choice on performance and cost. Their quality across real workloads still needs independent testing beyond the preview release.
