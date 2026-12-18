# Веса и источники

Скачивай только строки выбранного графа. Путь относительно ComfyUI/models. Отключённые ветви тоже перечислены. Gemma E2B нужен для расширения промта, временной апскейлер у 05 отключён, LoRA у 08 выключена. Некоторые версии ComfyUI проверяют имена даже на выключенной ветке. Ссылки из конфигурации Comfy Org, кроме дополнительной 4-step из заметки к шаблону. Загрузка с Hugging Face в этой среде не проверена. Для LTX-2.5 сначала запроси доступ на [странице весов](https://huggingface.co/Lightricks/LTX-2.5).

|Графы|Каталог|Файл|
|---|---|---|
|01, 02|checkpoints|[ltx-video-2b-v0.9.5.safetensors](https://huggingface.co/Lightricks/LTX-Video/resolve/main/ltx-video-2b-v0.9.5.safetensors)|
|03, 04, 05|diffusion_models|[ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors)|
|06, 07, 08, 10|diffusion_models|[minimax_h3_fl2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors)|
|09|diffusion_models|[minimax_h3_ref2va_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors)|
|03, 04, 05|latent_upscale_models|[ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors)|
|05|latent_upscale_models|[ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-temporal-upscaler-x2-bf16-1.0.safetensors)|
|05|loras|[ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors](https://huggingface.co/Lightricks/LTX-2.5-22b-IC-LoRA-Pixel-Spatial-Upscaler/resolve/main/ltx-2.5-22b-ic-lora-pixel-spatial-upscaler-x2-1.0.safetensors)|
|10|loras|[minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors)|
|06, 07, 08|loras|[minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors](https://huggingface.co/lightx2v/Minimax-h3-Turbo/resolve/main/minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors)|
|09|loras|[minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/loras/minimax_h3_ref2v_turbo_4step_v0.1_comfyui_bf16.safetensors)|
|05|text_encoders|[gemma4-12b-with-proj-ltx-2.5-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-bf16.safetensors)|
|03, 04|text_encoders|[gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors)|
|05|text_encoders|[gemma4_e2b_it_bf16.safetensors](https://huggingface.co/Comfy-Org/gemma-4/resolve/main/text_encoders/gemma4_e2b_it_bf16.safetensors)|
|03, 04|text_encoders|[gemma4_e2b_it_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/gemma-4/resolve/main/text_encoders/gemma4_e2b_it_int8_convrot.safetensors)|
|06, 07, 08, 09, 10|text_encoders|[qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors)|
|01, 02|text_encoders|[t5xxl_fp16.safetensors](https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/t5xxl_fp16.safetensors)|
|03, 04, 05|vae|[ltx-2.5-audio-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-audio-vae-bf16.safetensors)|
|03, 04, 05|vae|[ltx-2.5-video-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-bf16.safetensors)|
|06, 07, 08, 09, 10|vae|[minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors)|
|06, 07, 08, 09, 10|vae|[minimax_h3_video_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors)|

## Происхождение графов

Адаптации шаблонов Comfy Org. Сохранена [лицензия MIT](LICENSE-Comfy-Org.txt) на шаблоны. Изменены промты, параметры, имена файлов и профили ускорения. В I2V H3 убраны два неподключённых узла замера.

[01_Home_T2V](./01_Home_T2V.json) ← [ltxv_text_to_video](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/ltxv_text_to_video.json)

[02_Home_I2V](./02_Home_I2V.json) ← [ltxv_image_to_video](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/ltxv_image_to_video.json)

[03_LTX25_T2V](./03_LTX25_T2V.json) ← [video_ltx2_5_t2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_ltx2_5_t2v.json)

[04_LTX25_I2V](./04_LTX25_I2V.json) ← [video_ltx2_5_i2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_ltx2_5_i2v.json)

[05_LTX25_DFR](./05_LTX25_DFR.json) ← [video_ltx2_5_dfr_i2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_ltx2_5_dfr_i2v.json)

[06_H3_T2V_8](./06_H3_T2V_8.json) ← [video_minimax_h3_t2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_minimax_h3_t2v.json)

[07_H3_I2V_8](./07_H3_I2V_8.json) ← [video_minimax_h3_i2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_minimax_h3_i2v.json)

[08_H3_I2V_20](./08_H3_I2V_20.json) ← [video_minimax_h3_i2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_minimax_h3_i2v.json)

[09_H3_R2V_4](./09_H3_R2V_4.json) ← [video_minimax_h3_r2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_minimax_h3_r2v.json)

[10_H3_I2V_4](./10_H3_I2V_4.json) ← [video_minimax_h3_i2v](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/video_minimax_h3_i2v.json)
