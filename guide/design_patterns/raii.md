# RAII (Resource Acquisition Is Initialization)

## Что это?

RAII — основополагающий паттерн C++, связывающий **время жизни ресурса с временем жизни объекта**:

- **Захват** ресурса происходит в **конструкторе**.
- **Освобождение** ресурса происходит в **деструкторе**.

Это гарантирует корректное освобождение ресурсов даже при возникновении исключений.

## Пример без RAII (опасно)

```c++
void process() {
    int* data = new int[1000];
    
    doWork(data); // Если бросит исключение — утечка!
    
    delete[] data; // Может не выполниться
}
```

## Пример с RAII (безопасно)

```c++
void process() {
    auto data = std::make_unique<int[]>(1000);
    
    doWork(data.get()); // Если бросит исключение — unique_ptr освободит память
    
    // Память автоматически освобождается при выходе из функции
}
```

## Стандартные RAII-типы

| Ресурс | RAII-тип |
|:---|:---|
| Динамическая память | `std::unique_ptr`, `std::shared_ptr` |
| Динамический массив | `std::vector` |
| Строка | `std::string` |
| Файл | `std::fstream` |
| Мьютекс | `std::lock_guard`, `std::unique_lock` |

## Создание собственного RAII-типа

```c++
class FileHandle {
    FILE* file;
public:
    FileHandle(const char* path, const char* mode) 
        : file(fopen(path, mode)) 
    {
        if (!file) throw std::runtime_error("Не удалось открыть файл");
    }
    
    ~FileHandle() {
        if (file) fclose(file);
    }
    
    // Запрет копирования
    FileHandle(const FileHandle&) = delete;
    FileHandle& operator=(const FileHandle&) = delete;
    
    // Разрешение перемещения
    FileHandle(FileHandle&& other) noexcept : file(other.file) {
        other.file = nullptr;
    }
    
    FILE* get() const { return file; }
};
```

## Ключевые принципы

1. **Никогда** не используйте голый `new`/`delete` — заворачивайте в RAII.
2. Деструктор **всегда** вызывается при выходе из области видимости.
3. RAII безопасен при исключениях (exception-safe).
4. Это основа «Правила нуля» и «Правила пяти».

## См. также

[Умные указатели](../memory/smart_pointers.md)
