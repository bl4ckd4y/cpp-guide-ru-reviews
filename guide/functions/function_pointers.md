# Указатели на функции

## Основная идея: функции как данные

**Указатель на функцию** — это переменная, хранящая адрес памяти функции. Он позволяет обращаться с функциями как с данными:

- Передавать функцию как аргумент другой функции.
- Возвращать функцию из другой функции.
- Хранить функции в массиве или словаре.

Это основа для паттерна **обратного вызова (callback)**.

## Синтаксис

`return_type (*pointer_name)(parameter_types);`

- `return_type`: Тип возвращаемого значения функции.
- `(*pointer_name)`: Имя указателя. Скобки вокруг `*pointer_name` **обязательны**.
- `(parameter_types)`: Список типов параметров.

```c++
#include <iostream>

int add(int a, int b) { return a + b; }
void sayHello() { std::cout << "Hello!" << std::endl; }

int main() {
    // 1. Объявление
    int (*p_add)(int, int);

    // 2. Присваивание
    p_add = &add; // & необязателен

    // 3. Вызов
    int result = p_add(5, 3);
    std::cout << "Результат: " << result << std::endl;

    // Явное разыменование (стиль C)
    int result2 = (*p_add)(10, 2);

    void (*p_sayHello)();
    p_sayHello = sayHello;
    p_sayHello();
}
```

### Как НЕ делать

```c++
// ОШИБКА: Это объявление функции, возвращающей int*, а НЕ указатель на функцию
int* p_mistake(int, int);

// ПРАВИЛЬНО: Указатель на функцию
int (*p_correct)(int, int);
```

## Примеры использования

### Обратные вызовы (callbacks)

```c++
void applyOperation(int a, int b, int (*operation)(int, int)) {
    int result = operation(a, b);
    std::cout << "Результат: " << result << std::endl;
}

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }
int multiply(int a, int b) { return a * b; }

int main() {
    applyOperation(10, 7, add);
    applyOperation(10, 7, subtract);
    applyOperation(10, 7, multiply);
}
```

### Массивы указателей на функции (таблица диспетчеризации)

```c++
int main() {
    int (*operations[])(int, int) = { add, subtract, multiply };

    int choice = 0;
    std::cout << "0: Сложение, 1: Вычитание, 2: Умножение" << std::endl;
    std::cin >> choice;

    if (choice >= 0 && choice < 3) {
        int result = operations[choice](100, 20);
        std::cout << "Результат: " << result << std::endl;
    }
}
```

## `void*`: универсальный, но небезопасный указатель

`void*` — универсальный указатель, хранящий адрес любого типа данных. Часто используется в C API для передачи произвольных «пользовательских данных» в callback.

```c++
#include <string>

struct UserData {
    std::string name;
    int clickCount = 0;
};

void on_button_click(void* data) {
    UserData* userData = static_cast<UserData*>(data);
    userData->clickCount++;
    std::cout << userData->name << " нажал(а) " << userData->clickCount << " раз." << std::endl;
}

void register_callback(void (*callback)(void*), void* userData) {
    callback(userData);
}

int main() {
    UserData myData;
    myData.name = "Marc";
    register_callback(on_button_click, &myData);
}
```

### Осторожно с `void*`!

- **Небезопасно по типу**: Компилятор не поможет при неправильном приведении.
- **Многословно**: Всегда нужно писать `static_cast`.

В современном C++ паттерн `void*` полностью заменяется лямбда-захватами.

## Упрощение синтаксиса с помощью `using`

```c++
using ArithmeticFunc = int (*)(int, int);

void applyOperationClean(int a, int b, ArithmeticFunc op) {
    std::cout << "Результат: " << op(a, b) << std::endl;
}

ArithmeticFunc operations[] = { add, subtract, multiply };
```

**Совет**: Всегда используйте `using` для создания псевдонимов типов указателей на функции.

## Указатели на функции-члены

Указатели на нестатические функции-члены отличаются: им нужен экземпляр объекта (`this`).

- **Объявление:** `return_type (ClassName::*pointer_name)(params);`
- **Вызов:** `(object.*pointer_name)(args);` или `(object_ptr->*pointer_name)(args);`

```c++
class Calculator {
public:
    int add(int a, int b) { return a + b; }
    int subtract(int a, int b) { return a - b; }
};

int main() {
    int (Calculator::*p_calc)(int, int);
    p_calc = &Calculator::subtract;

    Calculator myCalc;
    int result = (myCalc.*p_calc)(10, 4); // 6

    Calculator* myCalcPtr = &myCalc;
    result = (myCalcPtr->*p_calc)(20, 5); // 15
}
```

## Плюсы и минусы

### Плюсы
- **Совместимость с C**: Главная причина использования. Необходимы для работы с C-библиотеками.
- **Производительность**: Прямой вызов по адресу, без накладных расходов.
- **Простота**: Для простых callback без состояния.

### Минусы
- **Ужасный синтаксис**: Особенно для функций-членов.
- **Нет состояния**: Не может «запоминать» локальные переменные.
- **Не универсальный**: Не может указывать на лямбды с захватом или функторы.

## Современная альтернатива: `std::function` и лямбды

Для нового кода предпочитайте `std::function` и лямбды. Используйте указатели на функции только при работе с C API.
