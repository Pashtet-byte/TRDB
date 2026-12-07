# Практическая работа №6

**Тема:** Методы организации и обеспечения целостности данных в реляционных СУБД (декларативный и процедурный подходы)

**Вариант №13. Предметная область: Служба доставки еды**

| Параметр | Задание варианта |
| --- | --- |
| Декларативные ограничения | Сумма заказа >= 0; телефон в формате `+7...` |
| Процедурное правило (триггер) | Автоматический пересчёт общей суммы заказа при добавлении и удалении блюда |

---

## 1. Декларативная целостность (DDL в PostgreSQL)

```sql
CREATE SCHEMA IF NOT EXISTS food_delivery;
SET search_path TO food_delivery, public;

-- 1. Меню (сущностная и доменная целостность)
CREATE TABLE dishes (
    dish_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title   VARCHAR(150) NOT NULL UNIQUE,
    price   NUMERIC(10, 2) NOT NULL CHECK (price >= 0)
);

-- 2. Заказы
CREATE TABLE orders (
    order_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    phone        VARCHAR(12) NOT NULL CHECK (phone ~ '^\+7[0-9]{10}$'),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status       VARCHAR(20) NOT NULL DEFAULT 'new'
        CHECK (status IN ('new', 'cooking', 'delivering', 'delivered', 'canceled')),
    -- Итоговая сумма хранится в заказе и поддерживается триггером
    total_amount NUMERIC(12, 2) NOT NULL DEFAULT 0 CHECK (total_amount >= 0)
);

-- 3. Позиции заказа (ссылочная целостность)
CREATE TABLE order_items (
    order_id   BIGINT NOT NULL
        REFERENCES orders (order_id)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    dish_id    INT NOT NULL
        REFERENCES dishes (dish_id)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    quantity   INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0),  -- цена на момент заказа
    PRIMARY KEY (order_id, dish_id)
);
```

**Виды целостности:**

- **Сущностная:** первичные ключи во всех таблицах, `UNIQUE` на названии блюда (в меню нет дублей), составной ключ `(order_id, dish_id)` — блюдо входит в заказ одной строкой с количеством.
- **Доменная:** `NOT NULL` и `DEFAULT` (статус `new`, сумма 0), `CHECK (total_amount >= 0)` — сумма заказа не бывает отрицательной, `CHECK` на телефон по маске `+7` и 10 цифр, `CHECK (quantity > 0)`, `CHECK (price >= 0)`.
- **Ссылочная:** внешние ключи `order_items → orders` и `order_items → dishes`.

**Обоснование правил каскадирования:**

- `ON DELETE CASCADE` на `orders`: при удалении заказа его позиции удаляются автоматически, «сиротских» строк не остаётся.
- `ON DELETE RESTRICT` на `dishes`: нельзя удалить блюдо из меню, если оно есть хотя бы в одном заказе (сохраняется история заказов); блюдо, которое больше не продаётся, лучше выводить из меню другим способом.
- `ON UPDATE CASCADE`: при изменении ключа изменение автоматически распространяется на зависимые таблицы.
- Цена блюда копируется в `unit_price` при добавлении в заказ, поэтому изменение цены в меню не меняет суммы уже оформленных заказов.

---

## 2. Процедурная целостность (триггер пересчёта суммы заказа)

Обычный `CHECK` видит только свою строку и не может суммировать строки другой таблицы, поэтому пересчёт `orders.total_amount` при изменении позиций реализуется триггером.

Триггер создаётся как `AFTER INSERT OR UPDATE OR DELETE` на таблице `order_items`, а не как `BEFORE`: чтобы пересчитать сумму, нужно, чтобы добавленная строка уже находилась в таблице, а удалённая уже исчезла. `BEFORE`-триггер при пересчёте видел бы состояние таблицы до изменения. Событие `DELETE` в триггере необходимо, потому что по заданию сумма пересчитывается и при удалении блюда.

```sql
CREATE OR REPLACE FUNCTION fn_recalc_order_total()
RETURNS TRIGGER AS $$
DECLARE
    v_order_id BIGINT;
BEGIN
    IF TG_OP = 'DELETE' THEN
        v_order_id := OLD.order_id;
    ELSE
        v_order_id := NEW.order_id;
    END IF;

    -- Блокируем строку заказа: параллельные изменения позиций одного заказа
    -- выполняются по очереди, и каждый пересчёт видит позиции, уже сохранённые
    -- соседней транзакцией (защита от потерянного обновления).
    -- NO KEY UPDATE не конфликтует с проверкой внешнего ключа и не вызывает взаимоблокировок.
    PERFORM 1 FROM orders WHERE order_id = v_order_id FOR NO KEY UPDATE;

    UPDATE orders
    SET total_amount = COALESCE(
            (SELECT SUM(quantity * unit_price) FROM order_items WHERE order_id = v_order_id), 0)
    WHERE order_id = v_order_id;

    -- Если при UPDATE позиция перенесена в другой заказ, пересчитываем и прежний
    IF TG_OP = 'UPDATE' AND OLD.order_id <> NEW.order_id THEN
        PERFORM 1 FROM orders WHERE order_id = OLD.order_id FOR NO KEY UPDATE;

        UPDATE orders
        SET total_amount = COALESCE(
                (SELECT SUM(quantity * unit_price) FROM order_items WHERE order_id = OLD.order_id), 0)
        WHERE order_id = OLD.order_id;
    END IF;

    RETURN NULL;  -- для AFTER-триггера возвращаемое значение игнорируется
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_recalc_order_total
AFTER INSERT OR UPDATE OR DELETE ON order_items
FOR EACH ROW
EXECUTE FUNCTION fn_recalc_order_total();
```

**Замечание.** Триггер защищает сумму при изменении позиций, но не запрещает вручную выполнить `UPDATE orders SET total_amount = ...`. В эксплуатации это закрывается правами доступа: приложению выдаётся `UPDATE` на `orders` без права на столбец `total_amount` (`REVOKE UPDATE (total_amount)`).

---

## 3. Тестирование механизмов целостности

```sql
-- Подготовка: меню
INSERT INTO dishes (title, price) VALUES ('Пицца Маргарита', 450.00), ('Кола 0,5 л', 120.00);

-- ТЕСТ 1 (INSERT, валидный): заказ с корректным телефоном и две позиции
INSERT INTO orders (phone) VALUES ('+79001112233');
INSERT INTO order_items (order_id, dish_id, quantity, unit_price) VALUES (1, 1, 2, 450.00);
INSERT INTO order_items (order_id, dish_id, quantity, unit_price) VALUES (1, 2, 1, 120.00);
SELECT order_id, total_amount FROM orders;
-- Ожидаемый результат: успешно; total_amount = 1020.00 (2 * 450 + 1 * 120), пересчитан триггером.

-- ТЕСТ 2 (INSERT, нарушение доменной целостности): телефон не в формате +7...
INSERT INTO orders (phone) VALUES ('89001112233');
-- Ожидаемый результат: ERROR: new row for relation "orders" violates check constraint "orders_phone_check".

-- ТЕСТ 3 (UPDATE, валидный): клиент увеличил количество пиццы до 3
UPDATE order_items SET quantity = 3 WHERE order_id = 1 AND dish_id = 1;
SELECT order_id, total_amount FROM orders;
-- Ожидаемый результат: успешно; total_amount = 1470.00 (3 * 450 + 1 * 120).

-- ТЕСТ 4 (UPDATE, нарушение доменной целостности): нулевое количество блюда
UPDATE order_items SET quantity = 0 WHERE order_id = 1 AND dish_id = 1;
-- Ожидаемый результат: ERROR: new row for relation "order_items" violates check constraint "order_items_quantity_check";
-- сумма заказа остаётся 1470.00.

-- ТЕСТ 5 (DELETE, валидный): клиент убрал колу из заказа
DELETE FROM order_items WHERE order_id = 1 AND dish_id = 2;
SELECT order_id, total_amount FROM orders;
-- Ожидаемый результат: успешно; total_amount = 1350.00 (3 * 450), пересчитан триггером.

-- ТЕСТ 6 (DELETE, нарушение ссылочной целостности): удаление блюда, которое есть в заказе
DELETE FROM dishes WHERE dish_id = 1;
-- Ожидаемый результат: ERROR: update or delete on table "dishes" violates foreign key constraint
-- "order_items_dish_id_fkey" on table "order_items".
```
