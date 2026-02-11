# Гид по кодовой базе ProHelper (для новичка)

## 1) Что это за проект

**ProHelper** — это Discord-бот на `discord.py` с системой когов (cogs).
Точка входа — `Code/bot.py`: там поднимается бот, настраивается логирование и загружаются расширения с командами.

## 2) Структура проекта

- `Code/bot.py` — старт приложения, загрузка `.env`, список подключаемых когов, запуск клиента.
- `Code/embeds.py` — общие шаблоны embed-сообщений (`успех` / `ошибка`).
- `Code/cogs/commands/` — основные команды по категориям:
  - `main_commands.py` — базовые команды (`help`, `ping`, `clear`, `echo`, `about`, `math`).
  - `fun.py` — развлекательные команды (`random`, `magicball`, `quiz`).
  - `misc.py` — полезная информация (`avatar`, `userinfo`, `serverinfo`).
  - `cat_api.py`, `joke_api.py` — интеграции с внешними API.
  - `qr_command.py` — генерация QR-кодов.
  - `translator.py` — перевод через `deep_translator`.
  - `utils/owner.py` — скрытые owner-команды (`sync`, служебные send/delete).
- `Code/cogs/events/errors.py` — централизованная обработка ошибок команд.
- `Code/cogs/NoUsable/moderation.py` — модерация (файл есть, но сейчас **не подключается** в `load_cogs`).
- `Sources/img.jpeg` — картинка для README.

## 3) Как бот запускается

1. В `Code/bot.py` читаются `TOKEN` и `PREFIX` из `.env`.
2. Создается `commands.Bot(...)` с `Intents.all()`.
3. В `on_ready` бот устанавливает статус и по очереди грузит cogs из `load_cogs`.
4. `bot.run(token)` запускает event loop Discord-клиента.

## 4) Как добавлять новую команду

1. Создай/открой нужный cog в `Code/cogs/commands/`.
2. Добавь метод с декоратором `@commands.hybrid_command(...)`.
3. Используй `ctx.reply(...)`/`ctx.send(...)` и готовые embed-шаблоны из `Code/embeds.py`.
4. Убедись, что модуль добавлен в `load_cogs` внутри `Code/bot.py`.
5. Для slash/hybrid команд может понадобиться owner-команда `sync`.

## 5) Что важно знать перед доработками

- В `main_commands.py` у команды `math` используется `eval(operation)` — это риск безопасности, если команда доступна всем.
- В `fun.py` в команде `random` сравнение аргументов делается до преобразования в `int`; для строк это может работать некорректно.
- В `owner.py` в `sync` используется `discord.Object(id)` вместо `discord.Object(id=guild.id)` — вероятная ошибка.
- В `moderation.py` много полезной логики, но файл не загружается в `load_cogs`.
- В `translator.py` есть неиспользуемый импорт `aiohttp`.

## 6) Что изучить дальше (порядок)

1. **`Code/bot.py`** — понять жизненный цикл и загрузку модулей.
2. **`Code/cogs/events/errors.py`** — как проект обрабатывает исключения.
3. **`Code/cogs/commands/main_commands.py`** — паттерн написания команд и пагинация help.
4. **`Code/cogs/commands/misc.py`** — хорошие примеры embed-ответов с данными Discord-объектов.
5. **`Code/cogs/commands/qr_command.py`** — пример с валидацией параметров и вложениями (файлы).
6. **`Code/cogs/NoUsable/moderation.py`** — как реализовывать stateful/moderation-логику.

## 7) Мини-чеклист перед PR

- Команда добавлена в cog и модуль подключен в `load_cogs`.
- Есть внятные ошибки для пользователя через `eremb`.
- Добавлено логирование (`self.logger.info/error`) в ключевых местах.
- Проверены права (`has_permissions`, `is_owner`) и cooldown.
- Убедились, что команда не ломает DM/серверные сценарии.
