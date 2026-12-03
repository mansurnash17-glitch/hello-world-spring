# Hello World на Spring Boot

В проекте HTML-страница находится в `src/main/resources/static/index.html`, API-обработчик — в `HelloController.java`.

## Запуск

Требуются Java 17 или новее и Maven 3.6.3 или новее.

Из папки проекта выполните:

```bash
mvn spring-boot:run
```

Откройте в браузере <http://localhost:8080>. Кнопка отправляет запрос на `/api/hello`, сервер отвечает `Hello World!`.

Чтобы собрать исполняемый JAR:

```bash
mvn package
java -jar target/hello-world-0.0.1-SNAPSHOT.jar
```
