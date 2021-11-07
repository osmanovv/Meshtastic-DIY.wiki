## Введение
Краткое руководство для быстрого старта в разработку прошивки Meshtastic.

Основной проект состоит из нескольких репозиториев:
* [Meshtastic-device](https://github.com/meshtastic/Meshtastic-device) - непосредственно прошивка, именно с ним и будем работать далее.
* [Meshtastic-protobufs](https://github.com/meshtastic/Meshtastic-protobufs) - первоначальные настройки - основной источник описания параметров (также см. [документацию](https://meshtastic.org/docs/developers/protobufs/api)).
* [RadioLib](https://github.com/meshtastic/RadioLib) - немного изменённый для работы с Meshtastic форк [jgromes/RadioLib](https://github.com/jgromes/RadioLib). Именно этот проект отвечает за взаимодействие с различными LoRa-радиомодулями.
* [Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android) - приложение для Android.
* [Meshtastic-python](https://github.com/meshtastic/Meshtastic-python) - Command Line Interface (сокращённо CLI) и Python API - для работы через [командную строку](https://github.com/meshtastic/Meshtastic-python/blob/master/docs/python-cmd-guide.md) и через свои приложения на Python.
* [meshtastic.js](https://github.com/meshtastic/meshtastic.js) - библиотека для работы с Meshtastic на JS (из браузера, других клиентов).
* [meshtastic-web](https://github.com/meshtastic/meshtastic-web) - веб-интерфейс. Может быть запущен на ноде или независимо. Требует [самостоятельной загрузки в устройство](https://meshtastic.org/docs/software/web/web-config-software).


## Подготовка рабочего окружения
Выполняем официальную инструкцию [Creating a build/development environment](https://meshtastic.org/docs/developers/build-env). Обратите внимание, пункт 10 устарел и указанные переменные окружения более не используются. Установка региона осуществляется через приложение на Андроид (выбираем в интерфейсе из выпадающего списка справа от имени ноды).

## Файл `platformio.ini`
[platformio.ini](https://github.com/meshtastic/Meshtastic-device/blob/master/platformio.ini) - основной файл с конфигурациями прошивки под различные устройства (boards). Расположен в корне проекта `Meshtastic-device`.

### Зависимости
Необходимые для сборки прошивки проекты указаны в переменной `lib_deps` файла `platformio.ini`:
https://github.com/meshtastic/Meshtastic-device/blob/334e14ea4d9de8c332aac453899255c3e68d613a/platformio.ini#L70-L82

[PlatformIO](https://platformio.org/platformio-ide) автоматически подгружает и восстанавливает указанные зависимости при сборке прошивки.

При необходимости подменить одну из перечисленных в переменной `lib_deps` библиотек необходимо исправить путь к ней в этом разделе. Можно указать путь к своему форку, метке, коммиту. Подробнее в официальном руководстве PlatformIO: [Library Management](https://docs.platformio.org/en/latest/librarymanager/index.html).

Также можно попробовать править код сторонних библиотек в папке `\Meshtastic-device\.pio\libdeps\<board-name>\<project>`. Например: `\Meshtastic-device\.pio\libdeps\meshtastic-diy-v1\RadioLib`, но перед сборкой потребуется очистить папку `\Meshtastic-device\.pio\build`, так как ваши изменения в стороннем проекте могут быть не учтены и будет использован кэш. Дополнительно рекомендую удалить папки других устройств из `\Meshtastic-device\.pio\libdeps\`, замечал, что при сборке `meshtastic-diy-v1` VS Code продолжал использовать закэшированные файлы из `\Meshtastic-device\.pio\libdeps\*tbeam*\RadioLib`.

### Список доступных устройств
Список доступных устройств для которых может быть собрана прошивка указан в разделе `[platformio]` файла `platformio.ini`:
https://github.com/meshtastic/Meshtastic-device/blob/334e14ea4d9de8c332aac453899255c3e68d613a/platformio.ini#L11-L24

Для сборки прошивки под конкретное устройство необходимо раскомментировать строку с его наименованием. Так для T-BEAM версии 1.0 и выше:
```
default_envs = tbeam
```
для самодельных устройств на базе [схем](https://github.com/NanoVHF/Meshtastic-DIY/tree/main/Schematics) @NanoVHF:
```
default_envs = meshtastic-diy-v1
```

### Конфигурации отдельных устройств
Непосредственные конфигурации устройств определены в файле `platformio.ini` ниже: `[env:tbeam]`, `[env:tlora-v2]`, `[env:meshtastic-diy-v1]` и т.д.

В этом разделе указывается основная плата (board) на основе которого строится устройство. Вы можете найти идентификаторы доступных плат в [каталоге](https://docs.platformio.org/en/latest/boards/index.html#boards), [Boards Explorer](https://platformio.org/boards) или командой [`pio boards`](https://docs.platformio.org/en/latest/core/userguide/cmd_boards.html#cmd-boards).
"Boards Explorer" доступен через VS Code на вкладке `PIO Home` - `Boards`.

Другой важный параметр разделов `[env:*]` - `build_flags`. В нём определяются флаги, передаваемые для дальнейшего конфигурирования устройства при сборке прошивки (см. раздел с описанием файла `configuration.h` далее). Тут обращаю внимание, что по умолчанию `meshtastic-diy-v1` сконфигурирован с использованием мощных LoRa модулей E22 от E-BYTE (см. также [High power Radio Modules Guide](https://github.com/jgromes/RadioLib/wiki/High-power-Radio-Modules-Guide)). Если вы собираете устройство не на базе модулей E22 от E-BYTE, необходимо удалить параметр `EBYTE_E22` из `build_flags`.

Описание других параметров смотрите в [Section `[env]`](https://docs.platformio.org/en/latest/projectconf/section_env.html).

## Файл `configuration.h`
[configuration.h](https://github.com/meshtastic/Meshtastic-device/blob/master/src/configuration.h) - второй конфигурационный файл прошивки, определяет распиновку используемых модулей (ESP32, LoRa, GPS, OLED, кнопки, GPIO и др.). Расположен в директории `/src` проекта `Meshtastic-device`. Использует параметры и флаги переданные из `platformio.ini` в директивах условной компиляции.

### Конфигурирование устройств
Конфигурация задействованных выводов каждого устройства определена после соответствующей директивы условной компиляции. Так, конфигурация устройства на базе T-BEAM описана в теле `#if defined(TBEAM_V10)`: https://github.com/meshtastic/Meshtastic-device/blob/334e14ea4d9de8c332aac453899255c3e68d613a/src/configuration.h#L164-L203, а конфигурация самодельной (DIY) ноды определена после `#elif defined(DIY_V1)`: https://github.com/meshtastic/Meshtastic-device/blob/334e14ea4d9de8c332aac453899255c3e68d613a/src/configuration.h#L229-L273.

При изменении выводов на своём устройстве необходимо исправить их в файле `configuration.h`.

### OLED
В [общем разделе OLED-параметров](https://github.com/meshtastic/Meshtastic-device/blob/334e14ea4d9de8c332aac453899255c3e68d613a/src/configuration.h#L140-L157) есть возможность отобразить экран вертикально (`#define SCREEN_FLIP_VERTICALLY`), отразить зеркально (`#define SCREEN_MIRROR`) или использовать экран на другом контроллере (`#define USE_SH1106`).

## Сборка прошивки
Для VS Code: перед сборкой необходимо в файле `platformio.ini` выбрать устройство для которого прошивка будет скомпилирована и нажать `Ctrl+Shift+B`. Или в разделе 👽 "PlatformIO" раскрыть список под необходимым устройством и выбрать "General" - "Build".

## Прошивка
Собранная прошивка "firmware.bin" создаётся в директории `\Meshtastic-device\.pio\build\<board-name>\`. Прошивать в устройство подключенное по USB к компьютеру по этой инструкции: [Flashing ESP32 devices firmware](https://meshtastic.org/docs/getting-started/flashing-esp32).

Предварительно требуется установить [драйвер USB to UART от Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) (вкладка "DOWNLOADS").

## Отладка
Устройство Meshtastic пишет подробный лог в serial console. Прочитать его можно подключившись терминалом к работающей от компьютера по USB ноде.

### Подключение через PlatformIO
В разеделе 👽 "PlatformIO" раскрыть список под необходимым устройством, например, "tbeam" и выбрать "General" - "Monitor".

### Подключение через PyTTY
Настроить новое подключение: указать COM-порт, baud rate = 921600.

### Расширенная отладка RadioLib
`// TODO:`

## Плагины
`// TODO: Перечислить основные плагины с кратким описанием`