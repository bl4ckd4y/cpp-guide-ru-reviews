# Конструкторы

Конструкторы — специальные функции-члены, вызываемые при создании объектов класса. Они выполняют инициализацию и выделение ресурсов.

## Конструктор по умолчанию

Не принимает параметров. Если вы не объявляете никаких конструкторов, компилятор генерирует его автоматически.

```c++
class MyClass {
public:
    MyClass() {
        std::cout << "Конструктор по умолчанию вызван" << std::endl;
    }
};
```

## Параметризованный конструктор

Принимает аргументы для инициализации.

```c++
class MyClass {
public:
    int value;
    MyClass(int v) : value(v) {}
};

MyClass obj(10); // value = 10
```

## Список инициализации членов

Предпочтительный способ инициализации — через список инициализации после двоеточия.

```c++
class MyClass {
private:
    int x;
    double y;
    std::string name;

public:
    MyClass(int x, double y, const std::string& name)
        : x(x), y(y), name(name)  // Список инициализации
    {
        // Тело конструктора (может быть пустым)
    }
};
```

**Обязательно используйте список инициализации для:**
- `const`-членов
- Ссылочных членов
- Членов без конструктора по умолчанию
- Базовых классов

## Делегирующие конструкторы (C++11)

Один конструктор может вызывать другой.

```c++
class MyClass {
public:
    MyClass() : MyClass(0) {}           // Делегирует
    MyClass(int x) : MyClass(x, 0) {}  // Делегирует
    MyClass(int x, int y) : x(x), y(y) {} // Основной

private:
    int x, y;
};
```

## Конструктор копирования

Создаёт новый объект как копию существующего.

### Пример: класс с копированием и копирующим присваиванием

```c++
class MyClass {
public:
    int* data;

    MyClass(int val) : data(new int(val)) {}

    // Конструктор копирования (глубокое копирование)
    MyClass(const MyClass& other) : data(new int(*other.data)) {}

    MyClass& operator=(const MyClass& other) {
        if (this == &other) return *this;
        int* new_data = new int(*other.data);
        delete data;
        data = new_data;
        return *this;
    }

    ~MyClass() { delete data; }
};
```

## Конструктор перемещения (C++11)

«Ворует» ресурсы из временного объекта вместо копирования.

### Пример: только перемещающий конструктор

```c++
class MyClass {
public:
    int* data;

    MyClass(MyClass&& other) noexcept : data(other.data) {
        other.data = nullptr; // Обнулить источник
    }
};
```

## Явные конструкторы (`explicit`)

Предотвращает неявные преобразования.

```c++
class Fraction {
public:
    explicit Fraction(int num, int den = 1) : num(num), den(den) {}
private:
    int num, den;
};

// Fraction f = 5; // ОШИБКА: explicit запрещает неявное преобразование
Fraction f(5);     // OK
```

## Агрегатная инициализация

Для простых структур без пользовательских конструкторов:

```c++
struct Point {
    int x;
    int y;
};

Point p = {1, 2}; // Агрегатная инициализация
Point p2{3, 4};   // То же самое
```

## См. также

[Семантика копирования и перемещения](./copy_and_move.md) · [Правило пяти](./rule_of_five.md) · [Правило нуля](./rule_of_zero.md)
