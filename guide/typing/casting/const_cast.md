# const_cast

Снимает **cv-квалификацию** (`const`, `volatile`) с типа указателя или ссылки. Не меняет сам тип (не превращает `int*` в `double*`).

## Когда допустим

- Вызов API, объявленного без `const`, хотя по смыслу объект не меняется.
- Работа с буфером, изначально объявленным как `const`, в коде, который вынужден передать его в legacy-функцию.

## Риски

Снятие `const` с объекта, который **реально** объявлен как `const`, и последующая запись — **неопределённое поведение**.

### Пример: вызов legacy API (часто допустимо)

Объект по смыслу не меняется, но C-функция объявлена без `const`:

```c++
#include <cstring> // strlen

void legacy_fill(char* buf, int n); // сторонняя библиотека

void use_buffer(const char* text) {
    // const_cast допустим, если legacy_fill реально не пишет в буфер
    legacy_fill(const_cast<char*>(text), static_cast<int>(std::strlen(text)));
}
```

### Пример: запись в изначально const-объект → UB

```c++
const int x = 42;
int* p = const_cast<int*>(&x);
*p = 0; // UB: объект создан как const
```

## См. также

[Явное приведение типов](explicit_casting.md) · [cppreference: const_cast](https://en.cppreference.com/w/cpp/language/const_cast)
