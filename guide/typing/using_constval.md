# consteval и constinit

## consteval (C++20)

Функция, которая **обязана** быть вызвана при компиляции. В отличие от `constexpr`, не допускает вызов в runtime.

```c++
consteval int square(int n) {
    return n * n;
}

constexpr int a = square(5);  // OK: 25 при компиляции
// int b = square(x);         // ОШИБКА: x неизвестен при компиляции
```

## constexpr vs consteval

| `constexpr` | `consteval` |
|:---|:---|
| **Может** вычисляться при компиляции | **Обязана** вычисляться при компиляции |
| Допускает runtime-вызов | Только compile-time |

## constinit (C++20)

Гарантирует, что переменная инициализируется **при компиляции**, но позволяет изменять её в runtime.

```c++
constinit int counter = 0; // Инициализация при компиляции

void increment() {
    ++counter; // OK: можно изменять в runtime
}
```

### Зачем?

Решает проблему **Static Initialization Order Fiasco** — неопределённый порядок инициализации глобальных переменных.

```c++
// Без constinit — порядок инициализации неопределён
int a = computeA(); // Может зависеть от b
int b = computeB(); // Может зависеть от a

// С constinit — гарантированная инициализация при компиляции
constinit int a = 42;
constinit int b = 100;
```

## Сводка

| Ключевое слово | Компиляция | Runtime изменение |
|:---|:---|:---|
| `const` | Необязательно | Нет |
| `constexpr` | По возможности | Нет |
| `consteval` | Обязательно | — (только функции) |
| `constinit` | Обязательно (инициализация) | Да |
