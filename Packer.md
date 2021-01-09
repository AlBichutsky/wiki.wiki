### Установка Packer

```bash 
cd ~
# скачиваем последнюю версию
wget https://releases.hashicorp.com/packer/1.6.6/packer_1.6.6_linux_amd64.zip
# распаковываем архив
unzip packer_1.3.3_linux_amd64.zip
# копируем бинарник в путь, указанный в переменной $PATH
sudo mv packer /usr/local/bin
# проверяем запуск
packer version
```
### Пример шаблона для сборки образа Ubuntu в Yandex Cloud

ubuntu16.json

```bash
{
     "variables": {
            "token": "{{env `YC_TOKEN`}}",
            "zone": "ru-central1-a",
            "instance_cores": "4"
        },
     "builders": [
        {
            "type": "yandex",
            "token": "{{user `token`}}",
            "service_account_key_file": "{{user `service_account_key_file`}}",
            "folder_id": "{{user `folder_id`}}",
            "source_image_family": "{{user `source_image_family`}}",
            "image_name": "reddit-base-{{timestamp}}",
            "image_family": "reddit-base",
            "ssh_username": "ubuntu",
            "platform_id": "standard-v1",
            "zone": "{{user `zone`}}",
            "instance_cores": "{{user `instance_cores`}}",
            "use_ipv4_nat" : "true"
        }
    ],
    "provisioners": [
        {
            "type": "shell",
            "script": "scripts/install_ruby.sh",
            "execute_command": "sudo {{.Path}}"
        },
        {
            "type": "shell",
            "script": "scripts/install_mongodb.sh",
            "execute_command": "sudo {{.Path}}"
        }
    ]
}
```
variables.json (пример var-файла с переменными, которые не должны храниться в общем шаблоне - секреты и тд.)

```bash
}
  "service_account_key_file": "/opt/keys/yc/key.json",
  "folder_id": "d1ghee2bb8frm0d32dfdf",
  "source_image_family": "ubuntu-1604-lts"
}
```
### Валидация шаблона с указанием var-файла 

```bash
packer validate -var-file=variables.json ubuntu16.json
```

### Сборка образа

```bash
# В процессе будет создана новая ВМ, сеть и т.д., после снятия образа они удалятся.
packer build -var-file=variables.json ubuntu16.json
```