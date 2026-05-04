# constexpr

## Что это?

`constexpr` указывает, что значение или функция **может быть вычислена на этапе компиляции**.

## Переменные constexpr

```c++
constexpr int max_size = 100;
constexpr double pi = 3.14159265;
constexpr int squared = 5 * 5; // Вычисляется при компиляции
```

Значение **обязано** быть известно на этапе компиляции.

## Функции constexpr

```c++
constexpr int factorial(int n) {
    return (n <= 1) ? 1 : n * factorial(n - 1);
}

constexpr int result = factorial(5); // 120, вычислено при компиляции
int runtime_result = factorial(x);   // Вычисляется в runtime, если x неизвестен
```

## constexpr vs const

| `const` | `constexpr` |
|:---|:---|
| Значение не изменяется после инициализации | Значение известно **при компиляции** |
| Может быть инициализировано в runtime | Только compile-time значения |

```c++
const int a = getInput();      // OK: runtime const
// constexpr int b = getInput(); // ОШИБКА: не compile-time
```

## constexpr if (C++17)

Условная компиляция на основе compile-time условий:

```c++
template<typename T>
auto process(T value) {
    if constexpr (std::is_integral_v<T>) {
        return value * 2;
    } else {
        return value + 0.5;
    }
}
```

## constexpr классы (C++20)

```c++
class Point {
public:
    int x, y;
    constexpr Point(int x, int y) : x(x), y(y) {}
    constexpr int sum() const { return x + y; }
};

constexpr Point p(3, 4);
constexpr int s = p.sum(); // 7, при компиляции
```
