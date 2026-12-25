---
date: 2026-12-25
rubric: security
title_ru: Исследователи нашли скиммер на странице оплаты DigiCert
title_en: Researchers find a card skimmer on DigiCert's checkout page
dek_ru: Sansec связывает заражение с подменённым скриптом стороннего сервиса перевода.
dek_en: Sansec traces the compromise to a modified script in a third-party translation service.
source: https://t.me/antiinfosec/347
primary_source: https://sansec.io/research/quickfetch-supply-chain-attacks
primary_verified: true
generated: true
---

## Русская версия

Повод обнаружен в канале antiinfosec и сверён с [расследованием Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks), опубликованным 22 декабря. Специалисты сообщили, что в тот день обнаружили вредоносный код на странице оплаты DigiCert, компании, выпускающей сертификаты TLS. Код был предназначен для перехвата данных платёжных карт во время оформления заказа. Sansec относит его к серии атак группы, которую называет QuickFetch.

По версии исследователей, входной точкой стал сервис перевода OneLink. Злоумышленники изменили настройки, загружаемые магазином DigiCert, так что браузер получал дополнительный скрипт. Он проверял адрес страницы и активировался именно на этапе оплаты. Затем через соединение WebRTC запрашивал скиммер с сервера атакующих, а собранные данные передавал обратно в зашифрованном виде. Такой способ усложняет обнаружение системами, которые наблюдают только обычные веб-запросы.

Sansec связывает несколько случаев по общему ключу шифрования, серверам и регистрации доменов. В отчёте упомянуты и другие сайты, в том числе Barnes & Noble. Это исследовательская атрибуция, а не утверждение, что у всех перечисленных компаний скомпрометированы основные системы. Описание DigiCert относится к странице покупки сертификатов; доказательств нарушения системы выпуска сертификатов из него не следует.

Исследователи показывают работу вредоносной цепочки по найденному коду. Однако сам отчёт не устанавливает число затронутых покупателей или подтверждённых случаев кражи денег. Поэтому масштабы последствий остаются отдельным вопросом. Для владельцев сайтов эпизод демонстрирует риск скриптов сторонних сервисов, которые выполняются на платёжной странице и могут измениться вне основного репозитория магазина.

### Почему это важно

Даже площадка, продающая средства защиты соединений, зависит от безопасности компонентов своего магазина. Проверять нужно весь код, который браузер исполняет при оплате, включая скрипты партнёров и каналы передачи данных за пределами обычного HTTP.

## English version

We spotted this story in antiinfosec and checked it against [Sansec's investigation](https://sansec.io/research/quickfetch-supply-chain-attacks), published on December 22. Its researchers say they found malicious code that day on the checkout page of DigiCert, a company that issues TLS certificates. The code was designed to capture payment card details as customers completed purchases. Sansec links it to a campaign by a group it calls QuickFetch.

According to the researchers, the entry point was the OneLink translation service. Attackers changed settings loaded by DigiCert's shop so that a customer's browser fetched an additional script. The script checked the page address and activated at checkout. It then used a WebRTC connection to retrieve a card skimmer from an attacker-controlled server and sent captured data back in encrypted form. That method can be missed by defenses that watch only ordinary web requests.

Sansec links multiple incidents through a shared encryption key, servers, and domain registrations. Its report lists other sites, including Barnes & Noble. This is a research attribution, not evidence that every listed company's core systems were compromised. The DigiCert finding concerns the certificate store's payment page; it does not establish a breach of the system that issues certificates.

The investigators explain the malicious chain through code they found. Their report does not establish how many shoppers were affected or confirm a number of resulting financial losses. The scale of harm is therefore still uncertain. For site operators, the episode illustrates the risk of outside scripts that run on a payment page and can change independently of the shop's main codebase.

### Why it matters

Even a seller of technology used to secure connections depends on the security of its own storefront components. Checking a payment page means accounting for all code a browser executes there, including partner scripts and data paths outside normal HTTP traffic.
