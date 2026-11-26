Задание №1.

Представь, что создаёшь таблицу сотрудников. Подбери подходящий тип данных для каждого столбца:
Столбец	Значение
name	Имя сотрудника
age	Возраст
salary	Зарплата с копейками
is_employed	Работает ли сотрудник
birth_date	Дата рождения

Напиши свой вариант в таком формате:
name — VARCHAR(20)
age — INTEGER
salary — INTEGER
is_employed — BOOLEAN
birth_date — DATE


Не торопись, ученик. Сенсей проверит каждый пункт и объяснит ошибки. 💪

адание 2. Найди ошибки

Определи, какие типы данных выбраны неправильно, и исправь их.
CREATE TABLE employees (
    name INTEGER, - Должно быть VARCHAR
    age TEXT, - Должно быть INTEGER
    salary BOOLEAN, - тоже INTEGER
    is_active DATE, - BOOLEAN
    birth_date VARCHAR(10) - DATE
);


Объясни, почему ты заменил каждый тип.

Задание 3. Подбери типы для интернет-магазина
Столбец	Значение
product_id	Идентификатор товара - INTEGER
product_name	Название товара - VARCHAR(20)
price	Цена с копейками - NUMERIC(10, 2)
stock_quantity	Количество на складе - INTEGER
is_available	Доступен ли товар - BOOLEAN
created_at	Дата и время создания - DATE

Напиши тип данных для каждого столбца.
Блок 2. Понимание типов данных

Задание 4. Выбери правильный вариант

Какой тип лучше использовать для цены товара 1999.99?

A. INTEGER

B. NUMERIC(10,2)+

C. BOOLEAN

D. DATE

Задание 5. Разница между TEXT и VARCHAR

Ответь своими словами:
1 Чем отличается TEXT от VARCHAR(50)? - Первый хранит неограниченное кол-во текста, второй ограничивает
2 Можно ли использовать TEXT для хранения имени пользователя? - можно, но тогда не будет ограни
3 Что произойдёт, если попытаться записать 60 символов в VARCHAR(50)? - ошибка из-за ограничения кол-ва

Задание 6. DATE или TIMESTAMP?

Подбери подходящий тип:
1 День рождения пользователя. - DATE
2 Время оформления заказа. - TIMESTAMP
3 Дата регистрации без необходимости хранить время. - DATE
4 Точный момент последнего входа пользователя с учётом часового пояса. TIMESTAMP

Блок 3. Написание SQL
Задание 7. Создай таблицу

Напиши SQL-запрос для создания таблицы students.

Требования:
Столбец	Тип
id	INTEGER
name	TEXT
age	INTEGER
average_score	NUMERIC(4,2)
is_active	BOOLEAN
enrolled_at	TIMESTAMP

Используй CREATE TABLE.
CREATE TABLE students (
id INTEGER,
name TEXT,
age INTEGER,
storage_score NUMERIC(1, 2),
is_active BOOLEAN,
enrolled_at INTEGER
)

Задание 8. Создай таблицу заказов

Напиши запрос CREATE TABLE orders со следующими столбцами:
- id — INTEGER
- customer_name — VARCHAR(100)
- total_amount — NUMERIC(10,2)
- is_paid — BOOLEAN
- order_date — DATE
- created_at — TIMESTAMPTZ

CREATE TABLE orders (
id INTEGER,
customer_name VARCHAR(100),
total_amount NUMERIC(10, 2),
is_paid BOOLEAN,
order_date DATE,
created_at TIMESTAMPTZ
)

Блок 4. Анализ и закрепление
Задание 9. Найди и исправь ошибки

Посмотри на таблицу:
CREATE TABLE products (
    id INTEGER,
    name TEXT,
    price NUMERIC(10, 2),
    quantity INTEGER,
    is_active BOOLEAN,
    created_at TIMESTAMP
);


Исправь типы данных так, чтобы таблица подходила для интернет-магазина.

Задание 10. Самостоятельная задача

Спроектируй таблицу users для приложения.

Она должна содержать:
- уникальный идентификатор пользователя;
- имя;
- электронную почту;
- возраст;
- баланс счёта с копейками;
- признак активности;
- дату рождения;
- дату и время регистрации с учётом часового пояса.
Напиши полный SQL-запрос CREATE TABLE.

Для идентификатора используй UUID.

CREATE TABLE usersNew (
id UUID,
name TEXT,
email TEXT,
age INTEGER,
amount NUMERIC(10, 2),
is_active BOOLEAN,
birth_date DATE,
created_date TIMESTAMPTZ
)