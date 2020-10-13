## Указание файла реестра
Указываем в файле реестра `hosts` имя хоста и параметры соединения с ним (публичный ssh-ключ уже сгенерирован и скопирован на `host01`).
Файл должен находится в текущем каталоге.   
### файл `hosts`
```
[webservers]
host01 ansible_host=192.168.5.20 ansible_port=22 ansible_user=vagrant
```
### файл `ansible.cfg`
Для удобства в `ansible.cfg` определяем параметры по-умолчанию: путь к файлу реестра, имя пользователя и приватный ключ (если необходим) .  
Файл должен находится в текущем каталоге. 
```
[defaults]
inventory = hosts
remote_user = vagrant
```

***

## Проверка подключения к удаленному хосту: модуль `ping`
Проверяем соединение, используя модуль `ping`: 
```bash
ansible host01 -i hosts -m ping
```
В случае ошибок запускаем отладку:
```bash
ansible host1 -i hosts -m ping -vvvv
```
Также можем проверить соединение, используя модуль `ping` без аргумента `-i hosts` (если параметры по умолчанию заданы в `ansible.cfg`):  
```bash
ansible host01 -m ping
```
Выполняем команду `ping` для группы серверов `webservers`:
```bash
ansible webservers -m ping
```

***

## Выполнение команд на удаленном хосте: модуль `command`

Смотрим обновление лога:
```bash
ansible host01 -a "tail /var/log/dmesg"
```
Смотрим обновление лога от имени `root`:
```bash
ansible host01 -b -a "tail /var/log/dmesg"
```
***

### Запуск `playbook`
Выполняем сценарий:
```bash
ansible-playbook имя.yml
``` 
***

## Чтение документации по модулям Ansible  
Ansible поставляется с утилитой командной строки `ansible-doc`, которая выводит документацию по модулям.  
Пример, выводим документацию к модулю `yum`:  
```bash
ansible-doc yum
```
