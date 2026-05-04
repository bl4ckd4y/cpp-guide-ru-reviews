# Правило пяти

Если класс управляет ресурсами (динамическая память, файловые дескрипторы и т.д.) и нуждается в пользовательском деструкторе, конструкторе копирования или операторе присваивания — ему **нужны все пять** специальных функций:

1. **Деструктор**
2. **Конструктор копирования**
3. **Оператор присваивания копированием**
4. **Конструктор перемещения**
5. **Оператор присваивания перемещением**

## Пример

```c++
// #include <algorithm> — для std::copy
class Buffer {
    int* data;
    size_t size;

public:
    // Конструктор
    Buffer(size_t s) : size(s), data(new int[s]{}) {}

    // 1. Деструктор
    ~Buffer() { delete[] data; }

    // 2. Конструктор копирования
    Buffer(const Buffer& other) : size(other.size), data(new int[other.size]) {
        std::copy(other.data, other.data + size, data);
    }

    // 3. Оператор присваивания копированием (сначала new — при исключении старый буфер не теряем)
    Buffer& operator=(const Buffer& other) {
        if (this != &other) {
            int* new_data = new int[other.size];
            std::copy(other.data, other.data + other.size, new_data);
            delete[] data;
            data = new_data;
            size = other.size;
        }
        return *this;
    }

    // 4. Конструктор перемещения
    Buffer(Buffer&& other) noexcept : data(other.data), size(other.size) {
        other.data = nullptr;
        other.size = 0;
    }

    // 5. Оператор присваивания перемещением
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }
};
```

## Зачем конструкторы перемещения?

Без них каждая «передача» объекта будет копированием — медленным и расточительным. С перемещением ресурсы просто передаются, а не дублируются.

> [!TIP]
> В идеале ваш класс вообще не должен управлять ресурсами напрямую. Используйте `std::vector`, `std::string`, `std::unique_ptr` — и следуйте [Правилу нуля](./rule_of_zero.md).
