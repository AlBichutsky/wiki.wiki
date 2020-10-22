# Команды

Команда `vagrant` выведет список всех доступных команд.

#### Создание VM

| Команда  	| Описание 	|
|---------	|----------	|
|```vagrant init```|Инициализировать создание `Vagrantfile` и каталога `.vagrant` без указания базового образа (бокса) Vagrant. До запуска Vagrant образ необходимо указать в `Vagrantfile.`           	|
| ```vagrant init <boxpath>``` | Инициализировать Vagrant с указанием бокса. Для его поиска необходимо перейти в [хранилище базовых образов Vagrant](https://app.vagrantup.com/boxes/search). Когда бокс найден, нужно заменить его имя на `boxpath`. Например, `Vagrant init ubuntu/trusty64`.           	|
|         	|          	|

```bash 
vagrant init # Инициализировать создание `Vagrantfile` и каталога `.vagrant` без указания базового образа (бокса) Vagrant. До запуска Vagrant образ необходимо указать в `Vagrantfile.

vagrant init <boxpath> # Инициализировать Vagrant с указанием бокса. Для его поиска необходимо перейти в [хранилище базовых образов Vagrant](https://app.vagrantup.com/boxes/search). Когда бокс найден, нужно заменить его имя на `boxpath`. Например, `Vagrant init ubuntu/trusty64`
```

### Запуск VM
- `vagrant up`                  -- запустить Vagrant (провижн выполняется только ПРИ ПЕРВОМ запуске)
- `vagrant resume`              -- возобновить работу остановленной виртуальной машины
- `vagrant provision`           -- произвести провижн принудительно
- `vagrant reload`              -- перезапустить машину Vagrant, загружает новую конфигурацию из Vagrantfile
- `vagrant reload --provision`  -- перезапустить виртуальную машину и принудительно выполнить провижн

### Подключение к VM
- `vagrant ssh`           -- подключиться к виртуальной машине по SSH
- `vagrant ssh <boxname>` -- Если указано имя виртуальной машины в Vagrantfile, то можно указать при подключении boxname. Работает из любого каталога.
- `vagrant ssh-config [name|id]` -- 

### Выключение VM
- `vagrant halt`        -- остановить машину Vagrant
- `vagrant suspend`     -- сохранить состояние машины и остановить ее

### Удаление VM
- `vagrant destroy`     -- остановить и удалить все следы Vagrant
- `vagrant destroy -f`  -- остановить и удалить все следы Vagrant без подтверждения

### Работа с боксами Vagrant
- `vagrant box list`              -- посмотреть список всех установленных боксов
- `vagrant box add <name> <url>`  -- скачать образ бокса на компьютер 
- `vagrant box outdated`          -- проверить наличие боксов, требующих обновления
- `vagrant boxes remove <name>`   -- удалить бокс
- `vagrant package`               -- packages a running virtualbox env in a reusable box

### Создание снэпшотов
-`vagrant snapshot save [options] [vm-name] <name>` -- vm-name по умолчанию часто `default`. Создать снэпшот для возможности отката состояния. 

### Полезные команды
- `vagrant -v`                    -- вывести версию Vagrant
- `vagrant status`                -- вывести статус машины Vagrant
- `vagrant global-status`         -- вывести статус всех машин Vagrant
- `vagrant global-status --prune` -- same as above, but prunes invalid entries
- `vagrant provision --debug`     -- использовать флаг отладки, чтобы увеличить подробность вывода
- `vagrant push`                  -- yes, vagrant can be configured to [deploy code](http://docs.vagrantup.com/v2/push/index.html)!
- `vagrant up --provision | tee provision.log`  -- Runs `vagrant up`, forces provisioning and logs all output to a file

### Плагины
- `vagrant plugin install vagrant-hostsupdater` - обновление `/etc/hosts` автоматически при остановке/запуске `Vagrant`  
- `vagrant plugin install vagrant-vbguest` - дополнение гостевой ОС

### Синхронизация
- `rsync-auto` -- для принудительной синхронизации папок гостевой машины с хостовой на Windows 10 

### Notes
- If you are using [VVV](https://github.com/varying-vagrant-vagrants/vvv/), you can enable xdebug by running `vagrant ssh` and then `xdebug_on` from the virtual machine's CLI.

# Примеры 

Запускаем 2 виртуальные машины с именем `srvansible` и `host01` с выполнением shell-команд на каждой из них.   

```

Vagrant.configure("2") do |config|
    
     config.vm.define "srvansible" do |srvansible|    
     srvansible.vm.box = "centos/7"
     srvansible.vm.host_name = "srv-ansible"  # see manual - there config.vm.hostname for ver.2
     srvansible.vm.network "private_network", ip: "192.168.5.10"
     srvansible.vm.synced_folder ".", "/vagrant"
     config.vm.provider "virtualbox" do |vb|
          vb.name = "srvansible"  
          vb.gui = true
          vb.memory = "2024"
       end
     
       srvansible.vm.provision "shell", inline: <<-SHELL    

    mkdir -p ~root/.ssh
    cp ~vagrant/.ssh/auth* ~root/.ssh    
    mv /etc/localtime /etc/localtime.bak
    ln -s /usr/share/zoneinfo/Europe/Moscow /etc/localtime 
    sed -i "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config     
    yum -y install epel-release
    yum -y install ansible

        SHELL
    end

    config.vm.define "host01" do |host01|    
     host01.vm.box = "centos/7"
     host01.vm.host_name = "host01"  # see manual - there config.vm.hostname for ver.2
     host01.vm.network "private_network", ip: "192.168.5.20"
     host01.vm.network "forwarded_port", guest: 8080, host: 8081
     host01.vm.network "forwarded_port", guest:443, host: 8443
     host01.vm.synced_folder ".", "/vagrant"
     host01.vm.provider "virtualbox" do |vb|
          vb.name = "host01"  
          vb.gui = true
          vb.memory = "1024"
       end
     
       host01.vm.provision "shell", inline: <<-SHELL    

    mkdir -p ~root/.ssh
    cp ~vagrant/.ssh/auth* ~root/.ssh    
    mv /etc/localtime /etc/localtime.bak
    ln -s /usr/share/zoneinfo/Europe/Moscow /etc/localtime 
    sed -i "s/SELINUX=enforcing/SELINUX=disabled/" /etc/selinux/config     
    yum -y install epel-release

        SHELL
    end
end
```
