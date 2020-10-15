
Typing `vagrant` from the command line will display a list of all available commands.

Be sure that you are in the same directory as the Vagrantfile when running these commands!

### Создание VM
- `vagrant init`           -- Инициализировать Vagrant с файлом Vagrantfile and ./.vagrant каталогом без указания vagrant box. До запуска Vagrant, необходимо указать образ в Vagrantfile.
- `vagrant init <boxpath>` -- Инициализировать Vagrant с указанием образа дистрибутива (box). Для его поиска необходимо перейти в [public Vagrant box catalog](https://app.vagrantup.com/boxes/search). Когда вы найдете тот, который нужен, просто замените его имя на boxpath. Например, `vagrant init ubuntu/trusty64`.

### Запуск VM
- `vagrant up`                  -- запустить Vagrant (провижн выполняется только ПРИ ПЕРВОМ запуске)
- `vagrant resume`              -- возобновить работу остановленной виртуальной машины
- `vagrant provision`           -- произвести провижн принудительно
- `vagrant reload`              -- перезапустить машину Vagrant, загружает новую конфигурацию из Vagrantfile
- `vagrant reload --provision`  -- перезапустить виртуальную машину и принудительно выполнить провижн

### Подключение к VM
- `vagrant ssh`           -- подключиться к виртуальной машине по SSH
- `vagrant ssh <boxname>` -- Если указано имя виртуальной машины в Vagrantfile, то можно указать при подключении boxname. Работает из любого каталога.

### Stopping a VM
- `vagrant halt`        -- остановить машину Vagrant
- `vagrant suspend`     -- остановить виртуальную машину с сохранением состояния

### Cleaning Up a VM
- `vagrant destroy`     -- остановить и удалить все следы Vagrant
- `vagrant destroy -f`  -- остановить и удалить все следы Vagrant без подтверждения

### Boxes
- `vagrant box list`              -- посмотреть список всех установленных vagrant box компьютере
- `vagrant box add <name> <url>`  -- скачать образ vagrant box на компьютер 
- `vagrant box outdated`          -- проверить наличие обновлений vagrant box
- `vagrant boxes remove <name>`   -- удалить box
- `vagrant package`               -- packages a running virtualbox env in a reusable box

### Saving Progress
-`vagrant snapshot save [options] [vm-name] <name>` -- vm-name is often `default`. Allows us to save so that we can rollback at a later time

### Tips
- `vagrant -v`                    -- get the vagrant version
- `vagrant status`                -- outputs status of the vagrant machine
- `vagrant global-status`         -- outputs status of all vagrant machines
- `vagrant global-status --prune` -- same as above, but prunes invalid entries
- `vagrant provision --debug`     -- use the debug flag to increase the verbosity of the output
- `vagrant push`                  -- yes, vagrant can be configured to [deploy code](http://docs.vagrantup.com/v2/push/index.html)!
- `vagrant up --provision | tee provision.log`  -- Runs `vagrant up`, forces provisioning and logs all output to a file

### Plugins
- [vagrant-hostsupdater](https://github.com/cogitatio/vagrant-hostsupdater) : `$ vagrant plugin install vagrant-hostsupdater` to update your `/etc/hosts` file automatically each time you start/stop your vagrant box.

### Notes
- If you are using [VVV](https://github.com/varying-vagrant-vagrants/vvv/), you can enable xdebug by running `vagrant ssh` and then `xdebug_on` from the virtual machine's CLI.