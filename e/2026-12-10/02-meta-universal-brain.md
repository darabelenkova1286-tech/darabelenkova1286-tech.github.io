---
date: 2026-12-10
rubric: ai
title_ru: Meta открыла исследовательскую модель для нескольких видов сигналов мозга
title_en: Meta opens a research model for several kinds of brain signals
dek_ru: Universal Brain Model объединяет пять методов измерения, но её результаты пока относятся к исследовательским тестам.
dek_en: Universal Brain Model spans five recording methods, while its reported results remain research benchmarks.
source: https://t.me/anti_agi/2386
primary_source: https://github.com/facebookresearch/universal-brain
primary_verified: true
generated: true
---

## Русская версия

Исследователи Meta FAIR [опубликовали](https://github.com/facebookresearch/universal-brain) код, веса и описание Universal Brain Model. Это попытка обучить одну базовую модель представлениям, полученным разными способами измерения активности мозга. В проект включены электроэнцефалография (EEG), магнитоэнцефалография (MEG), внутричерепная электрофизиология (iEEG), функциональная МРТ (fMRI) и функциональная спектроскопия ближнего инфракрасного диапазона (fNIRS). У методов разные временные и пространственные свойства, поэтому модель использует отдельные входные слои, а затем общую архитектуру.

Команда сообщает о предварительном обучении на 113 тысячах часов записей. Для оценки она собрала NeuralBench: 74 задачи и сравнение с 60 моделями. По данным самих авторов, Universal Brain Model заняла первое место на каждом типе устройства в их наборе тестов. Это утверждение о конкретном исследовательском бенчмарке; оно не доказывает превосходство для всех больниц, пациентов или экспериментальных протоколов. Независимую проверку на других наборах данных ещё предстоит провести.

Опубликованы контрольные точки размеров xtiny, tiny, small и base. Упомянутая в материалах большая версия на 308 миллионов параметров пока не выложена. Авторы также уточняют, что доступные веса обучались на подмножестве исследований, поэтому цифры из работы и доступный для скачивания комплект не следует считать одним и тем же результатом. Код распространяется по MIT, а веса — по CC BY-NC 4.0, то есть с ограничением на коммерческое использование. Потенциальным пользователям стоит отдельно проверить условия каждого компонента.

### Почему это важно

Общий подход может упростить перенос методов анализа между лабораториями, которым доступны разные приборы и объёмы данных. Но это исследовательская модель, а не диагностический инструмент. Практическая ценность будет зависеть от независимых воспроизведений, проверки на смещениях данных и применимости к конкретной задаче.

## English version

Meta FAIR researchers [released](https://github.com/facebookresearch/universal-brain) code, weights, and documentation for the Universal Brain Model. The project tries to train one foundation model on representations obtained through different ways of recording brain activity. It covers electroencephalography (EEG), magnetoencephalography (MEG), intracranial electrophysiology (iEEG), functional MRI (fMRI), and functional near infrared spectroscopy (fNIRS). These methods differ sharply in time and spatial resolution, so the system uses separate input layers before passing signals into a shared architecture.

The team reports pretraining on 113,000 hours of recordings. It evaluates the model with NeuralBench, which contains 74 tasks and comparisons with 60 models. According to the authors, their model ranked first for every device type in that benchmark. This is a result on a particular research test suite, not evidence that the system outperforms alternatives in every hospital, patient population, or experimental protocol. Independent testing on other datasets is still needed.

Checkpoints labeled xtiny, tiny, small, and base are available. A larger 308 million parameter version discussed in the project materials has not been released. The researchers also say the published checkpoints were trained on a subset of the studies. Readers should therefore avoid treating every number in the research report as a measured result for the downloadable package. The code uses the MIT license, while the weights use CC BY-NC 4.0, which restricts commercial use. Anyone deploying the model should check the terms for each component.

### Why it matters

A shared approach could make it easier for laboratories with different equipment and data volumes to transfer analysis methods. For now, this is a research model, not a medical diagnostic device. Its practical value depends on independent reproduction, tests for dataset bias, and performance on specific real tasks.
