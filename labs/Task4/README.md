## Task4. Adminer

```shell
docker run -d --name adminer -p 8084:8080 adminer:latest
```

![запуск](img/run.png)

http://localhost:8084/

![форма входа Adminer](img/web.png)

Отдельная база не запускалась, форма входа не заполнялась. Контейнер остановлен и удалён.
