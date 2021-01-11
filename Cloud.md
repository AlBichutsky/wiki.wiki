### Генерация приватного и публичного ключа.  
Содержимое публичного ключа добавляем на VM
```bash
ssh-keygen -t rsa -f ~/.ssh/clouduser -C clouduser -P ""
```
### Подключение к консоли  
```bash
ssh -i ~/.ssh/clouduser clouduser@<Публичный IPv4>
```
### Использование SSH agent forwarding для подключения к хосту во внутренней сети через бастион хост
```bash
# запускаем ssh-agent на локальной машине
eval `ssh-agent -s`
# проверяем добавленные ключи
ssh-add -L
# добавим приватный ключ в ssh-агент авторизации
ssh-add ~/.ssh/clouduser
# Подключаемся к bastion-хосту с внешним ip
ssh -i ~/.ssh/clouduser -A clouduser@<Публичный IPv4>
# С него можно подключиться к машине во внутренней сети
ssh <Внутренний IP>
```
### Настройка подключения к хосту во внутренней сети через бастион-хост (рекомендуемый способ)
На локальной машине создаем файл конфигурации для ssh:
```bash
mkdir ~/.ssh/config
chmod 600 ~/.ssh/config
```
Добавляем в него строчки:
```
# bastion host
Host bastionserver
   HostName <public IPv4>
   User clouduser
   IdentityFile ~/.ssh/clouduser

# host in internal network
Host host1
   HostName <internal IPv4>
   User clouduser
   IdentityFile ~/.ssh/clouduser
   ProxyJump bastionserver
```
Теперь можем подключаться к хосту во внутренней сети через бастион хост:
```bash
ssh host1
```
Подключаемся к бастион хосту:
```bash
ssh bastion-server
```
### Проверка Yandex CLI после установки и инициализации
```
yc config list  
yc config listtoken 
yc config profile list
```
```bash
# посмотреть созданные инстансы ВМ
yc compute instance list
# посмотреть пользовательские образы
yc compute image list
# посмотреть подсети
yc vpc subnet list
```
### Создание инстанса из пользовательского образа:
```bash
#!/bin/bash

instance_name="redditapp-$(date +%d%m%Y-%H%M%S)"

# находим id образа, созданного в packer (по имени)
image_id=$(yc compute image list | grep "reddit-base-1609948540" | awk '{print $2}')

# создаем инстанс
yc compute instance create \
  --name $instance_name \
  --hostname $instance_name \
  --memory=2 \
  --zone ru-central1-a \
  --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
  --create-boot-disk name=$instance_name,size=10GB,image-id=$image_id \
  --ssh-key ~/.ssh/appuser.pub
```
После создания ВМ, подключаемся к инстансу через ssh:
```bash
ssh -i ~/.ssh/appuser yc-user@<публичный IP-адрес>
```

