# `= default` и `= delete`

## `= default`

Указывает компилятору сгенерировать реализацию по умолчанию для специальной функции-члена.

```c++
class MyClass {
public:
  MyClass() = default; // Компилятор генерирует конструктор по умолчанию
  MyClass(int x) : value(x) { }
  int value;
};
```

## `= delete`

Явно удаляет специальную функцию-член. Попытка её использования — ошибка компиляции.

```c++
class NonCopyable {
public:
  NonCopyable() = default;
  NonCopyable(const NonCopyable&) = delete; // Конструктор копирования удалён
};

NonCopyable obj1;
// NonCopyable obj2 = obj1; // ОШИБКА: конструктор копирования удалён
```

## Запрет конкретных перегрузок

```c++
class SpecificConstructor {
public:
  SpecificConstructor(double value) { }
  SpecificConstructor(int) = delete; // Запрет конструирования из int
};

SpecificConstructor obj(42.0);  // OK
// SpecificConstructor obj2(42); // ОШИБКА: int-конструктор удалён
```

## Примеры использования

```c++
struct A {
    int x;
    A(int x = 1): x(x) {} // Пользовательский конструктор
};

struct B : A {
    // B::B() неявно определён, вызывает A::A()
};

struct D : A {
    D(int y) : A(y) {}
    // D::D() не объявлен — есть другой конструктор
};

struct E : A {
    E(int y) : A(y) {}
    E() = default; // Явно по умолчанию
};

struct F {
    int& ref;     // ссылочный член
    const int c;  // const-член
    // F::F() неявно удалён
};
```
