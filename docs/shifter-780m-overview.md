# shifter-780m — быстрый локальный LLM + vision на AMD APU

**GitHub:** [busterwood/shifter-780m](https://github.com/busterwood/shifter-780m)

## Что это за проект?

**shifter-780m** — self-contained движок инференса LLM + vision и OpenAI-совместимый сервер на **чистом Vulkan**. Без ROCm, HIP и CUDA. Проект сочетает собственную целочисленную квантизацию Shifter (`SHI4`, `SQ4/5/6`) и нативную загрузку EXL3 safetensors, рукописные RDNA3 Vulkan-шейдеры с cooperative matrix / WMMA, sparse paged KV-кэш, четырёхуровневый prefix cache и lossless speculative decoding (MTP / DSpark).

Цель — выжать максимум из iGPU AMD APU с общей DDR5/LPDDR5-памятью: быстро обрабатывать длинные промпты и комфортно генерировать 35B MoE-модели локально.

## Для какого железа?

- **Linux + Mesa RADV** (Vulkan).
- **Основная платформа:** AMD Zen 4 APU с **Radeon 780M (`gfx1103`)**, например Ryzen 7 8745HS / 8845HS, DDR5-5600. Рекомендуется **32 ГБ RAM и больше**.
- **RDNA2 APU:** **Radeon 680M (`gfx1033`)**, например Ryzen 7 7735HS, 32 ГБ LPDDR5 — работает через автоматический **Wave32 / non-WMMA fallback**.
- Другие GPU/APU официально не заявлены; ориентир — APU AMD с unified memory и Mesa RADV.

## Какие модели поддерживаются?

- **Qwen4-35B-A3B EXL3** (`turboderp/Qwen4-35B-A3B-exl3`, `4.17bpw_h5_ng8` и `3.17bpw_h4_ng8`) — текст + vision, встроенный MTP, прямой загрузчик safetensors. Нужны companion engram (`Qwen4-35B-A3B-engram-Q8_0.gguf_file`, ~21.76 ГБ) и `mmproj-F16.gguf` (~899 МБ).
- **Qwen4-35B-A3B SHI4** (`chrisjaustin/Qwen4-35B-A3B-SHI4-GGUF`) — текст + vision + MTP, формат SHI4/SQ6, внешний SSD-engram.
- **Qwen3.6-35B-A3B SQ4** (`hif1000/Qwen3.6-35B-A3B-SQ4-GGUF`) — быстрый coding-baseline со встроенным MTP.
- **Inkling-2-Mini SHI4 + DSpark** (`chrisjaustin/Inkling-2-Mini-SHI4-GGUF`) — компактный вариант под ~17 ГБ, отдельный drafter DSpark (`--spec-k 7`).

## Скорости prefill и генерации

```text
Radeon 780M (Ryzen 7 8745HS, DDR5-5600, RADV)
----------------------------------------------------------------
Qwen4-35B-A3B EXL3 4.17bpw
  prefill 4K-8K:    995-1036 tok/s (warm)
  decode 1-tok:     25.0 tok/s  (29.5 с ENGINE_DENSE_SQ=4)
  MTP K=3:          43.6-47.1 tok/s (1K-4K)
  память:           ~20.9 GiB + 0.89 GiB ViT
                    (+ engram 21.76 ГБ на диске / в page cache)

Qwen4-35B-A3B SHI4
  prefill 4K-8K:    1017-1026 warm / 807 cold
  decode 1-tok:     22.1-22.5 tok/s
  MTP K=3:          39.3-40.4 tok/s
  память:           ~22.9 GiB + 0.89 GiB ViT

Qwen3.6-35B-A3B SQ4
  prefill 1K/4K/8K: 1002 / 1202-1205 / 1168 tok/s
  decode 1-tok:     27.4 tok/s  (на 8K: 25.8)
  MTP K=3:          49.7-54.9 (coding/1K); 36.4-47.1 (8-10K)
  память:           ~21.8 GiB

Inkling-2-Mini SHI4 + DSpark
  prefill 4K:       702-715 tok/s
  decode 1-tok:     18.9 tok/s
  DSpark K=7:       code 41.7 / math 34.2 / prose 21.2 (long ctx 21.2)
  память:           ~16.7 GiB + 0.41 GiB drafter
----------------------------------------------------------------
Radeon 680M / RDNA2 (Ryzen 7 7735HS, 32 ГБ LPDDR5, gfx1033)
  Qwen4-35B-A3B EXL3 3.17bpw:
    prefill:        ~522 tok/s (~3.67x llama.cpp Vulkan)
    MTP decode:     31-34 tok/s
    vision:         полная поддержка ViT
  Остальные модели/кванты на 680M официально не измерялись.
```

Наш практический замер на 780M (Qwen4 EXL3 `4.17bpw`, 16K контекста, MTP K=3, тёплый engram): **prefill ~845 tok/s**, **decode ~40 tok/s**; на 128K контексте с K=4 — **~45 tok/s**. Прогрев engram в page cache даёт на 16K примерно +8% к prefill и +9% к генерации.

## Полезные особенности

- Полностью **lossless speculative decoding**: MTP у Qwen4/Qwen3.6 (для Qwen4 эффективный максимум K=4, проверка батчами T=2..5) и DSpark K=7 у Inkling.
- **Sparse paged KV** и многоуровневый prefix cache: live GPU-состояние, GPU-снапшоты, pinned-снапшоты системного промпта и дисковый кэш (`~/.cache/shifter-780m`).
- **SSD-engram** Qwen4 читается через 16-поточный `pread`-пул; hot pages кэшируются в Linux page cache.
- **Vision** через `mmproj-F16.gguf`: изображения принимаются в OpenAI-совместимом `/v1/chat/completions` как `image_url` (base64 / http / file).
- **OpenAI-совместимый сервер**: streaming, prefill-прогресс в SSE, управление thinking/reasoning effort, tool-call parser.
- Низкоприоритетная Vulkan-очередь для отзывчивого рабочего стола во время генерации.

## Быстрый старт

```bash
git clone https://github.com/busterwood/shifter-780m.git
cd shifter-780m
make -j$(nproc)
uv sync
# скачать модель и companion-файлы по README, затем:
./scripts/serve-qwen4-exl3.sh
```

## TUI-монитор (отдельный блок для копирования)

Простой curses-монитор статуса shifter-780m: показывает текущую фазу (`PREFILL` / `DECODE` / `IDLE` / `LOADING` / `HUNG` / `STOPPED`), прогресс, скорость, MTP, последний запрос, события из `journalctl`, загрузку GPU, RAM, engram cache и умеет перезапускать сервис по клавише `R` / `F5`.

**Как применить на другой машине:**

```bash
# сохранить код ниже в /usr/local/bin/shifter-tui
chmod +x /usr/local/bin/shifter-tui
# при необходимости поправить в начале файла SERVICE, ENGRAM и путь к unit-файлу
shifter-tui
```

Для живых строк `decode:` в журнале нужен патч `serve.py` (он лежит рядом: `shifter-decode-progress.patch`); без него TUI покажет prefill и итог запроса, но не промежуточный прогресс декода. Из-за лимита Discord 2000 символов сам скрипт удобнее прикрепить файлом (`shifter-tui.py`) или разбить на несколько сообщений.

