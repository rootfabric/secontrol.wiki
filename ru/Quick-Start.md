<p align="right">
<strong>Русский</strong> | 🌐 <a href="Quick-Start">English</a>
</p>

# 🧩 Быстрый старт

Добро пожаловать в руководство по быстрому старту с плагином `se-grid-controller` для Space Engineers.

## Что такое se-grid-controller?

Плагин `se-grid-controller` позволяет управлять устройствами на гридах в Space Engineers через Redis и клиентскую библиотеку `secontrol`. Это включает телеметрию устройств и отправку команд.

## Установка

1. Установите плагин на выделенный сервер Space Engineers.
2. Настройте Redis для хранения телеметрии и команд.
3. Установите клиентскую библиотеку `secontrol` в вашем проекте Python.

## Базовое использование

1. Подключитесь к Redis.
2. Создайте экземпляр устройства, например, батареи или кокпита.
3. Читайте телеметрию и отправляйте команды.

Пример кода:
```python
from secontrol import BatteryDevice

# Создание устройства
battery = BatteryDevice(device_id="battery_1", redis_client=redis)

# Чтение телеметрии
telemetry = battery.telemetry

# Отправка команды
battery.set_mode("auto")
```

Для более подробной информации см. [Описание API](../ApiDescription.md).
