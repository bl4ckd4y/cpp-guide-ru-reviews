# Виртуальные деструкторы

## Проблема

Если удалить производный объект через базовый указатель **без** виртуального деструктора — деструктор производного класса **не вызывается**. Это приводит к утечкам ресурсов.

```c++
class Base {
public:
    ~Base() { std::cout << "~Base\n"; } // НЕ виртуальный!
};

class Derived : public Base {
    int* data;
public:
    Derived() : data(new int[100]) {}
    ~Derived() { delete[] data; std::cout << "~Derived\n"; }
};

Base* ptr = new Derived();
delete ptr; // Вызовется только ~Base — УТЕЧКА ПАМЯТИ!
```

## Решение

```c++
class Base {
public:
    virtual ~Base() { std::cout << "~Base\n"; }
};

class Derived : public Base {
    int* data;
public:
    Derived() : data(new int[100]) {}
    ~Derived() override { delete[] data; std::cout << "~Derived\n"; }
};

Base* ptr = new Derived();
delete ptr; // ~Derived, затем ~Base — корректно!
```

## Правило

> Если класс имеет хотя бы одну виртуальную функцию — его деструктор **должен быть виртуальным**.

Это одно из самых важных правил в C++. Нарушение — причина тонких утечек памяти и неопределённого поведения.
