[К списку лабораторных](../README.md)

## Task1. Nginx

Образ `nginx`, контейнер `my-nginx` на порту 81 и второй контейнер `nginx-my` на порту 82.

### Версия Docker

```shell
docker version
```

![docker version](img1/docker_version.png)

### Контейнеры до запуска

```shell
docker ps -a
```

![docker ps -a](img1/ps_before.png)

### Поиск образа

```shell
docker search nginx
```

![docker search nginx](img1/docker_screen.png)

### Запуск

```shell
docker run -d --name my-nginx -p 81:80 nginx
```

![docker run](img1/run.png)

```shell
docker ps -a
```

![docker ps -a](img1/ps_after_run.png)

```shell
docker images
```

![docker images](img1/images.png)

```shell
curl http://localhost:81/
```

![curl](img1/curl_nginx.png)

http://localhost:81/

![nginx в браузере](img1/web_nginx.png)

```shell
docker inspect nginx
```

![docker inspect](img1/inspect_image.png)

Второй контейнер:

```shell
docker run -d --name nginx-my -p 82:80 nginx
```

![второй контейнер](img1/second.png)

### Мониторинг

```shell
docker stats --no-stream
```

![docker stats](img1/2_stats.png)

```shell
docker logs my-nginx
```

![docker logs](img1/logs.png)

### Внутри контейнера

```shell
uname -a
```

![uname](img1/uname.png)

```shell
cat /etc/os-release
```

![os-release](img1/os_release.png)

```shell
fastfetch
```

![fastfetch](img1/fastfetch.png)

Контейнеры `my-nginx` и `nginx-my` остановлены и удалены.
