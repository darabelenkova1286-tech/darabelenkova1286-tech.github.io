---
date: 2026-12-28
rubric: security
title_ru: Google ограничивает использование Gemini для взлома распространённой криптографии
title_en: Google adds Gemini safeguards against breaking widely used cryptography
dek_ru: Ограничения начали внедрять в Carbon и Neon; компания обещает сохранить помощь защитникам и обучению.
dek_en: The rollout begins with Carbon and Neon while Google says defensive and educational uses should remain available.
source: https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/
primary_source: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
primary_verified: true
generated: true
---

## Русская версия

Повод обнаружен в TechCrunch и сверён с [сообщением Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) от 27 декабря. Компания начала вводить специальные ограничения для своих новых моделей Gemini Carbon и Neon. Их цель — затруднить применение моделей для подрыва широко используемых криптографических схем. Это объявление о настройке продукта и правил использования, а не свидетельство, что какая-то конкретная схема уже взломана Gemini.

DeepMind собирается дополнить политику запрещённого использования: в ней будет яснее сказано, что нельзя применять модели для снижения безопасности распространённой криптографии. Одновременно компания разворачивает технические фильтры для запросов о взломе таких схем, ослаблении математических предположений, на которых они основаны, и некоторых результатах теории сложности, влияющих на криптографию. Насколько эффективно фильтры будут отличать опасный запрос от научного, пока не показано в независимой оценке.

Разработчик подчёркивает, что специалисты по защите должны сохранить возможность переводить системы на постквантовые алгоритмы, проверять код и применять криптографические библиотеки. Учебные вопросы и работа над математическими доказательствами, по словам компании, тоже остаются допустимыми. Это существенно, потому что одни и те же знания могут понадобиться и для поиска слабостей, и для их устранения. DeepMind признаёт риск излишних отказов и обещает дорабатывать систему.

Контекст решения — обсуждение перехода на постквантовую криптографию и потенциальной роли ИИ в криптоанализе. Однако публикация не раскрывает технических деталей новых фильтров, конкретных результатов их испытаний или перечня алгоритмов, на которые они распространяются. Пользователи и исследователи смогут судить о практическом эффекте лишь по поведению моделей и последующим проверкам.

### Почему это важно

Когда ИИ помогает исследовать математические основы защиты данных, граница между полезным и вредным запросом становится особенно трудной. Объявление Google задаёт направление защиты, но реальную точность новых ограничений ещё предстоит проверить.

## English version

We found the story at TechCrunch and checked it against [Google DeepMind's December 27 announcement](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/). The company has started rolling out dedicated safeguards for its newer Gemini Carbon and Neon models. It wants to make the models harder to use for undermining widely deployed cryptographic schemes. This is a product and policy change, not evidence that Gemini has already broken a particular scheme.

DeepMind plans to clarify its prohibited-use policy so that using its models to reduce the security of common cryptography is explicitly forbidden. At the same time, it is deploying technical controls against requests to break those schemes, weaken the mathematical assumptions behind them, or produce certain complexity-theory results with cryptographic consequences. No independent assessment of how well the new controls distinguish harmful requests from legitimate research is included in the announcement.

The company says defenders should still be able to use Gemini to migrate software to post-quantum cryptography, review code, and work with cryptographic libraries. Educational questions and assistance with mathematical proofs should also remain supported. That distinction matters because the same knowledge can be used both to discover weaknesses and to repair them. DeepMind acknowledges the possibility of unnecessary refusals and says it will refine the safeguards.

The broader context is a push toward post-quantum encryption and concern about AI-assisted cryptanalysis. But the post gives no detailed design of the filters, independent test results, or list of affected algorithms. Their practical effect will become clearer only through model behavior and subsequent evaluation.

### Why it matters

As AI helps investigate the mathematics that protects digital systems, deciding which requests are defensive becomes harder. Google's announcement establishes its intended boundary; the precision of the safeguards still needs to be demonstrated.
