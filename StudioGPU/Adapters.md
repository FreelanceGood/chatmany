# Какие LoRA нужны

В этом наборе LoRA отвечают за конкретную операцию. Ускоритель сокращает число шагов, контроль движения требует управляющего входа, детализация добавляет проход. Универсальную «anime 4K» с проверенной лицензией и измерениями на 4080 подтвердить не удалось. Для 20 разных историй я бы зафиксировал рисунок стартовым изображением и сравнил число удачных дублей до обучения собственной LoRA.

## Что ставить

|Ветка|Адаптер|Назначение|
|---|---|---|
|LTX-Video 2B v0.9.5|Без LoRA|Графы 01 и 02. На них нельзя переносить ускорители LTX‑2.x|
|LTX‑2.5 Distilled|Без дополнительной distilled LoRA|Графы 03 и 04. Веса уже дистиллированы|
|LTX‑2.5 DFR|[Pixel Spatial Upscaler x2 1.0](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler)|05, сила 1.0 в ветке детализации. Нужен и обычный latent upscaler. Это более затратный вариант|
|MiniMax H3 FL2VA|[LightX2V FL2V Turbo 8](https://huggingface.co/lightx2v/Minimax-h3-Turbo)|06/07, сила 1.0 и 8 шагов. Начни с 07 для анимации своего рисунка|
|MiniMax H3 FL2VA|[FL2V Turbo 4, 768p](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras)|10, сила 1.0 и 4 шага. Сравни с 07, затем с 08 без LoRA на 20 шагах|
|MiniMax H3 Ref2VA|[Ref2V Turbo 4](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras)|09, сила 1.0 и 4 шага. Ref2VA имеет отдельный transformer. Сравни также при выключенном Enable Lightning LoRA|

Не меняй одновременно число шагов, разрешение и силу. В 07/10 меняются парой адаптер и предназначенное ему число шагов. Чтобы измерить экономию, держи одинаковыми размер, вход, длительность и версию ComfyUI. Если активны два ускорителя, сначала верни исходный граф.

## Если уже скачан LTX‑2.3 22B

Следующие решения полезны именно для управляемой анимации. В основной набор 01–10 они не входят. Используй соответствующий граф по ссылке с его загрузчиками. Не смешивай с 2.5, 19B или LTX-Video 2B.

- **Поза, глубина, края.** [Union Control](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Union-Control) и [шаблон ComfyUI](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_ltx2_3_ic_lora.json). Для фехтовального выпада из E03 запиши своё движение сбоку, подготовь pose или depth. Коэффициент 0.5 в ref0.5 относится к масштабу опорного сигнала, не к силе LoRA.
- **Траектория предмета.** [Motion Track Control](https://huggingface.co/Lightricks/LTX-2.3-22b-IC-LoRA-Motion-Track-Control) и [граф Lightricks](https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.3/LTX-2.3_ICLoRA_Motion_Track_Distilled.json). Проверил бы на полёте мяча или движении флажка. У этого варианта свои требования к нодам.
- **Внешность и объекты по референсам.** [Ingredients 0.9](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/template_ltx2_3_ic_lora_ingredients.json). Начни с одного лица и одного предмета. Для постоянной пары Нико и Мины сделай эталонные портреты и общий план с фиксированной разницей роста.

## Ограничения и источники

- [LTX-Video](https://github.com/Lightricks/LTX-Video), [список LTX‑2.3](https://github.com/Lightricks/LTX-2/blob/main/MODELS-LTX-2.3.md), [LTX‑2.5 и DFR](https://github.com/Lightricks/LTX-2/tree/c3a7efb18256cba2d76cc32f5b47811d7c9ad642), [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3). В [таблице мест установки](Weights.md) приведены файлы и конкретная ревизия шаблонов.
- Лицензия MIT относится к шаблонам Comfy Org. Для монетизации отдельно проверь веса, адаптеры, музыку и изображения. [LTX‑2.5](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x) содержит порог выручки для коммерческих организаций и условия прозрачности, включая сохранение признаков происхождения. У [LTX‑2.3](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2), [старого 2B](https://huggingface.co/Lightricks/LTX-Video/blob/main/ltx-video-2b-v0.9.5.license.txt) и [MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) свои условия. Условия конкретных файлов Hugging Face из этой среды прочитать не удалось. Не считай наличие файла в шаблоне разрешением на коммерческое использование.
