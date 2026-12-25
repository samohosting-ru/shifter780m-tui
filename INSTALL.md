# Установка shifter780m-tui

## Что нужно

- Linux-машина или LXC/VM, где установлен и запущен **shifter-780m** (systemd-сервис `shifter-780m`);
- `git`;
- `python3` (стандартная библиотека + `curses`, pip-зависимостей нет).

На Debian/Ubuntu зависимости ставятся так:

```bash
apt update && apt install -y git python3
```

## Шаги установки

1. Склонировать репозиторий:

```bash
git clone https://github.com/samohosting-ru/shifter780m-tui.git
cd shifter780m-tui
```

2. Установить скрипт в `/usr/local/bin`:

```bash
install -m 755 shifter-tui /usr/local/bin/shifter-tui
```

Если ты не `root`, добавь `sudo` перед командой `install`.

3. Если команда `shifter-tui` не находится (в `$PATH` нет `/usr/local/bin`), создать симлинк:

```bash
ln -sf /usr/local/bin/shifter-tui /usr/bin/shifter-tui
```

4. Запустить TUI:

```bash
shifter-tui
```

Выход — клавиша `q`. Перезапуск LLM-движка (shifter-780m) из TUI — `R` или `F5`.

Быстрая проверка без curses:

```bash
shifter-tui --once
```

## Если движок ещё не патчился для живого прогресса decode

Для актуального upstream (`shifter_serve`) примени патч `shifter_serve/engine.py` в репозитории shifter-780m:

```bash
cd /opt/shifter-780m
git apply /path/to/shifter780m-tui/patches/serve-decode-progress.patch
systemctl restart shifter-780m
```

Патч рассчитан на актуальный upstream (`39d3646` и новее); в старых версиях до рефакторинга тот же код добавлялся в `serve.py`. Без патча TUI тоже работает, но покажет только prefill и итог запроса без промежуточного `decode:`.

## Запуск с другой машины по SSH

TUI читает локальные `systemctl`, `journalctl` и датчики, поэтому запускать его нужно на машине с сервисом:

```bash
ssh -t root@192.168.1.194 shifter-tui
```

## Если сервис называется иначе или лежит в другом месте

Поправь константы в начале `/usr/local/bin/shifter-tui`:

```python
SERVICE = "shifter-780m"
ENGRAM = "/opt/shifter-780m/models/qwen4/Qwen4-35B-A3B-engram-Q8_0.gguf_file"
```
