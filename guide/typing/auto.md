# Ключевое слово `auto`

## Автоматическое выведение типа

`auto` позволяет компилятору вывести тип переменной из инициализатора.

```c++
auto x = 42;           // int
auto y = 3.14;         // double
auto name = std::string("Привет"); // std::string
auto vec = std::vector<int>{1, 2, 3}; // std::vector<int>
```

## Когда использовать

### Длинные типы
```c++
// Без auto:
std::map<std::string, std::vector<int>>::iterator it = myMap.begin();
// С auto:
auto it = myMap.begin();
```

### Range-based for
```c++
std::vector<int> numbers = {1, 2, 3, 4, 5};

for (auto n : numbers) { }           // Копия каждого элемента (для крупных типов — лишняя работа)
for (auto& n : numbers) { }          // Ссылка (можно изменять)
for (const auto& n : numbers) { }    // Константная ссылка (рекомендуется для чтения)
```

### Лямбды
```c++
auto lambda = [](int x) { return x * 2; };
```

## Когда НЕ использовать

### Когда тип неочевиден
```c++
auto result = calculate(); // Какой тип? Непонятно.
double result = calculate(); // Теперь ясно.
```

### Потеря типа
```c++
auto x = 5;    // int, но хотели unsigned?
unsigned x = 5; // Явно
```

## `auto` и ссылки

```c++
int x = 10;
int& ref = x;
auto a = ref;   // int (копия!), не int&
auto& b = ref;  // int& (ссылка)
```

## `decltype(auto)` (C++14)

Сохраняет точный тип, включая ссылки:

```c++
int x = 10;
int& ref = x;
decltype(auto) a = ref; // int& (сохраняет ссылку)
```

## Возвращаемый тип

```c++
auto add(int a, int b) { return a + b; } // C++14

auto add(int a, int b) -> int { return a + b; } // Trailing return type
```
