Задание 1. Простое удаление
DELETE FROM students
WHERE id = 1;

Задание 2. Удаление по условию
DELETE FROM users
WHERE age < 18;

Задание 3. Несколько условий
DELETE FROM products
WHERE price < 100 AND quantity = 0;

Задание 4. Использование IN
DELETE FROM employees
WHERE id IN (2, 5, 8);

Задание 5. Найди ошибку
Исправь запрос:
DELETE FROM users
WHERE age < 18;

Задание 6. Использование NULL
DELETE FROM users
WHERE email IS NULL;

Задание 7. Удаление с RETURNING
DELETE FROM orders
WHERE id = 10
RETURNING *;

Задание 8. Анализ
Что произойдёт при выполнении?
DELETE FROM products;


Ответь:
1 Удалятся ли все записи? - Да
2 Удалится ли сама таблица? - Нет
3 Сохранятся ли столбцы и ограничения? - Да

Задание 9. Верно или неверно?
1 DELETE удаляет записи из таблицы. - Да
2 DELETE FROM users удалит только первую запись. - Нет
3 WHERE позволяет выбрать строки для удаления. - да
4 DROP TABLE удаляет структуру таблицы. - если под структурой имеется ввиду сама таблица, то да, а если что-то другое, то нет
5 TRUNCATE удаляет все строки таблицы. - да
6 Для проверки NULL используется IS NULL. - да
7 DELETE может использовать RETURNING. - да

Задание 10. Самостоятельная задача
DELETE FROM orders
WHERE id = 1;

WHERE status = 'cancelled';

WHERE price < 10; - не стал каждый раз прописывать DELETE FROM

Мини-тест
1 Что произойдёт при выполнении?
DELETE FROM users;


А) Удалится только первая запись.

+Б) Удалятся все записи, но таблица останется.

В) Удалится сама таблица.

2 Как правильно удалить записи, где email равен NULL?

А) WHERE email = NULL

+Б) WHERE email IS NULL

В) WHERE email == NULL

3 Какая команда удаляет саму таблицу?

А) DELETE

Б) TRUNCATE

+В) DROP TABLE