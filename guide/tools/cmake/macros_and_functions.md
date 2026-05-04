# Макросы и функции в CMake

## Функции

Функции создают **собственную область видимости** переменных.

```cmake
function(greet NAME)
    message(STATUS "Привет, ${NAME}!")
endfunction()

greet("Мир") # "Привет, Мир!"
```

### Аргументы

```cmake
function(print_all)
    foreach(ARG IN LISTS ARGN)
        message(STATUS "Аргумент: ${ARG}")
    endforeach()
endfunction()

print_all("a" "b" "c")
```

- `ARGC`: Количество аргументов.
- `ARGV`: Все аргументы.
- `ARGN`: Аргументы после именованных параметров.

## Макросы

Макросы **не создают** собственную область видимости — переменные модифицируются в вызывающей области.

```cmake
macro(set_version MAJOR MINOR)
    set(PROJECT_VERSION "${MAJOR}.${MINOR}")
endmacro()

set_version(1 0)
message(STATUS "Версия: ${PROJECT_VERSION}") # "1.0"
```

## Функция vs. макрос

| Характеристика | Функция | Макрос |
|:---|:---|:---|
| Область видимости | Собственная | Вызывающая |
| `return()` | Поддерживается | Нет |
| Безопасность | Выше | Ниже |

**Рекомендация**: Предпочитайте функции — они безопаснее.

## cmake_parse_arguments

Для функций с именованными параметрами:

```cmake
function(add_my_library)
    cmake_parse_arguments(
        ARG                     # Префикс
        "STATIC;SHARED"         # Опции (bool)
        "NAME"                  # Одиночные значения
        "SOURCES;DEPENDENCIES"  # Списки
        ${ARGN}
    )
    
    if(ARG_STATIC)
        add_library(${ARG_NAME} STATIC ${ARG_SOURCES})
    else()
        add_library(${ARG_NAME} SHARED ${ARG_SOURCES})
    endif()
    
    target_link_libraries(${ARG_NAME} PRIVATE ${ARG_DEPENDENCIES})
endfunction()

add_my_library(
    NAME MyLib
    STATIC
    SOURCES src/a.cpp src/b.cpp
    DEPENDENCIES fmt::fmt
)
```
