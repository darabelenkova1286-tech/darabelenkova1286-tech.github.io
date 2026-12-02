---
date: 2026-12-02
rubric: ai
title_ru: Amazon выпустила открытые веса модели Ergo для программирования и агентов
title_en: Amazon releases Ergo open weights for coding and agents
dek_ru: Модель доступна в Bedrock и для самостоятельного запуска, но веса занимают сотни гигабайт, а оценки качества опубликованы самой Amazon.
dek_en: The model is available on Bedrock and for self-hosting, but its weights are large and performance claims come from Amazon.
source: https://t.me/anti_agi/2359
primary_source: https://huggingface.co/Amazon-FMR/Ergo
primary_verified: true
generated: true
---

## Русская версия

Amazon 1 декабря выпустила Ergo — модель для программирования и длительных агентных задач. Повод появился в anti_agi; наличие весов и характеристики мы сверили с [официальной карточкой Amazon на Hugging Face](https://huggingface.co/Amazon-FMR/Ergo) и объявлением AWS о доступности в Bedrock. Модель можно вызывать через облачный сервис или разворачивать самостоятельно, поэтому речь не только о новом закрытом API.

Ergo использует разреженную архитектуру Mixture of Experts. Amazon указывает 1,1 трлн параметров всего и 55 млрд активных на токен, контекстное окно до миллиона токенов и максимальный вывод до 128 тысяч токенов. Большое число параметров не означает, что весь объём участвует в каждом ответе: именно выбор активных экспертов помогает ограничивать вычисления. Но длинный контекст и высокая скорость сами по себе не гарантируют качество ответа на реальной задаче.

Практическое ограничение открытых весов — размер. Основной вариант MXFP4 требует загрузить около 626 ГБ; версии MXFP8 и BF16 занимают ещё больше. Это существенно сложнее обычной установки небольшой локальной модели. Amazon приводит инструкции для SGLang и vLLM, а Bedrock предлагает управляемый запуск с заявленной скоростью свыше 400 выходных токенов в секунду. Режим Turbo с заявленными 2200 токенами пока находится в ограниченном предварительном доступе, поэтому его не стоит считать доступным каждому клиенту.

На карточке перечислены результаты тестов по разработке ПО. Это собственные оценки Amazon, а часть тестов внутренняя; их нужно сопоставлять с независимыми запусками и стоимостью полного решения задачи, включая повторные попытки агента. Лицензия весов называется Amazon Ergo Open Weight License и разрешает коммерческое применение при соблюдении политики допустимого использования. Она отличается от стандартной Apache 2.0, поэтому условия стоит прочесть перед интеграцией.

### Почему это важно

Доступ к весам даёт командам выбор между облаком и собственной инфраструктурой. Реальная конкуренция будет идти не по числу параметров, а по проверяемому качеству кода, скорости на доступном оборудовании и полной цене успешно законченной работы.

## English version

Amazon released Ergo on December 1 as a model for software engineering and long-running agent tasks. We spotted the story in anti_agi and checked the weights and specifications against [Amazon's official Hugging Face model card](https://huggingface.co/Amazon-FMR/Ergo) and AWS's Bedrock availability notice. Developers can call the managed service or deploy the weights themselves; this is more than a new closed API endpoint.

Ergo uses a sparse Mixture of Experts architecture. Amazon lists 1.1 trillion parameters overall, with 55 billion active per token, a context window of up to one million tokens and a maximum output of 128,000 tokens. The full parameter count is not used for every response: routing to active experts is part of how the model controls computation. A large context and fast generation do not by themselves establish answer quality on a real task.

The practical constraint of open weights is their size. The default MXFP4 download is about 626 GB; MXFP8 and BF16 variants are larger. That makes self-hosting a substantially more demanding proposition than installing a small local model. Amazon provides SGLang and vLLM deployment instructions. Bedrock offers a managed option that the company says exceeds 400 output tokens per second. A claimed 2,200-token Turbo mode is still in limited preview, so it should not be treated as generally available.

Amazon's model card reports results on software engineering benchmarks. These are company evaluations, and some tests are internal. Independent runs and the full cost of a completed task, including agent retries, are needed for a useful comparison. The weights use the Amazon Ergo Open Weight License, which permits commercial use subject to an acceptable-use policy. It is not the standard Apache 2.0 license, so adopters should read its terms before integration.

### Why it matters

Downloadable weights give teams a choice between managed cloud inference and their own infrastructure. The meaningful competition will be over reproducible coding quality, speed on available hardware and the total cost of successfully finished work, not parameter count alone.
