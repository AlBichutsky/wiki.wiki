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
### Посмотреть изменения перед их применением
```bash
terraform plan
```
### Применить изменения
```bash
terraform apply
```