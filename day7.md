Задание 1. Выведи список всех уникальных городов из таблицы users.

SELECT DISTINCT city FROM users;

Задание 2. Выведи список уникальных возрастов пользователей.

SELECT DISTINCT age FROM users;

Задание 3. Выведи уникальные комбинации города и возраста.

SELECT DISTINCT city, age FROM users;

Задание 4. Посчитай количество уникальных городов.

SELECT COUNT (DISTINCT city) FROM users;

Задание 5. Выведи уникальные города, отсортированные по алфавиту.

SELECT DISTINCT city FROM users
ORDER BY city ASC;