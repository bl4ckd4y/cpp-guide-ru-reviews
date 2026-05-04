# Цели (Targets) в CMake

## Что такое цель?

Цель — основная единица сборки в CMake. Это может быть исполняемый файл, библиотека или пользовательская команда.

## Типы целей

### Исполняемый файл
```cmake
add_executable(MyApp src/main.cpp src/utils.cpp)
```

### Статическая библиотека
```cmake
add_library(MyLib STATIC src/mylib.cpp)
```

### Динамическая (разделяемая) библиотека
```cmake
add_library(MyLib SHARED src/mylib.cpp)
```

### Interface-библиотека (только заголовки)
```cmake
add_library(MyHeaderOnly INTERFACE)
target_include_directories(MyHeaderOnly INTERFACE include/)
```

## Свойства целей

### Директории включения
```cmake
target_include_directories(MyLib PUBLIC include/)
target_include_directories(MyLib PRIVATE src/)
```

### Компоновка библиотек
```cmake
target_link_libraries(MyApp PRIVATE MyLib fmt::fmt)
```

### Определения компиляции
```cmake
target_compile_definitions(MyApp PRIVATE DEBUG_MODE=1)
```

### Опции компиляции
```cmake
target_compile_options(MyApp PRIVATE -Wall -Wextra)
```

## PUBLIC, PRIVATE, INTERFACE

| Ключевое слово | Используется целью | Передаётся зависимым |
|:---|:---|:---|
| `PRIVATE` | Да | Нет |
| `PUBLIC` | Да | Да |
| `INTERFACE` | Нет | Да |

### Пример

```cmake
# MyLib использует fmt и предоставляет include/ зависимым
target_link_libraries(MyLib PRIVATE fmt::fmt)           # Только для MyLib
target_include_directories(MyLib PUBLIC include/)        # Для MyLib и всех, кто линкует MyLib
target_compile_definitions(MyLib INTERFACE USE_MYLIB=1) # Только для зависимых
```
