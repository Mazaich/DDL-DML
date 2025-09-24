# DDL-DML
Домашнее задание по теме «Работа с данными (DDL/DML)» - Машаев Роман

Задание 1
1. [Скриншот установка mysql](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-22%2017-26-18.png?raw=true)
2. [Скриншот установка mysql](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-22%2017-30-34.png?raw=true)
3. [Скриншот установка mysql](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-22%2017-31-19.png?raw=true)
4. [Скриншот списка пользователей в базе данных](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-23%2016-52-54.png?raw=true)
5. [Скриншот запроса на получение списка прав для пользователя sys_temp](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-23%2017-05-10.png?raw=true)
6. [Скриншот восстановления дампа в базу данных](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-24%2009-38-50.png?raw=true)
7. [Скриншот всех таблиц базы данных](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-24%2009-40-04.png?raw=true)

Задание 2

1. [Скриншот таблицы в сыормированном тектовом файле](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-24%2010-08-43.png?raw=true)
2. [Скриншот таблицы в сыормированном тектовом файле](https://github.com/Mazaich/DDL-DML/blob/main/Снимок%20экрана%20от%202025-09-24%2010-25-36.png?raw=true)


Список команд (в порядке использования):<< 'EOF'

Задание 1:
sudo apt install mysql-server-8.0 -y
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql
sudo mysql_secure_installation
sudo mysql -u root -p
mysql: CREATE USER 'sys_temp'@'localhost' IDENTIFIED BY '1234'(предварительно поменяв политику на LOW)
mysql: SELECT user, host FROM mysql.user;
mysql: GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'localhost' WITH GRANT OPTION;
mysql: FLUSH PRIVILEGES;
mysql: SHOW GRANTS FOR 'sys_temp'@'localhost';
sudo mysql -u sys_temp -p
mysql: ALTER USER 'sys_temp'@'localhost' IDENTIFIED WITH mysql_native_password BY '1234';
sudo mysql -u sys_temp -p < /home/roman/sakila-db/sakila-schema.sql
sudo mysql -u sys_temp -p < /home/roman/sakila-db/sakila-data.sql
mysql: USE sakila;
mysql: SHOW TABLES;

Задание 2:
mysql: USE sakila;
mysql: SELECT 
         TABLE_NAME AS 'Table Name',
         GROUP_CONCAT(COLUMN_NAME) AS 'Primary Key'
       FROM 
         INFORMATION_SCHEMA.KEY_COLUMN_USAGE 
       WHERE 
         TABLE_SCHEMA = 'sakila' 
         AND CONSTRAINT_NAME = 'PRIMARY'
       GROUP BY 
         TABLE_NAME
       ORDER BY 
         TABLE_NAME;
EOF


