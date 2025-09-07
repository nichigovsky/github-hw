# Домашнее задание к занятию "`Работа с данными (DDL/DML)`" - `Ничиговский Иван`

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

### Задание 1

`Приведите ответ в свободной форме........`

1. `Список пользователей`

```sql
CREATE USER 'sys_temp'@'localhost' IDENTIFIED BY 'password';
SELECT user, host FROM mysql.user;
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/1_screen.png)

2. `Список прав для пользователя sys_temp`

```sql
GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'sys_temp'@'localhost';
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/2_screen.png)

3. `Переподключить юзера, восстановить дамп, сформировать ER-диаграмму`

```sql
ALTER USER 'sys_temp'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
FLUSH PRIVILEGES;
CREATE DATABASE sakila;
```

![screen](https://github.com/nichigovsky/github-hw/blob/main/img/3_screen.png)

---

### Задание 2

| Название таблицы | Название первичного ключа |
| ---------------- | ------------------------- |
| actor            | actor_id                  |
| film_actor       | actor_id, film_id         |
| film             | film_id                   |
| film_category    | film_id, category_id      |
| category         | category_id               |
| customer         | customer_id               |
| address          | address_id                |
| city             | city_id                   |
| country          | country_id                |
| film_text        | film_id                   |
