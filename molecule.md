Установка с помощью `pip` python 3.6

В `requirements.txt` указал устаналиваемые пакеты.  

```
ansible>=2.4
molecule>=2.6
testinfra>=1.10
python-vagrant>=0.5.15
```

Установка
```bash
python3.6 -m pip install -r requirements.txt 
```
Удаление
```bash
python3.6 -m pip uninstall -r requirements.txt 
```

На моей машине в centOS7 `pip3.6` устанавливает бинарники в `/usr/local/bin`, поэтому добавил его в переменную `$PATH`.  
Устанавливаем доп.пакеты для `molecule`.  

```
python -m pip install --user "molecule[docker,lint]"  
python -m pip install "molecule-vagrant"
```

Проверить установленные пакеты в pip на предмет удволетворяемых зависимостей:

```bash
python3.6 -m pip check
$ No broken requirements found.
```


INIT

```
molecule init scenario default --role-name db --driver-name vagrant
```