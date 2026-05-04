# Инструменты Clang

## Обзор экосистемы Clang

Clang предоставляет набор инструментов помимо компилятора:

### ClangFormat
Автоматическое форматирование кода.

```sh
clang-format -i main.cpp
clang-format -style=file main.cpp
```

Конфигурация `.clang-format`:
```yaml
BasedOnStyle: Google
IndentWidth: 4
ColumnLimit: 120
AllowShortFunctionsOnASingleLine: Empty
```

### Clang-Tidy
Статический анализ (подробнее в [clang_tidy.md](./clang_tidy.md)).

### AddressSanitizer (ASan)
Обнаружение ошибок работы с памятью.

```sh
clang++ -fsanitize=address -g main.cpp -o app
./app # Сообщит об ошибках памяти
```

Обнаруживает:
- Переполнение буфера
- Use-after-free
- Утечки памяти
- Stack overflow

### ThreadSanitizer (TSan)
Обнаружение гонок данных в многопоточном коде.

```sh
clang++ -fsanitize=thread -g main.cpp -o app
```

### UndefinedBehaviorSanitizer (UBSan)
Обнаружение неопределённого поведения.

```sh
clang++ -fsanitize=undefined -g main.cpp -o app
```

### Clangd
LSP-сервер для IDE:
- Автодополнение
- Переход к определению
- Подсветка ошибок в реальном времени
- Рефакторинг

## Рекомендации

1. Используйте **ClangFormat** для единого стиля в команде.
2. Включите **Clang-Tidy** в CI.
3. Запускайте **ASan** и **UBSan** в тестах.
4. Используйте **Clangd** в IDE для продуктивной разработки.
