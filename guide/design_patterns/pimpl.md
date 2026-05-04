# Идиома PIMPL (Pointer to Implementation)

## Что это?

PIMPL скрывает приватные члены класса за указателем на приватный класс-реализацию. Это:

- Уменьшает зависимости компиляции.
- Скрывает реализацию от пользователей заголовка.
- Ускоряет перекомпиляцию.

## Без PIMPL

```c++
// Widget.h — включает ВСЕ зависимости
#include <string>
#include <vector>
#include <map>

class Widget {
public:
    void doWork();
private:
    std::string name;           // Изменение любого приватного
    std::vector<int> data;      // члена перекомпилирует всех
    std::map<int, int> cache;   // кто включает Widget.h
};
```

## С PIMPL

### Заголовок (Widget.h)
```c++
#include <memory>

class Widget {
public:
    Widget();
    ~Widget(); // Обязателен в .cpp
    
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;
    
    void doWork();

private:
    class Impl;                     // Forward declaration
    std::unique_ptr<Impl> m_pimpl;  // Только указатель
};
```

### Реализация (Widget.cpp)
```c++
#include "Widget.h"
#include <string>
#include <vector>
#include <map>

class Widget::Impl {
public:
    std::string name;
    std::vector<int> data;
    std::map<int, int> cache;
    
    void doWorkImpl() {
        // Вся логика здесь
    }
};

Widget::Widget() : m_pimpl(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;

void Widget::doWork() {
    m_pimpl->doWorkImpl();
}
```

## Преимущества

- Изменение приватных членов **не перекомпилирует** зависимые файлы.
- Заголовок не включает тяжёлые зависимости.
- Стабильный ABI.

## Недостатки

- Дополнительная аллокация в куче.
- Косвенный вызов (перенаправление через указатель).
- Немного больше кода.

## Когда использовать

- Библиотеки с публичным API.
- Классы с большим количеством приватных зависимостей.
- Когда время компиляции критично.
