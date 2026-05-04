# Неявное приведение типов

## Что это?

Неявное приведение (implicit conversion) — автоматическое преобразование типа компилятором без явного указания.

## Числовые преобразования

### Расширяющие (безопасные)
```c++
int i = 42;
double d = i;     // int → double (безопасно)
long l = i;       // int → long (безопасно)
```

### Сужающие (потенциально опасные)
```c++
double d = 3.14;
int i = d;         // double → int: потеря дробной части (i = 3)

int big = 1000000;
short s = big;     // Может обрезать значение!
```

## Преобразование в bool

```c++
int x = 42;
if (x) { }        // Ненулевое → true

int* ptr = nullptr;
if (ptr) { }      // nullptr → false
```

## Пользовательские неявные преобразования

### Конструкторы с одним параметром

```c++
class Fraction {
public:
    Fraction(int num) : num(num), den(1) {} // Неявное из int
private:
    int num, den;
};

void print(Fraction f);
print(5); // int 5 → Fraction(5) неявно
```

### Оператор преобразования

```c++
class Wrapper {
    int value;
public:
    operator int() const { return value; } // Неявное в int
};
```

## Предотвращение: `explicit`

```c++
class Fraction {
public:
    explicit Fraction(int num) : num(num), den(1) {}
};

// print(5); // ОШИБКА: explicit запрещает неявное преобразование
print(Fraction(5)); // OK: явное
```

## Рекомендации

- Помечайте конструкторы с одним параметром как `explicit`.
- Будьте осторожны с сужающими преобразованиями.
- Используйте `{}` инициализацию для защиты от сужения: `int i{3.14}; // ОШИБКА`.
