Задание 1. Простое изменение
UPDATE students
SET age = 23
WHERE id = 1;

Задание 2. Изменение нескольких столбцов
UPDATE users
SET name = 'Maria Smith',
city = 'Amsterdam'
WHERE id = 2;

Задание 3. Изменение нескольких строк
UPDATE products
SET price = price * 1.1;

Задание 4. Условие WHERE
UPDATE employees3
SET salary = 5000
WHERE salary < 4000;

Задание 5. Найди ошибку
Исправь запрос:
UPDATE students
SET age = 25
name = 'Peter'
WHERE id = 3;

Задание 6. Использование NULL
UPDATE users
SET email = NULL
WHERE id = 5;

Задание 7. Изменение нескольких записей
UPDATE products
SET is_available = FALSE
WHERE quantity = 0;

Задание 8. RETURNING
UPDATE users
SET age = 30;
WHERE id = 10
RETURNING *;

Задание 9. Верно или неверно?
1 UPDATE изменяет существующие записи. - Верно
2 Если в UPDATE отсутствует WHERE, изменится только первая запись. - Неверно
3 SET указывает новые значения столбцов. - Верно
4 RETURNING позволяет получить изменённые данные. - Верно
5 UPDATE может изменять несколько столбцов одновременно. - Верно
6 Можно использовать age = age + 1 в запросе UPDATE. - Верно

Задание 10. Самостоятельная задача
UPDATE orders
SET status = 'paid'
WHERE id = 1;

UPDATE orders
SET total_price = 1500.00,
status = 'shipped'
WHERE id = 2;

UPDATE orders
SET total_price = 0
WHERE status = 'cancelled';

Мини-тест
После практики ответь на три вопроса.

1. Что произойдёт при выполнении?
UPDATE users
SET age = 18;


А) Изменится только первая запись.

+Б) Изменятся все записи.

В) Возникнет синтаксическая ошибка.

2. Как правильно увеличить возраст на один год?

+А) SET age = age + 1

Б) SET age == age + 1

В) SET age PLUS 1

3. Для чего используется WHERE в UPDATE?

А) Для создания таблицы.

+Б) Для выбора строк, которые нужно изменить.

В) Для получения изменённых данных.