# `std::function`: Современная типобезопасная обёртка для вызываемых объектов

Современный C++ предоставляет `std::function` — универсальную полиморфную обёртку для функций из заголовочного файла `<functional>`.

Думайте о `std::function` как об «умном» указателе на функцию. Он может хранить, копировать и вызывать **любой вызываемый объект**: указатели на функции, лямбды и функторы.

## Основная идея: одна обёртка для всего

Синтаксис чистый и описательный:
`std::function<return_type(parameter_types)>`

```c++
#include <iostream>
#include <functional>
#include <string>

void printMessage(const std::string& msg) {
    std::cout << "Обычная функция: " << msg << std::endl;
}

struct Divider {
    double operator()(int a, int b) {
        return static_cast<double>(a) / b;
    }
};

int main() {
    // 1. Обычная функция
    std::function<void(const std::string&)> p_print;
    p_print = printMessage;
    p_print("Hello World!");

    // 2. Лямбда
    std::function<double(int, int)> p_calculate;
    p_calculate = [](int x, int y) { return x * y; };
    std::cout << "Лямбда: " << p_calculate(10, 5) << std::endl;

    // 3. Функтор
    Divider divider;
    p_calculate = divider;
    std::cout << "Функтор: " << p_calculate(10, 4) << std::endl;
}
```

## Ключевая возможность: типобезопасное состояние

Лямбда может **захватывать** переменные из окружающей области. Когда вы храните лямбду в `std::function`, захваченное состояние переносится вместе с ней безопасно.

### Старый небезопасный способ (для сравнения)

```c++
void on_button_click(void* data) {
    UserData* userData = static_cast<UserData*>(data); // Небезопасное приведение!
    userData->clickCount++;
}
```

### Новый безопасный способ

```c++
#include <functional>

struct UserData {
    std::string name;
    int clickCount = 0;
};

void register_callback(std::function<void()> callback) {
    std::cout << "Событие произошло, вызываем callback..." << std::endl;
    callback();
}

int main() {
    UserData myData;
    myData.name = "Alex";

    auto my_callback = [&myData]() {
        myData.clickCount++;
        std::cout << myData.name << " нажал(а) " 
                  << myData.clickCount << " раз." << std::endl;
    };

    register_callback(my_callback);
    register_callback(my_callback);
}
```

Никаких приведений, никаких `void*`, никакой опасности. Захват лямбды обрабатывает всё.

## Упрощение вызова функций-членов

```c++
class Wallet {
public:
    void addMoney(int amount) {
        balance += amount;
        std::cout << "Добавлено " << amount << ", баланс: " << balance << std::endl;
    }
private:
    int balance = 0;
};

int main() {
    Wallet myWallet;
    
    std::function<void(int)> p_operation;
    p_operation = [&myWallet](int value){
        myWallet.addMoney(value);
    };

    p_operation(50);
    p_operation(20);
}
```

## Плюсы и минусы

### Плюсы
- **Универсальность**: Хранит любой вызываемый объект с совместимой сигнатурой.
- **Типобезопасность**: Устраняет необходимость в `void*` и приведениях типов.
- **Читаемость**: Синтаксис `std::function<void(int)>` гораздо читабельнее `void(*)(int)`.
- **Передача состояния**: Лямбды с захватом + `std::function` = безопасные callback с состоянием.

### Минусы
- **Накладные расходы**: Включает стирание типов и возможное динамическое выделение памяти.
- **Несовместимость с C**: Не может использоваться напрямую с C API.

### Когда что использовать

| Сценарий | Рекомендация |
| :--- | :--- |
| Взаимодействие с C API | Указатель на функцию |
| Код, критичный к производительности, в горячем цикле | Шаблоны или указатели на функции |
| Общие callback, обработчики событий | `std::function` + лямбды |
| Передача вызываемых объектов в алгоритмы | Лямбды напрямую |
