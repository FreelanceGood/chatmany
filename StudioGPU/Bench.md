# Сравнение для канала

## Три входа

Возьми исходники, на использование которых есть права. Ниже описания для подготовки стартового кадра и короткой анимации. Утверждённый PNG используй без изменений во всех моделях одного теста. Референсные изображения в комплект не входят.

### A · [WhatIf20 E03](../WhatIf20/E03/) · лицо и реквизит

> Original 2D sports anime, 16:9 medium portrait of a forty-year-old spectator with brown eyes, silver streak at his left temple, scarlet knitted scarf. His right hand holds a single green triangular pennant at shoulder height. Pale blue seats in soft focus. Clean ink contours and flat cel colors, no text.

Движение уже записано в 04 и 07. Для финала с переходом возраста сделай два отдельных портрета, 12 и 40 лет. Оставь шарф и флажок на тех же координатах. Склей через вспышку от табло. Так разрыв во времени будет понятнее. Если начальный PNG не сохраняется, сравни с 09 на портрете и отдельной картинке арены.

### B · [WhatIf20 E09](../WhatIf20/E09/) · комедия

> Original hand-drawn 2D comedy, 16:9, low angle at the foot of an attic bed, tiny charcoal dragon with amber tail tip and folded wings. One cream envelope with a large red paw-shaped wax seal lies in front of him. Teal wallpaper, warm copper lamp, clean cel shadows, no writing.

> Keep the dragon’s size and the envelope shape fixed. He slides the envelope toward the camera with one front paw and stops. His tail tip blinks once. Locked camera, one continuous take. Paper rustle, no speech or music.

Важно, чтобы конверт не растворялся в лапе. Ритм ударов для финальной шутки запиши отдельно.

### C · [Flight 237](../) · геометрия и движение камеры

> Photoreal widebody cabin, 16:9, two aisles, navy seats with pale gray headrests, closed overhead bins, no people. A loose white shirt cuff hangs beside the left aisle. Warm reading lights against deep predawn blue, level horizon, 24 mm lens.

> Slow straight dolly down the left aisle. The cuff trembles slightly in the vent breeze. The seat rows stay rigid and parallel. One unbroken shot. Low aircraft hum, no voices or music.

Проверь дальние ряды. Даже красивый кадр бракуй, если кресла перепрыгивают в другой проход. Для сравнения B и C замени тестовый текст E03 в графе целиком.

## Как измерять

1. Сначала сравни 04 и 07 на A в 0.4 MP при одной длительности. Если арендуешь впервые, дождись успешного сохранения MP4 до запуска очереди. Время от оплаты до первого файла запиши отдельно от прогретой генерации.
2. Для повторного замера меняй seed, иначе ComfyUI может вернуть кеш. Используй, например, 237, 238, 239 в каждой модели. Равный seed между моделями не означает одинаковую композицию. На тех же PNG проверь B и C. Смену разрешения заноси отдельной строкой.
3. Посмотри кадры на старте, в середине и в конце, затем видео в реальном времени. Считай секунды, вошедшие бы в фильм, без повторов. Оцени стабильность лица, целостность предметов, исполнение действия и мерцание. Если дефект есть уже на PNG, сначала исправь его. Выбирай модель отдельно для каждого вида планов.
4. Проверяй нагрузку через `nvidia-smi --query-gpu=name,memory.used,memory.total,utilization.gpu --format=csv -l 1`. Это секундные выборки, короткий пик можно пропустить. Останови мониторинг Ctrl+C.
5. Подними разрешение у победителя. Для H3 сравни 07 и 08 на 0.98 MP, для LTX — 04 и 05. Сохрани 3–5 секунд стабильного движения. Длинный план 10 секунд можно собрать из двух разных ракурсов, если у модели к концу портится лицо. Не запускай массово все 320 планов одним профилем.

## Экономика

[Bench.csv](Bench.csv) — одна строка на серию дублей. Введи всю оплаченную длительность в минутах, ставку за час, прочие расходы (0 при отсутствии), полезные секунды. Не учитывай холодный старт дважды. При сравнении API укажи 0 минут аренды, 0 за час и реальные списания в OtherUSD. При полном браке результат будет REJECT. Считай по суммам затрат и полезных секунд всех попыток, включая брак.

Пример, не рыночная котировка. При ставке $1.50/ч и двух минутах на дубль три попытки стоят $0.15. Если пригодились 4 секунды, цена равна $0.0375/с до хранения и запуска. Для сравнения с API учти его собственные повторы.

### Если аренда не окупается

В [коде ComfyUI Partner Node](https://github.com/Comfy-Org/ComfyUI/blob/a9d0f809a72b3987c2eb14592d2d8911493578fa/comfy_api_nodes/nodes_minimax.py#L755-L830) для первого кадра H3 Max Turbo указана оценка $0.03575/с при 480P или $0.0572/с при 768P, для H3 Max — $0.0715/с и $0.1144/с. Для 5 секунд 768P это $0.286 и $0.572 соответственно. Это формула бейджа данной версии ComfyUI, не действующий прайс подписки Hailuo или прямого API. Перед запуском проверь сумму в своём интерфейсе. Эти узлы отправляют материалы внешнему сервису и используют платный аккаунт.

Для режима API в Templates найди [H3 Max Turbo I2V](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_minimax_h3_max_turbo_i2v.json). Сначала 5 с, 480P, затем сравни 768P на выбранных кадрах. Проверь, что дополнительные платные ветви выключены. В 10 предоставленных локальных графах списаний через Partner Nodes нет.
