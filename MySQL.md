## MySQL 8

В Windows указать путь к MySQL в переменной PATH (среда пользователя) или Path (системная переменная)
```
...;C:\Program Files\MySQL\MySQL Server 8.0\bin
```
Подключиться к БД
```bash
mysql -u user_name -p db_name
```

Создать БД
```sql
CREATE DATABASE db_name;
```

Создать пользователя
```sql
CREATE USER 'user_name'@'%' IDENTIFIED BY 'password';
```

Назначить все права пользователю для работы с БД
```sql
GRANT ALL PRIVILEGES ON db_name.* TO 'user_name'@'%' WITH GRANT OPTION;
``` 
Пример создания таблицы с названием `log` в БД
```sql
create table log (
    -> id int auto_increment primary key,
    -> ts timestamp default current_timestamp,
    -> phrase varchar(128) not null,
    -> letters varchar(32) not null,
    -> ip varchar(16) not null,
    -> browser_string varchar(256) not null,
    -> results varchar(64) not null );
```
Посмотреть таблицу `log` в БД
```sql
describe log;
```

Выход из консоли
```sql
quit
```