## Task1. Nginx

Образ `nginx`, контейнер `my-nginx` на порту 81 и второй контейнер `nginx-my` на порту 82.

### Версия Docker

```shell
docker version
```

![docker version](img/docker_version.png)

### Контейнеры до запуска

```shell
docker ps -a
```

![docker ps -a](img/ps_before.png)

### Поиск образа

```shell
docker search nginx
```

![docker search nginx](img/docker_screen.png)

### Запуск

```shell
docker run -d --name my-nginx -p 81:80 nginx
```

![docker run](img/run.png)

```shell
docker ps -a
```

![docker ps -a](img/ps_after_run.png)

```shell
docker images
```

![docker images](img/images.png)

```shell
curl http://localhost:81/
```

![curl](img/curl_nginx.png)

http://localhost:81/

![nginx в браузере](img/web_nginx.png)

```shell
docker inspect nginx
```

![docker inspect](img/inspect_image.png)

Второй контейнер:

```shell
docker run -d --name nginx-my -p 82:80 nginx
```

![второй контейнер](img/second.png)

### Мониторинг

```shell
docker stats --no-stream
```

![docker stats](img/2_stats.png)

```shell
docker logs my-nginx
```

![docker logs](img/logs.png)

### Внутри контейнера

```shell
uname -a
```

![uname](img/uname.png)

```shell
cat /etc/os-release
```

![os-release](img/os_release.png)

```shell
fastfetch
```

![fastfetch](img/fastfetch.png)

Контейнеры `my-nginx` и `nginx-my` остановлены и удалены.
