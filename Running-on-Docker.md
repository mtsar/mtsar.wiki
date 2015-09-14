## Official [Docker Image](https://hub.docker.com/r/mtsar/mtsar/)

```
docker run -v /path/to/log:/var/log/mtsar \
  -e POSTGRES_PORT_5432_TCP_ADDR=192.168.1.2 \
  -p 8080:8080 -p 8081:8081 --restart=always --name=mtsar \
  -d mtsar/mtsar
```

## Custom Docker Image

* `git clone https://github.com/dustalov/mtsar.git mtsar && cd mtsar`
* `docker build -t mtsar .`

```
docker run -v /path/to/log:/var/log/mtsar \
  -e POSTGRES_PORT_5432_TCP_ADDR=192.168.1.2 \
  -p 8080:8080 -p 8081:8081 --restart=always --name=mtsar \
  -d mtsar
```

## Docker Compose

1. `git clone https://github.com/dustalov/mtsar.git mtsar && cd mtsar`
4. `docker-compose -f docker-compose.yml.example up -d postgres` and ensure that the PostgreSQL has been started
5. `docker-compose -f docker-compose.yml.example run --rm app /mtsar/mtsar.sh db migrate` for the first time
6. `docker-compose -f docker-compose.yml.example up --no-recreate -d app`