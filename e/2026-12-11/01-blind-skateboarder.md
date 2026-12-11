---
date: 2026-12-11
rubric: physical_ai
title_ru: Гуманоид освоил трюки на скейтборде без камеры
title_en: A humanoid performs skateboard tricks without a camera
dek_ru: Unitree G1 ориентируется по движениям собственных суставов; измеренные показатели пока относятся к симуляции.
dek_en: A Unitree G1 relies on its own joint and motion signals, while reported success rates come from simulation.
source: https://t.me/xor_journal/10716
primary_source: https://arxiv.org/html/2612.11084v1
primary_verified: true
generated: true
---

## Русская версия

Исследователи из DFKI, Дармштадтского технического университета и Университета Тунцзи [описали](https://arxiv.org/html/2612.11084v1) систему управления гуманоидом Unitree G1, которая позволяет ему вставать на скейтборд, отталкиваться, держать баланс и выполнять трюки. Работа была размещена 7 декабря; повод для выпуска обнаружен 11 декабря в xor_journal. В наборе восемь навыков, включая олли, кикфлип и вращение доски. Авторы называют это, насколько им известно, первой демонстрацией трюков на скейтборде гуманоидным роботом. Это их формулировка, а не независимо подтверждённый мировой рекорд.

«Без зрения» здесь имеет технический смысл. Алгоритм не получает изображения с камеры, положение доски, тактильные данные или показания датчиков усилия. Вместо этого он использует историю углов и скоростей суставов, данные инерциального датчика и собственные предыдущие команды. Когда стопа касается доски, изменение движения помогает определить нужную точку опоры. Перед трюком робот переставляет ноги в подходящее положение, как бы исследуя доску контактом. Авторы обучали отдельные политики для восьми навыков и постепенно расширяли условия, из которых робот должен суметь начать манёвр.

Границы результата важны. В работе количественно оценены четыре навыка в симуляции по 100 случайным исходным положениям: посадка на доску удалась в 75% попыток, удержание баланса — в 89%, олли — в 91%, вращение доски — в 73%. На настоящем роботе показаны все восемь навыков, но сопоставимой статистики успешности для них пока нет. Авторы отдельно пишут, что дальнейшая проверка последовательного выполнения трюков продолжается.

### Почему это важно

Исследование показывает способ управлять контактом с подвижным предметом без внешней системы отслеживания. Это может быть полезно далеко за пределами скейтборда: роботу часто приходится понимать, где находится объект, через собственное движение. Пока результат остаётся исследовательской демонстрацией, а устойчивость в реальных условиях ещё надо измерить.

## English version

Researchers from DFKI, TU Darmstadt, and Tongji University [describe](https://arxiv.org/html/2612.11084v1) a controller that lets a Unitree G1 humanoid mount a skateboard, push, balance, and perform tricks. The paper was posted on December 7, and the story appeared in xor_journal on December 11. Its library has eight skills, including ollies, kickflips, and board rotations. The authors call this, to their knowledge, the first humanoid demonstration of skateboard tricks. That is the researchers' qualified claim, not an independently established world record.

“Blind” has a specific technical meaning here. The control policy receives no camera image, measured board position, tactile sensing, or force sensor feedback. Instead, it uses a history of joint angles and velocities, inertial measurements, and its own earlier commands. Contact between a foot and the board changes the robot's motion, helping it find a useful foothold. Before each trick, it adjusts its feet into position, effectively probing the moving board through contact. The team trained separate policies for the eight skills and gradually widened the starting conditions from which each maneuver had to work.

The limits of the result matter. The paper reports quantitative tests for four skills in simulation, each from 100 randomized initial states: mounting succeeded in 75% of trials, a manual in 89%, an ollie in 91%, and a pop shove-it in 73%. All eight skills were demonstrated on a physical robot, but comparable hardware success rates have not yet been reported. The authors say broader real-world evaluation, including sequences of tricks, remains in progress.

### Why it matters

The work offers a way to control contact with a moving object without an external tracking system. That idea could matter well beyond skateboarding: robots often need to learn where an object is by interacting with it. For now, this is a research demonstration, and robustness under varied real-world conditions still needs measurement.
