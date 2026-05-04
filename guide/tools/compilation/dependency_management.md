# Управление зависимостями

## Способы подключения зависимостей

### 1. Системные пакетные менеджеры
- `apt` (Ubuntu/Debian), `brew` (macOS), `pacman` (Arch).
- Просто, но версии могут быть устаревшими.

### 2. Vcpkg (Microsoft)
Кроссплатформенный менеджер C++ библиотек.

```sh
vcpkg install fmt
vcpkg install boost
```

Интеграция с CMake:
```sh
cmake -B build -DCMAKE_TOOLCHAIN_FILE=[vcpkg-root]/scripts/buildsystems/vcpkg.cmake
```

### 3. Conan
Децентрализованный менеджер пакетов.

```sh
pip install conan
conan install . --output-folder=build
```

### 4. FetchContent (CMake)
Скачивание зависимостей напрямую из Git.

```cmake
include(FetchContent)
FetchContent_Declare(
    fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG 10.1.1
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(my_app PRIVATE fmt::fmt)
```

### 5. Git Submodules

```sh
git submodule add https://github.com/nlohmann/json.git external/json
```

```cmake
add_subdirectory(external/json)
target_link_libraries(my_app PRIVATE nlohmann_json::nlohmann_json)
```

## Сравнение

| Метод | Плюсы | Минусы |
|:---|:---|:---|
| Системный PM | Просто | Устаревшие версии |
| Vcpkg | Много пакетов, CMake-интеграция | Нужна установка |
| Conan | Гибкий, версионирование | Сложнее настроить |
| FetchContent | Встроен в CMake | Медленная первая сборка |
| Git submodules | Простое версионирование | Управление обновлениями |
