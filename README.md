<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/jcode-mark-dark.png">
  <img src="assets/brand/jcode-mark.png" alt="Логотип Jcode" width="160">
</picture>

# Jcode на русском

**ИИ-агенты в терминале · Параллельная разработка · Открытый код**

[Установка](#установка) · [Первая задача](#первая-задача) · [Тесты](#тесты) · [English](README.en.md)

</div>

Jcode позволяет запустить несколько ИИ-агентов в одном проекте. Например, пока один ищет причину ошибки, второй может проверить, какие тесты её пропускают. Если один агент меняет файл, который другой уже прочитал, второй получает уведомление.

Это неофициальная русская документация от [Радмира](https://github.com/RadmirMoore). Автор [оригинального проекта](https://github.com/1jehuang/jcode) — Jeremy Huang. Лицензия [MIT](LICENSE). Команды ниже устанавливают оригинальный Jcode. Интерфейс программы сохранён без изменений.

## Установка

Выбери свою систему. Команды скачивают и запускают установщик с сайта проекта. Перед запуском можно посмотреть его содержимое для [macOS и Linux](https://jcode.sh/install) или [Windows](https://jcode.sh/install.ps1).

### macOS и Linux

Открой терминал и выполни команду.

```bash
curl -fsSL https://jcode.sh/install | bash
```

### Windows

Открой PowerShell. Установщик сам выберет версию для x64 или ARM64.

```powershell
irm https://jcode.sh/install.ps1 | iex
```

Если Windows не находит команду `jcode`, загляни в [инструкцию по настройке](docs/WINDOWS.md).

## Первая задача

1. Открой терминал в папке проекта. Для знакомства подойдёт копия небольшого репозитория.
2. Введи `jcode` и нажми Enter.
3. Подключи [провайдера модели](https://jcode.sh/docs#providers). Jcode поддерживает вход через Claude и OpenAI Codex по OAuth. Сам инструмент бесплатный. У провайдера могут действовать лимиты подписки или оплата за запросы.
4. Вставь в чат первую задачу.

> Объясни по-русски, как устроен этот проект. Покажи, откуда начинается выполнение программы, и найди команду запуска тестов в документации. Укажи пути к файлам. Ничего не меняй и не запускай.

### Как проверить работу команды агентов

Попробуй дать Jcode такую задачу.

> Подключи двух помощников. Пусть первый найдёт в README шаги установки, а второй проверит их по файлам проекта. Сравни ответы и покажи, какие шаги стоит уточнить. Ничего не меняй.

В режиме Swarm агенты могут отправлять сообщения друг другу, всей группе или только участникам проекта. Координатор распределяет задачи и следит за их выполнением. Если агент получает уведомление об изменении файла, он может проверить разницу перед своей правкой. Итоговые изменения стоит просмотреть вручную.

## Тесты

В [тестах разработчиков](https://jcode.sh) сравнивали расход оперативной памяти без графического интерфейса и время до появления первого введённого символа на экране за десять интерактивных запусков. Скорость ответа модели в этом тесте не измеряли.

| Инструмент | Первая сессия | Каждая следующая | До первого ввода |
|---|---:|---:|---:|
| **Jcode** | **71,3 МБ** | **≈ 3,3 МБ** | **19,1 мс** |
| OpenCode | 637,1 МБ | ≈ 5,9 МБ | 1 047,9 мс |
| pi | 84,0 МБ | ≈ 79,6 МБ | 596,4 мс |
| Claude Code | 272,9 МБ | ≈ 169,3 МБ | 3 512,8 мс |
| Codex CLI | 398,6 МБ | ≈ 194,1 МБ | 905,8 мс |

[Скрипт замера памяти](scripts/bench_headless_memory.py) · [Демонстрация производительности](https://github.com/1jehuang/jcode/releases/download/readme-assets/jcode-performance-demo-2026-10.mp4)

## Интерфейс

[Открыть интерактивную галерею](https://jcode.sh/#screenshots)

<table>
  <tr>
    <td align="center"><a href="https://jcode.sh/screenshots/inline-image-rendering.webp"><img src="https://jcode.sh/screenshots/thumbs/inline-image-rendering.webp" alt="Jcode rendering screenshots inline after reading image files" width="440" /></a><br>Изображения в чате</td>
    <td align="center"><a href="https://jcode.sh/screenshots/resume-menu.webp"><img src="https://jcode.sh/screenshots/thumbs/resume-menu.webp" alt="Jcode resume menu with a session list and preview" width="440" /></a><br>Возобновление сессии</td>
  </tr>
  <tr>
    <td align="center"><a href="https://jcode.sh/screenshots/latex-math-rendering.webp"><img src="https://jcode.sh/screenshots/thumbs/latex-math-rendering.webp" alt="Jcode rendering LaTeX mathematics inline" width="440" /></a><br>Формулы LaTeX</td>
    <td align="center"><a href="https://jcode.sh/screenshots/cache-cold-notification.webp"><img src="https://jcode.sh/screenshots/thumbs/cache-cold-notification.webp" alt="Jcode warning that the prompt cache went cold" width="440" /></a><br>Уведомление о состоянии кеша</td>
  </tr>
</table>

## Дополнительные возможности

- **Обновления.** Для перехода на предварительные сборки есть команда `jcode update --prerelease`. Вернуться к стабильной версии можно через `jcode update --stable`. [Каналы обновлений](docs/UPDATE_CHANNELS.md).
- **Видео.** Перетащи ролик в терминал или выполни `jcode run --video clip.mp4 'Что меняется на экране?'`. При входе через ChatGPT/Codex доступны кадры с отметками времени без звука. Поддержка аудио зависит от модели и способа подключения. [Подробнее о видео](docs/VIDEO_INPUT.md).
- **Режим Self-Dev.** В этом режиме агент может изменять собственный исходный код, пересобирать программу, запускать тесты и продолжать работу после перезапуска. Для обычной работы с проектом этот режим не нужен.

## Документация на английском

[Оптимизация токенов](docs/HARNESS.md#token-optimization) · [KV-кеш](docs/HARNESS.md#kv-cache) · [Метрики](docs/HARNESS.md#hill-climbable-measurements) · [Исходный README](README.en.md)
