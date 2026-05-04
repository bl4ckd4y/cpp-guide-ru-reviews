# Файловая система (`<filesystem>`)

Стандарт C++17 ввёл библиотеку `<filesystem>`, которая предоставляет надёжный и платформонезависимый способ работы с файлами и каталогами. Эта библиотека в основном предназначена для манипуляций с путями, каталогами и атрибутами файлов, а не для чтения и записи содержимого. Для работы с содержимым следует использовать файловые потоки (`<fstream>`).

## Основные концепции

В основе библиотеки `<filesystem>` лежит объект `std::filesystem::path`. Он представляет путь в файловой системе и обеспечивает единообразную работу с путями вне зависимости от операционной системы.

- `std::filesystem::path`: Представляет путь к файлу или каталогу.
- `std::filesystem::directory_entry`: Представляет запись в каталоге.
- `std::filesystem::directory_iterator`: Позволяет итерировать по записям каталога.
- `std::filesystem::recursive_directory_iterator`: Итерация по каталогу и его подкаталогам.

## Объект Path

### Манипуляции с путями

**Конкатенация**: Используйте оператор `/` для добавления к пути. Это предпочтительный, платформонезависимый способ построения путей.

**Декомпозиция**:

- `root_name()`: Корневое имя пути (например, "C:" на Windows).
- `root_directory()`: Корневой каталог (например, "/").
- `root_path()`: Полный корневой путь.
- `relative_path()`: Путь относительно корня.
- `parent_path()`: Родительский каталог.
- `filename()`: Имя файла.
- `stem()`: Имя файла без расширения.
- `extension()`: Расширение файла.

Пример:

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path p("/foo/bar.txt");
    std::cout << "path: " << p << std::endl;
    std::cout << "parent_path: " << p.parent_path() << std::endl;
    std::cout << "filename: " << p.filename() << std::endl;
    std::cout << "stem: " << p.stem() << std::endl;
    std::cout << "extension: " << p.extension() << std::endl;
    return 0;
}
```

### Атрибуты файлов

- `file_size(p)`: Размер файла в байтах.
- `is_regular_file(p)`, `is_directory(p)`, `is_symlink(p)` и т.д.: Проверка типа записи.
- `permissions(p, perms, options)`: Управление правами доступа.
- `last_write_time(p, new_time)`: Получение или установка времени последнего изменения.
- `status(p)`: Возвращает статус пути (тип и права).

### Запросы к файловой системе

- `current_path()`: Получение или установка текущего рабочего каталога.
- `absolute(p)`: Возвращает абсолютный путь.
- `relative(p, base)`: Путь `p` относительно базового пути.
- `space(p)`: Запрос свободного и доступного пространства.

### Операции с файлами и каталогами

- `exists(p)`: Проверяет существование файла или каталога.
- `create_directory(p)`: Создаёт новый каталог.
- `create_directories(p)`: Создаёт каталог и все необходимые родительские каталоги.
- `remove(p)`: Удаляет файл или пустой каталог.
- `remove_all(p)`: Рекурсивно удаляет файл или каталог со всем содержимым. Используйте осторожно!
- `rename(from, to)`: Переименовывает или перемещает файл или каталог.
- `copy(from, to, options)`: Копирует файлы или каталоги.
- `copy_file(from, to, options)`: Копирует один файл.
- `resize_file(p, new_size)`: Изменяет размер файла.

### Опции копирования

- `copy_options::recursive`: Копирует подкаталоги и их содержимое.
- `copy_options::overwrite_existing`: Заменяет файл назначения, если он существует.
- `copy_options::skip_existing`: Пропускает копирование, если файл назначения существует.

### Итерирование каталогов

- `directory_iterator(p)`: Итерация по содержимому каталога.
- `recursive_directory_iterator(p)`: Итерация по каталогу и всем подкаталогам.

## Базовые примеры

### Проверка существования файла или каталога

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path p("some_file.txt");
    if (std::filesystem::exists(p)) {
        std::cout << p << " существует.\n";
    } else {
        std::cout << p << " не существует.\n";
    }
    return 0;
}
```

### Создание каталога

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path dir("new_directory");
    if (std::filesystem::create_directory(dir)) {
        std::cout << "Каталог создан успешно.\n";
    } else {
        std::cout << "Не удалось создать каталог.\n";
    }
    return 0;
}
```

### Список файлов в каталоге

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path dir(".");
    for (const auto &entry : std::filesystem::directory_iterator(dir)) {
        std::cout << entry.path() << std::endl;
    }
    return 0;
}
```

### Удаление файла

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path file_to_remove("some_file.txt");
    if (std::filesystem::remove(file_to_remove)) {
        std::cout << "Файл удалён успешно.\n";
    } else {
        std::cout << "Не удалось удалить файл.\n";
    }
    return 0;
}
```

### Размер и тип файла

```c++
#include <iostream>
#include <filesystem>

int main() {
    std::filesystem::path p("some_file.txt");
    if (std::filesystem::exists(p)) {
        auto fsize = std::filesystem::file_size(p);
        std::cout << "Размер файла: " << fsize << " байт.\n";
        if (std::filesystem::is_regular_file(p)) {
            std::cout << p << " — обычный файл.\n";
        }
    }
    return 0;
}
```

## Обработка ошибок

Операции с файловой системой могут завершиться неудачей по многим причинам: права доступа, несуществующие файлы, заполненные диски и т.д. Библиотека предоставляет два способа обработки ошибок:

- `std::error_code`: Большинство функций имеют перегрузку, принимающую объект `std::error_code`. При ошибке объект устанавливается, и исключение не бросается.

- `std::filesystem::filesystem_error`: Если вы используете перегрузку без `error_code` и происходит ошибка, бросается исключение.

```c++
#include <iostream>
#include <filesystem>

int main() {
    // Использование error_code
    std::error_code ec;
    std::filesystem::remove("non_existent_file.txt", ec);
    if (ec) {
        std::cerr << "Ошибка удаления файла: " << ec.message() << std::endl;
    }

    // Использование исключений
    try {
        std::filesystem::remove("another_non_existent_file.txt");
    } catch (const std::filesystem::filesystem_error& e) {
        std::cerr << "Ошибка: " << e.what() << std::endl;
    }

    return 0;
}
```

## Символические и жёсткие ссылки

Ссылки — это указатели на файлы или каталоги. Два основных типа: жёсткие ссылки и символические (мягкие) ссылки.

- `create_hard_link(target, link)`: Создаёт жёсткую ссылку.
- `create_symlink(target, link)`: Создаёт символическую ссылку.
- `create_directory_symlink(target, link)`: Портируемый способ создания symlink на каталог.

```c++
#include <iostream>
#include <filesystem>
#include <fstream>

int main() {
    std::ofstream("target.txt") << "Это целевой файл.";

    std::filesystem::create_hard_link("target.txt", "hard_link.txt");
    std::filesystem::create_symlink("target.txt", "symlink.txt");

    std::cout << "is_symlink(symlink.txt): " << std::filesystem::is_symlink("symlink.txt") << std::endl;
    std::cout << "is_regular_file(hard_link.txt): " << std::filesystem::is_regular_file("hard_link.txt") << std::endl;

    return 0;
}
```

## Управление правами доступа

Библиотека `<filesystem>` предоставляет портируемый способ управления правами доступа к файлам. Права моделируются по образцу POSIX: три набора (владелец, группа, остальные), каждый с правами чтение, запись и выполнение.

- `std::filesystem::perms`: Перечисление битов прав доступа.
- `permissions(path, prms, options)`: Функция установки/получения прав.
- `std::filesystem::perm_options`: Перечисление способов установки прав (`add`, `remove`, `replace`).

```c++
#include <iostream>
#include <filesystem>
#include <fstream>

int main() {
    std::ofstream("myfile.txt");

    // Установить права: владелец — чтение/запись, группа — чтение, остальные — чтение.
    std::filesystem::permissions("myfile.txt",
        std::filesystem::perms::owner_read | std::filesystem::perms::owner_write |
        std::filesystem::perms::group_read | std::filesystem::perms::others_read,
        std::filesystem::perm_options::replace);

    // Добавить право выполнения для владельца
    std::filesystem::permissions("myfile.txt",
        std::filesystem::perms::owner_exec,
        std::filesystem::perm_options::add);

    return 0;
}
```
