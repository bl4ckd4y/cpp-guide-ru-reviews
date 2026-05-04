# Функции стандартной библиотеки

## `std::find`

Находит первое вхождение значения в диапазоне.

```c++
#include <algorithm>
#include <vector>

std::vector<int> numbers = {10, 20, 30, 40, 50};
auto it = std::find(numbers.begin(), numbers.end(), 30);
if (it != numbers.end())
    std::cout << "Найдено: " << *it; // 30
```

## `std::find_if`

Находит первый элемент, удовлетворяющий предикату.

```c++
auto it = std::find_if(numbers.begin(), numbers.end(), [](int n) { return n > 30; });
// Найдёт 40
```

## `std::count`

Подсчитывает вхождения значения.

```c++
std::vector<int> numbers = {10, 10, 20, 10, 20};
int count = std::count(numbers.begin(), numbers.end(), 10); // 3
```

## `std::count_if`

Подсчитывает элементы, удовлетворяющие предикату.

```c++
int count = std::count_if(numbers.begin(), numbers.end(), [](int n) { return n > 30; });
```

## `std::sort`

### Сортировка по возрастанию

```c++
std::vector<int> numbers = {50, 30, 10, 40, 20};
std::sort(numbers.begin(), numbers.end()); // {10, 20, 30, 40, 50}
```

### Сортировка по убыванию

```c++
std::sort(numbers.begin(), numbers.end(), std::greater<int>()); // {50, 40, 30, 20, 10}
```

### С пользовательским компаратором

```c++
std::sort(numbers.begin(), numbers.end(), [](int a, int b) { return a > b; });
```

### Сортировка диапазона

```c++
std::sort(numbers.begin() + 1, numbers.begin() + 4);
```

### Сортировка структуры

```c++
struct Person {
    std::string name;
    int age;
};

std::vector<Person> people = {{"Alice", 30}, {"Charlie", 25}, {"Bob", 40}};
std::sort(people.begin(), people.end(), [](const Person& a, const Person& b) {
    return a.age < b.age;
});
```

## `std::for_each`

Применяет функцию к каждому элементу.

```c++
std::for_each(numbers.begin(), numbers.end(), [](int &n) { n += 5; });
```

## `std::reverse`

Разворачивает элементы в диапазоне.

```c++
std::reverse(numbers.begin(), numbers.end());
```

## `std::copy`

Копирует элементы из одного диапазона в другой.

```c++
std::vector<int> source = {10, 20, 30, 40, 50};
std::vector<int> destination(5);
std::copy(source.begin(), source.end(), destination.begin());
```

## `std::transform`

Применяет функцию и сохраняет результат.

```c++
std::transform(numbers.begin(), numbers.end(), numbers.begin(), [](int n) { return n * 2; });
```

## `std::replace`

Заменяет все вхождения значения.

```c++
std::replace(numbers.begin(), numbers.end(), 10, 99);
```

## `std::ranges` (C++20)

Расширяет алгоритмы STL синтаксисом на основе диапазонов.

```c++
#include <ranges>
auto it = std::ranges::find(numbers, 30);
std::ranges::sort(numbers);
std::ranges::sort(numbers, std::greater<int>());
```

### Проекции

```c++
struct Person { std::string name; int age; };
std::vector<Person> people = {{"Alice", 30}, {"Charlie", 25}};
std::ranges::sort(people, {}, &Person::age); // Сортировка по полю age
```

### Представления (Views)

```c++
auto even_doubled = numbers 
    | std::views::filter([](int n) { return n % 2 == 0; })
    | std::views::transform([](int n) { return n * 2; });

for (const auto& n : even_doubled)
    std::cout << n << " ";
```

### Цепочки представлений

```c++
auto result = numbers
    | std::views::filter([](int n) { return n > 10; })
    | std::views::transform([](int n) { return n * n; })
    | std::views::take(3);
```

## См. также

[Заголовок `<algorithm>` и обзор алгоритмов](../algorithms.md)
