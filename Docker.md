# Команды 
## Работа с образами
docker images или docker image ls — посмотреть список образов | [ссылка](https://docs.docker.com/reference/cli/docker/image/ls/)

docker rmi <образ> [образ...] или docker image rm <образ> [образ...] — удалить образ(ы) | [ссылка](https://docs.docker.com/reference/cli/docker/image/rm/)

## Работа с контейнерами
docker run <образ> — поднять контейнер на основе образа | [ссылка](https://docs.docker.com/reference/cli/docker/container/run/)

docker run --name <имя> <образ> — при поднятии присвоить имя контейнеру | [ссылка](https://docs.docker.com/engine/containers/run/#name---name)

docker run --rm <образ> — удалять контейнер после завершения его работы | [ссылка](https://docs.docker.com/engine/containers/run/#clean-up---rm)

docker run -it <образ> — позволяет «войти» в контейнер во время его создания | [ссылка](https://docs.docker.com/reference/cli/docker/container/run/#assign-name-and-allocate-pseudo-tty---name--it), [ссылка](https://docs.docker.com/engine/containers/run/#foreground)

docker run -d <образ> — поднять контейнер в фоновом режиме  | [ссылка](https://docs.docker.com/engine/containers/run/#detached--d)

docker ps — список активных (работающих) контейнеров | [ссылка](https://docs.docker.com/reference/cli/docker/container/ls/)

docker ps -a — список всех контейнеров | [ссылка](https://docs.docker.com/reference/cli/docker/container/ls/#show-both-running-and-stopped-containers)

docker stop <контейнер> [контейнер...] — остановить работающий(ие) контейнер(ы) | [ссылка](https://docs.docker.com/reference/cli/docker/container/stop/)

docker start <контейнер> [контейнер...] — запустить остановленный(ые) контейнер(ы) | [ссылка](https://docs.docker.com/reference/cli/docker/container/start/)

docker rm <контейнер> [контейнер...] — удалить контейнер(ы) | [ссылка](https://docs.docker.com/reference/cli/docker/container/rm/)

docker exec <контейнер> команда — запустить команду в работающем контейнер | [ссылка](https://docs.docker.com/reference/cli/docker/container/exec/)

docker exec -it <контейнер> bash — запустить bash процесс и «войти» в контейнер | [ссылка](https://docs.docker.com/reference/cli/docker/container/exec/#run-docker-exec-on-a-running-container)

# Инструкции Dockerfile'а

FROM — задаем базовый образ, на основе которого собираем новый | [ссылка](https://docs.docker.com/reference/dockerfile#from)

COPY — копируем файл с нашей файловой системы в файловую систему контейнеров | [ссылка](https://docs.docker.com/reference/dockerfile#copy)

ADD — добавляем файл или ссылку с нашей файловой системы в образ | [ссылка](https://docs.docker.com/reference/dockerfile#add)

RUN — выполняем команду | [ссылка](https://docs.docker.com/reference/dockerfile#run)

WORKDIR — устанавливаем рабочую директорию | [ссылка](https://docs.docker.com/reference/dockerfile#workdir)

ENTRYPOINT — задаем точку входа для запуска контейнера | [ссылка](https://docs.docker.com/reference/dockerfile#entrypoint)

CMD — задаем точку входа для запуска контейнера | [ссылка](https://docs.docker.com/reference/dockerfile#cmd)

ENTRYPOINT vs CMD | [ссылка](https://docs.docker.com/reference/dockerfile#understand-how-cmd-and-entrypoint-interact)

Со списком инструкций можно ознакомиться в документации | [ссылка](https://docs.docker.com/reference/dockerfile)

# Команда для сборки 
docker build <путь, где лежит Dockerfile> — создать образ на основе Dockerfile | [ссылка](https://docs.docker.com/reference/cli/docker/image/build/#usage)

docker build -t <имя_образа:тег> <путь> — создать образ с именем и тегом | [ссылка](https://docs.docker.com/reference/cli/docker/image/build/#tag-an-image--t)


# Docker-compose команды
docker-compose ps — список контейнеров | [ссылка](https://docs.docker.com/reference/cli/docker/compose/ps/)

docker-compose up — поднять приложение | [ссылка](https://docs.docker.com/reference/cli/docker/compose/up/)

docker-compose up <сервис> — поднять конкретный контейнер

docker-compose up -d — поднять контейнеры в фоновом режиме

docker-compose  -f docker-compose.dev.yml up — указать docker-compose.yaml файл  | [ссылка](https://docs.docker.com/reference/cli/docker/compose/#use--f-to-specify-name-and-path-of-one-or-more-compose-files)

docker-compose stop — остановить поднятые контейнеры  | [ссылка](https://docs.docker.com/reference/cli/docker/compose/stop/)

docker-compose start — запустить остановленные контейнеры  | [ссылка](https://docs.docker.com/reference/cli/docker/compose/start/)

docker-compose down — остановить и удалить контейнеры и сеть   | [ссылка](https://docs.docker.com/reference/cli/docker/compose/down/)

# Bind mount & Volume 
docker volume ls — вывести список вольюмов | [ссылка](https://docs.docker.com/reference/cli/docker/volume/ls/)

docker volume create <название> — создать вольюм | [ссылка](https://docs.docker.com/reference/cli/docker/volume/create/)

docker volume rm <название> — удалить вольюм | [ссылка](https://docs.docker.com/reference/cli/docker/volume/rm/)

docker volume prune — удалить вольюмы, которые не используются контейнерами | [ссылка](https://docs.docker.com/reference/cli/docker/volume/prune/)

Bind mount | [ссылка](https://docs.docker.com/engine/storage/bind-mounts/)

    docker run -v <полный_путь_на_хосте>:<полный_путь_в_контейнере> <образ>

Volume | [ссылка](https://docs.docker.com/engine/storage/volumes/)

    docker run -v <название_вольюма>:<полный_путь_в_контейнере> <образ>

Readonly режим

    docker run -v <полный_путь_на_хосте>:<полный_путь_в_контейнере>:ro <образ>