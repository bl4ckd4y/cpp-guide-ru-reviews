# Типичные темы технического собеседования: junior C++

Сводка по **часто встречающимся блокам** на junior-позициях. Источники по пересечению тем: крупные подборки вопросов ([GeeksforGeeks — C++ interview](https://www.geeksforgeeks.org/cpp/cpp-interview-questions/), [coding-вопросы GFG](https://www.geeksforgeeks.org/cpp/cpp-coding-interview-questions-and-answers/)), списки для freshers ([InterviewBit](https://www.interviewbit.com/cpp-interview-questions/), [LambdaTest / TestMu learning hub](https://lambdatest.com/learning-hub/cpp-interview-questions), [Flexiple](https://flexiple.com/c-plus-plus/interview-questions)), обзорные статьи с банками вопросов ([techrocks](https://techrocks.ru/2021/04/08/400-cpp-interview-questions/), [sobes.tech](https://sobes.tech/bank/cpp)). Формулировки у работодателей отличаются: ниже — **каркас для повторения**, а не полный список вопросов.

Ниже у каждого блока — ссылки на материалы **этого** репозитория; детали и нюансы — в [cppreference](https://en.cppreference.com/w/).

---

## 1. Язык и отличия от C

| О чём спрашивают (смысл) | Куда смотреть здесь |
|--------------------------|---------------------|
| C vs C++: ООП, перегрузка, пространства имён, `new`/`delete` vs `malloc`/`free` | [Классы и структуры](../oop/classes_vs_structs.md), [пространства имён](../language/namespaces.md), [динамическая память](../containers/sequence/dynamic_allocation.md) |
| Этапы сборки: препроцессор, компиляция, линковка; `#include`, include guards | [Процесс компиляции](../tools/compilation/compilation_process.md), [.h / .cpp](../oop/h_and_cpp_files.md) |
| `static` в разных контекстах (локально, глобально, в классе) | [Static в ООП](../oop/static.md) |
| `inline`, сравнение с макросом (на уровне идеи) | статьи по компиляции + внешняя документация |

---

## 2. Указатели, ссылки, память

| О чём спрашивают | Куда смотреть |
|------------------|---------------|
| Указатель vs ссылка; можно ли «перепривязать» ссылку | [Указатели](../memory/pointers.md), [Ссылки](../memory/references.md) |
| Стек и куча, утечки, висячие указатели | [Указатели](../memory/pointers.md), [RAII](../design_patterns/raii.md) |
| `new`/`delete`, зачем `std::vector` / умные указатели | [Динамическая память](../containers/sequence/dynamic_allocation.md), [vector](../containers/sequence/std_vector.md), [умные указатели](../memory/smart_pointers.md) |
| Shallow vs deep copy (интуиция) | [Shallow / deep](../memory/shallow_copy_vs_deep_copy.md) |
| Неопределённое поведение (выход за границы, неинициализированное чтение) | [UB](../language/undefined_behavior.md) |

---

## 3. ООП и полиморфизм

| О чём спрашивают | Куда смотреть |
|------------------|---------------|
| Инкапсуляция, наследование, полиморфизм, абстракция | [Наследование](../oop/inheritance/introduction.md), [виртуальные функции](../oop/virtual_functions/introduction.md) |
| `public` / `protected` / `private` | [Доступ](../oop/inheritance/access_specifiers.md) |
| Виртуальный деструктор, когда обязателен | [Деструкторы (вирт.)](../oop/virtual_functions/destructors.md), [деструкторы класса](../oop/destructors.md) |
| Чисто виртуальная функция, абстрактный класс | [Pure virtual](../oop/virtual_functions/pure_virtual.md) |
| `override` / `final`, сокрытие имён | [override / final](../oop/virtual_functions/override_and_final_specifier.md), [сокрытие](../oop/inheritance/hiding_functionality.md) |
| Срезка (slicing) | [Срезка](../oop/virtual_functions/object_slicing.md) |
| `friend` (иногда) | [Friend](../oop/friend.md) |

---

## 4. Правило нуля / пяти, копирование, перемещение

| О чём спрашивают | Куда смотреть |
|------------------|---------------|
| Конструктор копирования, оператор присваивания, деструктор | [Копирование и перемещение](../oop/copy_and_move.md), [правило пяти](../oop/rule_of_five.md), [правило нуля](../oop/rule_of_zero.md) |
| Что делает `std::move` | [Копирование и перемещение](../oop/copy_and_move.md), [категории значений](../language/value_categories.md) |
| `default` / `delete` у спецчленов | [default / delete](../oop/default_delete.md) |

---

## 5. STL и сложность

| О чём спрашивают | Куда смотреть |
|------------------|---------------|
| `vector`: амортизированная вставка в конец, инвалидизация итераторов | [vector](../containers/sequence/std_vector.md), [итераторы](../containers/sequence/iterators.md) |
| `vector` vs `list` / `deque` (когда что) | [list](../containers/sequence/std_list.md), [deque](../containers/sequence/std_deque.md) |
| `map` / `set` vs `unordered_*`, ожидаемая сложность | [map](../containers/associative/std_map.md), [unordered_map](../containers/unordered_associative/std_unordered_map.md) |
| `std::sort`, `find`, идиома erase–remove | [Алгоритмы](../containers/algorithms.md), [функции STL](../containers/sequence/standard_library_functions.md) |
| Строки и потоки | [string](../strings/std_string.md), [iostream](../strings/io_streams.md) |

На собеседовании часто просят **оценить сложность** своего решения — это отдельная привычка (Big-O); к этому репозиторий не привязан, тренируйте на задачах.

---

## 6. Исключения, шаблоны, приведения (часто поверхностно)

| Очень коротко | Куда смотреть |
|----------------|---------------|
| `try` / `catch`, когда уместны исключения, `noexcept` у деструктора | [Исключения](../errors/exceptions.md) |
| Шаблон функции/класса «на пальцах» | [Основы шаблонов](../templates/basics.md) |
| `static_cast` vs `dynamic_cast` (и зачем осторожность с `reinterpret_cast`) | [static_cast](../typing/casting/static_cast.md), [dynamic_cast](../typing/casting/dynamic_cast.md), [явное приведение](../typing/casting/explicit_casting.md) |

---

## 7. Многопоточность и инструменты (не везде на junior)

- Теория потоков, гонки: [введение](../concurrency/introduction.md), [thread](../concurrency/stl_threads/thread.md).
- CMake как «собрать проект»: [введение в CMake](../tools/cmake/introduction.md).
- Статический анализ: [clang-tidy](../tools/clang/clang_tidy.md).

---

## Формат этапа (обобщённо)

1. **Теория и разбор опыта** — блоки из таблиц выше, часто устно или короткие вопросы.
2. **Письменное / онлайн-кодирование** — задачи уровня массивов, строк, хеш-таблиц, простого ООП; на русскоязычном рынке иногда добавляют **ограниченный** C (указатели, строки `char*`).

Параллельно готовьте **короткий рассказ по резюме**: один проект на C++ с CMake в GitHub снимает много вопросов «умеете ли собирать».

---

## Связанные материалы в этом репозитории

- [Подготовка к junior C++: роли, время, инструменты](./junior_cpp.md)
