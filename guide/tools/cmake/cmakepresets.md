# CMake Presets

## Что это?

CMake Presets — файлы `CMakePresets.json` и `CMakeUserPresets.json`, определяющие предустановленные конфигурации сборки. Вместо длинных команд с флагами можно просто указать имя пресета.

## Без пресетов

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=20 -DENABLE_TESTS=ON
```

## С пресетами

```sh
cmake --preset release
cmake --build --preset release
```

## CMakePresets.json

```json
{
    "version": 6,
    "cmakeMinimumRequired": { "major": 3, "minor": 25, "patch": 0 },
    "configurePresets": [
        {
            "name": "default",
            "generator": "Ninja",
            "binaryDir": "${sourceDir}/build/${presetName}",
            "cacheVariables": {
                "CMAKE_CXX_STANDARD": "20"
            }
        },
        {
            "name": "debug",
            "inherits": "default",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Debug"
            }
        },
        {
            "name": "release",
            "inherits": "default",
            "cacheVariables": {
                "CMAKE_BUILD_TYPE": "Release"
            }
        }
    ],
    "buildPresets": [
        {
            "name": "debug",
            "configurePreset": "debug"
        },
        {
            "name": "release",
            "configurePreset": "release"
        }
    ],
    "testPresets": [
        {
            "name": "default",
            "configurePreset": "debug",
            "output": { "outputOnFailure": true }
        }
    ]
}
```

## Наследование

Пресеты могут наследовать настройки через `"inherits"`.

## Пользовательские пресеты

`CMakeUserPresets.json` — для локальных настроек. Не коммитьте в репозиторий.

## Использование

```sh
cmake --list-presets            # Список доступных пресетов
cmake --preset debug            # Конфигурация
cmake --build --preset debug    # Сборка
ctest --preset default          # Тестирование
```
