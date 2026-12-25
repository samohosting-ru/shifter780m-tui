# shifter780m-tui

TUI-монитор для [shifter-780m](https://github.com/busterwood/shifter-780m) — быстрого pure-Vulkan LLM + vision движка и OpenAI-совместимого сервера для AMD APU (Radeon 780M / 680M).

Показывает в одном экране, что делает движок прямо сейчас: prefill, генерацию, MTP, последний запрос, температуру датчиков и состояние сервиса.

## Что такое shifter-780m

**shifter-780m** — self-contained движок инференса LLM + vision на **чистом Vulkan**, без ROCm, HIP и CUDA. Поддерживает:

- AMD Zen 4 APU с **Radeon 780M (`gfx1103`)** — основная платформа;
- AMD RDNA2 APU с **Radeon 680M (`gfx1033`)** — через автоматический Wave32 / non-WMMA fallback;
- модели **Qwen4-35B-A3B** (EXL3 `4.17bpw` / `3.17bpw` и SHI4), **Qwen3.6-35B-A3B SQ4**, **Inkling-2-Mini SHI4 + DSpark**;
- OpenAI-совместимый API, streaming, vision (`mmproj-F16.gguf`), внешний SSD-engram Qwen4, sparse paged KV и lossless speculative decoding (MTP / DSpark).

Подробнее — в upstream-репозитории: <https://github.com/busterwood/shifter-780m>.

## Возможности TUI

- **Первая строка — endpoint:** LAN- и localhost-адрес OpenAI-совместимого API, берётся из юнита `shifter-780m.service` и `hostname -I`.
- **Шапка:** статус (`PREFILL`, `DECODE`, `IDLE`, `LOADING`, `RESTARTING`, `HUNG`, `STOPPED`), модель, контекст, `MTP K`, сервис, GPU busy %, RAM, engram cache, FS cache, время.
- **Температуры и питание:** CPU (k10temp Tctl), GPU (amdgpu edge), RAM (оба датчика SPD5118), NVMe (максимум), iGPU PPT (текущее и среднее).
  - Подсветка идёт **по каждому датчику отдельно**: жёлтый — `warn`, красный — `crit`.
  - Рекомендуемые пороги (меняются в `TEMP_LIMITS` в начале скрипта):
    - CPU: 85 / 95 °C
    - GPU: 80 / 90 °C
    - RAM SPD5118: 55 / 85 °C (из sysfs `temp1_max` / `temp1_crit`)
    - NVMe: 70 / 85 °C
- **Максимумы температур:** за сессию TUI, за текущий запрос и за последний завершённый запрос; во время запроса текущие температуры дублируются прямо над максимумом за запрос.
- **Текущая работа:** prefill/decode, токены, скорость tok/s, прогресс-бар, прошедшее время, MTP `tok/round` и acceptance.
- **Последний завершённый запрос:** prompt tokens, реально префиленные токены, cache hit/miss, скорость prefill и генерации, MTP.
- **События:** таблица последних строк `journalctl` с колонками `ВРЕМЯ | ТИП | ТОКЕНЫ | СКОРОСТЬ tok/s | ПРОШЛО | MTP ср/rnd | ДЕТАЛИ`.
- **Автодетект зависания:** если при `PREFILL`/`DECODE` нет прогресса дольше 10 с (настраивается `SHIFTER_TUI_HANG_TIMEOUT`), статус меняется на `HUNG`, показываются последний отчёт, GPU и `TCP Send-Q` зависшего соединения.
- **Перезапуск LLM-движка (shifter-780m) из TUI:** клавиша `R` или `F5` (выполняет `systemctl restart shifter-780m`).
- `shifter-tui --once` — разовый текстовый снимок без curses.

## Пример экрана

```text
 ENDPOINT: http://192.168.1.194:8000/v1   |   локально: http://127.0.0.1:8000/v1   |   OpenAI-compatible API
 SHIFTER-780M  |  STATUS: DECODE  |  MODEL: qwen4-exl3-4.17bpw  |  CTX: 131072  |  MTP K=4
 service: active  |  GPU: 92%  |  RAM: 24.2/64.0 GiB  |  ENGRAM cache: 19521 MiB  |  FS cache: 23.1 GiB  |  13:12:57
 темп: CPU  66.0°C  |  GPU  43.0°C  |  RAM 39.2/46.0°C   |  NVMe  57.9°C  |  iGPU PPT: 21.3 W (avg 29.3 W)
 макс: CPU  66.0°C  |  GPU  43.0°C  |  RAM  46.0°C       |  NVMe  57.9°C  |  iGPU PPT: 21.3 W
----------------------------------------------------------------------------------------------------
 ТЕКУЩАЯ РАБОТА
 СОСТОЯНИЕ : DECODE (генерация)
 ТОКЕНЫ    : 510/16384 (3%)  [#---------------------------------------] 3%
 СКОРОСТЬ  : 28.6 tok/s
 ПРОШЛО    : 17.8 s
 MTP       : 2.14 tok/round (принято 273 / предложено 572, 47.7%)
 ТЕМП СЕЙЧАС    : CPU  66.0°C | GPU  43.0°C | RAM 39.2°C/46.0°C | NVMe  57.9°C | iGPU PPT: 21.3 W (avg 29.3 W)
 МАКС ЗА ЗАПРОС : CPU  66.0°C | GPU  43.0°C | RAM 39.2°C/46.0°C | NVMe  57.9°C | iGPU PPT: 21.3 W
```

## Установка

Краткая пошаговая инструкция: [INSTALL.md](INSTALL.md).


Требования: Linux с systemd и `journalctl`, Python 3 с `curses` (стандартная библиотека), сервис `shifter-780m`.

```bash
git clone https://github.com/samohosting-ru/shifter780m-tui.git
cd shifter780m-tui
sudo install -m 755 shifter-tui /usr/local/bin/shifter-tui
```

Если сервис называется иначе или лежит в другом месте, поправьте константы в начале `shifter-tui`:

```python
SERVICE = "shifter-780m"
ENGRAM = "/opt/shifter-780m/models/qwen4/Qwen4-35B-A3B-engram-Q8_0.gguf_file"
```

Также скрипт читает `--model`, `--capacity`, `--spec-k`, `--host`, `--port` из `/etc/systemd/system/shifter-780m.service`.

### Патч для живого прогресса decode

В актуальном upstream (после рефакторинга `serve.py` в пакет `shifter_serve`) движок пишет в лог только prefill и итог запроса. Для живых строк `decode:` (и статуса `DECODE` в TUI) примените патч к `shifter_serve/engine.py`:

```bash
cd /opt/shifter-780m
git apply /path/to/shifter780m-tui/patches/serve-decode-progress.patch
systemctl restart shifter-780m
```

Патч рассчитан на актуальный upstream (`39d3646` и новее); в старых версиях до рефакторинга тот же код добавлялся в `serve.py`. Без патча TUI продолжит работать, но покажет prefill и итоговый `chat:` без промежуточного прогресса генерации.

## Использование

```bash
shifter-tui

# разовый снимок без curses
shifter-tui --once

# изменить таймаут определения зависания (сек)
SHIFTER_TUI_HANG_TIMEOUT=20 shifter-tui
```

Клавиши:
- `q` — выход
- `R` / `F5` — перезапуск LLM-движка (shifter-780m)

## Структура

- `shifter-tui` — основной исполняемый скрипт (Python 3 + curses);
- `patches/serve-decode-progress.patch` — патч `serve.py` для строк прогресса `decode:`;
- `docs/shifter-780m-overview.md` — краткий обзор shifter-780m.

## Ссылки

- shifter-780m upstream: <https://github.com/busterwood/shifter-780m>
