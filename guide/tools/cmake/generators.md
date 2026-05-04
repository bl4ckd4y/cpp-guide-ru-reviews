# Генераторы CMake

## Что такое генератор?

Генератор определяет, какие файлы сборки создаёт CMake.

```sh
cmake -G "Ninja" -B build      # Ninja
cmake -G "Unix Makefiles" -B build  # Make
cmake -G "Visual Studio 17 2022" -B build  # VS
```

## Основные генераторы

| Генератор | Платформа | Файлы |
|:---|:---|:---|
| Ninja | Все | `build.ninja` |
| Unix Makefiles | Linux/macOS | `Makefile` |
| Visual Studio 17 2022 | Windows | `.sln`, `.vcxproj` |
| Xcode | macOS | `.xcodeproj` |
| Ninja Multi-Config | Все | Multi-конфигурация |

## Однокофигурационные vs. многоконфигурационные

### Одноконфигурационные (Ninja, Make)
Тип сборки задаётся при конфигурации:
```sh
cmake -G Ninja -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Многоконфигурационные (Visual Studio, Xcode, Ninja Multi-Config)
Тип сборки задаётся при сборке:
```sh
cmake -G "Ninja Multi-Config" -B build
cmake --build build --config Release
```

## Рекомендация

Используйте **Ninja** — он быстрее Make и поддерживает все платформы.
