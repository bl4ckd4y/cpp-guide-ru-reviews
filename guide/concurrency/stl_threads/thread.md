# std::thread

## Создание потока

```c++
#include <thread>
#include <iostream>

void say_hello() {
    std::cout << "Привет из потока!\n";
}

int main() {
    std::thread t(say_hello);
    t.join(); // Ожидание завершения
}
```

## С лямбдой

```c++
std::thread t([]() {
    std::cout << "Лямбда-поток\n";
});
t.join();
```

## С аргументами

```c++
void greet(const std::string& name, int times) {
    for (int i = 0; i < times; ++i)
        std::cout << "Привет, " << name << "!\n";
}

std::thread t(greet, "Мир", 3);
t.join();
```

## join() vs. detach()

### `join()` — ожидание завершения
```c++
std::thread t(work);
t.join(); // Главный поток ждёт завершения t
```

### `detach()` — отсоединение
```c++
std::thread t(work);
t.detach(); // Поток работает независимо
// Осторожно: если main() завершится, поток прервётся!
```

## std::mutex — защита данных

```c++
#include <mutex>

std::mutex mtx;
int counter = 0;

void increment() {
    for (int i = 0; i < 10000; ++i) {
        std::lock_guard<std::mutex> lock(mtx);
        ++counter;
    }
}

int main() {
    std::thread t1(increment);
    std::thread t2(increment);
    t1.join();
    t2.join();
    std::cout << "Счётчик: " << counter << std::endl; // 20000
}
```

## std::atomic — атомарные операции

```c++
#include <atomic>

std::atomic<int> counter{0};

void increment() {
    for (int i = 0; i < 10000; ++i)
        ++counter; // Атомарно, без мьютекса
}
```

## std::jthread (C++20)

Автоматически вызывает `join()` в деструкторе:

```c++
#include <thread>

void work(std::stop_token stoken) {
    while (!stoken.stop_requested()) {
        // ... работа ...
    }
}

int main() {
    std::jthread t(work);
    // Автоматически join() при выходе из main
}
```
