### Установка
```bash
cd ~
wget https://releases.hashicorp.com/terraform/0.14.4/terraform_0.14.4_linux_amd64.zip
# распаковка
unzip terraform_0.14.4_linux_amd64.zip
# Переместить бинарник  в  директорию,  путь  до  которой содержится  в  переменной окружения PATH
mv terraform.bin /usr/bin
# проверка
terraform -v
```
Основные команды
```bash
# Посмотреть изменения перед их применением
terraform plan

# Применить изменения
terraform apply

# Найти нужный атрибут (например внешний IP-адрес) после создания инстанса
terraform show | grep nat_ip_address

# Удалить инфраструктуру
terraform destroy

# Пересоздать инфраструктуру при следующем применении изменений
terraform taint yandex_compute_instance.app
# Далее можно проверить изменения
terraform plan

# Отредактировать конфигурационные файлы (terraform сделает автоматически)
terraform fmt
```