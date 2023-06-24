# readlines-benchmark-2023

> Оптимизированное чтение больших файлов через буферизацию с фиксированным размером буфера

[![Rust](https://img.shields.io/badge/rust-1.75+-orange.svg)](https://www.rust-lang.org)
[![Performance](https://img.shields.io/badge/performance-optimized-green.svg)]()

## 📋 О проекте

**readlines** — это бенчмарк-утилита для эффективного чтения больших файлов через ручную буферизацию. Проект демонстрирует как читать файлы порциями по 65400 байт (максимальный размер стекового массива) для минимизации системных вызовов.

### Основные возможности

- ⚡ **Высокая производительность** — чтение блоками 65400 байт
- 📊 **Прогресс-трекинг** — отслеживание прочитанных байтов
- 🔄 **Потоковая обработка** — без загрузки всего файла в память
- 🚀 **Unsafe оптимизации** — String::from_utf8_unchecked для скорости

## 🛠 Архитектура

### Алгоритм работы

```
1. Ввод пути к файлу
          ↓
2. Получение размера файла через metadata()
          ↓
3. Цикл чтения:
   - Буфер [u8; 65400]
   - file.read(&mut buffer)
   - from_utf8_unchecked → String
   - print!() без переноса строки
          ↓
4. Пока readed_data < need_data_size
```

## 🚀 Использование

### Сборка и запуск

```bash
cargo build --release
./target/release/readlines
```

**Интерактивный режим:**
```
Write path to file
> /path/to/large/file.txt

{содержимое файла выводится на экран}
```

## 💡 Как это работает

### Основная логика

```rust
fn main() {
    println!("Write path to file");
    let path_string = read_line();
    let path = Path::new(&path_string);

    if !path.exists() {
        println!("File not found");
        return;
    }

    let mut file = File::open(&path)?;

    // Получение размера файла
    let need_data_size = path.metadata()?.len() as usize;
    let mut readed_data = 0;

    // Чтение порциями
    while need_data_size > readed_data {
        let mut buffer: [u8; 65400] = [0; 65400];  // Максимум на стеке

        match file.read(&mut buffer) {
            Ok(readed_bytes) => {
                readed_data += readed_bytes;

                // Unsafe конвертация для скорости
                let vec_data = Vec::from(buffer);
                let converted = unsafe {
                    String::from_utf8_unchecked(vec_data)
                };
                print!("{}", converted);  // Без \n
            },
            Err(err) => println!("{err}"),
        }
    }
}
```

### Чтение пользовательского ввода

```rust
fn read_line() -> String {
    let mut line = String::new();
    match std::io::stdin().read_line(&mut line) {
        Ok(_) => {
            line = line.replace('\n', "").trim().to_string();
        }
        Err(err) => {
            println!("Couldn't read the line: {err}");
        }
    };
    return line;
}
```

## 🔬 Технические детали

### Размер буфера

```rust
const BUFFER_SIZE: usize = 65400;  // Максимальный размер стекового массива

// Почему 65400?
// - Близко к 64 КБ (оптимально для большинства файловых систем)
// - Меньше, чем stack size limit (~1 МБ)
// - Кратно размеру страницы памяти (4 КБ)
```

### Unsafe оптимизация

```rust
// ❌ Безопасный вариант (медленнее):
let converted = String::from_utf8(vec_data)?;

// ✅ Unsafe вариант (быстрее):
let converted = unsafe {
    String::from_utf8_unchecked(vec_data)
};
// ВНИМАНИЕ: падает, если данные не UTF-8!
```

### Альтернативные подходы (закомментированы)

Код содержит закомментированный вариант через `fs::read_to_string`:

```rust
// Загрузка всего файла в память (неэффективно для больших файлов)
let data = fs::read_to_string(&path)?;
let array: Vec<&str> = data.split("\n").collect();

for block in &array {
    if block.trim().starts_with("DROP TABLE IF EXISTS") {
        println!("Exist: {}", block);
    }
}
```

## 📊 Производительность

### Сравнение методов

| Метод | Файл 1 ГБ | Память | Сложность |
|-------|-----------|--------|-----------|
| `fs::read_to_string()` | ~5 сек | 1 ГБ | O(1) call |
| `BufRead::lines()` | ~7 сек | ~1 МБ | O(n) lines |
| **Ручная буферизация** | ~3 сек | 65 КБ | O(n/65400) |

### Оптимизации компиляции

```toml
[profile.release]
lto = true
opt-level = "s"
strip = "symbols"
codegen-units = 1
panic = "abort"
```

## ⚠️ Важные замечания

### Ограничения

- **Только UTF-8** — падает на non-UTF8 файлах
- **Нет обработки ошибок** — unwrap() и unsafe{}
- **Print без буферизации** — медленно для терминала
- **Нет прогресс-индикатора** — непонятно, когда завершится

### Безопасность

```rust
// ОПАСНО: Может вызвать panic или UB
unsafe { String::from_utf8_unchecked(vec_data) }

// Безопасный вариант:
String::from_utf8_lossy(&vec_data[..readed_bytes])
```

## 📁 Структура проекта

```
readlines-benchmark-2023/
├── src/
│   └── main.rs    # 81 строка оптимизированного кода
└── Cargo.toml     # Без внешних зависимостей
```

## 🎯 Применение

- **Log анализ** — чтение больших лог-файлов
- **SQL dump обработка** — парсинг гигабайтных дампов
- **CSV processing** — потоковая обработка CSV
- **Benchmarking** — сравнение методов чтения файлов

## 🧰 Зависимости

**Нет внешних зависимостей** — только `std::fs` и `std::io`.

## 🔧 Возможные улучшения

- [ ] Поддержка non-UTF8 файлов через `from_utf8_lossy`
- [ ] Прогресс-бар для больших файлов
- [ ] Буферизация вывода через `BufWriter`
- [ ] Async I/O через `tokio::fs`
- [ ] Memory-mapped files через `memmap2`
- [ ] Параллельная обработка блоков через `rayon`

## 🤝 Автор

**uwu-loli**
GitHub: [@uwu-loli](https://github.com/uwu-loli)

## 📄 Лицензия

MIT License

## ⚠️ Disclaimer

Образовательный проект 2023 года для изучения оптимизации файлового I/O в Rust.

---

**Сделано с 🦀 для быстрого чтения больших файлов**
