Устанавливаем соединение с сервером `testserver`, указанным в файле реестра `hosts` и вызываем модуль `ping`.  
Файл `hosts` находится в текущем каталоге.
```bash
ansible testserver -i hosts -m ping
```