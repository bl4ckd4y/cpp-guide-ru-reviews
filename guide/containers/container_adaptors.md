# Адаптеры контейнеров

Ниже — `std::queue`, `std::stack` и `std::priority_queue`: обёртки над последовательными контейнерами с ограниченным интерфейсом.

## std::queue

`std::queue` — адаптер контейнера, реализующий структуру данных **FIFO** (First-In, First-Out). Базовый контейнер — `std::deque`.

```c++
#include <queue>

int main() {
    std::queue<int> myQueue;

    myQueue.push(1);
    myQueue.push(2);
    myQueue.push(3);

    std::cout << "Первый элемент: " << myQueue.front() << std::endl; // 1

    myQueue.pop();
    std::cout << "Первый элемент после pop: " << myQueue.front() << std::endl; // 2
    std::cout << "Размер: " << myQueue.size() << std::endl; // 2
}
```

### Функции-члены

- `push(value)`: Добавляет элемент в конец.
- `pop()`: Удаляет первый элемент.
- `front()`: Ссылка на первый элемент.
- `back()`: Ссылка на последний элемент.
- `empty()`: Пуста ли очередь.
- `size()`: Количество элементов.

### Примечания

- Нет итераторов.
- Нет прямого доступа к элементам, кроме `front()` и `back()`.

## std::stack

`std::stack` — адаптер контейнера, реализующий структуру данных **LIFO** (Last-In, First-Out).

```c++
#include <stack>

int main() {
    std::stack<int> myStack;

    myStack.push(1);
    myStack.push(2);
    myStack.push(3);

    std::cout << "Верхний элемент: " << myStack.top() << std::endl; // 3

    myStack.pop();
    std::cout << "Верхний элемент после pop: " << myStack.top() << std::endl; // 2
    std::cout << "Размер: " << myStack.size() << std::endl; // 2
}
```

### Функции-члены

- `push(value)`: Добавляет элемент на вершину.
- `pop()`: Удаляет верхний элемент.
- `top()`: Ссылка на верхний элемент.
- `empty()`: Пуст ли стек.
- `size()`: Количество элементов.

## std::priority_queue

`std::priority_queue` — адаптер контейнера, реализующий очередь с приоритетом. По умолчанию элементы с **наибольшим** значением имеют наивысший приоритет (max-heap).

```c++
#include <queue>

int main() {
    std::priority_queue<int> pq;

    pq.push(30);
    pq.push(10);
    pq.push(20);

    std::cout << "Верхний элемент: " << pq.top() << std::endl; // 30

    pq.pop();
    std::cout << "Верхний элемент после pop: " << pq.top() << std::endl; // 20
}
```

### Min-heap (очередь с минимальным приоритетом)

```c++
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;
min_pq.push(30);
min_pq.push(10);
min_pq.push(20);
std::cout << min_pq.top(); // 10
```

### Функции-члены

- `push(value)`: Вставка с поддержанием приоритета.
- `pop()`: Удаление элемента с наивысшим приоритетом.
- `top()`: Ссылка на элемент с наивысшим приоритетом.
- `empty()`, `size()`.
