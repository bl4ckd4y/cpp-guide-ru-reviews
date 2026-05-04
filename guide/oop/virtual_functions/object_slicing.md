# Срезка объектов (Object Slicing)

## Проблема

При присваивании производного объекта переменной базового типа **по значению** — производная часть «срезается».

```c++
class Base {
public:
    int base_data = 1;
    virtual void identify() { std::cout << "Base\n"; }
};

class Derived : public Base {
public:
    int derived_data = 2;
    void identify() override { std::cout << "Derived\n"; }
};

Derived d;
Base b = d; // СРЕЗКА: derived_data потеряна!
b.identify(); // "Base" — виртуальность не работает по значению
```

## Почему это происходит

`Base b = d` вызывает конструктор копирования `Base`, который копирует только члены `Base`. Данные `Derived` теряются.

## Как избежать

### Используйте указатели или ссылки

```c++
Derived d;
Base& ref = d;       // Ссылка — нет срезки
ref.identify();       // "Derived"

Base* ptr = &d;       // Указатель — нет срезки
ptr->identify();      // "Derived"
```

### Используйте `std::unique_ptr`

```c++
std::vector<std::unique_ptr<Base>> shapes;
shapes.push_back(std::make_unique<Derived>());
shapes[0]->identify(); // "Derived"
```

## Срезка в контейнерах

```c++
std::vector<Base> vec;
vec.push_back(Derived()); // СРЕЗКА!

// Правильно:
std::vector<std::unique_ptr<Base>> vec;
vec.push_back(std::make_unique<Derived>()); // OK
```

## Правило

> Всегда работайте с полиморфными объектами через **указатели** или **ссылки**, никогда по значению.
