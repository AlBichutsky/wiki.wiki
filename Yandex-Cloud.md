Генерация приватного и публичного ключа.  
Содержимое публичного ключа добавляем на yandex cloud
```bash
ssh-keygen -t rsa -f ~/.ssh/appuser -C appuser -P ""
```
Подключение к консоли yandex cloud  
```bash
ssh -i ~/.ssh/appuser appuser@<Публичный IPv4>
```