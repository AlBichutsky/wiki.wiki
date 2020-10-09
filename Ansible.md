## Указание файла реестра и соединение с хостом   
### файл `hosts`
Указываем в файле реестра `hosts` имя хоста и параметры соединения с ним (публичный ssh-ключ уже сгенерирован и скопирован на `host01`).
Файл должен находится в текущем каталоге. 
```
[webservers]
host01 ansible_host=192.168.5.20 ansible_port=22 ansible_user=vagrant
```
Проверяем соединение, используя модуль `ping`: 
```bash
ansible host01 -i hosts -m ping
```
В случае ошибок запускаем отладку:
```bash
ansible host1 -i hosts -m ping -vvvv
```

### файл `ansible.cfg`
Для удобства определяем путь к файлу реестра, имя пользователя и приватный ключ (если необходим) в `ansible.cfg` (должен быть создан в текущем каталоге):
```
[defaults]
inventory = hosts
remote_user = vagrant
```
Теперь можем проверить соединение, используя модуль `ping` уже без аргумента `-i hostname`:  
```bash
ansible host01 -m ping
```
Выполняем команду `ping` для группы серверов `webservers`:
```bash
ansible webservers -m ping
```

Выполняем команду на удаленном хосте (вызывается модуль `command`):
```bash
ansible host01 -a "tail /var/log/dmesg"
```
Выполняем команду на удаленном хосте от имени `root`:
```bash
ansible host01 -b -a "tail /var/log/dmesg"
```
Выполняем сценарий:
```bash
ansible-playbook имя.yml
``` 
***