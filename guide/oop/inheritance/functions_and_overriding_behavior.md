# Функции и переопределение поведения

## Вызов функций базового класса

Производный класс может вызывать функции базового через `Base::function()`.

```c++
class Base {
public:
    void greet() { std::cout << "Привет от Base\n"; }
};

class Derived : public Base {
public:
    void greet() {
        Base::greet(); // Вызов функции базового класса
        std::cout << "Привет от Derived\n";
    }
};
```

## Скрытие функций (name hiding)

Если производный класс объявляет функцию с тем же именем, она **скрывает** все перегрузки базового класса.

```c++
class Base {
public:
    void print(int x) { std::cout << "int: " << x << "\n"; }
    void print(double x) { std::cout << "double: " << x << "\n"; }
};

class Derived : public Base {
public:
    void print(int x) { std::cout << "Derived int: " << x << "\n"; }
    // print(double) из Base теперь СКРЫТА!
};

Derived d;
d.print(42);    // OK: Derived::print(int)
// d.print(3.14); // ОШИБКА: Base::print(double) скрыта
d.Base::print(3.14); // OK: явный вызов
```

## Восстановление с помощью `using`

```c++
class Derived : public Base {
public:
    using Base::print; // Восстанавливает все перегрузки Base::print
    void print(int x) { std::cout << "Derived int: " << x << "\n"; }
};

Derived d;
d.print(42);   // Derived::print(int)
d.print(3.14); // OK: Base::print(double)
```

## Конструкторы производного класса

Производный класс инициализирует базовый через список инициализации:

```c++
class Base {
public:
    Base(int x) : value(x) {}
protected:
    int value;
};

class Derived : public Base {
public:
    Derived(int x, int y) : Base(x), extra(y) {}
private:
    int extra;
};
```
