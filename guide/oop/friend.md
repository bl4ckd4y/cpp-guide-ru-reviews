# Friend (дружественные функции и классы)

Ключевое слово `friend` предоставляет внешней функции или классу доступ к `private` и `protected` членам класса.

## Дружественная функция

Не является членом класса, но может обращаться к его приватным членам.

```c++
class Box {
private:
    int length;
public:
    Box(int l) : length(l) {}
    friend int getLength(const Box& b); // Объявление дружбы
};

int getLength(const Box& b) {
    return b.length; // Доступ к приватному члену
}
```

## Дружественный класс

Все функции-члены дружественного класса получают доступ к приватным членам.

- Дружба **односторонняя**.
- Дружба **не транзитивна**.
- Дружба **не наследуется**.

```c++
class Box {
private:
    int length;
public:
    Box(int l) : length(l) {}
    friend class BoxInspector;
};

class BoxInspector {
public:
    int inspectLength(const Box& b) { return b.length; }
};
```

## Дружественная функция-член

Можно объявить дружественной конкретную функцию-член другого класса:

```c++
class Box;

class BoxInspector {
public:
    int inspectLength(const Box& b);
};

class Box {
private:
    int length;
public:
    Box(int l) : length(l) {}
    friend int BoxInspector::inspectLength(const Box& b);
};

int BoxInspector::inspectLength(const Box& b) {
    return b.length;
}
```

## `friend` и перегрузка операторов

Одно из главных применений — перегрузка операторов `<<`, `>>`, `+` и других.

### Как функция-член

```c++
class Cents {
    int m_cents;
public:
    Cents(int c) : m_cents(c) {}
    Cents operator+(const Cents& other) const {
        return Cents(m_cents + other.m_cents);
    }
};
```

### Как дружественная функция

Необходима, когда левый операнд — не наш класс (например, `std::ostream`):

```c++
class Cents {
    int m_cents;
public:
    Cents(int c) : m_cents(c) {}

    friend std::ostream& operator<<(std::ostream& os, const Cents& c) {
        os << c.m_cents << " центов";
        return os;
    }
};

std::cout << Cents(5); // "5 центов"
```

## Когда использовать `friend`

| Сценарий | Рекомендация |
|:---|:---|
| Перегрузка `<<` / `>>` | `friend` — идиоматический выбор |
| Тесно связанные классы | Рассмотрите `friend` |
| Единичная вспомогательная функция | Предпочтите публичный API |
