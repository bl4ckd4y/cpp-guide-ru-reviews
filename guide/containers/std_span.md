# std::span

## Старый способ (и почему он плох)

```c++
// Принимает указатель и размер — нет гарантий валидности.
void print_elements_old(int* arr, size_t size) {
    for (size_t i = 0; i < size; ++i)
        std::cout << arr[i] << " ";
}

int main() {
    int my_array[5] = {1, 2, 3, 4, 5};
    print_elements_old(my_array, 10); // ОПАСНО: чтение за пределами!
    print_elements_old(nullptr, 5);    // ОПАСНО: нулевой указатель!
}
```

## Что такое `std::span`?

`std::span` (C++20) — «представление» (view) непрерывного блока памяти. Лёгкий объект, хранящий указатель на начало данных и размер. **Не владеет данными.**

```c++
#include <span>
#include <vector>
#include <array>

void print_elements(std::span<int> data) {
    for (const auto& element : data)
        std::cout << element << " ";
}

int main() {
    int c_array[] = {1, 2, 3, 4, 5};
    print_elements(c_array); // C-массив

    std::vector<int> vec = {6, 7, 8};
    print_elements(vec); // vector

    std::array<int, 4> arr = {9, 10, 11, 12};
    print_elements(arr); // std::array
}
```

## Только для чтения vs. для модификации

```c++
// Функция обещает не изменять элементы.
void print_readonly(std::span<const int> data) {
    for (const auto& element : data)
        std::cout << element << " ";
    // data[0] = 5; // ОШИБКА КОМПИЛЯЦИИ
}
```

Всегда предпочитайте `std::span<const T>` для параметров, если не нужна модификация.

## Создание подпредставлений

```c++
int data[] = {0, 10, 20, 30, 40, 50, 60, 70, 80, 90};
std::span<const int> data_span(data);

auto first3 = data_span.first<3>();      // Первые 3 элемента
auto last4  = data_span.last<4>();       // Последние 4 элемента
auto sub5   = data_span.subspan(2, 5);  // 5 элементов с индекса 2
```

## Статический vs. динамический размер

```c++
// Принимает ТОЛЬКО span из ровно 5 int.
void process_five_ints(std::span<int, 5> five_ints) { /* ... */ }

int data1[5] = {1,2,3,4,5};
int data2[6] = {1,2,3,4,5,6};

process_five_ints(data1);       // OK
// process_five_ints(data2);    // ОШИБКА КОМПИЛЯЦИИ
```

## Когда использовать

- Функция принимает непрерывную последовательность элементов (массив, вектор и т.д.).
- Не нужно владеть данными.
- Хотите единый интерфейс для разных контейнеров.
