### Установка

С помощью pip
```bash
# устанавливаем python 2.7
sudo dnf install python2
# проверяем версию
python2.7 --version
# создаем файл
touch requirements.txt
# с содержимым:
# ansible>=2.4
pip install -r requirements.txt
ansible --version
# удалить ansible
pip uninstall ansible
```

С помощью yum
```bash
sudo yum install ansible
```

### Конфигурационные файлы
Указываем в файле реестра `hosts` имя хоста и параметры соединения с ним (публичный ssh-ключ уже сгенерирован и скопирован на `myhost`).  
Файл должен находится в текущем каталоге.   
#### файл `hosts`
```
[webservers]
myhost ansible_host=192.168.5.20 ansible_port=22 ansible_user=vagrant
```
#### файл `ansible.cfg`
В `ansible.cfg` можно указать параметры по-умолчанию: путь к файлу реестра, имя пользователя и приватный ключ (если необходим) .  
Файл должен находится в текущем каталоге. 
```
[defaults]
inventory = hosts
remote_user = vagrant
```

***

### Проверка подключения: модуль `ping`
Проверка подключения к хосту:
```bash
ansible myhost -i hosts -m ping
```
Проверка подключения к хосту с отладкой:
```bash
ansible myhost -i hosts -m ping -vvvv
```
Если параметры по умолчанию заданы в `ansible.cfg`, то можно не указывать файл inventory:  
```bash
ansible myhost -m ping
```
Проверка подключений к группе серверов:
```bash
ansible webservers -m ping
```



***

### Ad-hoc команды
Выполняем команду на хосте:
```bash
ansible myhost -a "tail /var/log/dmesg"
```
Выполняем команду на хосте от имени root:
```bash
ansible myhost -b -a "tail /var/log/dmesg"
```
Получение фактов от хоста:
```bash
ansible myhost -m setup
```
Получение фактов от хоста с использованием фильтра:
```bash
ansible myhost -m setup -a 'filter=ansible_eth*'
```

Получить значение аптайм
```bash
ansible dbserver -m command -a uptime
```

***

### Запуск `playbook`

```bash
# выполнить playbook
ansible-playbook reddit_app.yml

# проверить и выполнить таски на хостах группы app с тэгом app-tag
ansible-playbook reddit_app.yml --check --limit app --tags app-tag
ansible-playbook reddit_app.yml --limit app --tags app-tag

# проверить выполнение тасков на хостах группы db 
ansible-playbook reddit_app.yml --check --limit db
``` 

### Чтение документации по модулям Ansible  
Ansible поставляется с утилитой командной строки `ansible-doc`, которая выводит документацию по модулям.  
Пример вывода документации по модулю `yum`:  
```bash
ansible-doc yum
```

### Ansible Vault

```bash
# Зашифровать файлы
ansible-vault encrypt environments/prod/credentials.yml
# Запустить плейбук с запросом пароля для расшифровки файлов
ansible-playbook someplaybook.yml --ask-vault-pass

Дляредактированияпеременныхнужноиспользоватькоманду ansible-vault edit <file>Адлярасшифровки:ansible-vault decrypt <file>
```

### Playbooks

Регистрация и вывод переменной
```yml
- name: print to stdout
  command: echo "hello"
  register: hello

- debug: msg="{{ hello.stdout }}"
```
