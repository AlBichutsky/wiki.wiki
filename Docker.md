#### Помощь по командам

```bash
# Вывести название команд Docker
docker

# Вывести описание команды, где COMMAND - имя команды
docker COMMAND -help

```

#### Запуск контейнеров

```bash
# Узнать версию docker
docker version

# Запустить контейнер debian и выполнить команду echo "Hello World".
# Если локальной копии образа не существует на компьютере, Docker загрузит его из Docker Hub, поместит в работающий контейнер и выполнит команду.
docker run debian echo "Hello World"

# Запустить контейнер на основе образа debian и вызвать shell в интерактивном сеансе:
docker run -i -t debian /bin/bash
# Запустить контейнер на основе образа debian с именем хоста "CONTAINER" и вызвать shell в интерактивном сеансе
docker run -h CONTAINER -i -t debian /bin/bash
# Запустить контейнер на основе образа debian с именем cowsay и именем хоста cowsay и вызвать shell в интерактивном сеансе
docker run -it --name cowsay --hostname cowsay debain bash

```

#### Удаление контейнеров
```bash
# Удалить контейнер с именем inspiring_ganguly
docker rm inspiring_ganguly
# Удалить все остановленные контейнеры с УДАЛЕНИЕМ томов
docker rm -v $(docker ps -aq -f status=exited)

```

#### Получение информации о контейнерах
```bash
# Вывести список запущенных контейнеров
docker ps
# Вывести список всех контейнеров, включая остановленные
doscker ps -a

# Получить сведения о конкретном контейнере
docker inspect NAME|ID 
# Пример: получить сведения о контейнере с именем inspiring_ganguly
docker inspect inspiring_ganguly
docker inspect inspiring_ganguly | grep IPAddress  # узнать IP-адрес 
docker inspect --format {{.NetworkSettings.IPAddress}} inspiring_ganguly  # узнать IP-адрес

# Получить список файлов, измененных в работающем контейнере
docker diff CONTAINER
# Пример:
docker diff inspiring_ganguly

# Получить список всех событий внутри заданного контейнера
docker logs inspiring_ganguly


```


