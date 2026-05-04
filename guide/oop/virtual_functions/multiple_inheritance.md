# Множественное наследование

C++ позволяет классу наследовать от **нескольких** базовых классов.

## Синтаксис

```c++
class Flyable {
public:
    virtual void fly() { std::cout << "Летит\n"; }
};

class Swimmable {
public:
    virtual void swim() { std::cout << "Плывёт\n"; }
};

class Duck : public Flyable, public Swimmable {
public:
    void quack() { std::cout << "Кря!\n"; }
};

Duck d;
d.fly();   // От Flyable
d.swim();  // От Swimmable
d.quack(); // Собственный метод
```

## Проблема ромба (Diamond Problem)

Если два базовых класса наследуют от общего предка — производный класс получает **две копии** предка.

```c++
class Animal { public: int age; };
class Flyable : public Animal { };
class Swimmable : public Animal { };
class Duck : public Flyable, public Swimmable { };

Duck d;
// d.age = 5; // ОШИБКА: неоднозначность — какой age?
d.Flyable::age = 5;   // OK: явное указание
d.Swimmable::age = 10; // OK: другая копия
```

## Виртуальное наследование

Решение проблемы ромба — **виртуальное наследование**. Общий предок хранится в единственном экземпляре.

```c++
class Animal { public: int age; };
class Flyable : virtual public Animal { };
class Swimmable : virtual public Animal { };
class Duck : public Flyable, public Swimmable { };

Duck d;
d.age = 5; // OK: один экземпляр Animal
```

## Рекомендации

- Множественное наследование от **интерфейсов** (абстрактных классов) — безопасно и широко используется.
- Множественное наследование от **конкретных классов** — часто приводит к проблемам.
- Если нужно множественное наследование от конкретных классов — используйте `virtual`.
- Рассмотрите **композицию** как альтернативу.
