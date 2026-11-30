## Task5. Alt Linux

```shell
docker run --rm --name alt alt:sisyphus bash -lc "apt-get update && apt-get install -y fastfetch && fastfetch"
```

![fastfetch в Alt](img/fastfetch.png)

Контейнер запущен с `--rm` и завершился после выхода из команды.
