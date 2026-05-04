# Ковариантные типы возврата

## Что это

При переопределении виртуальной функции допускается возвращать **указатель или ссылку на более конкретный тип** (производный от возвращаемого типа базовой функции).

## Пример

```c++
class Base {
public:
    virtual Base* clone() const {
        return new Base(*this);
    }
    virtual ~Base() = default;
};

class Derived : public Base {
public:
    // Возвращает Derived* вместо Base* — ковариантный возврат
    Derived* clone() const override {
        return new Derived(*this);
    }
};

int main() {
    Derived d;
    Derived* d2 = d.clone(); // Тип Derived* — не нужен static_cast
    
    Base* bp = &d;
    Base* b2 = bp->clone(); // Через Base* — возвращает Base*, но реально Derived
    
    delete d2;
    delete b2;
}
```

## Правила

- Работает только с **указателями и ссылками**.
- Возвращаемый тип должен быть **ковариантным**: `Derived*` вместо `Base*` (или `Derived&` вместо `Base&`).
- Не работает с умными указателями (`std::unique_ptr<Derived>` не ковариантен `std::unique_ptr<Base>`).

## Когда это полезно

- Паттерн **Prototype** (клонирование объектов).
- Фабричные методы, возвращающие конкретный тип при прямом вызове.
