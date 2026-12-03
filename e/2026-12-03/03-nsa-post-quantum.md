---
date: 2026-12-03
rubric: security
title_ru: АНБ США призвало ускорить переход на постквантовую криптографию
title_en: NSA calls for faster migration to post-quantum cryptography
dek_ru: Ведомство ссылается на новые закрытые сведения и риск отложенной расшифровки, но не заявляет о взломе всей современной криптографии.
dek_en: The agency cites undisclosed findings and future decryption risks, without claiming that all current encryption has been broken.
source: https://t.me/xor_journal/10652
primary_source: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
primary_verified: true
generated: true
---

## Русская версия

Агентство национальной безопасности США [выпустило 2 декабря](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) предупреждение для владельцев, операторов и поставщиков систем национальной безопасности: переход на постквантовую криптографию нужно ускорить. Это адресное указание ведомства для инфраструктуры с долгим сроком службы, а не сообщение о том, что все современные шифры уже взломаны.

В пресс-релизе говорится, что передовые компании поделились с государством новыми открытиями, влияющими на безопасность некоторых применяемых криптографических систем. Технических деталей этих открытий АНБ не приводит. Следовательно, нельзя делать вывод ни о конкретном уязвимом алгоритме, ни о практическом способе массовой расшифровки. Ведомство одновременно напоминает о давно обсуждаемой стратегии «собрать сейчас, расшифровать позже»: злоумышленник может хранить перехваченные данные до появления нужных вычислительных возможностей.

Особенно сложны подписи прошивок и аппаратные корни доверия. Если алгоритм зашит в устройство на годы, обновления программы может не хватить и понадобится замена оборудования. АНБ предлагает сначала провести инвентаризацию криптографических зависимостей, затем оценить риски, составить план миграции и закладывать требования CNSA 2.0 в новые закупки. В опубликованной последовательности действий также названа криптографическая гибкость — возможность обновлять алгоритмы без полной перестройки системы.

Для компаний за пределами американских систем национальной безопасности это полезный сигнал о приоритетах планирования, но не универсальный срок обязательного перехода. Оценивать архитектуру нужно по собственным данным, жизненному циклу устройств и применимым стандартам.

### Почему это важно

Обновить программный сервис обычно проще, чем парк устройств с неизменяемыми ключами и подписями. Ранний учёт таких зависимостей снижает риск дорогой замены позднее, даже пока подробности новых исследований остаются закрытыми.

## English version

The US National Security Agency [issued guidance on December 2](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urging owners, operators and vendors of National Security Systems to accelerate migration to post-quantum cryptography. This is targeted advice for long-lived infrastructure, not an announcement that every present-day cipher has been broken.

The release says frontier companies shared recent findings with the US government that affect the security of some cryptographic systems in use. The NSA provides no technical details about those findings. It would therefore be unwarranted to name a particular compromised algorithm or claim that mass decryption is now practical. The agency also points to the established risk of collecting encrypted traffic today and decrypting it later, once the necessary capabilities exist.

Firmware signatures and hardware roots of trust deserve particular attention. An algorithm embedded in equipment for years may require hardware replacement rather than a software update. The NSA advises organizations to inventory cryptographic dependencies, assess risks, plan migration and specify CNSA 2.0 requirements in new purchases. Its recommended approach also calls for cryptographic agility: the ability to change algorithms without rebuilding an entire system.

For organizations outside US National Security Systems, the statement is a useful planning signal, not a universal legal deadline. They should assess their own information, equipment lifetimes and applicable standards before setting priorities.

### Why it matters

A software service is often easier to update than a fleet of devices with embedded keys and signatures. Finding those dependencies early can reduce costly replacement later, even while the details of the new findings remain undisclosed.
