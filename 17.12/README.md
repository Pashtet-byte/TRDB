# Самостоятельная работа

**Тема:** Безопасные DDL-миграции, отладка ошибок изменения схемы и анализ системного каталога СУБД

**Вариант №13**

| Параметр | Задание варианта |
| --- | --- |
| Проблемная ситуация | В таблице `items` нужно удалить значение `DEFAULT` у столбца `status` и разрешить `NULL` |
| Задача | Написать команды `ALTER COLUMN ... DROP DEFAULT` и `DROP NOT NULL` |
| СУБД | PostgreSQL |

---

## 1. Проблемная ситуация

В таблице `items` столбец `status` имеет:

- значение по умолчанию (`DEFAULT`);
- ограничение `NOT NULL` (не допускает пустые значения).

Требуется выполнить миграцию:

1. Убрать значение по умолчанию у столбца `status`.
2. Разрешить в столбце значения `NULL`.

Типичные команды, которые нужно выполнить:

```sql
ALTER TABLE items ALTER COLUMN status DROP DEFAULT;
ALTER TABLE items ALTER COLUMN status DROP NOT NULL;
```

---

## 2. Причина / риск

Если у столбца есть `DEFAULT`, то при вставке строк без указания значения СУБД автоматически подставляет это значение.  
Если дополнительно установлен `NOT NULL`, то в столбец нельзя записать `NULL`.

Простое удаление `DEFAULT` **не снимает** ограничение `NOT NULL`.  
Если сначала снять `NOT NULL`, а потом `DEFAULT` — порядок не критичен, но правильнее сначала убрать значение по умолчанию, а затем разрешить `NULL` (или наоборот — в зависимости от бизнес-логики).

Оба изменения безопасны:

- они **не переписывают** существующие данные;
- не блокируют таблицу надолго (в отличие от смены типа столбца);
- выполняются мгновенно даже на больших таблицах.

---

## 3. Безопасный DDL-скрипт (PostgreSQL)

### Вариант А — простой и понятный

```sql
BEGIN;

-- 1. Убираем значение по умолчанию
ALTER TABLE items
    ALTER COLUMN status DROP DEFAULT;

-- 2. Разрешаем NULL
ALTER TABLE items
    ALTER COLUMN status DROP NOT NULL;

COMMIT;
```

### Вариант Б — идемпотентный (можно запускать несколько раз без ошибки)

```sql
BEGIN;

-- Убираем DEFAULT (если он есть)
ALTER TABLE items
    ALTER COLUMN status DROP DEFAULT;

-- Снимаем NOT NULL только если он действительно установлен
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = 'public'          -- укажите свою схему при необходимости
          AND table_name   = 'items'
          AND column_name  = 'status'
          AND is_nullable  = 'NO'
    ) THEN
        ALTER TABLE items ALTER COLUMN status DROP NOT NULL;
    END IF;
END $$;

COMMIT;
```

---

## 4. Проверка результата через системный каталог

### Запрос к `information_schema`

```sql
SELECT 
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema = 'public'          -- укажите свою схему при необходимости
  AND table_name   = 'items'
  AND column_name  = 'status';
```

**Ожидаемый результат после миграции:**

| column_name | data_type | is_nullable | column_default |
|-------------|-----------|-------------|----------------|
| status      | ...       | YES         | NULL           |

### Альтернативная проверка в `psql`

```sql
\d items
```

или более подробно:

```sql
\d+ items
```

---

## 5. Краткие пояснения по командам

| Команда | Что делает | Особенности |
|---------|------------|-------------|
| `ALTER COLUMN ... DROP DEFAULT` | Удаляет значение по умолчанию у столбца | Не затрагивает уже существующие строки |
| `ALTER COLUMN ... DROP NOT NULL` | Снимает запрет на `NULL` | Существующие строки остаются без изменений |

Обе команды являются **безопасными DDL-операциями** и не требуют перезаписи таблицы.

---
