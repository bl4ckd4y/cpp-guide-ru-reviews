# Спецификаторы доступа при наследовании

## Три уровня доступа

- **`public`**: Доступно отовсюду.
- **`protected`**: Доступно в классе и его наследниках.
- **`private`**: Доступно только в самом классе.

## Влияние типа наследования

| Член базового класса | `public`-наследование | `protected`-наследование | `private`-наследование |
|:---|:---|:---|:---|
| `public` | `public` | `protected` | `private` |
| `protected` | `protected` | `protected` | `private` |
| `private` | Недоступен | Недоступен | Недоступен |

## Пример

```c++
class Base {
public:
    int pub = 1;
protected:
    int prot = 2;
private:
    int priv = 3;
};

class PublicDerived : public Base {
    void test() {
        pub = 10;   // OK: остаётся public
        prot = 20;  // OK: остаётся protected
        // priv = 30; // ОШИБКА: private члены базового класса недоступны
    }
};

class PrivateDerived : private Base {
    void test() {
        pub = 10;   // OK: стал private
        prot = 20;  // OK: стал private
    }
};
```

## Рекомендации

- **`public`-наследование** — самое частое. Выражает отношение «является» (is-a).
- **`protected`-наследование** — редко используется.
- **`private`-наследование** — выражает «реализовано через» (implemented-in-terms-of). Часто лучше заменить композицией.
