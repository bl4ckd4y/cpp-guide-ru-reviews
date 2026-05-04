# Переменные в CMake

## Обычные переменные

```cmake
set(MY_VAR "Hello")
message(STATUS "Значение: ${MY_VAR}")
```

## Списки

В CMake списки — строки, разделённые точкой с запятой:

```cmake
set(SOURCES main.cpp utils.cpp parser.cpp)
# Эквивалентно: "main.cpp;utils.cpp;parser.cpp"

add_executable(MyApp ${SOURCES})
```

## Кэш-переменные

Сохраняются в `CMakeCache.txt` между запусками.

```cmake
set(MY_OPTION "default_value" CACHE STRING "Описание опции")
option(ENABLE_TESTS "Включить тесты" ON)
```

Переопределение из командной строки:
```sh
cmake -B build -DENABLE_TESTS=OFF
```

## Встроенные переменные

| Переменная | Описание |
|:---|:---|
| `CMAKE_CXX_STANDARD` | Стандарт C++ (17, 20, 23) |
| `CMAKE_BUILD_TYPE` | Тип сборки (Debug, Release) |
| `CMAKE_SOURCE_DIR` | Корневая директория проекта |
| `CMAKE_BINARY_DIR` | Директория сборки |
| `CMAKE_CURRENT_SOURCE_DIR` | Текущая директория CMakeLists.txt |
| `PROJECT_NAME` | Имя проекта |
| `CMAKE_INSTALL_PREFIX` | Путь установки |

## Переменные окружения

```cmake
set(ENV{PATH} "/usr/local/bin:$ENV{PATH}")
message(STATUS "HOME: $ENV{HOME}")
```

## Области видимости

- Переменные имеют область видимости текущего `CMakeLists.txt` и его дочерних.
- `add_subdirectory()` создаёт новую область.
- `PARENT_SCOPE` позволяет передать переменную в родительскую область.

```cmake
set(MY_VAR "value" PARENT_SCOPE)
```
