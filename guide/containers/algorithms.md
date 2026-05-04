# Заголовок `<algorithm>`

Набор обобщённых операций над **диапазонами**, задаваемыми парой итераторов `[first, last)` (до C++20) или диапазоном (C++20+).

## Зачем отдельно от циклов

Типовые паттерны (поиск, сортировка, перестановки) уже проверены, документированы и согласованы со стандартом. Меньше ошибок с границами, чем у ручного `for`.

## Часто используемые функции

| Задача | Функции (ориентир) |
|--------|-------------------|
| Сортировка | `std::sort`, `std::stable_sort`, `std::partial_sort` |
| Поиск в **несортированном** | `std::find`, `std::find_if` |
| Поиск в **отсортированном** | `std::lower_bound`, `std::upper_bound`, `std::binary_search` |
| Перестановки | `std::swap`, `std::iter_swap`, `std::reverse`, `std::rotate` |
| Минимум/максимум | `std::minmax_element`, `std::min_element`, `std::max_element` |
| Копирование/перемещение диапазона | `std::copy`, `std::move`, `std::fill` |

Сводные таблицы и примеры по части функций см. в [стандартных функциях для контейнеров](./sequence/standard_library_functions.md).

## Идиома erase–remove

Удалить все вхождения значения из `vector`/`deque`:

```c++
v.erase(std::remove(v.begin(), v.end(), value), v.end());
```

Для предиката — `std::remove_if`. Без второго шага `erase` элементы лишь «сдвигаются», размер контейнера не уменьшается.

## Числовые алгоритмы

Заголовок `<numeric>`: `std::accumulate`, `std::reduce` (C++17, с другой семантикой порядка), `std::iota` и др.

## C++20: ranges

`std::ranges::sort`, `std::ranges::find` и т.д. работают с диапазонами целиком (`std::vector` как `view` через адаптеры). Упрощают вызовы; для новых проектов имеет смысл ориентироваться на [cppreference по ranges](https://en.cppreference.com/w/cpp/header/ranges).

## См. также

- [Итераторы](./sequence/iterators.md)
- [std::vector](./sequence/std_vector.md)
