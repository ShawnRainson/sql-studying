Задание 1. Понимание ограничений
Дана таблица:
CREATE TABLE students (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    age INTEGER
);


Ответь:
1 Для чего нужен PRIMARY KEY? - Создание первичного ключа
2 Что запрещает NOT NULL? - пустые строки
3 Что запрещает UNIQUE? - повторение
4 Может ли age содержать NULL? - да

Задание 2. Создание простой таблицы
CREATE TABLE books (
id INTEGER PRIMARY KEY,
title TEXT NOT NULL,
author TEXT,
year INTEGER
)

Задание 3. Обязательные поля
CREATE TABLE employees (
id INTEGER PRIMARY KEY,
name TEXT NOT NULL,
email TEXT NOT NULL,
salary NUMERIC(10, 2)
)

Задание 4. Уникальность
CREATE TABLE accounts (
id INTEGER PRIMARY KEY,
username TEXT NOT NULL UNIQUE,
email TEXT UNIQUE,
password TEXT NOT NULL
)

Задание 5. Найди ошибки
Исправь SQL-запрос:
CREATE TABLE cars (
    id INTEGER PRIMARY KEY
    brand TEXT NOT NULL,
    model TEXT NOT NULL UNIQUE
    year INTEGER NOT NULL
);

Задание 6. Выбери правильные ограничения
CREATE TABLE users3 (
id INTEGER PRIMARY KEY,
name TEXT NOT NULL,
email TEXT UNIQUE,
age INTEGER
)

Задание 7. Анализ SQL
Посмотри на запрос:
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    order_number INTEGER UNIQUE,
    customer_name TEXT NOT NULL,
    total NUMERIC(10,2) NOT NULL
);


Ответь:
1 Может ли order_number быть NULL? - да
2 Может ли customer_name быть NULL? - нет
3 Может ли total быть отрицательным? - по идее да
4 Может ли order_number повторяться? - нет

Задание 8. Создание таблицы товаров
CREATE TABLE products2 (
id INTEGER PRIMARY KEY,
name TEXT NOT NULL,
sku TEXT NOT NULL UNIQUE,
price NUMERIC(10, 2) NOT NULL,
quantity INTEGER NOT NULL,
description TEXT
)

Задание 9. Верно или неверно?
Напиши «Верно» или «Неверно» и объясни:
1 PRIMARY KEY допускает повторяющиеся значения. - Неверно
2 NOT NULL запрещает пустую строку ''. - Верно
3 UNIQUE запрещает повторяющиеся значения. - Верно
4 UNIQUE в PostgreSQL по умолчанию допускает несколько NULL. - Неверно
5 Если столбец не имеет ограничения NOT NULL, он может содержать NULL. - Верно

Задание 10. Самостоятельная задача
CREATE TABLE courses (
id INTEGER PRIMARY KEY,
title TEXT NOT NULL,
course_code TEXT NOT NULL UNIQUE,
duration_hours INTEGER NOT NULL,
price NUMERIC(10, 2) NOT NULL,
is_active BOOLEAN
)

Мини-тест — закрепление Дня 9
Ответь на все три вопроса:

1. Что произойдёт при выполнении?
CREATE TABLE test (
    id INTEGER PRIMARY KEY,
    email TEXT UNIQUE
);

INSERT INTO test (id, email) VALUES (1, NULL);
INSERT INTO test (id, email) VALUES (2, NULL);


А) Ошибка при второй вставке. +

Б) Обе записи добавятся.

В) Ошибка при первой вставке.

2. Как запретить отрицательную цену?

А) price NUMERIC NOT NULL +

Б) price NUMERIC UNIQUE

В) price NUMERIC CHECK (price >= 0)

3. Можно ли записать пустую строку в столбец name TEXT NOT NULL?

А) Да.

Б) Нет. +