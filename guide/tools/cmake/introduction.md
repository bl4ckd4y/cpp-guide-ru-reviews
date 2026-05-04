# Введение в CMake

## Мир без CMake

Без CMake разработчики сталкиваются с:
- **Платформозависимые скрипты**: Отдельные `Makefile`, `.vcxproj`, `Xcode` для каждой платформы.
- **Ручное управление зависимостями**: Пути включения, линковка — всё вручную.
- **Проблемы масштабирования**: Крупные проекты становятся неуправляемыми.

### Ручная сборка без CMake

```sh
# 1. Компиляция библиотеки
g++ -c src/MyLib.cpp -o build/MyLib.o -Iinclude

# 2. Компиляция главной программы
g++ -c src/main.cpp -o build/main.o -Iinclude

# 3. Компоновка
g++ build/main.o build/MyLib.o -o build/MyApp
```

## Что такое CMake?

CMake — кроссплатформенная система сборки (генератор), которая не компилирует код напрямую, а **генерирует** файлы для платформенных инструментов (Makefiles, Ninja, Visual Studio).

## Этапы работы CMake

### 1. Конфигурация
CMake анализирует `CMakeLists.txt`, определяет компилятор, создаёт кэш (`CMakeCache.txt`).

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
```

### 2. Генерация
Создание платформенных файлов сборки (Makefile, build.ninja и т.д.).

### 3. Сборка
```sh
cmake --build build
# или
cmake --build build --parallel 8
```

## Пример CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(MyLib src/MyLib.cpp)
target_include_directories(MyLib PUBLIC include)

add_executable(MyApp src/main.cpp)
target_link_libraries(MyApp PRIVATE MyLib)
```

## Типы сборки

| Тип | Флаги | Назначение |
|:---|:---|:---|
| `Debug` | `-g -O0` | Отладка |
| `Release` | `-O3 -DNDEBUG` | Релиз |
| `RelWithDebInfo` | `-O2 -g` | Релиз с отладочной информацией |
| `MinSizeRel` | `-Os` | Минимальный размер |
