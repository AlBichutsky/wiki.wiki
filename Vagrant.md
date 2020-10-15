
Typing `vagrant` from the command line will display a list of all available commands.

Be sure that you are in the same directory as the Vagrantfile when running these commands!

### Создание VM
- `vagrant init`           -- Инициализировать Vagrant с файлом Vagrantfile and ./.vagrant каталогом без указания бокса (базового образа Vagrant). До запуска Vagrant, необходимо указать образ в Vagrantfile.
- `vagrant init <boxpath>` -- Инициализировать Vagrant с указанием бокса. Для его поиска необходимо перейти в [хранилище базовых образов Vagrant](https://app.vagrantup.com/boxes/search). Когда бокс найден, нужно заменить его имя на boxpath. Например, `vagrant init ubuntu/trusty64`.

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

### Полезные комманды команды
- `vagrant -v`                    -- вывести версию Vagrant
- `vagrant status`                -- вывести статус машины Vagrant
- `vagrant global-status`         -- вывести статус всех машин Vagrant
- `vagrant global-status --prune` -- same as above, but prunes invalid entries
- `vagrant provision --debug`     -- использовать флаг отладки, чтобы увеличить подробность вывода
- `vagrant push`                  -- yes, vagrant can be configured to [deploy code](http://docs.vagrantup.com/v2/push/index.html)!
- `vagrant up --provision | tee provision.log`  -- Runs `vagrant up`, forces provisioning and logs all output to a file

### Plugins
- [vagrant-hostsupdater](https://github.com/cogitatio/vagrant-hostsupdater) : `$ vagrant plugin install vagrant-hostsupdater` to update your `/etc/hosts` file automatically each time you start/stop your vagrant box.

### Notes
- If you are using [VVV](https://github.com/varying-vagrant-vagrants/vvv/), you can enable xdebug by running `vagrant ssh` and then `xdebug_on` from the virtual machine's CLI.