# Вложенные классы

Определение одного класса внутри другого — мощный инструмент для инкапсуляции и логической группировки.

```c++
class Outer {
public:
    class PublicInner { /* ... */ };

private:
    class PrivateInner { /* ... */ };
};

Outer::PublicInner obj; // OK
// Outer::PrivateInner obj2; // ОШИБКА: приватный класс
```

## Правила доступа

Вложенный класс **не имеет** прямого доступа к экземплярным членам внешнего класса (нет `this`-указателя на `Outer`). Но он может обращаться к **статическим** членам и **приватным** членам через переданный экземпляр.

```c++
class Outer {
private:
    int m_data = 42;
    static int s_data;

public:
    class Inner {
    public:
        void show() {
            // std::cout << m_data; // ОШИБКА: нет this для Outer
            std::cout << s_data;    // OK: статический член
        }
        void show_data(const Outer& o) {
            std::cout << o.m_data;  // OK: доступ через экземпляр
        }
    };
};
```

## Практические примеры

### Идиома PIMPL

Скрывает приватные члены за указателем, сокращая зависимости компиляции.

widget.h:
```c++
class Widget {
public:
    Widget();
    ~Widget();
    void do_something();
private:
    class Impl;
    std::unique_ptr<Impl> m_pimpl;
};
```

widget.cpp:
```c++
class Widget::Impl {
public:
    std::string m_name;
    std::vector<double> m_data;
    void helper() { /* ... */ }
};

Widget::Widget() : m_pimpl(std::make_unique<Impl>()) {}
Widget::~Widget() = default;

void Widget::do_something() { m_pimpl->helper(); }
```

### Итераторы

Вложенный класс `iterator` — часть интерфейса контейнера.

```c++
class LinkedList {
    struct Node { int data; Node* next; };
    Node* m_head = nullptr;

public:
    class iterator {
        Node* m_current;
    public:
        iterator(Node* node) : m_current(node) {}
        int& operator*() { return m_current->data; }
        iterator& operator++() { m_current = m_current->next; return *this; }
        bool operator!=(const iterator& other) { return m_current != other.m_current; }
    };

    iterator begin() { return iterator(m_head); }
    iterator end() { return iterator(nullptr); }

    void push_front(int val) { m_head = new Node{val, m_head}; }

    ~LinkedList() {
        while (m_head) {
            Node* next = m_head->next;
            delete m_head;
            m_head = next;
        }
    }
};
```
