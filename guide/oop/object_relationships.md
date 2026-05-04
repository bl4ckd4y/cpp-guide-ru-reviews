# Взаимоотношения объектов

## Композиция (содержит / owns-a)

Объект **владеет** другим объектом. Время жизни части совпадает с временем жизни целого.

```c++
class Engine {
public:
    void start() { std::cout << "Двигатель запущен\n"; }
};

class Car {
    Engine engine; // Car владеет Engine
public:
    void start() { engine.start(); }
};
```

- Часть не может существовать без целого.
- Уничтожение `Car` уничтожает `Engine`.

## Агрегация (имеет / has-a)

Объект **использует** другой объект, но не владеет им. Часть может существовать независимо.

```c++
class Teacher {
    std::string name;
public:
    Teacher(const std::string& n) : name(n) {}
};

class Department {
    std::vector<Teacher*> teachers; // Не владеет учителями
public:
    void addTeacher(Teacher* t) { teachers.push_back(t); }
};
```

- Учитель может принадлежать нескольким кафедрам.
- Уничтожение `Department` **не** уничтожает учителей.

## Ассоциация (знает / knows-a)

Объект **знает** о другом объекте, но не управляет его временем жизни.

```c++
class Doctor;
class Patient {
    std::vector<Doctor*> doctors;
};
class Doctor {
    std::vector<Patient*> patients;
};
```

## Зависимость (использует / uses-a)

Кратковременная связь — один объект использует другой в рамках функции.

```c++
class Logger {
public:
    void log(const std::string& message) { std::cout << message; }
};

class Service {
public:
    void process(Logger& logger) {
        logger.log("Обработка началась"); // Зависимость от Logger
    }
};
```

## Наследование (является / is-a)

```c++
class Animal {
public:
    virtual void speak() = 0;
};

class Dog : public Animal {
public:
    void speak() override { std::cout << "Гав!\n"; }
};
```

## Сводка

| Тип | Владение | Время жизни | Пример |
|:---|:---|:---|:---|
| Композиция | Да | Совпадает | Car содержит Engine |
| Агрегация | Нет | Независимое | Department имеет Teacher |
| Ассоциация | Нет | Независимое | Doctor знает Patient |
| Зависимость | Нет | Кратковременное | Service использует Logger |
| Наследование | — | — | Dog является Animal |
