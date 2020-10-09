Устанавливаем соединение с сервером `testserver`, указанным в файле реестра `hosts` и вызываем модуль `ping`
```bash
ansible testserver -i hosts -m ping
```