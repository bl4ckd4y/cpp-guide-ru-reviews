# `std::unordered_multiset`: Хэш-множество с дубликатами

Аналог `std::unordered_set` (C++11), но допускает **дублирующиеся элементы**.

## Особенности

- Неупорядоченный, на основе хэш-таблицы.
- Дубликаты разрешены.
- Средняя сложность O(1).

## Базовое использование

```c++
#include <unordered_set>

int main() {
    std::unordered_multiset<int> ums;

    ums.insert(3);
    ums.insert(1);
    ums.insert(3); // Дубликат — допускается!
    ums.insert(2);

    std::cout << "Количество троек: " << ums.count(3); // 2
}
```

## Основные функции

- `insert(value)`, `erase(value)`, `clear()`.
- `find(value)`, `count(value)`, `equal_range(value)`.
- `size()`, `empty()`.

## См. также

[Алгоритмы](../../algorithms.md) · [`std::unordered_set`](std_unordered_set.md) · [хэш и пакеты в `std::unordered_map`](std_unordered_map.md)
