# Clang-Tidy

## Что это?

Clang-Tidy — инструмент статического анализа и линтинга для C++. Обнаруживает ошибки, стилевые проблемы и предлагает автоматические исправления.

## Запуск

```sh
clang-tidy main.cpp -- -std=c++20 -Iinclude/
```

С файлом компиляции:
```sh
clang-tidy -p build/ main.cpp
```

## Конфигурация (.clang-tidy)

```yaml
Checks: >
    -*,
    bugprone-*,
    modernize-*,
    performance-*,
    readability-*,
    -modernize-use-trailing-return-type

WarningsAsErrors: ''
HeaderFilterRegex: '.*'
FormatStyle: file
```

## Основные категории проверок

| Категория | Описание |
|:---|:---|
| `bugprone-*` | Потенциальные ошибки |
| `modernize-*` | Модернизация кода (C++11/14/17/20) |
| `performance-*` | Проблемы производительности |
| `readability-*` | Читаемость кода |
| `cppcoreguidelines-*` | C++ Core Guidelines |
| `clang-analyzer-*` | Глубокий статический анализ |

## Автоматические исправления

```sh
clang-tidy --fix main.cpp -- -std=c++20
```

## Примеры проверок

- `modernize-use-auto`: Предлагает использовать `auto`.
- `modernize-use-nullptr`: Заменяет `NULL` / `0` на `nullptr`.
- `bugprone-use-after-move`: Обнаруживает использование после `std::move`.
- `performance-unnecessary-copy-initialization`: Лишние копии.

## Интеграция с CMake

```cmake
set(CMAKE_CXX_CLANG_TIDY "clang-tidy;-checks=-*,modernize-*")
```
