# Семантика копирования и перемещения

## Семантика копирования

Копирование создаёт **глубокий, независимый дубликат** объекта.

### Конструктор копирования

```c++
class Buffer {
    int* data;
    size_t size;
public:
    Buffer(size_t s) : size(s), data(new int[s]) {}

    // Конструктор копирования: выделяет новую память и копирует данные
    Buffer(const Buffer& other) : size(other.size), data(new int[other.size]) {
        std::copy(other.data, other.data + size, data);
    }

    ~Buffer() { delete[] data; }
};
```

### Оператор присваивания копированием

```c++
// #include <algorithm> для std::copy
Buffer& operator=(const Buffer& other) {
    if (this == &other) return *this;

    int* new_data = new int[other.size];
    std::copy(other.data, other.data + other.size, new_data);
    delete[] data;
    data = new_data;
    size = other.size;
    return *this;
}
```

## Семантика перемещения (C++11)

Перемещение **«ворует» ресурсы** из объекта, который вот-вот будет уничтожен.

### Конструктор перемещения

```c++
Buffer(Buffer&& other) noexcept 
    : data(other.data), size(other.size) 
{
    other.data = nullptr; // Обнулить источник
    other.size = 0;
}
```

### Оператор присваивания перемещением

```c++
Buffer& operator=(Buffer&& other) noexcept {
    if (this == &other) return *this;
    
    delete[] data; // Освободить старую память
    
    data = other.data;   // «Украсть» ресурсы
    size = other.size;
    other.data = nullptr; // Обнулить источник
    other.size = 0;
    
    return *this;
}
```

## `std::move`

`std::move` не перемещает — это приведение к rvalue-ссылке, позволяющее вызвать конструктор/оператор перемещения.

```c++
Buffer b1(100);
Buffer b2 = std::move(b1); // Вызывает конструктор перемещения
// b1 теперь в «пустом» состоянии
```

## Когда компилятор перемещает автоматически

- Возврат локальной переменной из функции (NRVO/RVO).
- Передача временного объекта.
- Использование `std::move`.

## Копирование vs. перемещение

| Операция | Копирование | Перемещение |
|:---|:---|:---|
| Стоимость | Дорого (новая память + копирование) | Дёшево (перестановка указателей) |
| Источник | Не изменяется | Обнуляется |
| Когда | Оба объекта нужны | Источник больше не нужен |

## См. также

[Категории значений](../language/value_categories.md) — когда выбирается копирование или перемещение.
