# Скрытие функциональности

## Изменение доступа в производном классе

Производный класс может изменить уровень доступа унаследованных членов с помощью `using`:

```c++
class Base {
public:
    void publicFunc() { std::cout << "public\n"; }
protected:
    void protectedFunc() { std::cout << "protected\n"; }
};

class Derived : public Base {
private:
    using Base::publicFunc; // Теперь publicFunc приватна в Derived
public:
    using Base::protectedFunc; // Теперь protectedFunc публична в Derived
};

Derived d;
// d.publicFunc();    // ОШИБКА: теперь private
d.protectedFunc();    // OK: теперь public
```

## Удаление функций

```c++
class Derived : public Base {
public:
    void publicFunc() = delete; // Запрет вызова
};
```

## Рекомендации

- Не злоупотребляйте скрытием — это затрудняет понимание кода.
- Если нужно скрыть большую часть интерфейса — рассмотрите `private`-наследование или композицию.
