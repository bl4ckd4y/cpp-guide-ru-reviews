# reinterpret_cast

Побитовая переинтерпретация битовой последовательности как другого типа. Самый «низкоуровневый» из C++-кастов; ошибки легко приводят к **UB**.

## Типичные (осторожные) применения

- Приведение указателя к достаточно большому целому и обратно в низкоуровневом коде (зависит от платформы).
- Обход бинарных буферов как массива байт — предпочтительнее типобезопасные форматы вместо «сырых» структур.

## Чего избегать

- «Сериализация» структур с `reinterpret_cast` и `sizeof(T)` без явного бинарного формата — padding, endianness, указатели и `std::string` делают результат непереносимым и опасным.

### Пример: побайтовый доступ к `int` (осторожно: strict aliasing)

Читать объект типа `T` как массив байт через `char*` — типичный низкоуровневый приём; **не** используйте такой указатель для чтения памяти как другого типа (например, `int*` на те же байты), если это не `unsigned char` / `std::byte` — иначе возможен UB из‑за strict aliasing.

```c++
#include <cstddef>
#include <iostream>

int main() {
    int value = 0x01020304;
    const unsigned char* bytes =
        reinterpret_cast<const unsigned char*>(&value);
    for (std::size_t i = 0; i < sizeof value; ++i) {
        std::cout << static_cast<int>(bytes[i]) << ' ';
    }
    return 0;
}
```

## См. также

[Явное приведение типов](explicit_casting.md) · [cppreference: reinterpret_cast](https://en.cppreference.com/w/cpp/language/reinterpret_cast)
