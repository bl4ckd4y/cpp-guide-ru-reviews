# `std::format`: Современная библиотека форматирования C++ (C++20)

`std::format` — возможность, введённая в C++20, которая предоставляет типобезопасный и расширяемый способ форматирования текста. Это более безопасная замена устаревших функций форматирования в стиле C, таких как `printf`, и форматирования на основе потоков C++. Функция `std::format` находится в заголовочном файле `<format>`.

## Спецификаторы формата

`std::format` использует спецификаторы формата в фигурных скобках `{}`.

```c++
#include <format>
#include <string>

std::string formatted = std::format("Ответ: {}.", 42);
```

## Позиционные аргументы

Можно указать позицию форматируемых аргументов:

```c++
std::string formatted = std::format("{1} перед {0}", "world", "Hello");
// Вывод: "Hello перед world"
```

## Форматирование по типу

**Целые числа**: можно указать систему счисления, дополнение и т.д.

```c++
std::cout << std::format("Двоичное: {0:#b}, Восьмеричное: {0:#o}, Шестнадцатеричное: {0:#x}\n", 42);
// "Двоичное: 0b101010, Восьмеричное: 052, Шестнадцатеричное: 0x2a"
```

**Числа с плавающей точкой**: точность, научная нотация и т.д.

```c++
std::string float_format = std::format("Дробное: {:.2f}", 3.14159);  
// Вывод: "Дробное: 3.14"
```

**Строки**: выравнивание и ширина.

```c++
std::string string_format = std::format("Строка: {:>10}", "right");  
// Вывод: "Строка:      right"
```

## Обработка ошибок

### Проверка типов на этапе компиляции

Одно из преимуществ `std::format` — типобезопасность. Несовместимый спецификатор формата приводит к ошибке компиляции.

```c++
// Большинство компиляторов не скомпилируют эту строку:
// std::format("{:d}", "this is not a number");
```

### Ошибки времени выполнения

Если строка формата невалидна (например, непарная `{`), функция бросит исключение `std::format_error`.

```c++
try {
    auto s = std::format("Непарная скобка {", 42);
} catch (const std::format_error& e) {
    std::cerr << "Ошибка форматирования: " << e.what() << std::endl;
}
```

## Производительность

`std::format` в целом эффективнее строковых потоков для форматирования.

### Запись в место назначения (`std::format_to`)

`std::format` всегда возвращает новый `std::string`, что требует выделения памяти. Для критичного к производительности кода можно форматировать непосредственно в существующий буфер с помощью `std::format_to`.

```c++
#include <vector>
#include <iterator> // для std::back_inserter

std::string log_prefix = "LOG: ";
// Эффективное добавление к существующей строке
std::format_to(std::back_inserter(log_prefix), "Пользователь '{}' вошёл в систему.", "admin");
std::cout << log_prefix << std::endl; // "LOG: Пользователь 'admin' вошёл в систему."
```

## Форматирование пользовательских типов

### Форматирование перечислений

```c++
#include <format>
#include <iostream>
#include <string_view>

enum class Direction { North, East, South, West };

std::string_view to_string( Direction direction ) {
    switch (direction) {
	using enum Direction;
        case North: return "north";
        case East:  return "east";
        case South: return "south";
        case West:  return "west";
        default:    return "unknown";
    }
}

template<>
struct std::formatter<Direction> : std::formatter<std::string_view> {
    auto format( Direction direction, auto& context ) const {
        return std::formatter<std::string_view>::format( to_string( direction ), context );
    }
};

int main() {
    Direction direction = Direction::East;
    std::cout << std::format( "Направление: {}", direction ) << '\n';
}
```

### Пример: Point

```c++
#include <format>
#include <iostream>
#include <string>
#include <string_view>

struct Point {
    int x, y;
};

template <>
struct std::formatter<Point> : std::formatter<std::string_view> {
    auto format(Point p, format_context& ctx) const {
        std::string point_str = std::format("({}, {})", p.x, p.y);
        return std::formatter<std::string_view>::format(std::string_view(point_str), ctx);
    }
};

int main() {
    Point p = {10, 20};
    std::cout << std::format("|{}|\n", p);
}
```

### Пример: Person с пользовательским управлением форматом

Реализуем `std::formatter` для класса Person. Функция `parse` будет разбирать специальные символы, управляющие выводом:

- `{}` или `{:n}`: Формат «Имя Фамилия».
- `{:L}`: Формат «Фамилия, Имя».
- `{:f}`: Полный формат «Имя Фамилия (ID: 123)».
- `{:i}`: Только ID «123».

> **Ограничение примера:** `parse()` ниже разбирает только буквы `n`/`L`/`f`/`i`. Общие спецификаторы формата (`{:>20}`, выравнивание, точность для чисел и т.д.) для `Person` **не** действуют, пока явно не делегировать разбор/вывод базовому `std::formatter` (или не комбинировать подходы).

```c++
#include <format>
#include <iostream>
#include <string>
#include <string_view>

class Person {
public:
	Person() = delete;
	Person( unsigned long long id, const std::string& firstName, const std::string& lastName ) noexcept
		: _id( id ), _firstName( firstName ), _lastName( lastName ) {}

    auto getId() const noexcept -> unsigned long long { return _id; }
	auto getFirstName() const noexcept -> const std::string& { return _firstName; }
	auto getLastName() const noexcept -> const std::string& { return _lastName; }
private:
	unsigned long long _id;
	std::string _firstName;
	std::string _lastName;
};

template<>
struct std::formatter<Person> {
private:
    char _presentation = 'n';
    std::formatter<std::string_view> _string_formatter; 

public:
	constexpr auto parse(std::format_parse_context& context) {
		auto it = context.begin();
        auto end = context.end();

		if ( it != end && (*it == 'n' || *it == 'L' || *it == 'f' || *it == 'i') ) {
			_presentation = *it;
			++it;
		}

        return it;
	}
	
	auto format(const Person& person, std::format_context& context ) const {
        std::string temp_str;
		switch (_presentation) {
			case 'n':
				temp_str = std::format("{} {}", person.getFirstName(), person.getLastName());
                break;
			case 'L':
				temp_str = std::format("{}, {}", person.getLastName(), person.getFirstName());
                break;
			case 'f':
				temp_str = std::format("{} {} (ID: {})", person.getFirstName(), person.getLastName(), person.getId());
                break;
			case 'i':
				temp_str = std::format("{}", person.getId());
                break;
		}
        
        return _string_formatter.format(std::string_view(temp_str), context);
	}
};

int main() {
    Person p( 9500, "John", "Doe" );

    std::cout << std::format("Имя по умолчанию: {}\n", p);
    std::cout << std::format("Фамилия первая: {:L}\n", p);
    std::cout << std::format("Полные данные: {:f}\n", p);
    std::cout << std::format("Только ID: {:i}\n", p);
}
```

Вывод:
```text
Имя по умолчанию: John Doe
Фамилия первая: Doe, John
Полные данные: John Doe (ID: 9500)
Только ID: 9500
```
