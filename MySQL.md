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
>mysql CREATE DATABASE db_name;
```

Создать пользователя
```sql
CREATE USER 'user_name'@'%' IDENTIFIED BY 'password';
```

Назначить все права пользователю для работы с БД
```sql
GRANT ALL PRIVILEGES ON db_name.* TO 'user_name'@'%' WITH GRANT OPTION;
``` 
Выход из консоли
```sql
quit
```