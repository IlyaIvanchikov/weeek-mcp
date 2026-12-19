# weeek-mcp-smart

[English](./README.md) · **Русский**

[![npm version](https://img.shields.io/npm/v/weeek-mcp-smart.svg)](https://www.npmjs.com/package/weeek-mcp-smart)
[![npm downloads](https://img.shields.io/npm/dm/weeek-mcp-smart.svg)](https://www.npmjs.com/package/weeek-mcp-smart)
[![CI](https://github.com/IlyaIvanchikov/weeek-mcp/actions/workflows/test.yml/badge.svg)](https://github.com/IlyaIvanchikov/weeek-mcp/actions/workflows/test.yml)
[![license](https://img.shields.io/npm/l/weeek-mcp-smart.svg)](./LICENSE)
[![IlyaIvanchikov/weeek-mcp MCP server](https://glama.ai/mcp/servers/IlyaIvanchikov/weeek-mcp/badges/score.svg)](https://glama.ai/mcp/servers/IlyaIvanchikov/weeek-mcp)

**MCP-сервер для WEEEK, который понимает названия, а не ID.** Он подключает таск-трекер и CRM
WEEEK к Claude, Cursor и другим AI-ассистентам. Задача создаётся одним вызовом:

```
weeek_create_task({ title: "Выпустить v1", project: "Маркетинг",
                    column: "В работе", assignee: "Илья", due: "next friday",
                    fields: { "Оценка": 5 } })
```

Комментарии, исполнители, подзадачи и пользовательские поля — тоже по названию и тоже одним
вызовом. В CRM так же: `weeek_create_deal({ status: "Новая", funnel: "Продажи", title: "Крупная сделка", contacts: ["Анна Ли"] })`.

Не нужно сначала искать ID проекта, доски, колонки и участника.

## Где опубликован

| Где | Ссылка |
|---|---|
| npm | [`weeek-mcp-smart`](https://www.npmjs.com/package/weeek-mcp-smart) |
| Официальный MCP registry | `io.github.IlyaIvanchikov/weeek-mcp-smart` ([registry](https://registry.modelcontextprotocol.io/v0/servers?search=weeek-mcp-smart)) |
| Glama | [glama.ai/mcp/servers/IlyaIvanchikov/weeek-mcp](https://glama.ai/mcp/servers/IlyaIvanchikov/weeek-mcp) |
| GitHub Releases | [последний релиз](https://github.com/IlyaIvanchikov/weeek-mcp/releases/latest) и файл [`weeek-mcp-smart.mcpb`](https://github.com/IlyaIvanchikov/weeek-mcp/releases/latest/download/weeek-mcp-smart.mcpb) для установки в Claude Desktop в один клик |

## Установка (Claude Code / Cursor)

```bash
claude mcp add weeek -s user -- npx -y weeek-mcp-smart
# затем укажите WEEEK_API_TOKEN в созданном конфиге
```

## Установка (Claude Desktop, в один клик)

**[⬇ Скачайте последний `.mcpb`](https://github.com/IlyaIvanchikov/weeek-mcp/releases/latest/download/weeek-mcp-smart.mcpb)**
и откройте его в Claude Desktop: Settings → Extensions → install from file. Claude Desktop
попросит API-токен WEEEK и сохранит его в системном хранилище паролей.

Все релизы: https://github.com/IlyaIvanchikov/weeek-mcp/releases

## Как получить токен

В WEEEK откройте настройки, раздел API (Settings → API), и создайте персональный токен.

## Настройки

| Переменная | Обязательна | По умолчанию | Назначение |
|---|---|---|---|
| `WEEEK_API_TOKEN` | для вызова инструментов | — | Ваш персональный API-токен WEEEK. Без него сервер запускается и показывает инструменты, но каждый вызов завершается ошибкой. |
| `WEEEK_API_BASE_URL` | нет | `https://api.weeek.net/public/v1` | Другой адрес API, например для своего или регионального сервера. |
| `WEEEK_TIMEOUT_MS` | нет | `30000` | Таймаут одного запроса, в миллисекундах. |
| `WEEEK_TOOLSETS` | нет | `tasks` | Наборы инструментов через запятую, или `all`. См. «Наборы инструментов». |
| `WEEEK_ATTACH_DIR` | нет | рабочая папка сервера | Папка, из которой `weeek_attach_file` может брать файлы (см. «Безопасность»). |
| `WEEEK_ATTACH_MAX_BYTES` | нет | `10485760` (10 МБ) | Максимальный размер прикрепляемого файла. |

## Безопасность

Сервером управляет языковая модель, а она может читать недоверенный текст (описания задач,
веб-страницы). Поэтому самые опасные инструменты защищены:

- **`weeek_attach_file`** читает файлы только внутри разрешённой папки и её подпапок. По
  умолчанию это рабочая папка сервера. Пути за её пределами (`/etc/passwd`, `~/.ssh`, `..`,
  символические ссылки наружу) сервер отклоняет. Чтобы выбрать другую папку, задайте
  `WEEEK_ATTACH_DIR`.
- **`weeek_delete_task`** удаляет задачу навсегда и требует явного `confirm: true`. Чтобы просто
  закрыть задачу, используйте `weeek_complete_task`.
- **`weeek_get_attachment`** возвращает картинку из вложения, которое хранит сам WEEEK. Так модель
  видит скриншоты в задаче, а не угадывает их. Вложения из Google Drive, Dropbox, OneDrive и Box
  сервер не скачивает и возвращает только их описание и ссылку. При скачивании сервер не
  отправляет токен. Файлы больше `WEEEK_ATTACH_MAX_BYTES` он отклоняет.
- **Каждый инструмент, который удаляет, архивирует или отвязывает данные**, требует
  `confirm: true` и помечен как разрушительный. Поэтому клиент может спросить вас перед запуском.

## Наборы инструментов

Схема каждого инструмента уходит в модель с каждым запросом. Поэтому по умолчанию сервер
показывает небольшой набор, а остальные вы включаете сами через `WEEEK_TOOLSETS`.

| Набор | Что умеет | Инструментов | По умолчанию |
|---|---|---|---|
| `tasks` | Задачи: поиск, создание (по одной и пачкой до 50), изменение, перенос, завершение, комментарии, исполнители, наблюдатели, подзадачи, вложения | 24 | **да** |
| `time` | Таймер и записи времени | 4 | |
| `projects` | Проекты, доски, колонки, портфели, теги, рабочее пространство | 25 | |
| `custom-fields` | Управление самими пользовательскими полями и их вариантами | 10 | |
| `crm` | Воронки, статусы, сделки, организации, контакты, валюты, теги CRM | 42 | |
| `all` | Все наборы сразу | | |

`weeek_version` доступен всегда. Полный список инструментов каждого набора — в
[английском README](./README.md#toolsets).

**Значения** пользовательских полей не требуют отдельного набора: `weeek_get_task` их возвращает,
а `weeek_create_task` и `weeek_update_task` принимают `fields: { "Оценка": 5, "Этап": "Ревью" }`
по названию поля.

```bash
WEEEK_TOOLSETS=tasks,crm npx -y weeek-mcp-smart   # добавить CRM
WEEEK_TOOLSETS=all npx -y weeek-mcp-smart         # всё сразу
```

Сервер покрывает все 157 операций публичного API WEEEK. Заметки об обновлении версий и раздел для
разработчиков — в [английском README](./README.md#development).

## Обратная связь

- **Что-то сломалось?** [Сообщите об ошибке](https://github.com/IlyaIvanchikov/weeek-mcp/issues/new?template=bug_report.yml).
- **Чего-то не хватает?** [Предложите идею](https://github.com/IlyaIvanchikov/weeek-mcp/issues/new?template=feature_request.yml).
- **Есть вопрос или хотите рассказать, как пользуетесь?** [Начните обсуждение](https://github.com/IlyaIvanchikov/weeek-mcp/discussions).

Писать можно по-русски.

## Автор

**Илья Иванчиков** — [GitHub](https://github.com/IlyaIvanchikov) · [LinkedIn](https://www.linkedin.com/in/ilyaivanchikov) · [Telegram](https://t.me/IlyaIvanchikov) · [Канал](https://t.me/ivanchikovitclub)
