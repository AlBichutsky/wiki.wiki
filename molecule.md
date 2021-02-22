Установка с помощью `pip` python 3.6

В `requirements.txt` указал устаналиваемые пакеты.  
Для ansible указал явно версию 2.10.5 (т.к vagrant использует режим совместимости с версией 2.x).  
В задании указано: ansible>=2.4  

```
ansible==2.10.5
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

На моей машине в centOS7 `pip3.6` устанавливает бинарники в `/usr/local/bin`, поэтому добавил его в переменную `$PATH`

Устанавливаем доп.пакеты для `molecule`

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
molecule init scenario default --role-name db -d vagrant
```