[К списку лабораторных](../README.md)

## Task3. Apache

```shell
docker run -d --name my-apache -p 8081:80 httpd
```

![запуск](img3/run.png)

http://localhost:8081/ до правки:

![It works](img3/web_before.png)

Страница `/usr/local/apache2/htdocs/index.html` заменена на свою, с `<meta charset="UTF-8">`.

http://localhost:8081/ после правки:

![отредактированная страница](img3/web_after.png)

Контейнер остановлен и удалён.
