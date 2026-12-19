[К списку лабораторных](../README.md)

## Task2. Welcome to Docker

Порт 8088 свободен, контейнер `welcome-to-docker`.

```shell
ss -tuln | grep :8088
```

![порт 8088](img2/port.png)

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

![запуск](img2/run.png)

http://localhost:8088/

![Welcome to Docker](img2/web.png)

```shell
uname -a
cat /etc/os-release
```

![ОС](img2/os.png)

```shell
top -b -n 1
```

![top](img2/top.png)

```shell
apk update && apk add fastfetch
fastfetch
```

![fastfetch](img2/fastfetch.png)

Контейнер остановлен и удалён.
