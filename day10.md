Задание 1. Простая вставка
INSERT INTO students (id, name, age)
VALUES (1, 'Alex', 22);

Задание 2. Несколько записей
INSERT INTO students (id, name, age)
VALUES 
(2, 'Maria', 20),
(3, 'John', 24),
(4, 'Anna', 19);

Задание 3. Не все столбцы
INSERT INTO employees2 (id, name)
VALUES (1, 'Michael')

Задание 4. Использование NULL
INSERT INTO employees2 (id, name, email, salary)
VALUES (2, 'Sarah', NULL, 3500.50);

Задание 5. Найди ошибку
INSERT INTO students (id, name, age)
VALUES
    (5, 'Peter', 21),
    (6, 'Maria', 23),
    (7, 'David');

Задание 6. DEFAULT
INSERT INTO products3 (id, name)
VALUES (1, 'Laptop');

Задание 7. Анализ
Есть таблица:
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    age INTEGER,
    city TEXT
);


Что произойдёт при выполнении?
INSERT INTO users (id, name)
VALUES (1, 'Alex');


Ответь:
1 Добавится ли запись? - Если её нет, то да
2 Какое значение получит age? - NULL
3 Какое значение получит city? - NULL

Задание 8. RETURNING
INSERT INTO students (id, name, age)
VALUES (10, 'Emma', 21)
RETURNING *;

Задание 9. Верно или неверно?
1 Текстовые значения записываются в одинарных кавычках. - Верно
2 NULL необходимо писать в кавычках. - Неверно
3 Одним INSERT можно добавить несколько строк. - Верно
4 Если пропустить необязательный столбец без DEFAULT, он получит NULL. - Верно
5 RETURNING позволяет получить добавленную запись. - Верно

Задание 10. Самостоятельная задача
INSERT INTO orders2 (id, customer_name, product_name, quantity, total_price)
VALUES
(1, 'Alex', 'Laptop', 1, 1200.00),
(2, 'Maria', 'Mouse', 2, 50.00),
(3, 'John', 'Keyboard', 1, 80.00);

Мини-тест
После практики ответь на три вопроса:

1 Что произойдёт, если пропустить столбец без DEFAULT и без NOT NULL?

А) Ошибка.

+Б) Получит NULL.

В) Получит 0.

2 Как правильно записать текстовое значение?

А) VALUES (1, Alex)

+Б) VALUES (1, 'Alex')

В) VALUES (1, "Alex")

3 Для чего используется RETURNING?

А) Для удаления записи.

Б) Для изменения записи.

+В) Для получения данных после вставки.