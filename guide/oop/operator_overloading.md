# Перегрузка операторов

Перегрузка операторов позволяет определить поведение стандартных операторов (+, -, <<, == и т.д.) для пользовательских типов.

## Синтаксис

```c++
class Vector2D {
public:
    float x, y;
    Vector2D(float x, float y) : x(x), y(y) {}

    // Перегрузка как функция-член
    Vector2D operator+(const Vector2D& other) const {
        return Vector2D(x + other.x, y + other.y);
    }

    Vector2D operator-(const Vector2D& other) const {
        return Vector2D(x - other.x, y - other.y);
    }

    Vector2D operator*(float scalar) const {
        return Vector2D(x * scalar, y * scalar);
    }

    bool operator==(const Vector2D& other) const {
        return x == other.x && y == other.y;
    }
};
```

## Перегрузка оператора вывода `<<`

Должна быть `friend`-функцией, так как левый операнд — `std::ostream`:

```c++
class Vector2D {
public:
    float x, y;

    friend std::ostream& operator<<(std::ostream& os, const Vector2D& v) {
        os << "(" << v.x << ", " << v.y << ")";
        return os;
    }
};

std::cout << Vector2D(1, 2); // "(1, 2)"
```

## Перегрузка оператора `[]`

```c++
class Array {
    int data[10];
public:
    int& operator[](int index) { return data[index]; }
    const int& operator[](int index) const { return data[index]; }
};
```

## Перегрузка инкремента/декремента

```c++
class Counter {
    int value;
public:
    Counter(int v) : value(v) {}

    Counter& operator++() { ++value; return *this; }       // Префикс ++c
    Counter operator++(int) { Counter tmp = *this; ++value; return tmp; } // Постфикс c++
};
```

## Перегрузка оператора присваивания `=`

У класса с динамическими ресурсами нельзя ограничиваться «скопировать поля» в духе `if (this != &other) { delete...; new... }` **в таком порядке**, что сначала `delete`, потом `new` — при исключении из `new` ресурс потерян. Безопасный порядок и полный набор спецфункций — в [правиле пяти](./rule_of_five.md) (сначала выделить и скопировать в новую память, затем освободить старую).

```c++
class MyClass {
public:
    MyClass& operator=(const MyClass& other) {
        if (this == &other) return *this;
        // Реальная реализация: см. rule_of_five / copy-and-swap
        return *this;
    }
};
```

## Какие операторы можно перегружать

Можно: `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `>`, `<=`, `>=`, `[]`, `()`, `<<`, `>>`, `++`, `--`, `=`, `+=`, `-=`, `->`, и другие.

Нельзя: `::`, `.`, `.*`, `?:`, `sizeof`.

## Рекомендации

- Перегружайте операторы только когда это **интуитивно понятно**.
- Сохраняйте **симметрию**: если `a + b` работает, `b + a` тоже должно.
- Возвращайте `*this` из составных операторов (`+=`, `-=`).
- Используйте `friend` для бинарных операторов с левым операндом другого типа.
