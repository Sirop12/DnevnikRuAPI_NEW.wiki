# DnevnikFormatter

`DnevnikFormatter` — Python-библиотека для работы с API Дневник.ру, упрощающая доступ к данным о расписании, оценках и тестах. Включает синхронный модуль для простых скриптов и асинхронный для Telegram-ботов и веб-приложений.

## Примеры использования

### Синхронный модуль
```python
from DnevnikFormatter import DnevnikFormatter
formatter = DnevnikFormatter(token="your_token")
schedule = formatter.get_formatted_schedule("2025-05-21")
```

### Асинхронный модуль
```python
from DnevnikFormatterAsync import DnevnikFormatter
async def main():
    formatter = DnevnikFormatter(token="your_token")
    await formatter.initialize()
    schedule = await formatter.get_formatted_schedule("2025-05-21")
```

