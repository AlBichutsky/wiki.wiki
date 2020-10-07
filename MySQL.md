## MySQL 8

Для Windows указать путь к MySQL в переменной PATH
```
...;C:\Program Files\MySQL\MySQL Server 8.0\bin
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
Выход из консоли
```sql
quit
```