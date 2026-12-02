# Hello Spring Boot

A minimal Spring Boot web application with a `GET /` endpoint.

## Requirements

- Java 17 or later
- Maven 3.6.3 or later

## Run

From the project directory:

```shell
mvn spring-boot:run
```

Then open `http://localhost:8080/` to see `Hello, World!`.

## Run with Docker

Build the image and start the container with port 8080 published:

```shell
docker build -t hello-spring-boot .
docker run --rm -p 8080:8080 hello-spring-boot
```

Then open `http://localhost:8080/`.

## Test

```shell
mvn test
```
