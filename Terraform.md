Установка 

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

### Создание инстансов с генерирование файла инвентори для ansible 

```yml
provider "yandex" {
  service_account_key_file = var.service_account_key_file
  cloud_id                 = var.cloud_id
  folder_id                = var.folder_id
  zone                     = var.zone
}

resource "yandex_compute_instance" "vm-app" {
  count = var.count_instance
  name = "reddit-app-${count.index}"
  zone = var.zone

  resources {
    cores  = 2
    memory = 2
  }

  boot_disk {
    initialize_params {
      image_id = var.image_id
    }
  }

  network_interface {
    # Указан id подсети default-ru-central1-a
    subnet_id = var.subnet_id
    nat       = true
  }

  metadata = {
    ssh-keys = "ubuntu:${file(var.public_key_path)}"
  }

}

  # Cоздаем для ansible динамический файл инвентори ../ansible/inventory.ini c ip-адресами инстансов.
  # Генерация происходит на основе шаблона templates/inventory.tpl. 
  resource "local_file" "inventory" {
  content = templatefile("${path.module}/templates/inventory.tpl",
    {
      app_hosts = yandex_compute_instance.vm-app.*.network_interface.0.nat_ip_address
    }
  )
  filename = "../ansible/inventory.ini"

}
```

###  Получить IP-адреса и имена создаваемых инстансов в процессе выполнения terraform:

```
inst-name = yandex_compute_instance.docker.*.name
inst-ip = yandex_compute_instance.docker.*.network_interface.0.nat_ip_address
```

### Ansible-провижинг

https://habr.com/ru/company/southbridge/blog/525810/
