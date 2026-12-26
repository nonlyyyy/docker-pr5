# Практична робота №5: Docker

Черкасов Михайло, група З-41, варіант 6.

Веб-сторінка з розкладом занять, яку віддає nginx у контейнері.

## Запуск

```
docker build -t schedule .
docker run -d -p 8080:80 --name schedule-app schedule
```

Відкрити http://localhost:8080
