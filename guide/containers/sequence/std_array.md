# Современный массив C++: `std::array`

## Что это?

C++11 ввёл превосходную альтернативу массивам C — `std::array`. Лёгкий контейнер с производительностью C-массива и безопасностью современного контейнера.

- **Типобезопасность**: Размер — часть типа, что предотвращает распад массива.
- **Стандартный интерфейс**: `size()`, `begin()`, `end()` — совместимость с алгоритмами.
- **Нет накладных расходов**: Обёртка над встроенным массивом.
- **Проверка границ**: Метод `at()` проверяет индекс.
- Итераторы для стандартных алгоритмов.

## Объявление и инициализация

```c++
#include <array>

std::array<int, 5> my_array;
std::array<int, 5> numbers = {10, 20, 30, 40, 50};
std::array an_array = {1, 2, 3, 4}; // Вывод типа std::array<int, 4> (C++17)
```

## Как использовать

```c++
#include <iostream>
#include <array>

void print_std_array(const std::array<int, 5>& arr) {
    for (const auto& element : arr)
        std::cout << element << " ";
    std::cout << std::endl;
}

int main() {
    std::array<int, 5> my_array = {10, 20, 30, 40, 50};
    print_std_array(my_array);
    // std::cout << my_array.at(10); // Бросает std::out_of_range!
}
```

## Передача по ссылке и const

Передача по значению создаёт копию — неэффективно. Используйте ссылку:

```c++
void modifyArray(std::array<int, 5>& arr) {
    arr[0] = 99; // Изменяет оригинал
}

void printArray(const std::array<int, 5>& arr) {
    // Только чтение
}
```

## Функции `std::array`

- **`size()`**: Количество элементов.
- **`at(index)`**: Доступ с проверкой границ.
- **`operator[]`**: Доступ без проверки.
- **`front()`** / **`back()`**: Первый / последний элемент.
- **`data()`**: Указатель на сырой массив.
- **`fill(value)`**: Заполнить все элементы значением.
- **`swap(other)`**: Обмен содержимым.
- **`begin()`** / **`end()`**: Итераторы.
- **`empty()`**: Пуст ли массив.

## Шаблоны и массивы

Для функции, работающей с `std::array` любого размера, используйте шаблон:

```c++
template <typename T, size_t N>
void print_array(const std::array<T, N>& arr) {
    for (const auto& element : arr)
        std::cout << element << " ";
    std::cout << std::endl;
}

int main() {
    std::array<int, 5> a = {10, 20, 30, 40, 50};
    std::array<double, 3> b = {3.14, 2.71, 1.61};
    print_array(a); // Работает!
    print_array(b); // Та же функция работает для обоих!
}
```
