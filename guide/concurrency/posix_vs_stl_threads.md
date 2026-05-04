# POSIX-потоки vs. STL-потоки

## POSIX-потоки (pthreads)

Низкоуровневый C API для многопоточности на Unix/Linux.

```c
#include <pthread.h>

void* thread_func(void* arg) {
    printf("Привет из потока\n");
    return NULL;
}

int main() {
    pthread_t thread;
    pthread_create(&thread, NULL, thread_func, NULL);
    pthread_join(thread, NULL);
}
```

**Недостатки**:
- Только C API — нет типобезопасности.
- Не кроссплатформенный (Windows использует WinAPI).
- Ручное управление ресурсами.

## STL-потоки (std::thread, C++11)

Стандартная кроссплатформенная библиотека потоков C++.

```c++
#include <thread>
#include <iostream>

void thread_func() {
    std::cout << "Привет из потока\n";
}

int main() {
    std::thread t(thread_func);
    t.join();
}
```

**Преимущества**:
- Типобезопасность.
- Кроссплатформенность.
- Интеграция с лямбдами.
- RAII-совместимость.

## Сравнение

| Характеристика | POSIX | STL (C++11) |
|:---|:---|:---|
| Язык | C | C++ |
| Платформы | Unix/Linux | Все |
| Типобезопасность | Нет (void*) | Да |
| Лямбды | Нет | Да |
| RAII | Нет | Да |

## Рекомендация

**Всегда используйте `std::thread`** и стандартные средства C++ для новых проектов.
