
Typing `vagrant` from the command line will display a list of all available commands.

Be sure that you are in the same directory as the Vagrantfile when running these commands!

### Создание VM
- `vagrant init`           -- Инициализировать Vagrant с файлом Vagrantfile and ./.vagrant каталогом без указания образа дистрибутива. До запуска Vagrant, необходимо указать образ в Vagrantfile.
- `vagrant init <boxpath>` -- Инициализировать Vagrant с указанием образа дистрибутива (box). Для его поиска необходимо перейти в [public Vagrant box catalog](https://app.vagrantup.com/boxes/search). Когда вы найдете тот, который нужен, просто замените его имя на boxpath. Например, `vagrant init ubuntu/trusty64`.

### Запуск VM
- `vagrant up`                  -- запустить Vagrant (провижн выполняется только ПРИ ПЕРВОМ запуске)
- `vagrant resume`              -- возобновить работу остановленной виртуальной машины
- `vagrant provision`           -- произвести провижн принудительно
- `vagrant reload`              -- перезапустить машину Vagrant, загружает новую конфигурацию из Vagrantfile
- `vagrant reload --provision`  -- перезапустить виртуальную машину и принудительно выполнить провижн

### Подключение к VM
- `vagrant ssh`           -- подключиться к виртуальной машине через SSH
- `vagrant ssh <boxname>` -- If you give your box a name in your Vagrantfile, you can ssh into it with boxname. Works from any directory.

### Stopping a VM
- `vagrant halt`        -- stops the vagrant machine
- `vagrant suspend`     -- suspends a virtual machine (remembers state)

### Cleaning Up a VM
- `vagrant destroy`     -- stops and deletes all traces of the vagrant machine
- `vagrant destroy -f`  -- same as above, without confirmation

### Boxes
- `vagrant box list`              -- see a list of all installed boxes on your computer
- `vagrant box add <name> <url>`  -- download a box image to your computer
- `vagrant box outdated`          -- check for updates vagrant box update
- `vagrant boxes remove <name>`   -- deletes a box from the machine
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