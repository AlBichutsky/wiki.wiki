Генерация приватного и публичного ключа.  
Содержимое публичного ключа добавляем на VM yandex cloud
```bash
ssh-keygen -t rsa -f ~/.ssh/appuser -C appuser -P ""
```
Подключение к консоли yandex cloud  
```bash
ssh -i ~/.ssh/appuser appuser@<Публичный IPv4>
```
Настраиваем SSH agent forwarding для подключения к машине в закрытой сети через машину с публичным IP
```bash
# запускаем ssh-agent
eval `ssh-agent -s`
# проверяем добавленные ключи
ssh-add -L
# добавим приватный ключ в ssh-агент авторизации
ssh-add ~/.ssh/appuser
# Подключаемся к удаленному хосту используя ssh agent forwarding
ssh -i ~/.ssh/appuser -A appuser@<Публичный IPv4>
# Теперь можно подключиться к машине во внутренней сети
ssh <Внутренний IP>
```
