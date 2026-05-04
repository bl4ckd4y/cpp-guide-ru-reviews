# Статические члены

## Статические переменные-члены

Принадлежат **классу**, а не отдельному экземпляру. Одна копия для всех объектов.

```c++
class Counter {
public:
    static int count; // Объявление

    Counter() { ++count; }
    ~Counter() { --count; }
};

// Определение (обязательно в .cpp файле)
int Counter::count = 0;

int main() {
    Counter a, b, c;
    std::cout << Counter::count; // 3
}
```

### Inline static (C++17)

```c++
class Counter {
public:
    inline static int count = 0; // Определение прямо в классе
};
```

## Статические функции-члены

Не привязаны к экземпляру, нет `this`-указателя. Могут обращаться только к статическим членам.

```c++
class MathUtils {
public:
    static double pi() { return 3.14159265; }
    static int max(int a, int b) { return (a > b) ? a : b; }
};

double p = MathUtils::pi();
int m = MathUtils::max(5, 10);
```

## Статические константы

```c++
class Config {
public:
    static constexpr int MAX_SIZE = 100;
    static constexpr double VERSION = 2.0;
};
```

## Когда использовать

- **Счётчики экземпляров**: Отслеживание количества объектов.
- **Общие ресурсы**: Пул подключений, кэш.
- **Утилиты**: Математические функции, фабрики.
- **Константы**: Конфигурационные значения.
