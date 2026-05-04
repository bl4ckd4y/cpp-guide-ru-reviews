# Лучшие практики CMake

## 1. Используйте современный CMake (3.x)

```cmake
cmake_minimum_required(VERSION 3.20)
```

## 2. Цели вместо глобальных переменных

```cmake
# ПЛОХО:
include_directories(include/)
add_definitions(-DDEBUG)

# ХОРОШО:
target_include_directories(MyLib PUBLIC include/)
target_compile_definitions(MyLib PRIVATE DEBUG)
```

## 3. Не используйте glob для списка исходников

```cmake
# ПЛОХО: CMake не отслеживает новые файлы
file(GLOB SOURCES "src/*.cpp")

# ХОРОШО: Явный список
set(SOURCES
    src/main.cpp
    src/utils.cpp
    src/parser.cpp
)
```

## 4. Экспортируйте зависимости через PUBLIC/PRIVATE

```cmake
target_link_libraries(MyLib 
    PUBLIC  Boost::headers    # Нужно пользователям MyLib
    PRIVATE fmt::fmt          # Только внутри MyLib
)
```

## 5. Устанавливайте стандарт C++ на целях

```cmake
target_compile_features(MyLib PUBLIC cxx_std_20)
# или
set_target_properties(MyLib PROPERTIES CXX_STANDARD 20)
```

## 6. Структура проекта

```text
/MyProject
├── CMakeLists.txt          # Корневой
├── src/
│   ├── CMakeLists.txt      # Исполняемый файл
│   └── main.cpp
├── lib/
│   ├── CMakeLists.txt      # Библиотека
│   ├── include/
│   │   └── mylib.h
│   └── src/
│       └── mylib.cpp
├── tests/
│   ├── CMakeLists.txt
│   └── test_main.cpp
└── cmake/                  # Вспомогательные модули
```

## 7. Используйте FetchContent для зависимостей

```cmake
include(FetchContent)
FetchContent_Declare(fmt GIT_REPOSITORY https://github.com/fmtlib/fmt.git GIT_TAG 10.1.1)
FetchContent_MakeAvailable(fmt)
```

## 8. Включайте предупреждения

```cmake
target_compile_options(MyApp PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>
)
```
