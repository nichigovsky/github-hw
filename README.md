# Домашнее задание к занятию "`SQL. Часть 2`" - `Ничиговский Иван`

### Инструкция по выполнению домашнего задания

1.  Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
2.  Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
3.  Выполните домашнее задание и заполните у себя локально этот файл README.md:
    - впишите вверху название занятия и вашу фамилию и имя
    - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
    - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
    - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
4.  После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
5.  Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
6.  Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.

Желаем успехов в выполнении домашнего задания!

### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задания

`Приведите ответ в свободной форме........`

### Задание 1

```sql
SELECT
s.first_name AS "Имя сотрудника",
s.last_name AS "Фамилия сотрудника",
ci.city AS "Город",
store_customer_count.customer_count AS "Количество покупателей"
FROM store
JOIN staff s ON store.store_id = s.store_id
JOIN address a ON store.address_id = a.address_id
JOIN city ci ON a.city_id = ci.city_id
JOIN (
SELECT store_id, COUNT(customer_id) AS customer_count
FROM customer
GROUP BY store_id
HAVING COUNT(customer_id) > 300
) AS store_customer_count ON store.store_id = store_customer_count.store_id;
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/1_screen.png)

### Задание 2

```sql
SELECT COUNT(film_id) AS "Количество фильмов длиннее среднего"
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/2_screen.png)

### Задание 3

```sql
SELECT
DATE_FORMAT(payment_date, '%Y-%m') AS "Месяц",
SUM(amount) AS "Общая сумма платежей",
COUNT(rental_id) AS "Количество аренд"
FROM payment
GROUP BY DATE_FORMAT(payment_date, '%Y-%m')
ORDER BY SUM(amount) DESC
LIMIT 1;
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/3_screen.png)

### Задание 4

```sql
SELECT
s.first_name AS "Имя",
s.last_name AS "Фамилия",
COUNT(p.payment_id) AS "Количество продаж",
CASE
    WHEN COUNT(p.payment_id) > 8000 THEN 'Да'
    ELSE 'Нет'
END AS "Премия"
FROM payment p
JOIN staff s ON p.staff_id = s.staff_id
GROUP BY s.staff_id;
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/4_screen.png)

### Задание 5

```sql
SELECT title AS "Название фильма"
FROM film
WHERE film_id NOT IN (
SELECT DISTINCT i.film_id
FROM rental r
INNER JOIN inventory i ON r.inventory_id = i.inventory_id
);
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/5_screen.png)
