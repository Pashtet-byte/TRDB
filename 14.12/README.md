# Практическая работа №7

**Тема:** Работа с инструментарием SQL. Проектирование, модификация и удаление объектов базы данных средствами языка определения данных (DDL)

**Вариант №13. Предметная область: Ресторан (меню)**

| Параметр | Задание варианта |
| --- | --- |
| Таблицы для создания | `menu_sections`, `dishes`, `checks` |
| Задачи на модификацию | Добавить `calories SMALLINT CHECK (>=0)`; изменить `price` на `NUMERIC(8,2)`; добавить `DEFAULT CURRENT_TIMESTAMP` |

**СУБД:** PostgreSQL 16.

---

## 1. Создание схемы и базовых таблиц (`CREATE`)

```sql
-- 1. Изолированная схема
CREATE SCHEMA IF NOT EXISTS restaurant_menu;
SET search_path TO restaurant_menu, public;

-- 2. Разделы меню
CREATE TABLE menu_sections (
    section_id   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    section_name VARCHAR(80) NOT NULL UNIQUE
);

-- 3. Блюда (со старым полем old_code для отработки DROP COLUMN)
CREATE TABLE dishes (
    dish_id      INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    section_id   INT NOT NULL REFERENCES menu_sections (section_id) ON DELETE RESTRICT,
    dish_name    VARCHAR(120) NOT NULL,
    price        NUMERIC(6, 2) NOT NULL,
    is_available BOOLEAN NOT NULL DEFAULT TRUE,
    old_code     VARCHAR(20),
    CONSTRAINT uq_dishes_section_name UNIQUE (section_id, dish_name)
);

-- 4. Чеки (позиции заказанных блюд); время открытия чека пока без значения по умолчанию
CREATE TABLE checks (
    check_id  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_no  SMALLINT NOT NULL CHECK (table_no > 0),
    dish_id   INT NOT NULL REFERENCES dishes (dish_id) ON DELETE RESTRICT,
    quantity  SMALLINT NOT NULL DEFAULT 1 CHECK (quantity > 0),
    opened_at TIMESTAMPTZ NOT NULL
);
```

---

## 2. Модификация структуры таблиц (`ALTER TABLE`)

```sql
-- 1. Новый столбец калорийности с именованным ограничением (по заданию варианта)
ALTER TABLE dishes
    ADD COLUMN calories SMALLINT
    CONSTRAINT chk_dishes_calories CHECK (calories >= 0);

-- 2. Изменение размерности price: NUMERIC(6,2) -> NUMERIC(8,2) (по заданию варианта)
ALTER TABLE dishes
    ALTER COLUMN price TYPE NUMERIC(8, 2);

-- 3. Значение по умолчанию для времени открытия чека (по заданию варианта)
ALTER TABLE checks
    ALTER COLUMN opened_at SET DEFAULT CURRENT_TIMESTAMP;

-- 4. Именованное ограничение целостности: цена блюда строго положительна
ALTER TABLE dishes
    ADD CONSTRAINT chk_dishes_price_positive CHECK (price > 0);

-- 5. Переименование столбца
ALTER TABLE menu_sections
    RENAME COLUMN section_name TO title;

-- 6. Удаление устаревшего столбца
ALTER TABLE dishes
    DROP COLUMN old_code;
```

**Пояснения:**

- Шаг 1: `CHECK` проверяет только непустые значения: для строк без калорийности (`NULL`) условие не нарушается.
- Шаг 2: максимальная цена теперь `999 999,99` вместо `9 999,99`. Расширение точности без изменения числа знаков после запятой не требует перезаписи таблицы. Обратное сужение до `NUMERIC(6,2)` завершится ошибкой, если в таблице есть цены, не помещающиеся в новый тип.
- Шаг 3: `DEFAULT` действует только для новых вставок; существующие строки не меняются.
- Шаг 4: `ADD CONSTRAINT` проверяет все существующие строки; если есть цена `<= 0`, команда завершится ошибкой.

### Проверка внесённых изменений

```sql
INSERT INTO menu_sections (title) VALUES ('Горячие блюда');

-- Валидные вставки
INSERT INTO dishes (section_id, dish_name, price, calories) VALUES (1, 'Стейк', 1234.50, 520);
INSERT INTO checks (table_no, dish_id, quantity) VALUES (5, 1, 2);   -- opened_at заполняется по DEFAULT
SELECT check_id, table_no, opened_at FROM checks;
-- Ожидаемый результат: время открытия чека подставлено автоматически

-- Нарушение CHECK по калорийности
INSERT INTO dishes (section_id, dish_name, price, calories) VALUES (1, 'Салат', 300.00, -5);
-- Ожидаемый результат: ERROR: new row for relation "dishes" violates check constraint "chk_dishes_calories"

-- Нарушение CHECK по цене
INSERT INTO dishes (section_id, dish_name, price, calories) VALUES (1, 'Суп', 0, 200);
-- Ожидаемый результат: ERROR: new row for relation "dishes" violates check constraint "chk_dishes_price_positive"
```

---

## 3. Документирование, очистка и удаление (`COMMENT`, `TRUNCATE`, `DROP`)

```sql
-- Комментарии к таблицам и столбцам (хранятся в системном каталоге СУБД)
COMMENT ON TABLE dishes IS 'Блюда меню ресторана';
COMMENT ON COLUMN dishes.price IS 'Цена блюда в рублях, строго больше нуля';
COMMENT ON COLUMN dishes.calories IS 'Калорийность порции, ккал (необязательное поле)';
COMMENT ON TABLE checks IS 'Чеки: заказанные блюда по столам';

-- Временная таблица журнала импорта меню
CREATE TABLE temp_menu_import_log (
    log_id      SERIAL PRIMARY KEY,
    imported_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    message     TEXT
);

INSERT INTO temp_menu_import_log (message)
VALUES ('Загружено 40 блюд'), ('Пропущено 2 блюда без цены'), ('Ошибок нет');

-- Полная очистка со сбросом счётчика ID и очисткой связанных таблиц
TRUNCATE TABLE temp_menu_import_log RESTART IDENTITY CASCADE;

-- Безопасное удаление временной таблицы
DROP TABLE IF EXISTS temp_menu_import_log;
```

---

## 4. Просмотр структуры и метаданных

```sql
-- Столбцы, типы и значения по умолчанию
SELECT table_name, column_name, data_type, numeric_precision, numeric_scale, column_default
FROM information_schema.columns
WHERE table_schema = 'restaurant_menu'
ORDER BY table_name, ordinal_position;

-- Ограничения (первичные, внешние ключи, CHECK, UNIQUE)
SELECT conrelid::regclass AS table_name, conname, pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE connamespace = 'restaurant_menu'::regnamespace
ORDER BY 1, 2;

-- Комментарии
SELECT obj_description('restaurant_menu.dishes'::regclass, 'pg_class') AS table_comment,
       col_description('restaurant_menu.dishes'::regclass,
                       (SELECT attnum FROM pg_attribute
                        WHERE attrelid = 'restaurant_menu.dishes'::regclass AND attname = 'price')) AS price_comment;
```

В консольном клиенте `psql` то же можно посмотреть командами: `\dn` (схемы), `\dt restaurant_menu.*` (таблицы схемы), `\d+ restaurant_menu.dishes` (столбцы, ограничения и комментарии таблицы).

---

## 5. Ответы на контрольные вопросы

**1. Какие команды относятся к подмножеству DDL, и чем они отличаются от команд DML?**

К DDL (Data Definition Language) относятся команды, которые создают, изменяют и удаляют **объекты** базы данных: `CREATE`, `ALTER`, `DROP`, а также `TRUNCATE` и `COMMENT`. К DML (Data Manipulation Language) относятся команды работы с **данными** внутри таблиц: `INSERT`, `UPDATE`, `DELETE` (и `SELECT` для чтения). DDL меняет структуру и метаданные в системном каталоге, DML — содержимое таблиц. В PostgreSQL команды DDL выполняются внутри транзакций и откатываются командой `ROLLBACK`, в отличие от ряда других СУБД, где DDL завершает транзакцию неявно.

**2. В чём разница между `DELETE FROM table`, `TRUNCATE TABLE table` и `DROP TABLE table`?**

| Команда | Что делает | Особенности |
| --- | --- | --- |
| `DELETE` | удаляет строки (все или по `WHERE`) | работает построчно, срабатывают построчные триггеры; счётчики `IDENTITY` не сбрасываются; удалённые версии строк занимают место до `VACUUM` |
| `TRUNCATE` | мгновенно удаляет **все** строки | не имеет `WHERE`, не вызывает построчные триггеры, может сбросить счётчики (`RESTART IDENTITY`); берёт блокировку `ACCESS EXCLUSIVE`; на таблицу, на которую ссылаются внешние ключи, требует `CASCADE` |
| `DROP TABLE` | удаляет таблицу целиком | вместе со структурой, индексами и ограничениями; после этого таблицы не существует |

**3. Как работает `CASCADE` при `DROP TABLE` или `DROP SCHEMA`, и чем он опасен?**

Без `CASCADE` команда `DROP` откажется удалять объект, от которого зависят другие объекты (представления, внешние ключи других таблиц), и сообщит об этом. С `CASCADE` СУБД автоматически удаляет все зависимые объекты: при `DROP TABLE` — представления и внешние ключи, ссылающиеся на таблицу (сами таблицы-потомки остаются, но теряют ограничение), при `DROP SCHEMA ... CASCADE` — все объекты внутри схемы. Опасность в промышленной среде: объекты удаляются без перечисления и подтверждения, и можно незаметно потерять представления, ограничения целостности или целую схему. Безопасная практика — сначала выполнить `DROP` без `CASCADE`, прочитать сообщение о зависимостях и только после этого решать, что удалять, либо выполнять команду внутри транзакции. Аналогично `TRUNCATE ... CASCADE` очищает все таблицы, ссылающиеся на очищаемую.

**4. Что произойдёт при `ALTER TABLE ... ADD COLUMN ... NOT NULL` для таблицы со строками без `DEFAULT`?**

Команда завершится ошибкой `column "..." of relation "..." contains null values` (код `23502`): новый столбец у существующих строк получил бы `NULL`, что запрещено ограничением. Для пустой таблицы команда выполнится. Решения: указать `DEFAULT` (в PostgreSQL 11 и выше константное значение по умолчанию добавляется без перезаписи таблицы), либо добавить столбец без `NOT NULL`, заполнить значения командой `UPDATE` и затем выполнить `ALTER COLUMN ... SET NOT NULL`.

**5. Где в PostgreSQL хранятся метаданные и как их посмотреть?**

Метаданные хранятся в **системном каталоге** — служебных таблицах схемы `pg_catalog`: `pg_class` (таблицы, индексы, представления), `pg_attribute` (столбцы), `pg_constraint` (ограничения), `pg_namespace` (схемы), `pg_description` (комментарии из `COMMENT ON`). Стандартизованное представление тех же сведений — схема `information_schema` (`tables`, `columns`, `table_constraints` и другие). В `psql`: `\dt` — список таблиц, `\d+ имя_таблицы` — столбцы, ограничения, индексы и комментарии, `\dn` — схемы; через SQL — запросы из раздела 4 и функции `obj_description` / `col_description`.
