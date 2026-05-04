# static_cast

## Что это?

`static_cast` — оператор приведения для **безопасных, проверяемых на этапе компиляции** преобразований.

## Числовые преобразования

```c++
double d = 3.14;
int i = static_cast<int>(d); // 3 (отбрасывает дробную часть)

int x = 10;
double y = static_cast<double>(x); // 10.0
```

## Преобразования в иерархии наследования

### Вверх по иерархии (безопасно)
```c++
Derived* d = new Derived();
Base* b = static_cast<Base*>(d); // Всегда безопасно (неявно)
```

### Вниз по иерархии (опасно!)
```c++
Base* b = new Derived();
Derived* d = static_cast<Derived*>(b); // Компилируется, но нет проверки!
```

> Для безопасного приведения вниз используйте `dynamic_cast`.

## enum ↔ int

```c++
enum class Color { Red = 0, Green = 1, Blue = 2 };

int i = static_cast<int>(Color::Green); // 1
Color c = static_cast<Color>(2);        // Color::Blue
```

## void* → типизированный указатель

```c++
void* ptr = malloc(sizeof(int));
int* ip = static_cast<int*>(ptr);
```

## Что `static_cast` НЕ может

- Снять `const` → используйте `const_cast`.
- Переинтерпретировать биты → используйте `reinterpret_cast`.
- Проверить тип в runtime → используйте `dynamic_cast`.
