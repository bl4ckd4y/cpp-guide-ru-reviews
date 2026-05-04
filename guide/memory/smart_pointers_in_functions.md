# Как использовать умные указатели с функциями

## Передача по значению: передача и совместное владение

### `std::unique_ptr`: передача владения через `std::move`

`std::unique_ptr` нельзя скопировать, поэтому передача по значению требует `std::move`.

```c++
void takeOwnership(std::unique_ptr<MyClass> ptr) {
     // 'ptr' теперь эксклюзивно владеет объектом.
}

int main() {
    std::unique_ptr<MyClass> myPtr = std::make_unique<MyClass>();

	// Ошибка компиляции:
	takeOwnership(myPtr);

	// Правильно:
    takeOwnership(std::move(myPtr));
    // myPtr теперь nullptr
    return 0;
}
```

### `std::shared_ptr`: совместное владение и подсчёт ссылок

`std::shared_ptr` можно копировать. При копировании счётчик ссылок увеличивается.

```c++
void shareOwnership(std::shared_ptr<MyClass> ptr) {
    std::cout << "Счётчик ссылок внутри функции: " << ptr.use_count() << '\n';
}

int main() {
    std::shared_ptr<MyClass> myPtr = std::make_shared<MyClass>();
    std::cout << "Счётчик ссылок до вызова: " << myPtr.use_count() << '\n';

    shareOwnership(myPtr);
    std::cout << "Счётчик ссылок после вызова: " << myPtr.use_count() << '\n';
    return 0;
}
```

```text
Счётчик ссылок до вызова: 1
Счётчик ссылок внутри функции: 2
Счётчик ссылок после вызова: 1
```

Модификация копии не затрагивает оригинальный `shared_ptr`:

```c++
void modifySharedPtr(std::shared_ptr<MyClass> ptr) {
    ptr = std::make_shared<MyClass>(); // Изменяет только локальную копию
}
```

## Передача по ссылке (манипуляция владением)

### `std::unique_ptr` по неконстантной ссылке: переназначение и обнуление

```c++
void resetPtr(std::unique_ptr<MyClass>& ptr) {
    ptr.reset(); // Освобождает владение, ptr становится nullptr
}

void reassignPtr(std::unique_ptr<MyClass>& ptr) {
    ptr = std::make_unique<MyClass>(); // Принимает владение новым объектом
}
```

### `std::unique_ptr` по const-ссылке: ограниченная польза

Передача `const`-ссылки на `unique_ptr` не рекомендуется — она предотвращает модификацию `unique_ptr`, что обессмысливает его использование. Если функция не должна модифицировать ресурс, лучше передать сырой указатель на const-ресурс.

## Руководство: какой вариант передачи выбрать

| Намерение | Тип параметра |
| :--- | :--- |
| Передать владение (unique) | `std::unique_ptr<T>` по значению + `std::move` |
| Разделить владение (shared) | `std::shared_ptr<T>` по значению |
| Использовать ресурс без владения | `T*` или `T&` (сырой указатель/ссылка) |
| Переназначить сам указатель | `std::unique_ptr<T>&` или `std::shared_ptr<T>&` |

## Возврат умных указателей

### Возврат `std::unique_ptr` (фабричный паттерн)

```c++
std::unique_ptr<MyClass> createObject() {
    return std::make_unique<MyClass>(); // Перемещение неявно
}

auto ptr = createObject(); // ptr теперь владеет объектом
```

### Возврат `std::shared_ptr`

```c++
std::shared_ptr<MyClass> createSharedObject() {
    return std::make_shared<MyClass>();
}
```

## Основные правила

1. **Используйте `unique_ptr` по умолчанию** для эксклюзивного владения.
2. **Используйте `shared_ptr`** только при необходимости совместного владения.
3. **Передавайте `T*` или `T&`** когда функции нужен только доступ к ресурсу без управления его временем жизни.
4. **Никогда не храните** `T*`, полученный из `unique_ptr` или `shared_ptr`, дольше времени жизни умного указателя.
