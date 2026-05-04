# dynamic_cast

## Что это?

`dynamic_cast` — оператор приведения с **проверкой типа во время выполнения** (runtime). Используется в полиморфных иерархиях наследования (классы с виртуальными функциями).

## Синтаксис

### С указателями
```c++
Base* base = getObject();
Derived* derived = dynamic_cast<Derived*>(base);

if (derived) {
    derived->derivedMethod();
} else {
    std::cout << "Объект не является Derived\n";
}
```

При неудаче возвращает `nullptr`.

### Со ссылками
```c++
try {
    Derived& derived = dynamic_cast<Derived&>(base_ref);
    derived.derivedMethod();
} catch (const std::bad_cast& e) {
    std::cout << "Приведение не удалось: " << e.what() << "\n";
}
```

При неудаче бросает `std::bad_cast`.

## Требования

- Базовый класс **должен** иметь хотя бы одну `virtual` функцию.
- Работает только с **полиморфными** типами (с vtable).

## Пример

```c++
class Animal {
public:
    virtual ~Animal() = default;
    virtual void speak() = 0;
};

class Dog : public Animal {
public:
    void speak() override { std::cout << "Гав!\n"; }
    void fetch() { std::cout << "Принёс палку!\n"; }
};

class Cat : public Animal {
public:
    void speak() override { std::cout << "Мяу!\n"; }
};

void tryFetch(Animal* animal) {
    if (Dog* dog = dynamic_cast<Dog*>(animal)) {
        dog->fetch();
    } else {
        std::cout << "Это не собака\n";
    }
}
```

## Стоимость

`dynamic_cast` имеет runtime-стоимость (обход RTTI). В критичных по производительности участках рассмотрите альтернативы:
- Виртуальные функции (полиморфизм без приведения).
- `std::variant` + `std::visit`.
- Enum-based тип с `static_cast`.
