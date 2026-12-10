---
date: 2026-12-10
rubric: ai
title_ru: Ideogram выпустила локальную модель 4.6 Dev для генерации и правки изображений
title_en: Ideogram releases 4.6 Dev for local image generation and editing
dek_ru: Девятимиллиардную модель можно запускать локально, но веса имеют отдельные коммерческие ограничения.
dek_en: The nine billion parameter model runs locally, but its weights carry separate commercial restrictions.
source: https://t.me/xor_journal/10703
primary_source: https://ideogram.ai/models/4.6-dev/
primary_verified: true
generated: true
---

## Русская версия

Ideogram [представила](https://ideogram.ai/models/4.6-dev/) 4.6 Dev — модель для генерации и редактирования изображений, которую можно запускать на собственном оборудовании. В ней около 9,3 миллиарда параметров. Компания перечисляет работу с текстовыми запросами, референсами из нескольких изображений и правку существующей картинки. Заявленное максимальное разрешение — 4096 × 4096 пикселей. Новость заметили в xor_journal; технические характеристики и условия доступа сверены с материалами Ideogram.

Требования к памяти зависят от формата весов: примерно 38 ГБ для bf16, 21 ГБ для fp8 и 14 ГБ для nf4. Поэтому квантованную версию можно разместить на видеокарте с 24 ГБ памяти, хотя скорость и качество будут зависеть от устройства и режима запуска. Код проекта [размещён на GitHub](https://github.com/ideogram-oss/ideogram4.6). Для получения весов на Hugging Face нужно принять условия доступа; простое наличие репозитория не означает, что любой вариант модели свободно доступен без условий.

Здесь особенно важна лицензия. Код опубликован под Apache 2.0, но веса имеют отдельные правила: коммерческое применение разрешено компаниям с годовой выручкой меньше одного миллиона долларов; для остальных требуется иное соглашение. Поэтому привычное слово «открытая» описывает доступность кода и части весов, но не даёт универсального права использовать модель в любом бизнесе. Перед внедрением условия следует читать именно для весов.

Некоторые сравнения, появившиеся вокруг анонса, относятся к облачному продукту Ideogram 4.6 Precise Edit. Это не тот же объект, что локальная 4.6 Dev. Нельзя переносить место облачного сервиса в тесте многошагового редактирования на только что опубликованные веса без отдельного измерения.

### Почему это важно

Локальный запуск даёт студиям и разработчикам больше контроля над изображениями и данными. Но для реального выбора модели нужны собственные тесты качества, скорость на доступном оборудовании и проверка лицензии. Одного заявления о разрешении 4K для этого недостаточно.

## English version

Ideogram [introduced](https://ideogram.ai/models/4.6-dev/) 4.6 Dev, an image generation and editing model that can run on a user's own hardware. It has roughly 9.3 billion parameters. The company lists text prompts, references from multiple images, and edits to existing pictures among its capabilities. The stated maximum resolution is 4096 by 4096 pixels. The story appeared in xor_journal; specifications and access terms were checked against Ideogram's own materials.

Memory requirements depend on the weight format: approximately 38 GB for bf16, 21 GB for fp8, and 14 GB for nf4. A quantized version can therefore fit on a 24 GB graphics card, although speed and output quality will vary with the hardware and configuration. The project [code is on GitHub](https://github.com/ideogram-oss/ideogram4.6). Accessing the weights on Hugging Face requires accepting its terms. A public code repository does not mean every model variant is available without conditions.

The license distinction is especially important here. The code is under Apache 2.0, while the weights have separate terms: commercial use is allowed for businesses with less than one million dollars in annual revenue, and larger businesses need another agreement. Calling the release open describes access to code and certain weights, but does not confer an unrestricted right to deploy it in every commercial product. Teams should read the weight license before adoption.

Some comparisons circulating with the launch concern the hosted Ideogram 4.6 Precise Edit product. That is not the same object as locally released 4.6 Dev. A ranking earned by the hosted product on a multistep editing benchmark cannot be assigned to these downloadable weights without a separate measurement.

### Why it matters

Local inference gives studios and developers more control over images and data. A real purchasing or deployment decision still needs tests of quality, speed on available hardware, and license compliance. A 4K resolution claim alone cannot settle those questions.
