---
date: 2026-12-11
rubric: ai
title_ru: Theta учится на весах других нейросетей
title_en: Theta learns from other neural networks' weights
dek_ru: Исследователи обучили модель на 50 тысячах открытых сетей и показали реконструкцию и настройку в латентном пространстве.
dek_en: Researchers trained on 50,000 open models and demonstrated reconstruction and optimization in a latent space.
source: https://t.me/anti_agi/2393
primary_source: https://weightspacelabs.ai/theta/
primary_verified: true
generated: true
---

## Русская версия

Weight Space Labs и Университет Санкт-Галлена [представили](https://weightspacelabs.ai/theta/) Theta 8 декабря; повод появился в anti_agi 11 декабря. Это экспериментальная модель, для которой обучающими данными служат не тексты или картинки, а веса других нейросетей. Авторы отобрали 50 тысяч открытых моделей из первоначального пула более 3,2 миллиона и обучили вариант Theta с тремя миллиардами параметров. Задача системы — преобразовывать параметры чужой сети в компактное представление и восстанавливать из него рабочие веса.

Исследователи показывают несколько возможных применений. В их тесте близкие по назначению сети группируются рядом в пространстве представлений, что может помочь поиску похожих моделей. Сеть ResNet-50 после сжатия и восстановления сохранила работоспособность, но заметно потеряла точность: 60,4% правильных ответов top-1 на ImageNet против 76,3% у оригинала. После десяти шагов настройки результат вырос до 67,4%, всё ещё ниже исходного. Это важная граница демонстрации: реконструкция не означает полного сохранения качества.

Другая проверка касается оптимизации небольшой свёрточной сети на CIFAR-10. Авторы сообщают, что движение в латентном пространстве Theta позволило достичь 66% тестовой точности за в 2,8 раза меньше шагов, чем оптимизация весов методом Adam в выбранной постановке. Сравнение зависит от архитектуры, данных и настроек эксперимента; его нельзя переносить на обучение больших языковых моделей. Команда опубликовала ссылку на код и веса, чтобы другие исследователи могли проверить результаты.

### Почему это важно

Если параметры нейросети станут удобным типом данных, модели можно будет искать, сравнивать, сжимать и изменять новыми способами. Theta показывает исследовательский прототип такого подхода. Утверждение авторов о «первой» базовой модели весов следует считать их характеристикой проекта, а не доказательством, что обычное обучение моделей уже можно заменить генерацией весов.

## English version

Weight Space Labs and the University of St. Gallen [introduced](https://weightspacelabs.ai/theta/) Theta on December 8; the story appeared in anti_agi on December 11. It is an experimental model whose training data are not documents or images, but the weights of other neural networks. The researchers curated 50,000 open models from an initial pool of more than 3.2 million and trained a Theta variant with three billion parameters. The system maps another network's parameters into a compact representation and decodes that representation back into functioning weights.

The team demonstrates several possible uses. In its tests, networks with related purposes cluster near each other in the learned space, potentially helping people find similar models. A ResNet-50 remained functional after compression and reconstruction, but its ImageNet top-1 accuracy fell to 60.4%, compared with 76.3% for the original. Ten refinement steps raised it to 67.4%, still below the starting point. That is a central limit of the demonstration: recovering a working network does not mean preserving its full quality.

Another experiment optimizes a small convolutional network on CIFAR-10. The researchers report reaching 66% test accuracy in 2.8 times fewer steps by moving through Theta's latent space than by optimizing weights with Adam in their chosen setup. The comparison depends on the architecture, data, and experimental settings; it cannot be extrapolated to training large language models. The team links code and weights so that other researchers can investigate the results.

### Why it matters

If network parameters become a useful data type in their own right, models could be searched, compared, compressed, and edited in new ways. Theta is a research prototype of that idea. The team's description of it as a first foundation model of weights is a claim about this project, not proof that conventional training can already be replaced by generating model weights.
