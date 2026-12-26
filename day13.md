Задание 1. CREATE
INSERT INTO products (name, price, stock, category)
VALUES ('Headphones', 90.00, 15, 'Audio');

Задание 2. CREATE
INSERT INTO products (name, price, stock, category)
VALUES ('Microphone', 150.00, 7, 'Audio')
('Webcam', 60.00, 10, 'Accessories');

Задание 3. READ
SELECT name, price FROM products
WHERE price > 50.00;

Задание 4. READ
SELECT * FROM products
WHERE category = 'Audio'
ORBER BY price ASC;

Задание 5. READ
SELECT * FROM products
ORBER BY price ASC
LIMIT 3;

Задание 6. UPDATE
UPDATE products
SET price = 35.00
WHERE id = 2;

Задание 7. UPDATE
UPDATE products 
SET stock = stock + 5
WHER id = 1;

Задание 8. DELETE
DELETE FROM products
WHERE id = 3;

Задание 9. DELETE
DELETE FROM products 
WHERE category = 'Accessories';

Задание 10. CRUD-комбинация
INSERT INTO products (name, price, stock, category)
VALUES ('Speaker', 80.00, 20, 'Audio');

SELECT * FROM products
WHERE category = 'Audio';

UPDATE products
SET price = price + 15.00
WHERE name = 'Speaker';

DELETE FROM products
WHERE name = 'Webcam';

Мини-тест
Проверь, насколько хорошо ты усвоил CRUD. Ответь самостоятельно, без подсказок.

Вопрос 1. Какая SQL-команда соответствует операции Read?

A. INSERT

+B. SELECT

C. UPDATE

D. DELETE

Вопрос 2. Что произойдёт при выполнении?
UPDATE products
SET price = 100;


A. Изменится цена первого товара.

+B. Изменится цена всех товаров.

C. Удалятся все товары.

D. Запрос вызовет синтаксическую ошибку.

Вопрос 3. Какие две операции непосредственно удаляют или изменяют существующие данные?

A. SELECT и INSERT

+B. UPDATE и DELETE

C. SELECT и DELETE

D. INSERT и SELECT