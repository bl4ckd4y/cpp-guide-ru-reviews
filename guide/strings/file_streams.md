# Файловые потоки

Файловые потоки в C++ предоставляют механизм для работы с файлами, интегрируясь с системой потокового ввода-вывода языка. Они являются частью стандартной библиотеки C++ в заголовочном файле `<fstream>`. Три основных класса: `std::ifstream` для чтения, `std::ofstream` для записи и `std::fstream` для чтения и записи.

## Типы потоков

### Входной файловый поток: `std::ifstream`

**Назначение**: Чтение данных из файлов.

```c++
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::ifstream inputFile("example.txt");
    if (!inputFile.is_open()) {
        std::cerr << "Ошибка открытия файла для чтения!" << std::endl;
        return 1;
    }

    std::string line;
    while (std::getline(inputFile, line)) {
        std::cout << line << std::endl;
    }

    // inputFile закрывается автоматически при выходе из области видимости (RAII)
    return 0;
}
```

### Выходной файловый поток: `std::ofstream`

**Назначение**: Запись данных в файлы.

```c++
#include <fstream>
#include <iostream>

int main() {
    // std::ios::trunc по умолчанию — перезаписывает файл
    std::ofstream outputFile("example.txt");
    if (!outputFile.is_open()) {
        std::cerr << "Ошибка открытия файла для записи!" << std::endl;
        return 1;
    }

    outputFile << "Это первая строка.\n";
    outputFile << "Это вторая строка.\n";
    
    // outputFile закрывается автоматически в конце области видимости
    return 0;
}
```

### Файловый поток ввода-вывода: `std::fstream`

**Назначение**: Чтение и запись из/в файлы.

```c++
#include <fstream>
#include <iostream>
#include <string>

int main() {
    std::fstream file("example.txt", std::ios::in | std::ios::out | std::ios::app);
    if (!file.is_open()) {
        std::cerr << "Ошибка открытия файла!" << std::endl;
        return 1;
    }

    // Дополнение файла
    file << "Добавляем новую строку.\n";

    // Перемещение указателя чтения в начало
    file.seekg(0, std::ios::beg);

    std::string line;
    std::cout << "Содержимое файла после дополнения:\n";
    while (std::getline(file, line)) {
        std::cout << line << std::endl;
    }

    return 0;
}
```

## RAII и файловые потоки

RAII (Resource Acquisition Is Initialization — Получение ресурса есть инициализация) — ключевая концепция C++, фундаментальная для файловых потоков. Когда объект потока создаётся, он захватывает файловый ресурс. При выходе объекта из области видимости деструктор автоматически закрывает файл.

```c++
#include <fstream>
#include <iostream>

void process_file() {
    std::ofstream file("temp.txt"); // Файл открыт
    if (!file.is_open()) {
        throw std::runtime_error("Не удалось открыть файл");
    }
    file << "Data";
    // Нет нужды вызывать file.close(). Это сделает деструктор.
} // file выходит из области видимости и автоматически закрывается
```

## Управление состоянием

Каждый поток поддерживает набор внутренних **флагов состояния**. Их следует проверять после каждой операции ввода-вывода.

| Флаг состояния | Функция-член | Значение | Типичная причина |
| :--- | :--- | :--- | :--- |
| `goodbit` | `.good()` | Никакие флаги не установлены; поток готов к операциям. | Поток только что открыт или последняя операция успешна. |
| `eofbit` | `.eof()` | Операция ввода достигла конца файла. | Попытка чтения за последним символом файла. |
| `failbit` | `.fail()` | Логическая ошибка; ошибка форматирования или преобразования. Поток потенциально восстановим. | Попытка извлечь `int`, когда в файле буквы. |
| `badbit` | `.bad()` | Серьёзная ошибка ввода-вывода. Поток, вероятно, невосстановим. | Физическая ошибка чтения диска. |

### Пример: проверка состояния потока

```c++
#include <fstream>
#include <iostream>

int main() {
    std::ifstream file("data.txt");

    if (!file) { 
        std::cerr << "Ошибка: не удалось открыть файл.\n";
        return 1;
    }

    int value;
    file >> value;

    if (file.eof()) {
        std::cout << "Чтение завершено: достигнут конец файла.\n";
    } else if (file.fail()) {
        std::cout << "Ошибка: не удалось прочитать целое число из файла.\n";
    } else if (file.good()) {
        std::cout << "Успешно прочитано значение: " << value << "\n";
    }
}
```

### Использование `clear()` и `exceptions()`

`clear()`: Сбрасывает флаги состояния.

```c++
file.clear(); // Сбрасывает failbit/eofbit в goodbit
file.seekg(0, std::ios::beg); // Переход в начало
```

`exceptions()`: Настраивает поток на автоматический выброс исключения `std::ios_base::failure` при установке определённого флага.

```c++
std::ifstream error_file;
error_file.exceptions(std::ifstream::failbit | std::ifstream::badbit);

try {
    error_file.open("nonexistent.txt");
} catch (const std::ios_base::failure& e) {
    std::cerr << "Исключение ввода-вывода: " << e.what() << std::endl;
}
```

### Что происходит БЕЗ вызова `exceptions()`? (Поведение по умолчанию)

Без включённых исключений поток работает в режиме «тихого отказа»:

1. **Исключение не выбрасывается**: Выполнение программы не прерывается.
2. **Устанавливается флаг состояния**: `failbit` или `badbit`.
3. **Поток становится «зомби»**: Все последующие операции ввода-вывода ничего не делают.

```c++
#include <fstream>
#include <iostream>

int main() {
    std::ifstream file("nonexistent.txt");

    if (!file) {
        std::cerr << "Файл не удалось открыть.\n";
    }

    int value;
    file >> value; // Эта операция ничего не сделает

    if (file.fail()) {
        std::cerr << "Не удалось прочитать целое число.\n";
    }
    
    return 0;
}
```

### Основные методы

- `open(filename, mode)`: Открывает файл в указанном режиме (`std::ios::in`, `std::ios::out`, `std::ios::app` и т.д.)
- `close()`: Закрывает файл.
- `eof()`: Проверяет достижение конца файла.
- `getline()`: Читает строку из файла.
- Операторы `>>` и `<<` для чтения и записи.
- `seekg()` и `seekp()` для перемещения указателей чтения и записи.

### Сброс состояния потока

```c++
file.clear();
file.seekg(0, std::ios::beg);
```

## Пример: обработка исключений

```c++
#include <fstream>
#include <iostream>

int main() {
    std::ifstream file;
    file.exceptions(std::ifstream::failbit | std::ifstream::badbit);

    try {
        file.open("nonexistent.txt");
    } catch (const std::ifstream::failure& e) {
        std::cerr << "Исключение открытия/чтения файла: " << e.what() << std::endl;
    }
    return 0;
}
```

## Пример: запись форматированного лог-файла

```c++
#include <cstdio>
#include <fstream>
#include <format>
#include <iterator>
#include <print>
#include <string>

struct LogEntry {
    int event_id;
    std::string user;
    std::string message;
};

int main() {
    LogEntry entry1 = {101, "admin", "Пользователь успешно вошёл."};
    LogEntry entry2 = {205, "guest", "Неудачная попытка входа."};

    std::ofstream log_file("app.log");
    if (!log_file) {
        std::println(stderr, "Ошибка: не удалось открыть файл лога.");
        return 1;
    }

    auto file_iter = std::ostream_iterator<char>(log_file);

    std::format_to(file_iter, "[ID: {}] Пользователь '{}': {}\n", 
                   entry1.event_id, entry1.user, entry1.message);
    std::format_to(file_iter, "[ID: {}] Пользователь '{}': {}\n", 
                   entry2.event_id, entry2.user, entry2.message);

    return 0;
}
```

## Пример: построение динамического SQL-запроса

```c++
#include <iostream>
#include <format>
#include <string>
#include <vector>
#include <iterator>

int main() {
    std::string query = "SELECT id, name FROM users WHERE ";
    std::vector<std::string> conditions;

    conditions.push_back("status = 'active'");
    conditions.push_back("level > 5");
    
    auto string_inserter = std::back_inserter(query);

    for (size_t i = 0; i < conditions.size(); ++i) {
        if (i > 0) {
            std::format_to(string_inserter, " AND ");
        }
        std::format_to(string_inserter, "({})", conditions[i]);
    }
    std::format_to(string_inserter, ";");

    std::cout << "Сгенерированный запрос: " << query << std::endl;
    return 0;
}
```

## Пример: бинарные файловые операции

> [!WARNING]
> Пример ниже с `reinterpret_cast` и «сырой» структурой `Person` из `char[]` — **учебная иллюстрация**. В реальном коде: padding и выравнивание зависят от платформы, порядок байтов (endianness) не переносим, при `std::string` или указателях внутри структуры так писать нельзя (UB / краш). Для сериализации используйте явный формат (JSON, protobuf и т.д.).

Файловые потоки могут работать с бинарными данными — это важно для чтения и записи нетекстовых файлов или эффективного хранения структур данных.

```c++
#include <fstream>
#include <iostream>

struct Person {
    char name[50];
    int age;
};

int main() {
    Person person = {"John Doe", 30};

    // Запись в бинарный файл
    std::ofstream outFile("person.bin", std::ios::binary);
    if (outFile.is_open()) {
        outFile.write(reinterpret_cast<const char*>(&person), sizeof(Person));
    }
    outFile.close();

    // Чтение из бинарного файла
    Person readPerson;
    std::ifstream inFile("person.bin", std::ios::binary);
    if (inFile.is_open()) {
        inFile.read(reinterpret_cast<char*>(&readPerson), sizeof(Person));
        std::cout << "Имя: " << readPerson.name << ", Возраст: " << readPerson.age << std::endl;
    }
    inFile.close();
    
    return 0;
}
```
