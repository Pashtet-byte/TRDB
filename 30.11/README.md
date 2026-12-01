# Практическая работа №5

**Тема:** Методы описания схем баз данных в современных СУБД. Структуры данных СУБД

**Вариант №13. Предметная область: Библиотечная система**

| Параметр | Задание варианта |
| --- | --- |
| Пользовательские типы | `ENUM` состояния экземпляра; `DOMAIN` для ISBN-13 |
| Сложные структуры данных | `TEXT[]` (ключевые слова), `JSONB` (библиографические метаданные) |

---

## 1. Описание схемы в нотации DBML (Database Markup Language)

```dbml
Project library_system {
  database_type: 'PostgreSQL'
  Note: 'Схема библиотечной системы: каталог изданий, экземпляры, читатели, выдачи'
}

Enum copy_status {
  available
  on_loan
  reserved
  in_repair
  written_off
}

Table readers {
  reader_id integer [pk, increment]
  card_no varchar(20) [unique, not null, note: 'Номер читательского билета']
  full_name varchar(120) [not null]
  registered_at date [not null, default: `current_date`]
}

Table books {
  book_id integer [pk, increment]
  isbn varchar(13) [unique, not null, note: 'DOMAIN isbn13: 13 цифр, префикс 978/979, проверка контрольной цифры']
  title varchar(250) [not null]
  keywords text[] [not null, note: 'Массив ключевых слов']
  metadata jsonb [not null, note: 'Библиографические метаданные: авторы, издательство, год, число страниц']
}

Table book_copies {
  copy_id integer [pk, increment]
  inventory_no bigint [unique, not null, note: 'Инвентарный номер из последовательности seq_inventory_number']
  book_id integer [not null, ref: > books.book_id]
  status copy_status [not null, default: 'available']
  acquired_at date [not null, default: `current_date`]
}

Table loans {
  loan_id bigint [pk, increment]
  copy_id integer [not null, ref: > book_copies.copy_id]
  reader_id integer [not null, ref: > readers.reader_id]
  loaned_at date [not null, default: `current_date`]
  due_at date [not null]
  returned_at date [note: 'NULL, пока экземпляр на руках; на один экземпляр допускается только одна открытая выдача']
}
```

---

## 2. Реализация схемы и структур данных на SQL DDL (PostgreSQL)

```sql
-- 1. Изолированное пространство имен (схема)
CREATE SCHEMA IF NOT EXISTS library;
SET search_path TO library, public;

-- 2. Пользовательское перечисление: состояние экземпляра книги
CREATE TYPE copy_status AS ENUM (
    'available',
    'on_loan',
    'reserved',
    'in_repair',
    'written_off'
);

-- 3. Функция проверки ISBN-13: формат, префикс 978/979 и контрольная цифра
CREATE FUNCTION is_valid_isbn13(code TEXT) RETURNS BOOLEAN
LANGUAGE sql IMMUTABLE AS $$
    SELECT CASE
        WHEN code ~ '^97[89][0-9]{10}$' THEN
            (10 - ((SELECT SUM(substr(code, i, 1)::INT * CASE WHEN i % 2 = 1 THEN 1 ELSE 3 END)
                    FROM generate_series(1, 12) AS i) % 10)) % 10 = substr(code, 13, 1)::INT
        ELSE FALSE
    END
$$;

-- 4. Пользовательский домен для ISBN-13
CREATE DOMAIN isbn13 AS CHAR(13)
    CHECK (is_valid_isbn13(VALUE));

-- 5. Последовательность для инвентарных номеров экземпляров
CREATE SEQUENCE seq_inventory_number START WITH 100000 INCREMENT BY 1;

-- 6. Читатели
CREATE TABLE readers (
    reader_id     INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    card_no       VARCHAR(20)  NOT NULL UNIQUE,
    full_name     VARCHAR(120) NOT NULL,
    registered_at DATE         NOT NULL DEFAULT CURRENT_DATE
);

-- 7. Каталог изданий: массив TEXT[] и полуструктурированное поле JSONB
CREATE TABLE books (
    book_id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    isbn     isbn13       NOT NULL UNIQUE,
    title    VARCHAR(250) NOT NULL,
    keywords TEXT[]       NOT NULL DEFAULT '{}',
    metadata JSONB        NOT NULL DEFAULT '{}'::jsonb
        CHECK (jsonb_typeof(metadata) = 'object')
);

-- 8. Экземпляры книг
CREATE TABLE book_copies (
    copy_id      INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    inventory_no BIGINT      NOT NULL UNIQUE DEFAULT nextval('seq_inventory_number'),
    book_id      INT         NOT NULL REFERENCES books (book_id) ON DELETE RESTRICT,
    status       copy_status NOT NULL DEFAULT 'available',
    acquired_at  DATE        NOT NULL DEFAULT CURRENT_DATE
);

-- 9. Выдачи книг
CREATE TABLE loans (
    loan_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    copy_id     INT  NOT NULL REFERENCES book_copies (copy_id) ON DELETE RESTRICT,
    reader_id   INT  NOT NULL REFERENCES readers (reader_id)   ON DELETE RESTRICT,
    loaned_at   DATE NOT NULL DEFAULT CURRENT_DATE,
    due_at      DATE NOT NULL,
    returned_at DATE,
    CONSTRAINT chk_due_after_loan    CHECK (due_at >= loaned_at),
    CONSTRAINT chk_return_after_loan CHECK (returned_at IS NULL OR returned_at >= loaned_at)
);

-- Один экземпляр не может быть выдан двум читателям одновременно
CREATE UNIQUE INDEX uq_open_loan ON loans (copy_id) WHERE returned_at IS NULL;

-- Индексы для сложных структур данных (GIN для массива и JSONB) и внешнего ключа
CREATE INDEX idx_books_keywords_gin ON books USING GIN (keywords);
CREATE INDEX idx_books_metadata_gin ON books USING GIN (metadata jsonb_path_ops);
CREATE INDEX idx_copies_book        ON book_copies (book_id);
```

Примеры запросов к сложным структурам:

```sql
-- Поиск изданий по ключевому слову (использует GIN по массиву)
SELECT title FROM books WHERE keywords @> ARRAY['базы данных'];

-- Поиск по издательству внутри JSONB (использует GIN по метаданным)
SELECT title FROM books WHERE metadata @> '{"publisher": "Питер"}';

-- Извлечение значений из JSONB
SELECT title, metadata ->> 'year' AS year, metadata -> 'authors' AS authors FROM books;
```

---

## 3. Сравнительный анализ методов описания схем БД

| Метод описания | Преимущества | Недостатки | Область применения (на примере библиотеки) |
| --- | --- | --- | --- |
| **SQL DDL** | Полный контроль: `ENUM` состояний экземпляра, домен `isbn13` с проверкой контрольной цифры, частичный уникальный индекс «одна открытая выдача на экземпляр», GIN-индексы | Громоздкость при визуализации; привязка к диалекту PostgreSQL | Физическое развёртывание базы библиотеки, контроль целостности на уровне СУБД |
| **DBML** | Компактное и читаемое описание таблиц и связей; диаграмма в dbdiagram.io строится автоматически; удобно хранить в Git | Нет доменов, функций и частичных индексов: проверка ISBN-13 и правило открытой выдачи остаются только в примечаниях | Согласование схемы каталога, экземпляров и выдач с командой, документация |
| **ORM-миграции** (Prisma, Alembic, EF Core) | Схема версионируется вместе с кодом приложения, есть откат изменений | Ограниченная поддержка доменов, функций-валидаторов и GIN по `jsonb_path_ops`: такие объекты часто приходится добавлять сырым SQL | Итеративная разработка веб-приложения библиотеки (каталог, личный кабинет читателя) |

---
