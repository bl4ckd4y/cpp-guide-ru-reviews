# Руководство по C++

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Статей в guide](https://img.shields.io/badge/guide-103%20статей-informational)

Число на бейдже — **тематические** `.md` в каталоге `guide/` (без вложенных `README.md`-оглавлений).

Краткий **справочник по C++ на русском**: от контейнеров и памяти до CMake и потоков. Без навязчивого «курса с нуля» — статьи по темам, с примерами в Markdown. Удобно читать на GitHub и в редакторе. Рядом по смыслу с [cppreference](https://en.cppreference.com/w/), но короче и на русском.

На GitHub для ветки `main` можно включить проверку **Markdown CI** (ссылки + markdownlint) в Actions после первого PR.

---

## С чего начать

- Впервые в материалах? → [**std::vector**](guide/containers/sequence/std_vector.md) · [указатели](guide/memory/pointers.md) · [циклы по контейнеру](guide/containers/sequence/loops.md)
- Память и владение? → [умные указатели](guide/memory/smart_pointers.md) · [RAII](guide/design_patterns/raii.md)
- Сборка проекта? → [CMake: введение](guide/tools/cmake/introduction.md) · [clang-tidy](guide/tools/clang/clang_tidy.md)
- Собеседование / junior? → [чеклист](guide/career/junior_cpp.md) · [темы интервью](guide/career/interview_junior_cpp.md)

**Карта каталогов для авторов:** [guide/README.md](guide/README.md).

---

## Оглавление

### Строки, потоки, файлы

**Строки:** [**std::string**](guide/strings/std_string.md) · [C-строки](guide/strings/c_style_strings.md) · [литералы](guide/strings/string_literals.md) · [кодировка](guide/strings/character_encoding.md) · [string_view](guide/strings/string_view.md) (C++17)

**Потоки:** [iostream](guide/strings/io_streams.md) · [строковые потоки](guide/strings/string_streams.md) · [printf](guide/strings/printf.md) · [format](guide/strings/std_format.md) (C++20) · [print](guide/strings/print.md) (C++23)

**Файлы:** [`<filesystem>`](guide/strings/file_io.md) · [файловые потоки](guide/strings/file_streams.md) · [дескрипторы](guide/strings/custom_file_desc.md)

### Контейнеры и алгоритмы

**Последовательные:** [C-массивы](guide/containers/sequence/c_style_arrays.md) · [циклы](guide/containers/sequence/loops.md) · [std::array](guide/containers/sequence/std_array.md) · [**std::vector**](guide/containers/sequence/std_vector.md) · [динамическая память / new](guide/containers/sequence/dynamic_allocation.md) · [итераторы](guide/containers/sequence/iterators.md) · [функции STL](guide/containers/sequence/standard_library_functions.md) · [list](guide/containers/sequence/std_list.md) · [deque](guide/containers/sequence/std_deque.md)

**Алгоритмы:** [заголовок `<algorithm>`](guide/containers/algorithms.md)

**Ассоциативные:** [set](guide/containers/associative/std_set.md) · [map](guide/containers/associative/std_map.md) · [multiset](guide/containers/associative/std_multiset.md) · [multimap](guide/containers/associative/std_multimap.md)

**Неупорядоченные:** [unordered_set](guide/containers/unordered_associative/std_unordered_set.md) · [unordered_map](guide/containers/unordered_associative/std_unordered_map.md) · [unordered_multiset](guide/containers/unordered_associative/std_unordered_multiset.md) · [unordered_multimap](guide/containers/unordered_associative/std_unordered_multimap.md)

**Прочее:** [span](guide/containers/std_span.md) (C++20) · [адаптеры](guide/containers/container_adaptors.md)

### Память и функции

[Ссылки](guide/memory/references.md) · [указатели](guide/memory/pointers.md) · [умные указатели](guide/memory/smart_pointers.md) · [умные указатели в функциях](guide/memory/smart_pointers_in_functions.md) · [shallow / deep copy](guide/memory/shallow_copy_vs_deep_copy.md)

[Указатели на функции](guide/functions/function_pointers.md) · [лямбды](guide/functions/lambdas.md) · [std::function](guide/functions/std_function.md)

### Язык, ошибки, шаблоны

[Пространства имён](guide/language/namespaces.md) · [const-корректность](guide/language/const_correctness.md) · [категории значений](guide/language/value_categories.md) · [UB и сородичи](guide/language/undefined_behavior.md)

[Исключения](guide/errors/exceptions.md)

[Основы шаблонов](guide/templates/basics.md)

### Объектно-ориентированное программирование

**База:** [классы и структуры](guide/oop/classes_vs_structs.md) · [конструкторы](guide/oop/constructors.md) · [деструкторы](guide/oop/destructors.md) · [копирование и перемещение](guide/oop/copy_and_move.md) · [default / delete](guide/oop/default_delete.md) · [правило пяти](guide/oop/rule_of_five.md) · [правило нуля](guide/oop/rule_of_zero.md) · [static](guide/oop/static.md) · [перегрузка операторов](guide/oop/operator_overloading.md) · [friend](guide/oop/friend.md) · [вложенные классы](guide/oop/nesting_classes.md) · [отношения объектов](guide/oop/object_relationships.md)

**Наследование:** [введение](guide/oop/inheritance/introduction.md) · [порядок конструирования](guide/oop/inheritance/order_of_construction.md) · [доступ](guide/oop/inheritance/access_specifiers.md) · [переопределение](guide/oop/inheritance/functions_and_overriding_behavior.md) · [сокрытие](guide/oop/inheritance/hiding_functionality.md)

**Виртуальные функции:** [введение](guide/oop/virtual_functions/introduction.md) · [override / final](guide/oop/virtual_functions/override_and_final_specifier.md) · [ковариантность](guide/oop/virtual_functions/covariant_return_types.md) · [деструкторы](guide/oop/virtual_functions/destructors.md) · [чисто виртуальные](guide/oop/virtual_functions/pure_virtual.md) · [множественное наследование](guide/oop/virtual_functions/multiple_inheritance.md) · [срезка](guide/oop/virtual_functions/object_slicing.md)

### Компиляция, CMake, инструменты

**Компиляция:** [процесс](guide/tools/compilation/compilation_process.md) · [компиляторы](guide/tools/compilation/compilers.md) · [генераторы сборки](guide/tools/compilation/build_generators.md) · [зависимости](guide/tools/compilation/dependency_management.md) · [ABI](guide/tools/compilation/abi.md)

**CMake:** [введение](guide/tools/cmake/introduction.md) · [генераторы](guide/tools/cmake/generators.md) · [переменные](guide/tools/cmake/variables.md) · [targets](guide/tools/cmake/targets.md) · [presets](guide/tools/cmake/cmakepresets.md) · [макросы и функции](guide/tools/cmake/macros_and_functions.md) · [практики](guide/tools/cmake/best_practices.md)

**Clang и файлы:** [инструменты Clang](guide/tools/clang/tooling.md) · [clang-tidy](guide/tools/clang/clang_tidy.md) · [.h / .cpp](guide/oop/h_and_cpp_files.md)

### Типизация и многопоточность

[auto](guide/typing/auto.md) · приведения: [неявное](guide/typing/casting/implicit_casting.md) · [явное](guide/typing/casting/explicit_casting.md) · [static_cast](guide/typing/casting/static_cast.md) · [dynamic_cast](guide/typing/casting/dynamic_cast.md) · [const_cast](guide/typing/casting/const_cast.md) · [reinterpret_cast](guide/typing/casting/reinterpret_cast.md) · [constexpr](guide/typing/using_constexpr.md) · [consteval](guide/typing/using_consteval.md)

**Потоки:** [введение](guide/concurrency/introduction.md) · [thread](guide/concurrency/stl_threads/thread.md) · [async / future](guide/concurrency/stl_threads/async_and_future.md) · [POSIX и STL](guide/concurrency/posix_vs_stl_threads.md)

### Идиомы

[**RAII**](guide/design_patterns/raii.md) · [PIMPL](guide/design_patterns/pimpl.md)

### Карьера

[Junior: чеклист](guide/career/junior_cpp.md) · [собеседования](guide/career/interview_junior_cpp.md) · [индекс career/](guide/career/README.md)

### В планах

Расширение паттернов, concepts (C++20), модули, тестирование, `std::expected` и смежные темы ошибок.

---

## Как пользоваться

Материал **тематический**: нет одного пути «от нуля до эксперта». Откройте нужный файл в [`guide/`](./guide/). Исполняемых примеров и DevContainer в репозитории нет.

---

## Участие

Правила и процесс — в [CONTRIBUTING.md](CONTRIBUTING.md). Кратко: один файл — одна тема, заголовок `#`, код в ` ```c++ `, квалификация `std::`, корректные примеры без `void main()` и VLA.

---

## Лицензия

Тексты и примеры распространяются на условиях [MIT](LICENSE).

---

<details>
<summary><strong>Внешние ресурсы</strong> (справочники, книги)</summary>

- [cppreference.com](https://en.cppreference.com/w/)
- [C++ Core Guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
- [LearnCpp](https://www.learncpp.com/)
- [GeeksforGeeks — C++](https://www.geeksforgeeks.org/c-plus-plus/?ref=shm_outind)

**Книги (ориентиры):** *Modern CMake for C++* (Packt), *Professional C++* (Gregoire), *Software Architecture with C++* — поиск по издательству или магазину. Бесплатно: [C++ Notes for Professionals](https://goalkicker.com/CPlusPlusBook/), [More C++ Idioms (Wikibooks)](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms).

</details>
