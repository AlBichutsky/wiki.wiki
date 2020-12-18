Генерация приватного и публичного ключа.  
Содержимое публичного ключа добавляем на VM yandex cloud
```bash
ssh-keygen -t rsa -f ~/.ssh/appuser -C appuser -P ""
```
Подключение к консоли yandex cloud  
```bash
ssh -i ~/.ssh/appuser appuser@<Публичный IPv4>
```
Настраиваем SSH agent forwarding на локальной машине для подключения к VM во внутренней сети через bastion-хост
```bash
# запускаем ssh-agent на локальной машине
eval `ssh-agent -s`
# проверяем добавленные ключи
ssh-add -L
# добавим приватный ключ в ssh-агент авторизации
ssh-add ~/.ssh/appuser
# Подключаемся к bastion-хосту с внешним ip используя ssh agent forwarding
ssh -i ~/.ssh/appuser -A appuser@<Публичный IPv4>
# Теперь можно подключиться с bastion-хоста к машине во внутренней сети
ssh <Внутренний IP>
```
