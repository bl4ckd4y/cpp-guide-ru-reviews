# Чисто виртуальные функции и абстрактные классы

## Чисто виртуальная функция

Виртуальная функция **без реализации**, обозначается `= 0`:

```c++
class Shape {
public:
    virtual double area() const = 0; // Чисто виртуальная
    virtual ~Shape() = default;
};
```

## Абстрактный класс

Класс с хотя бы одной чисто виртуальной функцией — **абстрактный**. Нельзя создать его экземпляр.

```c++
// Shape s; // ОШИБКА: Shape — абстрактный класс
```

Производный класс **обязан** реализовать все чисто виртуальные функции, иначе он тоже будет абстрактным.

```c++
class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159 * radius * radius; }
};

class Rectangle : public Shape {
    double width, height;
public:
    Rectangle(double w, double h) : width(w), height(h) {}
    double area() const override { return width * height; }
};
```

## Использование через базовый указатель

```c++
void printArea(const Shape& shape) {
    std::cout << "Площадь: " << shape.area() << std::endl;
}

Circle c(5);
Rectangle r(3, 4);
printArea(c); // Площадь: 78.5398
printArea(r); // Площадь: 12
```

## Интерфейсы

Класс, содержащий **только** чисто виртуальные функции — фактически **интерфейс**:

```c++
class Drawable {
public:
    virtual void draw() const = 0;
    virtual ~Drawable() = default;
};

class Serializable {
public:
    virtual std::string serialize() const = 0;
    virtual ~Serializable() = default;
};
```

## Чисто виртуальная функция с реализацией

Это допустимо — базовый класс предоставляет реализацию по умолчанию, но производный всё равно обязан переопределить:

```c++
class Base {
public:
    virtual void func() = 0;
};

void Base::func() {
    std::cout << "Реализация по умолчанию\n";
}

class Derived : public Base {
public:
    void func() override {
        Base::func(); // Можно вызвать явно
        std::cout << "Дополнительная логика\n";
    }
};
```
