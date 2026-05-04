# std::async и std::future

## std::async

Запускает функцию **асинхронно** и возвращает `std::future` с результатом.

```c++
#include <future>
#include <iostream>

int compute(int x) {
    return x * x;
}

int main() {
    std::future<int> result = std::async(std::launch::async, compute, 42);
    
    // Делаем другую работу...
    
    std::cout << "Результат: " << result.get() << std::endl; // 1764
}
```

## Политики запуска

```c++
// Обязательно в отдельном потоке
auto f1 = std::async(std::launch::async, task);

// Ленивое вычисление (при вызове .get())
auto f2 = std::async(std::launch::deferred, task);

// Компилятор выбирает
auto f3 = std::async(std::launch::async | std::launch::deferred, task);
```

## std::future

```c++
std::future<int> fut = std::async(std::launch::async, compute, 10);

fut.wait();              // Ждать завершения
int result = fut.get();  // Получить результат (можно вызвать только ОДИН раз)
```

### Проверка готовности
```c++
if (fut.wait_for(std::chrono::seconds(0)) == std::future_status::ready) {
    int result = fut.get();
}
```

## std::promise

Позволяет вручную установить значение для `std::future`:

```c++
void worker(std::promise<int> prom) {
    int result = /* тяжёлое вычисление */ 42;
    prom.set_value(result); // Передаём результат
}

int main() {
    std::promise<int> prom;
    std::future<int> fut = prom.get_future();
    
    std::thread t(worker, std::move(prom));
    
    std::cout << "Результат: " << fut.get() << std::endl;
    t.join();
}
```

## Обработка исключений

```c++
auto fut = std::async(std::launch::async, []() -> int {
    throw std::runtime_error("Ошибка!");
    return 0;
});

try {
    int result = fut.get(); // Исключение пробрасывается здесь
} catch (const std::exception& e) {
    std::cout << "Поймали: " << e.what() << std::endl;
}
```

## Когда использовать

| Инструмент | Когда |
|:---|:---|
| `std::async` | Простые асинхронные задачи |
| `std::thread` + `std::mutex` | Полный контроль над потоками |
| `std::promise` / `std::future` | Передача результатов между потоками |
