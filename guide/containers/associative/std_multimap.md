# `std::multimap`: Упорядоченный словарь с дубликатами ключей

`std::multimap` — аналог `std::map`, но допускает **несколько значений с одинаковым ключом**.

## Особенности

- Элементы отсортированы по ключам.
- Допускаются дублирующиеся ключи.
- Сложность O(log n) для вставки, удаления и поиска.
- Реализован на сбалансированном дереве.

## Базовое использование

```c++
#include <map>

int main() {
    std::multimap<std::string, int> scores;

    scores.insert({"Alice", 90});
    scores.insert({"Alice", 85});
    scores.insert({"Bob", 92});

    // Все записи Alice
    auto range = scores.equal_range("Alice");
    for (auto it = range.first; it != range.second; ++it)
        std::cout << it->first << ": " << it->second << std::endl;
}
```

## Основные функции

- `insert({key, value})`: Вставка (дубликаты разрешены).
- `erase(key)`: Удаляет ВСЕ записи с данным ключом.
- `count(key)`: Количество записей с данным ключом.
- `equal_range(key)`: Пара итераторов на диапазон элементов с данным ключом.
- `find(key)`: Итератор на первый элемент с данным ключом.

## Отличие от `std::map`

| `std::map` | `std::multimap` |
|:---|:---|
| Уникальные ключи | Дубликаты разрешены |
| `operator[]` доступен | `operator[]` **не** доступен |
