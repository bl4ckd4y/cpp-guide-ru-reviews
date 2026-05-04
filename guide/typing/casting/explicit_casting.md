# Явное приведение типов

## C-стиль приведения (избегайте!)

```c++
double d = 3.14;
int i = (int)d;     // C-стиль
int j = int(d);     // Функциональный стиль
```

**Проблемы**: Слишком мощное, не проверяется компилятором, трудно искать в коде.

## Приведения C++

C++ предоставляет четыре оператора приведения с разными уровнями безопасности:

### `static_cast` — Безопасное приведение
Для известных, безопасных преобразований (подробнее: [static_cast](./static_cast.md)).

```c++
double d = 3.14;
int i = static_cast<int>(d); // Явное, безопасное
```

### `dynamic_cast` — Полиморфное приведение
Для преобразования в иерархии наследования с проверкой в runtime (подробнее: [dynamic_cast](./dynamic_cast.md)).

```c++
Base* base = getDerived();
Derived* derived = dynamic_cast<Derived*>(base);
if (derived) { /* OK */ }
```

### `const_cast` — Снятие const
Удаляет `const` или `volatile` квалификатор.

```c++
const int x = 10;
int* p = const_cast<int*>(&x);
// *p = 20; // Неопределённое поведение, если x изначально const!
```

**Используйте только** при работе с легаси API, которое не поддерживает `const`.

### `reinterpret_cast` — Низкоуровневое приведение
Побитовая переинтерпретация. Крайне опасно.

```c++
int x = 42;
char* bytes = reinterpret_cast<char*>(&x);
```

## Какое приведение использовать?

| Ситуация | Оператор |
|:---|:---|
| Числовые преобразования | `static_cast` |
| Полиморфные иерархии | `dynamic_cast` |
| Снятие const | `const_cast` |
| Низкоуровневая работа с памятью | `reinterpret_cast` |
| Никогда | C-стиль `(type)` |

## См. также

Отдельных статей только про `const_cast` и `reinterpret_cast` в этом репозитории пока нет; справка: [const_cast](https://en.cppreference.com/w/cpp/language/const_cast), [reinterpret_cast](https://en.cppreference.com/w/cpp/language/reinterpret_cast). См. также [static_cast](./static_cast.md), [dynamic_cast](./dynamic_cast.md).
