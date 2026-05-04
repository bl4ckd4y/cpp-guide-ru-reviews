# `std::unordered_multimap`: Хэш-таблица с дубликатами ключей

Аналог `std::unordered_map` (C++11), но допускает **несколько значений с одинаковым ключом**.

## Особенности

- Неупорядоченный, на основе хэш-таблицы.
- Дублирующиеся ключи разрешены.
- Средняя сложность O(1) для основных операций.
- Нет `operator[]`.

## Базовое использование

```c++
#include <unordered_map>

int main() {
    std::unordered_multimap<std::string, int> scores;

    scores.insert({"Alice", 90});
    scores.insert({"Alice", 85});
    scores.insert({"Bob", 92});

    auto range = scores.equal_range("Alice");
    for (auto it = range.first; it != range.second; ++it)
        std::cout << it->first << ": " << it->second << std::endl;
}
```

## Основные функции

- `insert({key, value})`, `erase(key)`, `clear()`.
- `find(key)`, `count(key)`, `equal_range(key)`.
- `size()`, `empty()`.

## См. также

[Алгоритмы](../../algorithms.md) · [`std::unordered_map`](std_unordered_map.md) · [`std::unordered_multiset`](std_unordered_multiset.md)
