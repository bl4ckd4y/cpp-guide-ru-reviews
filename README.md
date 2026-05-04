<div align="center">

# Руководство по C++

**Справочник по C++ на русском языке** — темы, примеры в статьях и ориентация на практику.

[![Документация](https://img.shields.io/badge/формат-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)](./guide/)
[![C++](https://img.shields.io/badge/C++-11%E2%80%9323-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)

</div>

---

## О проекте

Это **репозиторий со статьями в Markdown**: материал удобно читать в редакторе (например, VS Code) и на GitHub. Оглавление ниже ведёт к файлам в каталоге [`guide/`](./guide/).

### Как пользоваться

Руководство **разбито по темам, а не по «уровню от новичка к эксперту»**. Можно открыть любой раздел — например, сразу `std::vector`, RAII или CMake Presets.

Примеры кода **встроены в соответствующие статьи**. Отдельного каталога с исполняемыми примерами или DevContainer в репозитории сейчас нет.

---

## Оглавление

<table width="100%" style="border: none;">
<tr valign="top">
<td width="33%">

### Строки, потоки и файлы

**Строки**

- [std::string](./guide/strings/std_string.md)
- [C-строки](./guide/strings/c_style_strings.md)
- [Строковые литералы](./guide/strings/string_literals.md)
- [Кодировка символов](./guide/strings/character_encoding.md)
- [std::string_view](./guide/strings/string_view.md) (C++17)

**Потоки**

- [Потоки ввода-вывода](./guide/strings/io_streams.md)
- [Строковые потоки](./guide/strings/string_streams.md)
- [std::printf](./guide/strings/printf.md) (C++11)
- [std::format](./guide/strings/std_format.md) (C++20)
- [std::print](./guide/strings/print.md) (C++23)

**Файлы**

- [Файловый ввод-вывод](./guide/strings/file_io.md)
- [Файловые потоки](./guide/strings/file_streams.md)
- [Пользовательские файловые дескрипторы](./guide/strings/custom_file_desc.md)

</td>
<td width="33%">

### Контейнеры

**Последовательные**

- [C-массивы](./guide/containers/sequence/c_style_arrays.md)
- [Циклы](./guide/containers/sequence/loops.md)
- [std::array](./guide/containers/sequence/std_array.md)
- [Динамическое выделение памяти](./guide/containers/sequence/dynamic_allocation.md)
- [Итераторы](./guide/containers/sequence/iterators.md)
- [Функции STL](./guide/containers/sequence/standard_library_functions.md)
- [std::list](./guide/containers/sequence/std_list.md)
- [std::deque](./guide/containers/sequence/std_deque.md)

**Ассоциативные**

- [std::set](./guide/containers/associative/std_set.md) · [std::map](./guide/containers/associative/std_map.md)
- [std::multiset](./guide/containers/associative/std_multiset.md) · [std::multimap](./guide/containers/associative/std_multimap.md)

**Неупорядоченные**

- [std::unordered_set](./guide/containers/unordered_associative/std_unordered_set.md) · [std::unordered_map](./guide/containers/unordered_associative/std_unordered_map.md)
- [std::unordered_multiset](./guide/containers/unordered_associative/std_unordered_multiset.md) · [std::unordered_multimap](./guide/containers/unordered_associative/std_unordered_multimap.md)

**Прочее**

- [std::span](./guide/containers/std_span.md) (C++20)
- [Адаптеры контейнеров](./guide/containers/container_adaptors.md)

</td>
<td width="33%">

### Память и функции

**Память**

- [Ссылки](./guide/memory/references.md)
- [Указатели](./guide/memory/pointers.md)
- [Умные указатели](./guide/memory/smart_pointers.md)
- [Умные указатели и функции](./guide/memory/smart_pointers_in_functions.md)
- [Поверхностное и глубокое копирование](./guide/memory/shallow_copy_vs_deep_copy.md)

**Функции**

- [Указатели на функции](./guide/functions/function_pointers.md)
- [Лямбда-выражения](./guide/functions/lambdas.md)
- [std::function](./guide/functions/std_function.md)

</td>
</tr>
</table>

### Объектно-ориентированное программирование

<table width="100%" style="border: none;">
<tr valign="top">
<td width="33%">

**Основы**

- [Классы и структуры](./guide/oop/classes_vs_structs.md)
- [Конструкторы](./guide/oop/constructors.md)
- [Деструкторы](./guide/oop/destructors.md)
- [Копирование и перемещение](./guide/oop/copy_and_move.md)
- [Default и Delete](./guide/oop/default_delete.md)
- [Правило пяти](./guide/oop/rule_of_five.md)
- [Правило нуля](./guide/oop/rule_of_zero.md)
- [Static](./guide/oop/static.md)
- [Перегрузка операторов](./guide/oop/operator_overloading.md)
- [Friend](./guide/oop/friend.md)
- [Вложенные классы](./guide/oop/nesting_classes.md)
- [Отношения между объектами](./guide/oop/object_relationships.md)

</td>
<td width="33%">

**Наследование**

- [Введение](./guide/oop/inheritance/introduction.md)
- [Порядок конструирования](./guide/oop/inheritance/order_of_construction.md)
- [Спецификаторы доступа](./guide/oop/inheritance/access_specifiers.md)
- [Функции и переопределение](./guide/oop/inheritance/functions_and_overriding_behavior.md)
- [Сокрытие функциональности](./guide/oop/inheritance/hiding_functionality.md)

</td>
<td width="33%">

**Виртуальные функции**

- [Введение](./guide/oop/virtual_functions/introduction.md)
- [override и final](./guide/oop/virtual_functions/override_and_final_specifier.md)
- [Ковариантные возвращаемые типы](./guide/oop/virtual_functions/covariant_return_types.md)
- [Деструкторы](./guide/oop/virtual_functions/destructors.md)
- [Чисто виртуальные функции](./guide/oop/virtual_functions/pure_virtual.md)
- [Множественное наследование](./guide/oop/virtual_functions/multiple_inheritance.md)
- [Срезка объектов](./guide/oop/virtual_functions/object_slicing.md)

</td>
</tr>
</table>

### Компиляция, CMake и инструменты

<table width="100%" style="border: none;">
<tr valign="top">
<td width="33%">

**Компиляция**

- [Процесс компиляции](./guide/tools/compilation/compilation_process.md)
- [Компиляторы](./guide/tools/compilation/compilers.md)
- [Генераторы сборки](./guide/tools/compilation/build_generators.md)
- [Управление зависимостями](./guide/tools/compilation/dependency_management.md)
- [ABI](./guide/tools/compilation/abi.md)

</td>
<td width="33%">

**CMake**

- [Введение](./guide/tools/cmake/introduction.md)
- [Генераторы](./guide/tools/cmake/generators.md)
- [Переменные](./guide/tools/cmake/variables.md)
- [Цели (targets)](./guide/tools/cmake/targets.md)
- [Пресеты](./guide/tools/cmake/cmakepresets.md)
- [Макросы и функции](./guide/tools/cmake/macros_and_functions.md)
- [Лучшие практики](./guide/tools/cmake/best_practices.md)

</td>
<td width="33%">

**Clang и структура проекта**

- [Обзор инструментов Clang](./guide/tools/clang/tooling.md)
- [clang-tidy](./guide/tools/clang/clang_tidy.md)
- [Заголовочные и исходные файлы](./guide/oop/h_and_cpp_files.md)

</td>
</tr>
</table>

### Типизация, многопоточность, идиомы

<table width="100%" style="border: none;">
<tr valign="top">
<td width="33%">

**Типизация и приведения**

- [auto](./guide/typing/auto.md)
- [Неявное приведение](./guide/typing/casting/implicit_casting.md)
- [Явное приведение](./guide/typing/casting/explicit_casting.md)
- [static_cast](./guide/typing/casting/static_cast.md)
- [dynamic_cast](./guide/typing/casting/dynamic_cast.md)
- [constexpr](./guide/typing/using_constexpr.md)
- [consteval](./guide/typing/using_constval.md)

</td>
<td width="33%">

**Многопоточность**

- [Введение](./guide/concurrency/introduction.md)
- [std::thread](./guide/concurrency/stl_threads/thread.md)
- [std::async и std::future](./guide/concurrency/stl_threads/async_and_future.md)
- [POSIX и STL](./guide/concurrency/posix_vs_stl_threads.md)

</td>
<td width="33%">

**Идиомы**

- [RAII](./guide/design_patterns/raii.md)
- [PIMPL](./guide/design_patterns/pimpl.md)

</td>
</tr>
</table>

### В планах

- Паттерны проектирования (расширение раздела)
- Шаблоны C++
- Обработка ошибок

---

<details>
<summary><strong>Ссылки и ресурсы</strong> (cppreference, книги, собеседования) — развернуть</summary>

<table width="100%" style="border: none;">
<tr valign="top">
<td width="50%">

#### Общие ресурсы

- **[cppreference.com](https://en.cppreference.com/w/)** — справочник с примерами и пояснениями.
- **[Онлайн-компилятор C++](https://www.tutorialspoint.com/compile_cpp_online.php)** — быстрые эксперименты в браузере.
- **[C++ Core Guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)** — рекомендации по стилю и безопасности.
- **[Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)** — руководство по стилю от Google.

#### Учебники и курсы

- **[LearnCpp](https://www.learncpp.com/)** — пошаговое введение в C++.
- **[GeeksforGeeks — C++](https://www.geeksforgeeks.org/c-plus-plus/?ref=shm_outind)** — статьи и задачи разного уровня.

#### Собеседования

- **[C++ interview questions](https://www.geeksforgeeks.org/cpp-interview-questions/)** (GeeksforGeeks)

</td>
<td width="50%">

#### Книги (платные)

- *Software Architecture with C++* — [Packt](https://www.packtpub.com/product/software-architecture-with-c/9781838554590)
- *Professional C++* (5th ed.) — [Amazon](https://www.amazon.com.be/-/en/Marc-Gregoire/dp/1119695406)
- *Modern CMake for C++* — [Packt](https://www.packtpub.com/en-be/product/modern-cmake-for-c-9781805123361)
- *CMake Best Practices* — [Packt](https://www.packtpub.com/en-be/product/cmake-best-practices-9781835880654)
- *Advanced C and C++ Compiling* — [Amazon](https://www.amazon.com/Advanced-C-Compiling-Milan-Stevanovic/dp/1430266678)

#### Книги и материалы (бесплатные)

- [Learning C++ (PDF, Stack Overflow Documentation)](https://riptutorial.com/Download/cplusplus.pdf)
- [More C++ Idioms (Wikibooks)](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms)
- [C++ Programming: Design patterns (Wikibooks)](https://en.wikibooks.org/wiki/C%2B%2B_Programming/Code/Design_Patterns)
- [C++ Notes for Professionals](https://goalkicker.com/CPlusPlusBook/)

</td>
</tr>
</table>

</details>
